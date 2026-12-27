---
name: developing-julia-package
description: Use when editing an existing Julia package, organizing modules and includes, designing dispatch and public APIs, managing required or weak dependencies and package extensions, writing docstrings, or formatting Julia source.
---

# Develop a Julia package

Read the package's instructions, `Project.toml`, module entry point and
relevant tests first. Identify the existing API and supported Julia versions.
For a fix, reproduce the problem with a focused test before changing the
implementation. Preserve unrelated edits and established conventions.

## Organize a change across files

Use the package's actual name in place of `MyPkg`. The following files form
one small example. In an existing package, integrate the change with its
current module and tests.

Keep the public API and `include` order in `src/MyPkg.jl`. Load definitions
before the methods that use them in signatures. Split substantial code
into focused files within the same module. Introduce a submodule when a
separate namespace serves a purpose.

```julia
module MyPkg

export center_signal, FirstSample, FixedLevel, CenteredSignal

include("baselines.jl")
include("center.jl")

end
```

In `src/baselines.jl`, use types to represent the two choices. Put the
behavior for each choice in its own method.

```julia
"""Use the first sample as the baseline."""
struct FirstSample end

"""Use the supplied real value as the baseline."""
struct FixedLevel{T<:Real}
    value::T
end

function baseline_value(::FirstSample, x)
    isempty(x) && throw(ArgumentError("FirstSample requires a nonempty signal"))
    return first(x)
end

baseline_value(level::FixedLevel, x) = level.value
```

In `src/center.jl`, keep the configuration separate from the computed
result. Give public names docstrings that describe input mutation and
errors. Choose an exception that helps callers recover, such as
`ArgumentError` for an invalid option or `DomainError` for a value outside
the operation's domain. See [[documenting-julia-package]] for doctests.

```julia
"""The chosen baseline and the samples after subtracting it."""
struct CenteredSignal{T,V}
    baseline::T
    values::V
end

"""
    center_signal(x; baseline=FirstSample())

Subtract the baseline from each sample without modifying `x`.
The subtraction follows Julia's promotion and overflow rules.
Pass `FixedLevel(value)` to supply a baseline for an empty signal.
The default `FirstSample()` throws `ArgumentError` for empty input.
"""
function center_signal(x::AbstractVector{<:Real}; baseline = FirstSample())
    level = baseline_value(baseline, x)
    return CenteredSignal(level, x .- level)
end
```

- Julia selects [methods](https://docs.julialang.org/en/v1/manual/methods/)
  by positional argument types. Forward a keyword option to a positional
  helper for dispatch. Methods that differ only in keyword types can
  overwrite each other.
- Use annotations for dispatch and API contracts. Keep generic methods
  where supported. The result's type parameters preserve the actual
  baseline and container types, including promoted element types.
- For an existing symbol-based option, keep its public spelling and
  translate it to the internal representation at the boundary.

## Test behavior through the public API

For workspace setup and the full test workflow, use [[testing-julia-package]].
Add these tests to `test/runtests.jl` for the example.

```julia
using MyPkg
using Test

@testset "center_signal" begin
    x = [2, 5, 1]
    result = center_signal(x)
    @test result.baseline == 2
    @test result.values == [0, 3, -1]

    fixed = center_signal(view(x, 1:2); baseline = FixedLevel(0.5))
    @test fixed.values == [1.5, 4.5]
    @test eltype(fixed.values) === Float64
    @test x == [2, 5, 1]

    samples = UInt8[254, 0, 255]
    shifted = center_signal(samples; baseline = FixedLevel(Int16(first(samples))))
    @test shifted.values == Int16[0, -254, 1]
    @test eltype(shifted.values) === Int16
    @test samples == UInt8[254, 0, 255]

    @test_throws ArgumentError center_signal(Float64[])
    @test isempty(center_signal(Float64[]; baseline = FixedLevel(0.0)).values)
end
```

Check the [arithmetic](https://docs.julialang.org/en/v1/manual/integers-and-floating-point-numbers/#Overflow-behavior)
of narrow integer inputs. For `UInt8` samples, subtracting another
`UInt8` can wrap. The test supplies an `Int16` baseline so every
difference between two byte values fits. Converting the result after
subtraction would be too late. See the package benchmarks in
[[applying-julia-performance-tips]] to compare conversion costs.

Keep internal helpers unexported. If a direct test of a helper adds coverage,
import it explicitly with `using MyPkg: baseline_value`. Review compatibility
with [[fixing-julia-exports]] before changing the existing public API.

## Change dependencies and runtime configuration

- Add dependencies to the project that imports them. Before removing a
  dependency, check which project is active in launch scripts, build steps,
  containers, examples and CI. A server started with `julia --project` may
  depend on a package the library never imports. Preserve that workflow or
  move the caller and its dependency to a dedicated environment together.
- For an optional integration, see the [package extension example](references/package-extensions.md).
  Declare the trigger in `[weakdeps]` and the extension in `[extensions]`.
  Test the core without the trigger, then check both import orders and the
  behavior that consumers use. Keep required dependencies in `[deps]`.
- A top-level `ENV` lookup can capture the build machine's value during
  precompilation. Read configuration in `__init__` for process-specific
  setup or at use time if it can change. Test in a fresh process with a
  different value after precompilation. See [[precompiling-julia-package]].
- Locate costly code with [[profiling-julia-performance]]. For a known hot
  path, compare implementations with [[applying-julia-performance-tips]].
  Check mutation and aliasing when replacing a copy with a view.

## Format and verify the change

Follow the repository's formatter version and configuration. For
[JuliaFormatter.jl](https://juliaeditorsupport.github.io/JuliaFormatter.jl/stable/api/)
2.15, run this check from the package root in a tooling environment
containing the formatter. Adjust the list to the files in scope.

```julia
using JuliaFormatter

files = ["src/MyPkg.jl", "src/baselines.jl", "src/center.jl", "test/runtests.jl"]
format(files; overwrite = false, throw_on_error = true) || error("Formatting required")
```

To apply formatting, use `format(files; overwrite = true, throw_on_error = true)`.
The boolean reports whether files were already formatted. Rerun the
read-only check and review the diff after formatting. Leave unrelated
files untouched.

Use the direct run for local iteration after resolving the workspace.
Run the full suite before merging.

```sh
julia --project=test test/runtests.jl
julia --project -e 'using Pkg; Pkg.test()'
git diff --check
```
