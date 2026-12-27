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
For a review, select a function or include its source and ask
“Where might this function allocate temporary arrays? Show how to
check without editing the package.”

To try an optimization, paste the code and request below.

```julia
using Random

function split_error(x, center)
    residual = x .- center
    return abs2.(residual)
end

x = rand(Xoshiro(42), 512, 128)
center = 0.25
errors = split_error(x, center)
```

> Reduce temporary allocations in `split_error(x, center)`. Keep `x`
> unchanged and return a new matrix on each call. Verify the values and
> compare median time, bytes and allocation counts on the same input.
> Include the cost of allocating the result.

For your own workload, specify input sizes and types, accuracy requirements
and which data can change. The [broadcast example](skills/applying-julia-performance-tips/references/array-benchmarks.md#measure-both-directions-of-broadcast-fusion)
shows how to test the change above.

### Examples by Julia manual topic

| Julia manual | Example | Related exercise |
| --- | --- | --- |
| [Measurement and tools](https://docs.julialang.org/en/v1/manual/performance-tips/#General-advice) | [Measure timing and allocations](skills/applying-julia-performance-tips/references/trials.md) | [Benchmark a local checkout](skills/applying-julia-performance-tips/references/package-benchmarks.md) |
| [Type inference](https://docs.julialang.org/en/v1/manual/performance-tips/#Type-inference) | [Inspect dispatch and specialization](skills/applying-julia-performance-tips/references/specialization.md) | [Check captured variables](skills/applying-julia-performance-tips/references/closures.md) |
| [Memory and arrays](https://docs.julialang.org/en/v1/manual/performance-tips/#Memory-management-and-arrays) | [Compare views, preallocation and broadcast fusion](skills/applying-julia-performance-tips/references/array-benchmarks.md) | [Test BLAS threads and backends](skills/applying-julia-performance-tips/references/linear-algebra.md) |
| [Loading and compilation](https://docs.julialang.org/en/v1/manual/performance-tips/#Execution-latency,-package-loading-and-package-precompiling-time) | [Separate loading and first-call time](skills/precompiling-julia-package/SKILL.md#separate-loading-compilation-and-execution) | [Precompile a representative workload](skills/precompiling-julia-package/SKILL.md#precompile-a-representative-call) |
| [Numerical shortcuts and I/O](https://docs.julialang.org/en/v1/manual/performance-tips/#Miscellaneous) | [Check overflow, rounding, subnormals and `BigInt`](skills/applying-julia-performance-tips/references/numbers.md) | [Measure text output, logging and remote calls](skills/applying-julia-performance-tips/references/io.md) |

### Try the local package benchmark

The [standalone benchmark](skills/applying-julia-performance-tips/SKILL.md#benchmark-a-change)
runs without a local package. To try the `MyPkg` example on Julia 1.13,
use the files from the same checkout. Older copies of the skills can
define different functions in `MyPkg`.

1. Start in an empty directory. Follow steps 1 and 2 of
   [Create a package in place](skills/generating-julia-package/SKILL.md#create-a-package-in-place-by-default)
   to generate a UUID and write `Project.toml`.
2. Use the [three source files for `center_signal`](skills/developing-julia-package/SKILL.md#organize-a-change-across-files)
   in `src/`. [Set up the test project](skills/testing-julia-package/SKILL.md#set-up-the-test-project)
   and use the [`center_signal` tests](skills/developing-julia-package/SKILL.md#test-behavior-through-the-public-api)
   for `test/runtests.jl`.
3. Run `julia --project -e 'using Pkg; Pkg.test()'`. From the same directory,
   [benchmark the checkout](skills/applying-julia-performance-tips/references/package-benchmarks.md#define-the-measurement).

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

To inspect the plugin without starting a session, append
`plugin details aa-jl` to either command. Look for `aa-jl@inline` on the
`Source` line and `applying-julia-performance-tips` in the skill list.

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

You can [try the local package benchmark](#try-the-local-package-benchmark)
without installing the other skills.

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
To update manually, refresh the catalog, update the plugin and check
the installed version and skill list.

```sh
claude plugin marketplace update atelier-arith-julia-development-skills &&
claude plugin update aa-jl@atelier-arith-julia-development-skills &&
claude plugin details aa-jl@atelier-arith-julia-development-skills
```

Run `/reload-plugins`, or start a new session, to load the update.

If Claude Code reports that the plugin is current but a change on `main`
is missing, compare the installed version with the [manifest](.claude-plugin/plugin.json).
[Claude Code keeps the installed copy](https://code.claude.com/docs/en/plugins/publish#prepare-your-plugin-for-release)
when the version stays the same. To try an unreleased change, load
the checkout or archive [for a single session](#claude-code).

### Codex CLI plugin

Refresh the Git marketplace, install the current plugin from that
snapshot and verify its version. Start a new session to load the update.

```sh
codex plugin marketplace upgrade atelier-arith-julia-development-skills &&
codex plugin add aa-jl@atelier-arith-julia-development-skills &&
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
   Repeat this step when releasing changes to existing skills.
