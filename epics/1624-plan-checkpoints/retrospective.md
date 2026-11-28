# plan-checkpoints — retrospective

- **Epic:** vergil-project/.github#1624
- **Spec:** [`spec.md`](spec.md)
- **Plan:** [`plan.md`](plan.md) (no `## Evolution during execution` log was needed)
- **Planning issue:** vergil-project/.github#1623

## Span

| Window | Start | End | Elapsed |
| --- | --- | --- | --- |
| Whole epic | Tue 24 Nov 2026, 20:37 UTC | Sat 28 Nov 2026, 21:17 UTC | 4 d 0 h 40 min |
| Planning | Tue 24 Nov 2026, 20:36 UTC | Tue 24 Nov 2026, 23:38 UTC | 3 h 1 min |
| Implementation | Tue 24 Nov 2026, 23:38 UTC | Sat 28 Nov 2026, 21:17 UTC | 3 d 21 h 39 min |

Almost all of the implementation window is waiting time. The spec-and-plan PR
merged on 24 Nov. The plan held the plugin tasks until epic
vergil-project/.github#1384 was finished, and #1384 closed on 25 Nov. The
plugin tasks were picked up on 28 Nov, and their two PRs merged eight minutes
apart that evening.

## 0. At a glance

We set out to bound a long `epic-implement` run's context by resetting it at
the points where a human is already involved: the plan names those points,
and `epic-implement` recommends `/clear` and a re-invocation once everything
at the gate is recorded. That is what shipped, as guidance only, in
`vergil-claude-plugin`:

- **`epic-create`** now writes a `## Reset points` section into every plan.
  Each entry is a human stop the run makes anyway, typically a release or a
  human-run deployment step, and a plan with no such stop says so in one
  line. Plan pushback and alignment rounds both check the section.
- **`epic-implement`** reads the section. It treats a release or human-run
  deployment task added in an Evolution entry as a named reset point, and
  falls back to judgment for a plan written before the section existed. It
  recommends the reset only under the whole-gate rule:
  - every item at the gate is completed and recorded;
  - no dispatched run is in flight;
  - nothing is held only in the session.

  A declined or deferred item holds the reset, and the agent names that item
  at the gate. A batch's rationale is recorded on the epic when the batch is
  dispatched, so a reset does not lose it. The reset rule does not apply in
  the `adhoc` mode, while the batching rationale does. The skill recommends
  `/clear`, never `/compact`.

### Work delivered

| Repo | PR | Task | What it did |
| --- | --- | --- | --- |
| .github | #1637 | #1625 (1) | The spec and plan. |
| vergil-claude-plugin | #1538 | #1368 (2a), #1369 (2b) | One batch PR. `epic-create` gains the Reset points section and its review check. `epic-implement` gains the reset rule, the batching rationale and the `adhoc` exclusion. Both come with site docs. |
| vergil-claude-plugin | #1539 | #1370 (doc review) | The site docs' `adhoc` paragraph now says its gate has no reset recommendation. |

