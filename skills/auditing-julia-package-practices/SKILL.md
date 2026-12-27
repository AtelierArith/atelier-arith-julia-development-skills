---
name: auditing-julia-package-practices
description: Use when you review an existing or in-progress Julia package against this repository's development practices and want prioritized, evidence-based findings and concrete remediation suggestions
---

# Audit Julia package practices

Review the package against the practices in this skill collection. Inspect
the package, cite evidence and suggest changes. Keep the checkout unchanged
unless the user asks for fixes. Use a separate copy of the revision under
review for checks that generate files or resolve dependencies. Include any
local changes the user wants reviewed.

## Reviewing multiple repositories

For an organization-wide review, filter by the requested visibility and record
the default branch and commit for each candidate. Cross-check the host's
language classification against package names and Julia project files.
Distinguish libraries from notebook environments, examples and forks before
applying package checks.

Record a missing check result as unknown. A successful workflow may only build
a demo or check formatting. Inspect what ran and whether the test entry point
contains assertions. Prioritize reproducible user-facing failures and check
for existing fixes before proposing a change.

## Establish the package and its Julia target

Read `AGENTS.md` and other applicable instructions. Identify the package
root, workspace members, manifests and CI workflows. In a monorepo, match
each job's working directory and `--project` option to the code it exercises.

```sh
rg --files --hidden -g '!.git' -g '!.DS_Store'
```

From each relevant project directory, inspect the selected metadata without
importing the target package. This example uses Julia 1.13's
[`Pkg.project()`](https://pkgdocs.julialang.org/v1/api/#Pkg.project).

```sh
julia --startup-file=no --project=. -e '
    using Pkg
    p = Pkg.project()
    @show VERSION p.path isfile(p.path) p.name p.uuid p.version p.ispackage
'
```

- Check that the file exists. Julia can report a prospective project path
  for an empty directory. Follow the [code loading rules](https://docs.julialang.org/en/v1/manual/code-loading/)
  when both `JuliaProject.toml` and `Project.toml` exist or the project
  uses version-specific manifests.
- To identify the selected manifest, run `julia --startup-file=no --project=. -e 'using Pkg; Pkg.status(; mode=Pkg.PKGMODE_MANIFEST)'`
  in the relevant project. Confirm that the path in the status header
  exists. Even without a manifest, Pkg can print the intended path
  and list dependency names without versions.
- `p.ispackage` describes metadata. A named project can still be missing
  its source entry point. Verify loading separately for trusted code.
  A script environment can legitimately have no package name.
- Compare the actual dependencies, compatibility bounds and workspace
  setup with the declared Julia support. Check the minimum version before
  recommending a Julia 1.13 feature. Record any versions left untested.

## Audit areas

Check only the areas that apply to the package. Use the corresponding
skill for details and report each underlying issue once.

### Package structure and dependencies

- Confirm that the active project and `src/<PackageName>.jl` identify the
  same package. For a trusted checkout, check the loaded file with
  `pathof(MyPkg)` after importing the actual package.
- Check that runtime, test, documentation, and tooling dependencies are
  declared in the appropriate projects rather than mixed into `[deps]`.
- For Julia 1.13 development, look for a `[workspace]` that includes applicable
  `test`, `docs`, or `benchmark` projects. Each project must declare the
  packages it imports. Workspace projects do not inherit root dependencies.
  Check standard libraries too. A direct run can find an undeclared
  import through `@stdlib` or a shared environment on `LOAD_PATH`.
- For package extensions, verify that the core works without the optional
  package and that both import orders enable the documented behavior.
  A test workspace may already include the trigger. Check the consumer
  environment separately with [[developing-julia-package]].
- Check dependency and Julia compatibility bounds, especially before
  registration or release.

### API and implementation

- Check whether exports and `public` declarations match the documented API.
  Use [[fixing-julia-exports]] to check downstream compatibility. Verify
  public behavior first and import any tested internal helper explicitly.
- Look for Julia-idiomatic multiple dispatch, clear configuration and result
  types, useful docstrings, and actionable exceptions.
- For a performance report, separate import and first-call costs from warm
  calls with [[precompiling-julia-package]]. Check that precompile workloads
  are representative, inexpensive and free of external side effects.
- Use [[profiling-julia-performance]] to locate hot code. Treat a slice,
  an abstract field or an inference warning as a hypothesis. To report a
  measured regression, compare the same workload and results with a baseline
  using [[applying-julia-performance-tips]]. Record input types, sizes,
  Julia version, timings and allocations.

### Tests, docs, and tooling

- Inspect `test/runtests.jl` and the test project. For trusted code, follow
  [[testing-julia-package]] and verify `julia --project -e 'using Pkg; Pkg.test()'`
  from the package root. Identify which assertions actually ran. Label
  focused runs, skipped suites and discovery-only checks explicitly.
- Check public documentation, Documenter builds and the scope of doctests
  with [[documenting-julia-package]]. A docstring-only check skips manual
  examples.
- For JuliaCheck.jl, follow [[using-juliacheck]] to verify the inputs,
  configuration and report. Distinguish syntax errors from style findings.
- Use JET.jl, Aqua.jl, JuliaFormatter.jl, or profiling tools only where they
  answer a relevant audit question. Treat them as optional.

### Apps and release readiness

- If the package provides a CLI app, inspect its `@main` entry point, `[apps]`
  declarations, argument handling, exit codes and stdout/stderr behavior
  with [[creating-julia-app]]. Account for experimental Pkg app support.
- For a package intended for registration, check versioning, compatibility,
  tests and registry-specific criteria with [[generating-julia-package]].
  Keep unrelated recommendations separate from registration readiness.

## Report findings with evidence

Include the following details for each finding.

1. **Category** — choose the primary impact.
   - `REGISTRY BLOCKER` — a specific registry requirement is unmet. Cite
     the rule and distinguish an [AutoMerge](https://juliaregistries.github.io/RegistryCI.jl/stable/guidelines/)
     failure from a rejection of registration.
   - `CI FAILURE` — a workflow or required test fails. Identify the job,
     revision and failing step.
   - `USER-FACING BUG` — affects runtime behavior or correctness.
   - `RECOMMENDED BEFORE ANNOUNCEMENT` — worth fixing before public release.
   - `POLISH` — optional improvements to style, documentation or tooling.
2. **Priority** — high, medium, or low, based on user impact and release risk.
3. **Evidence** — file and line(s), command output, or a concise explanation of
   what is missing. Do not infer a defect from an absent convention alone.
4. **Why it matters** — the concrete consequence for users, maintainers,
   compatibility, or reproducibility.
5. **Suggested change** — a specific implementation or workflow the maintainer
   can review.

Group related observations and avoid repeating a single root cause as several
findings. Separate confirmed issues from questions that need maintainer intent
or additional runtime evidence. End with a short summary of strengths,
highest-priority fixes, and the checks that were or were not run.

If the user asks you to apply fixes, do a brief re-audit afterward. Fixes can
enable checks that were previously hidden (for example, a missing test
environment may have been masking a failing test), so re-run the relevant
commands before giving a final go/no-go.

For release readiness, give a go/no-go recommendation for the requested
release. Assess registry submission, CI and public announcement separately.
State which checks remain unknown. A failed docs build can block publication
while the package still meets the registry's installation and loading criteria.
