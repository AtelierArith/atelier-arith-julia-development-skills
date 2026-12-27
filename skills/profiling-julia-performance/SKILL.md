---
name: profiling-julia-performance
description: Use when locating Julia runtime bottlenecks, profiling CPU time or allocations, reading .mem files from --track-allocation, or diagnosing dynamic dispatch with Profile, flamegraphs, @trace_dispatch, @code_warntype, JET.jl or AllocCheck.jl.
---

# Profiling Julia performance

For slow imports or first calls, see [[precompiling-julia-package]]. For a
known hot path, see [[applying-julia-performance-tips]] to compare changes.

Start with the [Profile standard library](https://docs.julialang.org/en/v1/manual/profile/).
Use the optional static checks below when a profile points to runtime dispatch
or a particular kernel must avoid allocations. Keep diagnostic packages in
a development environment.

## Locate expensive work

Save this example as `profile.jl`. Replace `workload` and its inputs with a
representative function call. Warm up with the same types and code paths.
For stateful calls, restore the starting state before profiling.

```julia
using Profile

function workload(x, repeats)
    total = 0.0
    for k in 1:repeats
        total += sum(abs2.(x .- k))
    end
    return total
end

x = rand(16_384)
workload(x, 2)
Profile.clear()
@profile workload(x, 2_000)
Profile.print(format=:flat, sortedby=:count)
```

```sh
julia --startup-file=no --project=. profile.jl
```

If the profiler collects few samples, increase the repetitions or input size.
Repeat the run to check that the same functions dominate. A sample includes
the entire call stack, so a high count can come from expensive callees.

- In flat output, use `sortedby=:overhead` to rank locations by samples spent
  in the frame itself. The default display can hide native frames. Add
  `C=true` to investigate time in native libraries or garbage collection.
- For the caller chain, start with `Profile.print(format=:tree)`. Follow the
  path from the entry point into the expensive operation. If the output is
  long, print the same samples with `noisefloor=2.0` to hide rare paths or
  `maxdepth=12` to limit nesting. A depth limit can hide the hot call itself.
  Check the [tree without those limits](https://docs.julialang.org/en/v1/stdlib/Profile/#Profile.print)
  before concluding that a function never appeared.
- For graphical inspection, use [ProfileView.jl](https://github.com/timholy/ProfileView.jl)
  with `ProfileView.view()` or [PProf.jl](https://github.com/JuliaPerf/PProf.jl)
  with `PProf.pprof()` after collecting samples. PProf writes a profile and
  starts a local web interface by default.

## Locate allocations

Append this block to `profile.jl`. Measure inside a function to keep top-level
evaluation overhead out of the allocation profile. The helper calls `f`
several times on the same inputs. Use it for repeatable work or restore any
mutated state before each call.

```julia
function measure(f, x, repeats)
    f(x, repeats)
    result = @time f(x, repeats)
    bytes = @allocated f(x, repeats)
    count = @allocations f(x, repeats)
    Profile.Allocs.clear()
    Profile.Allocs.@profile sample_rate=1.0 f(x, repeats)
    return (; result, bytes, count)
end

before = measure(workload, x, 10)
@show before
records = Profile.Allocs.fetch().allocs
if !isempty(records)
    largest = argmax(a -> a.size, records)
    @show largest.size
    display(largest.stacktrace)
end
```

Follow the largest recorded allocation back to the broadcast in `workload`.
Many smaller allocations elsewhere can cost more in total. On Julia 1.11+,
print the same records before calling `measure` again.

```julia
if VERSION >= v"1.11"
    Profile.Allocs.print(format=:flat, sortedby=:count)
    Profile.Allocs.print(format=:tree)
end
```

In the [allocation report](https://docs.julialang.org/en/v1/stdlib/Profile/#Profile.Allocs.print),
the `Count` column shows recorded bytes attributed to each frame. Locate
large totals in the flat report and trace their callers in the tree.
Adding bytes across stack frames would count the same allocation more
than once.

Use a short run for full tracing. For allocation-heavy programs, lower
`sample_rate` and rerun. Sampling selects events uniformly, so a few large
allocations can be missed. Use `@allocated` for total bytes and
`@allocations` for the event count in separate warmed calls. Recorded
bytes can differ from `@allocated` even at the full sampling rate.

If memory grows while allocations per call stay low, inspect long-lived
results. For example, a small view can keep a large input alive.
Use [`Base.summarysize`](https://docs.julialang.org/en/v1/base/base/#Base.summarysize)
on the cache to estimate the bytes reachable through all entries together.
Compare the result with an empty cache and with the expected data volume.

### Check a change against the same workload

The broadcast in `workload` builds a vector for each `sum`. For this
`Float64` vector, map the operation inside the reduction. Handle empty
input explicitly so the mapped sum has a defined result.

```julia
function workload_reduced(x, repeats)
    isempty(x) && return 0.0
    total = 0.0
    for k in 1:repeats
        total += sum(v -> abs2(v - k), x)
    end
    return total
end

after = measure(workload_reduced, x, 10)
@assert isapprox(after.result, before.result)
@assert workload_reduced(Float64[], 10) == workload(Float64[], 10) == 0.0
@show before after
```

Compare bytes and counts. Inspect the new profile if large allocations
remain. Check rounding against the caller's tolerance. Repeat the CPU
profile with the new function and benchmark both versions with tracing
off using [[applying-julia-performance-tips]]. A single `@time` is a
quick check.

### Read allocation totals by source line

Start with `Profile.Allocs` for allocation sites and their callers.
To investigate a `.mem` report, try
[line tracking](https://docs.julialang.org/en/v1/manual/profile/#Line-by-Line-Allocation-Tracking)
in a writable scratch directory. Save this as `lines.jl`.

```julia
using Profile

function squared_loss(x, center)
    return sum(abs2.(x .- center))
end

x = ones(4096)
squared_loss(x, 0.25)
Profile.clear_malloc_data()
@assert squared_loss(x, 0.25) == 2304.0
```

```sh
julia --startup-file=no --project=. --track-allocation=@ lines.jl
```

- [`--track-allocation=@`](https://docs.julialang.org/en/v1/manual/command-line-interface/)
  selects source files under the current directory. Julia writes
  reports beside the source files on exit. Open the new
  `lines.jl.<pid>.mem` file, where `<pid>` is the process ID.
- Read the cumulative bytes beside `return sum(...)`. The first call
  warms the function. [`Profile.clear_malloc_data()`](https://docs.julialang.org/en/v1/stdlib/Profile/#Profile.clear_malloc_data)
  resets the counters so the total covers one call. Repeat the last
  line to see the total grow. A dash means no count was recorded there.
- For this nonempty input, try `sum(v -> abs2(v - center), x)` on
  the same line. Tracking changes code generation, so confirm the
  result and measure allocations again with tracking off.

## Trace dynamic dispatch on Julia 1.12+

Use [`@trace_dispatch`](https://docs.julialang.org/en/v1/stdlib/InteractiveUtils/#Base.@trace_dispatch)
to investigate a call identified by the profile. Save this as
`dispatch.jl`. Both vectors of predicates contain the same function.
Only their element types differ.

```julia
using InteractiveUtils

is_positive(v) = v > 0

function accepted(predicates, x)
    f = only(predicates)
    n = 0
    for v in x
        if f(v)
            n += 1
        end
    end
    return n
end

choice = only(ARGS)
@assert choice in ("any", "typed")
predicates = choice == "typed" ? [is_positive] : Any[is_positive]
x = collect(-128:128)
counted = @trace_dispatch accepted(predicates, x)
@assert counted == 128
@code_warntype accepted(predicates, x)
```

Run each case in a fresh process **before warming up**. A prior call
can leave the trace empty even if the loop still uses dynamic dispatch.

```sh
julia --startup-file=no --project=. dispatch.jl any
julia --startup-file=no --project=. dispatch.jl typed
```

On standard error, look for a line starting with
`precompile(Tuple{typeof(Main.is_positive),`. In the `any` case, inference
loses the callable type at `only`. Check the inferred type of `f` in
`@code_warntype`. With the typed vector, Julia can resolve the call
inside the loop. The signature of `accepted` can still mention
`is_positive` as the element type of its first argument.

The trace lists signatures in `precompile(...)` form. Hundreds of calls
can produce a single line. Compiler activity can add unrelated lines.
Use a CPU profile to investigate cost. Warm up again and benchmark with
tracing off. For compilation time, see [[precompiling-julia-package]].

## Optional tooling environment

For the JET and AllocCheck examples, run these setup lines and the examples
in the same Julia session. Omit any tool you do not need.

```julia
using Pkg
Pkg.activate(; temp=true)
Pkg.add(["JET", "AllocCheck"])
```

When analyzing a package, make its local checkout available to this
environment with `Pkg.develop(path=".")` from the repository root. Only
load trusted packages because their initialization code runs.

## Investigate unresolved calls with JET

If the question is whether Julia specializes a method during normal use,
inspect the method after the caller runs and before compiler diagnostics.
See the specialization examples in [[applying-julia-performance-tips]].

Use `using InteractiveUtils` and `@code_warntype` on a concrete call. Follow
poorly inferred values to costly uses. A small union can be efficient.
For deeper analysis, [JET.jl](https://aviatesk.github.io/JET.jl/stable/optanalysis/)
can identify calls that inference could not resolve.

```julia
using InteractiveUtils, JET

apply_first(fs, x) = first(fs)(x)
fs = Any[sin]
@code_warntype apply_first(fs, 1.0)
@show VERSION pkgversion(JET)
if isdefined(JET, :JET_AVAILABLE) && !JET.JET_AVAILABLE
    @warn "JET analysis unavailable" VERSION
else
    display(@report_opt apply_first(fs, 1.0))
    display(@report_opt apply_first([sin], 1.0))
end
```

Look for runtime dispatch through the `Any` element. The concrete vector
of functions should remove that report. Check whether the reported call
runs frequently in the profile. For possible exceptions, use `@report_call`
as described in [[debugging-julia]].

Check [JET's Julia compatibility](https://aviatesk.github.io/JET.jl/stable/#Julia-compatibility-and-versioning).
JET 0.9.18 and 0.9.20 lack `JET_AVAILABLE`, so the example checks for the
flag before reading it. If the flag is false or analysis fails, report the
versions and the failure. Only interpret an empty report after confirming
that the analysis ran. If tool dependencies conflict with the project,
analyze the local package from a separate tooling environment.

## Check a kernel with an allocation constraint

[AllocCheck.jl](https://julialang.github.io/AllocCheck.jl/dev/) inspects
generated LLVM code for a particular argument signature. Use it when a
warmed measurement of one branch leaves other paths untested.

```julia
using AllocCheck, Test

select_result(x, save) = save ? copy(x) : x
reuse_input(x) = select_result(x, false)
x = collect(1:4096)
@test reuse_input(x) === x
snapshot = select_result(x, true)
@test snapshot == x && snapshot !== x

reports = AllocCheck.check_allocs(select_result, (typeof(x), Bool))
display(reports)
display(AllocCheck.check_allocs(reuse_input, (typeof(x),)))

@check_allocs checked_result(x, save) = select_result(x, save)
@test_throws AllocCheckFailure checked_result(x, false)
@test checked_result(1, true) == 1
```

- With AllocCheck 0.2.8, look for the `copy` in the report for
  `select_result`. A `Bool` argument permits either branch. The compiler can
  eliminate the copy in `reuse_input`, which always passes `false`.
- `@check_allocs` checks the call before running the body. Even
  `checked_result(x, false)` fails the check for this vector because the
  same signature permits a copy. Copying the integer needs no new buffer.
  Inspect `err.errors` on an `AllocCheckFailure` for details.
- [Load the application's dependencies](https://julialang.github.io/AllocCheck.jl/dev/#The-difference-between-check_allocs-and-@check_allocs)
  in a fresh process before checking. Compare values and storage
  sharing with the unwrapped call. In a Julia 1.10.14 session with
  AllocCheck 0.2.8 and GPUCompiler 2.33.1, adding a more specific
  method after the first check made the original function return a
  copy while the checked wrapper still returned the input.
- By default the check ignores allocations on throwing paths. Use
  `@check_allocs ignore_throw=false` before the definition when those
  paths matter.
- The wrapper can allocate at entry. Wrap the outer kernel or main loop
  so the checking overhead is paid once per call, outside the inner loop.

## Verify the explanation

Confirm the improvement in the original caller. Re-run any relevant static
checks. Report remaining costs and any changes to the workload or measurement
conditions.
