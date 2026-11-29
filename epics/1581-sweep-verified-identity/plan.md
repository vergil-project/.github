# Verified-identity authorization for the epic sweep — implementation plan

- **Epic:** vergil-project/.github#1581
- **Planning issue:** vergil-project/vergil-tooling#3796 (review history is in
  its comments)
- **Status:** approved

> **For agentic workers:** each implementation task is one PR, run with
> `issue-implement`; operational tasks are run with `issue-deploy` or
> `issue-validate`. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `vrg-epic-audit --close` admits the scheduled sweep only as the
verified automation identity, and a shared fail-closed agent check exists for
vergil-project/.github#593 to adopt.

**Architecture:** vergil-actions first passes `VRG_AUTOMATION_APP` to the
sweep's reconcile step and is released; vergil-tooling then gains
`identity_mode.agent_indicated()`, a `--close` gate of "verified automation, or
a human outside GitHub Actions with no agent indicated", and loses
`VRG_EPIC_SWEEP`; once that release is validated in every configured org,
vergil-actions drops the flag.

**Tech Stack:** Python 3 (vergil-tooling, pytest), GitHub Actions YAML and
Zensical/Markdown docs (vergil-actions).

**Spec:** [`spec.md`](spec.md) in this directory.

## Global Constraints

- The predicate is `identity_mode.agent_indicated() -> bool`, defined as
  `is_agent() or any_agent_signal()` (spec §4.1).
- `--close` is allowed only when `identity_mode.is_automation()`, or
  `identity_mode.is_human()` and not `identity_mode.agent_indicated()` and
  `os.environ.get("GITHUB_ACTIONS") != "true"` (spec §4.2).
- An `AutomationIdentityError` (including `ContradictoryIdentityError`) on the
  `--close` path exits 1 with the error's message on stderr, never a refusal,
  a fall-through or a traceback (spec §3, §4.2).
- `vrg-security-record list --details` refuses when `GITHUB_ACTIONS` is
  `true` (spec §4.4).
- `VRG_EPIC_SWEEP` is read by no code and set by no workflow once the epic
  ends (spec Goal 3); past release notes are not edited.
- Rollout order is fixed (spec §5): vergil-actions change → its release and
  per-org check → vergil-tooling change → its release → validation →
  vergil-actions flag removal.
- Every PR, workflow changes included, is the agent's: the task's run pushes
  and submits it with `vrg-submit-pr`. The human's steps are exactly: Task 3a's
  setup and checks, the vergil-actions release before Task 3, the
  vergil-tooling release before Task 5, the vergil-actions release before
  Task 7, and the optional `workflow_dispatch` of a sweep (the agent's
  `vrg-gh` refuses `workflow run`).
- Public text stays at the mechanism level (security run).

## Review Focus

1. **The test suite under CI.** CI exports `GITHUB_ACTIONS=true`; every
   `--close` test that patches `is_human` to `True` would then be refused.
   Expected: the suite passes with `GITHUB_ACTIONS=true` in the environment
   (Task 4, Step 1, a check; the existing `_hermetic_actions_env` fixture
   already clears the variable).
2. **An empty `VRG_AUTOMATION_APP`.** Expected: `--close` exits 1 with the
   "set but empty" message, no traceback (Task 4,
   `test_close_empty_automation_app_exits_1`).
3. **A token of a different App.** Expected: `--close` exits 1 naming the
   expected and actual login (Task 4,
   `test_close_wrong_app_token_exits_1`).
4. **The human on the host.** No signal, `GITHUB_ACTIONS` unset. Expected:
   `--close` still runs (Task 4, `test_close_allowed_for_human_off_actions`).
5. **The read-only report under Actions.** `vrg-epic-audit` without
   `--close` under `GITHUB_ACTIONS=true`. Expected: unchanged, exit 0 (Task 4,
   `test_report_without_close_unaffected_under_actions`).
6. **A gate whose automation half is broken.** The sweep-path tests run as
   the real sweep (Task 4 Step 6), so a gate that never reaches
   `is_automation()` fails them. Expected: with `GITHUB_ACTIONS=true` and
   `is_automation` patched `False`, each sweep-path setup is refused (Task 4,
   `test_close_sweep_setup_refused_without_automation`).

## Delivery

