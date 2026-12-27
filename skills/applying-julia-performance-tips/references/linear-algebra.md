# Benchmark linear algebra in Julia

Use the caller's element types, matrix sizes and batch sizes. Check the
workload profile first. A matrix operation can spend time preparing inputs,
allocating results or executing a generic Julia method. The examples below
time products with preallocated outputs.

Run each shell block as a unit. The parentheses keep thread settings
local to a POSIX subshell. The `&&` operators stop the sequence on failure.
Compare only complete pairs of runs.

## Benchmark concurrent calls to BLAS

When Julia tasks call BLAS, [check both thread counts](https://docs.julialang.org/en/v1/manual/performance-tips/#man-multithreading-linear-algebra).
With one OpenBLAS thread, each Julia thread runs its own call. Higher
OpenBLAS settings use a shared pool. Other backends can behave differently.

Save this as `products.jl` in a [project with BenchmarkTools](../SKILL.md#reuse-a-benchmark-project).
For a standalone run, use a new scratch directory.

Each product owns its output. `fill(similar(b), batch)` would give every
job the same buffer. Index buffers by work item because a task can
[move between threads](https://docs.julialang.org/en/v1/manual/multi-threading/#man-task-migration).

```julia
using BenchmarkTools, LinearAlgebra, Random
@show VERSION Threads.nthreads() BLAS.get_config() BLAS.get_num_threads()

function products!(out, inputs, b)
    Threads.@threads for k in eachindex(out, inputs)
        mul!(out[k], inputs[k], b)
    end
    return out
end

rng = Xoshiro(42)
n, batch = 256, 8
inputs = [rand(rng, n, n) for _ in 1:batch]
b = rand(rng, n, n)
out = similar.(inputs)
products!(out, inputs, b)
@assert all(k -> out[k] ≈ inputs[k] * b, eachindex(inputs))
display(@benchmark products!($out, $inputs, $b) evals=1)
```

Record the caller's usual settings first. For OpenBLAS, compare fresh
processes at a fixed Julia thread count.
Check the printed backend and effective counts before interpreting results.

```sh
(
  OPENBLAS_NUM_THREADS=1 julia --startup-file=no --project=. --threads=4 products.jl &&
  OPENBLAS_NUM_THREADS=4 julia --startup-file=no --project=. --threads=4 products.jl
)
```

Measure the entire batch, including scheduling. Repeat with
`n, batch = 1024, 1` to see how a single large product changes the
trade-off. Adapt the sizes and thread counts to the caller and available
cores.

## Compare backends in fresh processes

Try an [alternative backend](https://docs.julialang.org/en/v1/manual/performance-tips/#man-backends-linear-algebra)
only when the relevant operation uses BLAS or LAPACK. Changing a backend
affects other calls in the same Julia session. Use the same Julia binary,
benchmark project, inputs and thread settings for each run. Measure package
loading separately.

For an example on macOS 15+, save this as `multiply.jl` in a **new scratch
directory**. Small integer entries let you check every output against a
separate integer product. Every partial sum fits exactly in `Float64`.

```julia
using BenchmarkTools, LinearAlgebra, Random
@show VERSION Threads.nthreads() BLAS.get_config() BLAS.get_num_threads()
if isdefined(BLAS, :lbt_find_backing_library)
    interface = sizeof(LinearAlgebra.BlasInt) == 8 ? :ilp64 : :lp64
    @show BLAS.lbt_find_backing_library("dgemm_", interface)
end

rng = Xoshiro(42)
n = 384
a = rand(rng, -4:4, n, n)
b = rand(rng, -4:4, n, n)
expected = a * b
A, B = Float64.(a), Float64.(b)
C = similar(A)
mul!(C, A, B)
@assert C == expected
display(@benchmark mul!($C, $A, $B))
@assert C == expected
```

In that directory, install both packages. Run Julia once with its
default backend, then again after loading
[AppleAccelerate.jl](https://github.com/JuliaLinearAlgebra/AppleAccelerate.jl).

```sh
(
  julia --startup-file=no --project=. -e '
      using Pkg
      Pkg.add(["BenchmarkTools", "AppleAccelerate"])
  ' &&
  OPENBLAS_NUM_THREADS=1 julia --startup-file=no --project=. --threads=1 multiply.jl &&
  OPENBLAS_NUM_THREADS=1 julia --startup-file=no --project=. --threads=1 -e '
      using AppleAccelerate
      AppleAccelerate.set_num_threads(1)
      @show pkgversion(AppleAccelerate) AppleAccelerate.get_num_threads()
      include("multiply.jl")
  '
)
```

Check the configuration in both logs. OpenBLAS can still appear as a
fallback. The optional [library lookup](https://github.com/JuliaLang/LinearAlgebra.jl/blob/fada3e07c57a2c778c9fc9230d3527467073af8c/src/lbt.jl)
reports which library handles `dgemm_` for Julia's BLAS integer width.
It is an internal diagnostic and can return `nothing`. The lookup
cannot establish whether an arbitrary operation called that routine.

Also check the backend's own thread settings. On macOS 15+ with
[AppleAccelerate 0.9.0](https://github.com/JuliaLinearAlgebra/AppleAccelerate.jl/blob/v0.9.0/src/AppleAccelerate.jl),
settings above one enable multithreading and let Accelerate choose the
count. The value can differ from `BLAS.get_num_threads()`.

For [MKL.jl](https://github.com/JuliaLinearAlgebra/MKL.jl) on a supported
system, load it first in a fresh Julia process and check both global and
BLAS-specific thread settings. Repeat with the caller's actual precision,
matrix shapes and batch sizes. Check accuracy on realistic inputs.

## Reuse the output of a matrix-vector product

In `y .= A * x .+ b` the addition writes to `y` but the product can
still allocate a vector. Compare two alternatives using
[`mul!`](https://docs.julialang.org/en/v1/stdlib/LinearAlgebra/#LinearAlgebra.mul!).
Use dense `Float64` inputs and an `m × n` matrix. Give `x` length
`n`, `y` length `m` and the bias `b` length `m` or one. Keep `y`
disjoint from every input, even when using views.

Save this as `affine.jl` in a project with BenchmarkTools. For a
single-threaded OpenBLAS comparison, run
`(OPENBLAS_NUM_THREADS=1 julia --startup-file=no --project=. --threads=1 affine.jl)`.

```julia
using BenchmarkTools, LinearAlgebra, Random, Test

function materialize!(y, A, x, b)
    y .= A * x .+ b
end

function add_after!(y, A, x, b)
    mul!(y, A, x)
    y .+= b
end

function add_during!(y, A, x, b)
    y .= b
    mul!(y, A, x, 1.0, 1.0)
end

@show VERSION BLAS.get_config() BLAS.get_num_threads()
rng = Xoshiro(42)
m, n = 256, 128
A = Float64.(rand(rng, -4:4, m, n))
x = Float64.(rand(rng, -4:4, n))
b = Float64.(rand(rng, -4:4, m))
product = Int.(A) * Int.(x)
expected = product + Int.(b)
y = similar(b)
for f in (materialize!, add_after!, add_during!)
    fill!(y, NaN)
    @test f(y, A, x, b[1:1]) == product .+ first(b)
    fill!(y, NaN)
    @test f(y, A, x, b) === y
    @test y == expected
    @show f
    display(@benchmark $f($y, $A, $x, $b))
    @test y == expected
end

rows = repeat([1e16 0.0 -1e16], 5, 1)
for f in (materialize!, add_after!, add_during!)
    result = f(zeros(5), rows, ones(3), ones(5))
    @show f result
end
```

- `add_after!` overwrites `y` with the product and then adds the bias.
  With both coefficients set to one, the five-argument `mul!` adds the
  product to the existing `y`. Reset `y` to the bias **inside** each
  call. Otherwise repeated calls accumulate earlier products.
- `y .= b` preserves [broadcasting](https://docs.julialang.org/en/v1/manual/arrays/#Broadcasting).
  With a one-element vector, `copyto!(y, b)` would update only the first
  entry. Check dimensions before writing if the API promises to leave
  the buffer unchanged on invalid input.
- The small integers in the benchmark keep intermediate results exact.
  In the last example each row should give one in exact arithmetic.
  Adding one before cancellation can lose it. On an x86-64 Mac with
  Julia 1.13.5 and OpenBLAS, `add_during!` returned
  `[0.0, 0.0, 0.0, 0.0, 1.0]`. Results can depend on size and backend.
  Check the required accuracy before choosing a method.
