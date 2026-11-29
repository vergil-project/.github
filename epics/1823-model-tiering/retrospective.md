# model-tiering — retrospective

- **Epic:** vergil-project/.github#1823
- **Spec:** [`spec.md`](spec.md)
- **Plan:** [`plan.md`](plan.md), with its `## Evolution during execution` log
- **Planning issue:** vergil-project/.github#1822

## Span

| Window | Start | End | Elapsed |
| --- | --- | --- | --- |
| Whole epic | Fri 27 Nov 2026, 13:20 UTC | Sun 29 Nov 2026, 14:39 UTC | 2 d 1 h 19 min |
| Planning | Fri 27 Nov 2026, 13:19 UTC | Fri 27 Nov 2026, 20:24 UTC | 7 h 4 min |
| Implementation | Fri 27 Nov 2026, 20:24 UTC | Sun 29 Nov 2026, 14:39 UTC | 1 d 18 h 15 min |

## 0. At a glance

The epic set out to choose every pinned model in the fleet deliberately,
instead of running everything on Opus. Design reviews stay on Opus, Sonnet
drives the work, and Haiku writes the changes. Wave 1 shipped as planned on
the first evening:

- the `vergil:task-runner` (Sonnet) and `vergil:implementer` (Haiku) agents;
- the merge reviewer on Sonnet;
- the agent model guard and the model map;
- the task-dispatch hook;
- the writer split in `issue-implement`, `merge-review` and `pr-watch`;
- a model named for every other helper dispatch.

The validation task then read real transcripts and confirmed that every pin
held. The same transcripts also showed many places where an agent did not
follow a rule. Fixing those inside the epic, rather than in the backlog,
grew the epic from 10 planned tasks to 72 (§1).

