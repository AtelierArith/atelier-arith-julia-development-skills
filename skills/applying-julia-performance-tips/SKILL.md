---
name: applying-julia-performance-tips
description: Use when applying the Julia manual's Performance Tips to review or optimize a function, loop, or array operation, including type stability, captured variables, function barriers, preallocation, views, broadcast fusion, memory order, SIMD, and BLAS threading.
---

# Applying Julia Performance Tips

Use the [Julia manual's Performance Tips](https://docs.julialang.org/en/v1/manual/performance-tips/)
to choose one change that addresses an observed cost. For a review, identify
the relevant code, explain the cost and propose a way to test the hypothesis.
For an optimization, compare against the original implementation.

## Decide what to measure

- Separate startup, `using`, the first call and repeated calls. Investigate
  load and compilation costs in fresh processes with [[precompiling-julia-package]].
  For slow imports in a script, run `using InteractiveUtils` before
  `@time_imports using MyPkg`. Substitute the actual package name.
  Check expensive dependencies and `__init__` before adding a workload.
  If a costly import serves only an optional feature, evaluate a package
  extension with [[developing-julia-package]].
- If a Julia 1.13+ script appears to stall, use
  [expression tracing](https://docs.julialang.org/en/v1/manual/performance-tips/#Tracing-expression-evaluation).
  Replace `script.jl` with the entry point in
  `julia --startup-file=no --project=. --trace-eval=loc script.jl`.
  Each location marks the start of a top-level expression. Inspect the last
  location and profile the call it makes. The trace gives no per-call timings.
  Use `--trace-eval=full` only when the source can safely appear in logs.
- If the expensive part is unknown, locate it with [[profiling-julia-performance]].
  Check the algorithm and the amount of work before tuning an inner loop.
  Resolve deprecation warnings on hot paths before taking final measurements.
- For a known hot path, use the caller's input types, sizes, layout and thread
  settings. Warm up each variant. Run `@time` and `@allocated` inside a function
  for a quick check. Distinguish the required result from temporary storage.
- For a [local package benchmark](references/package-benchmarks.md), check
  that Julia loads the intended checkout and dependency versions. Use the
  existing benchmark project when available. A fresh temporary environment
  can resolve different versions even when it tracks the same source tree.

## Improve [type inference](https://docs.julialang.org/en/v1/manual/performance-tips/#Type-inference)

- Move hot top-level work into a function. Pass changing globals as arguments.
  Use `const` for a stable binding. The object it refers to can still mutate.
- Keep generic methods such as `f(x::AbstractVector)` when appropriate. Julia
  can specialize them for concrete inputs. Inspect **stored** types separately.
  For homogeneous data, choose an appropriate concrete element type. Capture
  the actual array and callable types in fields, as in this example.

```julia
struct Transform{F,A}
    apply::F
    data::A
end

run_transform(t::Transform) = map(t.apply, t.data)
@assert run_transform(Transform(abs2, Float32[-2, 3])) == Float32[4, 9]
```

- If reading an untyped value, assert its type only at a boundary with a known
  contract. An expression like `v::Float64` checks the type and can throw.
  A conversion can change the value.
- If setup chooses a type at runtime, pass the constructed value to a separate
  [kernel](https://docs.julialang.org/en/v1/manual/performance-tips/#kernel-functions).
  Dispatch once at this boundary so the loop can specialize. Split behavior
  by method when it depends on argument types.
- With `using InteractiveUtils`, inspect `@code_warntype` on real arguments.
  Trace a poorly inferred value to an expensive use. Small unions can be
  efficient. Choose an accumulator that handles promotion and overflow, and
  use `zero(x)` for a branch that must return the same numeric type as `x`.
- For closures, check which updates must remain visible. See the shared
  cutoff example below. A recursive closure can call itself via
  `(@__FUNCTION__)(args...)` on Julia 1.13+.
- For pass-through `Function`, `Type` or `Vararg` arguments, check actual
  specializations with `Base.specializations(@which f(x))` after normal calls.
  `@code_typed` can request specialization itself. Try a parameter such as
  `f(g::G, x) where {G}` only if dispatch costs matter. Keep high-cardinality
  runtime values out of types. Use `Val` when the value is already known to
  inference and the compilation cost is justified.

## Compare [array strategies](https://docs.julialang.org/en/v1/manual/performance-tips/#Memory-management-and-arrays)

- **Repeated allocation.** Reuse correctly sized, typed outputs with `.=` or
  a mutating operation such as `mul!` where supported. Preserve the allocating
  API for callers that need an independent result. Check input/output overlap
  and avoid sharing scratch space between concurrent calls.
- **Reduction.** An undotted `sum` ends broadcast fusion. For a dense Float64
  array and a Float64 scalar, `sum(abs2.(x .- center))` still builds a temporary.
  Compare `sum(v -> abs2(v - center), x; init=0.0)` with
  `isempty(x) ? 0.0 : sum(v -> abs2(v - center), x)`. Both preserve the
  zero result for empty inputs. An explicit initial value can change the
  reduction algorithm on nonempty arrays. Measure both time and allocations.
  Adapt the zero to the result type and check rounding when the order changes.
- **Slicing.** Use a [view](https://docs.julialang.org/en/v1/base/arrays/#Base.view)
  when sharing writes with the parent is appropriate. Keep the parent shape
  and index arrays unchanged while the view is in use. A retained view can
  keep the entire parent alive. `@views` covers slices written directly in
  the annotated expression. Check for extra copies inside called functions.
- **Traversal.** Use `eachindex` for elementwise loops. For dense Julia matrices
  traverse the first index in the inner loop, using `axes(A, 1)`. Check strides
  for views and transposes. For small fixed shapes, weigh StaticArrays.jl
  against compilation cost and an extra dependency.
- **Broadcasting.** Fuse elementwise work to remove intermediates. If a costly
  expression is constant along an expanded axis, try computing it once.
  Inspect `Base.Broadcast.combine_axes(x, logw)` in the example below to
  see which axes the calculation spans.
  Preserve evaluation counts for random draws and other side effects.

### Measure both directions of broadcast fusion

Run this example in a benchmark environment with
[BenchmarkTools.jl](https://juliaci.github.io/BenchmarkTools.jl/stable/manual/).
Keep benchmarking tools out of the package's runtime dependencies.
For a standalone check, save the code as `bench.jl` and run it in a temporary
environment.

```sh
julia --startup-file=no -e 'using Pkg; Pkg.activate(; temp=true); Pkg.add("BenchmarkTools"); include("bench.jl")'
```

```julia
using BenchmarkTools

function split_error(x, center)
    residual = x .- center
    return abs2.(residual)
end
fused_error(x, center) = abs2.(x .- center)

x = rand(512, 128)
center = 0.25
@assert isequal(split_error(x, center), fused_error(x, center))
display(@benchmark split_error($x, $center))
display(@benchmark fused_error($x, $center))

weighted(x, logw) = x .* exp.(logw)
function cached_weights(x, logw)
    w = exp.(logw)
    return x .* w
end

logw = rand(size(x, 1))
@assert isequal(weighted(x, logw), cached_weights(x, logw))
display(@benchmark weighted($x, $logw))
display(@benchmark cached_weights($x, $logw))
```

The first pair tests removing a matrix temporary. In the second pair the
fused expression can repeat `exp` for every column. Caching trades a vector
allocation for fewer calls. Repeat with a single column to see how reuse
affects the decision.

Interpolate external inputs with `$`. For a mutating benchmark, reset state
per sample, e.g. `@benchmark sort!(v) setup=(v = copy($input)) evals=1` for
a vector `input`. Include setup in the timed expression if callers pay for it.

### Separate dynamic setup from buffer reuse

Append this experiment to `bench.jl` to test a function barrier. The example
uses dense `Float64` arrays and a `Float64` center. The dictionary simulates a
configuration boundary where the compiler cannot infer the stored types.

```julia
using InteractiveUtils

function errors_from_config(config)
    x, center = config[:x], config[:center]
    out = similar(x)
    for i in eachindex(out, x)
        out[i] = abs2(x[i] - center)
    end
    return out
end

function squared_errors!(out, x, center)
    axes(out) == axes(x) || throw(DimensionMismatch("expected matching axes"))
    for i in eachindex(out, x)
        out[i] = abs2(x[i] - center)
    end
    return out
end
squared_errors(x, center) = squared_errors!(similar(x), x, center)
errors_via_kernel(config) = squared_errors(config[:x], config[:center])

config = Dict{Symbol,Any}(:x => x, :center => center)
out = similar(x)
expected = fused_error(x, center)
@assert isequal(errors_from_config(config), expected)
@assert isequal(errors_via_kernel(config), expected)
@assert squared_errors!(out, x, center) === out
@assert isequal(out, expected)
@code_warntype errors_from_config(config)
@code_warntype squared_errors!(out, x, center)
display(@benchmark errors_from_config($config))
display(@benchmark errors_via_kernel($config))
display(@benchmark squared_errors($x, $center))
display(@benchmark squared_errors!($out, $x, $center))
```

Compare `errors_from_config` with `errors_via_kernel`. Both read the same
configuration and allocate a result. Inspect the inferred element type and
arithmetic in the loop. The call at the boundary can still use dynamic
dispatch while the kernel specializes on its arguments. If the configuration
has a fixed schema, also consider storing the fields in a concrete type.

Compare `squared_errors` with `squared_errors!` to isolate result allocation.
The caller must supply a correctly typed, writable buffer disjoint from the
input. Every element is overwritten, so this benchmark can reuse `out`
without resetting its contents. Keep the allocating method for callers
that retain earlier results.

### Compare a view with a copy

For repeated reads of scattered elements, test whether
[copying once](https://docs.julialang.org/en/v1/manual/performance-tips/#Copying-data-is-not-always-bad)
improves locality enough to pay for the allocation. This optional experiment
for `bench.jl` scans the same selection once per threshold.

```julia
using BenchmarkTools, Random

counts(data, cuts) = map(c -> count(>(c), data), cuts)
rng = Xoshiro(42)
data = rand(rng, 262_144)
idx = randperm(rng, length(data))[1:65_536]
for cuts in ([0.5], collect(0.05:0.05:0.95))
    @assert counts(view(data, idx), cuts) == counts(data[idx], cuts)
    display(@benchmark counts(view($data, $idx), $cuts))
    display(@benchmark counts($data[$idx], $cuts))
end
```

Compare the median time and memory for one scan and for 19 scans.
`$data[$idx]` times the copy. Interpolating the whole slice as
`$(data[idx])` would copy it before timing starts. Repeat with the caller's
index pattern and check whether an independent snapshot is required.

## Preserve updates to a captured variable

When a [captured variable](https://docs.julialang.org/en/v1/manual/performance-tips/#man-performance-captured)
appears as `Core.Box`, inspect the types reaching the operation that uses it.
A `let cutoff = cutoff` block creates a new binding. Use it only if the
closure should ignore later reassignments in the outer scope.

Here the predicate must see each update. Both versions accept only
`Float64` cutoffs. Append this example to `bench.jl` to compare the same
scan with and without a type declaration on the shared variable.

```julia
using BenchmarkTools, InteractiveUtils

function make_filter(start::Float64)
    cutoff = start
    above(x) = x > cutoff
    update!(value::Float64) = (cutoff = value)
    return above, update!
end

function make_typed_filter(start::Float64)
    cutoff::Float64 = start
    above(x) = x > cutoff
    update!(value::Float64) = (cutoff = value)
    return above, update!
end

values_to_check = rand(4096)
for create in (make_filter, make_typed_filter)
    above, update! = create(0.25)
    @assert above(0.5)
    update!(0.75)
    @assert !above(0.5)
    @assert count(above, values_to_check) == count(>(0.75), values_to_check)
    @show create fieldtypes(typeof(above))
    @code_warntype above(0.5)
    display(@benchmark count($above, $values_to_check))
end
```

Both predicates can still use a box. Follow the read of `cutoff` through
any type assertion to the comparison. Look for an inferred `Bool` return
and compare allocations in `count`. The benchmark excludes construction
and updates. Include them if they matter to the caller. A typed local
converts values on assignment, so check which types the original setter accepts.

## Check special cases before applying low-level changes

- **[Loop annotations](https://docs.julialang.org/en/v1/manual/performance-tips/#man-performance-annotations).**
  Prove every index valid before using `@inbounds`. Check matching axes,
  offsets and empty inputs with `julia --check-bounds=yes`. Use `@simd` only when
  iteration reordering is safe, including for overlapping views and reductions.
- **Floating point.** Check numerical requirements before using `@fastmath`
  or flushing subnormals to zero. Keep checks for nonfinite values outside
  `@fastmath`. Compare with an implementation that omits the macro.
  The `--math-mode=ieee` flag can leave [macro rewrites](https://github.com/JuliaLang/julia/blob/v1.13.5/base/fastmath.jl)
  in place. On Julia 1.13.5, `@fastmath isfinite(Inf)` returns `true` even
  with that flag.
- **Arithmetic.** Consider `abs2(z)` for squared magnitudes and `div`, `fld`
  or `cld` for integer division with the intended rounding. Verify result types
  and extreme values. For allocation-heavy BigInt or BigFloat computations,
  investigate MutableArithmetics.jl when ownership permits reuse.
- **I/O.** Print parts directly to an `IO` stream. For rarely displayed messages,
  `lazy"..."` delays string construction, though interpolated expressions still
  run. For independent remote requests, compare concurrent `remotecall_fetch`
  calls with serial fetching. Check result ordering and error propagation.

### Benchmark concurrent calls to BLAS

When Julia tasks call BLAS, [check both thread counts](https://docs.julialang.org/en/v1/manual/performance-tips/#man-multithreading-linear-algebra).
With one OpenBLAS thread, each Julia thread runs its own call. Higher
OpenBLAS settings use a shared pool. Other backends can behave differently.

Save this as `products.jl` in a benchmark project with BenchmarkTools.
For a standalone run, use a new scratch directory and run
`julia --startup-file=no --project=. -e 'using Pkg; Pkg.add("BenchmarkTools")'`
there first.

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
These shell settings apply only to the commands shown.

```sh
OPENBLAS_NUM_THREADS=1 julia --startup-file=no --project=. --threads=4 products.jl
OPENBLAS_NUM_THREADS=4 julia --startup-file=no --project=. --threads=4 products.jl
```

Measure the entire batch, including scheduling. Repeat with
`n, batch = 1024, 1` to see how a single large product changes the
trade-off. Adapt the sizes and thread counts to the caller and available
cores.

## Verify the change

Compare values, types, axes, input mutation and aliasing against the original.
Cover empty arrays, nonfinite values and signed zero. Use
[`isequal`](https://docs.julialang.org/en/v1/base/base/#Base.isequal) when
signed zeros must compare differently and NaNs should compare equal.

For approximate results, check whether the error bound applies to the
whole array or to each element. Array [`isapprox`](https://docs.julialang.org/en/v1/base/math/#Base.isapprox)
uses a norm by default. Here regrouping additions changes the second
value from `1.0` to `0.0` and still passes the array comparison.

```julia
using LinearAlgebra

x = [1e16, 1e16]
y = [0.0, -1e16]
z = [0.0, 1.0]
original = (x .+ y) .+ z
reordered = x .+ (y .+ z)
@assert original[2] == 1.0 && reordered[2] == 0.0
@assert isapprox(original, reordered; rtol=1e-8, atol=0.0)
@assert !all(isapprox.(original, reordered; rtol=1e-8, atol=0.0))
```

Check axes before broadcasting a comparison because singleton dimensions
can expand. Choose both tolerances from the caller's requirements, including
an absolute tolerance near zero when appropriate. For a package change,
follow [[testing-julia-package]] and run `julia --project -e 'using Pkg; Pkg.test()'`.

Report the Julia version, input, benchmark boundaries, before/after median
time, allocated bytes and allocation counts. Recheck the caller's workload.
If the difference is within run-to-run variation, say so and prefer the
simpler implementation.
