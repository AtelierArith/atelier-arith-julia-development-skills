---
name: documenting-julia-package
description: 'Use when you add, build, or publish documentation for a Julia package with Documenter.jl: the `docs/` layout, `docs/Project.toml`, `makedocs`/`deploydocs`, `@docs` and docstring blocks, doctests, and GitHub Pages deployment'
---

# Documenting a Julia package with Documenter.jl

[Documenter.jl](https://documenter.juliadocs.org/stable/) builds a single,
cross-linked HTML site from Markdown files plus the package's docstrings, and
publishes it to GitHub Pages. This skill sets up the standard `docs/` layout,
wires doctests so examples cannot go stale, and deploys on CI.

Assume the package is named `MyPkg` and lives at the repository root (see
[[generating-julia-package]] for the package layout). Write docstrings as
described in [[developing-julia-package]].

## Step 1: Create the `docs/` layout

```text
MyPkg/
├── docs/
│   ├── Project.toml   # doc-build environment
│   ├── make.jl        # build script
│   └── src/
│       └── index.md   # landing page (the name is mandatory for HTML output)
├── src/
│   └── MyPkg.jl
└── Project.toml
```

`DocumenterTools.generate` can create this skeleton, but hand-writing it is
simple enough for the default layout.

## Step 2: Set up the doc build environment

**Julia 1.13 development baseline:** add `docs` to the package's `[workspace]`
so the documentation environment resolves together with the package. Include
other development projects such as `test` and `benchmark` in the same list when
they exist:

```toml
[workspace]
projects = ["docs"] # Include "test" or "benchmark" too when those projects exist.
```

Declare Documenter, the local package and anything the examples import
directly in `docs/Project.toml`. Workspace members share a manifest. Each
member needs its own direct dependencies.

```toml
[deps]
Documenter = "e30172f5-a6a5-5a46-863b-614d45cd2de4"
MyPkg = "<UUID from the root Project.toml>"

[sources]
MyPkg = {path = ".."}

[compat]
Documenter = "1"
```

After adding the docs project or editing its dependencies by hand, update
the shared manifest with the workspace root active. On a fresh checkout with
a current manifest, run only the second command.

```sh
julia --project -e 'using Pkg; Pkg.resolve()'
julia --project -e 'using Pkg; Pkg.instantiate(; workspace=true)'
```

Do **not** add Documenter to the package's own `[deps]` — it is a doc-build
dependency, not a runtime one.

## Step 3: Write `docs/make.jl`

```julia
using Documenter, MyPkg

makedocs(;
    sitename = "MyPkg.jl",
    modules = [MyPkg],
    authors = "Your Name",
    pages = ["Home" => "index.md"],
    format = Documenter.HTML(edit_link = nothing, repolink = nothing),
    remotes = nothing,  # Allow a local build without a Git remote.
)
```

- `modules = [MyPkg]` lets Documenter check that the manual includes the
  package's docstrings.
- For a local build without a remote, keep both `format` and `remotes`.
  With only `remotes = nothing`, the default
  [HTML writer](https://github.com/JuliaDocs/Documenter.jl/blob/v1.20.0/src/html/HTMLWriter.jl#L542)
  can still query Git for the edit branch. Omit both lines to restore
  edit, repository and source links when the remote is available.
- Add pages to `pages` as you create the corresponding files under `docs/src/`.
- For publication, add the deployment step in Step 7.

## Step 4: Add docstrings and pages

`docs/src/index.md` is the landing page. Splice docstrings into Markdown with
[`@docs`](https://documenter.juliadocs.org/stable/man/syntax/), one object
per line. Qualify the names so this page also works in isolated test modules.

````markdown
# MyPkg.jl

## Reference

```@docs
MyPkg.greet
```
````

- `@autodocs` includes every docstring in a module; `@contents` builds a
  table of contents; `@index` builds a flat docstring index.
- Link to the docstring with ``[`MyPkg.greet`](@ref)`` and to the section
  with `[Reference](@ref)`.
- Control the sidebar order and grouping with the `pages` argument (shown in
  Step 3) and hide pages with `Documenter.hide`.

## Step 5: Build locally

```sh
julia --project=docs docs/make.jl
```

Output lands in `docs/build/`. Documenter uses pretty URLs
(`src/foo.md` → `foo/index.html`), which browsers do not resolve for local
`file://` paths, so preview over HTTP instead:

```sh
julia -e 'using LiveServer; serve(dir="docs/build")'
# or
python3 -m http.server --bind localhost --directory docs/build
```

Add `docs/build/` to `.gitignore`; never commit build output to the main branch.

## Step 6: Doctests keep examples honest

A `jldoctest` block is executed and its output compared during `makedocs`
(failures are fatal by default). Append this example to `docs/src/index.md` and rebuild to check the output.

````markdown
```jldoctest
julia> using MyPkg

julia> MyPkg.greet()
"Hello"
```
````

- Definitions do not carry between independent blocks. Give blocks the
  same label (`jldoctest mylabel`) to share scope within a page, or use
  `setup = :(...)` for short definitions.
- Prefer deterministic inputs and outputs. If output contains a varying
  address or timing, filter only that part with a block-level `filter` or
  page-level `DocTestFilters`. Check that wrong results still fail.
- Include the owning module in `makedocs`'s `modules` to check docstrings.
  A page's `@meta` setup does not apply to docstrings inserted by `@docs`.

### Run manual examples in package tests

The docs build already runs [doctests](https://documenter.juliadocs.org/stable/man/doctests/).
If `Pkg.test()` should also catch stale examples, follow [[testing-julia-package]].
Merge the Documenter dependency and compatibility bound from Step 2 into
`test/Project.toml`. Keep `Test` and the package itself as direct test
dependencies, as shown in [[testing-julia-package]]; workspace members do not
inherit dependencies from the root project or from each other. For each doctest
run by both commands, include packages imported by the example or its setup in
**both** the docs and test projects.
For example, a doctest that runs `using Tables` needs Tables in both
`[deps]` sections, even if the package lists it as a weak dependency.

Resolve the shared manifest from the workspace root.

```sh
julia --project -e 'using Pkg; Pkg.resolve()'
```

Include this test in `test/runtests.jl` or in an independent test file for
an autodiscovered suite.

```julia
using Test, Documenter, MyPkg

@testset "MyPkg" begin
    doctest(MyPkg)
end
```

By default, `doctest(MyPkg)` checks docstrings and the manual under
`docs/src/`, including the greeting above. Use `manual = false` to check
only docstrings. It skips the greeting in `docs/src/index.md`.

If a test warns `Unable to determine HTML(edit_link = ...)`, check the
test summary and look for a separate `doctest failure` message. In
[Documenter 1.20.0](https://github.com/JuliaDocs/Documenter.jl/blob/v1.20.0/src/doctest.jl#L75-L104),
`doctest(MyPkg)` builds its own configuration and accepts no `format`
keyword. It can run
[`git remote show origin`](https://github.com/JuliaDocs/Documenter.jl/blob/v1.20.0/src/utilities/utilities.jl#L1011-L1027)
even with `JULIA_PKG_OFFLINE=true`. Changing `docs/make.jl` affects the
site build only.

If a test passes directly but fails under ParallelTestRunner, check
page metadata. [Documenter 1.20.0](https://github.com/JuliaDocs/Documenter.jl/blob/v1.20.0/src/doctests.jl)
evaluates `@meta` assignments in `Main`. An import in an
[isolated test module](https://github.com/JuliaTesting/ParallelTestRunner.jl/blob/v2.11.0/src/execute.jl)
can leave `MyPkg` undefined in `Main`. If the page sets
`CurrentModule = MyPkg`, try qualifying the affected `@docs` and `@ref`
names as in Step 4 and removing that assignment. Preserve other page
metadata. Rebuild the site and rerun the workers.

For a manual under `guide/`, use the explicit directory overload from
`test/runtests.jl`. In [Documenter 1.20.0](https://github.com/JuliaDocs/Documenter.jl/blob/v1.20.0/src/doctest.jl),
a string passed as the `manual` keyword can silently skip manual pages.

```julia
doctest(joinpath(@__DIR__, "..", "guide"), [MyPkg])
```

When setting up coverage, verify that a deliberately wrong expected value
in a temporary copy of a manual page fails the test. Restore the correct
value and rerun.

If docstring examples depend on `MyPkg` being in scope, apply the same setup
in both processes. After importing Documenter and MyPkg, place this line
before `makedocs` in `docs/make.jl` and before `doctest` in the test file.

```julia
DocMeta.setdocmeta!(MyPkg, :DocTestSetup, :(using MyPkg); recursive = true)
```

For a quick local check, run the relevant test file in the resolved test
environment. Run the full suite and build the HTML site separately before
merging. Doctest success alone does not check page rendering or links.

```sh
julia --project -e 'using Pkg; Pkg.test()'
julia --project=docs docs/make.jl
```

### If a doctest fails only on the first run

Inspect the evaluated output. If a `using` line shows `Precompiling packages...`
and the same build passes unchanged on a second run, check the cache.
This can happen when a doctest first loads an optional dependency.
Reproduce it in a separate Julia depot or a clean CI run. Leave the
user's cache intact.

If the import just prepares the example, use
[block-level setup](https://documenter.juliadocs.org/stable/man/doctests/#Block-level-setup-and-teardown-code).
For example, change the opening fence to
`` ```jldoctest; setup = :(using Tables) ``.
[Documenter 1.20.0](https://github.com/JuliaDocs/Documenter.jl/blob/v1.20.0/src/doctests.jl)
evaluates setup before capturing output. Keep `julia> using MyPkg, Tables`
in the example if readers need to see the imports.

If the example checks the import itself or the load order matters,
prepare the relevant project with [[precompiling-julia-package]] instead.
Match the bounds settings used by the test process. Rebuild the site
and rerun the full suite. Confirm that a wrong result still fails.

## Step 7: Deploy to GitHub Pages

For publication, append this call after `makedocs` in `docs/make.jl`. Replace
`USER_NAME/MyPkg.jl` with the repository owner and name.

```julia
deploydocs(; repo = "github.com/USER_NAME/MyPkg.jl.git", devbranch = "main")
```

For a same-repository `gh-pages` deployment, run the same build on pull
requests and trusted pushes. Give only the publishing job write access.
Replace `main` with the package's development branch in the workflow and in
`deploydocs`. Keep the package's existing tag filters.

Create `.github/workflows/documentation.yml` with the event filters and
permissions.

```yaml
name: Documentation
on:
  push:
    branches: [main]
    tags: ['v*']
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  check:
    if: github.event_name != 'push'
    uses: ./.github/workflows/build-docs.yml
  publish:
    if: github.event_name == 'push'
    permissions:
      contents: write
    uses: ./.github/workflows/build-docs.yml
```

Put the shared build in `.github/workflows/build-docs.yml`. This example uses
the Julia workspace from Step 2. Keep the existing environment setup for
packages that build documentation outside a workspace.

```yaml
name: Build docs
on:
  workflow_call:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - uses: julia-actions/setup-julia@v3
        with:
          version: '1'
      - uses: julia-actions/cache@v3
        with:
          delete-old-caches: false
      - name: Install dependencies
        shell: julia --color=yes --project {0}
        run: |
          using Pkg
          Pkg.instantiate(; workspace=true)
      - name: Build documentation
        run: julia --color=yes --project=docs docs/make.jl
        env:
          GITHUB_TOKEN: ${{ github.event_name == 'push' && secrets.GITHUB_TOKEN || '' }}
      - run: test -s docs/build/index.html
```

Check that a pull request builds the site and skips publication. After an
authorized merge, verify that the push job succeeds and that the expected
`dev/` or versioned page is available. A successful pull request build alone
cannot confirm that GitHub permits the push to `gh-pages`.

- In the repository's **Settings → Pages**, set the source to the `gh-pages`
  branch (root). Documenter creates the branch on first deploy.
- **Same-repo deploy:** `GITHUB_TOKEN` works and needs `contents: write`. For
  tagged versions, TagBot must also be able to trigger the workflow — configure
  it with an SSH deploy key (see below).
- For deployments that require an SSH key, pass it only to the trusted
  publishing job. Declare it as an optional `workflow_call` secret in the
  shared workflow and expose it only to the Documenter step. Generate it with
  `DocumenterTools.genkeys(user="USER", repo="MyPkg.jl")`, add the public key as
  a write-enabled **Deploy key** on the target repository, and store the
  base64-encoded private key as the `DOCUMENTER_KEY` **repository secret** on
  the repository running the workflow.
- Add the docs badge to `README.md` once deployed:
  `[![](https://img.shields.io/badge/docs-stable-blue.svg)](https://USER.github.io/MyPkg.jl/stable)`.

## Security notes

- `DOCUMENTER_KEY` is an **unencrypted private key** granting write access to
  the target repository. Never print it in logs, paste it into issues, or
  commit it; store it only as an encrypted repository secret. Use the `Secrets`
  tab (not `Variables`) and *repository* secrets (not environment secrets).
- `makedocs` and `doctest` execute the package's code and any code in
  `jldoctest` blocks. Only build documentation for code you trust, and remember
  the doc CI runs that code on every push.

## Pitfalls

- **Missing `index.md`.** HTML output requires `docs/src/index.md`; other pages
  are optional.
- **Docstrings not found.** The owning module must be in `makedocs`'s `modules`,
  and `@docs` resolves names in `Main` unless a `CurrentModule` is set.
- **Missing source links.** Check the Git remote and remove `remotes = nothing`
  once the repository is available.
- **Committing `docs/build/`.** Gitignore it; generated files belong on
  `gh-pages`, which Documenter manages.
- **Unexpected doctest output.** Check for a regression before accepting a
  changed result. For an intentional update, review existing edits before
  running `doctest(MyPkg; fix = true)`. Inspect the resulting diff and
  rerun the tests without `fix`.
- **Unpinned Documenter.** A `[compat]` bound stops a new major release from
  breaking your build unexpectedly.
