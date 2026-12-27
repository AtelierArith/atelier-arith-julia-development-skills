---
name: installing-julia
description: Use when Julia is missing, the julia command is unavailable in the current shell, or the user needs official Julia installation guidance.
---

# Installing Julia

## Check the current shell

A missing command can indicate a PATH or environment issue. Check the shell
where Julia is needed, especially inside a container, IDE or remote session.

```sh
command -v julia
command -v juliaup
```

In PowerShell, use the following commands.

```powershell
Get-Command julia -ErrorAction SilentlyContinue
Get-Command juliaup -ErrorAction SilentlyContinue
```

When Juliaup is present, inspect installed channels with `juliaup status`.
If a runtime is already available, compare `julia --version` with the project
requirements. Use a compatible existing runtime when possible. For a specific
release or LTS request, see [[finding-latest-julia-version]].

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
