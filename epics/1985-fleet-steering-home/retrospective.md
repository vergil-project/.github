# fleet-steering-home — retrospective

- **Epic:** vergil-project/.github#1985
- **Spec:** [`spec.md`](spec.md)
- **Plan:** [`plan.md`](plan.md) (it has no `## Evolution during execution`
  log; §1 is drawn from the task and planning issue records instead)
- **Planning issue:** vergil-project/.github#1984

## Span

| Window | Start | End | Elapsed |
| --- | --- | --- | --- |
| Whole epic | Wed 2 Dec 2026, 13:40 UTC | Fri 4 Dec 2026, 14:58 UTC | 2 d 1 h 18 min |
| Planning | Wed 2 Dec 2026, 13:32 UTC | Wed 2 Dec 2026, 19:44 UTC | 6 h 11 min |
| Implementation | Wed 2 Dec 2026, 19:43 UTC | Fri 4 Dec 2026, 14:58 UTC | 1 d 19 h 14 min |

The implementation window runs from the spec-and-plan PR to the last docs
PR. The seven code and docs PRs of the build itself all merged on
Fri 4 Dec 2026 between 12:30 and 14:58 UTC (2 h 28 min).

## 0. At a glance

Fleet sessions start in the org's `.github` repo, so Claude Code loads only
`.github`'s CLAUDE.md, and the steering each member repo writes in its own
CLAUDE.md (everything outside the managed template) reached no agent working
in that repo. The epic set out to deliver that text mechanically, leaving the
CLAUDE.md files, the template and its sync unchanged. It shipped as planned:
`vrg-repo-steering` in vergil-tooling cuts a repo's own text from its merged
CLAUDE.md; the plugin's `guard-task-dispatch` hook appends it to every
task-run and writer prompt and denies a dispatch it cannot serve; and the
merge-review request carries it as `repo_steering`, which the reviewer judges
against. A live validation confirmed the exact text reached a task run, a
writer and a merge-review request.

### Work delivered

| PR | Task | What it did | +/− |
| --- | --- | --- | --- |
| vergil-project/.github#2001 | #1986 (1) | Published the spec and plan | +999/−0 |
| vergil-project/vergil-tooling#5699 | #5654 (2a) | Added `vrg-repo-steering`: a repo's own steering at a committed revision | +487/−0 |
| vergil-project/vergil-tooling#5708 | #5657 (3) | Carried the task repo's steering as `repo_steering` in the merge-review request | +89/−2 |
| vergil-project/vergil-tooling#5710 | #5656 (2b) | Added the dispatch mode: projects root, clone lookup, fleet check, deadline, framed block | +737/−32 |
| vergil-project/vergil-claude-plugin#1705 | #1646 (4) | Made the batch task-run description forms name their repo | +73/−29 |
| vergil-project/vergil-claude-plugin#1716 | #1648 (6) | Had the merge reviewer judge changes against `repo_steering` | +12/−1 |
| vergil-project/vergil-claude-plugin#1718 | #1647 (5) | Appended the steering to task-run and writer prompts through `updatedInput` | +464/−25 |
| vergil-project/vergil-claude-plugin#1727 | #1726 (doc sibling) | Documented steering delivery in `steering-audit` and the plugin site docs | +43/−3 |
| vergil-project/vergil-tooling#5736 | #5663 (doc review) | Added the steering-delivery section to the Claude config ownership guide | +54/−0 |

- **Repos touched:** vergil-project/.github, vergil-project/vergil-tooling,
  vergil-project/vergil-claude-plugin.
- **Tasks:** 13 (12 closed before this retrospective, plus this one):
  6 code, 2 deployment, 1 validation, the docs task, the documentation-review
  bookend, its spawned plugin sibling and the retrospective.
