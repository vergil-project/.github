# epic-visuals — retrospective

- **Epic:** vergil-project/.github#2053
- **Spec:** [`spec.md`](spec.md)
- **Plan:** [`plan.md`](plan.md), with its `## Evolution during execution`
  log
- **Planning issue:** vergil-project/.github#2052

**Span:**

| Window | Start | End | Elapsed |
| --- | --- | --- | --- |
| Whole epic | Fri 4 Dec 2026, 14:56 UTC | Wed 9 Dec 2026, 16:50 UTC | 5 d 1 h 53 min |
| Planning | Fri 4 Dec 2026, 14:54 UTC | Tue 8 Dec 2026, 11:59 UTC | 3 d 21 h 5 min |
| Implementation | Tue 8 Dec 2026, 11:59 UTC | Wed 9 Dec 2026, 16:50 UTC | 1 d 4 h 50 min |

The whole epic runs from the epic issue's creation to the last task closing
(this retrospective excluded). Implementation runs from the first task PR
merged (the spec and plan, vergil-project/.github#2079) to the last
(vergil-project/vergil-vm#480).

## 0. At a glance

We set out to make visuals a deliberate, habitual part of the epic workflow
rather than something left to a skill's trigger heuristics: two tiers
(Mermaid inline, D2 committed with its rendered SVG), a `vrg-diagram`
command, a convention with a shared style and templates, Mermaid rendering
on every Vergil docs site, `epic-create` producing a context diagram and a
generated task graph by default, and a published Vergil architecture
diagram. All of it shipped. A pinned D2 0.10.1 is in the base container
image; `vrg-diagram render` and `vrg-diagram task-graph` are in
vergil-tooling v2.1.379, with the visuals convention, shared D2 style and
six templates on its docs site; `epic-create` and `epic-rebase` produce and
keep visuals from vergil-claude-plugin v2.1.117; the six docs sites and the
repo-init template load one pinned Mermaid runtime from byte-identical
overrides; the architecture diagram is on the `docs` site; and epic #1996
carries the Forgejo Mermaid size requirement.

### Work delivered

| PR | Task | What it did |
| --- | --- | --- |
| vergil-project/.github#2079 | 1 | Spec and plan for the epic |
| vergil-project/vergil-containers#1112 | 2 | Pinned D2 0.10.1 binary in the base image, with an invariant check |
| vergil-project/vergil-containers#1116 | added | Unblocked the vergil-containers release's image gate (vergil-project/vergil-containers#1115) |
| vergil-project/vergil-tooling#5824 | 5 | `vrg-diagram render` |
| vergil-project/vergil-tooling#5827 | 6 | The delivery-table format and `vrg-diagram task-graph` |
| vergil-project/vergil-tooling#5767 | 7 | Mermaid fence and pinned runtime in the repo-init template and the tooling site |
| vergil-project/vergil-tooling#5829 | 8 | Visuals convention, shared D2 style and templates |
| vergil-project/docs#235 | 11a | Mermaid fence and pinned runtime on the `docs` site |
| vergil-project/vergil-vm#475 | 11b | The same on the vergil-vm site |
| vergil-project/vergil-containers#1111 | 11c | The same on the vergil-containers site |
| vergil-project/vergil-actions#1532 | 11d | The same on the vergil-actions site |
| vergil-project/vergil-claude-plugin#1733 | 11e | The same on the vergil-claude-plugin site |
| vergil-project/vergil-claude-plugin#1768 | 12, 13 | `epic-create` produces visuals by default; `epic-rebase` regenerates the task graph (one batch) |
| vergil-project/docs#243 | 15 | The Vergil architecture diagram, published |
| vergil-project/.github#2134 | 4 | Deleted the sample diagram; recorded the added task in the plan |
| vergil-project/.github#2080 | 16 | The Mermaid size requirement in epic #1996's plan |
| vergil-project/vergil-tooling#5837 | doc-review | Pointed the shared D2 style at the published diagram |
| vergil-project/docs#245 | doc-review | Aligned the Mermaid override with the reference layout |
| vergil-project/vergil-actions#1554 | doc-review | The same |
| vergil-project/vergil-containers#1127 | doc-review | The same |
| vergil-project/vergil-claude-plugin#1778 | doc-review | The same, and the superpowers-policy `brainstorming` row |
| vergil-project/vergil-vm#480 | doc-review | The same, and the shellcheck SC2337 fixes it needed to pass the gate |

- **Counts:** 26 tasks closed (20 planned, 1 added, 5 spawned by the
  documentation review), 22 PRs merged, 3 deployment tasks with no PR
  (Tasks 3, 9 and 14).
- **Repos touched:** 7: `.github`, `docs`, vergil-actions,
  vergil-claude-plugin, vergil-containers, vergil-tooling and vergil-vm.
- **Releases carrying the work:** vergil-containers v2.1.55, vergil-tooling
  v2.1.375 (Task 7) and v2.1.379 (Tasks 5, 6, 8), vergil-claude-plugin
  v2.1.116 (Task 11e) and v2.1.117 (Tasks 12, 13), vergil-actions v2.1.108
  (Task 11d). `docs` and vergil-vm cut no release in the span. The five
  documentation-review PRs merged after these releases and are not yet in
  one.

### Triage

| Task | A | B | C | Untiered | Legacy | Out-of-scope | Defect | Accept | Fix | Decline | Dismiss | File | Matched |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 vergil-project/.github#2054 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 2 vergil-project/vergil-containers#1107 | 3 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 3 vergil-project/vergil-containers#1108 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 4 vergil-project/.github#2076 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 5 vergil-project/vergil-tooling#5759 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 6 vergil-project/vergil-tooling#5760 | 2 | 0 | 7 | 0 | 0 | 0 | 0 | 4 | 1 | 0 | 0 | 2 | 7/7 |
| 7 vergil-project/vergil-tooling#5761 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 8 vergil-project/vergil-tooling#5762 | 3 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1/1 |
| 9 vergil-project/vergil-tooling#5763 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 11a vergil-project/docs#232 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 11b vergil-project/vergil-vm#474 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 11c vergil-project/vergil-containers#1109 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 11d vergil-project/vergil-actions#1530 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 11e vergil-project/vergil-claude-plugin#1728 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 12 vergil-project/vergil-claude-plugin#1729 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 13 vergil-project/vergil-claude-plugin#1730 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 14 vergil-project/vergil-claude-plugin#1731 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 15 vergil-project/docs#233 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1/1 |
| 16 vergil-project/.github#2077 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| added vergil-project/vergil-containers#1115 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| doc-review vergil-project/vergil-tooling#5764 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| doc-review vergil-project/docs#244 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| doc-review vergil-project/vergil-actions#1553 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| doc-review vergil-project/vergil-claude-plugin#1777 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| doc-review vergil-project/vergil-containers#1126 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| doc-review vergil-project/vergil-vm#479 | 1 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 1/2 |
| **Total** | 18 | 5 | 11 | 0 | 0 | 1 | 0 | 5 | 2 | 0 | 1 | 3 | 10/11 (90%) |

The one unmatched ruling is vergil-vm#479's N0.1: the run recommended
filing the shellcheck fix separately, and the human ruled to fix it in the
PR. The one merge-review finding (Task 4's out-of-scope R1) was ruled
`keep` through the ruling channel; it is not a non-review ruling, so it is
counted only in the out-of-scope column.

## 1. How the plan evolved

The plan's task list held: every planned task shipped as planned, in the
planned order, and no task was dropped or split. The plan changed at four
points, only one of which reached its `## Evolution during execution` log.

- **An added task to unblock a release (logged).** The vergil-containers
  release that Task 3 needed failed its image vulnerability gate on a
  newly published finding in a component every image carries, unrelated
  to this epic. On the human's ruling, vergil-project/vergil-containers#1115
  was filed under the epic and merged; the plan entry records it. The
  release then cut, but its `prod` image publish failed in a GitHub Actions
  artifact-service outage.
- **Task 3 moved to the `dev` images (not logged).** Rather than wait for
  the `prod` publish, the human moved vergil-tooling, vergil-claude-plugin,
  `docs` and `.github` onto the `dev` container images
  (`[container].prefix = "dev"`) and changed Task 3's scope on its issue: it
  verified D2 on the `dev` image `develop`'s CD publishes, not on a release.
  vergil-project/.github#2098 is the reminder to revert. This is recorded
  on Task 3's issue but not in the plan.
- **Task 4 carried the plan record (logged, by ruling).** The pending
  Evolution entry for the added task was given to Task 4's run by an epic
  status comment. Task 4's merge review, which sees only the task issue,
  flagged it as out of scope, and the human ruled `keep`.
- **The documentation review spawned five tasks (not logged).** Its sweep
  found the six `overrides/main.html` copies pinned the same runtime but in
  four different layouts, and one stale policy row; it fixed its own repo
  and spawned one doc task per other repo, as the plan allows. The vergil-vm
  one widened, by scope change, to fix shellcheck SC2337 findings that had
  turned its `develop` red outside this epic.

## 2. Lessons learned

- **The plan was right-sized and accurate.** Two spec pushback rounds, four
  plan pushback rounds and an alignment round sit in a planning window of
  almost four days, against 29 hours of implementation, and the task list
  then survived untouched. The
  long planning paid for itself; the deviations all came from outside the
  epic (a vulnerability gate, a CI outage, a toolchain change), not from
  design gaps.
- **"Identical" needs a byte check.** The plan said the six Mermaid
  overrides were to be identical to Task 7's, and the tasks ran in parallel
  from the plan text. They came out functionally equal but laid out four
  ways. Task 7 shipped a renderer for the file; pointing Tasks 11a–11e at
  its output, with a `cmp` in their acceptance, would have avoided five
  follow-up PRs.
- **Assignments must live where the reviewer looks.** Giving Task 4 the
  plan record by an epic comment worked, but the merge reviewer, which reads
  only the task issue, rightly flagged it. Next time, put such an
  assignment on the task issue as a scope change before dispatch.
- **Record every scope change in the plan's log, not only additions.**
  Task 3's move to `dev` images and the five spawned doc tasks are on their
  issues but not in the plan, so the plan alone under-reports what changed.
  The retrospective reconstructed them from the issues.
- **Release-gated epics depend on the forge's CI being up.** The one
  release on the critical path, vergil-containers', was delayed twice by
  things outside the fleet's control: a new vulnerability finding and an
  artifact-service outage. Pinning the image prefix in `vergil.toml` turned
  a hard block into a configuration switch, and
  vergil-project/.github#2098 makes that a standing mechanism.

## 3. Compromises & tradeoffs

- **The fleet runs on `dev` container images.** Task 3 was accepted on the
  `dev` image, not a released `prod` image, and four repos pin `dev` until
  vergil-project/.github#2098 reverts them. `dev` images follow every
  vergil-containers `develop` merge, so toolchain changes reach those repos
  without a release.
- **A red `develop` fixed in a doc PR.** vergil-vm's `develop` passed CD at
  af5605a on 8 December and failed `vrg-validate` on SC2337 at the same
  commit on 9 December; the cause (most likely a newer shellcheck in the
  container image) was not verified. The human chose to fix it inside the
  doc-alignment PR rather than file it, so vergil-vm#480 mixes a one-file
  docs change with 19 shell fixes and three regenerated templates.
- **No standing check on diagrams.** By design (planning round P1.1), there
  is no `vrg-validate` check that a rendered SVG matches its source or that
  a plan's task graph matches its table. The agent re-renders before
  publishing, and a stale picture shows as a diff. Cross-architecture render
  determinism is untested (P2.4, A1.1): diagrams are treated as eye candy,
  fixed if they drift.
- **The waiver is prose.** A plan or spec without a diagram carries a line
  of prose, not a machine-readable marker (P1.1 through P4.2); the absence
  of the graph markers is the only signal a tool reads.
- **`vrg-diagram` in vergil-tooling's own repo** needs `uv run`, since
  `vrg-container-run` there resolves only `vrg-validate` from the working
  tree. Task 8 rendered its templates that way; the general fix is filed.
- **Older plans keep no task graph.** Plans written before the format are
  left as they are, and the skills never convert them.

## 4. New problems & opportunities

Filed during the epic, each on the human's ruling:

- vergil-project/vergil-tooling#5825 (open): `task-graph` should refuse a
  self-block and a dependency cycle (Task 6, N0.5).
- vergil-project/vergil-tooling#5826 (open): make the `lima.py` heartbeat
  test deterministic (Task 6, N0.7).
- vergil-project/vergil-tooling#5828 (open): run every `vrg-` command
  through `uv run` in vergil-tooling's own repo (Task 8, N0.4).
- vergil-project/vergil-tooling#5774 (open): `vrg-validate`'s dev-container
  check swallows `OSError`, found outside the spec in planning round 3.
- vergil-project/.github#2098 (open): select the container image prefix
  from `vergil.toml`, and revert the `dev` pins.
- vergil-project/vergil-containers#1115 (closed): the added task; security
  findings are given here by count only, one.

**Unaddressed-findings sweep.** 26 tasks swept, with the epic issue, every
task's merged PR (no review comments on any) and the planning issue's seven
round comments. Every `Awaiting a ruling` item has a closing `Human ruling:`
line, and each `file` ruling's issue exists. Every rejected design-review
finding carries its reason. One untracked candidate was found: the
`vrg-release-record` "not-accepted" notices for the agent identity's
comments, seen on every release check this epic ran; it is already tracked
as vergil-project/.github#2128. None found untracked.

## 5. What's next

- The out-of-scope items of the spec remain open ideas, with no epic yet:
  visuals in `epic-implement` (progress against the task graph), new visuals
  in `epic-rebase`, Mermaid in the fixture and other orgs' docs sites, the
  IBM MQ lab visuals, a fleet-wide visuals sweep, and native D2 rendering
  and visual verification on Forgejo (epic #1996 carries the one Forgejo
  requirement).
- The next `epic-create` run is the first real use of the new defaults; its
  brainstorm and spec will show whether the context diagram earns its place.
