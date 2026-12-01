# Python BUILD check in vrg-validate — implementation plan

- **Epic:** vergil-project/.github#1914
- **Planning issue:** vergil-project/.github#1211 (review history is in its comments)
- **Status:** approved

> **For agentic workers:** each task is one issue and one PR in the repo named
> in its heading, worked with `issue-implement`. Operational tasks are worked
> with `issue-deploy`. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `vrg-validate` and CI run `uv build` as Python's BUILD check, with
its evidence recorded and staged, so a broken Python release build fails on
the PR.

**Architecture:** vergil-actions adds the inert `python/build` entry to the
CI evidence report contract and is released first. vergil-tooling then turns
BUILD on for Python, which turns on CI's `build` job through
`vrg-ci-resolve`'s `build-enabled` output, with no workflow change. Unit tests
and the two releases are the validation, and Task 4's own PR runs the new
check through CI. There is no fixture run and no check of the released check
in a consumer repo: a fault there first shows on a Python repo's next PR and
is fixed forward (spec §6.3).

**Tech Stack:** Python 3 and pytest (vergil-tooling), bash
(`reports.sh` and `tests/reports.test.sh`), uv.

**Spec:** [`spec.md`](spec.md) in this directory. Executors read both.

## Global Constraints

- The BUILD command is Python's existing `build_cmd`, `["uv", "build"]`,
  unchanged: the check runs the release job's command.
- The report file is `quality-build.log`, a transcript; its tool is `uv`,
  recorded with `uv --version`.
- The `python/build` contract entry is released before vergil-tooling turns
  BUILD on for Python.
- Out of scope: wheel-content checks, `twine check`, `uv build --no-sources`,
  any change to the release job's build or `uv publish`, cleaning `dist/`.
- Every linter, formatter and test runs through `vrg-container-run`; a task is
  done only when `vrg-container-run -- vrg-validate` passes.

## Review Focus

- **vergil-tooling's own validate runs `uv build` from Task 4's commit on.**
  The task's own `vrg-container-run -- vrg-validate` must pass with the BUILD
  stage running, and leave no untracked file (`dist/` and `*.log` are
  ignored). Task 4, Step 6.
- **CI's `build` job turns on for Python repos.** `vrg-ci-resolve` reports
  `build-enabled` `true` for Python, and every test that pinned it `false` for
  Python is changed, not deleted. Task 4, Step 1.
- **The evidence contract has no Python special case left.** Every
  `reports.test.sh` loop and branch that excluded Python's build gate includes
  it. Task 2, Step 1.
- **An old tooling release does not fail Python's build leg.** On a
  vergil-tooling release before 2.1.349, the build transcript is not expected
  and only a `::notice::` names it, as for Rust and TypeScript. Task 2,
  Step 1.
- **A failing `uv build` fails validate.** Task 4, Step 1.

## Delivery table

