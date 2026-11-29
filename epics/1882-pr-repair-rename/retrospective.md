# pr-repair-rename — retrospective

- **Epic:** vergil-project/.github#1882
- **Spec:** [`spec.md`](spec.md)
- **Plan:** [`plan.md`](plan.md), with its `## Evolution during execution` log
- **Planning issue:** vergil-project/vergil-claude-plugin#1214

## Span

| Window | Start | End | Elapsed |
| --- | --- | --- | --- |
| Whole epic | Sun 29 Nov 2026, 08:39 UTC | Sun 29 Nov 2026, 18:37 UTC | 9 h 57 min |
| Planning | Fri 20 Nov 2026, 00:15 UTC | Sun 29 Nov 2026, 09:43 UTC | 9 d 9 h 28 min |
| Implementation | Sun 29 Nov 2026, 09:41 UTC | Sun 29 Nov 2026, 18:36 UTC | 8 h 55 min |

The planning issue started as an intake idea on 20 Nov and was sized on
23 Nov. The `epic-create` run itself took about an hour, from
08:39 to 09:43 UTC on 29 Nov.

## 0. At a glance

The epic set out to rename the plugin skill `pr-watch` to `pr-repair`
(`/vergil:pr-repair`). It also set out to rewrite every reference that
called the skill the PR's watcher so that it says what the skill is for:
repairing a submitted PR that did not merge. Watching a submitted PR is
`vrg-finalize-pr`'s job. All of this shipped as planned. There was one
rename task per repo (plugin, tooling, docs), one task for the open epics'
documents, and a documentation review that reworded the last watcher
framing in the plugin. There is no `pr-watch` stub, and the skill's steps
and guards are unchanged. On the date of this retrospective, a grep of
`origin/develop` in `vergil-claude-plugin`, `vergil-tooling` and `docs`
finds no `pr-watch` outside history.

| | Count |
| --- | --- |
| Tasks (retrospective excluded) | 6, all planned, none added |
| Closed with a merged PR | 6 |
| PRs merged | 6: `.github` 2, `vergil-claude-plugin` 2, `vergil-tooling` 1, `docs` 1 |
| Repos touched | 4: `.github`, `vergil-claude-plugin`, `vergil-tooling`, `docs` |
| Releases cut in the implementation window | **none**. The latest releases (`vergil-claude-plugin` v2.1.107, `vergil-tooling` v2.1.360) predate the rename PRs. Each repo's next ordinary release ships the change (§3). |
| Open issues commented with the new name | 7 (Task 5) |
| Design-review findings | 19 raised, 19 accepted (spec pushback 2 rounds, plan pushback 2, alignment 1) |
| Merge-review findings | 1 defect, fixed (documentation review) |

### PRs

| PR | Merged (UTC) | Closes | What it did |
| --- | --- | --- | --- |
| vergil-project/.github#1896 | Sun 29 Nov, 09:41 | #1883 | docs(epic-1882): add the spec and plan for renaming pr-watch to pr-repair |
| vergil-project/.github#1908 | Sun 29 Nov, 15:03 | #1893 | docs(epics): name the pr-repair skill in open epics' documents (epic #1818's plan and spec), and comment the new name on 7 open issues |
| vergil-project/vergil-claude-plugin#1594 | Sun 29 Nov, 15:11 | #1575 | refactor(skills): rename the pr-watch skill to pr-repair (16 files: the skill, 6 other skills, README, site docs, hook test) |
| vergil-project/docs#215 | Sun 29 Nov, 15:10 | #212 | docs(tools-and-skills): name the pr-repair skill |
| vergil-project/vergil-tooling#5535 | Sun 29 Nov, 15:21 | #5503 | refactor(pr-repair): rename the pr-watch skill to pr-repair in the tooling's text (status notes, help, docstrings, tests, site docs) |
| vergil-project/vergil-claude-plugin#1597 | Sun 29 Nov, 18:36 | #1576 | docs(skills): reword the remaining watcher framing around pr-repair (documentation review) |

## 1. How the plan evolved

The plan held. All six tasks shipped as filed, with no task added and no
change of approach. What changed was the timing around the start
condition.

**Planning reshaped the idea before any task was filed.** The intake
sizing assumed a `pr-watch` alias, ordered plugin-then-tooling releases
and a later alias-removal task. The brainstorm found that no tool prints
`/vergil:pr-watch` any more (vergil-project/vergil-claude-plugin#1213 had
closed), so the releases needed no order. The human chose a clean rename
with no stub. The design reviews then widened the scope in three ways.
Spec pushback S2.1 turned a rename into a rename plus a reframing. S2.2
added a fourth task for the open epics' documents. Plan pushback P1.4
added comments on open issues whose bodies name the skill. Alignment A1.1
caught that epic #1823 was still editing `skills/pr-watch/SKILL.md`, so
the human set a start condition: implement only once #1823 closes.

**The start condition was waived, withdrawn and waived again within 32
minutes.** At 14:26 UTC #1823's code tasks were closed and the human
waived the condition. A minute later they withdrew the waiver, because the
documentation review of #1823 still touched the skill's docs. The four
task runs were stopped before they made any change. At 14:58, with that
review merged, the human waived the condition a second time. The four
rename PRs merged between 15:03 and 15:21, and #1823 closed at 15:05. As
a result, Task 5 ran while #1823 was still open for two more minutes and
treated #1823's documents as history, as the waiver said.

