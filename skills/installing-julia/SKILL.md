---
name: installing-julia
description: Use when Julia is missing, the shell or IDE starts an unexpected Julia version, or the user needs Juliaup channel, PATH or installation guidance.
---

# Installing Julia

## Check the current shell

A missing command can indicate a PATH or environment issue. Check the shell
where Julia is needed, especially inside a container, IDE or remote session.

```sh
command -v julia
command -v juliaup
```

In Bash or Zsh, `type -a julia` lists competing commands. In PowerShell,
include all matches and check the first result for each name.

```powershell
Get-Command -Name julia,juliaup -All -ErrorAction SilentlyContinue |
  Format-List CommandType,Name,Path
```

If Julia is available, compare `julia --version` with the project's
requirements. Use a compatible existing runtime when possible. For a
specific release or LTS request, see [[finding-latest-julia-version]].

## Diagnose an unexpected runtime

Run this from the package root. Match the failing command's project flag
and working directory when reproducing a problem. The example skips the
user's startup file.

```sh
julia --startup-file=no --project=. -e '@show VERSION Sys.ARCH Sys.KERNEL Sys.BINDIR Base.active_project()'
```

Compare the version, architecture, binary directory and active project with
the same values in the IDE or notebook. A shell can find both `juliaup` and
a standalone `julia`. If `+release` appears in a file-open error, check which
executable the shell selected.

When Juliaup is present, check installed channels and directory overrides.

```sh
juliaup status
juliaup override status
```

Check [Juliaup's selection order](https://github.com/JuliaLang/juliaup#overrides)
from the first applicable setting down to the default.

1. An explicit `+channel` immediately after `julia`.
2. The `JULIAUP_CHANNEL` environment variable in the launching process.
3. A directory override for the working directory or an ancestor.
4. The active project's manifest when automatic selection is enabled.
  If `juliaup config --help` lists `manifestversiondetect`, inspect its
  value with `juliaup config manifestversiondetect`.
5. The default channel marked in `juliaup status`.

To check a channel for one invocation, use the Juliaup launcher with an
**installed** channel from the status output, for example
`julia +release --version`. Requesting a missing channel can trigger an
installation. Keep the user's default and overrides intact.

## Guide the user through installation

Use the current [official instructions](https://julialang.org/downloads/)
for the user's operating system. For a typical setup, recommend Juliaup to
manage Julia versions. For a standalone installer or archive, point to
[manual downloads](https://julialang.org/downloads/manual-downloads/) and
the [platform instructions](https://julialang.org/downloads/platform/).
Match the operating system and CPU architecture.

Let the user choose and run the installation. Do not automatically run
installer scripts or change shell profiles, PATH or the default Juliaup
channel. If the user asks you to install Julia, show the exact commands
from the current official instructions and confirm the intended changes
before running them.

## Verify the result

If PATH changed, open a fresh shell in the target environment. Check which
executable resolves and run

```sh
julia --version
```

Report the detected version, then resume the original task.
