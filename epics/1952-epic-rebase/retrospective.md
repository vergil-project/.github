# epic-rebase — retrospective

- **Epic:** vergil-project/.github#1952
- **Spec:** [`spec.md`](spec.md)
- **Plan:** [`plan.md`](plan.md); it has no `## Evolution during execution`
  section (§1 records the one task added at the close)
- **Planning issue:** vergil-project/.github#1645

## Span

| Window | Start | End | Elapsed |
| --- | --- | --- | --- |
| Whole epic | Mon 30 Nov 2026, 18:04 UTC | Thu 3 Dec 2026, 16:13 UTC | 2 d 22 h 8 min |
| Planning | Wed 25 Nov 2026, 12:09 UTC | Mon 30 Nov 2026, 21:28 UTC | 5 d 9 h 19 min |
| Implementation | Mon 30 Nov 2026, 21:28 UTC | Thu 3 Dec 2026, 16:13 UTC | 2 d 18 h 44 min |

The planning window runs from the day the idea was filed in the planning
queue. The design work itself (`epic-create`, brainstorm to docs PR) ran on
30 Nov from 18:04 to 21:28 UTC. The implementation window runs from the
merge of the spec and plan PR (Task 1, vergil-project/.github#1957) to the
last task PR merged (vergil-project/vergil-claude-plugin#1664, the task
added at the close). The planned code and skill tasks themselves ran on
2 Dec, from 15:52 UTC (vergil-project/vergil-claude-plugin#1644 merged) to
19:36 UTC (vergil-project/vergil-claude-plugin#1645). The whole-epic window
ends when that added task, vergil-project/vergil-claude-plugin#1663,
closed; the planned work ended at 15:33 UTC, when the validation task,
vergil-project/vergil-claude-plugin#1617, closed.

## 0. At a glance

The epic set out to replace the improvised, unreviewed hand-rebases of
stale epics with a defined skill: list what has landed since an epic was
last checked, give each item a verdict, and either post one `Rebase check`
comment when nothing matters or open a rebase task that edits the spec and
plan in place under the paad review doctrine, the human's design approval
and a docs PR. It shipped as planned. `/vergil:epic-rebase` is in
vergil-claude-plugin v2.1.112, with the doctrine generalised from the
planning issue to a **tracking issue** and rebase-task cases in
`merge-review` and `pr-repair`. `vrg-design-sources fetch --rev` is in
vergil-tooling v2.1.368, and `epic-implement`'s plan rule names the
in-place rewrite. The first real run, on epic vergil-project/.github#1668,
took the rebase-task path end to end and left every record the validation
checks for. One gap was closed at the end: the first version refused any
epic with a `security`-labelled task, and a task added after the
retrospective's sweep makes it rebase such an epic under the public-wording
rule instead.

### Pull requests

| PR | Task | What it did |
| --- | --- | --- |
| vergil-project/.github#1957 | 1 (#1953) | Added the spec and plan. |
| vergil-project/vergil-tooling#5644 | 6 (#5598) | Gave `vrg-design-sources fetch` a `--rev <ref>` option that reads the design sources from a local ref's tree through the same read path; tests and reference page. |
| vergil-project/vergil-claude-plugin#1645 | 2 (#1613) | Added the `epic-rebase` skill, generalised the review doctrine to the tracking issue (new §2.10), added the rebase-task cases to `merge-review` and `pr-repair`, and listed the skill in the README, site docs and docs-PR caller lists. |
| vergil-project/vergil-claude-plugin#1644 | 3 (#1614) | Added the one sentence to `epic-implement`'s plan-evolution rule, and its site-docs twin. |
| vergil-project/vergil-claude-plugin#1656 | doc-review (#1616) | Named `epic-rebase` beside the epic lifecycle paragraph in the skills reference. |
| vergil-project/docs#219 | doc-review spawn (docs#218) | Described `epic-rebase` in the three management pages of the `docs` site. |
| vergil-project/vergil-claude-plugin#1664 | added (#1663) | Replaced `epic-rebase`'s preflight refusal of a `security`-labelled epic with a security-epic test and the public-wording rule for every public text the rebase writes; rewritten tasks keep their `Security advisory:` lines; site docs. |

### Counts

- Repos touched: 4 with PRs (.github, vergil-tooling,
  vergil-claude-plugin, docs).
- Tasks: 10 children (6 plan tasks, 2 bookends, 1 spawned by the
  documentation sweep, 1 added by the retrospective's sweep), against the
  planning estimate of about 7; 7 PRs;
  1 deployment task and 1 validation task with no PR, each recorded as a
  comment (vergil-project/vergil-claude-plugin#1615 and #1617).
- Releases cut for the epic: vergil-tooling v2.1.368 (2 Dec, 23:36 UTC);
  vergil-claude-plugin v2.1.112 (3 Dec, 00:36 UTC). Two later plugin PRs
  are merged but not yet released (§4).
- Design review: 50 findings over 7 rounds (spec pushback 4, plan
  pushback 2, alignment 1); 48 accepted, 2 rejected. 3 of them were
  security findings, each tracked by an advisory (GHSA-9233-w7vc-m9vh,
  GHSA-pq4w-xvm5-mh8m, GHSA-3j4m-7738-g559), retargeted to Task 2 and
  closed on 2 Dec.
- Merge reviews: 7, all eligible on the first pass, with 0 findings.

### Triage

From `vrg-non-review-item tally --issue <task> --json`.

| Task | A | B | C | Untiered | Legacy | Out of scope | Defect | accept | fix | decline | dismiss | file | Matched / total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| .github#1953 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-tooling#5598 | 5 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-claude-plugin#1613 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-claude-plugin#1614 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-claude-plugin#1615 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-claude-plugin#1616 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| docs#218 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-claude-plugin#1617 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-claude-plugin#1663 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| **Total** | 10 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 (no rulings) |

## 1. How the plan evolved

During execution, barely. The task list, its order, the blocking on epic
vergil-project/.github#1919's tasks and both releases ran as the plan set
them out, and the `docs` repo task is the kind the documentation sweep is
designed to spawn. One task was added at the very end: the retrospective's
sweep found that the first version refused any epic with a
`security`-labelled task (§3), the human ruled that a defect to fix inside
this epic rather than an intake item, and
vergil-project/vergil-claude-plugin#1663 replaced the refusal with the
public-wording rule. The human also ruled that it needed no deployment task
of its own: its release is handled ad hoc. The plan has no Evolution section,
and this retrospective adds none: `plan.md` is an open epic's design
source, so an edit needs the human's design approval, and this section is
the record of the change.

The design moved a great deal during planning instead, and the shape that
shipped is the result of three turns in the review rounds:

- **The guard epic arrived mid-design.** Spec round 2 (S2.1) found that
  epic #1919's design guard would refuse any change to an open epic's spec
  or plan without the human's approval of that exact change, so the rebase
  gained its approval step. Plan round 2 (P2.1) then found that #1919's
  `merge-review` rewrite read design sources only from `develop`, which a
  rebase task's own diff replaces; the plan's "no tooling change" claim was
  dropped and Task 6 (`--rev`) was added, with Task 2 blocked by it and by
  #1919's two plugin tasks.
- **The human removed mechanism rather than repair it.** Round 3 was
  mostly repairs of round 2's in-flight detection and open-rebase stop
  (5 of 7 findings). The human took them out altogether: no automated
  in-flight check, no first-run age pause in `epic-implement`, no stop on
  an open rebase. The skill warns, the human confirms, and when to rebase
  is the human's call. The spec shrank by 32 lines and the repair chain
  ended there.
- **A cheap path for cheap rebases.** S3.7 let the human skip the three
  review stages when every affecting item is `wording`; merge review and
  the design approval still run. This is the path the first real run took.

## 2. Lessons learned

- **The rounds front-loaded all the correction.** Fifty findings in
  planning, then six first-pass merge reviews with no findings and no ruling
  asked of the human during implementation.
  About three and a half hours of active design bought an execution that
  needed no steering. For a Markdown-heavy epic, where no test exercises
  the result, that trade is the right one.
- **Look for in-flight epics on the same files at the brainstorm.** Epic
  #1919 rewrote the very passages this epic edits, and it took two rounds
  in two stages (S2.1, then P2.1) to see its full reach. A check of open
  epics touching `merge-review`, `issue-implement` and `epic-implement`
  at the brainstorm would have put the guard, the approval step and Task 6
  into the first draft.
- **When repairs pile up, removing the mechanism can be the fix.** The
  in-flight signals were repaired twice and still leaked. Dropping them
  for a warning and the human's judgement converged faster than a third
  repair would have, and left a smaller skill.
- **A validation must pick the hard case on purpose.** P1.6 required the
  validation run to be on an epic known to have drifted, so a quick exit
  could not satisfy it. That worked, but the real run still drew the
  easiest rebase-task path (all five items `wording`, review skipped, no
  task edits). The heavy paths are unexercised (§3).

- **A deliberate limit can hide a broad one.** The security-label refusal
  was raised and discarded in spec round 4 as a deliberate first-version
  limit. Nobody noticed
  that retargeting a planning-time security finding labels a task, so the
  limit covered every epic whose design review raised one, this epic
  included. The retrospective's sweep caught it. A limit is worth testing
  against the epic that declares it.

Next time: the same epic-create discipline, plus a brainstorm-time search
of open epics for conflicting edits to the same skills.

## 3. Compromises & tradeoffs

- **Most of the rebase-task paths have not run for real.** The validation
  run took the wording-only path: no review rounds on a rebase task, no
  task rewritten, closed or filed, no cross-org proxy task, no guard
  refusal at submit and no `pr-repair` hand-back. Those paths exist only
  as reviewed Markdown until a premise-level rebase exercises them. The
  human accepted this: there are too few planned, unbuilt epics to stage
  such a run, so problems on those paths will be fixed as live runs find
  them.
- **No in-flight detection.** By the human's decision (S3.1), the skill
  checks nothing for work in flight; it warns that a rebase must not touch
  a task being built and must not overlap an `epic-implement` run on the
  epic until the docs PR merges (S4.3). Nothing enforces either.
- **Security-labelled epics were refused, and that was reversed.** The
  first version stopped on any `security` label on the epic or its tasks
  rather than apply the public-wording rule. Since a planning-time security
  finding is retargeted to the task that fixes it, any epic whose design
  review raised one was refused; this epic is itself such an epic (Task 2
  carries the label). The human ruled the refusal wrong, since the fleet's
  rules for security items apply to a rebase as they do to `epic-create`,
  and the fix was added to this epic as
  vergil-project/vergil-claude-plugin#1663.
- **Every merged PR gets its own verdict.** S3.6 was rejected: the per-item
  analysis is the rebase's job. On the first real run the change list held
  539 items, 534 of them `no effect`.
- **Older epics are refused.** An epic without `epics/<N>-<slug>/` and the
  current header is sent back to `epic-create` (S3.3); the four epics
  rebased by hand before the skill existed have no `Rebase task:` line, so
  their baseline falls back to the documentation task's close.
- **The biggest PR got the lightest read.** The Task 2 merge review judged
  the 622-line skill against the plan only; it did not read the spec or
  check anchors itself, relying on the docs stage of `vrg-validate`.

## 4. New problems & opportunities

Unaddressed-findings sweep: 8 tasks swept (every child but this one, before
the sweep added #1663), with the epic issue, the planning issue's round
comments and the six merged PRs' conversations. The added task's own run
settled its 3 notes as Tier A, passed merge review with no findings, and its
PR drew no review comments. Every record read was trusted and nothing was skipped.
No task carries an `Awaiting a ruling` or `Filed without a ruling` list,
and no PR has review comments. Every planning finding has an outcome: 48
accepted, 2 rejected with reasons (S3.2, S3.6), and each listed discard
has its reason. The open items found:

| Problem | Outcome |
| --- | --- |
| The change list grows with every merged PR in the repos an epic names (534 of 539 items `no effect` on the first run); S3.6 left bounding it to the builder | Filed: vergil-project/.github#2015 (intake) |
| `epic-rebase` refuses any epic with a `security`-labelled task, which includes every epic whose design review raised a security finding | Filed and fixed in this epic: vergil-project/vergil-claude-plugin#1663 |
| The documentation sweep's spawned task (docs#218) carries the bookend's `Plan task: doc-review` key, so two children share one key, while `epic-rebase` matches open tasks by key | Filed: vergil-project/.github#2016 (intake) |
| The alignment round comment records "Discards: 7" without listing them, unlike every other round | Dropped by the human: a record gap in a closed planning issue, with no follow-on effect |
| vergil-project/vergil-claude-plugin#1656 (skills reference line) and #1664 (the security-epic fix) merged after v2.1.112 and are in no release yet | Logged, not yet acted on: they ship with the next plugin release, a human action, with no deployment task by the human's ruling |
| The heavy rebase-task paths are unexercised (§3) | Accepted by the human: fixed as live runs find problems |

## 5. What's next

No follow-on epic. Watch the first rebase whose change list holds a
`premise` or `done elsewhere` item: it will be the first to run review
rounds on a rebase task and to rewrite, close or file tasks, and its
records are the real check of §3's unexercised paths.
