---
name: debugging-julia
description: Use when diagnosing Julia exceptions, incorrect results, or crashes from the command line with stack traces, method inspection, JET.jl, and a minimal reproduction.
---

# Debugging Julia code from the CLI

Use a script to isolate the failing call. The examples below follow one
`MethodError` through the runtime trace, dispatch checks and static analysis.
Run each Julia block as a separate script.

## Step 1: Reproduce deterministically

Record the original invocation, then try a fresh process from the project root.

```sh
julia --startup-file=no --project=. script.jl
```

Replace `script.jl` and append the actual arguments.
Keep the original project, Julia version, thread count and working directory
when they matter. If the failure disappears with `--startup-file=no`, compare
with the original startup configuration. Minimize the input while preserving
the same error and relevant stack frame. Reserve interactive breakpoints
for sessions with a human at the terminal.

## Step 2: Capture the full stack trace

Julia prints a stack trace for an uncaught exception. If a handler hides
the original error, capture the [backtrace](https://docs.julialang.org/en/v1/manual/stacktraces/)
inside `catch`. This example deliberately fails so you can confirm the log
contains the original call site and the process exits unsuccessfully.

```julia
scale(x::Real, factor::Real) = x * factor
main() = scale(2.0, "3")

try
    main()
catch err
    @error "Processing failed" exception=(err, catch_backtrace())
    rethrow()
end
```

Use the log while diagnosing a handler. An uncaught `rethrow()` also prints
the exception, so avoid logging it twice in production. To inspect frames
programmatically inside `catch`, use `stacktrace(catch_backtrace())`.

Read the exception and the first relevant application frame. Check the
arguments at that call site and the code that constructed them. For missing
frames, try `--debug-info=2` and temporarily mark the suspect method with
`Base.@noinline` if inlining obscures it. When reporting the failure,
include the exception, the relevant file and line, and how to reproduce it.

## Step 3: Inspect dispatch and inference in a script

Import [InteractiveUtils](https://docs.julialang.org/en/v1/stdlib/InteractiveUtils/)
explicitly in scripts. Bind arguments once so inspection does not repeat
expensive or state-changing expressions. Here the second argument is text
and the method requires a number.

```julia
using InteractiveUtils

scale(x::Real, factor::Real) = x * factor
args = (2.0, "3")
@show typeof.(args) applicable(scale, args...)
display(methods(scale))

args = (2.0, 3)
@assert applicable(scale, args...)
@assert scale(args...) == 6.0
display(@which scale(args...))
@code_warntype scale(args...)
display(@code_typed scale(args...))
display(@code_lowered scale(args...))
```

- `applicable` checks positional dispatch. If it returns false, inspect
  `methods` and the error's closest candidates. Check for a missing method or
  an ambiguity. `@which` needs a unique matching method.
- Splat `args...` to inspect the original two-argument call. Passing `args`
  alone asks about a single tuple argument.
- In a script, display the returned method and code objects explicitly.
  `@code_warntype` prints its analysis directly. Inferred types describe
  possible values. Confirm the actual failure with the original input.

## Step 4: Find potential runtime errors with JET.jl

With JET available in the analysis environment, use [error analysis](https://aviatesk.github.io/JET.jl/stable/jetanalysis/)
to check the failing and expected argument types in a separate script.
Analyze the **caller** when a method is missing. JET needs a unique entry
method to analyze, so pointing it directly at the missing method can make
analysis fail before it produces a report.

```julia
using JET
scale(x::Real, factor::Real) = x * factor
process_factor(factor) = scale(2.0, factor)
@show VERSION pkgversion(JET)
if isdefined(JET, :JET_AVAILABLE) && !JET.JET_AVAILABLE
    @warn "JET analysis unavailable" VERSION
else
    display(@report_call process_factor("3"))
    display(@report_call process_factor(3))
end
```

Expect a missing method for `scale(::Float64, ::String)` and no such report
for the integer. Check that analysis ran on both inputs. Older JET releases
can lack the availability flag. Verify the report against the runtime
reproduction. A clean analysis cannot rule out errors that depend on values.
Loading a package executes top-level code and `__init__`. See
[[profiling-julia-performance]] for tool setup and version support.

## Step 5: Narrow with logging and assertions

When the trace points at a region but not the exact line, add cheap
instrumentation and rerun:

- `@debug "msg" x y` plus `JULIA_DEBUG=MyPkg` to enable it, so noise stays off by
  default.
- `@assert cond "message"` to fail fast at the point where a wrong value first
  appears.
- Run with `julia --check-bounds=yes` to force bounds checks in Julia code
  that uses `@inbounds`. For a package, repeat both the direct test and
  `Pkg.test()` with this flag as shown in [[testing-julia-package]].
- For silent numeric corruption, check `isfinite(x)` / `isnan(x)` at loop
  boundaries.

Remove the instrumentation once the cause is found; do not leave debug prints or
assertions in committed code unless they are genuine invariants.

## Step 6: Minimize and bisect

- Remove unrelated setup and reduce the input to one failing code path.
- For a regression, use a repeatable test with `git bisect` between a known
  good and bad commit in a separate worktree. Keep dependency setup failures
  distinct from the bug. Restore the original revision with `git bisect reset`.
- For a package, add a regression test using [[testing-julia-package]].
  Confirm that the test fails on the original code for the expected reason.
  After the fix, rerun the reproduction and the full suite with
  `julia --project -e 'using Pkg; Pkg.test()'`.
- When presenting the fix, show a small before/after snippet so the user can see
  the change at a glance.

## When the source and behavior disagree

In a fresh process, check `VERSION`, `Base.active_project()` and
`pathof(MyPkg)` after importing the actual package. Verify that the loaded
path points at the intended checkout. For a cache comparison, rerun the
same reproduction with `--compiled-modules=no`. This can slow startup.
`Pkg.precompile()` updates stale caches and leaves valid caches in place.
