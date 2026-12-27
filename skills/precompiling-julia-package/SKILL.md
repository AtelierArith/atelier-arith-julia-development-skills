---
name: precompiling-julia-package
description: Use when diagnosing Julia package loading, first-call latency (TTFL or TTFX), slow precompilation, invalidations, or choosing and verifying PrecompileTools.jl workloads.
---

# Reducing Julia package latency

Measure the part of the workflow that users wait for. A package can load
quickly and still spend time compiling a method on its first call. A workload
can reduce that cost while increasing precompilation time and cache size.
Use the project's supported Julia version. These examples target Julia 1.13.

## Separate loading, compilation and execution

Use a representative public call from the user's project. For a minimal
example, start with the package layout in [[generating-julia-package]] and
use this `src/MyPkg.jl` before adding any workload.

```julia
module MyPkg

energy(x) = sum(abs2, x)

end
```

From the package root, finish pending [precompilation](https://pkgdocs.julialang.org/v1/api/#Pkg.precompile)
before timing loads with an up-to-date cache.

```sh
julia --startup-file=no --project=. -e 'using Pkg; Pkg.precompile()'
```

Measure in fresh processes. Keep these timers at the top level. Each run
reports elapsed seconds for `using` (TTFL), the first execution (TTFX) and
one repeated call. Adjust the inputs and assertion together. Restore input
state between calls for mutating APIs.

Run this block as a unit in a POSIX shell. The subshell stops on the
first failure so a later success cannot hide it. If a run fails, fix
the cause and start a new set of three measurements.

```sh
(
  for run in 1 2 3; do
    printf 'Run %s\n' "$run"
    julia --startup-file=no --project=. -e '
        load_time = @elapsed using MyPkg
        x = [1.0, -2.0, 3.0]
        first_time = @elapsed result = MyPkg.energy(x)
        warm_time = @elapsed again = MyPkg.energy(x)
        @assert result == again == 14.0
        through_first = load_time + first_time
        @show load_time first_time through_first warm_time
    ' || exit "$?"
  done
)
```

- **Slow load.** Inspect imports and initialization with `@time_imports`.
  Check expensive dependencies, work in `__init__` and recompilation. A
  workload for `energy` may have little effect on these costs.
  For an optional dependency, see [[developing-julia-package]] for package
  extensions. Measure both the core import and first use of the integration.
- **Slow first call.** Check what Julia compiles while executing the actual
  call. Capture a separate trace because tracing affects timings. Loading
  alone misses methods first reached inside the call.
- **Slow repeated calls.** Use [[profiling-julia-performance]] to investigate
  the workload and [[applying-julia-performance-tips]] to benchmark changes.
  Repeat measurements to estimate steady-state runtime reliably.
- **Slow installation or precompilation.** Use `Pkg.precompile(; timing=true)`
  when packages need rebuilding. An up-to-date cache can skip the work.
  Measure setup costs separately from interactive latency.

```sh
julia --startup-file=no --project=. -e 'using InteractiveUtils; @time_imports using MyPkg'
julia --startup-file=no --project=. --trace-compile=stderr --trace-compile-timing \
  -e 'using MyPkg; MyPkg.energy([1.0, -2.0, 3.0])'
```

The [Julia latency guide](https://docs.julialang.org/en/v1/manual/performance-tips/#Reducing-package-loading-time)
explains import timings and tracing. Use the relevant signatures and
compilation times to select a small workload. Measure the user's normal
startup and import order as well if they affect the result.

### Check for compilation outside the timer

If a trace shows compilation but the first call looks cheap, check
where the timer starts. A helper containing `@timed MyPkg.energy(x)`
can compile the call before starting its timer. In a fresh process,
[delay evaluation](https://docs.julialang.org/en/v1/manual/performance-tips/#Reducing-time-to-first-plot-etc.)
with `@eval`. This example uses the
[`compile_time` field](https://docs.julialang.org/en/v1/base/base/#Base.@timed)
available on Julia 1.11+.

```sh
julia --startup-file=no --project=. -e '
    using MyPkg
    x = [1.0, -2.0, 3.0]
    initial = @timed @eval MyPkg.energy(x)
    repeated = @timed @eval MyPkg.energy(x)
    @assert initial.value == repeated.value == 14.0
    @show initial.time initial.compile_time repeated.time repeated.compile_time
'
```

Here `@eval` looks up `x` in the current module. Moving this probe
inside a function with its own `x` can silently time a different input.
Compare the same probe before and after adding a workload. Evaluation
itself costs time. For steady-state speed, benchmark the original call
without `@eval`.

### Investigate time spent building the cache

If `Pkg.precompile(; timing=true)` identifies a slow package, inspect the
[methods compiled during precompilation](https://docs.julialang.org/en/v1/manual/performance-tips/#Reducing-precompilation-time).
Run this in a fresh process when the package needs rebuilding. Replace
`MyPkg` with the package name. The setting is internal to Julia and this
example targets Julia 1.13.

```sh
julia --startup-file=no --project=. -e '
    using Pkg
    Base.PRECOMPILE_TRACE_COMPILE[] = "stderr"
    Pkg.precompile("MyPkg"; timing=true, strict=true)
'
```

Compare expensive signatures with the first-call trace. For example, after
adding the workload below, check whether compilation of
`MyPkg.energy(::Vector{Float64})` moved from first use to precompilation.
An up-to-date cache can leave this trace empty. Repeat timings with tracing
off to check the effect on both precompilation and first use.

## Precompile a representative call

If compilation dominates first use, follow the [PrecompileTools.jl guide](https://julialang.github.io/PrecompileTools.jl/stable/).
Declare PrecompileTools in the package's own dependencies because the
package imports the macros.

```sh
julia --startup-file=no --project=. -e 'using Pkg; Pkg.add("PrecompileTools")'
```

In a workspace on Julia 1.12.0 or 1.12.7, adding PrecompileTools can
leave the package's dependency list stale in the shared manifest. Run
`julia --project -e 'using Pkg; Pkg.resolve()'` from the root and review
the diff. If the root import works but the test process still cannot
load the package, check the dependency graph with [[testing-julia-package]].

In an existing package, add the import and place the workload after the
relevant definitions. Here is the complete `src/MyPkg.jl` for this example.

```julia
module MyPkg
using PrecompileTools: @setup_workload, @compile_workload

energy(x) = sum(abs2, x)

@setup_workload begin
    x = [1.0, -2.0, 3.0]
    @compile_workload begin
        energy(x)
    end
end

end
```

- Place the macros at module scope after the needed definitions. Avoid
  wrapping `@compile_workload` in a function or a `do` block. Run the target
  call inside it before other top-level code has inferred the same paths.
- Keep input construction in `@setup_workload` and the calls worth caching
  in `@compile_workload`. Match argument types, shapes that change dispatch
  and relevant branches. Use small deterministic inputs.
- Precompilation executes the workload. Avoid network requests, writing
  files, starting services or changing user state. A thrown exception can
  fail precompilation. Fix the failure or remove the problematic call.

## Verify the trade-off

After editing the workload, check precompilation in strict mode to surface
errors across dependencies. Inspect the failing package and original stack
trace if the command fails.

```sh
julia --startup-file=no --project=. -e 'using Pkg; Pkg.precompile(; strict=true, timing=true)'
```

Repeat the same fresh-process measurements and trace. Verify that the
package loads, the intended calls return the expected values and the
relevant compilation cost fell. For a package change, follow
[[testing-julia-package]] and run `julia --project -e 'using Pkg; Pkg.test()'`.

For a caller that imports the package and immediately calls `energy`,
compare `through_first` across runs. It adds the two times within each
process, excluding startup and input preparation. A faster first call
can come with a slower import. If the first load after precompilation
stands out, report it separately.

Report the Julia version, representative signature, run-to-run spread and
before/after load, first-call and repeated-call timings. Include any material
precompilation or cache cost. If the change has no reproducible benefit,
check input types, workload placement and preferences that disable workloads.
Remove speculative additions.

### If docs or tests still precompile packages

Check which project is active and which packages appear in the log.
A shared workspace manifest can include dependencies used only by
`docs` or `test`.

[`Pkg.precompile(; workspace=true)`](https://pkgdocs.julialang.org/v1/api/#Pkg.precompile)
requests the whole workspace. Check the exact Julia release. In a test
workspace on [Julia 1.12.7](https://github.com/JuliaLang/julia/blob/v1.12.7/base/precompilation.jl),
that command at the root prepared the package but skipped dependencies
unique to `docs` and `test`. On Julia 1.12.0, 1.13.1 and 1.13.5 it
prepared both members in the same layout.

To prepare a specific member, activate it directly after resolving the
workspace. From the root, run the command for the project you need.

```sh
julia --project=docs -e 'using Pkg; Pkg.precompile()'
julia --project=test -e 'using Pkg; Pkg.precompile()'
```

Match the Julia version and flags used by the target process. For example,
a run with forced bounds checks can require a separate cache. Use
`julia --check-bounds=yes --project=test -e 'using Pkg; Pkg.precompile()'`
for that setting. Rerun the original command and check the log. For a
failure caused by output captured in a doctest, see [[documenting-julia-package]].

### If another import causes recompilation

Call the affected function before and after the extra import. Compare
fresh-process traces with and without that import. Look for `# recompile`
on the relevant signature in the output of
`--trace-compile=stderr --trace-compile-timing`. A new method can invalidate
code compiled under earlier dispatch assumptions. The cost of recompiling
that code matters if the workload uses it again.

Use [SnoopCompile's invalidation trees](https://juliadebug.github.io/SnoopCompile.jl/stable/tutorials/invalidations/)
to identify the new method and the callers it affected. To see the effect
in isolation, save this example as `invalidation.jl`.

```julia
using SnoopCompileCore: @snoop_invalidations

struct Reading
    value::Float64
end

score(x::Reading) = x.value
first_score(xs) = score(first(xs))
xs = Any[Reading(2.0)]
@assert first_score(xs) == 2.0

changes = @snoop_invalidations begin
    score(::Missing) = NaN
end
@assert first_score(xs) == 2.0

using SnoopCompile: invalidation_trees
display(invalidation_trees(changes))
```

Run the script in a temporary tooling environment. Repeat in a new
process with `xs = [Reading(2.0)]`.

```sh
julia --startup-file=no -e '
    using Pkg
    Pkg.activate(; temp=true)
    Pkg.add(["SnoopCompileCore", "SnoopCompile"])
    include("invalidation.jl")
'
```

On Julia 1.13 with SnoopCompile 3.2, adding `score(::Missing)` can
invalidate `first_score(::Vector{Any})`. A vector of `Reading` makes
the element type known and can avoid this invalidation. Preserve support
for heterogeneous data when the caller needs it.

For a real package, use a tooling environment with the relevant packages.
Warm the affected call, then record the actual import with
`changes = @snoop_invalidations using AddOn`, replacing `AddOn` with
the package under investigation. Load SnoopCompileCore before recording
and SnoopCompile afterward. Compare the tree with the first-call trace
and confirm that the affected code contributes to the delay.

Look for imprecise types in the affected caller or overly broad methods in
the new import. Preserve the public API and retest the same load order.
Consider `@recompile_invalidations` around the responsible imports in a
startup package with a known package set only after confirming invalidations.
Measure with that same set and order before keeping the change.
