---
name: creating-julia-app
description: Use when building or testing a Julia command-line app with @main and Pkg Apps, exposing package executables, or packaging a Julia MCP server that uses stdio.
---

# Creating a Julia app

Use the package layout from [[generating-julia-package]]. This example targets
Julia 1.13 and uses [Pkg Apps](https://pkgdocs.julialang.org/v1/apps/).
For an existing project, keep its package name, UUID and supported versions.
Check that the target Julia supports the requested launcher.

## Define the command

For a new `MyReverseApp` package, generate a UUID with
`julia -E 'using UUIDs; string(uuid4())'` and replace the placeholder in
`Project.toml`. In an existing package, merge the executable into `[apps]`.

```toml
name = "MyReverseApp"
uuid = "<generated UUID>"
version = "0.1.0"

[apps]
my-reverse = {}
```

Define the entry point in `src/MyReverseApp.jl`. Keep argument handling and
output in a function that can be tested with buffers. Return a status code
so a test can exercise an error without exiting the Julia process.

```julia
module MyReverseApp

function run_cli(args, out, err)
    if isempty(args)
        println(err, "usage: my-reverse TEXT...")
        return 2
    end
    println(out, join(reverse.(args), " "))
    return 0
end

(@main)(args) = run_cli(args, stdout, stderr)

end
```

Keep command execution inside the entry point. Importing the package as a
library should leave the caller's arguments and streams alone.

The example reverses Unicode code points within each argument. If the CLI
must keep combining marks or emoji sequences together, declare the Unicode
standard library in the package's dependencies. Import
[`graphemes`](https://docs.julialang.org/en/v1/stdlib/Unicode/#Unicode.graphemes)
with `using Unicode: graphemes`, define
`reverse_text(s) = join(reverse!(collect(graphemes(s))))` and use
`reverse_text.(args)`. Check that `reverse_text("か\u3099A") == "Aか\u3099"`.

## Run from the checkout

Use the [Julia command line](https://docs.julialang.org/en/v1/manual/command-line-interface/)
from the package root. Pass the **package name** to `-m`. This tests the
module's entry point without installing an executable.

```sh
julia --startup-file=no --project=. -m MyReverseApp some input string
```

Expect `emos tupni gnirts` on stdout with a trailing newline and exit code
zero. With no arguments, expect the usage message on stderr, empty stdout
and exit code 2.

For automated tests, set up the test project using [[testing-julia-package]].
Put these checks in `test/runtests.jl`.

```julia
using Test, MyReverseApp

@testset "CLI" begin
    out, err = IOBuffer(), IOBuffer()
    @test MyReverseApp.run_cli(["two words", "日本語"], out, err) == 0
    @test String(take!(out)) == "sdrow owt 語本日\n"
    @test isempty(take!(err))

    @test MyReverseApp.run_cli(String[], out, err) == 2
    @test isempty(take!(out))
    @test String(take!(err)) == "usage: my-reverse TEXT...\n"
end
```

### Test the entry point in a separate process

A passing `run_cli` test can miss an `@main` method that drops arguments,
routes errors to stdout or always returns zero. Append these tests when
the command's behavior is part of the public API.

```julia
function launch(args...)
    root = pkgdir(MyReverseApp)
    cmd = `$(Base.julia_cmd()) --startup-file=no --project=$root -m MyReverseApp $args`
    out, err = IOBuffer(), IOBuffer()
    proc = run(pipeline(ignorestatus(cmd); stdout=out, stderr=err))
    return proc.exitcode, String(take!(out)), String(take!(err))
end

@testset "CLI process" begin
    code, out, err = launch("--help", "two words", "日本語")
    @test code == 0
    @test out == "pleh-- sdrow owt 語本日\n"
    @test !occursin("usage: my-reverse", err)

    code, out, err = launch()
    @test code == 2
    @test isempty(out)
    @test occursin("usage: my-reverse TEXT...", err)
end
```

Use the test process's Julia executable and the package root so the
command also works when `Pkg.test()` changes the working directory.
[Interpolating the argument tuple](https://docs.julialang.org/en/v1/manual/running-external-programs/)
preserves spaces within each argument. This app treats `--help` as text.
[`ignorestatus`](https://docs.julialang.org/en/v1/base/base/#Base.ignorestatus)
lets the test inspect a nonzero exit code. Assert that code explicitly.

After resolving the workspace, run `julia --project=test test/runtests.jl`
for local iteration. Run `julia --project -e 'using Pkg; Pkg.test()'` for
the full suite. Test the installed launcher separately when shipping an app.

## Install the executable when requested

For a trusted local checkout, run this from the package root. Development
mode tracks edits to the local source.

```sh
julia --startup-file=no --project=. -e 'using Pkg; Pkg.Apps.develop(path=pwd()); Pkg.Apps.status()'
```

With the default depot, the launcher goes under `~/.julia/bin`. With a
custom depot, check `joinpath(first(DEPOT_PATH), "bin")`. Once this directory
is on PATH, run the **executable name** from `[apps]`.

```sh
my-reverse some input string
```

- For a local Git repository, `Pkg.Apps.add(path=pwd())` installs a snapshot
  of the committed code. Use `develop` to test uncommitted edits. Run either
  command from the package root so `pwd()` supplies its absolute path.
- For a registered app, use `Pkg.Apps.add` with the actual package name and
  version. For a trusted Git URL, use `Pkg.Apps.add(url=repo, rev=commit)`
  with the repository URL and a reviewed commit ID.
- Inspect installations with `pkg> app status`. Update a specific package
  with `pkg> app update MyReverseApp` when it tracks a release. Remove the
  example installation with `pkg> app rm MyReverseApp`.
- Apps normally run with the Julia executable used for installation.
  `JULIA_APPS_JULIA_CMD` overrides it for all apps using that environment.

### Separate Julia flags from app arguments

With `-m`, put Julia options before the module name. The arguments after the
name go to the app, including a literal `--`. The installed launcher treats
the first `--` as a [separator for Julia flags](https://pkgdocs.julialang.org/v1/apps/#Runtime-Julia-Flags).
Without a separator, all arguments go to the app.

```sh
julia --startup-file=no --project=. --threads=2 -m MyReverseApp --help "two words" 日本語
my-reverse --threads=2 -- --help "two words" 日本語
```

Both commands should print `pleh-- sdrow owt 語本日`. This example treats
`--help` as text. To pass a literal `--` to the installed app, run
`my-reverse -- --`.

## Multiple executables

Add entries to the same `[apps]` table. For a different entry point, set
`submodule` to a submodule that defines its own `@main`. For example,
if the package defines `MyReverseApp.CLI`, an alternative table could be

```toml
[apps]
my-reverse = {}
other-command = { submodule = "CLI" }
threaded-command = { julia_flags = ["--threads=2"] }
```

Test each installed launcher to verify its submodule and Julia flags.

## MCP over stdio

For a [stdio MCP server](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports),
keep stdout exclusively for protocol messages. Read requests from stdin,
send each JSON-RPC message on its own line, flush responses and direct
diagnostics to stderr. Use a client to verify initialization and one
representative request through the actual launcher. Check that banners
and diagnostics never appear in the protocol stream.