| Task | Repo | Kind | What | Blocked by |
|---|---|---|---|---|
| 1 | `.github` | task | Spec and plan (vergil-project/.github#1582) | — |
| 2 | `vergil-actions` | task | Sweep step passes `VRG_AUTOMATION_APP`; workflow page lists it (vergil-project/vergil-actions#1422) | — |
| 2b | `mnemosys-project/.github` (proxy task) | task | Add the org's epic-sweep caller (mnemosys-project/.github#131, under proxy mnemosys-project/.github#130) | — |
| 3a | `vergil-actions` | deployment | Every configured org's sweep enabled and its variables and App keys confirmed, before the release (vergil-project/vergil-actions#1423) | 2, mnemosys-project/.github#131 |
| 3 | `vergil-actions` | deployment | vergil-actions release carries Task 2; a green sweep in every configured org (vergil-project/vergil-actions#1424) | 3a |
| 4 | `vergil-tooling` | task | Shared check, `--close` gate, flag retired, `--details` re-anchored, docs, tests (vergil-project/vergil-tooling#5133) | 3 |
| 5 | `vergil-tooling` | validation | Released tooling's sweep closes as automation in every configured org (vergil-project/vergil-tooling#5134) | 4 |
| 6 | `vergil-actions` | task | Drop `VRG_EPIC_SWEEP`; rewrite the workflow page's authorization text (vergil-project/vergil-actions#1425) | 5 |
| 7 | `vergil-actions` | deployment | vergil-actions release carries Task 6 (vergil-project/vergil-actions#1426) | 6 |
| 8 | `vergil-tooling` | task | Documentation review (vergil-project/vergil-tooling#5100) | 7 |
| 9 | `.github` | retrospective | Retrospective (vergil-project/.github#1583) | all others |

Task 3a is a deployment task whose closure is the signal that every configured
org is ready for the workflow change, so the vergil-actions release waits on it
(spec §5 step 2). Task 3 is a deployment task: its closure is the signal that
the workflow change is live in `v2.1`, which Task 4 needs before it merges
(spec §5 step 3). No
deployment task is needed for vergil-tooling: the sweep installs the newest
`v2.1.Z` tag at run time, so the release itself is the deploy, a human
precondition of Task 5. Task 7 is the deployment task that confirms the epic's
end state: the `v2.1` tag every caller pins no longer sets `VRG_EPIC_SWEEP`.

The configured orgs are the ones the trusted-authors configuration lists
(spec §5). At planning time they were `vergil-project`,
`logical-minds-foundry`, `mnemosys-project` and `mq-rest-admin-project`. None
is excluded. Task 2b lives in another org, so it is filed under that org's
proxy epic (`vrg-epic-create --proxy-for vergil-project/.github#1581 --repo
mnemosys-project/.github`) and named by its full ref here and in every
`Blocked-by:` once filed.

When the tasks are filed, post the hand-off comment on vergil-project/.github#593
(spec §4.6), naming the inline copies of the fail-closed check that a search
of vergil-tooling's `src` on `origin/develop` finds then (at planning time
they included `bin/vrg_finalize_pr.py` and a variant in
`lib/release/merge.py`). Hand each of the planning issue's advisories to the
task that fixes it: Task 4 for the gate, Task 3a for the per-org setup
checks.

---

### Task 2: The sweep's reconcile step passes the automation identity (vergil-actions)

**Files:**

- Modify: `.github/workflows/ops-epic-sweep.yml` (the
  "Reconcile epic/task drift…" step's `env:`)
- Modify: `docs/site/docs/workflows/ops-epic-sweep.md` (Behavior, step 3; the
  Variables table)

**Interfaces:**

- Produces: the reconcile step's environment holds
  `VRG_AUTOMATION_APP: ${{ vars.VRG_AUTOMATION_APP }}` alongside the existing
  `GH_TOKEN`, `VRG_TRUSTED_AUTHORS` and `VRG_EPIC_SWEEP: "1"`.

Since planning, vergil-project/.github#1494 added a "Verify the token is the
automation App" step to the `epic-sweep` job (`vrg-whoami --mode` with
`VRG_AUTOMATION_APP`), so the `epic-sweep` job already verifies its token. This task is
still needed: that step runs in its own process, and the `--close` gate reads
the variable in the reconcile step.

- [ ] **Step 1: Add the variable to the step's `env:`**, after
  `VRG_TRUSTED_AUTHORS`, with a comment naming `vrg-epic-audit`'s verified
  automation identity (vergil-tooling `lib/automation_identity`). Keep
  `VRG_EPIC_SWEEP: "1"`; Task 6 removes it.
- [ ] **Step 2: Update the page.** Behavior step 3 lists `VRG_AUTOMATION_APP`
  in the step's environment. The Variables table gains a
  `VRG_AUTOMATION_APP` row: required, read by both the `epic-sweep` and
  `report` jobs, and an unset or empty org variable fails the reconcile step.
  The authorization paragraph is unchanged here (Task 6 rewrites it).
- [ ] **Step 3: Validate.** Run `vrg-container-run -- vrg-validate`. Expected:
  pass, including `actions/ops/github-config/tests/automation-env.test.sh` and
  `actions/shared/setup/vergil/tests/trusted-authors-env.test.sh`.
- [ ] **Step 4: Commit** with `vrg-commit --type ci --scope ops-epic-sweep`.
  The push touches `.github/workflows/**`, which the user App's
  `workflows: write` permission allows, so this task's run pushes and submits
  its own PR with `vrg-submit-pr`, as `issue-implement` does.

### Task 2b: Give mnemosys-project an epic sweep (mnemosys-project/.github)

**Files:**

- Create: `.github/workflows/epic-sweep.yml` in `mnemosys-project/.github`

**Interfaces:**

- Produces: a scheduled and `workflow_dispatch` caller of
  `vergil-project/vergil-actions/.github/workflows/ops-epic-sweep.yml@v2.1`,
  in the cross-org form of `logical-minds-foundry/.github`'s `epic-sweep.yml`:
  top-level and job `permissions: contents: read`, and an explicit `secrets:`
  map, `APP_CLIENT_ID: ${{ secrets.APP_CLIENT_ID }}` and
  `APP_PRIVATE_KEY: ${{ secrets.APP_PRIVATE_KEY }}`. `secrets: inherit` passes
  nothing to a reusable workflow in another org, and `ops-epic-sweep.yml`
  requires both keys.

- [ ] **Step 1: Add the caller,** copied from `logical-minds-foundry/.github`'s
  `.github/workflows/epic-sweep.yml`, keeping its "Passed by name, not
  inherit: the reusable workflow is in another org" comment. Keep a daily
  schedule, at a time of its own.
- [ ] **Step 2: Validate.** Run `vrg-container-run -- vrg-validate` in
  `mnemosys-project/.github`. Expected: pass.
- [ ] **Step 3: Commit** with `vrg-commit --type ci --scope epic-sweep`. The
  push touches `.github/workflows/**`, which the user App's `workflows: write`
  permission allows, so this task's run pushes and submits its own PR with
  `vrg-submit-pr`, as `issue-implement` does.

### Task 3a: Set up every configured org's sweep (deployment)

Filed with `vrg-issue-create --kind deployment --blocked-by <Task 2>
--blocked-by <Task 2b full ref>`. The vergil-actions release must wait for it.

- **Preconditions:** Task 2 and Task 2b are merged.
- **Human-run steps (need a human identity):**
  - Check that every configured org's Epic Sweep workflow is `active`, and
    re-enable one found disabled. At planning time
    `mq-rest-admin-project/.github`'s was `disabled_inactivity` (no run since
    2026-09-01); it has since been re-enabled and runs green daily.
  - For each configured org, confirm that its org-level `VRG_AUTOMATION_APP`
    and `VRG_TRUSTED_AUTHORS` variables are set and non-empty, and that its
    `.github` `automation` environment holds `APP_CLIENT_ID` and
    `APP_PRIVATE_KEY`. Set up whatever is missing. `mnemosys-project` is new
    to the sweep, so check it in full.
  - Run `vrg-trusted-authors check` and `vrg-trusted-authors app-secrets`,
    each once with no `--org`: each covers every configured org, and the agent
    identity is refused (exit 2), so the human runs them. Record each exit code
    in the result comment. Both must exit 0; on any other exit, set up what
    they report missing and run them again. A `--org <org>` rerun confirms a
    fix for one org.
- **Procedure:** list the configured orgs from the trusted-authors
  configuration (`vrg-trusted-authors`). For each, `vrg-gh workflow list
  --repo <org>/.github --all` shows Epic Sweep in the `active` state, and the
  human's recorded exit codes for both checks are 0.
- **Acceptance:** every configured org has an active Epic Sweep, and the
  human's single run of each of `vrg-trusted-authors check` and
  `vrg-trusted-authors app-secrets`, without `--org`, exits 0.

### Task 3: Release vergil-actions and confirm every configured org (deployment)

Filed with `vrg-issue-create --kind deployment --blocked-by <Task 3a>`.

- **Preconditions:**
  - Task 3a is closed.
  - `vrg-release-record check vergil-project/vergil-actions#<Task 2>` exits 0.
    For exit 4, the cross-check is the whole check:
    `vrg-git merge-base --is-ancestor <Task 2 merge sha> <v2.1 tag sha>` exits 0.
  - Human-attested: the `v2.1` tag of vergil-actions includes Task 2. A
    release is a human step, cut only once Task 3a is closed.
- **Human-run steps (need a human identity):** the vergil-actions release that
  moves `v2.1`.
- **Procedure:** for each configured org, take the first `epic-sweep` run
  after the release (scheduled, or an optional `workflow_dispatch` by the
  human). Confirm
  that its `epic-sweep` and `report` jobs both succeeded. Any difference in
  how `--close` behaves under the `automation` mode (spec §7) is filed as a
  vergil-tooling task under this epic, and Task 4 is made blocked by it, so
  the fix lands before Task 4 merges.
- **Acceptance:** every configured org has a green `epic-sweep` run on the
  released `v2.1`, and any difference found is filed as a blocker of Task 4.

### Task 4: The shared agent check and the verified-identity `--close` gate (vergil-tooling)

**Files:**

- Modify: `src/vergil_tooling/lib/identity_mode.py` (add `agent_indicated`)
- Modify: `src/vergil_tooling/bin/vrg_epic_audit.py` (gate at the `if
  args.close …` block; remove `_SWEEP_ENV` and `_automated_sweep`)
- Modify: `src/vergil_tooling/bin/vrg_security_record.py` (`_list`)
- Test: `tests/vergil_tooling/test_identity_mode.py`,
  `tests/vergil_tooling/test_vrg_epic_audit.py`,
  `tests/vergil_tooling/test_vrg_security_record.py`
- Docs: `docs/site/docs/reference/cli-tools-overview.md`,
  `docs/site/docs/reference/dev/security-record.md`,
  `docs/site/docs/standards/github-issues.md`

**Interfaces:**

- Consumes: `identity_mode.is_agent`, `any_agent_signal`, `is_human`,
  `is_automation`; `automation_identity.AutomationIdentityError`.
- Produces: `identity_mode.agent_indicated() -> bool`, for #593.

- [ ] **Step 1: Check the suite under `GITHUB_ACTIONS=true`.** The autouse
  `_hermetic_actions_env` fixture in `tests/vergil_tooling/conftest.py` already
  clears `GITHUB_ACTIONS` for every test (vergil-project/vergil-tooling#5279),
  and a test that needs the variable sets it itself. Run `vrg-container-run --
  env GITHUB_ACTIONS=true pytest tests/vergil_tooling -q`, which sets it inside
  the container as CI does (`vrg-container-run` does not forward a host
  `GITHUB_ACTIONS`). Expected: the same result as without the variable. This
  step changes no file.
- [ ] **Step 2: Write the failing predicate tests** in `test_identity_mode.py`,
  class `TestAgentIndicated`. The module manages its own signals; use its
  existing helpers and `_GRAPHQL` / `_viewer`:
  - `test_no_signal_is_false`: `agent_indicated() is False`
  - `test_agent_env_mode_is_true` (parametrized `user`, `audit`)
  - `test_mode_file_agent_is_true`, `test_app_pem_is_true` and
    `test_app_id_is_true`, each parametrized over the signal alone and the
    signal alongside `VRG_IDENTITY_MODE=human`
  - `test_verified_automation_without_agent_signal_is_false`: the token is
    `<slug>[bot]`, so the result is `False`
  - `test_automation_failed_verification_raises`: a different login raises
    `AutomationIdentityError`
  - `test_automation_with_agent_signal_raises`: `app.pem` present and a
    verified token raise `ContradictoryIdentityError`
- [ ] **Step 3: Run and see them fail.** `vrg-container-run -- pytest
  tests/vergil_tooling/test_identity_mode.py -k AgentIndicated -q`. Expected:
  fail with `agent_indicated` undefined.
- [ ] **Step 4: Implement `agent_indicated() -> bool`** in
  `lib/identity_mode.py`. Its docstring states spec §4.1's contract: it raises
  when `VRG_AUTOMATION_APP` is set and verification fails or contradicts, and
  `is_agent()` is kept only for parity with the inline copies. Run Step 3
  again. Expected: pass.
- [ ] **Step 5: Write the failing gate tests** in `test_vrg_epic_audit.py`.
  Each test patches the network passes exactly as
  `test_close_allowed_for_scheduled_sweep` does today:
  - `test_close_allowed_for_verified_automation`: `is_automation` patched
    `True`, `is_human` patched `False` and `GITHUB_ACTIONS=true` (as in the
    real sweep), so rc is 0 and `close_drift` is called once. Against today's
    gate it fails (rc 1), because neither half admits it.
  - `test_close_allowed_for_human_off_actions`: no signal, `GITHUB_ACTIONS`
    unset, so rc is 0
  - `test_close_refused_for_human_under_actions`: `GITHUB_ACTIONS=true`, no
    signal, so rc is 1, stderr names both allowed callers, and
    `github.detect_org` is not called
  - `test_close_refused_when_agent_indicated`: `VRG_IDENTITY_MODE=human` with
    `VRG_APP_ID` set, so rc is 1
  - `test_close_ignores_retired_sweep_flag`: `VRG_EPIC_SWEEP=1`,
    `GITHUB_ACTIONS=true`, no automation, so rc is 1
  - `test_close_empty_automation_app_exits_1`: `VRG_AUTOMATION_APP=""`, so rc
    is 1, stderr has "is set but empty" and no traceback
  - `test_close_wrong_app_token_exits_1`: `VRG_AUTOMATION_APP` set and the
    GraphQL viewer is a different `[bot]` login, so rc is 1 and stderr names
    both logins
  - `test_report_without_close_unaffected_under_actions`:
    `GITHUB_ACTIONS=true` and no `--close`, so rc is 0 as before
  - `test_close_sweep_setup_refused_without_automation`: `is_human` patched
    `False` and `GITHUB_ACTIONS=true`, as in the real sweep, with
    `is_automation` patched `False`, so rc is 1 and `close_drift` is not
    called
- [ ] **Step 6: Rewrite the sweep-path tests (spec §4.3).** Every test that sets
  `VRG_EPIC_SWEEP=1` to pass the gate (every test that
  `vrg-git grep -n VRG_EPIC_SWEEP -- tests` lists, among them
  `test_close_allowed_for_scheduled_sweep`, `test_close_sweep_also_drains_adhoc`,
  `test_close_runs_trusted_checks`, and the shared helper
  `_run_close_with_an_outsider_close`) instead runs with
  `patch(f"{_MOD}.identity_mode.is_automation", return_value=True)` and
  `patch(f"{_MOD}.identity_mode.is_human", return_value=False)`. The flag
  goes. The `is_human=False` patch shuts the human half, so the automation
  half is the only way in. Each test keeps its own `GITHUB_ACTIONS` setting:
  the helper's two callers, `test_close_stop_under_actions_is_counted_only`
  (which sets it) and `test_close_stop_is_per_item_and_exits_nonzero` (which
  removes it, to assert the named off-Actions stop line), keep theirs. The
  full real-sweep combination, `GITHUB_ACTIONS=true` included, lives in
  `test_close_allowed_for_verified_automation` and
  `test_close_sweep_setup_refused_without_automation`.
  `test_close_sweep_also_drains_adhoc`, which relies on the fixture's human
  default today, gains both patches. None is deleted, and none can pass
  through the human half. `test_close_refused_for_agent` is not one of them: it stays
  a refusal test, keeping `is_human` patched `False`. Only its
  `VRG_EPIC_SWEEP=""` pin goes, and its stderr assertion matches the new
  refusal text (Step 8).
- [ ] **Step 7: Run and see the gate tests fail.** `vrg-container-run --
  pytest tests/vergil_tooling/test_vrg_epic_audit.py -q`. Expected: the new
  refusal and automation tests fail.
- [ ] **Step 8: Implement the gate** in `bin/vrg_epic_audit.py`: a
  `_close_allowed() -> bool` built from the Global Constraints formula,
  checking `is_automation()` first. It is called where
  `identity_mode.is_human() or _automated_sweep()` is today. Wrap it so that
  `AutomationIdentityError` prints `vrg-epic-audit: <message>` to stderr and
  returns 1, following `bin/vrg_ops_report.py`'s handling. The refusal message
  names the verified automation identity and a human outside GitHub Actions,
  and no flag. The `--close` argparse help, which today reads "A human action
  (or the scheduled reconciliation sweep)", and the parser description in
  `_parse_args`, which today says "pass --close (as a human)", state the same
  rule. Delete
  `_SWEEP_ENV`, `_automated_sweep` and their comments.
  Run Step 7 again. Expected: pass.
- [ ] **Step 9: Re-anchor `--details`.** Update
  `test_list_details_refused_under_epic_sweep` in `test_vrg_security_record.py` (it
  sets `VRG_EPIC_SWEEP=1` today): set `GITHUB_ACTIONS=true` instead, assert
  that stderr has `--details is refused under GitHub Actions`, and keep its
  "plain `list` still works" assertion. Run `vrg-container-run -- pytest
  tests/vergil_tooling/test_vrg_security_record.py -q`. Expected: that test
  fails, since `_list` does not yet refuse under GitHub Actions.
- [ ] **Step 9b: Change `_list`.** The condition becomes
  `os.environ.get("GITHUB_ACTIONS") == "true"` and the message reads
  `--details is refused under GitHub Actions (GITHUB_ACTIONS is true):
  advisory text must never reach a log`. Run Step 9's command again.
  Expected: pass. Then
  `vrg-git grep -n VRG_EPIC_SWEEP -- src` prints nothing, and in `tests` the
  only remaining mention is `test_close_ignores_retired_sweep_flag`.
- [ ] **Step 10: Docs.** Rewrite each mention of `VRG_EPIC_SWEEP` in the three
  doc pages to the new rules: `--close` takes the verified automation identity
  or a human outside GitHub Actions, and `--details` is refused under GitHub
  Actions. In `cli-tools-overview.md`, also rewrite the `vrg-epic-audit`
  rows to the new gate:
  - Preconditions: the two allowed callers.
  - Failure mode: the refusal for an agent, and for a human under GitHub
    Actions; the exit 1 on an empty or failed automation verification, which
    makes a network call when `VRG_AUTOMATION_APP` is set.
  - Exit codes: the identity-error exit.

  `vrg-git grep -n VRG_EPIC_SWEEP -- docs/site` prints nothing.
- [ ] **Step 11: Validate and commit.** Run `vrg-container-run --
  vrg-validate`, then `vrg-container-run -- env GITHUB_ACTIONS=true pytest
  tests/vergil_tooling -q` (Review Focus 1). Expected: both pass. Commit with
  `vrg-commit --type feat --scope identity`.

### Task 5: Validate the released gate in the real sweep (validation)

Filed with `vrg-issue-create --kind validation --blocked-by <Task 4>`.

- **Preconditions:**
  - `vrg-release-record check vergil-project/vergil-tooling#<Task 4>` exits 0.
    For exit 4, the cross-check is the whole check:
    `vrg-git merge-base --is-ancestor <Task 4 merge sha> <release tag sha>`
    exits 0.
  - Task 3 is closed.
- **Procedure:** for each configured org, take the first `epic-sweep` run that
  installed a vergil-tooling release containing Task 4. Its log names the
  installed version. Confirm that the reconcile step passed the `--close` gate
  and that both jobs succeeded.
- **Acceptance:** a green run on the released tooling in every configured org.

### Task 6: Retire the sweep flag from the workflow (vergil-actions)

**Files:**

- Modify: `.github/workflows/ops-epic-sweep.yml` (delete `VRG_EPIC_SWEEP: "1"`
  and its comment)
- Modify: `docs/site/docs/workflows/ops-epic-sweep.md` (Behavior step 3; the
  paragraph beginning "`vrg-epic-audit --close` is otherwise a human-only
  action")

- [ ] **Step 1: Remove the flag** and its two comment lines from the reconcile
  step.
- [ ] **Step 2: Rewrite the page.** Behavior step 3 no longer lists the flag.
  The authorization paragraph says that `--close` admits the verified
  automation identity (the App token, checked against `VRG_AUTOMATION_APP`) or
  a human outside GitHub Actions, and that no environment flag authorizes it.
- [ ] **Step 3: Validate and commit.** Run `vrg-container-run --
  vrg-validate`. Expected: pass, and `vrg-git grep -n VRG_EPIC_SWEEP` prints
  nothing outside past release notes. Commit with `vrg-commit --type ci
  --scope ops-epic-sweep`. The push touches `.github/workflows/**`, which the
  user App's `workflows: write` permission allows, so this task's run pushes
  and submits its own PR with `vrg-submit-pr`, as `issue-implement` does.

### Task 7: Release vergil-actions without the sweep flag (deployment)

Filed with `vrg-issue-create --kind deployment --blocked-by <Task 6>`.

- **Preconditions:**
  - `vrg-release-record check vergil-project/vergil-actions#<Task 6>` exits 0.
    For exit 4, the cross-check is the whole check:
    `vrg-git merge-base --is-ancestor <Task 6 merge sha> <v2.1 tag sha>` exits 0.
  - Human-attested: the `v2.1` tag of vergil-actions includes Task 6.
- **Human-run steps (need a human identity):** the vergil-actions release that
  moves `v2.1`.
- **Procedure:** in each configured org, the first `epic-sweep` run after the
  release succeeds, and its reconcile step's environment shows no
  `VRG_EPIC_SWEEP`.
- **Acceptance:** the green run in every configured org.

### Task 8 and Task 9: Bookends

- **Task 8** (vergil-project/vergil-tooling#5100): the documentation-review
  sweep, per its issue. It spawns a same-repo doc task for any page outside
  vergil-tooling that still describes the old gate.
- **Task 9** (vergil-project/.github#1583): the retrospective, with
  `epic-retrospective`, once every other task is closed.

## Evolution during execution

- **2026-11-28: rebased onto epic 1384 and the changes since planning (Task 1b,
  vergil-project/.github#1875).** This epic was planned before agents submitted
  their own PRs. vergil-project/.github#1384 now has them submit and finalize
  PRs into `develop`, and the user App holds `workflows: write`, so a push that
  touches `.github/workflows/**` is no longer refused. Tasks 2, 2b and 6 were
  reworded: the task's run pushes and submits its own PR, and no human pushes
  it. Releases stay human steps. The human's steps are listed in Global
  Constraints: Task 3a's setup and checks, the releases before Tasks 3, 5 and 7,
  and the optional `workflow_dispatch`. mq-rest-admin-project's Epic Sweep,
  `disabled_inactivity` at planning time, was re-enabled and now runs green
  daily, so Task 3a checks every configured org's sweep is `active` and
  re-enables only one found disabled. vergil-project/.github#1494 added a
  per-job token verification step to the `epic-sweep` job. Task 2 is still
  needed, because that step runs in its own process and the `--close` gate
  reads the variable in the reconcile step. The setup checks,
  `vrg-trusted-authors check` and `vrg-trusted-authors app-secrets`, are
  human steps, and the agent identity is refused (exit 2). Each runs once with
  no `--org`, and `--org` reruns confirm a fix. Task 4 Step 1 is done:
  vergil-project/vergil-tooling#5279 added the autouse `_hermetic_actions_env`
  fixture, so the conftest change is dropped and Step 1 is a check. Task 4
  Step 6 finds the sweep-path tests by searching for `VRG_EPIC_SWEEP` under
  `tests`, not by line number. The rollout order, the gate and the task list
  are unchanged. The spec §5, this plan, the epic body's Scope and the bodies
  of vergil-project/vergil-actions#1422, #1423 and #1425,
  mnemosys-project/.github#131 and vergil-project/vergil-tooling#5133 were
  edited in place by this task, before any implementation task started.

- **2026-11-29: Task 3a's acceptance narrowed for one org (ruling N0.2 on
  vergil-project/.github#1581, and the human's `Scope change` comment on
  vergil-project/vergil-actions#1423).** `vrg-trusted-authors check` exited 0
  for all four configured orgs. `vrg-trusted-authors app-secrets` exited 1.
  Every finding was in mq-rest-admin-project, an org that was outside the scope
  of vergil-project/.github#1384 and that carries that epic's accepted risk
  (rulings N0.13 and N0.21). Task 3a was accepted with that org's app-secrets
  findings counted, not fixed. They are tracked in
  mq-rest-admin-project/.github#61. That org's Epic Sweep is active, passes the
  automation-token verification, and runs green.

- **2026-11-29: Task 6 edited the page's item 4, not "Behavior step 3" (human
  ruling `accept` on vergil-project/vergil-actions#1425).** The flag was listed
  in the Behavior list's `vrg-epic-audit --close` item, item 4. The plan's
  "step 3" referred to that item.
