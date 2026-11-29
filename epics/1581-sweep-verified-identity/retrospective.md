# sweep-verified-identity — retrospective

- **Epic:** vergil-project/.github#1581
- **Spec:** [`spec.md`](spec.md) · **Plan:** [`plan.md`](plan.md), with its
  [Evolution during execution](plan.md#evolution-during-execution) log
- **Planning issue:** vergil-project/vergil-tooling#3796
- **Retrospective task:** vergil-project/.github#1583

**Span:**

| Window | Start | End | Elapsed |
| --- | --- | --- | --- |
| Whole epic | Tue 24 Nov 2026, 00:22 UTC | Sun 29 Nov 2026, 15:06 UTC | 5 d 14 h 44 min |
| Planning | Wed 28 Oct 2026, 16:00 UTC | Sun 29 Nov 2026, 08:18 UTC | 31 d 16 h 18 min |
| Implementation | Sat 28 Nov 2026, 21:58 UTC | Sun 29 Nov 2026, 15:06 UTC | 17 h 8 min |

The whole-epic window ends when the last child other than this
retrospective closed (vergil-project/vergil-tooling#5100, the documentation
review). The implementation window runs from the first merged PR after the
spec-and-plan PR (vergil-project/.github#1876, the rebase) to the last one
(vergil-project/vergil-tooling#5533). The planning issue was opened as an
intake item a month before the epic, and closed only on 29 Nov. Between the
spec merging on 24 Nov and the rebase on 28 Nov, the epic waited in the
queue.

## 0. At a glance

**What we set out to do:** authorize the scheduled epic sweep's write path,
`vrg-epic-audit --close`, by the verified automation identity rather than an
environment flag. The work also added one shared, fail-closed agent-identity
check to `identity_mode` for vergil-project/.github#593 to build on. It was to
roll out in a fixed order across every configured org: the workflow change and
its release, then the tooling gate and its release, then a live validation,
and last the flag's removal from the workflow.

**What shipped:** all of it, in the planned order. `vrg-epic-audit --close`
now admits only the verified automation identity, or a human outside GitHub
Actions with no agent signal. `identity_mode.agent_indicated()` is there
for #593 to adopt. `VRG_EPIC_SWEEP` is read by no code and set by no workflow, and
`vrg-security-record list --details` refuses under GitHub Actions.
mnemosys-project gained an epic sweep, so all four configured orgs run one.
Each was validated green, first on the released workflow change, then on the
released gate, then without the flag. The epic was the first planned
development epic to run end to end under the agent-submit boundary of
vergil-project/.github#1384. The agent submitted and merged every PR after the
spec, workflow-file changes included. The human's steps were three releases,
one pair of setup checks, a scope change, three sets of sweep dispatches and
four sets of rulings.

| | |
| --- | --- |
| **Tasks** | 13 closed, plus this retrospective. The plan's 11, plus 2 added during execution (the rebase and a plan record) and 1 documentation task the sweep spawned |
| **PRs** | 9 merged, plus this retrospective's. The human submitted 1 (the spec and plan); the agent submitted the other 8 |
| **Repos touched** | 5: in vergil-project, `.github`, `docs`, vergil-actions and vergil-tooling; in mnemosys-project, `.github` |
| **Releases named by the epic's tasks** | vergil-actions v2.1.100 (Task 3) and v2.1.101 (Task 7); vergil-tooling v2.1.360 (Task 5's precondition) |

### Work delivered

| Task | Issue | PR | What it did | Merged | Submitted by |
| --- | --- | --- | --- | --- | --- |
| 1 | vergil-project/.github#1582 | vergil-project/.github#1614 | Spec and plan | 2026-11-24 | human |
| 1b (N0.1) | vergil-project/.github#1875 | vergil-project/.github#1876 | Spec, plan and task bodies rebased onto agent-submitted PRs | 2026-11-28 | agent |
| 2b | mnemosys-project/.github#131 | mnemosys-project/.github#137 | The org's epic-sweep caller | 2026-11-28 | agent |
| 2 | vergil-project/vergil-actions#1422 | vergil-project/vergil-actions#1466 | The reconcile step passes `VRG_AUTOMATION_APP` | 2026-11-28 | agent |
| 4 | vergil-project/vergil-tooling#5133 | vergil-project/vergil-tooling#5501 | The shared agent check and the verified-identity `--close` gate | 2026-11-29 | agent |
| 6 | vergil-project/vergil-actions#1425 | vergil-project/vergil-actions#1470 | `VRG_EPIC_SWEEP` retired from the workflow | 2026-11-29 | agent |
| plan record | vergil-project/.github#1899 | vergil-project/.github#1900 | The execution changes in the plan's Evolution log | 2026-11-29 | agent |
| doc task | vergil-project/docs#213 | vergil-project/docs#214 | The org docs describe the gate as shipped | 2026-11-29 | agent |
| 8 | vergil-project/vergil-tooling#5100 | vergil-project/vergil-tooling#5533 | vergil-tooling's docs swept for the new gate | 2026-11-29 | agent |

The operational tasks, each recorded as `Outcome: SUCCESS`:

| Task | Issue | What it confirmed | Closed |
| --- | --- | --- | --- |
| 3a | vergil-project/vergil-actions#1423 | Every org's sweep active; the human's setup checks, under the narrowed acceptance (§1) | 2026-11-29 |
| 3 | vergil-project/vergil-actions#1424 | v2.1.100 carries Task 2; a green sweep in all four orgs | 2026-11-29 |
| 5 | vergil-project/vergil-tooling#5134 | v2.1.360 carries Task 4; each org's sweep passes `--close` as automation | 2026-11-29 |
| 7 | vergil-project/vergil-actions#1426 | v2.1.101 carries Task 6; no `VRG_EPIC_SWEEP` in any org's reconcile step | 2026-11-29 |

## 1. How the plan evolved

The plan was written on 24 Nov, while vergil-project/.github#1384 was still
moving the agent permission boundary. It expected the human to push and submit
every workflow-touching PR (Tasks 2, 2b and 6). By the time work started on
28 Nov, #1384 had shipped: the agent submits its own PRs, and the user App
holds `workflows: write`. Only Task 1, the spec and plan, had shipped, so the
epic began with a rebase (Task 1b, ruling N0.1 on the epic). The rebase edited
the spec, the plan and five task bodies in place, as epic 1609 did for its
rebase onto #1384, and logged it as the first Evolution entry. Besides the
boundary, the rebase caught four changes on the ground since planning:

- mq-rest-admin-project's sweep, disabled at planning time, was running again.
- Epic vergil-project/.github#1494 had added a per-job check that the App token
  verifies.
- Task 4's first step, making the suite hermetic for `GITHUB_ACTIONS`, had
  already landed in vergil-project/vergil-tooling#5279.
- Task 4's test line numbers had drifted.

The task list itself did not change. What changed was who did each step:
every PR became the agent's, and the human's part shrank to the releases and
the setup checks.

The second change came from live data. The human's `vrg-trusted-authors
app-secrets` run for Task 3a found findings in one configured org, one that
was outside #1384's scope and carries its accepted risk. That org's sweep was
green and passed the token verification, so it did not block this epic. By
ruling N0.2, the human narrowed Task 3a's acceptance with a scope change on
vergil-project/vergil-actions#1423. That org's findings were counted rather
than fixed, and are tracked in mq-rest-admin-project/.github#61. The plan
record (vergil-project/.github#1899) logged this and one smaller correction:
the plan said Task 6 edits the workflow page's "Behavior step 3", but the flag
was in item 4 of that list.

The documentation sweep found one page outside vergil-tooling that still
called `--close` human-gated, in the org docs, and spawned
vergil-project/docs#213 for it. Nothing else changed: the gate, the rollout
order and the validation steps ran as planned.

## 2. Lessons learned

- **Rebase a plan before its first task when the ground has moved.** One
  short task, seven minutes from filing to merge, removed every PR
  handoff from the plan. It also caught three changes the plan would have
  tripped on: a done step, stale line numbers and a re-enabled workflow. A
  plan written during another epic that changes the same boundary should
  expect this, and check that epic's state before execution starts.
- **The live checks earned their place.** The two setup checks and the
  per-org validation runs found what no document did: the state of an
  out-of-scope org. The plan said "every configured org, none excluded" but
  did not reconcile that with an earlier epic's accepted risk for some of
  those orgs. Next time, a plan that sets a fleet-wide acceptance should list
  any accepted risk it inherits.
- **Reference code by search, not by line or step number.** Both plan
  corrections were positional: line numbers that drifted, and a step number
  that was an item number. The rebase replaced the line numbers with the
  `vrg-git grep` that finds the tests, which held up.
- **The human's dispatch step saves the most time.** The agent cannot start
  a workflow (`vrg-gh` refuses `workflow run`), so each validation would have
  waited up to a day for every org's schedule. The human's three loops of four
  dispatches kept all four releases and their validations inside one day.
- **The non-review stop fires on small notes.** Three runs stopped for a
  ruling on items the writer flagged as beyond the issue. All six items were
  ruled accept or dismiss, and none changed a branch. The stop is cheap and
  safe, but most of its cost was the human's round trip.
- **Host capacity is an epic risk.** Task 6 stopped once because the 48 GB
  agent VM disk was full. Per-branch validation images from many parallel
  sessions filled it, and `vrg-container-cache prune` could free none of
  them: each had a live branch or a running container. Clearing caches by
  hand bought time. The human then doubled the VM disk to 96 GB.

## 3. Compromises & tradeoffs

- **Task 3a was accepted with one org's findings open.** The spec's goal of
  every configured org passing the tooling's setup checks was met for three
  orgs. The fourth was accepted under #1384's existing ruling, and its fix is
  a separate, private item (mq-rest-admin-project/.github#61). Fixing it
  mid-epic would have meant renovating that org's App-key setup with its
  cross-org callers unchecked.
- **The validation showed the gate, not a close.** Tasks 3, 5 and 7 confirmed
  that each sweep passed the `--close` gate as the verified automation
  identity and finished green. Task 3's runs found no drift to close. No run
  is recorded as closing an issue under the new gate, so that path rests on
  the unit tests and the daily sweep that follows.
- **The plan was edited in place after Task 1 shipped.** The append-only rule
  freezes a plan once its first task ships. Task 1 was the plan itself, so the
  rebase followed epic 1609's precedent: the plan was edited in place before
  any implementation task started, and the rebase was recorded as an Evolution
  entry.
- **mnemosys-project/.github was searched, not read, in the documentation
  sweep.** A code search found no stale text there. The agent did not read its
  files directly.

## 4. New problems & opportunities

**The unaddressed-findings sweep** read 13 tasks, the epic and the planning
issue through the trust layer, with no comment skipped. It also read the 9
merged PRs, none of which had a review comment. Every `Awaiting a ruling` item
has a closing ruling, and the one security item was recorded. The planning
issue's 22 review findings were all accepted. Its two items outside the spec
were folded into Task 4, or handed to vergil-project/.github#593 by the posted
hand-off comment.

Raised during execution:

| Problem | Outcome |
| --- | --- |
| One configured org's App keys are not set up as in the others (security: 1 finding, ruled `record`) | **Filed:** mq-rest-admin-project/.github#61, with a private advisory |
| mnemosys-project's new sweep has not yet started on its schedule: every run since it was added was dispatched by hand | **Filed:** mnemosys-project/.github#138, an intake item to confirm the schedule fires (related: vergil-project/.github#1603, the run watcher) |
| No validation run closed an issue under the new gate (§3) | **Dropped** by the human: the gate's authorization is what the epic changed, the close code is unchanged, and a failed sweep reaches the operations queue under vergil-project/.github#1494 |
| The VM's image store filled with per-branch images that prune cannot free | **Found:** vergil-project/.github#235 (accumulating side-effect data); the disk itself was doubled |
| The merge reviewer's `Diff read` count runs one line past the patch, normalised in every review | **Found:** vergil-project/vergil-claude-plugin#1498 |

## 5. What's next

- vergil-project/.github#593, the wider identity-mode review, can now adopt
  `identity_mode.agent_indicated()`. The planning issue's hand-off comment on
  #593 names the inline copies of the fail-closed check to move onto it.
- mq-rest-admin-project/.github#61: bring that org's automation App setup in
  line with the other orgs.
