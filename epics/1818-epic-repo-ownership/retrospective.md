# epic-repo-ownership — retrospective

- **Epic:** vergil-project/.github#1818
- **Spec:** [`spec.md`](spec.md)
- **Plan:** [`plan.md`](plan.md) (it has no `## Evolution during execution`
  log; see §1)
- **Planning issue:** vergil-project/.github#1678

## Span

| Window | Start | End | Elapsed |
| --- | --- | --- | --- |
| Whole epic | Thu 26 Nov 2026, 00:35 UTC | Thu 3 Dec 2026, 14:38 UTC | 7 d 14 h 3 min |
| Planning | Wed 25 Nov 2026, 18:05 UTC | Fri 27 Nov 2026, 21:53 UTC | 2 d 3 h 48 min |
| Implementation | Fri 27 Nov 2026, 21:53 UTC | Thu 3 Dec 2026, 14:38 UTC | 5 d 16 h 45 min |

The implementation window opens with the spec-and-plan PR (Task 1). The
first code PR merged on Sun 29 Nov 2026, 13:57 UTC. No PR of the epic
merged on 30 Nov.

## 0. At a glance

We set out to stop a release from shipping half of an epic's cross-repo
work, and to stop two epics racing for one repo. The plan was an
ownership ref per repo, a tool to take, show, give up and break ownership,
a `vrg-release` that respects it, and a new `coordinated-release` operational
task that takes the group's repos, submits its PRs and hands the human the
releases. All of it shipped. `vrg-repo-owner` (`take`, `give-up`,
`status`, `handoff`, `break`, `group`, `member`) is in vergil-tooling.
`vrg-release --epic --task` checks ownership twice. `vrg-epic-audit` and
`vrg-submit-pr` know the new kind. The plugin's
`issue-coordinated-release` skill drives it, and `epic-create`,
`epic-implement`, `issue-implement` and hoshin plan, hand off to and show it.
The first live coordinated release ran across two fixtures under a probe
epic (vergil-project/.github#1987, task vergil-project/.github#1988). Its
take, submit guard, plain-release refusal, confirm and give-up all held.

### Work delivered

| PR | Task | What it did | Merged |
| --- | --- | --- | --- |
| vergil-project/.github#1862 | .github#1819 (1) | Published the spec and plan | 27 Nov |
| vergil-project/vergil-tooling#5524 | #5353 (2) | Factored ref helpers into `ref_store`; the ownership record and refs | 29 Nov |
| vergil-project/vergil-tooling#5548 | #5354 (3) | `vrg-repo-owner take`, `give-up`, `status`, `handoff` | 29 Nov |
| vergil-project/vergil-tooling#5612 | #5355 (4) | `vrg-repo-owner break`, the human's escape hatch | 1 Dec |
| vergil-project/vergil-tooling#5608 | #5356 (5) | `vrg-release --epic --task` and its two ownership checks | 1 Dec |
| vergil-project/vergil-tooling#5613 | #5358 (7) | The `coordinated-release` kind, its group check, `vrg-repo-owner group` and `member` | 1 Dec |
| vergil-project/vergil-tooling#5620 | #5359 (8) | Coordinated release runnability and the in-window state in `vrg-epic-audit` | 1 Dec |
| vergil-project/vergil-tooling#5614 | #5360 (9) | The `vrg-submit-pr` guard for coordinated members | 1 Dec |
| vergil-project/vergil-tooling#5609 | #5361 (10) | Ownership in `vrg-repo-status`, `vrg-queue hoshin` and the daily agent audit | 1 Dec |
| vergil-project/vergil-claude-plugin#1632 | #1452 (12) | The `issue-coordinated-release` run skill | 1 Dec |
| vergil-project/vergil-claude-plugin#1631 | #1453 (13) | `epic-implement`/`issue-implement`: hold at report-ready, dispatch the new kind | 1 Dec |
| vergil-project/vergil-claude-plugin#1633 | #1454, #1455 (14, 15) | `epic-create` plans coordinated releases; hoshin shows ownership (one batch) | 1 Dec |
| vergil-project/vergil-fixture-python-lib#128 | python-lib#109 (18) | The fixture-run change on python-lib | 1 Dec |
| vergil-project/vergil-actions#1513 | actions#1511 (added) | Fixed the fleet-wide scheduled ops audit failure | 2 Dec |
| vergil-project/vergil-tooling#5667 | #5364 (doc-review) | Documented repo ownership and coordinated release across the tooling docs | 3 Dec |
| vergil-project/vergil-claude-plugin#1658 | #1655 (added) | Listed `issue-coordinated-release` among the task-run skills | 3 Dec |
| vergil-project/vergil-claude-plugin#1659 | #1657 (added) | Bound `issue-coordinated-release` to the create-issues rule | 3 Dec |
| vergil-project/vergil-claude-plugin#1661 | #1660 (added) | Named it in the doctrine's operational state-directory row | 3 Dec |

- **Counts:** 26 tasks (22 planned, this retrospective included, and 4
  added during execution), 18 PRs, 6 operational tasks closed by an
  outcome comment (Tasks 6, 11, 16 and 17, and Task 18's release and
  validate tasks).
- **Repos touched:** `.github`, `vergil-tooling`, `vergil-claude-plugin`,
  `vergil-actions`, `vergil-fixture-python-lib`; through the probe epic,
  also `vergil-fixture-python-app` and `vergil-fixture-ts-lib`.
- **Releases cut (by the human):** vergil-tooling v2.1.361, v2.1.365 and
  v2.1.366; vergil-claude-plugin v2.1.110; vergil-actions v2.1.106 (the
  ops fix); vergil-fixture-python-lib v0.1.10; and, in the live run,
  vergil-fixture-python-app v0.1.10 and vergil-fixture-ts-lib v0.1.14.

### Triage

From `vrg-non-review-item tally --issue <task> --json`, one row per task.
Columns: Tier A, Tier B, Tier C, untiered, legacy, out-of-scope, defect,
then the human's rulings (accept, fix, decline, dismiss, file), then
matched/total.

| Task | A | B | C | Untiered | Legacy | OOS | Defect | Acc | Fix | Dec | Dis | File | Matched |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| .github#1819 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-actions#1511 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-claude-plugin#1452 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-claude-plugin#1453 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-claude-plugin#1454 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-claude-plugin#1455 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-claude-plugin#1456 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-claude-plugin#1655 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 1 | 3/3 |
| vergil-claude-plugin#1657 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-claude-plugin#1660 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-fixture-python-lib#109 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-fixture-python-lib#110 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-fixture-python-lib#111 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-tooling#5353 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-tooling#5354 | 0 | 0 | 0 | 0 | 3 | 0 | 0 | 5 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-tooling#5355 | 5 | 0 | 3 | 0 | 0 | 0 | 0 | 4 | 1 | 0 | 0 | 1 | 3/3 |
| vergil-tooling#5356 | 2 | 1 | 1 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1/1 |
| vergil-tooling#5357 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-tooling#5358 | 3 | 5 | 1 | 0 | 0 | 0 | 1 | 2 | 1 | 0 | 0 | 1 | 1/1 |
| vergil-tooling#5359 | 4 | 1 | 7 | 0 | 0 | 0 | 0 | 4 | 2 | 0 | 0 | 1 | 4/7 |
| vergil-tooling#5360 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-tooling#5361 | 3 | 0 | 5 | 0 | 0 | 0 | 0 | 4 | 2 | 0 | 0 | 0 | 5/5 |
| vergil-tooling#5362 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-tooling#5363 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-tooling#5364 | 5 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1/1 |
| **Total** | **35** | **13** | **21** | **0** | **4** | **0** | **1** | **23** | **6** | **0** | **2** | **4** | **18/21 (86%)** |

## 1. How the plan evolved

The plan never got its `## Evolution during execution` log. Every change
below was recorded as a ruling in a comment on the epic issue or on a
task. This section is reconstructed from those records, not from a log.

- **The two tooling phases ran together.** Task 7 depended on Task 3, not
  on the phase 1 release gate (Task 6), so the phase 2 tooling (Tasks
  7–10) was built on 1 Dec alongside the phase 1 tail (Tasks 4 and 5). Tasks
  2 and 3 shipped in v2.1.361. Tasks 4, 5, 7, 9 and 10 shipped together in
  v2.1.365, and Task 8 in v2.1.366. The phase 1 gate (Task 6) closed only
  on v2.1.365, the same release that met most of the phase 2 gate (Task
  11). The plan's phase boundary held as a dependency order, but in
  practice the two phases were not separate releases.
- **Tasks 14 and 15 were batched.** They were small, independent
  single-skill edits on disjoint files, so they shipped as one PR. Tasks 12
  and 13 were substantial and ran alone (recorded on the epic,
  1 Dec).
- **Task 17 (the live run) hit two environmental detours, neither in
  ownership.** The first release of the probe's ts-lib member (0.1.13)
  failed its audit on a critical dependency advisory. It was abandoned by
  hand, and two follow-ups were filed: F2 (vergil-project/vergil-fixture-ts-lib#123, fixed)
  and F4, a tooling gap (vergil-project/.github#1983). Then the human's
  plain `vrg-release`, meant to show the ownership refusal, failed first at
  the audit stage. vergil-tooling v2.1.367 had added a managed template line
  the fixtures had not synced yet. After a hand-dispatched `ops.yml` synced
  them, the refusal fired as designed. The human dismissed the
  follow-up (F5), since `--skip-audit` exists for config drift.
- **A fleet fix was pulled into the epic.** Task 18's validation
  (vergil-project/vergil-fixture-python-lib#111) needed a green
  scheduled ops run, and the fleet-wide scheduled audit was failing. The
  human first moved vergil-project/vergil-actions#1511 to intake (F3),
  then revised the ruling and fixed it inside this epic (PR
  vergil-project/vergil-actions#1513, released in v2.1.106).
- **Task 18's validation passed on a scope change.** Even with the fix, GitHub
  started the scheduled ops cron 16–22 hours late on 1 and 2 Dec. The
  check was met by a human scope change on #111 that accepted a
  hand-dispatched run. F6 captured the template change for intake
  (vergil-project/.github#2010).
- **The documentation tail grew by three tasks.** The doc-review sweep
  (vergil-project/vergil-tooling#5364) spawned the plugin doc task
  vergil-project/vergil-claude-plugin#1655. Its merge review filed #1657
  (whether the new skill is bound by the create-issues rule), and #1657's
  run found the doctrine's state-directory row was incomplete (F7, filed as
  #1660). Each one was a single-line doctrine or doc gap, found one after
  another.

## 2. Lessons learned

- **A live validation tests the fleet as much as the feature.** Every
  hold-up in Phase 3 was environmental: template drift, a dependency
  advisory, a broken scheduled audit and a late cron. None was in
  ownership. Next time, a live validation should start with a fleet-health
  preflight (config synced, scheduled ops green, no open release audit
  failures on the fixtures), so that detours show up before the run, not
  during it.
- **The order of release checks decides what a validation can
  observe.** The audit runs before the preflight ownership check, so config
  drift hid the ownership refusal. A validation that expects a specific
  refusal should first confirm that the earlier stages pass.
- **Keep the evolution log as you go.** Four tasks were added and one
  validation check was changed by a scope change, and none of it reached
  `plan.md`. The rulings themselves were well recorded, so the history
  could be rebuilt, but only by reading every comment. Append an entry
  when a ruling adds a task under the epic, not at the end.
- **A new task kind touches many lists.** It took three more PRs, found one
  by one, to name `issue-coordinated-release` everywhere the doctrine and
  docs list the operational skills. A checklist of the places that list task
  kinds and run skills would have caught all three in the doc-review sweep.
- **Merge-review triage was mostly well calibrated.** The human's ruling
  matched the driver's recommendation on 18 of 21 items. All three
  mismatches were on vergil-tooling#5359, the epic's most complex tooling
  change (`vrg-epic-audit` runnability). That task also drew the most Tier C
  items (7), so the hard parts drew the judgement calls.
- **Batching and the release-gate tasks worked as designed.** The
  release gates (Tasks 6, 11 and 16) confirmed each release through
  `vrg-release-record check`, with no manual bookkeeping.

## 3. Compromises & tradeoffs

- **No live cross-org run.** The fleet has no fixture in a second org, so
  cross-org take, give-up and proxy shares are covered by unit tests alone.
  This was planned and is tracked in vergil-project/.github#1857.
- **Recovery inside the ownership window is manual.** This was out of scope
  by design: a run interrupted after submission stops for the human.
- **An untagged release had to be abandoned by hand** (ts-lib 0.1.13).
  The tooling gap is tracked in vergil-project/.github#1983.
- **Task 18's check 2 was met by a hand-dispatched ops run**, accepted
  through a scope change rather than the template's scheduled-run rule.
  vergil-project/.github#2010 proposes changing the template.
- **Config drift blocking a release was dismissed rather than fixed** (F5).
  The fleet relies on `--skip-audit` as the escape hatch.
- **Robustness edges were filed, not fixed**, from merge reviews:
  vergil-project/vergil-tooling#5610 (an absent ref from the lease push),
  #5611 (naming `find_group`'s other read-path errors at the CLI) and #5617
  (`vrg-epic-audit` stopping on the one epic that raises).
- **A security epic.** Several tasks carry the `security` label. The
  epic's advisories are tracked through `vrg-security-record` against the
  planning issue and its tasks, and every task's merge review reported no
  security items. This retrospective does not describe them.

## 4. New problems & opportunities

### Follow-ups this epic filed

| Ref | What | State |
| --- | --- | --- |
| vergil-project/.github#1857 | Live cross-org validation with a fixture org | open |
| vergil-project/.github#1983 | `vrg-release`: abandon an untagged release stopped at merge-release | open |
| vergil-project/.github#2010 | Fixture-run validation: accept a hand-dispatched green ops run | open |
| vergil-project/vergil-tooling#5610 | Report an absent ref from the lease push in `transport.write_ref` | open |
| vergil-project/vergil-tooling#5611 | `vrg-repo-owner`: name `find_group`'s other read-path errors | open |
| vergil-project/vergil-tooling#5617 | `vrg-epic-audit`: stop on the one epic that raises | open |
| vergil-project/vergil-fixture-python-lib#133 | Document `local_version` in `api.md` (predates this epic) | open |
| vergil-project/vergil-fixture-ts-lib#123 | Update cross-spawn past GHSA-ghv9-86vm-4v8m | closed |

### Unaddressed-findings sweep

25 tasks were swept, along with the epic
issue and the planning issue. Every `Awaiting a ruling` item was ruled:
F1–F7 on the epic and every item on the tasks. Every `file` ruling's issue
exists, and every `fix` ruling's commit landed. No untrusted comments were
skipped. None of the 18 PRs had reviews or inline comments. Candidates:

- A stale docstring in `release_lock/__init__.py`, from #5353's merge
  review. **Found**: already fixed on `develop`, and dropped by the human as
  too small to track in plan round 2.
- A stray, unfilled shell substitution in the Check 2 evidence line of
  #111's SUCCESS comment. The facts it records are intact. **Dropped** by
  the human: cosmetic.
- The planning issue's round comments report 38 discarded findings as
  counts only, with no reasons (spec round 1: 5; plan rounds 1–3: 9, 6 and
  8; alignment round 1: 10). The rounds that did list their discards gave
  reasons. **Dropped** by the human: recorded here only, since the rounds
  are closed and the itemized rounds show the practice was in use.
- `plan.md` still says `Status: draft`, and it lacks the Evolution log
  (§1). **Dropped** by the human: this retrospective is the record, and
  the plan is frozen.

## 5. What's next

- **Agent-run releases.** This epic was the last of three steps, after the
  release lock (vergil-project/.github#1664) and the batch release unit
  (vergil-project/.github#1672), towards releases agents run themselves.
  `vrg-release` stays human-only. No follow-on epic for the permission
  changes has been filed yet.
- **Cross-org ownership**, live, once a fixture org exists
  (vergil-project/.github#1857).
- The open follow-ups in §4.

## Appendix A — Operational notes

- **Release order used:** vergil-tooling v2.1.361 (Tasks 2, 3), then v2.1.365
  (4, 5, 7, 9, 10), then v2.1.366 (8), then vergil-claude-plugin v2.1.110
  (12–15) with `/reload-plugins` in every session, verified by
  `vrg-plugin-loaded`.
- **Live run (Task 17):** the probe epic vergil-project/.github#1987, with
  coordinated release task #1988 and members vergil-fixture-python-app#103
  and vergil-fixture-ts-lib#129. Ownership was taken at 14:19:55Z on 2 Dec and
  given up at 15:42Z. Each repo's history holds exactly one `take` and one
  `give-up` under one run token. The releases themselves wrote no ownership
  entries. The epic rollup closed the probe epic with no manual step.
- **Gotcha:** before a live release on a fixture, sync its managed config
  (dispatch `ops.yml`) whenever a vergil-tooling release has changed a
  template since the fixture's last sync.
