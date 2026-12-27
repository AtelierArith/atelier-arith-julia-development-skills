---
name: generating-julia-package
description: Use when creating a Julia project environment or package, choosing a layout, writing Project.toml and src, generating a UUID, adding dependencies, or preparing for registration in General.
---

# Create a Julia project or package

Inspect the destination first. Preserve existing project files, UUIDs,
dependencies, workspace members, source code and uncommitted changes.
Use [[developing-julia-package]] for changes to an existing package.

## Create an environment for a script

From the script directory, add the dependencies the script actually imports.
Replace `Example` with a registered package. Pkg records the package UUID.

```sh
julia --project=. -e 'using Pkg; Pkg.add("Example")'
```

Run the script with the same project active. If the user wants a reusable
module, create a package instead.

## Create a package in place by default

For a request like "create package MyPkg", write `./Project.toml` and
`./src/MyPkg.jl` directly in the current directory. Use a subdirectory
only when the user explicitly requests one. Both `Pkg.generate` and the
standard PkgTemplates workflow create a package subdirectory.

1. Choose a valid Julia module name. Replace `MyPkg` consistently, including
   the filename and its capitalization. Generate a fresh UUID once for this
   package.

   ```sh
   julia -E 'using UUIDs; string(uuid4())'
   ```

2. Write `./Project.toml`. Replace the UUID placeholder with the value
   from the command, using a single pair of quotes. Use the actual author
   information or omit the optional `authors` field. Set the minimum Julia
   version according to the support policy. This example targets Julia 1.13
   and later 1.x releases.

   ```toml
   name = "MyPkg"
   uuid = "<UUID for MyPkg goes here>"
   version = "0.1.0"

   [compat]
   julia = "1.13"
   ```

3. Create `src/` if needed and write `./src/MyPkg.jl`.

   ```julia
   module MyPkg

   """Return a greeting."""
   greet() = "Hello"

   end # module MyPkg
   ```

4. Verify both the loaded path and the behavior from the package root.
   This catches a different copy of the same package on the load path.

   ```sh
   julia --project=. -e '
       using MyPkg
       @assert samefile(pathof(MyPkg), "src/MyPkg.jl")
       @assert MyPkg.greet() == "Hello"
   '
   ```

Follow [[testing-julia-package]] to add a workspace test project.
Add runtime dependencies from the root and declare test-only dependencies
in `test/Project.toml`.

## Create a subdirectory on explicit request

Choose **one** method from the parent directory. Check that the destination
is free first. For a minimal scaffold, use [Pkg](https://pkgdocs.julialang.org/v1/creating-packages/).

```sh
julia -e 'using Pkg; Pkg.generate("MyPkg")'
```

This creates `MyPkg/Project.toml` and `MyPkg/src/MyPkg.jl`.

For a scaffold with tests and CI, configure
[PkgTemplates.jl](https://juliaci.github.io/PkgTemplates.jl/stable/user/).
Replace the hosting account and authors. The example disables Git
initialization. Review the default license and workflow plugins before
generation.

```julia
using Pkg
Pkg.activate(; temp=true)
Pkg.add("PkgTemplates")
using PkgTemplates

template = Template(;
    dir=pwd(),
    user="your-account",
    authors=["Your Name <you@example.com>"],
    julia=v"1.13",
    plugins=[Tests(; project=true), !Git],
)
template("MyPkg")
```

For either generator, verify the local module from the parent directory.
Generated APIs vary by tool and version.

```sh
julia --project=MyPkg -e 'using MyPkg; @assert samefile(pathof(MyPkg), "MyPkg/src/MyPkg.jl")'
```

Enter `MyPkg/` before working on the generated files. Inspect the module
and replace any placeholder tests with assertions against its real API.
For example, PkgTemplates 0.7.63 with `Tests(; project=true)` creates a
test project with `Test` alone and a placeholder testset. From the parent
directory, the standard package test succeeds because Pkg constructs a
temporary test environment containing the local package and `Test`.

```sh
julia --project=MyPkg -e 'using Pkg; Pkg.test()'
```

The placeholder reports zero tests, so a green run is not evidence of
coverage until assertions are added. A direct
`julia --project=MyPkg/test MyPkg/test/runtests.jl` run cannot load the local
package from that isolated project. Follow [[testing-julia-package]] to add
the required root workspace entry, declare the local package in the test project
and resolve the shared manifest. This enables direct test-file execution and
keeps test dependencies in the repository's shared resolution. After migrating,
check both direct and full test runs.

## Prepare for General registration

- Review the [General AutoMerge guidelines](https://juliaregistries.github.io/RegistryCI.jl/stable/guidelines/)
  for naming, repository URL, license, version, installation and loading.
  Replace a development version such as `1.0.0-DEV` in `Project.toml` with
  the intended release version before requesting registration.
- Set upper-bounded [compatibility ranges](https://pkgdocs.julialang.org/v1/compatibility/)
  for Julia and external dependencies. Match versions you can support.
  For example, `Example = "0.5"` admits 0.5.x releases. Comma-separated
  entries are a union of ranges.
- For additional package checks, merge [Aqua.jl](https://juliatesting.github.io/Aqua.jl/stable/)
  into the existing tables in `test/Project.toml`. This example targets
  Aqua 0.8.

```toml
[deps]
Aqua = "4c88cf16-eb10-579e-8560-4a9242c79595"

[compat]
Aqua = "0.8"
```

Resolve the shared manifest from the workspace root.

```sh
julia --project -e 'using Pkg; Pkg.resolve()'
```

Add these lines to `test/runtests.jl`, keeping existing tests. For a suite
with automatic file discovery, use a separate test case instead.

```julia
using MyPkg, Aqua
Aqua.test_all(MyPkg)
```

Run the full suite from the package root.

```sh
julia --project -e 'using Pkg; Pkg.test()'
```

When the user requests registration, follow
[Registrator.jl](https://github.com/JuliaRegistries/Registrator.jl).
With the GitHub App enabled, an authorized maintainer can comment
`@JuliaRegistrator register` on the release commit or a repository issue.
Confirm the target revision and follow the resulting pull request in
[General](https://github.com/JuliaRegistries/General).
