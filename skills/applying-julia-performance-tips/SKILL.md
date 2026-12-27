---
name: applying-julia-performance-tips
description: Use when applying Julia Performance Tips to review or optimize a function or loop, benchmark changes with BenchmarkTools.jl, reduce allocations or investigate type stability, specialization, broadcasting, array access, SIMD, BLAS or I/O.
---

# Applying Julia Performance Tips

Apply the [Julia manual's Performance Tips](https://docs.julialang.org/en/v1/manual/performance-tips/)
to one representative call. Start with the caller's goal and constraints
on accuracy, mutation and memory. Choose the example that matches the cost.

- **Review.** Point to the expression, explain the suspected cost and
  suggest a measurement. For example, `sum(abs2.(x .- c))` can build a
  temporary array. Compare allocated bytes with a mapped reduction.
  Label unmeasured effects as hypotheses.
- **Optimize.** Record a baseline, change one thing and check the result
  against the original before timing. Include work the caller still
  needs, such as copying an input or allocating an independent result.
  Check whether the change meets the caller's goal.

## Decide what to measure

- For slow repeated calls with no known cause, use [[profiling-julia-performance]].
  It covers CPU samples, allocation stacks and line totals in `.mem` files.
  Check the algorithm and the amount of work before tuning an inner loop.
- For a known hot path, match the caller's input types, sizes, layout and
  thread settings. Warm up each variant. For a quick check, run `@time`
  and `@allocated` inside a function. Distinguish the required result
  from temporary storage.
  For surprisingly small timings or allocation counts, [check what the call
  includes](references/trials.md#check-what-the-call-includes).
- For a [local package benchmark](references/package-benchmarks.md), check
  that Julia loads the intended checkout and dependency versions. Use the
  existing benchmark project when available. A fresh temporary environment
  can resolve different versions even when it tracks the same source tree.

### Check startup and diagnostic costs

- Separate startup, `using`, the first call and repeated calls. Investigate
  load and compilation costs in fresh processes with [[precompiling-julia-package]].
  If the first call seems unexpectedly cheap, repeat it in a fresh
  process with `@time @eval f(x)` at the top level. Substitute the
  actual call and remove the diagnostic macros for warm benchmarks.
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
- Check for [deprecated calls](https://docs.julialang.org/en/v1/manual/performance-tips/#Fix-deprecation-warnings)
  with `julia --startup-file=no --depwarn=yes --project=. workload.jl`.
  Substitute the actual script. With warnings enabled, Julia can look
  up the caller on each invocation even when it prints a warning only
  once. Test the suggested replacement on supported Julia versions.
  Restore the caller's warning settings before timing both versions.

## Benchmark a change

Use [BenchmarkTools.jl](https://juliaci.github.io/BenchmarkTools.jl/stable/manual/)
in a benchmark environment. Keep it out of the package's runtime
dependencies. For a standalone check, save this example as `bench.jl`
in a scratch directory. Run it in a temporary environment or
[reuse a benchmark project](#reuse-a-benchmark-project).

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
across samples. A zero can [hide occasional copies](references/trials.md#find-allocations-that-a-trial-can-hide).
Measure branches separately and time a representative batch.

An explicit initial value can change the reduction algorithm on nonempty arrays.
Adapt the zero to the result type. Repeat with representative input sizes.
Match the caller's [Julia options](https://docs.julialang.org/en/v1/manual/command-line-interface/).
Forcing bounds checks can change which reduction runs faster.

Interpolate external inputs with `$`. For a mutating benchmark,
[reset mutable inputs](references/trials.md#reset-mutable-inputs-between-samples)
before each sample. With the vector above,
`@benchmark sort!(v) setup=(v = copy($samples)) evals=1` times one sort
per fresh copy. Use `@benchmark sort!(copy($samples))` if callers pay
for the copy too. Check for shared storage in nested arrays.

A local seeded generator makes inputs repeatable for the same Julia
setup. Save the inputs if they must be
[identical across versions](https://docs.julialang.org/en/v1/stdlib/Random/#Reproducibility).

### Reuse a benchmark project

The [temporary environment](https://pkgdocs.julialang.org/v1/environments/#Temporary-environments)
above lasts for one process. For several standalone examples, start in
a new empty directory outside the package. Run this once in a POSIX shell.

```sh
julia --startup-file=no --project=. -e 'using Pkg; Pkg.add("BenchmarkTools")' &&
JULIA_LOAD_PATH='@:@stdlib' julia --startup-file=no --project=. -e '
    using BenchmarkTools
    @show VERSION Base.active_project() pkgversion(BenchmarkTools)
'
```

Keep `Project.toml` and `Manifest.toml` together. Save one example at
a time there and run its `--project=.` command in a fresh process.
For the reduction, use `julia --startup-file=no --project=. bench.jl`.

By default, Julia's [environment stack](https://docs.julialang.org/en/v1/manual/code-loading/#Environment-stacks)
can load BenchmarkTools from a shared environment even before the
project file named by `Base.active_project()` exists. The `JULIA_LOAD_PATH`
prefix limits the second command to the active project and standard
libraries. Prefix a script command the same way to check its dependencies.
For benchmarks that import a local package, [load the checkout](references/package-benchmarks.md).

## Improve [type inference](https://docs.julialang.org/en/v1/manual/performance-tips/#Type-inference)

- Move hot top-level work into a function. If a setting stays fixed
  during one call, [read the global once](references/specialization.md#read-a-changing-global-once-per-call)
  and pass it as an argument. Use `const` for a stable binding. The
  object it refers to can still mutate.
- Keep generic methods such as `f(x::AbstractVector)` when appropriate. Julia
  can specialize them for concrete inputs. Inspect a container's
  [field and element types](references/specialization.md#separate-a-fields-type-from-its-elements)
  separately. For homogeneous data, choose a suitable concrete element type.
  Capture array and callable types in field parameters. If the callable
  is a type such as `Float64`, [preserve the target with `Type{T}`](references/specialization.md#preserve-a-type-stored-as-a-callable).
- If setup chooses a type at runtime, pass the constructed value to a
  separate [kernel](https://docs.julialang.org/en/v1/manual/performance-tips/#kernel-functions)
  so the loop can specialize after one dispatch. Include setup in the
  benchmark when the caller pays for it.
- Consider [separate methods](https://docs.julialang.org/en/v1/manual/performance-tips/#Break-functions-into-multiple-definitions)
  for behavior that depends on argument types. Compare a branch and
  [two methods in the same search](references/specialization.md#follow-a-small-union-through-a-branch).
  Julia can remove unreachable branches for known types.
- Assert the type of an untyped value only when the caller guarantees it.
  Inside a function, `v = entry::Float64` checks the value and can throw.
  A declaration like `v::Float64 = entry` converts values on assignment
  and can change the result.
- For pass-through `Function`, `Type` or `Vararg` arguments, check
  [specialization in the caller](references/specialization.md#pass-a-callable-through-a-loop).
  Run `using InteractiveUtils` and inspect `Base.specializations(@which f(x))`
  after ordinary calls in a fresh process. Do this before benchmarks,
  `@code_warntype` or `@code_typed`, which can prompt more specialization.
  Try `f(g::G, x) where {G}` when repeated dispatch matters. For
  [variable arguments](references/specialization.md#keep-mixed-arguments-when-specializing-on-length),
  test empty and mixed calls before specializing on length.
  Use [`Val`](references/specialization.md#keep-varying-values-out-of-types) for values
  already known to inference when the compilation cost is justified.
- With `using InteractiveUtils`, inspect `@code_warntype` on real arguments.
  Trace a poorly inferred value to an expensive use.
  [Follow a small union through a branch](references/specialization.md#follow-a-small-union-through-a-branch)
  before changing how missing values are stored. Inspect the
  [accumulator inside the loop](references/specialization.md#keep-the-accumulator-type-stable)
  separately from the return type. Account for promotion and overflow.
  If one branch returns `0`, try `zero(x)` when the caller needs the
  type of `x`. [Check the array produced by `map`](references/numbers.md#check-the-element-type-after-mapping)
  on data that exercises both branches.
- For [closures](references/closures.md), decide which updates must stay
  visible. A `let` binding can ignore later reassignments while sharing a
  mutable object. A typed local converts values on assignment. If you see
  `Core.Box`, inspect the inferred type of the value read from it. On Julia
  1.13+, a recursive closure can call itself via `(@__FUNCTION__)(args...)`.

## Compare [array strategies](https://docs.julialang.org/en/v1/manual/performance-tips/#Memory-management-and-arrays)

- **[Repeated allocation](references/array-benchmarks.md#separate-dynamic-setup-from-buffer-reuse).**
  Measure function barriers and buffer reuse separately. Reuse correctly
  sized, typed outputs with `.=` or a mutating operation. In `y .= A * x .+ b`
  the product can still allocate. Try [`mul!` with a separate output](references/linear-algebra.md#reuse-the-output-of-a-matrix-vector-product).
  Preserve the allocating API for callers that need independent results.
  Check input/output overlap and avoid sharing scratch space between calls
  that can run concurrently.
- **Slicing.** Use a [view](https://docs.julialang.org/en/v1/base/arrays/#Base.view)
  when sharing writes with the parent is appropriate. Keep the parent shape
  and index arrays unchanged while the view is in use. If the caller
  saves the slice, [check what it keeps alive](references/trials.md#check-what-a-small-result-keeps-alive).
  A view can retain the entire parent. `@views` covers slices written directly in
  the annotated expression. Check for extra copies inside called functions.
  Before changing an indexed update, [test repeated indices](references/array-benchmarks.md#check-repeated-indices-before-using-views).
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
  Before applying `@.`, compute any shared total or random draw once.
  Check which assignments mutate a buffer and how often other side
  effects occur.

## Check special cases before applying low-level changes

- **[Loop annotations](https://docs.julialang.org/en/v1/manual/performance-tips/#man-performance-annotations).**
  Prove every access valid before using `@inbounds`, including
  [indices read from another array](references/array-benchmarks.md#validate-indices-read-from-another-array).
  Check matching axes, offsets and empty inputs with
  `julia --check-bounds=yes`. When shape matters, test mismatched
  dimensions with equal lengths too. Restore the
  caller's settings before timing. Use `@simd` only when iteration reordering
  is safe. Check [reduction error](references/numbers.md#check-a-reduction-before-enabling-simd) and overlapping
  views. Use `@simd ivdep` only after ruling out loop-carried memory
  dependencies. In a [packed mask](references/array-benchmarks.md#avoid-concurrent-writes-to-a-packed-mask),
  different indices can share a storage word. Avoid concurrent writes.
- **Floating point.** Check accuracy and nonfinite results before using
  [`@fastmath`](references/numbers.md#check-fast-math-at-different-loop-lengths).
  Even with finite inputs, a reciprocal can overflow. Keep both the
  arithmetic and the check outside the macro when overflow must be
  detected. Compare with code that omits the macro. Test
  [subnormal handling](references/numbers.md#isolate-changes-to-subnormal-handling)
  in a separate process. The setting affects the current thread.
- **Arithmetic.** Consider `abs2(z)` for squared magnitudes and `div`, `fld`
  or `cld` for integer division with the intended rounding. Check result types
  and [extreme values](references/numbers.md#check-arithmetic-shortcuts-at-the-limits).
  For narrow integers, try
  [widening a scalar](references/package-benchmarks.md#avoid-converting-an-entire-input-array)
  before subtraction. Check the promoted type and the range of results.
  When [removing a small array](references/numbers.md#remove-a-tiny-array-without-changing-the-sum)
  from `sum([a, b, c])`, preserve any widening and element conversions.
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
- **Linear algebra.** When Julia tasks call BLAS, record the library,
  Julia thread count and backend thread settings. With OpenBLAS,
  [benchmark the whole batch](references/linear-algebra.md#benchmark-concurrent-calls-to-blas)
  with one BLAS thread and with a shared pool. Give each job its own output.
  If matrix products dominate, [compare backends](references/linear-algebra.md#compare-backends-in-fresh-processes)
  in fresh processes and verify the result against an independent calculation.

## Verify the change

Compare values, types, axes, input mutation and aliasing against the original.
Cover empty arrays, nonfinite values and signed zero. Use
[`isequal`](https://docs.julialang.org/en/v1/base/base/#Base.isequal) when
signed zeros must compare differently and NaNs should compare equal.

For approximate results, check whether the error bound applies to the
whole array or to each element. Array [`isapprox`](https://docs.julialang.org/en/v1/base/math/#Base.isapprox)
uses a norm by default and can
[hide a large error in one element](references/numbers.md#check-the-error-where-it-matters).
Check axes before broadcasting a comparison. Choose tolerances from the
caller's requirements. With a positive `atol`, specify `rtol` too if
relative error is allowed.

For a package change, follow [[testing-julia-package]] and run
`julia --project -e 'using Pkg; Pkg.test()'`.

When reporting measurements, include Julia and BenchmarkTools versions,
inputs and benchmark boundaries. Give median time, estimated bytes and
allocation count before and after. [Check variation between runs](references/trials.md#compare-the-variation-between-runs)
and recheck the caller's workload. If a timing difference is within
that variation, say so. Report any memory savings separately. Prefer
the simpler implementation when neither metric improves.
