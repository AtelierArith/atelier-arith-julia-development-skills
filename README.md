# atelier-arith-julia-development-skills

Plugin containing Julia development skills for **Claude Code**, **Codex**, and **OpenCode**.

## Included Skills

- `finding-latest-julia-version` — resolve the latest stable Julia version number from official metadata
- `installing-julia` — diagnose PATH and Juliaup version mismatches and provide official installation guidance without running installers
- `generating-julia-package` — create Julia project environments and package layouts
- `developing-julia-package` — organize modules, design APIs and test [optional package extensions](skills/developing-julia-package/references/package-extensions.md)
- `developing-julia-rust-bindings` — implement Julia interfaces to Rust libraries and reproduce native failures
- `auditing-julia-package-practices` — review a package against these practices and suggest prioritized fixes
- `documenting-julia-package` — build and publish package docs with Documenter.jl (makedocs, doctests, GitHub Pages)
- `fixing-julia-exports` — remove internal-only exports and trim a package's public API
- `precompiling-julia-package` — measure and reduce compile latency with PrecompileTools.jl
- `applying-julia-performance-tips` — apply the [Julia manual’s Performance Tips](https://docs.julialang.org/en/v1/manual/performance-tips/) to review a known hot path or measure an optimization
- `profiling-julia-performance` — diagnose runtime slowness, type instability, and allocations with Profile, JET.jl, and AllocCheck.jl
- `debugging-julia` — find the cause of exceptions and wrong results non-interactively (stack traces, @code_typed, JET)
- `creating-julia-app` — create Julia command-line apps with `@main` and `[apps]`
- `testing-julia-package` — set up a workspace test project and run package tests
- `using-juliacheck` — run JuliaCheck.jl rule-based static checks on Julia source files

### Which Julia performance skill should I use?

| Symptom | Start with | What to measure |
| --- | --- | --- |
| Loading a package or calling it for the first time is slow | [Julia package latency](skills/precompiling-julia-package/SKILL.md) | Import and first-call times in fresh processes |
| Repeated calls are slow and the cause is unclear | [Julia runtime profiling](skills/profiling-julia-performance/SKILL.md) | CPU samples and allocation sites in a representative run |
| A specific loop or array operation is expensive | [Julia Performance Tips](skills/applying-julia-performance-tips/SKILL.md) | Correctness, median time and allocations before and after a change |

In Codex, type `$` and search for `applying-julia-performance-tips`.
The plugin and links into this checkout can show the `aa-jl:` prefix.
Select the function or include its source. For a review, try asking
“Where might this function allocate temporary arrays? Show how to check
without editing the package.” For a change, specify the comparison.

```text
Reduce temporary arrays in this function.
Keep the caller's input unchanged. Compare the original and revised code with
the same 512 × 128 Float64 matrix, including the time to allocate the result.
```

Include representative inputs and any requirements for accuracy, mutation
or memory use. Choose an example for the problem you are investigating.

- Check [what a benchmark measures](skills/applying-julia-performance-tips/references/trials.md) and
  [which checkout and dependency versions it uses](skills/applying-julia-performance-tips/references/package-benchmarks.md).
- Investigate [dispatch inside a loop](skills/applying-julia-performance-tips/references/specialization.md)
  or [variables captured by a closure](skills/applying-julia-performance-tips/references/closures.md).
- Compare [array storage, views and broadcast fusion](skills/applying-julia-performance-tips/references/array-benchmarks.md)
  or [BLAS threads and backends](skills/applying-julia-performance-tips/references/linear-algebra.md).
- Check [overflow, rounding, subnormals and `BigInt` allocations](skills/applying-julia-performance-tips/references/numbers.md)
  before accepting a faster calculation.
- Measure [text output, logging or calls to workers](skills/applying-julia-performance-tips/references/io.md)
  from the caller's perspective.

## Installation

Choose one installation method per client to avoid duplicate skills.
Claude Code and Codex can install the plugin. Codex and OpenCode can
also share local skill folders.

### Claude Code

In a Claude Code session, add this repository as a plugin marketplace and
install `aa-jl`.

```text
/plugin marketplace add AtelierArith/atelier-arith-julia-development-skills
/plugin install aa-jl@atelier-arith-julia-development-skills
```

For a single session, launch Claude Code from a shell with either command.

```sh
claude --plugin-dir /path/to/atelier-arith-julia-development-skills
# or
claude --plugin-url https://github.com/AtelierArith/atelier-arith-julia-development-skills/archive/main.zip
```

### Codex

Use the [Codex CLI plugin commands](https://learn.chatgpt.com/docs/developer-commands?surface=cli#codex-plugin)
from a shell.

```sh
codex plugin marketplace add AtelierArith/atelier-arith-julia-development-skills
codex plugin add aa-jl@atelier-arith-julia-development-skills
codex plugin list --marketplace atelier-arith-julia-development-skills
```

Check that `aa-jl` is installed and enabled. Start a new session and look
for the `aa-jl:` prefix in the skill selector.

For a project-specific install or to share skills with OpenCode, use the
[local installation](#install-local-skills) below.
[Codex discovers skills](https://learn.chatgpt.com/docs/build-skills) in
`.agents/skills` from your working directory up to the repository root and
in `$HOME/.agents/skills`.

### OpenCode

[OpenCode](https://opencode.ai/docs/skills/) reads the same `.agents/skills`
directories. A single install works for both clients. OpenCode also reads
`~/.claude/skills` and project-level `.claude/skills`. Check those locations
before copying the same skills again.

### Install local skills

Choose one destination. For a project install, run the commands from the
project root. The examples use a POSIX shell.

| Clients | User-wide | One project |
| --- | --- | --- |
| Codex and OpenCode | `$HOME/.agents/skills` | `.agents/skills` |
| OpenCode only | `$HOME/.config/opencode/skills` | `.opencode/skills` |

Clone the repository once. Reuse the checkout for updates.

```sh
git clone https://github.com/AtelierArith/atelier-arith-julia-development-skills.git "$HOME/.local/share/aa-jl"
```

Set `skills_dir` to the chosen destination. To add just Julia Performance
Tips, set `only=applying-julia-performance-tips` in the loop. Leave `only`
empty to include all skills. Each installation includes the entire skill
folder with its examples and selector metadata.

Check for existing installations in other locations first.
[Codex can list skills with the same name more than once](https://learn.chatgpt.com/docs/build-skills).
For example, Codex CLI 0.180.0 can show an earlier copy under
`$HOME/.codex/skills` alongside a new one under `$HOME/.agents/skills`.

Use `method=copy` for self-contained folders that you can commit to a
project or `method=link` to track the checkout. The loop keeps existing
paths at the destination, including broken links. Review skipped paths
before switching methods.

```sh
(
  set -eu
  skills_dir="$HOME/.agents/skills"
  method=copy
  only=''
  source_dir="$HOME/.local/share/aa-jl/skills"
  test -d "$source_dir"
  mkdir -p "$skills_dir"
  found=no
  for skill in "$source_dir"/*; do
    [ -f "$skill/SKILL.md" ] || continue
    name=${skill##*/}
    [ -z "$only" ] || [ "$name" = "$only" ] || continue
    found=yes
    target="$skills_dir/$name"
    if [ -e "$target" ] || [ -L "$target" ]; then
      printf 'Keeping existing path %s\n' "$target"
      continue
    fi
    case "$method" in
      copy) cp -R "$skill" "$target" ;;
      link) ln -s "$skill" "$target" ;;
      *) printf 'Unknown method %s\n' "$method" >&2; exit 1 ;;
    esac
  done
  if [ "$found" = no ]; then
    printf 'No skill matching "%s" in %s\n' "$only" "$source_dir" >&2
    exit 1
  fi
)
```

In Codex, type `$` and select the name shown for your installation.
Copied folders appear as `applying-julia-performance-tips`. Links into
this checkout can appear as `aa-jl:applying-julia-performance-tips`.
In OpenCode, look for `applying-julia-performance-tips` in `/skills`.

Restart the client if the list is stale. If a name is missing, check for
`<skills_dir>/<skill-name>/SKILL.md` and confirm that any link points to
the intended checkout.

## Updating

Follow the steps for the installation method you used.

### Claude Code

Auto-update is **off by default** for this third-party marketplace. To enable
it, open `/plugin`, go to **Marketplaces** and select this marketplace.
To update manually, refresh the catalog and update the installed plugin.

```sh
claude plugin marketplace update atelier-arith-julia-development-skills
claude plugin update aa-jl@atelier-arith-julia-development-skills
```

Run `/reload-plugins`, or start a new session, to load the update.

### Codex CLI plugin

Refresh the Git marketplace, install the current plugin from that
snapshot and verify its version. Start a new session to load the update.

```sh
codex plugin marketplace upgrade atelier-arith-julia-development-skills
codex plugin add aa-jl@atelier-arith-julia-development-skills
codex plugin list --marketplace atelier-arith-julia-development-skills
```

### Local Codex and OpenCode skills

Pull the latest changes into the original checkout.

```sh
git -C "$HOME/.local/share/aa-jl" pull --ff-only
```

- **New skills** need their own directory or link. Rerun the
  [installation loop](#install-local-skills) with the same destination and
  method to add them. Set `only` to add one skill at a time.
- **Linked skills** follow updates to existing files automatically.
- **Copied skills** need refreshing. Compare local changes before replacing
  a copy. For example, after reviewing the changes to Julia Performance Tips,
  use the following command for its user-wide copy. Adjust the destination
  and name for other copies.

```sh
name=applying-julia-performance-tips
target="$HOME/.agents/skills/$name"
test -d "$target" && test ! -L "$target" &&
  cp -R "$HOME/.local/share/aa-jl/skills/$name/." "$target/"
```

Review files removed or renamed upstream separately. Copying leaves old
files in place. For a project install, review and commit the resulting diff.

## Repository Structure

Each skill's `SKILL.md` contains its trigger and instructions. Codex also
reads the [display name, short description and example prompt](https://learn.chatgpt.com/docs/build-skills)
from `agents/openai.yaml`.

```text
.
├── .claude-plugin/
│   ├── plugin.json       # Claude Code plugin manifest
│   └── marketplace.json  # Claude Code marketplace manifest (references this repo)
├── .codex-plugin/
│   └── plugin.json       # Codex plugin manifest
├── AGENTS.md
├── LICENSE
├── README.md
└── skills/
    ├── applying-julia-performance-tips/
    │   ├── SKILL.md
    │   ├── agents/openai.yaml
    │   └── references/
    │       ├── array-benchmarks.md
    │       ├── closures.md
    │       ├── io.md
    │       ├── linear-algebra.md
    │       ├── numbers.md
    │       ├── package-benchmarks.md
    │       ├── specialization.md
    │       └── trials.md
    ├── auditing-julia-package-practices/
    │   ├── SKILL.md
    │   └── agents/openai.yaml
    ├── creating-julia-app/
    │   ├── SKILL.md
    │   └── agents/openai.yaml
    ├── debugging-julia/
    │   ├── SKILL.md
    │   └── agents/openai.yaml
    ├── developing-julia-package/
    │   ├── SKILL.md
    │   ├── agents/openai.yaml
    │   └── references/
    │       └── package-extensions.md
    ├── developing-julia-rust-bindings/
    │   ├── SKILL.md
    │   ├── agents/openai.yaml
    │   └── references/
    │       ├── colmat.md
    │       └── upstream-reports.md
    ├── documenting-julia-package/
    │   ├── SKILL.md
    │   └── agents/openai.yaml
    ├── finding-latest-julia-version/
    │   ├── SKILL.md
    │   └── agents/openai.yaml
    ├── fixing-julia-exports/
    │   ├── SKILL.md
    │   └── agents/openai.yaml
    ├── generating-julia-package/
    │   ├── SKILL.md
    │   └── agents/openai.yaml
    ├── installing-julia/
    │   ├── SKILL.md
    │   └── agents/openai.yaml
    ├── precompiling-julia-package/
    │   ├── SKILL.md
    │   └── agents/openai.yaml
    ├── profiling-julia-performance/
    │   ├── SKILL.md
    │   └── agents/openai.yaml
    ├── testing-julia-package/
    │   ├── SKILL.md
    │   └── agents/openai.yaml
    └── using-juliacheck/
        ├── SKILL.md
        └── agents/openai.yaml
```

## Adding a New Skill

1. Create `skills/<skill-name>/SKILL.md` with YAML frontmatter:

   ```markdown
   ---
   name: <skill-name>
   description: Use when ...
   ---
   ```

2. Add `agents/openai.yaml` with a distinct display name, short
   description and starter prompt. Include the exact `$<skill-name>` token
   in that prompt.
3. Update the lists in this README and `AGENTS.md`, including the repository
   tree above.
4. Bump the plugin version in the [Claude Code manifest](.claude-plugin/plugin.json)
   and [Codex manifest](.codex-plugin/plugin.json). Set both `metadata.version`
   and the `aa-jl` entry's `version` in the
   [marketplace](.claude-plugin/marketplace.json) to the same value.
