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

Declare Documenter and the local package in `docs/Project.toml`. Workspace
projects do not inherit the root package's dependencies:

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
the shared manifest from the repository root. On a fresh checkout with a
current manifest, run only the second command.

```sh
julia --project=docs -e 'using Pkg; Pkg.resolve()'
julia --project=docs -e 'using Pkg; Pkg.instantiate(; workspace=true)'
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
- When Documenter can detect the Git remote, omit the `format` and `remotes`
  lines to restore the default edit, repository and source links.
- Add pages to `pages` as you create the corresponding files under `docs/src/`.
- For publication, add the deployment step in Step 7.

## Step 4: Add docstrings and pages

`docs/src/index.md` is the landing page. Splice docstrings into Markdown with
`@docs` (one object per line), and use `@meta` to set the module for a page:

````markdown
# MyPkg.jl

```@meta
CurrentModule = MyPkg
```

## Reference

```@docs
greet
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

- Definitions do not carry between blocks; give blocks the same label
  (`jldoctest mylabel`) to share scope, or use `setup = :(...)` for short
  definitions.
- Filter non-deterministic output (timings, addresses, versions) with
  `filter = r"..." => s"..."` or a page-level `DocTestFilters` in an `@meta`
  block.
- Doctests inside docstrings run only if their module is listed in `modules`.
- Update outdated doctests deliberately with `doctest(MyPkg; fix = true)` (or
  `makedocs(; doctest = :fix)`), then review the diff before committing.

To run doctests as part of the normal test suite, add Documenter to the test
project (see [[testing-julia-package]]) and call `doctest` in
`test/runtests.jl`; it behaves like a `@testset`:

```julia
using Test, Documenter, MyPkg

@testset "MyPkg" begin
    doctest(MyPkg; manual = false)  # manual = false checks docstrings only
end
```

Run it with the other tests (see [[testing-julia-package]]).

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
        shell: julia --color=yes --project=docs {0}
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
- **Editing doctest output by hand.** Let `doctest(MyPkg; fix = true)` regenerate
  it, then inspect the diff; the fixer can rarely rewrite the wrong snippet.
- **Unpinned Documenter.** A `[compat]` bound stops a new major release from
  breaking your build unexpectedly.
