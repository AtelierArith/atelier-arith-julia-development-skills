# Repository Guidelines

## Project Structure & Module Organization

This repository contains skill documentation for Claude Code, Codex, and OpenCode covering Julia development workflows. Each skill lives in its own directory under `skills/` with a required `SKILL.md`. Every skill also includes `agents/openai.yaml` for Codex-facing display metadata:

- `skills/finding-latest-julia-version/SKILL.md`
- `skills/installing-julia/SKILL.md`
- `skills/generating-julia-package/SKILL.md`
- `skills/developing-julia-package/SKILL.md`
- `skills/developing-julia-rust-bindings/SKILL.md`
- `skills/documenting-julia-package/SKILL.md`
- `skills/fixing-julia-exports/SKILL.md`
- `skills/precompiling-julia-package/SKILL.md`
- `skills/applying-julia-performance-tips/SKILL.md`
- `skills/profiling-julia-performance/SKILL.md`
- `skills/creating-julia-app/SKILL.md`
- `skills/testing-julia-package/SKILL.md`
- `skills/using-juliacheck/SKILL.md`
- `skills/auditing-julia-package-practices/SKILL.md`
- `skills/debugging-julia/SKILL.md`

Keep skill directories lowercase and hyphen-separated. Add supporting files only when a skill genuinely needs reusable assets, scripts, or references.

## Skill File Format

Every `SKILL.md` must begin with YAML frontmatter:

```markdown
---
name: <skill-name>        # matches the directory name
description: Use when ... # one-line trigger description shown to the agent
---

# Skill Title
...content...
```

The `description` field is critical — it is what the agent reads to decide whether to invoke the skill.

## Codex UI Metadata

Create `agents/openai.yaml` for every new skill and keep it aligned with the skill trigger and workflow:

```yaml
interface:
  display_name: "Short distinct name"
  short_description: "One-line task and outcome"
  default_prompt: "Use $<skill-name> to perform a concrete task and verify it."
```

The default prompt must contain the exact `$<skill-name>` token. Give each skill a distinct display name and description so nearby workflows remain easy to select. Treat `SKILL.md` as the behavioral source of truth; the UI metadata should summarize it rather than introduce extra capabilities.

## Build, Test, and Development Commands

There is no application build step in this repository. Use lightweight checks before submitting changes:

```sh
rg --files
```

Lists tracked project files and helps confirm new skill paths.

```sh
sed -n '1,120p' skills/<skill-name>/SKILL.md
sed -n '1,80p' skills/<skill-name>/agents/openai.yaml
```

Reviews front matter, opening instructions, and Codex UI metadata for a skill.

```sh
git diff --check
```

Detects trailing whitespace and common patch formatting issues.

If you add Markdown tooling later, document the exact command here and prefer commands that run without global machine-specific setup.

## Coding Style & Naming Conventions

Write skill content in Markdown. Each `SKILL.md` must start with YAML front matter containing `name` and `description`, followed by an H1 title. Use fenced code blocks with language tags such as `sh`, `julia`, `toml`, or `powershell`.

Prefer direct, imperative instructions. Keep examples copy-pasteable and mark placeholder values clearly, for example `<UUID for MyPkg goes here>`. Use two-space indentation for nested Markdown list content when needed.

## Julia Conventions Encoded in These Skills

When writing or updating skills that involve Julia, follow the patterns already established:

**Package layout (default: in-place)**
- Default layout writes `./Project.toml` and `./src/MyPkg.jl` directly in the working directory — do NOT create a subdirectory unless the user explicitly asks.
- Do NOT use `Pkg.generate()` for the in-place layout; hand-write the files.
- Generate a UUID with: `julia -E 'using UUIDs; string(uuid4())'`

**Test environment (Julia 1.13 baseline)**
- Use `[workspace]` in the root `Project.toml` and declare test-only dependencies in `test/Project.toml`.
- Each workspace project declares every package it imports; dependencies from the root project are not inherited.
- Keep the full test command `julia --project -e 'using Pkg; Pkg.test()'`; direct test-file execution is for local iteration.

**Running tests**
- If the package has no test environment yet, follow `testing-julia-package` first.
- Full suite: `julia --project -e 'using Pkg; Pkg.test()'` (use for CI / pre-merge)
- Parallel files: `julia --project -e 'using Pkg; Pkg.test(; test_args=["--jobs=4"])'` (optional ParallelTestRunner.jl; requires autodiscovery in `test/runtests.jl` and no manual `include` calls).

## Testing Guidelines

Validate documentation changes by reading the rendered Markdown and checking all commands for accuracy. For Julia examples, prefer commands that can be run from a clean package environment, such as:

```sh
julia --project -e 'using Pkg; Pkg.test()'
```

When changing a skill about test execution, include both the standard `Pkg.test()` path and any faster local workflow caveats.

Use Julia 1.13 as the default example baseline. If a skill claims compatibility with other releases, run the relevant example on the smallest justified version matrix and state the exact versions in the pull request. Do not imply support for versions that were not exercised.

## Version Update Workflow

When bumping the plugin version, update every plugin version field in the same change:

- `.claude-plugin/plugin.json`: `version`
- `.claude-plugin/marketplace.json`: `metadata.version` and the `aa-jl` plugin entry's `version`
- `.codex-plugin/plugin.json`: `version`

Keep all four version fields synchronized to the same semantic version, for example `0.1.1`. Verify the update with:

```sh
rg -n '"version"|"metadata"' .claude-plugin .codex-plugin
git diff --check
```

If the version bump accompanies skill documentation changes, include both the metadata updates and the related skill/report changes in the same commit.

## Commit & Pull Request Guidelines

The current history uses short, plain commit messages such as `Init` and `first commit`. Continue with concise imperative summaries, for example `Add Julia app skill notes`.

Pull requests should describe the skill changed, the user scenario it supports, and any commands or links verified. Include screenshots only if adding rendered documentation or visual assets.
