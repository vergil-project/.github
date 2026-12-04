# drop-codeql: remove CodeQL from the fleet — implementation plan

- **Epic:** vergil-project/.github#2029
- **Planning issue:** vergil-project/.github#2028 (review history is in its
  comments)
- **Status:** draft

> **For agentic workers:** each code task is one PR, run with
> `issue-implement`; each deployment task is run with `issue-deploy`. Steps
> use checkbox (`- [ ]`) syntax for tracking.

**Goal:** no fleet repo runs CodeQL or requires a CodeQL check, and nothing
of CodeQL is left in vergil-actions or vergil-tooling except the
`github/codeql-action/upload-sarif` uploads that Semgrep and Trivy use.

**Architecture:** the spec's four steps (§6.1), each released before the
next starts. Step 1 (Tasks 2–3) changes the rulesets; step 2 (Tasks 4–5)
removes the job and the action under `v2.1`, leaving `run-codeql` as an
input with no effect; step 3 (Tasks 7–8 and 9a–9l) removes and releases
the rest of the tooling and removes every caller's `run-codeql: false`
line; step 4 (Tasks 10–11)
deletes the input. Three fixture runs (Task 6) check the step 2 release
on repos that used to run CodeQL.

**Tech Stack:** GitHub Actions reusable workflows and composite actions,
Bash tests run with `yq` (vergil-actions); Python 3 and pytest
(vergil-tooling); Zensical/MkDocs site docs.

**Spec:** [`spec.md`](spec.md) in this directory. Section references (§6.1)
are to it.

## Global Constraints

- **The fleet** is every repo in `vergil-project`, `mnemosys-project` and
  `logical-minds-foundry` (§3). Today that is these 24 repos:
  - `vergil-project`: `.github`, `docs`, `packages`, `vergil-actions`,
    `vergil-claude-plugin`, `vergil-containers`,
    `vergil-fixture-python-app`, `vergil-fixture-python-lib`,
    `vergil-fixture-rust-app`, `vergil-fixture-rust-lib`,
    `vergil-fixture-ts-app`, `vergil-fixture-ts-lib`, `vergil-python`,
    `vergil-services`, `vergil-tooling`, `vergil-vm`;
  - `mnemosys-project`: `.github`, `docs`, `melete`;
  - `logical-minds-foundry`: `.github`, `docs`,
    `mq-gateway-replay-lab`, `mq-resiliency-lab-for-linux`,
    `mq-resiliency-observability`.

  A deployment task re-lists each org with `vrg-gh repo list <org>
  --no-archived --json name` when it runs and adds any repo created since.
- **The callers that pass `run-codeql: false`** (§3): vergil-actions
  (Task 4) and the twelve repos of Tasks 9a–9l.
- **Order** (§6.1): a step's tasks start only once the step before it is
  released. The `Blocked by` column enforces it; never start a task early.
- **Stays** (§5): `github/codeql-action/upload-sarif` in the Semgrep, Trivy
  and container publish actions; the required GHAS `Trivy` check and code
  scanning; the `run-standards` input; the callers' `@v2.1` pins.
- **History is never edited** (§5): `releases/`, `CHANGELOG.md`,
  `docs/specs/`, `docs/plans/`, closed epics' documents, recorded test
  fixtures (`tests/vergil_tooling/fixtures/`).
- **The completeness check** for a repo, run from the task's worktree:

  ```bash
  vrg-git grep -n -i 'codeql' -- . ':!releases' ':!CHANGELOG.md' \
    ':!docs/specs' ':!docs/plans' ':!tests/vergil_tooling/fixtures'
  ```

  Each task says which lines may remain. Two kinds always may:
  - a line naming `codeql-action/upload-sarif`;
  - a test line that asserts CodeQL is absent (such as `"CodeQL" not in
    UPLOADED_CHECK_JOBS`, or `.jobs.codeql` being absent), or that uses
    `CodeQL` as sample check-name data for code that treats check names
    generically. Never delete such a line to satisfy the check. Each task
    lists the test files that keep one in its PR notes, and the
    documentation review accepts them.

## Review Focus

The failure modes the spec implies that no test exercises, most likely to
bite first. Each is pinned in the task that owns it.

