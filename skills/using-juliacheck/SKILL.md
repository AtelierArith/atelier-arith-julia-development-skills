---
name: using-juliacheck
description: Use when running JuliaCheck.jl on Julia files or directories, selecting rules and configuration, interpreting JSON reports, or enforcing rule checks in CI.
---

# Check Julia source with JuliaCheck.jl

[JuliaCheck.jl](https://github.com/tiobe/JuliaCheck.jl) uses JuliaSyntax to
check source files without executing the target package. A finding is a
rule violation. Check correctness separately with [[testing-julia-package]].

## Choose an environment

Reuse a project-provided tooling environment and its pinned version when
available. For a one-off check on Julia 1.13, run these commands from the
package root in the same shell. The temporary project keeps the checker
out of the target package's runtime dependencies.

```sh
checker_project=$(mktemp -d) &&
julia --startup-file=no --project="$checker_project" -e 'using Pkg; Pkg.add("JuliaCheck")' &&
julia --startup-file=no --project="$checker_project" -m JuliaCheck --version &&
julia --startup-file=no --project="$checker_project" -m JuliaCheck --help
```

Treat the installed version's `--help` output as the source of truth for
CLI flags. Do not copy options from the default branch's documentation unless
the installed release lists them. For example, the registered
[JuliaCheck 0.64.0](https://github.com/tiobe/JuliaCheck.jl/tree/v0.64.0)
does not accept `--diff`; passing that development-only flag exits before
checking any files. Check the selected release's Julia compatibility as well.

For CI, use a dedicated tooling project with a reviewed resolution, instantiate
it and set `checker_project` to its path. Keep the project's existing version
pin unless an upgrade is needed. If a policy checks only changed files or lines,
verify that the pinned release supports the mechanism and state which scope was
actually checked.

## Select inputs and rules

Pass the intended directory once. The checker finds Julia files recursively.
Avoid overlapping arguments such as a file and a glob that also matches it.
Replace `src` with the requested paths and ensure they contain Julia files.

```sh
julia --startup-file=no --project="$checker_project" -m JuliaCheck \
  --no-config --enable module-name-casing single-module-file -- src
```

- `--enable` consumes a list of rule IDs. Put `--` before the input paths
  so the last option cannot absorb a path as another ID. Omit `--enable`
  to use the configured rule set.
- Pass `--config juliacheck.toml` when that file defines the project's
  policy. Without explicit configuration, JuliaCheck can read a user's
  settings. Use `--no-config` to ignore configuration files. These two
  flags are mutually exclusive.
- For JuliaCheck 0.64, `--enable` replaces the configured selection. Use
  `--option line-length-limit:max_line_length=100` to adjust a setting
  while retaining the selected rules.

For example, put this in `juliacheck.toml` to select one rule. Use
`--config juliacheck.toml -- src` in place of the options and paths above.

```toml
[rules]
enable = ["module-name-casing"]
```

## Read the report and decide CI status

In JuliaCheck 0.64, a parse error produces a nonzero exit and other files
may still appear in the report. Treat that run as incomplete. Ordinary rule
findings can produce exit code zero. An empty directory can also yield an
empty report.

For a CI policy requiring zero findings under the project's rules, check
for the expected entry point and evaluate the report only if the checker
succeeds. Replace `src/MyPkg.jl` with the actual module path. This example
uses `jq`, `checker_project` and the `juliacheck.toml` above.

```sh
test -f src/MyPkg.jl &&
report_dir=$(mktemp -d) &&
julia --startup-file=no --project="$checker_project" -m JuliaCheck \
  --config juliacheck.toml --output json --outputfile "$report_dir/findings.json" -- src &&
jq -e 'type == "array" and length == 0' "$report_dir/findings.json"
```

Keep the exit status of this chain as the CI step's status. The fresh path
prevents a stale report from being reused. Use `--outputfile` because the
checker also prints progress to the terminal.

For a baseline or selected-rule policy, inspect only the findings that
policy covers. Normalize filenames relative to the checkout before comparing
reports. A directory input can yield absolute paths while an explicit file
argument can yield a relative path. Report `filename`, `line_start`, `rule_id`
and `user_message`. Verify the workflow on a clean file, an intentional
violation and a parse error before relying on its status.