- **PRs:** 9 merged before this one.
- **Releases:** vergil-tooling
  [v2.1.372](https://github.com/vergil-project/vergil-tooling/releases/tag/v2.1.372)
  (Tasks 2a, 2b, 3) and vergil-claude-plugin
  [v2.1.115](https://github.com/vergil-project/vergil-claude-plugin/releases/tag/v2.1.115)
  (Tasks 4, 5, 6), both on 4 Dec 2026, in that order.

### Triage

| Task | A | B | C | Untiered | Legacy | Out-of-scope | Defect | Accept | Fix | Decline | Dismiss | File | Matched |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| vergil-project/.github#1986 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-tooling#5654 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-tooling#5656 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-tooling#5657 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-claude-plugin#1646 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1/1 |
| vergil-project/vergil-claude-plugin#1647 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-claude-plugin#1648 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-tooling#5660 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-claude-plugin#1651 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-tooling#5662 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-tooling#5663 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1/1 |
| vergil-project/vergil-claude-plugin#1726 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1/1 |
| **Total** | **8** | **3** | **3** | **0** | **0** | **0** | **0** | **1** | **0** | **0** | **2** | **0** | **3/3 (100%)** |

Every merge review of the epic (nine PRs) passed with no findings.

## 1. How the plan evolved

The plan held. Every task in the delivery table was built in its planned
repo, in its planned order, and no task was added, dropped or re-scoped,
apart from the documentation review's plugin sibling (#1726), which the plan
foresaw. The plan carried no evolution log because nothing called for one;
the deviations below are small and come from the task records.

- **The design moved during planning, not during the build.** Six design
  review rounds (spec pushback 3, plan pushback 2, alignment 1) reshaped the
  approach before a line was written. The largest changes: the projects
  root became one physical-path rule from `CLAUDE_PROJECT_DIR` on every
  platform, after the first version would have refused every member-repo
  dispatch on a cloud VM (S1.1, S2.1, S2.2); the hook never fetches and reads
  `origin/develop` as it stands (S2.4, with S3.1's staleness concern
  rejected on reasoning); a repo without template markers is refused, with
  catch-up issues filed outside the epic (S3.2, P2.3, A1.1); and the
  deadline moved out of a hand-rolled watchdog in the hook into the tooling
  command, bounded by `signal.alarm` alone (P1.3, P2.1).
- **The hook got stricter than its issue.** Task 5 (#1647) also denies any
  writer dispatch whose description is not `Write <owner>/<repo>#<N>`, and
  any repo owner or name of `.` or `..`. Four existing tests that allowed
  off-form writer descriptions now expect a deny. The documentation sibling
  (#1726) then checked every writer dispatch description in the plugin and
  found all already conformed.
- **The driver wrote the security-labelled code itself.** Tasks 2b (#5656)
  and 3 (#5657) were written by the task-run driver rather than the Haiku
  writer, as the security-labelled task rule directs.
- **The decision form was settled by the build.** The spec left open whether
  the hook needed `permissionDecision: "allow"` alongside `updatedInput`.
  Task 5 set no decision, and Task 9 recorded that form on the installed
  hook.
- **One validation step was skipped on a wrong premise.** Task 9's refusal
  step (step 5) was recorded as skipped because a search for open catch-up
  issues returned none. The search was limited to `vergil-project`, while all
  nine catch-up issues live in other orgs and are still open. A re-run of
  the step at retrospective time
  (`vrg-repo-steering --task-repo mq-rest-admin-project/mq-rest-admin-go`)
  exited 4 with the expected message, so the refusal path works; the gap
  was in the validation, not the feature (§4).

## 2. Lessons learned

- **Heavy design review paid for a clean build.** Six rounds and about six
  hours of planning found the cloud VM breakage, a live check that could
  never pass inside the validation container (P1.1), a timeout that would
  have failed open, and an unclean lookup-error path (P1.2). The build then
  merged nine PRs with zero merge-review findings, and the whole code
  window was under two and a half hours. Same next time for anything that
  touches dispatch or fail-closed behaviour.
- **Gating on a release record enforces release order without a
  coordinated release.** Blocking Tasks 5 and 6 on the tooling deployment
  (Task 7), not on the tooling code tasks, meant no plugin release could
  ship the hook ahead of the command it calls. Reuse this pattern whenever
  one repo's release must precede another's.
- **A "none found" in a validation needs its search scope checked.** Task
  9 skipped a step because a trusted search found nothing, but it searched
  the wrong org. A validation that records a skip should state where it
  looked and why that is where the items live; a plan that names the items
  (the catch-up list did) should have the run check them by ref.
- **A validation run's own success is only as good as the gate's exit
  code.** The Task 2b run found `vrg-container-run -- vrg-validate` exiting
  0 with failed stages (F1), now vergil-project/vergil-tooling#5717. Until
  that is understood, "validate passed" means less than it says.
- **Some test surfaces sit outside the container gate.** The plugin's
  `register.test.tsx` runs only under `claude plugin test`, which the
  container cannot run, so Task 4 traced its label by hand (accepted).

## 3. Compromises & tradeoffs

- **Production workflow only.** Ad-hoc work, a skill run directly in the
  main session on a member-repo task, and coordinated-release runs get no
  member-repo steering, by design (spec §4). The ownership guide states it.
  The cost is that the steering is not universal; the reasoning is that
  those paths already run under human and agent scrutiny.
- **Steering may lag the latest merge.** The hook reads the main clone's
  `origin/develop` without fetching (S2.4, S3.1). A steering change that
  must take effect at once has to be pushed through, and the clone fetched,
  as part of its own work.
- **Unmaintained repos are refused, not served.** Every managed repo
  without template markers has its task runs and writers refused until its
  CLAUDE.md catches up. The nine catch-up issues are all still open, so
  those repos cannot run epic tasks today. That was accepted because none
  has seen work in months.
- **A hand trace stood in for one test run.** Task 4's
  `register.test.tsx` change was not run (N0.3, accepted).
- **A stricter writer-description rule landed without its own issue.** It
  was reviewed in Task 5's merge review and checked by the doc sibling, but
  it was scope the issue did not ask for.

## 4. New problems & opportunities

- **`vrg-validate` can exit 0 when a stage fails** (F1, raised by the Task
  2b run): filed as vergil-project/vergil-tooling#5717 on the human's
  ruling. Open.
- **Catch-up issues for repos without template markers:** filed by design
  at planning, all open: mq-rest-admin-project/mq-rest-admin-common#237,
  mq-rest-admin-project/mq-rest-admin-dev-environment#181,
  mq-rest-admin-project/mq-rest-admin-go#333,
  mq-rest-admin-project/mq-rest-admin-python#537,
  mq-rest-admin-project/mq-rest-admin-rust#132, diogenes-project/diogenes#251,
  mq-rest-admin-project/.github#63, diogenes-project/.github#25 and
  vergils-nemesis/.github#36.
- **Intake raised during design:** vergil-project/.github#1989 (cloud VM
  clone layout) is open; vergil-project/.github#1990 (engineering principles
  from one published file) is closed.
- **Security advisories:** six were tracked by the epic's tasks
  (GHSA-2pmv-q8q5-66gr, GHSA-mxrr-m6h5-vqgj, GHSA-3gf9-h7x7-frw6,
  GHSA-2vrr-3x86-hgr3, GHSA-rpf5-579h-rq7x, GHSA-qqjr-7pgj-jpx2); five
  closed when their tasks did. GHSA-qqjr-7pgj-jpx2 was still a draft after
  both its tracking tasks had closed as completed; it was closed at this
  retrospective on the human's ruling. The cause is that nothing syncs
  security records when a task with no PR (a validation or deployment)
  closes: filed as vergil-project/.github#2056.

**Unaddressed-findings sweep.** 12 tasks swept (every child but this one),
plus the epic issue and the planning issue, all through the trust layer; no
untrusted item was skipped. Every `Awaiting a ruling` item has a closing
ruling (#1646 N0.3 accept; #1726 N0.2 dismiss; #5663 N0.1 dismiss; epic F1
file, with vergil-project/vergil-tooling#5717 existing). Every design review
finding on #1984 was accepted into the spec or plan, or rejected with its
reason. The merged PRs carry no review comments. Untracked problems:

- **U1 — Task 9's refusal step skipped on a wrong search scope.**
  Dropped by the human: the step was re-run at this retrospective and
  exited 4 as expected, and the lesson is recorded in §2; an issue would
  track only a one-off validation run.
- **U2 — A planning discard noted that a writer dispatched from a
  main-session `issue-implement` still gets the steering, and that the docs
  could say so.** Dropped by the human: it is harmless, and the ownership
  guide already says out-of-band drivers get none.

## 5. What's next

- vergil-project/.github#2056 — sync security records when a task with no
  PR closes.
- vergil-project/vergil-tooling#5717 — why `vrg-validate` can exit 0 with a
  failed stage.
- vergil-project/.github#1989 — the cloud VM clone layout; the feature must
  keep working after it changes (spec §4).
- The nine catch-up issues above, worked out of band if and when their
  repos see work again.
- Factoring the template out of CLAUDE.md, named as later work in spec §4;
  a search found no issue tracking it (the nearest is
  vergil-project/.github#1927, on the template's engineering principles).
