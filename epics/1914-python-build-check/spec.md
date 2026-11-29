# Python BUILD check in vrg-validate — design

- **Epic:** vergil-project/.github#1914
- **Planning issue:** vergil-project/.github#1211 (review history is in its comments)
- **Status:** approved

## 1. Intent

Turn on the language-neutral BUILD check for Python, so `vrg-validate` and CI
run `uv build` on every PR. A broken release build (packaging metadata, the
build backend, the files that reach the sdist and wheel) then fails on the PR,
not first in the release job after the release PR has merged.

This epic is deliberately small: it turns on a check that already exists and
adds the evidence entries that go with it, following the shape Rust used.

## 2. Why

Epic vergil-project/.github#1174 added the BUILD check kind and turned it on
for TypeScript; epic vergil-project/.github#1165 turned it on for Rust. Its
spec (`epics/1174-ts-full-cycle/spec.md`, §6.5 and §6.10) left Python to this
planning item, with a Python fixture run (which this epic replaces with live
use, §6.3). Python's tests never exercise
`uv build`, so packaging faults surface only at release today.

## 3. Goals, non-goals, anti-goals

### Goals

- `vrg-validate` runs `uv build` as the BUILD check for Python, locally and in
  CI, and CI's `build` job runs for Python repos.
- The BUILD leg's evidence (`quality-build.log`, tool `uv`) is recorded and
  staged, so the release-time evidence gate accepts it.
- Unit tests cover the change, and vergil-tooling's own PR runs it through CI
  (§6.3).

### Non-goals

- Checking the wheel's contents (which files it holds), `twine check`, or
  `uv build --no-sources`.
- Changing the release job's build command or `uv publish`.
- Cleaning `dist/` between local runs.

### Anti-goals

- The BUILD check runs a different command from the release job.
- A Python repo's CI goes red because the evidence contract lacks a
  `python/build` entry.

## 4. Current state

- **vergil-tooling `lib/languages.py`:** `CheckKind.BUILD` runs the
  ecosystem's `build_cmd` only when `EcosystemInfo.validate_build` is set.
  Python's `build_cmd` is `["uv", "build"]` with `validate_build` unset.
  Rust and TypeScript each also have a BUILD `Transcript`
  (`BUILD_REPORT = "quality-build.log"`), a `TOOL_EVIDENCE` BUILD entry, and
  `BUILD_REPORT` in their `*_REPORT_FILES`.
- **vergil-tooling `vrg-ci-resolve`:** its `build-enabled` output is `"true"`
  when the language has a BUILD command, and it is the one source CI reads, so
  the flag turns on CI's `build` job with no workflow change.
- **vergil-actions `actions/ci/evidence/reports/reports.sh`:** the per-language
  report contract has `rust/build` and `typescript/build` (`quality-build.log`)
  but no `python/build`. A leg with no entry only warns and stages nothing, and
  in enforcing mode the release-time evidence gate rejects the empty payload.
- **Python repos** (the nine local clones checked) all declare a
  `[build-system]` backend (setuptools or hatchling) and git-ignore `dist/`.
  Each already runs `uv build` in its release job.
- **Python repos' CI** calls vergil-actions' reusable workflows at the moving
  `@v2.1` tag.
- **Precedent:** vergil-tooling#4521 turned BUILD on for Rust: the flag, the
  evidence entries, tests and four site-docs pages.

## 5. Approaches considered

1. **Turn on the existing flag, with its evidence entries (chosen).** The
   check, CI job and evidence pipeline already exist; Python needs the same
   entries Rust and TypeScript have. Smallest change, and validate and release
   run one command.
2. **Build into a scratch directory** (`uv build -o <tmp>`) to keep `dist/`
   clean locally. Rejected: the BUILD check would no longer run the release
   job's command, and `dist/` is git-ignored fleet-wide.
3. **Add a wheel-content check as well.** Rejected for this epic: it is new
   behaviour with no request behind it, and would grow a near-ad-hoc change
   into a design project.

## 6. Design

### 6.1 vergil-actions: the `python/build` evidence entry

Add `python/build` to `reports.sh`'s contract, with report file
`quality-build.log` (a transcript) and tools `[{"name":"uv"}]`, updating the
table comment and its tests. Add Python wherever the BUILD languages are
listed: the `reports.sh` header comment ("today Rust and TypeScript") and the
same sentence in `docs/site/docs/actions/ci-evidence-reports.md`. The entry is inert until vergil-tooling turns
BUILD on for Python (expect mode checks `build` only when `BUILD_ENABLED` is
`true`), so it lands and is released first.

### 6.2 vergil-tooling: turn BUILD on for Python

- Set `validate_build=True` on Python's `EcosystemInfo`; `build_cmd` stays
  `["uv", "build"]`.
- Add a Python BUILD `Transcript("uv", BUILD_REPORT, (), (("uv", "--version"),))`,
  a `TOOL_EVIDENCE["python"][CheckKind.BUILD] = {"uv": (BUILD_REPORT,)}`
  entry, and `BUILD_REPORT` in `PYTHON_REPORT_FILES`.
- Tests and site docs as vergil-tooling#4521 did for Rust (the validation
  matrix, CI architecture, CLI overview and the Python standards page), plus
  `docs/site/docs/guides/ci-evidence-convention.md`, which postdates #4521:
  a Python build row in its per-language report table, a Python
  `quality-build.log` transcript entry, and Python in the paragraph naming the
  languages with a `build` gate.
- vergil-tooling is itself a Python repo, so its own validate runs the check
  from this change on.

### 6.3 Rollout and validation

1. The vergil-actions change merges and a vergil-actions release moves
   `v2.1` (human).
2. The vergil-tooling change merges and a vergil-tooling release ships it
   (human).

No fixture run. The fixture-run rule would seed one, since the change reaches
every Python repo's CI, but this change is small. The validation is the unit
tests, the vergil-tooling change's own PR, whose CI runs the BUILD check and
stages its evidence, and the deployments. That PR's CI installs vergil-tooling
from its checkout, not from a release, so nothing runs the released check in a
consumer repo before the fleet picks it up: a fault in that path first shows
on a Python repo's next PR after the release, and is fixed forward. A larger
or riskier change would still get its fixture run.

## 7. Failure model

- A Python repo whose `uv build` is broken fails BUILD on its next PR after
  the release. That is the purpose; the same build would already fail its
  release.
- A missing or empty `quality-build.log` fails the CI leg, as for Rust.
- A fault the unit tests and vergil-tooling's own PR miss shows on a Python
  repo's first PR after the release, and is fixed forward.

## 8. Left to the builder

- The exact wording of the docs updates and test layout, following #4521.
