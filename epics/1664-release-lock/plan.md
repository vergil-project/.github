# release-lock: a release lock for `develop` — implementation plan

- **Epic:** vergil-project/.github#1664
- **Planning issue:** vergil-project/.github#1662 (review history is in its
  comments)
- **Status:** draft

> **For agentic workers:** each implementation task is one PR, run with
> `issue-implement`; operational tasks are run with `issue-deploy` or
> `issue-validate`. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** a release runs against a quiescent `develop`: once it cuts, no PR
merges into `develop` except the release's own, agents keep submitting and
running CI throughout, and nothing (a crash, a lock break or a cleanup sweep)
strands a PR unarmed or removes the release's worktree.

**Architecture:** three steps, in order. Phase 0 fixes the incident in
vergil-project/vergil-tooling#5187 by itself: cleanup never removes a
`release/*` worktree while a release tracking issue is open. Phase 1 moves
every tool that gets a PR into `develop` onto one PR path,
`lib/pr_path.py`, which judges, arms and (for a clean-status PR) merges, and
reduces `vrg-finalize-pr` to watching and cleaning up. Phase 2 builds the
release lock on that path: a ref, `refs/vergil/release-lock`, taken by
create-only push and updated by compare-and-swap; an arming-ref handshake in
the path; a disarm sweep before the cut and a re-arm sweep at the end; stale
reclaim, a human break and the merge watch's waiting.

**Tech Stack:** Python 3 (vergil-tooling, pytest), git refs pushed through
the relay transport, GitHub GraphQL auto-merge mutations, Markdown skills
(vergil-claude-plugin), Zensical site docs.

**Spec:** [`spec.md`](spec.md) in this directory. Section references (§5.4)
are to it.

## Global Constraints

- All lock state lives in refs: `refs/vergil/release-lock`,
  `refs/vergil/release-lock-history`,
  `refs/vergil/release-lock-arming/<pr>` (§5.2, §5.4). Never an issue or a
  repo variable.
- Taking a ref is a create-only push, `--force-with-lease=<ref>:`; updating
  or deleting one is a compare-and-swap push,
  `--force-with-lease=<ref>:<expected-sha>` (§3.5, §5.2).
- Lock and arming refs are read with **no** trusted-author check (§5.10). A
  lock that cannot be read or parsed is **held**, never absent (§5.2, §6).
- Timing constants, all in `lib/release_lock/model.py`, and nowhere else:
  `HEARTBEAT_INTERVAL_SECS = 60`, `STALE_AFTER_SECS = 900`,
  `ARMING_EXPIRY_SECS = 300`, `ARM_CALL_BOUND_SECS = 60` (well below the
  expiry, §5.4), `ARMING_WAIT_BOUND_SECS = 900`,
  `BROKEN_WATCH_POLL_SECS = 300`. The normal watch poll stays what it is
  today. (§7 leaves these to the builder; the plan fixes them so every task
  uses the same values.)
- Merge methods: `MERGE` for a same-repo `release/post-*` head with a
  trusted author and for a trusted-author PR labelled `dependency-update`;
  `REBASE` for a batch PR (trusted linkage, as submit does today); `SQUASH`
  otherwise. Worked out from the PR, never from the caller (§5.4).
