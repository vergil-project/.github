# batch-release-unit — retrospective

- **Epic:** vergil-project/.github#1672
- **Spec:** [`spec.md`](spec.md)
- **Plan:** [`plan.md`](plan.md), with its `## Evolution during execution` log
- **Planning issue:** vergil-project/.github#1663

**Span** of the epic, in UTC:

| Window | Start | End | Elapsed |
| --- | --- | --- | --- |
| Whole epic | Wed 25 Nov 2026, 16:18 UTC | Sun 29 Nov 2026, 08:17 UTC | 3 d 15 h 58 min |
| Planning | Wed 25 Nov 2026, 13:49 UTC | Fri 27 Nov 2026, 21:29 UTC | 2 d 7 h 39 min |
| Implementation | Fri 27 Nov 2026, 21:29 UTC | Sun 29 Nov 2026, 08:17 UTC | 1 d 10 h 48 min |

## 0. At a glance

We set out to keep one invariant: a submitted PR that goes green merges into
`develop`, and from then on it is releasable. Tasks that can only be released
together are declared in the plan as release groups and built and merged as
one batch PR, and the tooling refuses any PR that holds part of a group. What
shipped is that, in three phases. Phase 1 added the group record and
`vrg-release-group list`, released early so the epic ownership follow-on was
not blocked. Phase 2 hardened the batch mechanism: review records chained
across a batch's commits, a record for a middle commit, the read-only
`batch-gates` probe, real-git tests of every batch edge case, and one live
run of an awkward six-task chain batch on a fixture, which passed. Phase 3
enforced groups: the group rules and holder check, the whole-group rule on
every PR path, `set` and `dissolve`, the move, route and transfer guards,
`batch-extract` with sets, group runnability and broken groups in
`vrg-epic-audit`, the batch ceiling of 20, and the skills that plan, write
and dispatch groups. Once deployed and in use alongside the release lock
(vergil-project/.github#1664), it was burned in: twelve tasks added during
execution, all merged before the documentation review.

**Work delivered**, by measure and by PR:

| Measure | Count |
| --- | --- |
| Tasks (excluding this retrospective) | 48: 42 closed by a merged PR, 6 operational |
| Merged PRs by repo | vergil-tooling 22, vergil-claude-plugin 7, fixture-python-lib 2, docs 1, `.github` 1 |
| Repos touched | 5: vergil-tooling, vergil-claude-plugin, vergil-fixture-python-lib, docs, `.github` |
| vergil-tooling releases carrying the epic | 4: v2.1.355 to v2.1.358 |
| vergil-claude-plugin releases carrying the epic | 3: v2.1.100, v2.1.102, v2.1.104 |
| Tasks added during execution (burn-in) | 12, plus 2 spawned documentation tasks |
| Not yet released at close | tooling#5479 and the tooling and plugin doc fixes (#5491, plugin#1553) |

| PR | What it did |
| --- | --- |
| .github#1860 | Published the spec and plan |
| tooling#5370 | The group record, its reader and `vrg-release-group list` (Task 2) |
| tooling#5371 | The merge-review gate chains each batch commit's record to the commits before it (Task 4) |
| tooling#5372 | The group rules and the holder check (Task 10) |
| tooling#5373 | Moving, routing or transferring a grouped task refused; `batch-extract` takes a set and `--check` (Tasks 14, 15) |
| tooling#5374 | Real-git batch fixture; fold, conflict and rebase tests (Task 5) |
| tooling#5375 | Review-record tests after autosquash, clean rebase and a fix after submit (Task 6) |
| tooling#5376 | A record for a middle batch commit; the `batch-gates` probe (Task 6a) |
| plugin#1458 | Re-review after a rewrite and a clean rebase before handoff, in the skills (Task 6b) |
| fixture-python-lib#125 | The live run's standalone mover, 8.0 (Task 8) |
| fixture-python-lib#126 | The live run's six-task chain batch, rebase-merged as six commits (Task 8) |
| tooling#5383 | Group runnability in `vrg-epic-audit --epic` (Task 16) |
| tooling#5384 | `MAX_BATCH = 20`; `vrg-gh pr edit` keeps a develop PR's closing lines (Tasks 9, 13) |
| tooling#5401 | Broken groups fail the sweep (Task 17) |
| tooling#5415 | The whole-group rule on every PR path (Task 11) |
| tooling#5416 | `vrg-release-group set` and `dissolve` (Task 12) |
| plugin#1492 | `epic-create` plans groups and records them in `file-tasks` (Task 20) |
| plugin#1493 | `epic-implement` dispatches groups as batches (Task 19b) |
| plugin#1496 | `issue-implement` and `pr-watch`: batches as the unit of release (Task 19a) |
| tooling#5424 | Tooling docs for batches and release groups (Task 22) |
| tooling#5429 | A batch issue's review request covers only its own commit (#5392, added) |
| tooling#5433 | A review request marks the fix commits after submit (#5428, added) |
| plugin#1516 | The merge reviewer judges a marked fix commit against its intended fix (#1509, added) |
| plugin#1517 | How an unbatch starts each issue's work; the stale `--base` step dropped (#1503, #1504, added) |
| tooling#5421 | After a release, a held PR is brought up to date before re-arming (#5414, added) |
| tooling#5473 | A re-arm that hits a moved base is retried in the watch, then gives up loudly (#5390, added) |
| tooling#5478 | Release-lock tests isolated from leaked mocks; the leak guard widened (#5465, added) |
| tooling#5480 | Only PRs a release made stale are updated (#5464, added) |
| tooling#5481 | A moved base at submit's first arm and in the re-arm sweep (#5468, #5469, added) |
| tooling#5486 | The re-arm sweep's bounded second pass and the printed re-arm command (#5479, added) |
| tooling#5491 | Documentation review: tooling docs (bookend) |
| plugin#1553 | Documentation review: plugin skills and docs (#1551, spawned) |
| docs#211 | Documentation review: management pages (docs#210, spawned) |

## 1. How the plan evolved

The plan held for every planned task. Its task list did not change until the
work was deployed and used; what changed was mostly underneath it.

- **Scope settled at merge review, by the human.** Task 13's `pr edit` guard
  grew to cover moving a PR onto `develop` and to refuse a body read from
  stdin, recorded as a human scope change. Task 16's text line was dropped,
  since `vrg-epic-audit --epic` has only a JSON mode and the one consumer
  reads the JSON. Task 17 kept same-repo closers only.
- **An outside blocker cleared on its own.** Task 11 waited on
  vergil-project/vergil-tooling#5275, which closed during execution.
- **The live run found two review gaps instead of passing silently.** Task 8
  passed every acceptance point, but its re-review of a middle commit saw the
  later commits' changes, and its whole-branch review after submit called
  the planned fix a defect. Both needed a human ruling. These became
  vergil-tooling#5392, #5428 and plugin#1509, filed into the epic.
- **The burn-in.** Once the release-group tooling and the release lock were
  deployed and used by this epic's own runs and other epics' runs at the
  same time, their corner cases showed up: a held PR that fails its version
  check after a release (#5414), a re-arm refused because `develop` moved
  (#5390, then #5468, #5469 and #5479), and an update that touched every PR
  behind `develop` rather than the stale ones (#5464, from #5414's own fix).
  A flaky set of release-lock tests turned out to be a leaked mock (#5465).
  The human ruled that these are part of the epic, a burn-in phase, and that
  the documentation review waits for them; it did.
- **Releases paced the operational tasks.** Tasks 3, 7 and 18 waited for
  human-cut vergil-tooling releases; 7a and 21 for plugin releases. The
  reload check for 7a and 21 became deterministic mid-run: the release
  record, the installed plugin record and each session's reload time,
  instead of a pasted `/reload-plugins` count.

## 2. Lessons learned

- **A live run on real tooling earns its cost.** Every phase 2 test passed
  before Task 8, yet the live run found two review gaps the tests could not,
  because they lived in how a reviewer is given its request, not in the
  record mechanics.
- **Burn-in is a phase, not an accident.** Twelve of the epic's tasks came
  from using the shipped tooling under parallel load. They were real: four
  touched the release lock's hand-off of held PRs. Next time, plan a named
  burn-in window between the last release task and the documentation review.
- **Prefer a deterministic check over an attestation.** Asking the human to
  prove a plugin reload, or to paste output that proves nothing, cost trust
  and time. The environment already held the answer.
- **A fix that widens a ruling needs a stop.** #5414's stateless update
  silently grew to every PR behind `develop`; the run noticed and did not
  stop. Task runs carried open questions into PR notes several times. The
  stops that did happen (#5392, #5428, #5465, #5479) caught real design
  choices.
- **Model tiering is still being tuned.** Writer-rule bypasses, missing
  writer-commits ledgers, items posted without IDs, partial-diff reviews and
  runs that stalled waiting on background work are recorded as bugs under
  vergil-project/.github#1823. One bug filed from this epic
  (plugin#1546) was withdrawn: the runs were following a newer plugin
  version's rule.
- **Same next time:** small tasks run in parallel per repo, rulings relayed
  to fresh runs, the release lock left to do its job under real releases.
  **Different:** the main session reads the installed skill version before
  telling runs how to apply a rule, and checks long-quiet runs instead of
  waiting on notices.

## 3. Compromises and tradeoffs

- **Released piecemeal.** Phase 3 shipped across v2.1.355 to v2.1.357, so
  Task 18 checked three tags, one containing the others. #5479 and the doc
  fixes were unreleased at close.
- **Ledgers recorded from result blocks.** Four tasks (#5479, docs#210,
  #5350, plugin#1551) had their writer-commits ledgers recorded from the
  writer's result block on the human's ruling, after runs skipped writing
  them.
- **The ad-hoc mode holds no groups.** Ad-hoc tasks still batch only by the
  strategy's overlap judgement.
- **A held PR that keeps losing the base race** is reported with its re-arm
  command after the sweep's bounded second pass; no unattended job turns
  auto-merge on.
- **Known limits left in place:** `batch-extract` now reports `extracted` as
  a list, with no consumer outside its producer found; a multi-issue extract
  that fails partway leaves its markers rewritten, so a re-run names only
  the issues still holding markers.

## 4. New problems and opportunities

**Unaddressed-findings sweep:** 48 tasks, the epic and the planning issue
swept, with 33 merged PRs read. No untracked problem: every `Awaiting a
ruling` item has a trusted ruling, every `file` ruling's issue exists, and
every `fix` ruling has its commit. Security items appear only as counts:
six labelled tasks and 15 planning-round findings, each recorded or
rejected. Two low-severity notes from PR tooling#5373 had no tracker:

- `batch-extract`'s `extracted` output changed shape. **Dropped** by the
  human: no consumer exists outside its producer.
- A partial multi-issue extract leaves rewritten markers. **Dropped** by the
  human: recorded in §3 as a known limit.

**Filed during the epic, outside it:**

- Open: vergil-tooling#5377 (gate reason wording after a chain break), #5378
  (one shared `_not_group_epic`), #5379 (`vrg-epic-move` traceback), #5382
  (`edit_pr_body` and the closing-line guard), #5391 (`vrg-plugin-loaded`),
  vergil-claude-plugin#1470 (`issue-deploy` uses it).
- Model tiering, under vergil-project/.github#1823: plugin#1480, #1481,
  #1482, #1483, #1484, #1532 and #1548; #1460 closed as a duplicate of #1466;
  #1546 withdrawn.
- Declined: F8, the shared-clone finalize race, fixed by another agent; the
  pre-existing `cd.yml` lint warning, ruled out of scope.

**Intake:** the burn-in phase as a formal part of an epic, filed by the
human; this epic's burn-in (§1) is input to it.

## 5. What's next

- Epic ownership across repos, vergil-project/.github#1678, builds on the
  group record and `vrg-release-group list`.
- Parallel batch builds, vergil-project/.github#1825.
- The model-tiering epic, vergil-project/.github#1823, takes the rule-
  following bugs above.
- The next vergil-tooling and plugin releases carry #5479 and the doc fixes.
