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

Run this in a fresh Julia 1.11+ process before and after the edit. Substitute
the actual package name for `MyPkg`. Repeat for relevant submodules.

```sh
julia --startup-file=no --project=. -e '
import MyPkg
for name in sort(names(MyPkg))
    println(name, " exported=", Base.isexported(MyPkg, name),
            " public=", Base.ispublic(MyPkg, name),
            " defined=", isdefined(MyPkg, name))
end
'
```

`names(MyPkg)` includes the module name and both exported and public-only
names. Check `Base.isexported` to distinguish the two. An undefined name
needs investigation for a typo, stale declaration or missing definition.

Inspect the actual declarations and uses. Fixed-string searches work for
names containing punctuation such as `update!` or `@helper`.

```sh
rg -n '^\s*(export|public)\b' src/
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

For a **new supported** function intended for qualified use, consider a
`public` declaration when the minimum Julia version is 1.11 or newer.
Check the package's existing compatibility approach for older versions,
which cannot parse the bare keyword. Leave private helpers unmarked.

## Verify the user's import pattern

Explicit test imports keep working even if a required export disappears.
Exercise the expected consumer behavior in a separate process without those
imports. For this example, check the public call and the helper's status.

```sh
julia --startup-file=no --project=. -e '
using MyPkg
@assert greet("Julia") == "Hello, Julia!"
@assert Base.isexported(MyPkg, :greet)
@assert !Base.ispublic(MyPkg, :greeting_prefix)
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
