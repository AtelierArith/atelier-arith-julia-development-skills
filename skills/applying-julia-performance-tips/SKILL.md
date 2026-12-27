---
name: applying-julia-performance-tips
description: Use when applying the Julia manual's Performance Tips to review or optimize a known hot path, including type stability, specialization, captured variables, function barriers, preallocation, views, broadcast fusion, memory order, SIMD, BLAS threading, I/O and distributed calls.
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

## Benchmark a change

Use [BenchmarkTools.jl](https://juliaci.github.io/BenchmarkTools.jl/stable/manual/)
in a benchmark environment. Keep it out of the package's runtime
dependencies. For a standalone check, save this example as `bench.jl`
and run it in a temporary environment.

```sh
julia --startup-file=no -e 'using Pkg; Pkg.activate(; temp=true); Pkg.add("BenchmarkTools"); include("bench.jl")'
```

Here `sum` consumes a temporary array. Try doing the transformation during
the reduction. This example assumes a dense `Float64` array and a `Float64`
center. Check empty inputs and allow for rounding if the order changes.

```julia
using BenchmarkTools, Random

materialized(x, c) = sum(abs2.(x .- c))
with_initial(x, c) = sum(v -> abs2(v - c), x; init=0.0)
guarded(x, c) = isempty(x) ? 0.0 : sum(v -> abs2(v - c), x)

samples = rand(Xoshiro(42), 65_536)
center = 0.25
for input in (samples, Float64[])
    expected = materialized(input, center)
    @assert with_initial(input, center) ≈ expected
    @assert guarded(input, center) ≈ expected
end

display(@benchmark materialized($samples, $center))
display(@benchmark with_initial($samples, $center))
display(@benchmark guarded($samples, $center))
```

Compare median time and allocation estimates. With BenchmarkTools 1.8.0,
a trial keeps the smallest byte count and the smallest allocation count
across samples. A zero can [hide occasional copies](references/trials.md).
Measure branches separately and time a representative batch.

An explicit initial value can change the reduction algorithm on nonempty arrays.
Adapt the zero to the result type. Repeat with representative input sizes.
Match the caller's [Julia options](https://docs.julialang.org/en/v1/manual/command-line-interface/).
Forcing bounds checks can change which reduction runs faster.

Interpolate external inputs with `$`. For a mutating benchmark, reset state
per sample. With the vector above, `@benchmark sort!(v) setup=(v = copy($samples)) evals=1`
times one sort per fresh copy. Use `@benchmark sort!(copy($samples))` if
callers pay for the copy too. A local seeded generator makes inputs
repeatable for the same Julia setup. Save the inputs
if they must be [identical across versions](https://docs.julialang.org/en/v1/stdlib/Random/#Reproducibility).

## Improve [type inference](https://docs.julialang.org/en/v1/manual/performance-tips/#Type-inference)

- Move hot top-level work into a function. Pass changing globals as arguments.
  Use `const` for a stable binding. The object it refers to can still mutate.
- Keep generic methods such as `f(x::AbstractVector)` when appropriate. Julia
  can specialize them for concrete inputs. Inspect a container's
  [field and element types](references/specialization.md#separate-a-fields-type-from-its-elements)
  separately. For homogeneous data, choose a suitable concrete element type.
  Capture the actual array and callable types in fields, as in this example.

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
- For pass-through `Function`, `Type` or `Vararg` arguments, check
  [specialization in the caller](references/specialization.md#pass-a-callable-through-a-loop).
  Run `using InteractiveUtils` and inspect `Base.specializations(@which f(x))`
  after ordinary calls in a fresh process. Do this before benchmarks,
  `@code_warntype` or `@code_typed`, which can prompt more specialization.
  Try `f(g::G, x) where {G}` when repeated dispatch matters. Use
  [`Val`](references/specialization.md#keep-varying-values-out-of-types) for values
  already known to inference when the compilation cost is justified.
- With `using InteractiveUtils`, inspect `@code_warntype` on real arguments.
  Trace a poorly inferred value to an expensive use. Small unions can be
  efficient. Choose an accumulator that handles promotion and overflow, and
  use `zero(x)` for a branch that must return the same numeric type as `x`.
- For [closures](references/closures.md), decide which updates must stay
  visible. A `let` binding can ignore later reassignments while sharing a
  mutable object. A typed local converts values on assignment. If you see
  `Core.Box`, inspect the inferred type of the value read from it. On Julia
  1.13+, a recursive closure can call itself via `(@__FUNCTION__)(args...)`.

## Compare [array strategies](https://docs.julialang.org/en/v1/manual/performance-tips/#Memory-management-and-arrays)

- **[Repeated allocation](references/array-benchmarks.md#separate-dynamic-setup-from-buffer-reuse).**
  Measure function barriers and buffer reuse separately. Reuse correctly
  sized, typed outputs with `.=` or a mutating operation such as `mul!`
  where supported. Preserve the allocating API for callers that need an
  independent result. Check input/output overlap and avoid sharing scratch
  space between concurrent calls.
- **Slicing.** Use a [view](https://docs.julialang.org/en/v1/base/arrays/#Base.view)
  when sharing writes with the parent is appropriate. Keep the parent shape
  and index arrays unchanged while the view is in use. A retained view can
  keep the entire parent alive. `@views` covers slices written directly in
  the annotated expression. Check for extra copies inside called functions.
  For repeated scans, [compare a view with one copy](references/array-benchmarks.md#compare-a-view-with-a-copy).
- **[Traversal](references/array-benchmarks.md#match-loop-order-to-storage).**
  Start with `eachindex` for elementwise loops. For a dense Julia matrix,
  vary the first index in the inner loop using `axes(A, 1)`. Check strides
  for views and transposes. A lazy transpose can reverse the best loop order.
- **[Small fixed shapes](https://docs.julialang.org/en/v1/manual/performance-tips/#Consider-StaticArrays.jl-for-small-fixed-size-vector/matrix-operations).**
  Try StaticArrays.jl for a small operation whose shape is known in advance.
  Keep the batch size dynamic. Include conversions in the timed work and
  measure compilation and import costs separately. Try the
  [3D cross product example](references/array-benchmarks.md#try-a-fixed-size-inner-operation).
- **Broadcasting.** Fuse elementwise work to remove intermediates. If a costly
  expression is constant along an expanded axis,
  [compare fusion with caching](references/array-benchmarks.md#measure-both-directions-of-broadcast-fusion).
  Preserve evaluation counts for random draws and other side effects.

## Check special cases before applying low-level changes

- **[Loop annotations](https://docs.julialang.org/en/v1/manual/performance-tips/#man-performance-annotations).**
  Prove every index valid before using `@inbounds`. Check matching axes,
  offsets and empty inputs with `julia --check-bounds=yes`. Restore the
  caller's settings before timing. Use `@simd` only when iteration reordering
  is safe. Check [reduction error](references/numbers.md#check-a-reduction-before-enabling-simd) and overlapping
  views. Use `@simd ivdep` only after ruling out loop-carried memory
  dependencies.
- **Floating point.** Check numerical requirements before using `@fastmath`
  or flushing subnormals to zero. Keep checks for nonfinite values outside
  `@fastmath`. Compare with an implementation that omits the macro.
  The `--math-mode=ieee` flag can leave [macro rewrites](https://github.com/JuliaLang/julia/blob/v1.13.5/base/fastmath.jl)
  in place. On Julia 1.13.5, `@fastmath isfinite(Inf)` returns `true` even
  with that flag. Test [subnormal handling](references/numbers.md#isolate-changes-to-subnormal-handling)
  in a separate process. The setting affects the current thread.
- **Arithmetic.** Consider `abs2(z)` for squared magnitudes and `div`, `fld`
  or `cld` for integer division with the intended rounding. Verify result types
  and extreme values. For narrow integers, try
  [widening a scalar](references/package-benchmarks.md#avoid-converting-an-entire-input-array)
  before subtraction. Check the promoted type and the range of results.
  For allocation-heavy BigInt or BigFloat computations,
  investigate MutableArithmetics.jl when ownership permits reuse.
  The [BigInt example](references/numbers.md#reuse-a-private-bigint-accumulator) measures a private
  accumulator and a reusable product buffer separately.
- **[I/O](references/io.md).** Try printing parts directly to a stream.
  Compare the emitted text using the caller's settings. `lazy"..."` defers
  formatting but evaluates expressions immediately. Keep expensive debug
  calculations inside `@debug` so early filtering can skip them.
- **[Remote calls](https://docs.julialang.org/en/v1/manual/performance-tips/#Optimize-network-I/O-during-parallel-execution).**
  For independent requests, compare sequential calls, separate fetches
  and concurrent `remotecall_fetch` calls with the same data placement.
  Measure the whole batch. The [worker example](references/io.md) checks
  input order and shows how the caller receives failures.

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
uses a norm by default and can
[hide a large error in one element](references/numbers.md#check-the-error-where-it-matters).
Check axes before broadcasting a comparison. Choose relative and absolute
tolerances from the caller's requirements, especially near zero.
For a package change,
follow [[testing-julia-package]] and run `julia --project -e 'using Pkg; Pkg.test()'`.

Report the Julia and BenchmarkTools versions, inputs and benchmark
boundaries. Give the median time, estimated bytes and allocation count
before and after the change. Recheck the caller's workload. If the
difference is within run-to-run variation, say so and prefer the simpler
implementation.
