---
name: fixing-julia-exports
description: Use when auditing or trimming a Julia package's exports, resolving name collisions, distinguishing public and internal bindings, or letting tests access unexported helpers.
---

# Reviewing Julia package exports

Match the scope of the request. For an audit, report candidates with
evidence and compatibility impact. For a cleanup, keep existing callers
working unless the requested change includes a breaking API change.

## Check the contract before cutting an export

An [exported name](https://docs.julialang.org/en/v1/manual/modules/) is
public and available to callers through `using MyPkg`. On Julia 1.11+,
`public` alone records a supported name that callers can access through
qualification or explicit import.

Choose one declaration per name. An export already marks the binding
public. [Julia 1.12 and later](https://docs.julialang.org/en/v1.12/NEWS/#Language-changes)
reject declaring the same binding with both `export` and `public`.

| Declaration in MyPkg | Public API | Available unqualified via `using MyPkg` |
| --- | --- | --- |
| `export greet` | Yes | Yes, subject to name conflicts |
| `public greet` | Yes | No |
| Neither | No explicit public declaration | No |

**Changing a released export to `public` can break callers.** A script
that relied on `using MyPkg` followed by `greet("Julia")` can fail even
though `MyPkg.greet("Julia")` still works. Check the last released API,
the package's [compatibility policy](https://pkgdocs.julialang.org/v1/creating-packages/),
changelog, documentation, examples and available downstream uses. Absence
of references in the repository cannot establish that a name is unused.

- For a collision in consumer code, narrow that consumer's imports or use
  qualified calls. Avoid changing a shared package for a local conflict.
- For a released export, identify the migration path and coordinate removal
  with the package's breaking-release policy. Keep uncertain exports during
  a compatibility-preserving cleanup.
- For an unreleased helper exposed solely for tests, remove it from the
  export list and import it explicitly in the tests that need it.

## Inventory the public surface

Run this in a fresh Julia 1.10+ process before and after the edit. Substitute
the actual package name for `MyPkg`. Repeat for relevant submodules.

```sh
julia --startup-file=no --project=. -e '
import MyPkg
for name in sort(names(MyPkg))
    api = isdefined(Base, :ispublic) ? Base.ispublic(MyPkg, name) : missing
    println(name, " exported=", Base.isexported(MyPkg, name),
            " public=", api, " defined=", isdefined(MyPkg, name))
end
'
```

On Julia 1.11+, `names(MyPkg)` includes the module name, exports and
public-only names. Use `Base.isexported` to distinguish the two kinds of
declarations. Julia 1.10 lacks the separate public marker. The example
prints `public=missing` there. Check the documentation for supported
qualified names. Investigate undefined names for typos or stale declarations.

Inspect the actual declarations and uses. Fixed-string searches work for
names containing punctuation such as `update!` or `@helper`.

```sh
rg -n '^\s*(export|((Compat\.)?@compat\s+)?public)\b' src/
rg -n -F -- 'greeting_prefix'
```

Read multiline declarations and check reexports, generated names, macros
and extensions. Runtime inspection covers only the modules loaded in that
session.

## Move test-only access into tests

Suppose an unpublished package currently declares
`export greet, greeting_prefix` because a test uses the helper. Keep the
implementation and remove just the accidental export in `src/MyPkg.jl`.

```julia
module MyPkg
export greet
greeting_prefix(name) = "Hello, " * name
greet(name) = greeting_prefix(name) * "!"
end
```

Test public behavior first. If a direct helper test adds useful coverage,
import that name in its test module. For example, `test/runtests.jl` can use

```julia
using Test
using MyPkg: greet, greeting_prefix

@testset "greetings" begin
    @test greet("Julia") == "Hello, Julia!"
    @test greeting_prefix("Ada") == "Hello, Ada"
end
```

Alternatively, use `import MyPkg` and call `MyPkg.greeting_prefix`. For an
internal macro, use `using MyPkg: @helper`. Keep test fixtures under `test/`.

For a **new supported** function intended for qualified use, put the
`public` declaration at module scope when the minimum Julia version is
1.11 or newer. An `if VERSION >= v"1.11"` guard cannot hide that syntax
from the Julia 1.10 parser.

If the package already depends on [Compat.jl](https://github.com/JuliaLang/Compat.jl),
use this macro at module scope. Check the package's lower bounds first.
The macro requires Compat 3.47 or newer in the 3.x series, or 4.10 or
newer in the 4.x series.

```julia
using Compat: @compat
@compat public greeting_style
greeting_style() = :friendly
```

Check `MyPkg.greeting_style()` on each supported version. The marker
takes effect on Julia 1.11+ and leaves the name unexported. On Julia 1.10
the macro has no effect, so document the supported API. Leave private
helpers unmarked.

## Verify the user's import pattern

Explicit test imports keep working even if a required export disappears.
Exercise the expected consumer behavior in a separate process without those
imports. For this example, check the public call and the helper's status.

```sh
julia --startup-file=no --project=. -e '
using MyPkg
@assert greet("Julia") == "Hello, Julia!"
@assert Base.isexported(MyPkg, :greet)
@assert !Base.isexported(MyPkg, :greeting_prefix)
if isdefined(Base, :ispublic)
    @assert !Base.ispublic(MyPkg, :greeting_prefix)
end
'
```

Compare the inventories and confirm that only the intended names changed.
Run the full suite from the package root. For setup and focused local runs,
see [[testing-julia-package]].

```sh
julia --project -e 'using Pkg; Pkg.test()'
```

If the test environment uses [Aqua.jl](https://github.com/JuliaTesting/Aqua.jl),
`using Aqua, MyPkg` followed by `Aqua.test_undefined_exports(MyPkg)` can flag
undefined declarations. This check cannot tell whether an existing caller
relies on a removed export.