| | Count |
| --- | --- |
| Tasks (retrospective excluded) | 71: 9 planned, 62 added during execution |
| Closed with a merged PR | 66 |
| Closed with no PR | 5: the deployment and validation tasks, two already fixed on `develop`, one filed in error (closed not planned) |
| PRs merged | 58: `.github` 2, `vergil-claude-plugin` 36, `vergil-tooling` 20 (seven PRs closed two or three tasks each) |
| Repos touched | 3: `.github`, `vergil-claude-plugin`, `vergil-tooling` |
| Releases cut by the human in the implementation window | `vergil-claude-plugin` v2.1.99 – v2.1.107 (9) and `vergil-tooling` v2.1.354 – v2.1.360 (7). The fleet shares these releases, so they also carry work from other epics. |
| Security advisories from the design reviews | 6, each handed on to a task: GHSA-ghjf-6p9g-7qmh, GHSA-v3q7-vrc6-45xm, GHSA-2xh8-3xq3-v5x4, GHSA-pr2w-ghpx-x498, GHSA-gqpx-rxm4-4hv7, GHSA-q4m6-4h8h-qqh4 |
| Token savings | **unknown**: token metrics (vergil-project/.github#1599) were out of scope |

### PRs

**.github** (2 PRs)

| PR | Merged (UTC) | Closes | What it did |
| --- | --- | --- | --- |
| vergil-project/.github#1855 | Fri 27 Nov, 20:24 | #1824 | docs(epic-1823): publish the spec and plan for model-tiering |
| vergil-project/.github#1867 | Sat 28 Nov, 16:57 | #1866 | docs(epic-1823): record the validation pass's added tasks in the plan |

**vergil-claude-plugin** (36 PRs)

| PR | Merged (UTC) | Closes | What it did |
| --- | --- | --- | --- |
| vergil-project/vergil-claude-plugin#1438 | Fri 27 Nov, 20:54 | #1430 | feat(agents): add the task-runner and implementer agents, the agent model guard and the model map |
| vergil-project/vergil-claude-plugin#1440 | Fri 27 Nov, 21:04 | #1431 | feat(hooks): refuse task runs not dispatched as vergil:task-runner, and dispatch every task run as one in epic-implement |
| vergil-project/vergil-claude-plugin#1439 | Fri 27 Nov, 21:07 | #1432 | docs(issue-implement): hand every tracked-file change to the implementer writer |
| vergil-project/vergil-claude-plugin#1447 | Fri 27 Nov, 21:22 | #1433 | docs(merge-review): route merge-review's fix step and pr-watch's fixes through the writer under an issue-implement driver |
| vergil-project/vergil-claude-plugin#1448 | Fri 27 Nov, 21:29 | #1434 | docs(skills): name the model of every other helper dispatch, and pin design-review delegates to Opus |
| vergil-project/vergil-claude-plugin#1469 | Sat 28 Nov, 12:47 | #1467, #1468 | fix(hooks): guard writer models and off-form task-run descriptions |
| vergil-project/vergil-claude-plugin#1475 | Sat 28 Nov, 13:30 | #1472, #1473 | fix(hooks): narrow the task-dispatch guard's issue rule and refuse any off-form task-runner description |
| vergil-project/vergil-claude-plugin#1476 | Sat 28 Nov, 13:42 | #1466 | docs(issue-implement): catch driver-written tracked changes before merge review |
| vergil-project/vergil-claude-plugin#1485 | Sat 28 Nov, 16:57 | #1483 | fix(implementer): keep the writer inside the change it is given |
| vergil-project/vergil-claude-plugin#1487 | Sat 28 Nov, 17:04 | #1486 | fix(issue-implement): create the writer-commits ledger directory at mode 700 |
| vergil-project/vergil-claude-plugin#1489 | Sat 28 Nov, 17:08 | #1480 | feat(merge-review): a review that did not read the whole diff cannot close eligible |
| vergil-project/vergil-claude-plugin#1491 | Sat 28 Nov, 17:09 | #1481, #1482, #1484 | fix(skills): tighten three task-runner rules from the model-tiering validation pass |
| vergil-project/vergil-claude-plugin#1494 | Sat 28 Nov, 17:14 | #1490 | fix(hoshin): create the screen terms directory at mode 700 |
| vergil-project/vergil-claude-plugin#1495 | Sat 28 Nov, 17:15 | #1488 | fix(agents): make the merge reviewer's reply shape unmissable |
| vergil-project/vergil-claude-plugin#1499 | Sat 28 Nov, 17:24 | #1497 | docs(doctrine): list the hoshin state directory in section 1.5 |
| vergil-project/vergil-claude-plugin#1506 | Sat 28 Nov, 17:37 | #1498 | fix(agents): count the merge reviewer's diff lines as wc -l does |
| vergil-project/vergil-claude-plugin#1520 | Sat 28 Nov, 19:42 | #1510 | fix(skills): diagnose a stale agent definition mid-session and state the compatibility rule |
| vergil-project/vergil-claude-plugin#1524 | Sat 28 Nov, 19:52 | #1515 | fix(merge-review): accept the Read phantom line in the coverage check |
| vergil-project/vergil-claude-plugin#1531 | Sat 28 Nov, 20:19 | #1527 | docs(models): note the release order for a paired protocol change |
| vergil-project/vergil-claude-plugin#1540 | Sat 28 Nov, 21:18 | #1533, #1536 | fix(agents): finish background work before the final reply, and make the writer's fixup and note rules mechanical |
| vergil-project/vergil-claude-plugin#1542 | Sat 28 Nov, 21:39 | #1537, #1541 | fix(skills): account for driver rebase commits and read merged PR comments with --pr |
| vergil-project/vergil-claude-plugin#1547 | Sat 28 Nov, 22:56 | #1528 | docs(merge-review): end the one-release acceptance of the old Diff read form |
| vergil-project/vergil-claude-plugin#1550 | Sat 28 Nov, 23:05 | #1519 | fix(release): turn on the reload-plugins reminder |
| vergil-project/vergil-claude-plugin#1554 | Sun 29 Nov, 01:11 | #1534 | docs(merge-review): say vrg-ruling respond marks open-request.json |
| vergil-project/vergil-claude-plugin#1555 | Sun 29 Nov, 08:15 | #1507 | docs(state-dir): create the hoshin and design-review state directories with vrg-state-dir |
| vergil-project/vergil-claude-plugin#1557 | Sun 29 Nov, 08:20 | #1552 | fix(skills): run vrg-submit-pr in a subshell so the shell keeps its exit status |
| vergil-project/vergil-claude-plugin#1559 | Sun 29 Nov, 08:29 | #1556 | fix(skills): draft a scope change when a ruling changes the prescribed approach |
| vergil-project/vergil-claude-plugin#1564 | Sun 29 Nov, 08:58 | #1532, #1548 | fix(skills): keep long gates in the foreground and make the ledger and non-review IDs explicit |
| vergil-project/vergil-claude-plugin#1565 | Sun 29 Nov, 09:02 | #1563 | feat(epic-implement): add a run watchdog for a stalled dispatched run |
| vergil-project/vergil-claude-plugin#1568 | Sun 29 Nov, 09:10 | #1567 | docs(epic-implement): name the run watchdog's transcript layout |
| vergil-project/vergil-claude-plugin#1569 | Sun 29 Nov, 09:11 | #1566 | fix(skills): keep a task run's shell in the main clone |
| vergil-project/vergil-claude-plugin#1572 | Sun 29 Nov, 09:26 | #1571 | docs(epic-implement): say how the watchdog finds the runner ID and project directory |
| vergil-project/vergil-claude-plugin#1574 | Sun 29 Nov, 09:36 | #1558 | docs(doctrine): create the design-review state directory with vrg-state-dir |
| vergil-project/vergil-claude-plugin#1582 | Sun 29 Nov, 10:16 | #1570 | docs: use vrg-writer-ledger and vrg-non-review-item in the writer and watch skills |
| vergil-project/vergil-claude-plugin#1589 | Sun 29 Nov, 14:24 | #1586 | docs(merge-reviewer): read a diff split into diff_parts |
| vergil-project/vergil-claude-plugin#1591 | Sun 29 Nov, 14:39 | #1437 | docs: bring the site docs up to the model-tiering epic |

**vergil-tooling** (20 PRs)

| PR | Merged (UTC) | Closes | What it did |
| --- | --- | --- | --- |
| vergil-project/vergil-tooling#5412 | Sat 28 Nov, 14:11 | #5403 | test(pr-workflow): pin the writer-commits ledger's cleanup in batch-extract and report-ready |
| vergil-project/vergil-tooling#5439 | Sat 28 Nov, 18:25 | #5426 | feat(state-dir): vrg-state-dir takes the hoshin and design-review kinds |
| vergil-project/vergil-tooling#5441 | Sat 28 Nov, 18:26 | #5425 | feat(finalize-pr): run from the main clone when launched from a linked worktree |
| vergil-project/vergil-tooling#5436 | Sat 28 Nov, 18:33 | #5423 | feat(merge-review): require a full read of the diff in the request and the result check |
| vergil-project/vergil-tooling#5452 | Sat 28 Nov, 19:54 | #5434 | feat(release): remind the human to reload Claude Code plugins after a plugin release |
| vergil-project/vergil-tooling#5454 | Sat 28 Nov, 20:18 | #5430, #5431 | fix(git): pin that a failed git.run raises and retry a fetch's ref-lock race |
| vergil-project/vergil-tooling#5459 | Sat 28 Nov, 20:33 | #5444 | fix(config): reject a non-bool [publish].release or [publish].docs |
| vergil-project/vergil-tooling#5462 | Sat 28 Nov, 20:43 | #5442 | fix(ruling): mark the merge-review request answered when respond posts |
| vergil-project/vergil-tooling#5466 | Sat 28 Nov, 20:58 | #5457 | fix(tooling-install): retry the git fetch ref-lock race at the remaining raw fetches |
| vergil-project/vergil-tooling#5470 | Sat 28 Nov, 21:14 | #5463 | fix(config): reject a non-boolean [ci].integration-tests |
| vergil-project/vergil-tooling#5475 | Sat 28 Nov, 21:27 | #5445 | fix(merge-review): make rule 11 implement the through-line protocol |
| vergil-project/vergil-tooling#5476 | Sat 28 Nov, 21:41 | #5474 | fix(repo-init): read the adopted vergil.toml's [ci] and [publish] booleans strictly |
| vergil-project/vergil-tooling#5482 | Sat 28 Nov, 22:07 | #5477 | fix(repo-init): stop vrg-repo-init with a message, not a traceback, on a bad rendered config |
| vergil-project/vergil-tooling#5488 | Sat 28 Nov, 23:23 | #5487 | fix(submit): print the cd out of a removed launch worktree |
| vergil-project/vergil-tooling#5489 | Sun 29 Nov, 01:13 | #5460 | fix(merge-review): refuse the old diff read form in rule 11 |
| vergil-project/vergil-tooling#5492 | Sun 29 Nov, 08:37 | #5490 | feat(state-dir): let vrg-state-dir create the design-review planning issue directory without a round |
| vergil-project/vergil-tooling#5500 | Sun 29 Nov, 09:31 | #5493 | feat(issue-implement): add vrg-writer-ledger and vrg-non-review-item |
| vergil-project/vergil-tooling#5502 | Sun 29 Nov, 09:36 | #5498 | docs(worktree-convention): keep the shell in the main clone in the agent prompt contract |
| vergil-project/vergil-tooling#5510 | Sun 29 Nov, 10:09 | #5505 | feat(merge-review): tolerate and record leading prose before the result block |
| vergil-project/vergil-tooling#5525 | Sun 29 Nov, 13:59 | #5514 | docs: bring the guide, reference and docstrings in line with current tooling behaviour |

## 1. How the plan evolved

**Wave 1 went as planned.** Tasks 2 to 5 merged on Friday evening in the
plan's order, the human cut the release (Task 6), and every pin was in
place within about an hour of the spec and plan merging. Two parts of the
design were settled in planning, not in execution. The alignment round
dropped the writer's command gate (A1.2). It had assumed a Haiku writer
could not be trusted to follow its instructions, and the human chose to
watch that in practice instead. And the documentation review was made to
depend on the validation task, so the docs would describe the final setup.

**The validation pass changed the shape of the epic.** Task 7
(vergil-project/vergil-claude-plugin#1436) needed transcripts from after
the release. Reading them showed that every pin held, but also that agents
had missed rules under the new split. Twice a task runner wrote a change
itself instead of through the writer. Some task runs used descriptions
outside the four forms. A Haiku writer wrote beyond the change it was
given. Merge reviews closed `eligible` after reading only part of a large
diff.

The human ruled that every bug this pass found is fixed in the epic, not
sent to the backlog, and that the epic stays open until they are fixed.
The plan's Evolution log records the first two rounds of these tasks
(2026-11-28).

**The rule was read without limit.** Each further session of
`epic-implement` read more transcripts and found more misses. Task runs and
merge reviews raised follow-ups of their own, and the driver recommended
"file it" for most of them. Many of those follow-ups were general fleet
hardening, not model-tiering:

- strict reading of `vergil.toml` booleans;
- `repo_init` error handling;
- `git fetch` ref-lock races in releases;
- the release re-arm sweep.

They were still filed under this epic as `model-tiering:` bugs. The
epic's follow-up numbering reached 140 before the human stopped it.

**Scope freeze (2026-11-29).** The human said what the ruling had meant:
fix the bugs that the model-tiering change caused. They froze the epic's
scope. Six unstarted tasks moved to the ad-hoc queues:

- vergil-project/vergil-tooling#5516, #5517 and #5519;
- vergil-project/vergil-claude-plugin#1580, #1585 and #1587.

Two tasks that were nearly done were to finish here as out of scope,
vergil-project/vergil-tooling#5511 and #5513. In the end both left the
epic: #5513 closed after it moved, and #5511 is still open in the
vergil-tooling ad-hoc queue. The epic closed with the documentation review,
its tooling half (vergil-project/vergil-tooling#5514), one last
reviewer-protocol fix (vergil-project/vergil-claude-plugin#1586) and this
retrospective. This PR adds the freeze to the plan's Evolution log.

**The documentation review** found most of its items already fixed by the
tasks that followed them. A first, mistaken dispatch told the sweep to
file no per-repo task, applying the freeze. The human corrected it: the
freeze covered bug follow-ups, not the sweep's normal per-repo doc tasks.
The re-run swept `vergil-tooling`, `docs`, `.github` and five more repos.
It found nothing left to file: the tooling items had landed in
vergil-project/vergil-tooling#5514.

## 2. Lessons learned

- **Pins are cheap and they held.** Agent-definition pins, the model guard
  and the dispatch hook worked the first time in real transcripts. No task
  run was found on the wrong model. Mechanical enforcement worked;
  rules written as prose alone were what failed.
- **Read real transcripts, and bound what reading them can add.** Reading
  transcripts was the most productive check in the epic: it found real rule
  misses that no test would catch. But an open-ended "fix what you find
  here" turned one validation task into 62 added tasks. Next time the
  validation task needs a scope line: misses caused by this change are fixed
  here, and everything else goes to the ad-hoc queues by default.
- **The driver should not default to "file it".** The driver recommended
  filing most follow-ups under the epic. Together with stopping the run on
  every writer note (a design choice of #1482 and #1536), this produced
  about 140 human rulings over two days. The default recommendation should
  be the ad-hoc queue. A writer note that only describes its own change
  should be accepted by the driver, as the freeze now says.
- **Dispatch prompts can undo a design.** Several prompts told the task
  runner that a `Beyond the issue:` item stops the run "only if it goes
  beyond the issue". That invited the runner to classify the item, which
  #1536's design forbids. The fault was in the prompts, not the runner.
  The same session also applied the freeze to the documentation sweep,
  which it did not cover. Prompts are part of the design and need the same
  care.
- **Paired protocol lines need a release order.** When a skill and a
  vergil-tooling check share a protocol line (`Diff read:`), the order of
  the two releases decides whether merge reviews work in between. Four
  things now cover it:
  - the one-release compatibility rule (#1510);
  - the release-order note in the model map (#1527);
  - the reload reminder after a plugin release (#5434, #1519);
  - the clean-up tasks that end each one-release acceptance (#1528, #5460).
- **A trust boundary can blind a reviewer.** The merge reviewer sees only
  the human's own comments, so a change that a ruling directed reads to it
  as out of scope. That is the price of the trust boundary, and it was kept
  (follow-up 102). The scope-change path (#1556) puts such a ruling where
  the reviewer can see it. The documentation review hit the same gap once
  more (R1 on #1437).

## 3. Compromises and tradeoffs

- **The writer stays on Haiku without a decisive verdict.** Evidence
  against it gathered during the epic:
  - the writer rule was skipped twice;
  - out-of-scope writes;
  - a result block missing, and one malformed (`Implementimer result:
    green`);
  - `stuck` results that the Sonnet retry fixed.

  The human chose to keep the pin for now (follow-up 11) and judge it from
  later transcripts. The driver's checks and its one Sonnet retry are what
  make this safe, and they cost a second dispatch when they fire.
- **The re-entry path is not verified.** No re-entry on a task's PR
  happened during the validation, so the model map records the re-entry
  path and the escalation pin as not verified (spec §8, A2.2).
- **The dispatch hook has known limits.**
  - It cannot tell the writer's first try from its retry, so a driver could
    skip Haiku by always "retrying". This is a known limit that will not be
    fixed (follow-up 6).
  - A `general-purpose` dispatch with a full `owner/repo#N` ref stays
    refused, at the cost of occasional friction (follow-up 10).
- **One-release compatibility code.** Each paired protocol change carries
  an old-form acceptance for one release, which has to be removed by a
  later task. Two such clean-ups shipped here (#1528, #5460).
- **Out-of-scope work counted here.** Many of the 62 added tasks were
  general fleet hardening, by the human's reading at the freeze. No task
  was classified one by one, so the exact share is unknown. They improved the fleet but make this
  epic's record harder to read, and they used human attention the epic did
  not plan for.

## 4. New problems and opportunities

**The unaddressed-findings sweep.** It read the 71 tasks other than this
one, their 58 merged PRs, the epic issue and the planning issue, all
through the trust layer. No comment was skipped as untrusted, and no read
failed.

- The planning issue's review rounds accepted every finding but two, and
  both rejections give a reason (A1.9, and A2.5 repeating it). Its one
  item outside the spec is in intake as
  vergil-project/vergil-claude-plugin#1429.
- Every `Awaiting a ruling` item on the epic and its tasks has a ruling.
- The sweep raised 11 candidates. Six were already done or tracked. The
  human ruled on the other five at the retrospective: one filed, four
  dropped.

| # | Candidate (source) | Outcome |
| --- | --- | --- |
| 1 | Where a fixture run's `Plan task:` key comes from, and where off-form task-run descriptions came from (#1437 sweep item, #1468) | **Found, addressed.** The #1437 sweep found the example correct, since `epic-create` adds the key. `epic-implement` now forbids free-form task-run descriptions. |
| 2 | Reword the pre-report-ready checklist sentence in `issue-implement` (#1437 sweep item) | **Found, addressed.** It was already reworded on `develop`. |
| 3 | The driver confirms a writer has fully stopped before accepting its result (#1533) | **Found, addressed** by PR #1540: `issue-implement`'s "Background work" section. |
| 4 | Batch fixup dispatches name their target (#1536 ruling, part 5) | **Found, addressed** by PR #1540: `merge-review` and `pr-watch`. |
| 5 | The re-entry path is not verified (#1436) | **Found:** recorded in the model map as not verified (§3). |
| 6 | Make `report-ready` refuse notes that read as open questions (#1482) | **Dropped** by the human: superseded by #1536's `Beyond the issue:` field. |
| 7 | Decide the writer's Haiku pin from the evidence in §3 (#1483) | **Filed** on the human's approval: vergil-project/.github#1907, a planning item. |
| 8 | Two `vrg-validate` runs overlapping in one worktree left a stray `.coverage.*` file (#1483) | **Dropped** by the human: covered by #1533 (the writer's background work finishes before its result) and #1532 (long gates in the foreground). |
| 9 | Whether the reviewer's "never count the N+1 line" instruction and the check's N+1 acceptance should agree (#1546) | **Dropped** by the human: superseded by the through-line form (#1515, #5445). |
| 10 | A merge-review record says `not-eligible (result-malformed)` after a retry the human ruled for has passed (#5423, #5426, #5430) | **Dropped** by the human: the record keeps the stopped outcome on purpose, and its notes explain the retry. |
| 11 | vergil-project/vergil-tooling#5511, out of scope and still open | **Found:** vergil-project/vergil-tooling#5511, in the vergil-tooling ad-hoc queue. |

## 5. What's next

Spec §7's wave-2 roadmap, recorded in the model map. The human ruled on
each candidate at the retrospective. Three became planning items, and the
writer's pin (§4, item 7) joined them as a fourth:

| Candidate | Decision |
| --- | --- |
| 1. **Approach B**: a pipeline of pinned phases for `issue-implement`, the human's preferred end state | **Filed:** vergil-project/.github#1904 |
| 2. **`issue-deploy` and `issue-validate`**: move their mechanical steps to Haiku | **Dropped:** these tasks are rare, so the saving is small, and they touch live systems |
| 3. **`pr-watch`**: separate the wait-and-report loop from diagnosis | **Dropped:** waiting mostly sits in a blocking `vrg-pr-await`, so the saving is likely small |
| 4. **`fixture-run`**: move its filing to a pinned agent or a forked skill | **Filed:** vergil-project/.github#1905 |
| 5. **Human-run skills judged below Opus**: split off the parts that need no conversation | **Filed:** vergil-project/.github#1906 |
| 6. **`epic-implement`**: run its orchestration in a pinned subagent | **Dropped:** its gates and rulings need the human, and its mistakes in this epic were judgment errors that a smaller model would make worse. Approach B (#1904) weighs orchestration changes. |
| The writer's Haiku pin (§4, item 7) | **Filed:** vergil-project/.github#1907 |
