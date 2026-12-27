# Load an optional Julia integration on demand

Use a [package extension](https://pkgdocs.julialang.org/v1/creating-packages/#Behavior-of-extensions)
when a feature needs another package and the core API works without it.
Moving an existing integration can change when its methods become
available. Confirm what callers expect after `using MyPkg` alone.
Check the minimum supported Julia version before migrating. Extensions
require Julia 1.9+. The workspace example below targets Julia 1.13.

## Keep the core independent

Start with the package and test workspace from [[generating-julia-package]]
and [[testing-julia-package]]. This example lets Tables.jl consumers read
`MyPkg.Readings`. Add this type inside `module MyPkg` in `src/MyPkg.jl`.

```julia
"""A sequence of measured values."""
struct Readings{T}
    values::Vector{T}
end
```

Merge these entries into the root `Project.toml`. Keep existing bounds,
dependencies and workspace members. The extension name must match its file
and module. `[weakdeps]` allows a compatibility bound without requiring every
user to install Tables.

```toml
[weakdeps]
Tables = "bd369af6-aec1-5ad0-b16a-f7cc5008161c"

[extensions]
MyPkgTablesExt = "Tables"

[compat]
Tables = "1"
```

Put the [Tables.jl interface](https://tables.juliadata.org/stable/implementing-the-interface/)
in `ext/MyPkgTablesExt.jl`. Keep Tables imports, types in signatures and
macros that require Tables out of the core module. Julia loads the extension
when both packages are loaded. For multiple triggers, all must be loaded.

```julia
module MyPkgTablesExt

using MyPkg: Readings
import Tables

Tables.istable(::Type{<:Readings}) = true
Tables.columnaccess(::Type{<:Readings}) = true
Tables.columns(r::Readings) = (value = r.values,)

end
```

The column shares the original vector. Return a copy if consumers need
independent storage. Avoid manually including the extension file.

## Test both load orders

Add the same Tables UUID to `[deps]` in `test/Project.toml`. Keep the
entries for MyPkg and Test. Resolve from the workspace root. Use separate
processes to check that loading MyPkg alone leaves the extension inactive
and that either import order activates it.

```sh
julia --project -e 'using Pkg; Pkg.resolve()'
julia --startup-file=no --project=test -e '
    using MyPkg
    @assert isnothing(Base.get_extension(MyPkg, :MyPkgTablesExt))
    using Tables
    @assert !isnothing(Base.get_extension(MyPkg, :MyPkgTablesExt))
'
julia --startup-file=no --project=test -e '
    using Tables
    using MyPkg
    @assert !isnothing(Base.get_extension(MyPkg, :MyPkgTablesExt))
'
```

If the extension is already active after importing MyPkg, check whether
another dependency loads Tables. Use `@time_imports` from
[[precompiling-julia-package]] to measure the parent import and the
additional cost of loading Tables. Compare the same usage patterns in
fresh processes before and after the change.

Test the public behavior in `test/runtests.jl` or an independent test file.

```julia
using Test, MyPkg, Tables

@testset "Tables integration" begin
    readings = MyPkg.Readings([2.0, 5.0])
    @test Tables.istable(typeof(readings))
    @test Tables.columntable(readings) == (value = [2.0, 5.0],)
    @test Tables.columns(readings).value === readings.values
end
```

Run `julia --project=test test/runtests.jl` for local iteration and
`julia --project -e 'using Pkg; Pkg.test()'` for the full suite. If an
extension fails to load, inspect its first error and the extension entry in
the shared manifest. Repeat in a fresh process after fixing the cause.

## Check the core as a downstream user

The workspace includes the test dependency. From the package root, try the
checkout in a [temporary environment](https://pkgdocs.julialang.org/v1/environments/#Temporary-environments).

```sh
julia --startup-file=no -e '
    using Pkg
    Pkg.activate(; temp=true)
    Pkg.develop(path=pwd())
    Pkg.status(; mode=Pkg.PKGMODE_MANIFEST)
    using MyPkg
    @assert MyPkg.Readings([1]).values == [1]
    @assert isnothing(Base.get_extension(MyPkg, :MyPkgTablesExt))
'
```

For this example the manifest should omit Tables. If it appears, use
`Pkg.why("Tables")` in the same environment to trace the dependency.