1. **A PR stuck on a required CodeQL check that never reports.** If the
   step 2 release lands while any fleet ruleset still requires
   `security / codeql` or `CodeQL`, every PR in that repo waits forever.
   Pinned in Task 3, whose acceptance audits every fleet repo, and by
   Task 4 being blocked by Task 3.
2. **A caller that drops its line too early.** With the step 1
   `ci-security.yml`, a repo that drops `run-codeql: false` runs CodeQL by
   default and fails on a language CodeQL does not support (§6.1 step 3).
   Pinned by Tasks 9a–9l being blocked by Task 5, the step 2 release.
3. **The input deleted while a caller still passes it.** An unknown input
   makes the calling workflow invalid, so every PR in that repo fails.
   Callers include repos created after this plan by a `vrg-github-repo-init`
   that still renders the line. Pinned in Task 10's first step, which reads
   every fleet repo's `develop` `ci.yml`, and by Task 10 being blocked by
   Task 8 (the vergil-tooling release that carries Task 7's render change,
   so a repo created afterwards gets no line) and Tasks 9a–9l.
4. **An evidence gate that passes with a scanner missing, or records a
   tool that did not run.** Pinned in Task 4's rewritten
   `security-gate.test.sh` (the gate needs exactly `trivy` and `semgrep`,
   and fails when either fails) and `security-tools.test.sh` (the tools
   list is fixed and equals the scanner partials).
5. **The audit flagging a live ruleset as unproducible.** Removing the
   CodeQL entries from the producible-check structures while any ruleset
   still requires CodeQL would mark that ruleset as unsatisfiable (§6.1
   step 1). Pinned by Task 7 being blocked by Task 5 (and so by Task 3),
   and by its test that `unproducible_required_contexts` now reports
   `security / codeql`.

---

## Delivery

Every task is filed under the epic, vergil-project/.github#2029, in the
repo its PR lands in, except Tasks 9i–9m, which are filed under each
org's proxy epic (§6.7). The plan task ID is the `Plan task:` key
`file-tasks` writes.