**The documentation review found what the phrase list could not.** The
plan said that a phrase list lags the prose. The review proved it: it
reworded seven more lines of watcher framing in `epic-implement` and the
site skills index. Its merge review then caught one more, a trigger
sentence that still said "fixed or watched".

## 2. Lessons learned

- **For a reframing rename, the rename is the easy part.** The four rename
  PRs landed in 18 minutes. Nearly all the design-review findings were
  about framing: P1.1 (high), P2.1 and S2.1. So were the documentation
  review's whole diff and its one merge-review defect. Next time, plan
  the framing sweep as the main work and the name change as the
  mechanical part.
- **A grep is a floor, not proof, for wording.** The completeness grep
  was exact and stayed clean in every repo. The framing grep needed two
  repair rounds in planning and still missed eight lines. The plan's rule
  that "whoever runs it also reads each line that names `pr-repair`" was
  the part that worked. Keep that rule for any wording change.
- **A start condition keyed to another epic's closure is coarse.** What
  mattered was whether #1823's remaining tasks still touched the skill's
  files, not whether its epic issue was closed. Because the condition was
  stated at the epic level, the human had to reason it out by hand twice,
  which produced the waive, withdraw and waive sequence. Next time, state
  the dependency as the specific tasks that must land first.
- **Most of the elapsed time was gates, not work.** Of the 9 h 57 min
  epic, about 5 h 17 min was spent waiting on the start condition (09:41
  to 14:58). Another 3 h 4 min was spent waiting on the documentation
  review's one ruling (15:28 to 18:32). The hands-on work was about an
  hour of planning, about 20 minutes of renames and a few minutes of
  review fixes.
- **The design reviews paid for themselves.** Without S2.2, epic #1818's
  plan would still tell a future task to run `pr-watch`. Without P1.4,
  seven open issues would name a skill that no longer exists. Without
  A1.1, #1823's last work could have brought the old name back after the
  sweep.

## 3. Compromises and tradeoffs

- **No stub, so a typed `/vergil:pr-watch` fails.** Once the plugin
  release ships, the old command gets "unknown skill". The human chose
  this over a stub and a later removal task (spec §6).
- **The rename is merged but not released.** On the date of this
  retrospective, the installed plugin (v2.1.107) still ships `pr-watch`.
  The skill that drove this retrospective still told the agent to run
  `pr-watch` on a PR that does not merge. Until both the plugin and tooling
  releases are out, the `vrg-repo-status` notes and the installed skills
  can name different skills. Spec §7.5 accepted this window of stale
  wording. Releases are a human action.
- **Some "watch" wording is kept on purpose:**
  - The description keeps "watch", "monitor" and "babysit" as trigger
    phrases, so the skill still fires when the human says "watch the PR".
  - The `## Monitor & reconcile` heading keeps its text, so its anchors
    resolve.
  - The README and site rows still say the skill waits on `vrg-pr-await`
    "until it auto-merges". Those rows lead with repair, which the plan
    allows.
  - The "Submit and watch to the merge" heading and the
    `finalize_watch`, `FinalizeWatchError` and `LockWatchError` names
    describe `vrg-finalize-pr`'s wait, not the skill. They were left as
    they are by ruling.
- **History keeps the old name.** Closed epics' documents (about 200 lines
  across 17 closed epics in `.github`), release notes, changelogs,
  pre-epic design documents, one recorded test fixture and the bodies of
  the 7 open issues still say `pr-watch`. The issues carry a comment
  giving the new name instead.
- **The documentation review's cross-repo checks were not recorded on its
  issue.** Its issue and PR record only the plugin fix. The completeness
  grep, the framing grep and the open-issue search were re-run for this
  retrospective against `origin/develop` in all four repos and came back
  clean. The open-issue search finds the same 7 issues Task 5 commented
  on, so none is new.

## 4. New problems and opportunities

**Unaddressed-findings sweep.** I swept six tasks, the epic issue and the
planning issue:

- Each of the four `Awaiting a ruling` items (one each on docs#212,
  vergil-claude-plugin#1575, vergil-tooling#5503 and
  vergil-claude-plugin#1576) has a closing `accept` ruling.
- All 19 design-review findings were accepted into the spec or plan.
- The one merge-review defect was fixed.
- None of the six PRs has a review comment.
- No item on a task was filed without a ruling.

Two candidates came out of the sweep:

- **`vrg-state-dir` refused design-review directories for a planning issue
  outside the docs repo**, so every design-review round created its
  directory by hand. **Found:** vergil-project/vergil-tooling#5496, closed
  (fixed) on 29 Nov.
- **A start condition stated as "after epic X closes"** (§2) forced a
  manual judgement call twice in one afternoon. The lesson is that
  `epic-create` should state a cross-epic dependency as the specific tasks
  that must land first, not as the other epic's closure. **Found:** the
  human ruled to file it, and the search found vergil-project/.github#1630
  (open), which already asks how cross-epic blockers should work. This
  epic's evidence was added there as a comment instead of filing a
  duplicate.

**Opportunities.** None new. The epic surfaced no follow-on work beyond
the releases.

## 5. What's next

- **The releases.** The next `vergil-claude-plugin` and `vergil-tooling`
  releases ship the rename, in either order. Both are human actions.
  After the plugin release, run `/reload-plugins` so sessions pick up
  `/vergil:pr-repair`.
- No follow-on epic or brainstorm.
