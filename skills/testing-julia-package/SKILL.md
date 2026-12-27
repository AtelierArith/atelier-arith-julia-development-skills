---
name: testing-julia-package
description: Use when you set up or run tests for a Julia package, including workspace-based test dependencies, Pkg.test(), focused local runs, and optional parallel test files
---

# Testing a Julia package

Use Julia 1.13 as the development baseline. Keep test-only dependencies in a
workspace project so they are resolved together with the package and share the
root manifest.

## Regression tests for existing packages

Check the supported Julia versions and the existing
[test environment](https://pkgdocs.julialang.org/v1/creating-packages/#Test-specific-dependencies)
before migrating it. Workspaces require Julia 1.12+. On Julia 1.11,
`[sources]` can locate the checkout for a direct run, but the test project
resolves separately. Julia 1.10 ignores both features. Keep a working legacy
test target when needed and run `Pkg.test()` on each supported channel.

For a bug fix, run the new regression case against the original code and
confirm that it fails for the expected reason. Repeat after the fix and
run `Pkg.test()`.

For packages that start services or download models in `__init__`, configure
the package's offline mode before importing it. Exercise requests with a
loopback server on an ephemeral port and close it in `finally`. For streaming
APIs, cover split UTF-8 input, a final record without a newline, service errors
and EOF before the completion marker. Report which external integrations
were simulated.

## Test Julia release channels in GitHub Actions

Use the [setup-julia version selectors](https://github.com/julia-actions/setup-julia)
to follow the latest stable Julia 1.x release (`'1'`) and the current long-term
support release (`'lts'`). Quote the selectors so YAML treats them as strings.

Check the current LTS against the package and test projects, including
standard library bounds, unregistered dependencies and Pkg features such as
`[sources]`. If LTS is outside the supported range, run `'1'` and document
the constraint. Revisit the choice when the LTS release changes.

If only optional test dependencies block LTS, check whether the package already
has CPU or offline test groups. A small CI project can use
`Pkg.develop(path=".")` from the repository root to test the checkout with those
groups. Keep the full `Pkg.test()` setup available. Document the selected groups
and verify their assertions on each channel.

Let `setup-julia` use each runner's native architecture unless the package needs
a specific one. Check Apple Silicon support before requesting x64 on macOS.

For a package supporting both channels, adapt this job under `jobs`.

```yaml
test:
  runs-on: ubuntu-latest
  strategy:
    fail-fast: false
    matrix:
      version: ['1', 'lts']
  steps:
    - uses: actions/checkout@v7
    - uses: julia-actions/setup-julia@v3
      with:
        version: ${{ matrix.version }}
    - run: julia --project -e 'using Pkg; Pkg.test()'
```

Preserve existing platform coverage, minimum-version checks and build steps.
Keep deployments and release uploads in a single job. Run `actionlint` on
the edited workflow and check that each requested channel actually runs the
tests on the pull request. Report any checks that are still pending or skipped.

## Set up the test project

Add `"test"` to the root `Project.toml` workspace list. Keep existing entries
such as `"docs"` and `"benchmark"`. For a new workspace, use

```toml
[workspace]
projects = ["test"]
```

When migrating from `[extras]` and `[targets]`, check what else uses
each dependency of the test target.

- Copy each test-only dependency from the root `[extras]` into `[deps]`
  in `test/Project.toml`. Carry over its
  [compatibility bound](https://pkgdocs.julialang.org/v1/toml-files/#The-%5Bcompat%5D-section)
  under `[compat]` there. Dropping the bound can silently change the
  versions under test.
- Keep root declarations and bounds for runtime and weak dependencies.
  Preserve any extras and constraints needed by other targets.
  A bound in the test project alone does not constrain consumers. For
  a runtime dependency, check the version selected by a separate project
  that uses `Pkg.develop` to load the checkout.

Create `test/Project.toml` and declare the package, `Test`, and every other
package that tests import. Workspace projects do not inherit the root
project's dependencies.

When filling this in, substitute `MyPkg` with the actual package name and UUID
from the root `Project.toml`, and write tests against the package's real public
API.

```toml
[deps]
MyPkg = "<UUID from the root Project.toml>"
Test = "8dfed614-e22c-5e08-85e1-65c5234f0b40"

[sources]
MyPkg = {path = ".."}
```

For a separate helper package in the same repository, consider including
it in the workspace. For example, add `"tools/FixtureRows"` to the root
`projects` list and declare `FixtureRows` with its UUID in the test
`[deps]`. This works without a `[sources]` entry for the helper.

If you use a relative [source path](https://pkgdocs.julialang.org/v1/toml-files/#sources-section)
for the helper, verify `pathof(FixtureRows)` after `using FixtureRows`
on each supported Julia version. During resolution from the root,
Julia 1.12.0 interpreted that helper path relative to the workspace root.
Julia 1.12.7 and 1.13.5 interpreted it relative to `test/`.

After editing the project files, resolve the workspace with the package
root active. This also keeps the local path correct on Julia 1.12.0.

```sh
julia --project -e 'using Pkg; Pkg.resolve()'
```

For a migration, verify the new setup before removing the old test
target and its unused extras. If a package is no longer in the root
`[deps]`, `[weakdeps]` or `[extras]`, remove its root `[compat]` entry
too. Pkg rejects a bound for an undeclared package.

After the migration, resolve and test again. Inspect the active workspace
manifest with `julia --startup-file=no --project=test -e 'using Pkg; Pkg.status(; mode=Pkg.PKGMODE_MANIFEST)'`.
Confirm the file named in the status header exists and check the resolved
versions. If the project maintains [version-specific manifests](https://pkgdocs.julialang.org/v1/toml-files/#Different-Manifests-for-Different-Julia-versions),
repeat on each supported Julia minor release that uses one.

A retained manifest can mask a missing constraint. If the project
supports fresh resolution, check a separate copy without a manifest
and leave the working manifest intact.

On a fresh checkout with a current workspace manifest, install the test
dependencies with `julia --project=test -e 'using Pkg; Pkg.instantiate()'`.
When adding another test dependency, merge it into the existing test
`[deps]` and resolve from the root again. This avoids recording the wrong
checkout path with `Pkg.add` under `--project=test` on Julia 1.12.0.

Create `test/runtests.jl`. This example uses the skeleton from
[[generating-julia-package]]. Replace the assertion for an existing package.

```julia
using Test
using MyPkg

@testset "MyPkg" begin
    @test MyPkg.greet() == "Hello"
end
```

## Run tests

For fast local iteration from the repository root, run the test entry point
directly in the test environment. Resolve the workspace first. A direct run
uses the current working directory and can see packages from the global
environment. Check that `pathof(MyPkg)` points to the checkout. Use
`@__DIR__` for paths relative to a test file.

```sh
julia --project=test test/runtests.jl
```

Run the full package test workflow before merging and in CI.

```sh
julia --project -e 'using Pkg; Pkg.test()'
```

`Pkg.test()` runs `test/runtests.jl` in a fresh process. If only the direct
run passes, check for undeclared imports and working-directory assumptions.
The workspace uses the shared root manifest. Follow the repository's
manifest policy and check for unexpected changes after testing.

For a legacy test environment, `allow_reresolve=false` (Julia 1.9+) makes
`Pkg.test()` fail on compatibility conflicts that would otherwise trigger
another resolution. This option still permits Pkg to create a missing
manifest.

### Diagnose a deprecation seen only in the suite

A direct test run can be silent while `Pkg.test()` reports a deprecated
call. Julia [defaults to `--depwarn=no`](https://docs.julialang.org/en/v1/manual/command-line-interface/).
The [test process on Julia 1.13.5](https://github.com/JuliaLang/Pkg.jl/blob/8c3561a3eb6afbfedf178edb5fb5799071c57b47/src/Operations.jl#L2878)
uses `--depwarn=yes` by default.

To see the warning locally, run
`julia --depwarn=yes --project=test test/runtests.jl`.
For a stack trace, try
`julia --depwarn=error --project -e 'using Pkg; Pkg.test()'`.
This can also fail on a dependency's deprecated call. Identify the
caller, check compatibility and rerun the normal suite after the fix.

### Exercise bounds checks in optimized loops

When changing indexing or `@inbounds`, rerun the relevant cases with
[bounds checks](https://docs.julialang.org/en/v1/devdocs/boundscheck/) forced on.
On Julia 1.13, [`Pkg.test()`](https://pkgdocs.julialang.org/v1/api/#Pkg.test)
inherits the parent process's bounds setting. On
[Julia 1.12.0](https://github.com/JuliaLang/Pkg.jl/blob/v1.12.0/src/Operations.jl#L2046)
and [1.12.7](https://github.com/JuliaLang/Pkg.jl/blob/3bcba13c1f6aab5253ca8db06f76cd305a453a4e/src/Operations.jl#L2248),
Pkg passes `--check-bounds=yes` by default. Make the setting explicit
when comparing a direct workspace run with the package suite.

```sh
julia --check-bounds=yes --project=test test/runtests.jl
julia --check-bounds=yes --project -e 'using Pkg; Pkg.test()'
```

Cover empty inputs, the first and last valid indices and any supported
nonstandard axes. Assert the expected values as well. A wrong index can
still be in bounds. Check shape errors before entering an unchecked loop.
If a forced check fails, fix the indexing assumption and keep a regression
test. Rerun the normal suite and use the caller's usual settings for timing
with [[applying-julia-performance-tips]].

### Diagnose a missing workspace dependency

If tests cannot load `MyPkg` or report that it lacks a dependency, first
check which code imports it. Declare ordinary dependencies used in `src/`
in the package's own `[deps]`. Declare direct test imports in
`test/Project.toml`, even when the package also uses them.

If only the direct run passes, retry it with a narrower search path.
Run this from the package root in a POSIX shell.

```sh
JULIA_LOAD_PATH='@' julia --startup-file=no --project=test test/runtests.jl
```

This restricts [`LOAD_PATH`](https://docs.julialang.org/en/v1/base/constants/#Base.LOAD_PATH)
to the active test project (`@`). With the default search path, `@v#.#`
can supply a package from a shared environment and `@stdlib` can supply
an undeclared standard library such as `Random`.
`--startup-file=no` alone leaves both entries in place.

Keep the prefix local to this command. A session-wide setting of
`JULIA_LOAD_PATH='@'` can hide `Pkg` from later commands. A trailing `:` in
[`JULIA_LOAD_PATH`](https://docs.julialang.org/en/v1/manual/environment-variables/#JULIA_LOAD_PATH)
restores the default entries. After correcting a declaration, resolve
from the root and repeat the direct check and `Pkg.test()`.

If the declarations look right and the shared manifest exists, inspect
the test environment without loading the failing package. This uses
`Base.find_package` and Pkg's experimental
[dependency query](https://pkgdocs.julialang.org/v1/api/#Pkg.dependencies).
Run it from the root with the package name declared in the test project.

```sh
julia --startup-file=no --project=test -e '
    using Pkg
    id = Pkg.project().dependencies["MyPkg"]
    pkg = Pkg.dependencies()[id]
    @show Base.active_project() Base.find_package("MyPkg")
    @show pkg.version pkg.dependencies
'
```

Expect the checkout's `src/MyPkg.jl`, version and runtime dependencies.
Check the exact Julia release and which project changed.

- **Missing manifest entry.** The query can fail if `MyPkg` or `Test`
  is missing from the manifest, even when `Pkg.status` lists the name.
  Resolve from the root. If a migration stops at `All dependencies are pinned`,
  work in a clean copy. Try reapplying an existing
  [version pin](https://pkgdocs.julialang.org/v1/api/#Pkg.pin) on a registered
  direct dependency of the root. Verify that the original versions and pins
  are intact and repeat the query.
- **Missing runtime dependency.** On Julia 1.12.0 and 1.12.7,
  `Pkg.add` at the root can leave the new name out of `pkg.dependencies`
  even when the root import succeeds. `Pkg.instantiate()` can preserve
  the stale entry. Run [`Pkg.resolve()`](https://pkgdocs.julialang.org/v1/api/#Pkg.resolve)
  from the root and repeat the query.
- **Cannot locate the checkout.** On Julia 1.12.0, `Base.find_package`
  can return `nothing` after `Pkg.add` in the test project. Check the package
  entry in the shared manifest. For the layout above, its path should
  be `"."` relative to the root manifest. The `".."` in `test/Project.toml`
  is relative to `test/`. If the manifest has the wrong path and version,
  resolution can fail. In a clean copy, start from the last working
  manifest, keep the new test declaration and resolve from the root.

Review the manifest diff and rerun both test paths.

## Run a focused check

Run a self-contained test file with `julia --project=test path/to/file.jl`.
Replace the path with the relevant file. For a single testset or line on
Julia 1.12+, the optional [TestRunner app in JETLS.jl](https://github.com/aviatesk/JETLS.jl/blob/release/TestRunner/README.md)
can select part of a file.

If `testrunner` is installed, run either command from the package root.
Pass Julia's project option before `--`. The first command selects the
`MyPkg` testset above and the second selects its assertion on line 5.
Adjust the file, name and line to match the actual tests.

```sh
testrunner --project=test -- --verbose test/runtests.jl "MyPkg"
testrunner --project=test -- --verbose test/runtests.jl L5
```

Verify the testset names and totals. A pattern matching nothing can exit
successfully with zero tests, and repeated names can select multiple
testsets. Positional patterns match **any** of the alternatives. To
restrict a name to a line range, add `--filter-lines=4:6` after `--`,
adjusting the range as needed. Run the full `Pkg.test()` workflow above
before merging.

## Optional: run independent test files in parallel

For a large suite of independent files, merge
[ParallelTestRunner.jl](https://juliatesting.github.io/ParallelTestRunner.jl/stable/)
into the existing `[deps]` in `test/Project.toml`.

```toml
[deps]
ParallelTestRunner = "d3525ed8-44d0-4b2c-a655-542cee43accc"
```

Resolve from the workspace root.

```sh
julia --project -e 'using Pkg; Pkg.resolve()'
```

1. Record the current testsets and assertion counts. Move inline tests
  into separate files before replacing `test/runtests.jl`. For the example
  above, move the entire test block, including both imports, into
  `test/cases/greet.jl`.
2. Keep only independent test files under `test/cases/`. Each file must
  import its own dependencies. Keep helper scripts and fixtures outside
  this directory because discovery recurses into subdirectories.
3. Use this entry point in `test/runtests.jl`. Remove manual `include` calls
  that assemble the test suite. If the project already has a directory
  dedicated to test cases, use that path.

```julia
using MyPkg
using ParallelTestRunner: find_tests, runtests

testsuite = find_tests(joinpath(@__DIR__, "cases"))
isempty(testsuite) && error("No files discovered in test/cases")
runtests(MyPkg, ARGS; testsuite)
```

ParallelTestRunner 2.11 defaults to searching the current working directory.
Anchoring discovery to `@__DIR__` prevents a direct run from collecting
`src/`, documentation build scripts or unrelated Julia files.

Compare the lists from both launch paths. Check that each intended test
file appears exactly once. A successful `--list` only verifies discovery.

```sh
julia --project=test test/runtests.jl --list
julia --project -e 'using Pkg; Pkg.test(; test_args=["--list"])'
```

For a focused local check, run a self-contained file directly.

```sh
julia --project=test test/cases/greet.jl
```

ParallelTestRunner runs each file in a separate module. A direct run in
`Main` can hide an implicit dependency on a name in `Main`. For a
Documenter error about `CurrentModule`, check the page metadata with
[[documenting-julia-package]].

Exercise the workers, then check the standard full-suite invocation. Compare
the results with the original suite. If tests depend on execution order,
shared files, ports or mutable global state, isolate those resources before
parallelizing.

```sh
julia --project -e 'using Pkg; Pkg.test(; test_args=["--jobs=4"])'
julia --project -e 'using Pkg; Pkg.test()'
```