| Task | Repo | Kind | What | Group | Blocked by |
|---|---|---|---|---|---|
| 1 | `vergil-project/.github` | task | Spec and plan (vergil-project/.github#2030) | - | — |
| 2 | `vergil-project/vergil-tooling` | task | Stop requiring the CodeQL checks (step 1) | - | — |
| 3 | `vergil-project/vergil-tooling` | deployment | Release vergil-tooling and update every fleet ruleset | - | 2 |
| 4 | `vergil-project/vergil-actions` | task | Remove the CodeQL action, job and evidence branch; deprecate `run-codeql` (step 2) | - | 3 |
| 5 | `vergil-project/vergil-actions` | deployment | Release vergil-actions (step 2) | - | 4 |
| 6 | fixtures | fixture runs | `python-lib`, `rust-lib`, `ts-lib` against the step 2 release | - | 5 |
| 7 | `vergil-project/vergil-tooling` | task | Remove the rest of CodeQL and `vrg-sarif-evaluate` (step 3) | - | 5 |
| 8 | `vergil-project/vergil-tooling` | deployment | Release vergil-tooling (step 3) | - | 7 |
| 9a | `vergil-project/docs` | task | Remove `run-codeql: false` from `ci.yml` | - | 5 |
| 9b | `vergil-project/packages` | task | Remove `run-codeql: false` from `ci.yml` | - | 5 |
| 9c | `vergil-project/vergil-python` | task | Remove `run-codeql: false` from `ci.yml` | - | 5 |
| 9d | `vergil-project/vergil-claude-plugin` | task | Remove `run-codeql: false` from `ci.yml` | - | 5 |
| 9e | `vergil-project/vergil-containers` | task | Remove `run-codeql: false` from `ci.yml` | - | 5 |
| 9f | `vergil-project/.github` | task | Remove `run-codeql: false` from `ci.yml` | - | 5 |
| 9g | `vergil-project/vergil-vm` | task | Remove `run-codeql: false` from `ci.yml` | - | 5 |
| 9h | `vergil-project/vergil-services` | task | Remove `run-codeql: false` from `ci.yml` | - | 5 |
| 9i | `logical-minds-foundry/docs` | task (proxy) | Remove `run-codeql: false` from `ci.yml` | - | 5 |
| 9j | `mnemosys-project/docs` | task (proxy) | Remove `run-codeql: false` from `ci.yml` | - | 5 |
| 9k | `mnemosys-project/.github` | task (proxy) | Remove `run-codeql: false` from `ci.yml` | - | 5 |
| 9l | `logical-minds-foundry/.github` | task (proxy) | Remove `run-codeql: false` from `ci.yml` | - | 5 |
| 9m | `mnemosys-project/melete` | task (proxy) | Remove the CodeQL checks from `docs/repository-standards.md` | - | 3 |
| 10 | `vergil-project/vergil-actions` | task | Delete the `run-codeql` input (step 4) | - | 8, 9a–9l |
| 11 | `vergil-project/vergil-actions` | deployment | Release vergil-actions (step 4) | - | 10 |
| doc-review | `vergil-project/vergil-actions` | task | Documentation review: drop-codeql | - | 7, 11 |
| retrospective | `vergil-project/.github` | retrospective | Retrospective: drop-codeql | - | doc-review |

- **No groups and no coordinated release.** Each step is one repo's
  change, released alone; the cross-repo order is carried by the
  deployment tasks.
- **Tasks 9i–9m are proxy tasks.** Their delivery-table entries name
  the repo; `file-tasks` creates each org's proxy with `vrg-epic-create
  --proxy-for vergil-project/.github#2029 --repo <org>/docs`, files the
  task under it, and refers to it by its full ref in every `Blocked-by:`
  (Task 10's included). One proxy per org serves all of its tasks (9i and
  9l in `logical-minds-foundry`; 9j, 9k and 9m in `mnemosys-project`).
- **Blocked-by refs in other orgs.** Tasks 9i–9l are blocked by Task 5,
  and Task 9m by Task 3, `vergil-project` tasks: each written as its full
  ref.
- **Task 11 is kept** although nothing after it needs the release
  installed: it is the gate that the step 4 removal shipped before the
  documentation review and the retrospective.
- **No follow-on brainstorm task.** How code scanning results are
  reported on Forgejo belongs to the Forgejo migration (§5), which already
  has its own epic.

## Reset points

1. **After Task 2 merges (Task 3).** The human releases vergil-tooling
   with `vrg-release`. The nightly ops runs then converge the rulesets,
   and the agent audits; the human runs `vrg-github-repo-config update`
   (it needs an admin identity) only for the repos the audit still flags.
2. **After Task 4 merges (Task 5).** The human releases vergil-actions with
   `vrg-release`, which moves `v2.1`.
3. **During each fixture run (Task 6).** Each run's release task is the
   human's release of the fixture.
4. **After Task 7 merges (Task 8).** The human releases vergil-tooling
   with `vrg-release`.
5. **After Task 10 merges (Task 11).** The human releases vergil-actions
   with `vrg-release`, which moves `v2.1`.

A change task whose PR GitHub refuses to push because it edits a workflow
file (Tasks 4, 9a–9l and 10) is handed to the human as `issue-implement`
says; that is a stop the run makes only if it happens.

---

### Task 2: Stop requiring the CodeQL checks (vergil-tooling)

Step 1 of §6.1. Leave `CODEQL_LANGUAGES`, `_reusable_pr_contexts`,
`_PRODUCIBLE_GATE_CATALOG` and `_EVIDENCE_GATE_LITERALS` as they are: Task 7
removes them once the job is gone.

**Files:**

- Modify: `src/vergil_tooling/lib/github_config.py` (`_ci_gate_checks`:
  the `if lang in CODEQL_LANGUAGES:` block that appends
  `security / codeql` and the GHAS `CodeQL` check; the comment above
  `CODEQL_LANGUAGES`, which now says it decides only the rendered
  `ci.yml` line)
- Modify: `src/vergil_tooling/lib/github.py` (`UPLOADED_CHECK_JOBS`: drop
  the `"CodeQL": "codeql"` entry; its comment names two checks, not three)
- Test: `tests/vergil_tooling/test_github_config_lib.py`,
  `tests/vergil_tooling/test_github_required_checks.py`, and any other
  test that expects the CodeQL checks in a desired ruleset
  (`test_vrg_github_repo_config.py`)
- Test: `tests/vergil_tooling/test_repo_init.py`
  (`test_codeql_run_matches_ruleset_requirement`): it asserts that a
  language runs CodeQL exactly when its ruleset requires it, which fails
  once no ruleset requires it. Replace its ruleset half with a render-only
  assertion of the interim behaviour: the rendered `ci.yml` has
  `run-codeql: false` exactly for the `primary-language` values (and no
  language) not in `CODEQL_LANGUAGES`. Task 7 replaces it.

- [ ] **Step 1: Write the failing tests**
  - `test_ci_gates_require_no_codeql_check`, parametrized over every
    `primary-language` value in `config._ENUMS` (and no language): the
    desired CI-gates ruleset's required contexts contain neither
    `security / codeql` nor `CodeQL`, and still contain
    `security / trivy`, `security / semgrep` and `Trivy`.
  - In `test_github_required_checks.py`: drop the `("CodeQL", "codeql")`
    case and assert `"CodeQL" not in UPLOADED_CHECK_JOBS`.
- [ ] **Step 2: Run them to see them fail**
  Run: `vrg-container-run -- pytest tests/vergil_tooling/test_github_config_lib.py tests/vergil_tooling/test_github_required_checks.py -q`
  Expected: FAIL on the python, go, rust, cpp and typescript cases.
- [ ] **Step 3: Make the change** in the files above, and update every
  existing test that expected the CodeQL checks.
- [ ] **Step 4: Run the tests and the gate**
  Run: `vrg-container-run -- vrg-validate`. Expected: pass.
- [ ] **Step 5: Commit** with `vrg-commit --type feat --scope github-config`.

### Task 3: Release vergil-tooling and update every fleet ruleset (deployment)

Filed in vergil-tooling (§6.4, §6.7).

- **Intro:** Step 1 of §6.1 takes effect only once vergil-tooling is
  released and every fleet repo's rulesets are updated from it. Until then
  the step 2 removal would leave PRs waiting on a CodeQL check that never
  reports.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-tooling#<Task 2>` exits 0.
- **Procedure:** every fleet repo's daily `ops.yml` runs
  `vrg-github-repo-config update` through the shared
  `ops-github-config.yml`, with the newest 2.1.x vergil-tooling, so the
  release converges the rulesets by itself overnight.
  1. For each fleet repo (Global Constraints, re-listed when the task
     runs), find its latest `ops.yml` run with `vrg-gh run list --repo
     <owner>/<repo> --workflow ops.yml --limit 1 --json
     createdAt,status,conclusion`. Wait until each has a completed run
     created after the release; a repo with no such run by the next
     day (its workflow disabled for inactivity, say) goes on the
     human-run list.
  2. For each fleet repo, run `vrg-github-repo-config audit --repo
     <owner>/<repo>` and keep its output. A repo whose output has a line
     naming `codeql` (case-insensitive) goes on the human-run list.
  3. Once the human has run the human-run block, audit those repos again.
- **Human-run steps:** for each repo on the human-run list only,
  `vrg-github-repo-config update --repo <owner>/<repo>`, run by an
  identity with admin rights on it, handed over as one filled-in block;
  the human comments once it has run.
- **Acceptance:** for every fleet repo, no audit output line names
  `codeql` (case-insensitive), so no ruleset requires `security / codeql`
  or `CodeQL`. Drift that does not concern CodeQL (an inactive workflow, a
  held sync PR, an undeclared ruleset parameter and the like) does not
  fail the task: the result lists it, and the run presents it to the human
  as follow-ups.

### Task 4: Remove the CodeQL action, job and evidence branch (vergil-actions)

Step 2 of §6.1 and §6.2–§6.3. The PR body states that
`actions/ci/security/codeql` is removed outright under `v2.1`, a
deliberate break for any direct caller, because the CodeQL licence does
not allow it on the Forgejo forge; the release notes carry it from there.

**Files:**

- Delete: `actions/ci/security/codeql/` (`action.yml`,
  `resolve-language.sh`, `tests/resolve-language.test.sh`)
- Modify: `.github/workflows/ci-security.yml`: delete the `codeql` job and
  its SARIF evidence-partial upload; the evidence job's `needs` becomes
  `[trivy, semgrep]`, its `if` requires both to have succeeded with no
  CodeQL clause, and its tools list is the fixed
  `[{"name":"trivy"},{"name":"semgrep"}]`; keep the `run-codeql` input,
  same type and default, with a description saying it is deprecated, has
  no effect and will be removed (§6.2); update the comments that describe
  the CodeQL branch.
- Modify: `.github/workflows/ci.yml` (delete `run-codeql: false`)
- Modify: `.github/workflows/smoke-setup-vergil.yml`: delete the
  `resolve-language.sh` harness step and its comment; rewrite the comments
  on `security-gate.test.sh` and `security-tools.test.sh` to describe the
  new gate (it needs exactly `trivy` and `semgrep`, and the tools list is
  fixed), never delete them
- Modify: `actions/ci/evidence/emit/action.yml` (the `tools` example names
  `trivy`, not `codeql`)
- Modify: `actions/ci/evidence/tests/security-gate.test.sh`,
  `actions/ci/evidence/tests/security-tools.test.sh`
- Modify: the docs: `README.md`, `.github/workflows/README.md`,
  `docs/site/mkdocs.yml` (nav), and under `docs/site/docs/`:
  delete `actions/ci-security-codeql.md`, and update `index.md`,
  `actions/index.md`, `actions/ci-evidence-emit.md`,
  `actions/ci-security-semgrep.md`, `ci-gates/*.md`, `configuration.md`,
  `development/contributing.md`, `getting-started.md`,
  `workflows/ci-security.md` and `workflows/index.md` so none describes
  CodeQL as running or required; `workflows/ci-security.md` documents
  `run-codeql` as deprecated with no effect.

- [ ] **Step 1: Rewrite the tests first**
  - `security-gate.test.sh`: assert `.jobs.codeql` is absent; the evidence
    job's `needs` is exactly `[trivy, semgrep]`; its `if` is true when
    both succeed and false when either is `failure`, `cancelled` or
    `skipped`; and its `if` reads no `run-codeql` input. Keep the broken
    workflow cases as cases of the new gate: a gate that accepts a skipped
    scanner must be detected. Drop every CodeQL case.
  - `security-tools.test.sh`: the tools list is a fixed JSON array with no
    `needs.*.result` conditional, and its names equal the set of scanner
    evidence partials the workflow uploads (`trivy`, `semgrep`).
- [ ] **Step 2: Run them to see them fail**
  Run: `vrg-container-run -- bash actions/ci/evidence/tests/security-gate.test.sh`
  and the same for `security-tools.test.sh`. Expected: FAIL.
- [ ] **Step 3: Make the workflow, action and smoke changes** above.
- [ ] **Step 4: Run both tests.** Expected: PASS.
- [ ] **Step 5: Update the docs** above.
- [ ] **Step 6: Completeness check** (Global Constraints). Beyond the
  two kinds that always may remain, only the deprecated `run-codeql`
  input in `ci-security.yml` and its doc entry may.
- [ ] **Step 7: Run the gate.** `vrg-container-run -- vrg-validate`.
  Expected: pass.
- [ ] **Step 8: Commit** with `vrg-commit --type feat --scope ci-security`.

### Task 5: Release vergil-actions, step 2 (deployment)

- **Intro:** the step 2 removal reaches the fleet's callers only through
  the `v2.1` tag, which the release moves. Tasks 6, 7 and 9a–9l need it
  released.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-actions#<Task 4>` exits 0.
- **Procedure:** the release-record check alone (nothing is left over).
- **Acceptance:** the check passes; the result records the release
  version.

### Task 6: Fixture runs

§6.5. Filed in `file-tasks` once Task 5 exists:

```bash
fixture-run vergil-project/.github#2029 python-lib,rust-lib,ts-lib \
  --validates "vergil-actions v2.1 without the CodeQL job (the Task 5 release)" \
  --after vergil-project/vergil-actions#<Task 5>
```

Each run's tasks carry the key `Plan task: 6 <fixture>`. Acceptance, in
each run's validation: CI is green on the fixture's PR with no `codeql`
job, the security evidence records Trivy and Semgrep only, and the PR
merges without waiting on a CodeQL check.

### Task 7: Remove the rest of CodeQL and `vrg-sarif-evaluate` (vergil-tooling)

Step 3 of §6.1. Keep `lib/sarif.py`'s `evaluate_findings`: `vrg-validate`
uses it.

**Files:**

- Modify: `src/vergil_tooling/lib/repo_init.py` (`render_ci_workflow`: no
  `CODEQL_LANGUAGES` import and no `run-codeql` line)
- Modify: `src/vergil_tooling/lib/github_config.py`: delete
  `CODEQL_LANGUAGES` and its comment; `_reusable_pr_contexts` for
  `ci-security.yml` returns `{f"{j} / trivy", f"{j} / semgrep", "Trivy",
  "Semgrep OSS"}`; drop `security / codeql` and `CodeQL` from
  `_PRODUCIBLE_GATE_CATALOG` and `CodeQL` from `_EVIDENCE_GATE_LITERALS`;
  the comment above `_MATRIXED_EVIDENCE_GATES` uses `security / trivy` as
  its example.
- Modify: comments in `lib/cd_runs.py`, `lib/ci_evidence.py` and
  `lib/github.py` that name CodeQL; the `vrg_sarif_filter.py` docstring.
- Delete: `src/vergil_tooling/bin/vrg_sarif_evaluate.py`,
  `tests/vergil_tooling/test_vrg_sarif_evaluate.py`, the
  `vrg-sarif-evaluate` entry in `pyproject.toml`, its section in
  `docs/site/docs/reference/cli-tools-overview.md` and its row in
  `docs/site/docs/reference/index.md` (regenerate them if the repo
  generates them).
- Modify: `docs/site/docs/guides/ci-architecture.md` (the SARIF gate
  passage, around line 285, that names `vrg-sarif-evaluate`): it names
  only what still exists.
- Test: `tests/vergil_tooling/test_repo_init.py`,
  `tests/vergil_tooling/test_github_config_lib.py`, and the other tests
  that assert the CodeQL entries.

- [ ] **Step 1: Write the failing tests**
  - `test_ci_workflow_has_no_run_codeql`, parametrized over every
    `primary-language` value and no language: the rendered `ci.yml`
    contains no `run-codeql`. It replaces the per-language CodeQL tests
    in `test_repo_init.py`, Task 2's weakened
    `test_codeql_run_matches_ruleset_requirement` among them.
  - `unproducible_required_contexts({"security / codeql", "CodeQL"},
    <the catalog>)` returns both names.
  - `_reusable_pr_contexts("ci-security.yml", "security")` returns no
    name containing `codeql` or `CodeQL`.
- [ ] **Step 2: Run them to see them fail.**
- [ ] **Step 3: Make the changes and deletions** above, and update the
  tests that expected the old entries.
- [ ] **Step 4: Completeness checks.** The `codeql` check (Global
  Constraints): only the two kinds that always may remain. Its hits in the
  site guides (`ci-architecture.md` and the rest) are the documentation
  review's. Then `vrg-git grep -n 'sarif.evaluate' -- . ':!releases'
  ':!CHANGELOG.md' ':!docs/specs' ':!docs/plans'
  ':!tests/vergil_tooling/fixtures'` prints only `lib/sarif.py`'s
  `evaluate_findings` and its callers, never the deleted command.
- [ ] **Step 5: Run the gate.** `vrg-container-run -- vrg-validate`.
- [ ] **Step 6: Commit** with `vrg-commit --type feat --scope github-config`.

### Task 8: Release vergil-tooling, step 3 (deployment)

- **Intro:** `vrg-github-repo-init` renders `ci.yml` from the installed
  vergil-tooling release, so until Task 7 is released a new repo still
  gets `run-codeql: false`. Task 10 deletes the input, so it needs this
  release first.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-tooling#<Task 7>` exits 0.
- **Procedure:** the release-record check alone (the release installs
  vergil-tooling on the host that ran it and every running VM).
- **Acceptance:** the check passes; the result records the release
  version.

### Tasks 9a–9l: Remove `run-codeql: false` from a caller's `ci.yml`

One task per repo (the delivery table), all alike. Each is blocked by
Task 5: with the step 1 workflow, dropping the line would run CodeQL.

- [ ] **Step 1:** delete the `run-codeql: false` line from the `security`
  job's `with:` in `.github/workflows/ci.yml`. Change nothing else.
- [ ] **Step 2:** `vrg-git grep -n 'run-codeql' -- .github` prints
  nothing.
- [ ] **Step 3:** `vrg-container-run -- vrg-validate` passes.
- [ ] **Step 4:** commit with `vrg-commit --type ci --scope ci`. The PR's
  own CI is the check: its `security` job runs with no `codeql` job.

### Task 9m: Remove the CodeQL checks from melete's standards page

A proxy task in `mnemosys-project/melete` (§6.6), blocked by Task 3: the
page describes the rulesets, which stop requiring CodeQL once Task 3 has
updated them.

- [ ] **Step 1:** in `docs/repository-standards.md`'s CI gates section,
  delete the `security / codeql` and `CodeQL` entries from the required
  checks, and correct the count that follows them ("All twelve") to the
  number of entries left.
- [ ] **Step 2:** the completeness check (Global Constraints) in the
  task's worktree prints only lines that name `codeql-action/upload-sarif`.
- [ ] **Step 3:** `vrg-container-run -- vrg-validate` passes.
- [ ] **Step 4:** commit with `vrg-commit --type docs --scope standards`.

### Task 10: Delete the `run-codeql` input (vergil-actions)

Step 4 of §6.1.

**Files:**

- Modify: `.github/workflows/ci-security.yml` (delete the `run-codeql`
  input)
- Modify: `docs/site/docs/workflows/ci-security.md` (delete its entry)
- Test: `actions/ci/evidence/tests/security-gate.test.sh`

- [ ] **Step 1: Check that no caller passes the input.** For each fleet
  repo (Global Constraints, re-listed with `vrg-gh repo list <org>
  --no-archived --json name`), in its main clone
  `~/dev/projects/<org>/<repo>`: `vrg-git fetch origin`, then `vrg-git
  show origin/develop:.github/workflows/ci.yml | grep -c run-codeql`
  prints `0` (a repo with no `ci.yml` passes). A missing clone, a failed
  read or any count above 0 stops the task for the human.
- [ ] **Step 2: Write the failing test:** in `security-gate.test.sh`,
  assert `.on.workflow_call.inputs` has no `run-codeql` key.
- [ ] **Step 3: Delete the input and its doc entry.**
- [ ] **Step 4: Run the test** (PASS) **and the completeness check**: only
  the two kinds that always may remain.
- [ ] **Step 5: Run the gate** and **commit** with `vrg-commit --type feat
  --scope ci-security`.

### Task 11: Release vergil-actions, step 4 (deployment)

- **Intro:** the input's deletion ships only once `v2.1` moves. This task
  gates the documentation review and the retrospective on it.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-actions#<Task 10>` exits 0.
- **Procedure:** the release-record check alone.
- **Acceptance:** the check passes; the result records the release
  version.

### Documentation review and retrospective

- **Documentation review** (`Plan task: doc-review`, vergil-actions, title
  `Documentation review: drop-codeql`), blocked by Tasks 7 and 11 (§6.6).
  Re-run the completeness check against `origin/develop` in vergil-actions
  and vergil-tooling. Fix anything left in vergil-actions in this task's
  own PR. Spawn one doc task in vergil-tooling, linked under the epic, for
  its site docs: `guides/ci-architecture.md`,
  `guides/ci-evidence-convention.md`, `guides/validation-matrix.md`,
  `reference/dev/release.md` and `standards/development/rust/overview.md`,
  so none describes CodeQL as part of the fleet's security tooling. Check
  the other fleet repos' current docs with the same grep; the spec found
  only melete's, which Task 9m fixes (§6.6). Any other hit gets its own
  same-repo doc task, filed under that org's proxy epic when the repo is
  in another org.
- **Retrospective** (`Plan task: retrospective`, `.github`, `--kind
  retrospective`, title `Retrospective: drop-codeql`), blocked by the
  documentation review. Authored with `epic-retrospective`; its merge
  closes the epic.
