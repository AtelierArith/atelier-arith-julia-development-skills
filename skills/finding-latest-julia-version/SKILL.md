---
name: finding-latest-julia-version
description: Use when resolving the latest stable Julia version, selecting a patch release in a particular minor series, or matching an official binary and its checksum.
---

# Finding the latest stable Julia version

Use Julia's [release metadata](https://julialang-s3.julialang.org/bin/versions.json)
for an exact version string. The highest stable version, the current LTS
and the newest patch in a supported series can differ. Check the
[Julia downloads page](https://julialang.org/downloads/) for the current LTS
designation. Respect any project constraints on supported versions.

## Select a stable release

Set `series='1.11'` to restrict the search to 1.11.x, or leave it empty for
all stable releases. Compare the three components numerically. Retain the
same metadata for an optional binary lookup.

```sh
series=''
metadata=$(curl -fsSL https://julialang-s3.julialang.org/bin/versions.json) &&
version=$(printf '%s\n' "$metadata" | jq -er --arg series "$series" '
  to_entries
  | map(select(.value.stable == true) | .key
        | select(test("^[0-9]+[.][0-9]+[.][0-9]+$"))
        | select($series == "" or startswith($series + ".")))
  | max_by(split(".") | map(tonumber))
  // error("No matching stable Julia release")
') &&
printf '%s\n' "$version"
```

If `jq` is unavailable, use this independent Python 3 example. Set `series`
inside the script to restrict it.

```sh
python3 - <<'PY'
import json
import re
from urllib.request import urlopen

series = ""
with urlopen("https://julialang-s3.julialang.org/bin/versions.json", timeout=30) as response:
    releases = json.load(response)
matches = [
    v for v, info in releases.items()
    if info.get("stable") is True and re.fullmatch(r"[0-9]+[.][0-9]+[.][0-9]+", v)
    and (not series or v.startswith(series + "."))
]
if not matches:
    raise SystemExit("No matching stable Julia release")
print(max(matches, key=lambda v: tuple(map(int, v.split(".")))))
PY
```

Report the version and source. For a version-only request, stop here.
If the requested series has no stable release, report that explicitly.
Do not silently substitute a different series.

## Match a binary when requested

After the `jq` example succeeds, list the available platform and file format
pairs for that exact release. A single platform can offer multiple formats.

```sh
printf '%s\n' "$metadata" | jq -er --arg v "$version" '
  .[$v].files[] | [.triplet, .extension] | @tsv'
```

Use the exact pair from the list. This example selects an Apple Silicon
tarball. Keep the URL and SHA-256 from the same record.

```sh
triplet=aarch64-apple-darwin14
extension=tar.gz
file=$(printf '%s\n' "$metadata" | jq -ec \
  --arg v "$version" --arg t "$triplet" --arg ext "$extension" '
  .[$v].files
  | map(select(.triplet == $t and .extension == $ext))
  | if length == 1 then .[0] else error("Expected exactly one Julia binary") end
') &&
url=$(printf '%s\n' "$file" | jq -er '.url') &&
sha256=$(printf '%s\n' "$file" | jq -er '.sha256') &&
printf '%s\n%s\n' "$url" "$sha256"
```

Only continue after a successful match. For an already downloaded archive,
set `archive` to its local path and check it before extracting. Stop on any
error or mismatch.

```sh
archive=julia.tar.gz
if command -v sha256sum >/dev/null 2>&1; then
  printf '%s  %s\n' "$sha256" "$archive" | sha256sum -c -
else
  printf '%s  %s\n' "$sha256" "$archive" | shasum -a 256 -c -
fi
```

## If the release metadata is unavailable

Check the stable release on [Julia Downloads](https://julialang.org/downloads/)
or the [older releases](https://julialang.org/downloads/oldreleases/) for a
specific series. If only GitHub is reachable, this gives the release marked
latest there. Label it as a fallback because release designations can differ.

```sh
curl -fsSL https://api.github.com/repos/JuliaLang/julia/releases/latest |
  jq -er 'select(.draft == false and .prerelease == false) | .tag_name
          | select(test("^v[0-9]+[.][0-9]+[.][0-9]+$")) | ltrimstr("v")'
```

For installation guidance, see [[installing-julia]].