- The one PR path accepts only a same-repo, non-draft PR into `develop`
  whose branch has a trusted author (`finalize_watch.confirmed_head`'s rule)
  and which passes the provenance check (§5.1).
- Only the disarm sweep turns auto-merge off (§5.1). No other code does.
- After Task 9 no module outside `lib/pr_path.py` calls
  `enablePullRequestAutoMerge`, `gh pr merge` or a wait-and-merge against
  `develop`. The release PR into `main` (`lib/release/merge.py`, `--admin`,
  pinned to the head) is the one exception (§5.4).
- `vrg-release` and `vrg-release-lock break` are human only, fail-closed
  against every agent identity and agent signal, as `bin/vrg_release.py` is
  today. The agent identity may read the lock, arm any PR the path accepts
  and reclaim a stale lock; it never takes or breaks one (§6). `vrg-git`
  refuses every push to the lock, history and arming refs (Task 14); only
  the tooling writes them, through `lib.git`.
- No silent failures: a failed disarm, re-arm, ref write or issue read stops
  the step with an error naming what failed (§6).
- Every vergil-tooling task ends with `vrg-container-run -- vrg-validate`
  green and a commit with `vrg-commit`; every new or changed behavior is
  test-first (write the test, see it fail, implement, see it pass).
- Releases (vergil-tooling and vergil-claude-plugin) are human actions; a
  deployment task never cuts one. Deployment tasks follow the plugin's
  `issue-deploy/references/release-coverage.md`: a completed `vrg-release`
  installs the release on the host that ran it and in every running VM, so
  a deployment task's precondition is `vrg-release-record check` on each
  task it ships, it never reinstalls or re-verifies what the release
  installed, and its steps are only what the release leaves over (for the
  plugin, `/reload-plugins` in each running session, a human-run step).
  A check that released behavior works belongs to a validation task.

## Review Focus

1. **Two releases at once.** Two humans (or one human in two shells) start
   `vrg-release` together. Expected: exactly one create-only push wins; the
   other refuses, naming the holder, and has disarmed nothing (Task 23,
   `test_second_release_refused_before_disarm`).
2. **A PR going green during the quiesce.** A PR's checks pass between the
   lock and the disarm sweep. Expected: it either merged before the cut and
   is in the release, or is disarmed and merges at the unlock; never merged
   after the cut (Task 19, `test_arm_racing_lock_never_arms_under_lock`;
   Task 23, `test_merge_between_gates_and_disarm_rejudges_new_head`).
3. **An unreadable or corrupt lock.** The lock ref points at a commit whose
   file is not valid JSON. Expected: everything treats it as held and
   reports it; nothing deletes or overwrites it except `break`
   (Task 17, `test_unparseable_lock_reads_as_held`; Task 22,
   `test_reclaim_refuses_unparseable_lock`).
4. **A laptop that sleeps mid-release.** The heartbeat goes stale while the
   tracking issue is open. Expected: no watch reclaims it (an open tracking
   issue keeps it the human's); `--resume` after wake finds its own lock and
   goes on (Task 18, `test_stale_heartbeat_open_issue_not_stale`; Task 21,
   `test_own_write_cas_failure_retried`).
5. **An agent's watch past its deadline during a long release.** Expected:
   the watch ends with the `held by release` outcome and its own exit code,
   not a timeout or `failed: auto-merge off`, and names the release, version,
   stage and health (Task 26, `test_deadline_while_held_exits_held`).

---

## Delivery

Every task is filed under the epic, vergil-project/.github#1664, in the repo
its PR lands in. The plan task ID is the `Plan task:` key `file-tasks`
writes.

| Task | Repo | Kind | What | Blocked by |
|---|---|---|---|---|
| 1 | `.github` | task | Spec and plan (vergil-project/.github#1665) | — |
| **Phase 0** | | | | |
| 2 | `vergil-tooling` | task | Cleanup never removes a `release/*` worktree while a release tracking issue is open; every removal logged; "release worktree vanished" error | — |
| 3 | `vergil-tooling` | deployment | A vergil-tooling release carries Task 2 (the release gate; the release installs it) | 2 |
| **Phase 1** | | | | |
| 4 | `vergil-tooling` | task | Provenance relaxation for arming and the path's clean-status merge; audit actor check follows it | — |
| 5 | `vergil-tooling` | task | The one PR path (`lib/pr_path.py`), the `MERGE` method; `vrg-submit-pr` arms through it | 4 |
| 6 | `vergil-tooling` | task | Push mode: `vrg-submit-pr --push` judges a head before pushing it to an open PR's branch | 5 |
| 7 | `vergil-tooling` | task | Mechanized automation (`mechanized_pr`) opens and arms through the path; `pr_merge.wait_until_merged` becomes watch-only | 5 |
| 8 | `vergil-tooling` | task | `vrg-update-deps` and the release's `update-deps` stage arm through the path; their direct merge retired | 5 |
| 9 | `vergil-tooling` | task | The release's back-merge arms through the path; `wait_and_merge` kept for `main` only; a guard test for the one path | 7, 8 |
| 10 | `vergil-tooling` | task | `vrg-finalize-pr` reduced: no auto-merge turn-off, no provenance or gate re-checks | 15 |
| 10a | `vergil-tooling` | deployment | A vergil-tooling release carries Task 10 (the release gate; the release installs it) | 10 |
| 11 | `vergil-tooling` | deployment | A vergil-tooling release carries Tasks 4–9 (the release gate; the release installs it) | 4, 5, 6, 7, 8, 9 |
| 12 | `vergil-claude-plugin` | task | The pr-watch skill pushes its fixes with `vrg-submit-pr --push` | 11 |
| 13 | `vergil-claude-plugin` | deployment | A plugin release carries Task 12; every running session reloads its plugins | 12 |
| 14 | `vergil-tooling` | task | `vrg-git` refuses a plain push to an open develop PR's branch, naming `vrg-submit-pr --push`, and every push to the lock refs | 13 |
| 14a | `vergil-tooling` | task | Every other tooling push to an open develop PR's branch goes through the path or refuses; a guard test for branch pushes | 6 |
| 14b | `vergil-tooling` | task | `vrg-gh` refuses an agent's `pr update-branch` on a PR into `develop`, naming the path; the guard test classifies server-side branch updates | 14a |
| 15 | `vergil-tooling` | deployment | A vergil-tooling release carries Tasks 14, 14a and 14b (the release gate; the release installs it) | 13, 14, 14a, 14b |
| 16 | `vergil-tooling` | validation | Phase 1 exit: every caller goes through the one path, live | 10a |
| **Phase 2** | | | | |
| 17 | `vergil-tooling` | task | Lock refs: model, create-only and compare-and-swap writes, history, arming refs | 16 |
| 18 | `vergil-tooling` | task | Staleness; `vrg-release-lock status`; the lock in `vrg-repo-status` | 17 |
| 19 | `vergil-tooling` | task | The arming gate in the path, the holder's pass, `held for release` in submit and the mechanized jobs | 17 |
| 20 | `vergil-tooling` | task | The disarm and re-arm sweeps | 19 |
| 21 | `vergil-tooling` | task | The lock owner: serialised writes and the background heartbeat | 17 |
| 22 | `vergil-tooling` | task | Reclaim and `vrg-release-lock break` | 18, 20 |
| 23 | `vergil-tooling` | task | `vrg-release`: pre-check, lock, quiesce and cut; the early-exit unlock path | 21, 22 |
| 24 | `vergil-tooling` | task | `vrg-release`: the `unlock` and `rearm` stages, the stray-merge checks and the abandon step | 23 |
| 25 | `vergil-tooling` | task | `vrg-release`: `--resume` and `--supersede` under the lock | 24 |
| 26 | `vergil-tooling` | task | The merge watch under the lock (`vrg-finalize-pr`, `vrg-pr-await`) | 19, 22 |
| 27 | `vergil-tooling` | task | Cleanup safety also keys on the lock | 18 |
| 28 | `vergil-tooling` | task | The backstop audit: invariant breaches, drafts, stale locks, outsider PRs | 18 |
| 29 | `vergil-tooling` | deployment | A vergil-tooling release carries Tasks 17–28 (the release gate; the release installs it) | 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28 |
| 30 | `vergil-claude-plugin` | task | Skills re-run the watch on its `held by release` exit; pr-watch's outcomes follow Tasks 10 and 26 | 29 |
| 31 | `vergil-claude-plugin` | deployment | A plugin release carries Task 30; every running session reloads its plugins | 30 |
| 32 | `vergil-tooling` | validation | A live vergil-tooling release under the lock, with an agent PR in flight | 29, 31 |
| 33 | fixtures | fixture runs | One run on each of the six fixtures against the Task 29 release | 29 |
| doc-review | `vergil-tooling` | task | Documentation review: `Documentation review: release-lock` | 32, 33 |
| retrospective | `.github` | retrospective | `Retrospective: release-lock` | all others |

### Phase 1 exit criteria

Phase 2 starts only when all of these hold; Task 16 records them, and Task
17, the root of phase 2, is blocked by it:

1. Every caller §5.4 names (submit, pr-watch fixes, `mechanized_pr`,
   standalone `vrg-update-deps`, the release's `update-deps` stage and
   back-merge) arms or merges a PR into `develop` only through
   `lib/pr_path.py`. (`vrg-finalize-pr`, `vrg-pr-await` and the re-arm
   sweeps join in phase 2, Tasks 20 and 26; until then finalize neither
   arms nor merges, and criterion 4 holds it to never turning auto-merge
   off.)
2. The guard test of Task 9 passes: outside the named allowed sites, no
   module calls `github.merge`, `enablePullRequestAutoMerge`, a `gh pr
   merge` argument list or `wait_and_merge`, and every allowed site but
   the path's own serves `main` only. Waiting on a PR into `develop` never
   merges it (Task 7).
3. The pr-watch skill pushes with `vrg-submit-pr --push` and `vrg-git`
   refuses a plain push to an open develop PR's branch (Tasks 12, 14).
   Every other push the tooling makes to a branch goes through the path or
   refuses when the branch has an open PR into `develop`, and the guard
   test of Task 14a passes (Task 14a). `vrg-gh` refuses an agent's `pr
   update-branch` on a PR into `develop`, and no server-side branch update
   is made outside the guard's allowed sites (Task 14b).
4. `vrg-finalize-pr` never turns auto-merge off (Task 10). It is released
   last, after criterion 3 holds on the host and the VMs: the watch keeps
   judging each new head of an open PR until every push to one is judged
   by the path.
5. All of it is released and installed, and Task 16 has run green.

### Operational tasks

- **Task 3** is the release gate of the incident fix, ahead of everything,
  since the human must otherwise wait out agents by hand before every
  release. Nothing downstream needs it; its closure is the signal that the
  #5187 fix is released.
- **Tasks 11, 13 and 15** sequence a cross-repo cut-over: the plugin's
  pr-watch cannot use `--push` until a release carries it (11), and `vrg-git`
  must not refuse a plain push until the plugin that stops making one is
  installed (13). Task 15 also ships Task 14a, which brings the tooling's
  own other branch pushes onto the path, and Task 14b, which closes the
  server-side branch update to agents. **Task 10a** comes last: the
  watch's per-head re-check is removed only once Task 15 is installed, so
  every new head of an open PR stays judged throughout the cut-over. Each deployment's procedure starts with
  `vrg-release-record check <owner>/<repo>#<N>` for each task it ships.
- **Task 29** ships phase 2; **Task 31** ships the skill rule that depends
  on its exit code.
- **Task 33** is a fixture run (`fixture-run`): the lock changes
  `vrg-release` and the release's language-specific `update-deps` stage,
  and the one PR path changes every submit, so every language and both
  shapes are affected and all six fixtures are seeded:

  ```bash
  fixture-run vergil-project/.github#1664 \
    python-lib,python-app,rust-lib,rust-app,ts-lib,ts-app \
    --validates "the release lock and the one PR path, vergil-tooling as released by Task 29" \
    --after <Task 29 ref>
  ```

  Each run's three tasks are keyed `Plan task: 33 <fixture>`.

### Notes for `file-tasks`

- **#5187.** vergil-project/vergil-tooling#5187 is the intake report Task 2
  fixes. Once Task 2 is filed, close #5187 as completed with the comment
  `Tracked as <Task 2 ref> under vergil-project/.github#1664.` Task 2's body
  refs it.
- **Advisories.** Several advisories track the planning issue
  (`vrg-security-record list` names them). Before
  `Tasks filed: yes`, retarget each from vergil-project/.github#1662 to the
  task or tasks that fix it (`vrg-security-record retarget … --from … --to
  …`, one after another), choosing the tasks from each advisory's own notes.
  All fix tasks are in `vergil-project`, so no advisory moves.
- **The follow-up intakes** raised in the review rounds
  (vergil-project/.github#1674, vergil-project/.github#1681) are not tasks of
  this epic.

---

## Phase 0

### Task 2: Cleanup safety keyed on an open release tracking issue (vergil-tooling)

Spec §5.8, phase 0 of §5.

**Files:**

- Modify: `src/vergil_tooling/bin/vrg_finalize_pr.py` (the cleanup around
  `_CLEARABLE_STATES`, lines ~955–1060)
- Modify: `src/vergil_tooling/lib/worktrees.py` (add the protection
  predicate)
- Modify: `src/vergil_tooling/lib/release/preflight.py`
  (`_trusted_release_issues` is reused; no behavior change)
- Modify: `src/vergil_tooling/lib/release/orchestrator.py` (the vanished
  check before each stage up to `teardown-worktree`)
- Modify: `src/vergil_tooling/lib/release/finalize.py`,
  `src/vergil_tooling/lib/release/supersede.py` (log their sanctioned
  removals)
- Modify: `src/vergil_tooling/lib/managed_worktree.py` (`remove_worktree`
  calls `worktrees.log_removal`, so `update_deps/pr.py`'s removal of its
  managed worktree, and any other caller, is logged)
- Test: `tests/vergil_tooling/test_vrg_finalize_pr.py`,
  `tests/vergil_tooling/test_worktrees.py`,
  `tests/vergil_tooling/test_release_orchestrator.py`,
  `tests/vergil_tooling/test_managed_worktree.py`

**Interfaces:**

- Produces: `worktrees.release_protection(repo: str) -> ReleaseProtection`,
  a frozen dataclass `ReleaseProtection(active: bool, reason: str)`; `active`
  while any open, trusted release tracking issue exists. A failed read
  raises `worktrees.ProtectionReadError`, which cleanup treats as protected.
  Task 27 adds the lock to its key; this key stays.
- Produces: `worktrees.log_removal(path: Path, branch: str, reason: str) ->
  None`, one line on stderr and one in the running command's run log (the
  `progress.RunLog` that `vrg-finalize-pr` and `vrg-release` already
  write, through `progress.emit`): `removed worktree <path> (branch
  <branch>): <reason>`. `lib/activity_log.py` only renders closed issues
  and is not a log target.
- Produces: `release.orchestrator.ReleaseWorktreeVanished(ReleaseError)`.

- [ ] **Step 1: Write the failing tests**
  - `test_cleanup_skips_release_worktree_while_release_open`: a merged
    `release/2.1.9` worktree, `release_protection` active → not removed;
    the output says `kept .worktrees/release-2.1.9: a release is running`.
  - `test_cleanup_removes_release_worktree_when_no_release_open`: same
    worktree, protection inactive → removed and logged.
  - `test_cleanup_treats_failed_protection_read_as_protected`: the read
    raises → no `release/*` worktree removed, the error is printed, and the
    exit is non-zero.
  - `test_every_removal_is_logged`: a merged feature worktree's removal
    writes the `removed worktree …` line with the reason `PR merged`, on
    stderr and in the run log; so does `managed_worktree.remove_worktree`'s
    removal of an update-deps managed worktree, with its own reason.
  - `test_release_fails_when_worktree_vanished_before_teardown`: the
    worktree path is missing before `confirm-main` → `ReleaseWorktreeVanished`
    naming the path.
  - `test_no_vanished_check_after_teardown`: `ctx.worktree_path is None`
    after `teardown-worktree` → no error.
- [ ] **Step 2: Run them and see them fail.**
  `vrg-container-run -- pytest tests/vergil_tooling/test_vrg_finalize_pr.py
  tests/vergil_tooling/test_worktrees.py
  tests/vergil_tooling/test_release_orchestrator.py -k
  "release_worktree or removal or vanished or teardown"` → FAIL.
- [ ] **Step 3: Implement.** Cleanup that judges what is removable (the
  finalize cleanup and any sweep of worktrees that calls it) skips every
  `release/*` worktree while protection is active. The release's own
  removals (`teardown-worktree`, supersede's `remove_release_branch`) are not
  routed through the protection and call `log_removal`.
- [ ] **Step 4: Run the tests and see them pass; run
  `vrg-container-run -- vrg-validate`; commit.** The PR body carries
  `Ref vergil-project/vergil-tooling#5187`.

### Task 3: Release the cleanup fix (deployment)

The release's gate for the incident fix: its closure records that the fix
for #5187 is released.

- Precondition: `vrg-release-record check vergil-project/vergil-tooling#<Task 2>`
  exits 0.
- Procedure: that check, alone; nothing is installed (the release did it).
- Acceptance: the check passes; the result names the release version.

---

## Phase 1: the one PR path

### Task 4: Provenance relaxation for the one path (vergil-tooling)

Spec §5.1 (the relaxed rule), §5.9 (the audit follows it).

**Files:**

- Modify: `src/vergil_tooling/lib/pr_provenance.py` (`_own_pr`,
  `evaluate`, `_merge_close`)
- Modify: `src/vergil_tooling/lib/agent_audit.py` (`_actor_findings`,
  `_provenance_findings`)
- Test: `tests/vergil_tooling/test_pr_provenance.py`,
  `tests/vergil_tooling/test_agent_audit.py`, new fixtures under
  `tests/vergil_tooling/fixtures/pr_provenance/`

**Interfaces:**

- Produces: `pr_provenance.evaluate(actions, *, author, same_repo: bool,
  branch_trusted: bool) -> ProvenanceResult`. The two new keyword arguments
  are required; every caller passes them from the PR snapshot.

- [ ] **Step 1: Write the failing tests** (fixtures as JSON timelines)
  - `test_user_agent_enable_on_others_trusted_pr_allowed`
    (`others_pr_auto_merge_enable.json`): the user agent enables auto-merge
    on a same-repo PR authored by the automation App → no violation.
  - `test_user_agent_clean_merge_on_others_trusted_pr_allowed`
    (`others_pr_clean_merge.json`): a direct merge with its `closed` event,
    same case → no violation.
  - `test_enable_on_fork_pr_still_violation`: same enable on a fork PR →
    violation.
  - `test_enable_on_untrusted_branch_still_violation`: same-repo branch with
    an untrusted author → violation.
  - `test_other_forbidden_actions_unchanged`: every existing violation
    fixture still yields its violation.
  - `test_audit_actor_accepts_trusted_enable_on_others_pr` and
    `test_audit_actor_flags_enable_on_fork_pr` in `test_agent_audit.py`.
- [ ] **Step 2: Run them and see them fail.**
- [ ] **Step 3: Implement** the rule exactly as §5.1 states it: the
  relaxation covers an auto-merge enable and a clean-status direct merge
  with its merge-close event, by a trusted identity, on a same-repo PR whose
  branch has a trusted author. Nothing else in the relaxation changes.
  Turning auto-merge on or off changes no content, so it is not
  involvement: `pr_provenance.pr_actors`, the evidence
  `finalize_watch.agent_involvement` and the audit's `_check_landing` judge
  involvement by, leaves out the actor of every `auto_merge_enabled` and
  `auto_merge_disabled` event. The path's direct merge at clean status is
  the same decision as an arm, so `pr_actors` also leaves out the actor of
  its `merged` event and of the merge-close `closed` event, on a same-repo
  PR whose branch has a trusted author (the case the relaxation covers).
  An agent reclaim's re-arm of a human's, dependency-update or mechanized
  PR, whether it arms the PR or merges it directly, leaves it not
  agent-involved.
  Tests: `test_pr_actors_leaves_out_arming_events` (an agent's
  `auto_merge_enabled` and `auto_merge_disabled` events on a human's PR →
  the agent is not among the actors),
  `test_pr_actors_leaves_out_path_direct_merge` (an agent's `merged` and
  merge-close `closed` events on a human's same-repo PR → the agent is not
  among the actors; on a fork PR they still count),
  `test_audit_agent_armed_human_pr_not_gated` (`_check_landing` runs no
  gate findings on it) and
  `test_audit_agent_direct_merged_human_pr_not_gated` (the same for a human
  PR an agent re-arm merged directly at clean status).
- [ ] **Step 4: Pass, validate, commit.**

### Task 5: The one PR path (vergil-tooling)

Spec §5.1, §5.4.

**Files:**

- Create: `src/vergil_tooling/lib/pr_path.py`
- Modify: `src/vergil_tooling/lib/auto_merge.py` (`MergeMethod` gains
  `"MERGE"`; `enable_auto_merge` and `_merge_now` become private to the path,
  renamed `_enable` and `_merge_now`)
- Modify: `src/vergil_tooling/bin/vrg_submit_pr.py` (arms through
  `pr_path.arm`)
- Test: `tests/vergil_tooling/test_pr_path.py` (new),
  `tests/vergil_tooling/test_auto_merge.py`,
  `tests/vergil_tooling/test_vrg_submit_pr.py`

**Interfaces:**

- Produces, in `lib/pr_path.py`:

  ```python
  ArmOutcome = Literal["armed", "merged", "held", "refused"]

  @dataclass(frozen=True)
  class ArmResult:
      outcome: ArmOutcome
      pr_url: str
      head: str
      method: MergeMethod | None
      detail: str            # the reason for "refused"; "held for release <v>" for "held"

  class PRPathError(RuntimeError): ...

  def accepts(pr_url: str) -> str | None: ...        # None when accepted, else why not
  def merge_method(pr_url: str) -> MergeMethod: ...   # raises PRPathError when it cannot tell
  def arm(pr_url: str, *, clone: Path | None = None) -> ArmResult: ...
  ```

  `arm` reads the PR at its current head, its first read behind
  `retry.retry_known_resource` (as `release.merge.known_pr_state` reads
  one, #3137), since every caller arms a PR GitHub has just created and a
  brief 404 then means "not readable yet". It runs `accepts`, the provenance
  check and the agent gates (`agent_gates.evaluate`) at that head, works out
  the method, and enables auto-merge pinned to the head. The gates judge in
  a fresh fetch of the PR's own repo: `clone` when given, checked as
  `finalize_watch._require_clone_of` checks it, otherwise a clone the path
  makes itself, so an arm run from a clone of another repo (a reclaim, a
  sweep, a watch re-arm) still judges. The gates apply only to an
  agent-involved PR, by `finalize_watch.agent_involvement`'s rule; a PR with
  no agent involvement (the back-merge, a dependency-update PR, a mechanized
  sync PR) is armed after `accepts` and the provenance check alone. GitHub's refusal
  for a clean-status PR becomes a direct merge at that head with that
  method (outcome `merged`). A PR it does not accept or that fails a check
  is `refused` and left unarmed. `"held"` is produced from Task 19 on.
- Consumes: `finalize_watch.confirmed_head`,
  `finalize_watch.agent_involvement`, `finalize_watch._require_clone_of`
  (made public as `require_clone_of`), `pr_provenance.check_pr`,
  `agent_gates.evaluate`, `update_deps.context.DEPS_LABEL`, submit's batch
  linkage reader.

- [ ] **Step 1: Write the failing tests** in `test_pr_path.py`
  - `test_method_merge_for_trusted_post_release_head`: head
    `release/post-2.1.9`, trusted author → `MERGE`.
  - `test_method_merge_for_trusted_dependency_update_pr` → `MERGE`.
  - `test_method_rebase_for_batch_pr` → `REBASE`.
  - `test_method_squash_otherwise` → `SQUASH`.
  - `test_method_refuses_post_release_head_from_untrusted_author`:
    `PRPathError` naming why.
  - `test_arm_refuses_fork_pr`, `test_arm_refuses_draft_pr`,
    `test_arm_refuses_failing_gates`: `outcome == "refused"`, no GraphQL
    mutation sent.
  - `test_arm_clean_status_merges_directly_at_head`: the enable is refused
    as clean → one merge call with `--match-head-commit <head>` and the
    worked-out method; `outcome == "merged"`.
  - `test_arm_is_pinned_to_current_head`.
  - `test_arm_back_merge_pr_passes_without_task_issue` and
    `test_arm_deps_pr_passes_without_task_issue`: no agent involvement →
    gates not run, `outcome == "armed"`.
  - `test_arm_agent_pr_runs_gates`: agent-involved → `agent_gates.evaluate`
    called once at the head.
  - `test_arm_agent_armed_deps_pr_not_gated`: a dependency-update PR whose
    only agent event is an earlier `auto_merge_enabled` by the user agent →
    gates not run, `outcome == "armed"`.
  - `test_arm_from_foreign_clone_judges_in_fresh_fetch`: run from a clone
    of another repo with no `clone` → the gates judge in the path's own
    fetch of the PR's repo.
  - `test_arm_refuses_clone_of_wrong_repo`: a `clone` of another repo →
    `PRPathError`.
  - `test_arm_retries_brief_404_on_new_pr`: the first read 404s, then
    succeeds → armed; a 404 past the retry's bound raises, naming the PR.
- [ ] **Step 2: Run them and see them fail.**
- [ ] **Step 3: Implement** `lib/pr_path.py`; move `vrg-submit-pr`'s arming
  call onto `pr_path.arm`, mapping `refused` to its existing failure output.
- [ ] **Step 4: Pass**, including the existing `test_vrg_submit_pr.py`
  suite unchanged except where it patched `auto_merge.enable_auto_merge`
  (patch `pr_path.arm` instead). **Validate, commit.**

### Task 6: Push mode for an open PR's branch (vergil-tooling)

Spec §5.4 (every push to an open PR's branch goes through the path).

**Files:**

- Modify: `src/vergil_tooling/lib/pr_path.py` (add `push_to_open_pr`)
- Modify: `src/vergil_tooling/bin/vrg_submit_pr.py` (add `--push`)
- Test: `tests/vergil_tooling/test_pr_path.py`,
  `tests/vergil_tooling/test_vrg_submit_pr.py`

**Interfaces:**

- Produces: `pr_path.push_to_open_pr(branch: str, *, head: str,
  lease: str | None) -> PushResult`, with `PushResult(pushed: bool,
  pr_url: str, detail: str)`. It finds the branch's open PR into `develop`
  (its first read of the PR behind the same known-resource retry as `arm`),
  runs the provenance check and the agent gates against `head` before
  pushing, and pushes with `--force-with-lease=<branch>:<lease>` when
  `lease` is given (a rebased head), a plain push otherwise. A head that
  fails a check is not pushed.
- Produces: `vrg-submit-pr --push [--force-with-lease]`, run in the
  branch's worktree; exit 0 pushed, non-zero refused with the reason.

- [ ] **Step 1: Failing tests:**
  `test_push_mode_refuses_head_failing_gates` (no `git push` issued),
  `test_push_mode_pushes_passing_head`,
  `test_push_mode_rebased_head_uses_lease`,
  `test_push_mode_refuses_branch_with_no_open_develop_pr`,
  `test_push_mode_leaves_auto_merge_on` (no disable mutation).
- [ ] **Step 2: Fail; Step 3: implement; Step 4: pass, validate, commit.**

### Task 7: Mechanized automation through the path (vergil-tooling)

Spec §5.4 (`mechanized_pr` converges on the path).

**Files:**

- Modify: `src/vergil_tooling/lib/mechanized_pr.py` (`_enable_auto_merge`
  and its direct merge removed; `open_sync_pr` calls `pr_path.arm`; it keeps
  `_wait_until_merged`)
- Modify: `src/vergil_tooling/lib/pr_merge.py` (`wait_until_merged` becomes
  watch-only: it never calls `github.merge`, drops its `strategy`
  argument, and treats auto-merge off on an open PR as a reason to wait, not
  to merge; behind-branch updates, the deadline and the shape checks stay;
  its docstring and existing tests change to match). Tasks 8 and 9 wait
  with it too.
- Test: `tests/vergil_tooling/test_mechanized_pr.py`,
  `tests/vergil_tooling/test_pr_merge.py`,
  `tests/vergil_tooling/test_vrg_github_repo_config.py`

- [ ] **Step 1: Failing tests:** `test_sync_pr_arms_through_pr_path`
  (`pr_path.arm` called once with the PR URL),
  `test_sync_pr_refused_arm_fails_job` (`refused` → `MechanizedPRError`
  naming the reason), `test_sync_pr_never_merges_itself` (no merge call in
  the module; waits until GitHub merges);
  `test_wait_until_merged_never_calls_merge` (a ready PR with auto-merge on
  and one with auto-merge off: no `github.merge` call; the second waits
  until the deadline, then raises `MergeDeadlineError`).
- [ ] **Step 2–4: fail, implement, pass, validate, commit.**

### Task 8: Update-deps through the path (vergil-tooling)

Spec §3.2 rows 3–4, §5.4.

**Files:**

- Modify: `src/vergil_tooling/lib/update_deps/pr.py` (`merge_pr` becomes
  `arm_and_wait(ctx) -> None`: `pr_path.arm`, then
  `pr_merge.wait_until_merged` only on `armed`; `merged` returns at once; a
  `refused` result is recorded through `record_merge_failure` with the
  path's reason, without waiting. Task 19 adds the `held` case)
- Modify: `src/vergil_tooling/lib/update_deps/orchestrator.py`
  (`run_update` calls the renamed function where it called `pr.merge_pr`;
  `release/update_deps_stage.py` calls `run_update` and is unchanged here)
- `pr_merge.wait_and_merge` keeps one develop caller after this task:
  `release/merge.wait_and_merge`, for the back-merge, until Task 9 moves
  the back-merge onto the path. It then serves the merge into `main` only.
- Test: `tests/vergil_tooling/test_update_deps_pr.py`,
  `tests/vergil_tooling/test_release_update_deps_stage.py`

- [ ] **Step 1: Failing tests:** `test_deps_pr_armed_with_merge_method`
  (the path works out `MERGE` from the `dependency-update` label),
  `test_deps_pr_waits_and_never_merges`, `test_release_deps_stage_uses_path`,
  `test_deps_pr_refused_recorded_with_reason_no_wait`.
- [ ] **Step 2–4: fail, implement, pass, validate, commit.**

### Task 9: The back-merge through the path, and the guard test (vergil-tooling)

Spec §5.4 (the back-merge; `wait_and_merge` retired for `develop`; the
release PR into `main` the one direct merge).

**Files:**

- Modify: `src/vergil_tooling/lib/release/bump.py` (`back_merge_and_bump`
  arms its `release/post-X.Y.Z` PR with `pr_path.arm` and waits with
  `pr_merge.wait_until_merged` under an explicit deadline,
  `BACK_MERGE_DEADLINE_SECS` in `lib/release/bump.py`; any outcome but
  `armed` or `merged` raises `ReleaseError` naming the outcome and its
  detail, never waits)
- Modify: `src/vergil_tooling/lib/release/merge.py` (`wait_and_merge`
  asserts its base is `main`)
- Modify: `src/vergil_tooling/lib/pr_merge.py` (`wait_and_merge` and each
  remaining `github.merge` call assert a base of `main`)
- Create: `tests/vergil_tooling/test_one_pr_path_guard.py`
- Test: `tests/vergil_tooling/test_release_bump.py`,
  `tests/vergil_tooling/test_release_bump_resume.py`,
  `tests/vergil_tooling/test_release_merge.py`

- [ ] **Step 1: Failing tests:**
  - `test_back_merge_arms_through_path_with_merge_commit`.
  - `test_back_merge_resume_rearms_open_post_pr`.
  - `test_back_merge_refused_raises_naming_outcome` (no wait).
  - `test_back_merge_wait_uses_explicit_deadline`.
  - `test_release_wait_and_merge_refuses_develop_base`.
  - `test_no_module_outside_pr_path_arms_or_merges_develop`: an AST scan of
    the whole of `src/vergil_tooling/` for calls to `github.merge`, the
    string `enablePullRequestAutoMerge`, a `["pr", "merge"]` argument list
    and calls to `wait_and_merge`. The allowed sites are named, each with
    its reason:
    - `lib/github.py`: defines the `github.merge` primitive;
    - `lib/pr_path.py` and `lib/auto_merge.py`: the path, and code private
      to it;
    - `lib/release/merge.py`, `lib/pr_merge.py` and
      `lib/release/orchestrator.py`'s `merge_release`: the merge into
      `main` only, each behind a base-is-`main` assertion.

    Any other hit fails, naming the file and line. `bin/vrg_gh.py`'s
    deny-list strings are allowed by name.
  - `test_pr_merge_main_only_sites_assert_main_base`: each `main`-only site
    refuses a PR whose base is `develop`.
- [ ] **Step 2–4: fail, implement, pass, validate, commit.**

### Task 10: `vrg-finalize-pr` reduced to its primary job (vergil-tooling)

Spec §5, phase 1; §3.3. Only the auto-merge turn-off and the provenance and
gate re-checks are removed; every other stage (close-refs, the CD check,
the advisory sync, cleanup) stays.

This task is blocked by Task 15 and ships in a release of its own (Task
10a): the watch keeps judging each new head of an open PR until the
pr-watch skill pushes through the path and `vrg-git` refuses a plain push,
both installed.

**Files:**

- Modify: `src/vergil_tooling/lib/finalize_watch.py` (remove
  `_disable_auto_merge` and its callers, `recheck_gates` and the per-head
  provenance re-check. Task 20's sweeps re-create the
  `disablePullRequestAutoMerge` mutation in `lib/release_lock/sweeps.py`,
  which is then its only home)
- Modify: `src/vergil_tooling/bin/vrg_finalize_pr.py` (module docstring and
  the outcome table; `failed: provenance` and `failed: gates` outcomes go)
- Test: `tests/vergil_tooling/test_finalize_watch.py`,
  `tests/vergil_tooling/test_vrg_finalize_pr.py`

- [ ] **Step 1: Failing tests:** `test_watch_never_disables_auto_merge`
  (no `disablePullRequestAutoMerge` in any path of the watch, for a new
  head, a provenance violation and a gate failure),
  `test_watch_new_head_not_rechecked`,
  `test_watch_keeps_close_refs_cd_and_advisory_stages`.
- [ ] **Step 2: Fail; Step 3: implement, deleting the tests of the removed
  behavior; Step 4: pass, validate, commit.**

### Task 11: Release phase 1's tooling (deployment)

- Precondition: `vrg-release-record check` exits 0 for each of Tasks 4–9.
  Task 10 is not in that release (Task 10a ships it).
- Procedure: those checks, alone; nothing is installed (the release did it).
- Acceptance: every check passes; the result names the release version.

### Task 12: pr-watch pushes through the path (vergil-claude-plugin)

**Files:**

- Modify: `skills/pr-watch/SKILL.md` step 4, "Push" (~line 288): every fix
  push becomes `vrg-submit-pr --push`, with `--force-with-lease` after a
  rebase or a fold; a refused push is a stop for the human, with its reason
- `skills/issue-implement/SKILL.md` is not changed: its pushes (before
  report-ready, ~line 501, and in "Resolving conflicts with the base
  branch", ~line 637, while still implementing) are to a branch with no PR
  yet and stay `vrg-git push`; fixes after submit belong to pr-watch

- [ ] **Step 1:** Edit the skills; no `vrg-git push` to an open PR's branch
  remains (`grep -rn "vrg-git push" skills/` shows only pushes before a PR
  exists).
- [ ] **Step 2:** `vrg-container-run -- vrg-validate`; commit.

### Task 13: Release the plugin (deployment)

- Precondition: `vrg-release-record check` exits 0 for Task 12.
- Procedure: that check; nothing is installed (the release did it).
- Human-run steps: `/reload-plugins` (or a restart) in every running Claude
  Code session, so no session started before the release keeps the old
  pr-watch, which pushes plainly and would be refused once Task 15 is
  installed.
- Acceptance: the check passes and the human confirms the reload; the
  result names the release version.

### Task 14: `vrg-git` refuses a plain push to an open PR's branch (vergil-tooling)

Spec §5.4.

**Files:**

- Modify: `src/vergil_tooling/bin/vrg_git.py` (a refusal run on every
  `push`, alongside the frozen-push refusal)
- Test: `tests/vergil_tooling/test_vrg_git.py`

**Rules:**

- The refusal judges **every destination branch** the push's refspecs
  name, not only the current worktree's branch, and refuses when any of
  them is the branch of an open PR into `develop`. A refspec it cannot
  parse is refused, as `_pushes_only_branch_at_head` treats one.
- A **bare push** (no remote or refspec, such as issue-implement's
  `vrg-git push --force-with-lease`) is judged by the destination it
  resolves to: the current branch's push target (`@{push}`, falling back
  to its upstream). It is refused only when that cannot be resolved, or
  when it resolves to the branch of an open PR into `develop`.
- A push whose destination is under `refs/vergil/release-lock` (the lock,
  `refs/vergil/release-lock-history` and every
  `refs/vergil/release-lock-arming/*` ref) is **always refused**, a delete
  and a lease create included, with the same no-bypass and fail-closed
  rules. Only the tooling writes those refs, through `lib.git`.
- It has **no bypass**: no environment variable, flag or marker that
  `vrg-git` honours lets a push through. The path's own push (Task 6)
  goes through `lib.git` directly, outside the wrapper, as `vrg-submit-pr`
  already does.
- It **fails closed**: when it cannot read the state it judges by (the PR
  lookup, the refspecs), it refuses, naming the error. It never warns and
  lets the push through.

- [ ] **Step 1: Failing tests:** `test_push_to_open_develop_pr_branch_refused`
  (the message names `vrg-submit-pr --push`),
  `test_push_refspec_naming_other_open_pr_branch_refused` (from another
  worktree, `HEAD:<branch of an open develop PR>`),
  `test_unparseable_refspec_refused`,
  `test_push_of_branch_with_no_pr_allowed`,
  `test_push_to_branch_with_closed_pr_allowed`,
  `test_pr_lookup_failure_refuses` (fail closed, naming the error),
  `test_no_env_or_flag_bypass` (no environment variable or flag lets a
  refused push through),
  `test_path_push_does_not_use_wrapper` (`pr_path.push_to_open_pr` pushes
  through `lib.git`, never by running `vrg-git`),
  `test_bare_push_of_branch_with_no_pr_allowed`,
  `test_bare_push_to_open_pr_branch_refused`,
  `test_bare_push_unresolvable_destination_refused`,
  `test_lock_ref_delete_refused` (`origin :refs/vergil/release-lock`),
  `test_lock_ref_lease_create_refused`
  (`--force-with-lease=refs/vergil/release-lock:`) and
  `test_arming_ref_write_refused`.
- [ ] **Step 2–4: fail, implement, pass, validate, commit.**

### Task 14a: Every tooling push to an open PR's branch goes through the path (vergil-tooling)

Spec §5.4 (every push the tooling makes to the branch of an open PR into
`develop` goes through the path). Task 14 covers pushes made through
`vrg-git`; this task covers the tooling's own pushes, which go through
`lib.git` directly.

**Files:**

- Modify: `src/vergil_tooling/bin/vrg_reword.py` (`_maybe_push`: when the
  branch has an open PR into `develop`, push through
  `pr_path.push_to_open_pr` with the lease it pushes with today; a refusal
  is reported with the path's reason and leaves the remote branch as it
  was)
- Modify: `src/vergil_tooling/bin/vrg_pr_workflow.py` (`_push_branch`, the
  push report-ready makes: refuses, naming `vrg-submit-pr --push`, when the
  branch has an open PR into `develop`)
- Create: `tests/vergil_tooling/test_branch_push_guard.py`
- Test: `tests/vergil_tooling/test_vrg_reword.py`,
  `tests/vergil_tooling/test_vrg_pr_workflow.py`

**Rules:**

- Both checks look the PR up as Task 14's refusal does and **fail
  closed**: a lookup that fails refuses the push, naming the error.
- The guard test scans the whole of `src/vergil_tooling/` for `lib.git`
  push calls (`git.run("push", …)` and its helpers) and classifies each by
  its destination. A literal destination that is `refs/heads/*` or a bare
  branch name is a branch push. A literal tag or other non-branch ref is
  not one, and is not flagged. A destination it cannot determine
  statically (a refspec built at run time, such as
  `f"{commit}:{ref}"`) counts as a branch push. Every branch push must be
  at an allowed site. The allowed sites are named, each with its reason:
  - `lib/pr_path.py`: the path;
  - `lib/release/`: the release's own branches;
  - `lib/mechanized_pr.py` and `lib/update_deps/`: branches pushed before
    their PR is opened, then armed through the path;
  - `bin/vrg_submit_pr.py`: the branch pushed before its PR exists;
  - `bin/vrg_pr_workflow.py`'s `_push_branch`: before submit, behind its
    open-PR refusal;
  - `bin/vrg_reword.py`: behind its open-PR routing;
  - `lib/repo_init.py`: the bootstrap pushes of `develop`, `main` and
    `gh-pages` to a new repo, which has no PR;
  - `lib/promote.py`: tags;
  - `lib/rulings/draft_ref.py`: a ruling draft ref, never `refs/heads/*`;
  - `lib/pr_workflow/github_transport.py`: relay refs and the factored-out
    one-file-commit builder, never `refs/heads/*`.

  Task 17 adds `lib/release_lock/` (the lock, history and arming refs,
  never `refs/heads/*`). Any other hit fails, naming the file and line.

- [ ] **Step 1: Failing tests:**
  `test_reword_on_open_pr_branch_pushes_through_path`,
  `test_reword_refused_head_not_pushed`,
  `test_reword_on_branch_with_no_pr_pushes_as_today`,
  `test_report_ready_push_refused_on_open_pr_branch`,
  `test_open_pr_lookup_failure_refuses_push`,
  `test_no_branch_push_outside_allowed_sites`.
- [ ] **Step 2–4: fail, implement, pass, validate, commit.**

### Task 14b: `vrg-gh` refuses a server-side update of an open PR's branch (vergil-tooling)

Spec §5.1 (for the user agent the control is prevention, through
`vrg-gh`), §5.4 (every new head of an open PR into `develop` is made
through the path). Tasks 14 and 14a cover pushes; this task covers the
heads GitHub makes server-side on request.

**Files:**

- Modify: `src/vergil_tooling/bin/vrg_gh.py` (under every agent identity,
  `pr update-branch`, with or without `--rebase`, on a PR whose base is
  `develop` is refused, naming the path: bring the branch up to date
  locally and push it with `vrg-submit-pr --push`. The base is looked up as
  Task 14's refusal looks the PR up, and the lookup fails closed. A PR into
  any other base, and the human, are unchanged)
- Test: `tests/vergil_tooling/test_vrg_gh.py`,
  `tests/vergil_tooling/test_branch_push_guard.py`

**Rules:**

- Task 14a's guard test also classifies the server-side branch updates,
  `github.update_branch` and `github.update_branch_rebase`. The allowed
  sites are named, each with its reason:
  - `lib/github.py`: defines them;
  - `lib/pr_path.py`: the path;
  - `lib/pr_merge.py`'s `_BranchUpdater`: the behind-base updates of
    `wait_until_merged`, which waits only on PRs the tooling opened and
    armed through the path (mechanized, dependency-update and back-merge
    PRs).

  Any other call fails, naming the file and line.

- [ ] **Step 1: Failing tests:**
  `test_agent_update_branch_on_develop_pr_refused_names_path` (with and
  without `--rebase`),
  `test_agent_update_branch_on_main_pr_unchanged`,
  `test_human_update_branch_unchanged`,
  `test_update_branch_base_lookup_failure_refuses`,
  `test_no_server_side_branch_update_outside_allowed_sites`.
- [ ] **Step 2–4: fail, implement, pass, validate, commit.**

### Task 15: Release Tasks 14, 14a and 14b (deployment)

- Precondition: Task 13 closed (every running session reloaded);
  `vrg-release-record check` exits 0 for Tasks 14, 14a and 14b.
- Procedure: those checks, alone; nothing is installed (the release did it).
- Acceptance: every check passes; the result names the release version.

### Task 10a: Release Task 10 (deployment)

- Precondition: Task 15 closed; `vrg-release-record check` exits 0 for
  Task 10.
- Procedure: that check, alone; nothing is installed (the release did it).
- Acceptance: the check passes; the result names the release version.

### Task 16: Phase 1 exit (validation)

- Precondition: Tasks 10a, 11, 13 and 15 closed.
- Procedure:
  1. Confirm criteria 1–4 of the phase 1 exit criteria against
     vergil-tooling `origin/develop`: `test_one_pr_path_guard.py` and
     `test_branch_push_guard.py` pass in CI on the head, and `grep -rn
     "vrg-git push" skills/` in vergil-claude-plugin shows no push to an
     open PR's branch. Read the guard test's allowed sites against the
     head's `lib.git` push calls and confirm no other tooling push to a
     branch exists.
     The same guard test classifies every `github.update_branch` and
     `update_branch_rebase` call on the head (Task 14b).
  2. Live: one agent PR submitted with `vrg-submit-pr` merges by auto-merge;
     one pr-watch fix pushed with `vrg-submit-pr --push` merges; a plain
     `vrg-git push` to that PR's branch is refused, and so is `vrg-gh pr
     update-branch` on it, each naming the path.
  3. Live (human-attested, the human's identity): one standalone
     `vrg-update-deps` run and one scheduled `vrg-github-repo-config` sync
     PR each merge through auto-merge, with the method the path worked out
     (merge commit and squash), cited by PR.
- Acceptance: each step's evidence cited; `Outcome: SUCCESS`.

---

## Phase 2: the release lock

### Task 17: Lock refs (vergil-tooling)

Spec §5.2, §5.4 (arming refs), §5.10.

**Files:**

- Create: `src/vergil_tooling/lib/release_lock/__init__.py`,
  `model.py`, `refs.py`, `history.py`, `arming.py`
- Modify: `src/vergil_tooling/lib/pr_workflow/github_transport.py` (factor
  out the one-file-commit builder so both use it; the relay's own
  force-push stays as it is)
- Modify: `tests/vergil_tooling/test_branch_push_guard.py` (adds
  `lib/release_lock/` to the allowed sites, with its reason)
- Test: `tests/vergil_tooling/test_release_lock_refs.py`,
  `test_release_lock_model.py`, `test_release_lock_arming.py`

**Interfaces:**

- Produces, `model.py`: the timing constants (Global Constraints);

  ```python
  Health = Literal["running", "broken"]

  @dataclass(frozen=True)
  class LockRecord:
      holder_identity: str
      holder_host: str
      version: str
      worktree: str              # "" until preflight creates it
      tracking_issue: str        # "" until prepare creates it; "<owner>/<repo>#<n>"
      stage: str
      health: Health
      broken_stage: str          # "" unless health == "broken"
      started_at: str            # ISO 8601 UTC
      heartbeat_at: str
      token: str                 # random, written at take, adopt, retake and takeover

  def to_json(rec: LockRecord) -> str: ...
  def from_json(text: str) -> LockRecord: ...      # raises LockParseError
  ```

- Produces, `refs.py`:

  ```python
  @dataclass(frozen=True)
  class LockState:
      sha: str | None               # None when the ref is absent
      record: LockRecord | None     # None when absent or unreadable
      error: str                    # non-empty when present but unreadable

  def read_lock(repo: str) -> LockState: ...        # unreadable → sha set, record None
  def take_lock(repo: str, rec: LockRecord) -> str | None: ...      # create-only; new sha, or None if held
  def update_lock(repo: str, rec: LockRecord, *, expected: str) -> str | None: ...  # CAS; None on mismatch
  def delete_lock(repo: str, *, expected: str) -> bool: ...         # CAS
  ```

  `LockState.held` is a property: `sha is not None`.
- Produces, `history.py`: `append(repo: str, entry: HistoryEntry) -> None`
  (compare-and-swap, retried on a concurrent append), with
  `HistoryEntry(action: Literal["break", "reclaim", "reclaim-rearm",
  "takeover", "retake"], old: str, actor: str, at: str, reason: str,
  rearmed: tuple[str, ...])` (a `reclaim-rearm` entry's `reason` names a
  failed sweep's error, and is empty when the sweep succeeded).
- Produces, `arming.py`: `create(repo, pr: int) -> str | None`,
  `renew(repo, pr, *, expected: str) -> str | None`,
  `delete(repo, pr, *, expected: str) -> bool`,
  `list_arming(repo) -> dict[int, str]` (PR number → sha).
- Any transport failure other than a lease mismatch raises
  `release_lock.RefWriteError`; a lease mismatch is the `None`/`False`
  return.
- **A rejected write is reconciled before it is reported.** `lib.git`
  retries a `push` on a transient failure, so a write whose first attempt
  landed but whose response was lost comes back as a lease mismatch. Every
  write (`take_lock`, `update_lock`, `delete_lock`, `arming.create`,
  `arming.renew`, `arming.delete`, `history.append`) builds its commit
  before pushing and knows its sha. On a lease rejection it re-reads the
  ref: a ref at the sha it built is a success (take, create, renew,
  update, append), and an absent ref after a delete is a success. Only
  anything else is the mismatch return.

- [ ] **Step 1: Failing tests** (against a bare repo fixture served as
  `origin`):
  - `test_take_lock_create_only_second_take_returns_none`.
  - `test_update_lock_cas_mismatch_returns_none`.
  - `test_delete_lock_cas_mismatch_returns_false_and_keeps_ref`.
  - `test_unparseable_lock_reads_as_held` (`held` true, `record` None,
    `error` names the parse failure).
  - `test_lock_read_has_no_trusted_author_check` (a commit authored by an
    unlisted identity reads normally).
  - `test_history_append_concurrent_both_kept`.
  - `test_arming_create_only_and_renew_cas`.
  - `test_transport_failure_raises_not_returns_none`.
  - `test_applied_then_failed_push_reconciled_as_success`, for each write:
    a test transport applies the push and then reports a failure, and the
    retry's lease rejection → the write returns success.
  - `test_rejection_with_foreign_value_is_mismatch`.
  - `test_model_round_trip` and `test_model_rejects_unknown_health`.
- [ ] **Step 2–4: fail, implement, pass, validate, commit.**

### Task 18: Staleness, `vrg-release-lock status` and `vrg-repo-status` (vergil-tooling)

Spec §5.6 (stale; status), §5.6 (the open tracking issue of the version).

**Files:**

- Create: `src/vergil_tooling/lib/release_lock/stale.py`,
  `src/vergil_tooling/bin/vrg_release_lock.py` (the `status` subcommand;
  Task 22 adds `break`)
- Modify: `pyproject.toml` (the `vrg-release-lock` entry point),
  `src/vergil_tooling/bin/vrg_repo_status.py`
- Test: `tests/vergil_tooling/test_release_lock_stale.py`,
  `test_vrg_release_lock.py`, `test_vrg_repo_status.py`

**Interfaces:**

- Produces: `stale.judge(repo: str, state: LockState, *, now: datetime)
  -> Staleness`, `Staleness(stale: bool, live: bool, reason: str,
  tracking_issue: str)`. Rules, in order: absent → not stale; unreadable →
  not stale, reason `unreadable`; `running` with a heartbeat younger than
  `STALE_AFTER_SECS` → live, never stale; names a tracking issue → stale iff
  that issue is closed; names none → look up an open trusted release
  tracking issue of the lock's version (reusing
  `preflight._trusted_release_issues`); if one exists, it is the lock's
  issue and the lock is not stale; otherwise stale iff the heartbeat is
  older than `STALE_AFTER_SECS`. A failed issue read raises; it never means
  stale.
- Produces: `vrg-release-lock status [--json]`, any identity. Text: one
  line per field plus `stale: yes|no (<reason>)`, or `no release lock held`.
  JSON: the record's fields plus `held`, `stale`, `live`, `reason`,
  `heartbeat_age_secs`, `held_prs` (open, non-draft develop PRs the path
  accepts with auto-merge off). Exit 0 on a read, 1 on a failure.
- Produces: `vrg-repo-status` prints a `Release lock:` section with the same
  fields as the text form and the PRs it holds unarmed, beside everything
  it shows today.

- [ ] **Step 1: Failing tests:** `test_running_fresh_never_stale_even_with_closed_issue`,
  `test_broken_with_open_issue_not_stale`,
  `test_closed_issue_stale`,
  `test_no_issue_old_heartbeat_stale`,
  `test_no_issue_but_open_tracking_issue_of_version_not_stale`,
  `test_stale_heartbeat_open_issue_not_stale`,
  `test_issue_read_failure_raises`,
  `test_status_json_fields`, `test_status_no_lock`,
  `test_repo_status_shows_lock_section`.
- [ ] **Step 2–4: fail, implement, pass, validate, commit.**

### Task 19: The arming gate and the holder's pass (vergil-tooling)

Spec §5.4 (the arming gate, the holder's pass), §5.5 (submit and
scheduled jobs while held).

**Files:**

- Modify: `src/vergil_tooling/lib/pr_path.py` (`arm` gains the handshake
  and `holder_pass`)
- Modify: `src/vergil_tooling/bin/vrg_submit_pr.py` (reports `held for
  release <version>; the release re-arms it` and goes on to its watch)
- Modify: `src/vergil_tooling/lib/mechanized_pr.py` (`held` is success;
  the PR is left to the unlock sweep, not replaced. Its `_wait_until_merged`
  reads the lock on each poll: the PR open and unarmed while a lock is held
  ends the wait with `held`, which `open_sync_pr` treats as success, as for
  a `held` arm)
- Modify: `src/vergil_tooling/lib/update_deps/pr.py` (`arm_and_wait` on
  `held`: report it and return, with no wait and no failure record)
- Test: `tests/vergil_tooling/test_pr_path.py`,
  `test_vrg_submit_pr.py`, `test_mechanized_pr.py`, `test_update_deps_pr.py`

**Interfaces:**

- Changes: `pr_path.arm(pr_url: str, *, holder_pass: str | None = None)
  -> ArmResult`. `holder_pass` is the lock's token as the calling release
  holds it (`LockOwner.token`), not a ref sha: the heartbeat rewrites the
  lock every `HEARTBEAT_INTERVAL_SECS`, so a sha goes stale within a
  minute. When it equals the current record's `token`, `arm` skips the
  handshake. A re-take, adopt or takeover writes a new token, so a pass
  from a lost holder no longer matches.
- Every judgment `arm` makes (the PR read, accepts, the provenance check,
  the agent gates in their fetched clone, and the merge method) completes
  before `arming.create`. The handshake covers only the lock read and the
  enable or merge, so no fetch or gate run happens while the PR's arming
  ref exists, and a slow judgment can never outlast `ARMING_EXPIRY_SECS`.
- The handshake, inside `arm`: `arming.create` → `read_lock` → lock free:
  `arming.renew`, then enable (or merge) bounded by `ARM_CALL_BOUND_SECS`,
  retries included, then `arming.delete`; lock held by another holder:
  `arming.delete`, outcome `held`, detail `held for release <version>`;
  renew finds the ref gone: abort, outcome `refused`, detail `arming ref
  expired`; `create` returns `None` (another caller is arming): poll the
  PR's auto-merge state up to `ARM_CALL_BOUND_SECS`; armed or merged →
  `armed`/`merged`; still unarmed → `PRPathError`.
- Unreadable lock: outcome `held`, detail names the read error.

- [ ] **Step 1: Failing tests:**
  - `test_arm_lock_free_writes_then_deletes_arming_ref`.
  - `test_arm_lock_held_leaves_pr_unarmed_reports_held`.
  - `test_arm_racing_lock_never_arms_under_lock`: the lock is taken between
    `create` and `read_lock` → `held`, no enable sent.
  - `test_arm_holder_pass_matching_skips_handshake`.
  - `test_arm_holder_pass_survives_heartbeat_writes`: the heartbeat
    rewrites the lock between the caller taking its pass and `arm` reading
    the lock → the pass still matches.
  - `test_arm_holder_pass_after_retake_is_ordinary_call` (an old token →
    `held`).
  - `test_arm_and_wait_held_returns_without_waiting`: a standalone
    `vrg-update-deps` held by a release reports `held for release <v>; the
    unlock sweep arms it`, does not wait and records no merge failure.
  - `test_arm_create_collision_waits_for_other_caller` and
    `test_arm_create_collision_still_unarmed_raises`.
  - `test_arm_renew_finds_ref_gone_aborts`.
  - `test_arm_judges_before_arming_ref_created`: the provenance check, the
    gates and the method all run before `arming.create`; no gate work or
    fetch runs while the arming ref exists.
  - `test_arm_call_past_bound_stops_without_retry`.
  - `test_submit_reports_held_and_continues_to_watch`.
  - `test_mechanized_held_is_success`.
  - `test_sync_pr_disarmed_mid_wait_is_held_success`: the PR is armed, a
    release takes the lock and disarms it during the wait → the job ends
    `held` and succeeds, before the deadline.
- [ ] **Step 2–4: fail, implement, pass, validate, commit.**

### Task 20: The disarm and re-arm sweeps (vergil-tooling)

Spec §5.1 (only the disarm sweep turns auto-merge off; sweeps skip drafts),
§5.3 steps 1.3–1.4 and 2.2, §5.4 (expiry; the second sweep).

**Files:**

- Create: `src/vergil_tooling/lib/release_lock/sweeps.py`
- Test: `tests/vergil_tooling/test_release_lock_sweeps.py`,
  `tests/vergil_tooling/test_one_pr_path_guard.py`

**Interfaces:**

- Produces:

  ```python
  def wait_for_arming_refs(repo: str, *, clock: Callable[[], float] = time.monotonic) -> list[int]: ...
      # waits until every arming ref is gone; deletes (CAS) a value seen unchanged
      # for ARMING_EXPIRY_SECS, measured from this call's own first sighting of that
      # value; returns the PRs whose refs it deleted; past ARMING_WAIT_BOUND_SECS
      # raises SweepError naming the refs
  def disarm_all(repo: str) -> list[str]: ...
      # turns auto-merge off on every open PR into develop (drafts included: they
      # cannot be armed, so there is nothing to turn off) and confirms each is off
  def quiesce(repo: str) -> QuiesceResult: ...
      # wait_for_arming_refs → disarm_all → if any ref was deleted, disarm_all again →
      # list the arming refs and every open PR's auto-merge state once more and
      # disarm any found armed
  def rearm_all(repo: str, *, holder_pass: str | None = None) -> RearmResult: ...
      # offers every open, non-draft PR into develop with auto-merge off to
      # pr_path.arm; idempotent
  ```

  `RearmResult(armed: list[str], merged: list[str], held: list[str],
  refused: list[tuple[str, str]])`. Any failed disarm or GitHub call raises
  `SweepError`; a refused or held arm is reported, never raised. A
  create-collision `PRPathError` (another caller, such as an agent's watch
  re-arming its own PR the moment the lock is gone, holds the PR's arming
  ref) is never raised either: the sweep reads the PR's auto-merge state
  and counts it as armed or merged, or reports it as refused with the
  collision as its reason.

- [ ] **Step 1: Failing tests:**
  `test_wait_deletes_only_value_unchanged_for_expiry`,
  `test_wait_renewal_restarts_expiry_clock`,
  `test_wait_past_bound_raises_naming_refs`,
  `test_quiesce_second_disarm_after_expired_ref_deleted`,
  `test_quiesce_final_check_disarms_late_arm`,
  `test_disarm_failure_raises`,
  `test_rearm_skips_drafts`, `test_rearm_idempotent`,
  `test_rearm_reports_refused_outsider_pr`,
  `test_rearm_clean_status_pr_merges`,
  `test_rearm_reports_held_pr`,
  `test_rearm_collision_with_watch_counted_not_raised`,
  `test_only_disarm_sweep_turns_auto_merge_off` (in
  `test_one_pr_path_guard.py`: the Task 9 scan extended to the string
  `disablePullRequestAutoMerge`, allowed only in
  `lib/release_lock/sweeps.py`; any other hit fails, naming the file and
  line).
- [ ] **Step 2–4: fail, implement, pass, validate, commit.**

### Task 21: The lock owner (vergil-tooling)

Spec §5.2 (the background heartbeat; all writes through one owner; a CAS
failure against the holder's own write retried), §5.6 (a broken or
reclaimed holder stops).

**Files:**

- Create: `src/vergil_tooling/lib/release_lock/holder.py`
- Test: `tests/vergil_tooling/test_release_lock_holder.py`

**Interfaces:**

- Produces:

  ```python
  class LockLost(ReleaseError): ...     # the lock was broken, reclaimed or taken over

  class LockOwner:
      @classmethod
      def take(cls, repo: str, rec: LockRecord) -> "LockOwner | None": ...   # None: held
      @classmethod
      def adopt(cls, repo: str, state: LockState) -> "LockOwner": ...
      @classmethod
      def takeover(cls, repo: str, state: LockState, rec: LockRecord) -> "LockOwner": ...
          # supersede's compare-and-swap takeover (Task 25)
      @property
      def sha(self) -> str: ...           # the sha of the owner's last write
      @property
      def token(self) -> str: ...         # the holder's pass for pr_path.arm
      def update(self, **fields: str) -> None: ...   # stage, health, broken_stage, tracking_issue, worktree
      def start_heartbeat(self) -> None: ...
      def stop_heartbeat(self) -> None: ...
      def release(self) -> None: ...      # stop_heartbeat, then delete_lock(expected=sha)
  ```

  `take`, `adopt` and `takeover` each start the heartbeat before they
  return an owner, so every path that creates one (a fresh take, a
  resume's adopt or re-take, a supersede's takeover or fresh take) has a
  live heartbeat and no caller can forget it; `start_heartbeat` is called
  only by them.

  One lock serialises every write. A CAS mismatch is re-read: if the ref
  is at a sha this owner built for one of its own writes (the mismatch
  came from its own heartbeat write racing, or from a write that landed
  and was retried, Task 17), retry against it; if it is absent or at any
  other sha, raise `LockLost` on the next `update` (the heartbeat thread
  records the loss and stops; it never re-takes). Own writes are told by
  the built sha, never by matching record fields: an adopting owner keeps
  the holder, version and start time, so field matching would read
  another process's write as its own. `adopt` writes a new `token`, so an
  earlier owner of the same release sees a foreign record at its next
  write and stops.

  On a loss, the owner reads `refs/vergil/release-lock-history`. A
  `break`, `reclaim` or `takeover` entry written after its last write names
  the cause in `LockLost`. With no such entry, the lock was removed or
  rewritten outside the tooling. `LockLost` then says so, and the release
  records it on its tracking issue when it has one, as a failure to
  analyse.

- [ ] **Step 1: Failing tests:** `test_take_adopt_takeover_start_heartbeat`,
  `test_heartbeat_refreshes_during_blocking_wait`,
  `test_writes_serialised_no_lost_update`,
  `test_own_write_cas_failure_retried`,
  `test_same_fields_other_writer_raises_lock_lost` (a record with this
  owner's holder, version and start time but a sha it did not build →
  `LockLost`),
  `test_adopt_writes_new_token`,
  `test_broken_lock_raises_lock_lost_on_next_update`,
  `test_heartbeat_stops_on_loss_and_never_retakes`,
  `test_release_stops_heartbeat_before_delete`,
  `test_loss_with_history_entry_names_cause`,
  `test_loss_without_history_entry_reported_as_outside_change`.
- [ ] **Step 2–4: fail, implement, pass, validate, commit.**

### Task 22: Reclaim and `vrg-release-lock break` (vergil-tooling)

Spec §5.6.

**Files:**

- Create: `src/vergil_tooling/lib/release_lock/reclaim.py`
- Modify: `src/vergil_tooling/bin/vrg_release_lock.py` (`break`)
- Test: `tests/vergil_tooling/test_release_lock_reclaim.py`,
  `test_vrg_release_lock.py`

**Interfaces:**

- Produces: `reclaim.reclaim_if_stale(repo: str, *, actor: str) ->
  ReclaimResult | None`: judges with `stale.judge`; not stale → `None`;
  stale → `delete_lock(expected=state.sha)`; a lost race → `None`; won →
  `history.append(action="reclaim")` and a comment on the tracking issue
  when the lock names one, both before the sweep, as `break_lock` records
  before it acts; then `rearm_all`; then
  `history.append(action="reclaim-rearm", rearmed=…)`. When `rearm_all`
  raises `SweepError`, the second entry lists the PRs armed before the
  failure and names the failure, and the error then propagates. So a
  failed sweep never leaves a reclaim with no history entry, and a holder
  that loses its lock (Task 21) finds the `reclaim` entry.
- Produces: `reclaim.break_lock(repo: str, *, actor: str, reason: str) ->
  ReclaimResult`: records the history entry and tracking-issue comment
  first, then deletes (CAS) and runs `rearm_all`. A live holder's
  heartbeat can rewrite the lock between the read and the delete. On a CAS
  mismatch `break_lock` re-reads the lock and retries the delete against
  the new sha, up to three attempts. If it still loses, it appends a
  history entry and a tracking-issue comment saying the break did not
  land, then fails with an error naming the race. It never runs
  `rearm_all` with the lock in place.
- Produces: `vrg-release-lock break --reason "<why>"`, refused under every
  agent identity and agent signal (the same check `bin/vrg_release.py`
  uses); `--reason` required and non-empty.

- [ ] **Step 1: Failing tests:** `test_reclaim_not_stale_does_nothing`,
  `test_reclaim_stale_deletes_rearms_records`,
  `test_reclaim_lost_race_returns_none`,
  `test_reclaim_refuses_unparseable_lock`,
  `test_reclaim_broken_open_issue_refused`,
  `test_reclaim_records_before_rearm`,
  `test_reclaim_sweep_failure_still_recorded` (`rearm_all` raises
  `SweepError` after arming one PR: the `reclaim` entry and the comment are
  written, the `reclaim-rearm` entry lists that PR and the failure, and the
  error propagates),
  `test_break_refused_for_agent_identity`,
  `test_break_refused_with_agent_signal`,
  `test_break_requires_reason`,
  `test_break_records_before_delete_then_rearms`,
  `test_break_retries_cas_after_heartbeat_write`,
  `test_break_still_losing_records_failure_and_raises`,
  `test_break_clears_unparseable_lock` (the raw contents go into the
  history entry's `old`; no tracking-issue comment is attempted, since an
  unparseable lock names no issue; the CAS delete runs against the read
  sha; then `rearm_all` runs).
- [ ] **Step 2–4: fail, implement, pass, validate, commit.**

### Task 23: Pre-check, lock, quiesce and cut (vergil-tooling)

Spec §5.3 step 1, §5.2 (the worktree, the tracking issue, health), §5.6
(a new release reclaims a stale lock).

**Files:**

- Modify: `src/vergil_tooling/lib/release/preflight.py` (`preflight`:
  the pre-check, lock and quiesce before `_release_contents`)
- Modify: `src/vergil_tooling/lib/release/context.py` (`ReleaseContext`
  gains `lock: LockOwner | None`)
- Modify: `src/vergil_tooling/lib/release/tracking.py`
  (`create_tracking_issue` calls `ctx.lock.update(tracking_issue=…)`
  immediately after creating the issue)
- Modify: `src/vergil_tooling/lib/release/orchestrator.py` (before each
  stage `ctx.lock.update(stage=…)`; at the first recorded failure, deferred
  ones included, `update(health="broken", broken_stage=…)`; the heartbeat
  starts with the owner, as Task 21 says, and stops at `unlock`)
- Test: `tests/vergil_tooling/test_release_preflight.py`,
  `test_release_orchestrator.py`, `test_release_prepare.py`

**Interfaces:**

- Consumes: `LockOwner`, `sweeps.quiesce`, `sweeps.rearm_all`,
  `reclaim.reclaim_if_stale`, `pending_deps_prs`, `_check_pending_deps`,
  `check_develop_cd`.
- Order in `preflight` (§5.3 step 1): `_check_no_open_release`, with its
  supersede exemption, first, as today (refusal: exit with nothing locked
  and nothing disarmed); sync `develop` under the checkout lock and run the
  pending-deps and develop CD gates as pre-checks (refusal: exit with
  nothing locked), record the judged head;
  `reclaim_if_stale`; `LockOwner.take` (held → refuse naming holder,
  version and tracking issue); `quiesce`; sync again; always re-run the
  pending-deps gate; if the head moved, re-run the head-judging gates on the
  new head; create the worktree and `update(worktree=…)`; then
  `_release_contents` records `cut`.
- The early-exit unlock path: every exit after the lock is taken and before
  the tracking issue exists (a refusal or an exception) runs
  `ctx.lock.release()` and then, if `disarm_all` has started,
  `rearm_all(holder_pass=None)`; a failure in it is reported with both
  errors, never swallowed. The window spans two stages (`preflight` takes
  the lock; `prepare` creates the tracking issue), so the guard lives in
  the orchestrator, around the stage loop: armed when the lock is taken and
  disarmed once `tracking_issue` is written into the lock. A `finally`
  inside `preflight` alone does not cover it.

- [ ] **Step 1: Failing tests:**
  - `test_precheck_refusal_locks_nothing`.
  - `test_second_release_refused_before_disarm`.
  - `test_stale_lock_reclaimed_before_take`.
  - `test_quiesce_runs_before_cut`.
  - `test_pending_deps_gate_always_rerun_after_disarm`.
  - `test_merge_between_gates_and_disarm_rejudges_new_head`.
  - `test_unmoved_head_cut_without_rerunning_head_gates`.
  - `test_refusal_after_lock_runs_unlock_path_and_rearms`.
  - `test_exception_before_tracking_issue_runs_unlock_path`.
  - `test_create_tracking_issue_failure_runs_unlock_path`:
    `create_tracking_issue` raises in `prepare` → the lock is released and
    the disarmed PRs re-armed.
  - `test_unlock_guard_disarmed_once_tracking_issue_recorded`: a failure
    after the tracking issue is in the lock does not run the early-exit
    path.
  - `test_tracking_issue_written_into_lock_immediately`.
  - `test_stage_and_health_written_per_stage`.
  - `test_deferred_failure_marks_broken_when_recorded`.
  - `test_one_release_check_kept_as_second_guard`.
  - `test_open_tracking_issue_refused_before_take`: an open release
    tracking issue with no lock held → refused, no lock taken, no PR
    disarmed.
- [ ] **Step 2–4: fail, implement, pass, validate, commit.**

### Task 24: Unlock, rearm, stray merges and the abandon step (vergil-tooling)

Spec §5.3 step 2, §5.4 (the stray-merge checks), §5.8 (the abandon step's
removals are sanctioned and logged).

**Files:**

- Modify: `src/vergil_tooling/lib/release/orchestrator.py` (stages
  `unlock` and `rearm` after `release-records`, before `close-tracking`; the
  stray-merge check before `merge-release` and before `unlock`)
- Modify: `src/vergil_tooling/lib/release/handoff.py` (`_NEEDS_ALL`
  gains `unlock` and `rearm`)
- Modify: `src/vergil_tooling/lib/release/bump.py`,
  `update_deps_stage.py` (pass `holder_pass=ctx.lock.token` to the path;
  `update_deps_stage.py` passes it to `run_update`)
- Modify: `src/vergil_tooling/lib/update_deps/orchestrator.py`
  (`run_update(..., holder_pass: str | None = None)`, passed on to
  `arm_and_wait`), `src/vergil_tooling/lib/update_deps/pr.py`
  (`arm_and_wait(ctx, *, holder_pass: str | None = None)`, passed to
  `pr_path.arm`). Standalone `vrg-update-deps` passes none.
- Create: `src/vergil_tooling/lib/release/abandon.py`
- Create: `src/vergil_tooling/lib/release/stray.py`
- Test: `tests/vergil_tooling/test_release_orchestrator.py`,
  `test_release_handoff.py`, `test_release_abandon.py` (new),
  `test_release_stray.py` (new), `test_update_deps_pr.py`
  (`test_run_update_passes_holder_pass_to_path`)

**Interfaces:**

- Produces: `stray.stray_merges(ctx: ReleaseContext) -> list[str]`: PRs
  merged into `develop` after `cut` other than the holder's back-merge and
  dependency-update PRs (first-parent walk of `cut..origin/develop`).
- Produces: `abandon.abandon_release(ctx: ReleaseContext, *, reason: str)
  -> None`: closes the release PR into `main`, removes `release/X.Y.Z`
  (branch and worktree, logged with `worktrees.log_removal`), closes the
  tracking issue with an `abandoned` comment naming `reason`, then the full
  unlock path.
- Stage `unlock`: `ctx.lock.release()`; on a resume, where there is no
  owner, as Task 25 says. Stage `rearm`: `rearm_all()`; a refused or held
  PR is listed on the tracking issue, not a failure; a `SweepError` is.
  Neither stage reads the lock after `unlock`.

- [ ] **Step 1: Failing tests:**
  `test_unlock_and_rearm_run_after_records_before_close`,
  `test_unlock_held_back_by_earlier_failure`,
  `test_rearm_failure_keeps_tracking_issue_open`,
  `test_holder_pass_lets_back_merge_and_deps_arm_under_lock`,
  `test_standalone_update_deps_held_under_lock`,
  `test_stray_merge_before_merge_release_abandons`
  (the PR is named; the release PR, branch, worktree and tracking issue are
  closed or removed; the lock is gone; PRs are re-armed),
  `test_stray_merge_before_unlock_reported_and_continues`,
  `test_abandon_removal_logged`.
- [ ] **Step 2–4: fail, implement, pass, validate, commit.**

### Task 25: `--resume` and `--supersede` under the lock (vergil-tooling)

Spec §5.3 (resume, re-take, supersede takeover), §5.6 (a lost holder
stops; the human resumes or supersedes).

**Files:**

- Modify: `src/vergil_tooling/lib/release/resume.py`,
  `src/vergil_tooling/lib/release/supersede.py`,
  `src/vergil_tooling/lib/release/preflight.py` (`_resume_context`)
- Test: `tests/vergil_tooling/test_release_resume.py`,
  `test_release_supersede.py`

**Interfaces:**

- Resume before `unlock`: lock names this identity and tracking issue and
  is `running` with a heartbeat younger than `STALE_AFTER_SECS` → refuse,
  naming its host and heartbeat age (another run of this release may be
  alive; the human waits for it to stop or go stale, or breaks the lock);
  lock names this identity and tracking issue and is `broken` or
  heartbeat-stale → `LockOwner.adopt` (host ignored, a new token), health
  back to `running`; lock absent →
  `LockOwner.take`, `history.append(action="retake")`, `quiesce`; then, at a
  stage before `merge-release`, `stray_merges` after the disarm, and if any,
  `abandon_release` and tell the human to run a fresh release; lock held by
  another release → refuse naming it.
- Resume at `unlock` (the stage itself unfinished): read the lock. Absent →
  the stage is done. Names this identity and tracking issue →
  `delete_lock(expected=<the sha just read>)`. Anything else → refuse,
  naming the holder. No owner is taken or adopted. Resume at `rearm` or
  later takes, adopts and reads no lock.
- Supersede: lock held by the superseded release and `broken` or
  heartbeat-stale → `LockOwner.takeover`, a compare-and-swap takeover with
  `tracking_issue=""` and the new holder, `history.append(action="takeover")`,
  comments on both tracking issues; the new tracking issue is written into
  the lock before the old one is closed; `running` and fresh → refuse naming
  it; no lock → `take` plus `quiesce`.

- [ ] **Step 1: Failing tests:** `test_resume_adopts_own_lock_on_other_host`
  (a stale heartbeat),
  `test_resume_refuses_own_live_lock` (running, fresh heartbeat → refused,
  naming host and heartbeat age; nothing written),
  `test_resume_at_unlock_deletes_own_remaining_lock`,
  `test_resume_at_unlock_absent_lock_done`,
  `test_resume_at_unlock_refuses_other_holder`,
  `test_resume_retakes_absent_lock_quiesces_and_records`,
  `test_resume_before_merge_release_stray_check_after_disarm_abandons`,
  `test_resume_refuses_lock_of_other_release`,
  `test_resume_at_rearm_takes_no_lock`,
  `test_supersede_takes_over_broken_lock_without_rearm`,
  `test_supersede_refuses_running_fresh_lock`,
  `test_supersede_lock_never_names_closed_issue`,
  `test_supersede_with_no_lock_takes_fresh_and_quiesces`,
  `test_resume_adopt_starts_heartbeat` (and the same for a re-take and a
  supersede takeover: the lock's heartbeat keeps advancing through a long
  stage of the resumed or superseding release),
  `test_lost_holder_stops_with_clear_error`.
- [ ] **Step 2–4: fail, implement, pass, validate, commit.**

### Task 26: The merge watch under the lock (vergil-tooling)

Spec §5.5, §5.7 layers 2–3, §5.4 (`vrg-pr-await`'s contract change).

**Files:**

- Modify: `src/vergil_tooling/lib/finalize_watch.py`,
  `src/vergil_tooling/lib/pr_await.py`,
  `src/vergil_tooling/bin/vrg_finalize_pr.py`,
  `src/vergil_tooling/bin/vrg_pr_await.py` (docstring: the watch's own
  re-arm through the path is now allowed),
  `src/vergil_tooling/bin/vrg_submit_pr.py` (`_FINALIZE_OUTCOMES` gains 6;
  `_submit_exit` returns `EXIT_NOT_ALL_MERGED` over a 6 when any PR failed
  to submit, since `max` alone would keep 6)
- Test: `tests/vergil_tooling/test_finalize_watch.py`,
  `test_pr_await.py`, `test_vrg_finalize_pr.py`, `test_vrg_pr_await.py`,
  `test_vrg_submit_pr.py`

**Interfaces:**

- Produces: outcome `held by release` and the constant
  `EXIT_HELD_BY_RELEASE = 6`, shared from `lib/finalize_watch.py` and
  documented in each command's `--help`. Neither `vrg-finalize-pr` (0, 1,
  3, 4, 5, 130) nor `vrg-pr-await` (0, 1, 2) uses 6 today. In a
  finalize batch, `EXIT_NOT_ALL_MERGED` (3) wins when any PR failed or
  ended for another reason; 6 applies only when every PR not merged is
  held by release.
- Per poll, before judging auto-merge off: `read_lock`. Held and live →
  report `held by release <version> (stage <stage>, <health>)`, keep
  polling at the normal pace. Held and broken or heartbeat-stale → report
  the broken release, poll every `BROKEN_WATCH_POLL_SECS`, and call
  `reclaim_if_stale`. Present but unreadable → report `held by an
  unreadable release lock (<read error>)`, poll every
  `BROKEN_WATCH_POLL_SECS`, never reclaim (only `break` clears it). Not held and the PR open, unarmed → `pr_path.arm`:
  `armed` or `merged` goes on as today; `held` is reported as held;
  `refused` ends the watch with the outcome `failed: refused (<reason>)`,
  naming the path's reason, with no further re-arm or poll.
  Deadline (`VRG_FINALIZE_DEADLINE`) passes while held → `held by release`.
- Retires the outcome `failed: auto-merge off`: an open, unarmed PR is
  either held (reported as held) or re-armed through the path (armed,
  merged or `failed: refused`), so the watch never ends on auto-merge off.
  It leaves the outcome table and `--help`.
- `vrg-pr-await` follows the same rule. Its `auto_merge_off` reason
  (`lib/pr_await.py`, exit 1) is retired: an open PR unarmed under a held
  lock ends with `EXIT_HELD_BY_RELEASE` (6) and the `held by release`
  outcome, never exit 1; one unarmed with no lock is re-armed through the
  path, and a refused re-arm ends with exit 1 and the reason `refused`,
  naming the path's reason. Its `--help` and module docstring list exit 6.

- [ ] **Step 1: Failing tests:**
  `test_held_pr_never_reported_auto_merge_off`,
  `test_watch_reports_release_version_stage_health`,
  `test_broken_release_slows_poll`,
  `test_unreadable_lock_reported_slow_poll_no_reclaim`,
  `test_watch_reclaims_stale_lock`,
  `test_watch_does_not_reclaim_broken_with_open_issue`,
  `test_watch_rearms_own_pr_when_unlocked`,
  `test_watch_refused_rearm_ends_failed_refused`,
  `test_deadline_while_held_exits_held`,
  `test_pr_await_rearm_through_path`,
  `test_pr_await_held_exits_6_never_auto_merge_off`,
  `test_pr_await_refused_rearm_exits_1_reason_refused`,
  `test_pr_await_auto_merge_off_reason_retired`,
  `test_exit_held_by_release_is_6_in_both_commands`,
  `test_finalize_batch_failed_and_held_exits_not_all_merged`,
  `test_submit_failed_and_held_exits_not_all_merged`,
  `test_submit_all_held_exits_held_by_release`.
- [ ] **Step 2–4: fail, implement, pass, validate, commit.**

### Task 27: Cleanup safety on the lock (vergil-tooling)

Spec §5.8.

**Files:**

- Modify: `src/vergil_tooling/lib/worktrees.py` (`release_protection`
  adds the lock to Task 2's key: it is active while any lock is held,
  while the lock cannot be read, or while an open trusted release tracking
  issue exists. It protects the worktree the lock names and every
  `release/*` worktree. Keeping the tracking-issue key protects a broken
  release's worktree after a `break`, until its tracking issue closes)
- Test: `tests/vergil_tooling/test_worktrees.py`,
  `test_vrg_finalize_pr.py`

- [ ] **Step 1: Failing tests:** `test_cleanup_skips_worktree_lock_names`,
  `test_cleanup_skips_release_worktrees_while_lock_held`,
  `test_cleanup_unreadable_lock_protects`,
  `test_cleanup_removes_release_worktree_with_no_lock_and_no_open_issue`,
  `test_cleanup_skips_release_worktree_after_break_while_issue_open`,
  `test_release_own_teardown_not_blocked`.
- [ ] **Step 2–4: fail, implement, pass, validate, commit.**

### Task 28: The backstop audit (vergil-tooling)

Spec §5.9.

**Files:**

- Modify: `src/vergil_tooling/lib/agent_audit.py`,
  `src/vergil_tooling/bin/vrg_agent_audit.py`
- Test: `tests/vergil_tooling/test_agent_audit.py`

- [ ] **Step 1: Failing tests:**
  `test_audit_flags_accepted_pr_unarmed_with_no_lock`,
  `test_audit_quiet_on_unarmed_pr_while_lock_held`,
  `test_audit_flags_draft_pr_into_develop`,
  `test_audit_flags_stale_lock`,
  `test_audit_flags_unreadable_lock` (a lock present but unreadable or
  unparseable is its own `unreadable-lock` finding, naming the read error;
  the audit never deletes it),
  `test_audit_reports_outsider_prs_on_own_line_not_breach`,
  `test_audit_never_arms` (no mutation issued),
  `test_audit_agent_reclaimed_human_pr_not_breach` (a human's PR re-armed
  by an agent reclaim and armed again at the next release is neither a gate
  finding nor an invariant breach).
- [ ] **Step 2–4: fail, implement, pass, validate, commit.**

### Task 29: Release phase 2's tooling (deployment)

- Precondition: `vrg-release-record check` exits 0 for each of Tasks
  17–28. That release is itself cut by the previous installed version, so
  it is the last release without a lock.
- Procedure: those checks, alone; nothing is installed (the release did it).
- Acceptance: every check passes; the result names the release version.
  The released lock's behavior is validated by Task 32.

### Task 30: Skills re-run the watch on `held by release` (vergil-claude-plugin)

Spec §5.5 (the only skill rule), §5.7 layer 3.

**Files:**

- Modify: `skills/issue-implement/SKILL.md` (submit and watch),
  `skills/pr-watch/SKILL.md`

- [ ] **Step 1:** Add the one rule: on the watch's `held by release` exit
  (`EXIT_HELD_BY_RELEASE`, 6), report the release it names and re-run the
  same watch command; never turn auto-merge on by hand, never treat it as a
  failure.
- [ ] **Step 1a:** Bring pr-watch's outcomes in line with Tasks 10 and
  26. In its reasons table, add a `failed: refused (<reason>)` row: stop
  for the human, naming the path's reason. Remove the `failed: gates`,
  `failed: provenance` and `failed: auto-merge off` rows, which the watch
  no longer produces, and the "Auto-merge off or a provenance violation —
  stop" section with them. In both `vrg-pr-await` exit tables (the main
  wait and the post-push wait), add exit 6: report the release it names
  and re-run the same wait, never a tool error. In the Cannot-merge table,
  replace the `auto_merge_off` row, whose link pointed at the removed
  section, with a `refused` row: stop for the human, naming the path's
  reason. Correct
  step 5, which says finalize re-runs the merge-review gate on each head:
  the path judges each pushed head (`vrg-submit-pr --push`), and the watch
  only waits.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate`; commit.

### Task 31: Release the plugin (deployment)

- Precondition: `vrg-release-record check` exits 0 for Task 30.
- Procedure: that check; nothing is installed (the release did it).
- Human-run steps: `/reload-plugins` (or a restart) in every running Claude
  Code session, so the skills' `held by release` rule is live in each.
- Acceptance: the check passes and the human confirms the reload; the
  result names the release version.

### Task 32: A live release under the lock (validation)

- Preconditions: Tasks 29 and 31 closed. Human-attested: the human runs the
  next vergil-tooling `vrg-release` with the installed Task 29 version while
  at least one agent PR into `develop` is in flight (CI running), and a
  second agent PR is submitted during the release.
- Procedure (the agent observes and records):
  1. `vrg-release-lock status --json` during the release shows the holder,
     version, tracking issue and a fresh heartbeat; `vrg-repo-status` shows
     the lock and the held PRs.
  2. The in-flight PR's auto-merge is off after the quiesce; the second
     PR's submit reported `held for release <version>`; neither merged
     between the cut and `unlock` (first-parent log of `develop`).
  3. The back-merge merged with a merge commit during the release.
  4. After `rearm`, both PRs are armed and merge; no lock remains; the
     release worktree was never removed before `teardown-worktree` (the
     `removed worktree …` lines in the run logs of the release and of every
     `vrg-finalize-pr` run during it).
  5. The agents' watches reported the release while held and ended
     merged, or with `held by release` and were re-run.
- Acceptance: each step's evidence cited; `Outcome: SUCCESS`.

### Task 33: Fixture runs

Filed by `fixture-run` as above, one trio per fixture, each blocked by Task
29.

### Documentation review and retrospective

- **Documentation review** (`vergil-tooling`, `Plan task: doc-review`): sweep
  the vergil-tooling site docs (`docs/site/`) for the release guide (the
  lock, `--resume`, `--supersede`, `vrg-release-lock status` and `break`,
  stale locks), the PR workflow guide (the one PR path, `--push`, `held for
  release`, the watch's exit), `vrg-repo-status` and the agent audit's
  findings; spawn per-repo doc tasks for vergil-claude-plugin and the `docs`
  repo where they need changes, each under the epic.
- **Retrospective** (`.github`, `--kind retrospective`,
  `Plan task: retrospective`): `epic-retrospective`, once every other task is
  closed.

## Evolution during execution

### 2026-11-25 to 2026-11-26: Tasks 2, 5, 7 and 8, and a flaky-test follow-up

**What changed:**

- **Task 2** (vergil-project/vergil-tooling#5246, PR
  vergil-project/vergil-tooling#5284): the removal log is written by a new
  leaf module, `src/vergil_tooling/lib/worktree_log.py`, which
  `worktrees.log_removal` calls. The PR names the incident,
  vergil-project/vergil-tooling#5187, on an `Incident: …` line in its
  notes instead of the `Ref …` line the task asks for.
- **Task 5** (vergil-project/vergil-tooling#5249, PR
  vergil-project/vergil-tooling#5288): `pr_path.arm` takes an optional
  `head=` argument that the plan's interface does not name. Submit keeps
  its own pre-push gate step and provenance step before it arms, so both
  checks run twice: once in submit and again in `arm`, at the PR's head.
  `mechanized_pr` still called `auto_merge._enable` directly until Task 7.
- **Tasks 7 and 8** (vergil-project/vergil-tooling#5251, PR
  vergil-project/vergil-tooling#5292; vergil-project/vergil-tooling#5252,
  PR vergil-project/vergil-tooling#5290) ran in parallel. Task 8 merged
  first, with a `wait_until_merged(…, strategy="merge")` call, and Task 7
  removes that argument. Task 7's run rebased onto Task 8 and dropped the
  argument from update-deps' wait before its PR merged.
- **A follow-up outside the epic:** five tests in
  `tests/vergil_tooling/test_github.py` fail intermittently under xdist.
  On the human's ruling it was filed as vergil-project/vergil-tooling#5299,
  under vergil-tooling's ad-hoc epic, not this one.

**Why:**

- Task 2: the leaf module keeps `managed_worktree` out of `worktrees`'
  import graph, so `test_no_deferred_vergil_tooling_imports`, which
  forbids a deferred vergil-tooling import in any module the release's
  last stages reach, still holds. The `Incident:` line is there because
  the PR tooling links only the task, and report-ready refuses an
  issue-linkage keyword in its notes.
- Task 5: the `head=` argument keeps submit's pin to the reported head; a
  PR whose current head differs is refused.
- Tasks 7 and 8: whichever of the two landed second had to drop the
  argument, as Task 8's PR notes said.
- The follow-up: the five tests failed the first CI runs of several of
  this epic's PRs and passed on a rerun. Both Task 2's and Task 5's runs
  proposed it, and the one issue covers both.

### 2026-11-27: Tasks 10 and 14, added tasks F1 and F2, Task 16's scope changes

**What changed:**

- **Task 10** (vergil-project/vergil-tooling#5260, PR
  vergil-project/vergil-tooling#5313): the plan says to remove
  `recheck_gates`. It was renamed `gates_at_head` instead and kept in
  `lib/finalize_watch.py`, where `pr_path.arm` calls it.
- **Task 14** (vergil-project/vergil-tooling#5256, PR
  vergil-project/vergil-tooling#5303): `vrg-git` judges a push only when it
  goes to a configured remote whose every push URL is origin's GitHub
  repository. A push to a URL or path typed in place of a remote name is
  refused.
- **Added task F1:** vergil-project/vergil-claude-plugin#1427 (PR
  vergil-project/vergil-claude-plugin#1428), a doc fix to
  `issue-implement`'s rebase section, which still described a plain
  force-push to an open PR. Its PR also carried Task 16's live step 2.
- **Added task F2:** vergil-project/vergil-fixture-python-lib#105 (PR
  vergil-project/vergil-fixture-python-lib#106) downgraded one dependency
  in the fixture's `uv.lock` (`pytest-xdist`, 3.8.0 to 3.7.0), so that a
  standalone `vrg-update-deps` run had a pending update for Task 16
  step 3.
- **Task 16's scope changes** (vergil-project/vergil-tooling#5262), both
  posted by the human on the task:
  - Step 3 accepts a standalone `vrg-update-deps` run in any
    vergil-project repo with a pending update, one created on purpose
    included, and a repo-config sync PR opened by the sync job as the
    automation App from an `ops.yml` run the human dispatched by hand.
  - By ruling F3, step 2's live `vrg-submit-pr --push` item moves to
    Task 32 (vergil-project/vergil-tooling#5276), which gains it by a
    scope change of its own. Step 2 is met by its other three items, on
    PR vergil-project/vergil-claude-plugin#1428.

The human rulings F1, F2 and F3 are recorded on vergil-project/.github#1664.

**Why:**

- Task 10: the one PR path's `arm` judges a head with the same gate check,
  as the spec's "the re-checks move into the one PR path" reads.
- Task 14: the wrapper refuses a push it cannot tie to origin's
  repository rather than judge it, failing closed as the task asks.
- F1: a validation task cannot carry a PR, since `report-ready` and
  `vrg-submit-pr` refuse an operational task, so step 2's live agent PR
  needed a development task.
- F2: vergil-tooling had no pending dependency update after the release's
  own update-deps stage ran.
- Task 16 step 3: for the same reason, and because no scheduled sync PR
  had opened since 2.1.351 was installed. Both runs are on 2.1.353 or
  later.
- F3: the carrier PR merged by auto-merge about 90 seconds after it
  opened, before any reviewed fix could be pushed, and no real change was
  left to push after submit.

### 2026-11-28: timing constants the Global Constraints bullet lacks

**What changed:**

- The Global Constraints bullet lists `ARMING_EXPIRY_SECS`,
  `ARM_CALL_BOUND_SECS`, `ARMING_WAIT_BOUND_SECS` and
  `BROKEN_WATCH_POLL_SECS`. Three constants it does not list are now in
  `lib/release_lock/model.py`:
  - `ARMING_COLLISION_WAIT_SECS = ARMING_EXPIRY_SECS + ARM_CALL_BOUND_SECS`
    (360) and `ARMING_COLLISION_POLL_SECS = 10`, from
    vergil-project/vergil-tooling#5324 (PR
    vergil-project/vergil-tooling#5327). They bound how long a caller
    whose create-only push to an arming ref failed polls the PR and the
    ref, and how often.
  - `ARMING_POLL_SECS = 5`, from Task 20 (PR
    vergil-project/vergil-tooling#5326): the pace at which the sweeps poll
    while they wait on arming refs.

**Why:**

- vergil-project/vergil-tooling#5324 clears a stale arming ref outside a
  release, which spec section 5.4 now describes: a caller that finds a ref
  standing waits out the full arming expiry, measured from its own
  sighting, before it replaces the ref.
- The plan had not fixed a poll pace for either wait.

### 2026-11-27 to 2026-11-28: rulings F4 to F19, added tasks, Task 32's controlled release, and the F17 reversal

**What changed:**

- **F4** (2026-11-27): this plan's phase 1 entries above were recorded by
  vergil-project/.github#1835.
- **F5 and F6** (2026-11-27), from Task 28's run
  (vergil-project/vergil-tooling#5274, PR
  vergil-project/vergil-tooling#5320) and Task 25's run
  (vergil-project/vergil-tooling#5271, PR
  vergil-project/vergil-tooling#5351), each filed on the human's ruling:
  - vergil-project/vergil-tooling#5322: the backstop audit reads the lock
    again before it judges a breach, so a release that takes the lock
    mid-audit is not reported as an invariant breach.
  - vergil-project/vergil-tooling#5352: two release-lock messages stop
    stating what the tool cannot know, before Task 29's release.
- **F7** (2026-11-28, a scope change): this epic's six fixture runs go
  ahead of epic vergil-project/.github#1668's earlier, unstarted fixture
  runs. The human granted this epic sole use of all six fixture repos for
  the length of its implementation, until epic
  vergil-project/.github#1818 adds a way for an epic to claim a fixture.
  It is recorded by a scope change on each of the six change tasks
  (vergil-project/vergil-fixture-python-app#88,
  vergil-project/vergil-fixture-python-lib#101,
  vergil-project/vergil-fixture-rust-app#103,
  vergil-project/vergil-fixture-rust-lib#109,
  vergil-project/vergil-fixture-ts-app#105 and
  vergil-project/vergil-fixture-ts-lib#109).
- **F8 to F13** (2026-11-28), added tasks the six fixture runs and Task 32
  raised:
  - F8: vergil-project/vergil-tooling#5386, a doc task for the merge-method
    wording sweep items, carries Task 32's in-flight PR, with
    vergil-project/vergil-tooling#5299 carrying the second.
  - F9: vergil-project/vergil-tooling#5387, `vrg-submit-pr`'s gate reader
    accepts the human's scope-change comment as the other readers do.
  - F10: vergil-project/vergil-claude-plugin#1464, the fixture-run change
    recipe picks a dependency that can actually be rolled back.
  - F11: vergil-project/vergil-tooling#5397, the pipeline test's release
    run log is isolated from the repo's `.vergil/`, with a guard test.
  - F12: vergil-project/vergil-tooling#5398, the release's tracking issue
    records when the release took the lock.
  - F13: vergil-project/vergil-tooling#5399 and
    vergil-project/vergil-claude-plugin#1471, a hand-run sync PR's body
    says who opened it, and the fixture-run recipe says how such a PR
    counts.
- **F14** (2026-11-28): vergil-project/vergil-tooling#5406, the one PR path
  retries a direct merge or arm that was refused because the base branch
  moved, and the watch's failure message reports the PR's real auto-merge
  state. It was seen on PR vergil-project/vergil-tooling#5393 after
  release 2.1.356 unlocked.
- **Task 32's scope** (2026-11-28, the human's "Task 32 (a)" ruling): one
  more controlled vergil-tooling release for Task 32
  (vergil-project/vergil-tooling#5276), to show live a PR in flight before
  the quiesce disarms it, and a live `vrg-submit-pr --push` (a fix to a
  held PR, prompted by a human review comment). Its two carrier tasks,
  both documentation-review sweep items from
  vergil-project/vergil-tooling#5277, are
  vergil-project/vergil-tooling#5407 (in flight) and
  vergil-project/vergil-tooling#5408 (held, then fixed and pushed).
- **F15 and F16** (2026-11-28), ahead of that release:
  - F15: vergil-project/vergil-tooling#5409 replaces the `.vergil/`
    snapshot test guard from vergil-project/vergil-tooling#5397 (PR
    vergil-project/vergil-tooling#5404), which failed `develop`'s
    post-merge validation from the main clone, with a guard at the run-log
    write site. The controlled release waited for it.
  - F16: vergil-project/vergil-tooling#5410 finds the test that leaks a
    graphql stub into `test_identity_mode.py`'s lookup tests under xdist,
    fixes it, and closes the gap in `_github_leak_guard` that let it
    through.
- **F17** (2026-11-28): while a release holds a repository's lock,
  `vrg-submit-pr` (and `--push`) fails fast by default: it pushes nothing,
  opens no PR and exits 7, naming the release. `--wait-for-release` makes
  it wait for the lock to clear, within `$VRG_FINALIZE_DEADLINE`, and exit
  6 at the deadline. `epic-implement`'s ad-hoc mode uses the waiting flag;
  the development path takes the fail-fast default and decides per task.
  Filed as vergil-project/vergil-tooling#5427 (PR
  vergil-project/vergil-tooling#5435) and
  vergil-project/vergil-claude-plugin#1500. This **reverses the spec's "CI
  keeps running on their PRs throughout"** (sections 1, 2.1 and 5.5, now
  marked superseded). A PR already open when a release takes the lock
  still keeps its CI, and its merge watch still waits. The human also
  ruled that issues found while the epic's work is already deployed and in
  use are fixed under this epic before its retrospective.
- **F18** (2026-11-28): vergil-project/vergil-tooling#5446,
  `vrg-submit-pr --push` reads and reports the PR's real auto-merge state
  instead of printing "auto-merge stays on", seen on PR
  vergil-project/vergil-tooling#5420 while release 2.1.357 held it with
  auto-merge off.
- **F19** (2026-11-28): vergil-project/vergil-claude-plugin#1535 turns on
  markdownlint for the plugin's skill files with
  `[markdownlint].paths = ["skills/"]`, the follow-up that
  vergil-project/vergil-tooling#5448 (PR
  vergil-project/vergil-tooling#5458) asks for, fixing the lint errors it
  surfaces. It merges only once a vergil-tooling release carrying #5448 is
  installed.

**Why:**

- F5 and F6: both are human-facing during a release incident, where a
  false alarm or a wrong statement misleads the person fixing it.
- F7: the human grants a fixture to an epic for the length of its run, and
  an earlier open run does not mean another epic owns it.
- F8 to F13: each was raised by the six fixture runs' reports or by Task
  32's preparation, and ruled `file` by the human.
- F15: the guard failed `develop`'s validation from the main clone, so
  the controlled release could not run until it was replaced.
- F17: a push during a release wastes a CI run and, landing between the
  tag and the back-merge, fails `version-bump`, as
  vergil-project/vergil-tooling#5420 did in release 2.1.357.

The human rulings F4 to F19 are recorded on vergil-project/.github#1664.
