# Benchmark a local Julia package

Run commands from the package root. Prefer the existing benchmark project
and its manifest. Installing only BenchmarkTools in a temporary environment
can leave the package unavailable or load another copy from `LOAD_PATH`.

## Define the measurement

Use the same script and inputs for both revisions in fresh Julia processes.
Check the source path before timing, especially with multiple checkouts.
This example uses `center_signal` from [[developing-julia-package]]. Replace
the package name, source path, call and expected result together.

```julia
using BenchmarkTools, MyPkg
@show VERSION Base.active_project() pkgversion(BenchmarkTools)
@assert samefile(pathof(MyPkg), "src/MyPkg.jl")
signal = collect(1.0:4096.0)
result = MyPkg.center_signal(signal)
@assert result.values == collect(0.0:4095.0)
@assert signal == collect(1.0:4096.0)
display(@benchmark MyPkg.center_signal($signal))
```

This times the call and its result allocation. Input construction, loading
and correctness checks stay outside the measurement. Record the Julia
version, resolved dependencies, thread settings and revision for each run.

Check the manifest path in the [`Pkg.status`](https://pkgdocs.julialang.org/v1/api/#Pkg.status)
output below. Confirm the file exists. Pkg can print the intended path
before the first resolution. A workspace can use `benchmark/Project.toml`
with a manifest at the root. Julia 1.10.8+ prefers a matching
[version-specific manifest](https://pkgdocs.julialang.org/v1/toml-files/#Different-Manifests-for-Different-Julia-versions).
For example, Julia 1.13 can select `Manifest-v1.13.toml` even when
`Manifest.toml` is present.

Use `pkgversion` on other relevant loaded modules too. Compare versions
before attributing a timing change to a source edit.

## Run a one-off comparison

Save the script as `bench.jl` at the package root. If that name is taken,
choose a new name and adjust the include path below. Use
[`Pkg.develop`](https://pkgdocs.julialang.org/v1/api/#Pkg.develop) to track
the checkout in a temporary environment.

```sh
julia --startup-file=no -e '
    using Pkg
    Pkg.activate(; temp=true)
    Pkg.develop(path=pwd())
    Pkg.add("BenchmarkTools")
    Pkg.status(; mode=Pkg.PKGMODE_MANIFEST)
    include("bench.jl")
'
```

The temporary environment resolves its own dependencies. It can select a
different version from the one pinned in the package manifest while leaving
that manifest untouched. In [offline mode](https://pkgdocs.julialang.org/v1/managing-packages/#Offline-Mode),
Pkg chooses among already downloaded versions. Use the package workspace
to share its manifest.

## Keep benchmarks in a Julia 1.12+ workspace

For a maintained suite, add `"benchmark"` to the `projects` list under
[`[workspace]`](https://pkgdocs.julialang.org/v1/toml-files/#Workspaces)
in the root `Project.toml`. Preserve existing members such as `"test"` and `"docs"`.
Save the script in `benchmark/bench.jl`. Merge these entries into
`benchmark/Project.toml` using the package name and UUID from the root.
Declare each direct import there, including any standard libraries the
script uses.

```toml
[deps]
BenchmarkTools = "6e4b80f9-dd63-53aa-95a3-0cdb28fa8baf"
MyPkg = "<UUID from the root Project.toml>"

[sources]
MyPkg = {path = ".."}

[compat]
BenchmarkTools = "1"
```

After editing the projects, run this from the root in a POSIX shell.
Stop if resolution fails. The previous manifest can still load a version
that no longer satisfies `[compat]`.

```sh
julia --project -e 'using Pkg; Pkg.resolve()' &&
julia --startup-file=no --project=benchmark -e 'using Pkg; Pkg.status(; mode=Pkg.PKGMODE_MANIFEST)' &&
JULIA_LOAD_PATH='@' julia --startup-file=no --project=benchmark benchmark/bench.jl
```

The last command restricts Julia's [environment stack](https://docs.julialang.org/en/v1/manual/code-loading/#Environment-stacks)
to the benchmark project. Without that prefix, `using BenchmarkTools`
can succeed through a shared environment and `using Random` through
`@stdlib`. If an import fails, check `[deps]` in `benchmark/Project.toml`.
A different workspace member may have added the package to the shared
manifest. Leave the prefix off the first two commands so they can load
`Pkg`.

Review the manifest diff for changes to runtime dependencies. Keep
BenchmarkTools out of those dependencies. Verify the package with
[[testing-julia-package]] and `julia --project -e 'using Pkg; Pkg.test()'`.

### If the new dependency is missing after resolution

Check for a BenchmarkTools entry with a version in the selected manifest.
Pkg can list the name alone before resolving it. When migrating a fully
pinned manifest from Julia 1.10 or 1.11, `Pkg.resolve()` can report
`All dependencies are pinned` and exit successfully without adding the
workspace dependencies.

In a clean copy, try reapplying an **existing** version
[pin](https://pkgdocs.julialang.org/v1/api/#Pkg.pin) on a registered direct
dependency of the root. For example, if OffsetArrays is already pinned,
run the following from the root.

```sh
julia --startup-file=no --project=. -e 'using Pkg; Pkg.pin("OffsetArrays")'
```

Check that the project files, original versions and pins are intact.
Verify the manifest points to the checkout and includes the new
dependencies. Rerun the benchmark and package tests.

## Avoid converting an entire input array

First establish the required arithmetic. With the example package,
centering `UInt8[254, 0, 255]` in `UInt8` wraps the second difference
to `2`. Converting the result afterward cannot recover `-254`.

For a signed result from a dense `UInt8` vector, compare converting all
the samples up front with supplying a signed baseline. Each difference
fits in `Int16`. Both implementations should return the same baseline
and values, and preserve the error on empty input.

Use this block as `bench.jl` with either setup above. Both paths include
the cost of constructing the result. On empty input the second function
delegates to the first to preserve its error.

```julia
using BenchmarkTools, MyPkg
@show VERSION Base.active_project() pkgversion(BenchmarkTools)
@assert samefile(pathof(MyPkg), "src/MyPkg.jl")

widen_samples(x::Vector{UInt8}) = MyPkg.center_signal(Int16.(x))

function widen_baseline(x::Vector{UInt8})
    isempty(x) && return widen_samples(x)
    level = MyPkg.FixedLevel(Int16(first(x)))
    return MyPkg.center_signal(x; baseline = level)
end

samples = repeat(UInt8[254, 0, 255, 1], 16_384)
expected = widen_samples(samples)
actual = widen_baseline(samples)
@assert typeof(actual) === typeof(expected)
@assert actual.baseline === expected.baseline === Int16(254)
@assert eltype(actual.values) === Int16
@assert actual.values == expected.values
@assert actual.values[1:4] == Int16[0, -254, 1, -253]
display(@benchmark widen_samples($samples))
display(@benchmark widen_baseline($samples))
```

Include the conversion in each measurement. Check the returned element
type and the input range again before applying this to other types.