| ID | Repo | Kind | Delivers | Blocked by | Group |
| --- | --- | --- | --- | --- | --- |
| 1 | .github | task (#1915) | Spec and plan, this PR | — | - |
| 2 | vergil-actions | task | The `python/build` evidence entry, its tests and docs | — | - |
| 3 | vergil-actions | deployment | vergil-actions release attested; `v2.1` carries Task 2 | 2 | - |
| 4 | vergil-tooling | task | BUILD on for Python: flag, transcript, evidence, tests, site docs | 3 | - |
| 5 | vergil-tooling | deployment | vergil-tooling release attested; it carries Task 4 | 4 | - |
| doc-review | vergil-tooling | bookend | Documentation review: python-build-check | 2, 4 | - |
| retrospective | .github | bookend | Retrospective: python-build-check | all | - |

- **Why Task 4 waits on Task 3, not Task 2.** Task 4's own PR turns on
  vergil-tooling's CI `build` job, which stages through vergil-actions at
  `@v2.1`. A `v2.1` without `python/build` stages nothing for that leg, so
  the entry must be released, not only merged, first (spec §6.1).
- **No fixture run.** The fixture-run rule would seed one on
  `vergil-fixture-python-lib`. The spec drops it (§6.3). Task 4's own PR
  runs the check through CI, but vergil-tooling's CI installs vergil-tooling
  from the PR's checkout, never from a release, so no task runs the released
  check in a consumer repo. A fault in that path first shows on a Python
  repo's next PR after Task 5, and is fixed forward.
- **No groups.** The two code tasks are in different repos with a release
  between them.
- **Filing.** Tasks 2–5 and the two bookends are filed at epic-create's
  filing step, each in its repo, linked under #1914, with the `Blocked-by:`
  refs above. Task 1 is #1915.

## Reset points

- **After Task 2 merges:** the human releases vergil-actions so the rolling
  `v2.1` tag carries Task 2, then posts the attestation Task 3 names if the
  release leaves no release record. Task 3 then runs.
- **After Task 4 merges:** the human releases vergil-tooling with
  `vrg-release`. Its `Released:` record is Task 5's precondition. Task 5 then
  runs, and the documentation review and retrospective follow.

---

### Task 2: The `python/build` evidence entry (vergil-actions)

Spec §6.1.

**Files:**

- Modify: `actions/ci/evidence/reports/reports.sh` (the header table, the
  "today Rust and TypeScript" comment at line 37, `has_contract`,
  `report_files`, `report_tools`)
- Modify: `actions/ci/evidence/reports/tests/reports.test.sh`
- Modify: `docs/site/docs/actions/ci-evidence-reports.md`
- Modify: `docs/site/docs/workflows/ci-quality.md` (the per-language
  evidence table, around lines 144–153)

**Interfaces:**

- Produces: `report_files python build` prints `quality-build.log`;
  `report_tools python build` prints `[{"name":"uv"}]`; `has_contract python
  build` succeeds. Task 4's evidence (`TOOL_EVIDENCE["python"][BUILD]`) names
  the same file and tool.

- [ ] **Step 1: Change the tests first.**
  - Add `python/build:quality-build.log` to the passing-leg missing-report
    loop (around line 665) and `python/build` to the failing-leg loop (around
    line 696).
  - Remove the Python exclusion `[ "$language" = python ] || gates="${gates}
    build"` (around line 917), so every language's gate list has `build`.
  - In `old-release-expect-passes-without-transcripts` (around line 1449),
    drop the Python branch: every language, Python included, must pass
    `assert_ok_no_error`.
  - Add `python` to the `for language in rust typescript` loop that names
    the `old-release-${language}-build-stages-nothing` cases (around line
    1420).
  - Add `case_stage python-build-stages-the-build-transcript python build
    "quality-build-1.0.log " quality-build.log quality-ruff.json` beside the
    Rust and TypeScript `*-build-stages-the-build-transcript` cases (around
    lines 590 and 597).
  - Loop `expect-build-enabled-requires-the-build-transcript` (around line
    1334) over `rust python`, so expect mode with `BUILD_ENABLED=true`
    requires Python's `quality-build-<ver>.log` and fails without it.
  - Add a case asserting `report_tools python build` prints
    `[{"name":"uv"}]` exactly, beside the existing per-entry tools cases.
- [ ] **Step 2: Run them and see them fail.**
  Run: `vrg-container-run -- bash actions/ci/evidence/reports/tests/reports.test.sh`
  Expected: the new Python build cases fail (no contract for `python/build`).
- [ ] **Step 3: Add the entry.** `python/build` joins `has_contract`'s Python
  line, `report_files`' `rust/build | typescript/build` arm, and
  `report_tools` as `python/build) printf '%s\n' '[{"name":"uv"}]' ;;`. Add
  the header table row `python build quality-build.log* uv` in the Python
  block, and change line 37's "(today Rust and TypeScript)" to name Python,
  Rust and TypeScript.
- [ ] **Step 4: Run the tests again.** Same command; expected: all pass.
- [ ] **Step 5: Docs.** In `ci-evidence-reports.md`, change the same sentence
  (line 37) and add Python's build row to any per-language table that lists
  the build entries. In `ci-quality.md`, add a `python` `build`
  `quality-build.log`* `uv` row beside the Rust and TypeScript build rows.
- [ ] **Step 6:** `vrg-container-run -- vrg-validate` green; commit with
  `vrg-commit`.

### Task 3: vergil-actions release attested (deployment)

Blocked by Task 2. Spec §6.3 step 1.

- **Intro:** Task 4 turns on Python's CI `build` leg, which stages its
  evidence through vergil-actions at the rolling `v2.1` tag. This task
  confirms the `python/build` entry is in that tag before Task 4 starts.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-actions#<Task 2>` exits 0. If it exits 4 (no record),
  the precondition is human-attested instead, by a comment on this task
  whose text is `Release attested: vergil-actions v2.1.<Z> carries
  vergil-project/vergil-actions#<Task 2's PR>.`
- **Procedure (agent-safe):**
  1. The release-record check above.
  2. In the vergil-actions main clone: `vrg-git fetch origin --tags`, then
     `vrg-git merge-base --is-ancestor <Task 2's merge commit> v2.1`, and the
     same against the attested `v2.1.<Z>` tag when there is no record. Each
     exits 0.
- **Acceptance:** the record check passes or the attestation is present, and
  the `v2.1` ancestry check exits 0 (and the `v2.1.<Z>` one, on the
  attestation path); the result names the release version.

### Task 4: BUILD on for Python (vergil-tooling)

Blocked by Task 3. Spec §6.2.

**Files:**

- Modify: `src/vergil_tooling/lib/languages.py` (Python's `EcosystemInfo`,
  `PYTHON_REPORT_FILES`, `_TRANSCRIPTS`, `TOOL_EVIDENCE`)
- Test: `tests/vergil_tooling/test_languages.py`,
  `tests/vergil_tooling/test_vrg_ci_resolve.py`,
  `tests/vergil_tooling/test_vrg_validate.py`
- Docs: `docs/site/docs/guides/validation-matrix.md` (line 22, and the
  paragraph at lines 237–246 that lists the BUILD languages, naming
  `uv build`),
  `docs/site/docs/guides/ci-architecture.md` (lines 99, 148, 551),
  `docs/site/docs/reference/cli-tools-overview.md` (the "Rust and
  TypeScript" BUILD line, around 3575),
  `docs/site/docs/standards/development/python/overview.md`,
  `docs/site/docs/guides/ci-evidence-convention.md`

**Interfaces:**

- Consumes: Task 2's contract (`python/build`, `quality-build.log`, tool
  `uv`), released by Task 3.
- Produces: `ecosystem_metadata("python").validate_build is True`;
  `language_commands("python", CheckKind.BUILD) == [["uv", "build"]]`;
  `vrg-ci-resolve` `build-enabled` `"true"` for Python.

- [ ] **Step 1: Write the failing tests.**
  - `test_languages.py`: `test_python_build_check_enabled` asserts
    `ecosystem_metadata("python").validate_build is True` and
    `language_commands("python", CheckKind.BUILD) == [["uv", "build"]]`.
    `test_build_kind_off_for_every_other_language` loops over
    `("go", "cpp")` only, its comment naming Python among the languages that
    have it on. `test_python_report_files_contract` expects
    `"quality-build.log"` right after `"quality-ty.log"`.
    `test_build_transcript_records_the_release_build_unchanged` loops over
    `("rust", "typescript", "python")`, so Python's BUILD transcript is
    checked by the existing test, not a separate one.
  - `test_vrg_ci_resolve.py`: `test_cli_json_is_the_default` (Python)
    expects `"build-enabled": "true"`. `test_ci_resolve_build_enabled`
    keeps its off-then-on shape on a language still off: Go, with
    `_python_with_build` becoming `_go_with_build`. Add
    `test_ci_resolve_build_enabled_for_python`, mirroring the TypeScript one.
  - `test_vrg_validate.py`: a `_run_python_build(tmp_path, build_rc)` helper,
    modelled on `_run_rust_build`, on a bootstrapped Python repo (the files
    the existing Python stage tests write). `test_python_build_runs_uv_build`
    asserts rc 0, that the last command run is `uv build`,
    `read_record(tmp_path).passed == ("install", "build")`, and, as the Rust
    tests do, that `quality-build.log` holds the `$ uv build` line and the
    `uv --version` probe and ends with `exit status: 0`.
    `test_python_build_failure_fails_validate` (build rc 1) asserts rc 1,
    `not_passed == ("build",)`, `"1 of 1 build command(s) failed"` in the
    output, and a `quality-build.log` ending with `exit status: 1`. `test_check_build_nothing_to_run` moves to Go, as
    `test_ci_resolve_build_enabled` does. Delete this file's
    `_python_with_build` helper, which becomes a no-op, so its three callers
    run on the real default.
- [ ] **Step 2: Run them and see them fail.**
  Run: `vrg-container-run -- uv run pytest tests/vergil_tooling/test_languages.py tests/vergil_tooling/test_vrg_ci_resolve.py tests/vergil_tooling/test_vrg_validate.py -q`
  Expected: the new and changed tests fail; nothing else does.
- [ ] **Step 3: Turn it on.** In `languages.py`: `validate_build=True` on
  Python's `EcosystemInfo`, with a comment that the check runs the release
  job's `uv build` (spec §6.2); `BUILD_REPORT` in `PYTHON_REPORT_FILES` after
  `TY_REPORT`; `CheckKind.BUILD: (Transcript("uv", BUILD_REPORT, (),
  (("uv", "--version"),)),)` in `_TRANSCRIPTS["python"]`; and
  `CheckKind.BUILD: {"uv": (BUILD_REPORT,)}` in `TOOL_EVIDENCE["python"]`.
  Update the comment above `PYTHON_REPORT_FILES` to name the BUILD gate's
  transcript.
- [ ] **Step 4: Run the whole test suite.**
  Run: `vrg-container-run -- uv run pytest -q`
  Expected: pass. Any other test that pinned Python's BUILD off, or listed
  the exact commands or stages a Python run makes, is updated to the new
  behaviour, never deleted or skipped.
- [ ] **Step 5: Docs.** Name Python beside Rust and TypeScript on each line
  listed under Files. In `ci-evidence-convention.md`: a Python `quality`
  (build) row (`uv`, `quality-build.log`) in the per-language report table
  (around lines 323–325), `quality-build.log` in the `quality` row of the
  Python required-files table (around line 226), unversioned like the other
  quality transcripts there, and
  Python in the paragraph at line 352. In the Python standards overview, a
  short paragraph on the BUILD check, as #4521 added to the Rust overview.
- [ ] **Step 6:** `vrg-container-run -- vrg-validate` green, with the BUILD
  stage running `uv build`; `vrg-git status --porcelain` empty afterwards;
  commit with `vrg-commit`.

### Task 5: vergil-tooling release attested (deployment)

Blocked by Task 4. Spec §6.3 step 2.

- **Intro:** marks Task 4 released, so the check reaches every Python repo
  (spec §6.3). The release's
  own install stage installs it; nothing is left over to deploy.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-tooling#<Task 4>` exits 0.
- **Procedure:** that check, alone; nothing is installed.
- **Acceptance:** the check passes; the result names the release version.

### Bookends

- **Documentation review** (vergil-tooling, `Plan task: doc-review`),
  blocked by Tasks 2 and 4: confirm the vergil-tooling and vergil-actions
  site docs name Python wherever the BUILD languages or build transcripts
  are listed, spawning a per-repo doc task for any repo that still needs a
  change.
- **Retrospective** (.github, `Plan task: retrospective`), blocked by every
  other task.

## Evolution during execution

These entries were written at the retrospective (2026-12-01), from the task
records named in each, and approved by the human with the retrospective.
They were not appended when each change happened.

- **2026-12-01 — Task 4 found one more Python BUILD-off pin than the plan
  named.** Besides the tests Task 4 listed, `test_build_on_for_typescript`
  also looped over Python with BUILD off, and two test fakes had to accept
  the new `transcript=` keyword. The run settled both as Tier A items
  (vergil-project/vergil-tooling#5554, N0.2 and N0.3); the plan's tasks did
  not change.
- **2026-12-01 — Task 4's submit waited for a release.** The first run of
  Task 4 stopped at submit on a release lock: vergil-tooling release 2.1.365,
  unrelated to this epic, held the repository. The human ruled to wait, and
  a second run resumed at submit with `vrg-submit-pr --wait-for-release`,
  merging vergil-project/vergil-tooling#5625. No task was added or changed.
- **2026-12-01 — one task added by the documentation sweep.** Task 2's merge
  review noted that the `rust test` row of the `reports.sh` header table lost
  a space of padding. The note was recorded on the documentation-review
  bookend, vergil-project/vergil-tooling#5556, and the sweep spawned
  vergil-project/vergil-actions#1509 for it under the epic, as per-repo doc
  tasks are spawned. It merged as vergil-project/vergil-actions#1510.