- **Repos touched:** 2 (`.github`, `vergil-claude-plugin`).
- **Tasks:** 5, including the retrospective (#1629), which is closed by this
  PR.
- **PRs:** 3 merged before this one: +628 / −15 lines across 6 file changes.
- **Releases cut:** none. The latest plugin release, v2.1.104, predates
  #1538, so the change reaches installed plugins with the next ordinary
  release, which no task waited on (plan, Notes).

## 1. How the plan evolved

It barely did, and the plan needed no Evolution entry. The task list,
the order and the scope held from approval to the last merge. The plan
allowed `epic-implement` to batch 2a and 2b on its own judgment, and it did:
both edit `docs/site/docs/skills/index.md`, and one PR avoided a conflict
between two.

The plan said the epic had no reset points, because no task needed a release
or a human-run step. That held. The run stopped for the human twice, both
times for rulings, which are the judgment rule's territory:

- three non-review items on #1369, before its merge review;
- one session follow-up, F1, recorded on the epic.

Planning was busier than execution. Five review rounds raised 15 findings
and accepted all of them: spec pushback 5, 3 and 3, plan pushback 3, and
alignment 1. One of the 15 was the security finding counted in §4. They reshaped the design before any code was written:

- the reset rule became a whole-gate rule (S1.1);
- runs still in flight block a reset (S2.1);
- a declined item blocks resets until it is ruled (S3.1);
- the batching rationale is recorded at dispatch (S2.3, S3.2);
- the section was renamed Reset points so it does not collide with
  `epic-create`'s stage checkpoints (S1.5).

## 2. Lessons learned

- **Review rounds paid for themselves on a small epic.** The two
  implementation tasks passed merge review with no findings. The edge cases
  the reviews had found were already in the plan's steps and its Review
  Focus, so the builder had nothing to discover.
- **Batching one repo's two small guidance tasks worked, and it exposed a
  tooling gap.** On the second member of the batch, the merge-review request
  builder diffed against the batch base, not against the first member's
  commit. The run worked around it with a `--base` the skill forbids. Next
  time: fix the builder (F1, below) rather than rely on the workaround.
- **Faithful deviation reports cost a round-trip.** The writer reported two
  wording and layout choices (N0.1, N0.2) as non-review items for a ruling,
  and both were accepted as written. Raising them was correct under the
  doctrine. If small wording choices are to stop needing a ruling, that is a
  calibration question for the doctrine, not this epic.
- **A ruling's time needs to travel with the ruling.** When `epic-implement`
  passed the human's rulings to the resumed run, the prompt did not say when
  the human gave them. The run stamped the `Human ruling:` lines with the
  time it posted them, not the time of the human's answer that §1.7 asks for
  (filed as vergil-project/.github#1873).
- **The guidance has not been exercised yet.** This epic had no reset point
  of its own, and the plugin release that ships the change had not been cut
  when it finished. Whether the reset rule fires at the right gates, and how
  often, is still untested (see §3).

## 3. Compromises & tradeoffs

- **The #1384 precondition was stated in prose, not as `Blocked-by`**
  (P1.1). `vrg-issue-create` refuses an epic as a blocker. The human chose to
  accept tasks that could show as runnable early, since #1384 was nearly done.
  In the event #1384 closed before the tasks were picked up, so nothing ran
  early.
- **No validation or deployment task.** The change is guidance and is
  exercised by the next epic planned and run with it (spec §5). The cost is
  that its first real test happens on someone else's epic.
- **Two small parts of the plan's wording were not carried into the skills**,
  and the merge reviews noted both:
  - the plan's interface line defines a reset point as a stop "after which
    everything the run needs is durable", but `epic-create` carries only the
    shorter definition the task's scope asked for;
  - Task 2b's file list names `epic-implement`'s Notes, but no step gave
    them content, and they were not edited.
  
  See §4 for both.
- **A deliberately small first pass.** The spec defers resets with no human
  involved, an outer driver that starts fresh sessions, and automatic
  compaction during long unattended stretches. These are non-goals, to be
  tuned from experience.

## 4. New problems & opportunities

**Sweep result.** I swept 5 tasks (#1625, #1368, #1369, #1370 and the epic
issue's own comments), their 3 merged PRs, and the planning issue's 5
review-round comments. Every `Awaiting a ruling` item has a closing ruling.
Every planning finding was accepted, and every discard has its reason in the
round comment. The PRs carry no review comments.

**Security.** There was 1 security finding, raised in spec pushback round 3,
accepted and recorded as GHSA-7336-cjvv-p8mx. The advisory was handed on to
vergil-project/.github#1625.

| Item | Source | Outcome |
| --- | --- | --- |
| The documentation task `epic-create` files carries no scope, so the docs PR's merge review flagged the spec and plan as out of scope | #1625, merge review R1 | **Found:** vergil-project/vergil-claude-plugin#1402 (closed) |
| The merge-review request builder uses the batch base, not the previous member's commit, for a later batch member (F1) | epic session, #1369 | **Filed:** vergil-project/vergil-tooling#5472 (open) |
| A batch dispatched before this change has no recorded rationale to answer a batch stop from (N0.3) | #1369 | Declined by ruling: no change and no issue |
| U1: the plan's longer definition of a reset point ("after which everything the run needs is durable") is not in `epic-create` | #1368, merge review note | **Dropped** by the human: the task's scope asked for the shorter definition, and the durability conditions live in `epic-implement`'s whole-gate rule, where they act. |
| U2: Task 2b's file list names `epic-implement`'s Notes, but no step gave them content | #1369, merge review note | **Dropped** by the human: nothing was specified, and nothing is missing. |
| U3: `epic-implement`'s ruling relay carries no time of the human's answer, so a resumed run stamps `Human ruling:` lines with its own posting time | epic session | **Filed:** vergil-project/.github#1873 (intake) |

## 5. What's next

- **Tuning from experience.** The spec calls this a first pass. Which stops
  deserve a reset, and whether the judgment rule fires too often or too
  rarely, accrue as follow-up issues from the next epics that run with it.
- **The next plugin release** carries #1538 and #1539. That release is the
  fleet's ordinary one and needs no task here.
- **vergil-project/vergil-tooling#5472** (F1) brings the merge-review
  request builder into line with the skill for batch members.
- There is no follow-on brainstorm. No enabling chain is known (plan, Notes).
