# task-run-triage — retrospective

- **Epic:** vergil-project/.github#1919
- **Spec:** [`spec.md`](spec.md)
- **Plan:** [`plan.md`](plan.md), with its `## Evolution during execution` log
- **Planning issue:** vergil-project/.github#1918

## Span

| Window | Start | End | Elapsed |
| --- | --- | --- | --- |
| Whole epic | Sun 29 Nov 2026, 19:57 UTC | Tue 1 Dec 2026, 00:22 UTC | 1 d 4 h 24 min |
| Planning | Sun 29 Nov 2026, 19:55 UTC | Mon 30 Nov 2026, 14:10 UTC | 18 h 15 min |
| Implementation | Mon 30 Nov 2026, 14:10 UTC | Tue 1 Dec 2026, 00:20 UTC | 10 h 10 min |

Every task after the spec and plan was filed, worked and closed on 30 Nov
and in the first half hour of 1 Dec.

## 0. At a glance

The epic set out to make a task run stop for the human only on genuine
judgment calls. Its driver sorts each writer note into a tier:

- **Tier A (conformance)** is accepted and recorded.
- **Tier B (settled by the spec, the plan or the engineering principles)**
  is decided by the driver with a citation and recorded.
- **Tier C (judgment)** goes to the human with a recommendation, and every
  Tier C item at a gate is answered in one reply.

Every new record is a schema-validated JSON machine record, read by tools
that report each task's settled state and tally. Because the merge reviewer
now judges scope against the spec and plan, the epic also added a guard: a
published spec or plan of an open epic cannot change on any merge path
without a human approval.

All of it shipped as planned, in three releases, and the closing validation
confirmed the new protocol on a real run. That run was the documentation
review, which recorded five Tier A items and no stop. The run exercised
Tier A only (§3).

| | Count |
| --- | --- |
| Tasks (retrospective excluded) | 24: 21 planned (Tasks 1–20 and the documentation review), 3 added (plan Evolution entries) |
| Closed with a merged PR | 19, by 16 PRs (one PR closed the four-task group G1) |
| Closed by an operational result | 5: deployments vergil-actions#1484, vergil-tooling#5581, vergil-claude-plugin#1609; validations vergil-tooling#5582, vergil-claude-plugin#1611 |
| PRs merged | 16: `.github` 5, `vergil-tooling` 8, `vergil-actions` 1, `vergil-claude-plugin` 2 |
| Repos touched | 4: `.github`, `vergil-tooling`, `vergil-actions`, `vergil-claude-plugin` |
| Releases that carry the epic | `vergil-tooling` v2.1.363 (30 Nov 20:09), `vergil-actions` v2.1.103 (30 Nov 21:29, the rolling `v2.1` tag), `vergil-claude-plugin` v2.1.109 (1 Dec 00:04) |
| Follow-ups filed from the session | 3: vergil-project/.github#1958, #1961 (intake), #1969 (under this epic, done) |

### PRs

| PR | Merged (UTC) | Closes | What it did |
| --- | --- | --- | --- |
| vergil-project/.github#1944 | Mon 30 Nov, 14:10 | #1920 | Added the spec and plan |
| vergil-project/.github#1946 | Mon 30 Nov, 16:21 | #1945 | Plan Evolution entry: `machine_record.py` split into a payload layer and a comment-record layer |
| vergil-project/.github#1947 | Mon 30 Nov, 16:33 | #1937 | Granted the CI quality job `issues: read` (Task 11) |
| vergil-project/vergil-tooling#5584 | Mon 30 Nov, 16:48 | #5573 | `vrg-engineering-principles` and the merge-review request's `engineering_principles` field (Task 5) |
| vergil-project/vergil-tooling#5585 | Mon 30 Nov, 17:16 | #5574 | `vrg-design-sources`, and `vrg-epic-docs set` restricted to the fixed design paths (Task 6) |
| vergil-project/.github#1949 | Mon 30 Nov, 17:34 | #1948 | Plan Evolution entry: citations are written in plain ASCII |
| vergil-project/vergil-tooling#5586 | Mon 30 Nov, 17:42 | #5575 | Tiered `vrg-non-review-item post` and the machine-record format (Task 2) |
| vergil-project/vergil-tooling#5588 | Mon 30 Nov, 18:21 | #5576 | Per-kind finding counts in the merge review's closing comment (Task 3) |
| vergil-project/vergil-tooling#5589 | Mon 30 Nov, 18:40 | #5578 | The design-source guard library and the human-run `vrg-design-approval` (Task 7) |
| vergil-project/vergil-tooling#5590 | Mon 30 Nov, 19:11 | #5577 | `vrg-non-review-item status` and `tally` (Task 4) |
| vergil-project/vergil-tooling#5591 | Mon 30 Nov, 19:16 | #5580 | The daily agent merge audit reports unapproved design-source changes (Task 9) |
| vergil-project/vergil-tooling#5592 | Mon 30 Nov, 19:47 | #5579 | The guard on every head that can merge, and `vrg-design-guard` (Task 8) |
| vergil-project/vergil-actions#1493 | Mon 30 Nov, 21:21 | #1483 | The `design-guard` CI job, asserted by `quality / evidence` (Task 10) |
| vergil-project/vergil-claude-plugin#1620 | Mon 30 Nov, 23:58 | #1605, #1606, #1607, #1608 | Group G1: doctrine §1.7, the writer, the driver's triage, the merge reviewer's scope and gate, the one-reply gate and the retrospective roll-up (Tasks 15–18) |
| vergil-project/.github#1970 | Tue 1 Dec, 00:08 | #1969 | Plan Evolution entry: each run posts its own `Human ruling:` lines |
| vergil-project/vergil-claude-plugin#1624 | Tue 1 Dec, 00:20 | #1610 | Documentation review: the tiers, the driver ruling, the tally and the guard in the plugin's site docs |

### Triage

From `vrg-non-review-item tally --issue <ref> --json`, run for each task on
1 Dec 2026. Every task except #1610 ran before the triage release, so most
of its items are legacy comments or untiered items, and no recommendation
was recorded for a ruling to match.

| Task | A | B | C | Untiered | Legacy | Out of scope | Defect | Accept | Fix | Decline | Dismiss | File | Matched |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| .github#1920 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| .github#1937 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0/0 |
| .github#1945 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| .github#1948 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| .github#1969 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-actions#1483 | unknown | unknown | unknown | unknown | unknown | unknown | unknown | unknown | unknown | unknown | unknown | unknown | unknown |
| vergil-actions#1484 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-claude-plugin#1605 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-claude-plugin#1606 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-claude-plugin#1607 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-claude-plugin#1608 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0/0 |
| vergil-claude-plugin#1609 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-claude-plugin#1610 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-claude-plugin#1611 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-tooling#5573 (partial) | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-tooling#5574 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 5 | 1 | 0 | 0 | 0 | 0/0 |
| vergil-tooling#5575 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 12 | 2 | 0 | 1 | 0 | 0/0 |
| vergil-tooling#5576 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 3 | 2 | 1 | 0 | 0 | 0/0 |
| vergil-tooling#5577 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0/0 |
| vergil-tooling#5578 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 10 | 3 | 0 | 0 | 0 | 0/0 |
| vergil-tooling#5579 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 8 | 1 | 0 | 0 | 0 | 0/0 |
| vergil-tooling#5580 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-tooling#5581 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-tooling#5582 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| **Total** (23 of 24 tasks) | **5** | **0** | **0** | **6** | **15** | **0** | **1** | **46** | **11** | **1** | **1** | **0** | **0/0** (no rate) |

Two rows are not complete:

- **vergil-actions#1483 is unknown.** `tally` exits 1 with no output. Its
  item N0.1 carries two `fix` rulings, because the human's second scope
  change corrected the first, and the tool refuses an item with more than
  one ruling. This is vergil-project/.github#1958 (§4).
- **vergil-tooling#5573 is partial.** `tally` prints its counts and exits 1,
  because one ruling line (comment 7285022061, `Human ruling: N0.1 accept:
  …`) does not have the form the tool reads. That ruling is counted nowhere.

## 1. How the plan evolved

The plan's task list held: all 21 planned tasks shipped as filed, in the
planned order, with no task dropped or split. Three things changed, each
recorded as a dated entry in the plan's Evolution log and carried by its
own small `.github` task.

**The machine-record module grew a payload layer** (#1945, before Task 2
was dispatched). A follow-on epic (vergil-project/.github#1942) plans to
move the fleet's parsed-text state to versioned JSON records, and it needs
the payload without the comment envelope. So `machine_record.py` became a
schema registry and payload codec, with the comment-record layer on top of
it. Each kind's schema is registered by the module that owns the kind.
Nothing else changed.

**Citations stayed in plain ASCII** (#1948, from a ruling on Task 2). The
plan's test example wrote a spec citation with the section sign, which the
ruling tools' plain-text rule refuses. The human kept the rule and changed
the citation form to `section 5.1`.

**The gate stopped posting ruling lines itself** (#1969, from the human's
scope change on Task 18). As planned, the main session would have posted
every `Human ruling:` line from the one reply at the gate. That would mark
an item settled before its fix exists. Each run now posts its own lines
once it has carried the rulings out. The same scope change had already
shipped in G1's PR, so the Evolution entry recorded it after the fact.

Two plan risks played out as written:

- **The guard shipped before the wider reviewer scope.** The tooling
  release came first, then the CI job and its release, then G1. The
  `design-guard` job's own PR could pass only after the tooling release,
  exactly as the delivery table had argued.
- **Group G1 shipped as one batch and one PR**, so no release carried a
  driver that settles items under a doctrine or a reviewer that does not
  accept them.

The CI job's token scope was decided twice. Task 10's writer flagged that
the `design-guard` job had no `permissions:` block. The human first ruled
to pin `contents: read` and `issues: read` on the job. In a reusable
workflow, a job cannot request a permission its caller does not grant, and
the pinned block made the CI run end in `startup_failure`. A second scope
change reverted to the plan's design, in which the job uses its caller's
grant. That is why Task 11, the `issues: read` grant in this repo's CI, was
needed at all.

## 2. Lessons learned

- **Most of the epic's own rulings were the kind the epic removes.** Before
  the plugin release, the tooling tasks alone carried 40 `accept` rulings
  and 10 `fix` rulings across eight tasks. Each was a stop for the human.
  The first run after the release, the documentation review, recorded five
  notes and stopped for none of them. That is one run and Tier A only, so
  it is a direction, not a measurement. The tally exists so the next
  epics can measure it.
- **A correctable ruling needs a recorded way to be corrected.** The
  `permissions:` reversal on #1483 was a sound decision made in the right
  order. But the record format had no way to say "this ruling replaces
  that one", so the task's status and tally can no longer be read. Records
  that tools read need a supersede path from the start, not after the
  first correction.
- **Read records strictly, and check what was written before the reader
  existed.** The tally refuses a ruling line it cannot parse, and that
  refusal surfaced a line written hours before the reader shipped (#5573).
  Failing loudly was right. A one-off check of the epic's own past records
  against the new reader, before the retrospective, would have found it
  sooner.
- **Check a validation's procedure against who can run it.** Task 14
  assumed the agent could commit in a scratch worktree of `.github` for a
  vergil-tooling issue. The wrappers refuse that, so the human ran the
  four host steps and the agent verified their output. The CI leg was
  human-attested by design and worked as written.
- **Small Evolution tasks were cheap and kept the plan honest.** Each of
  the three Evolution entries took a few minutes as its own PR. Each left
  a citable authority for a change that would otherwise have lived only
  in a session.

## 3. Compromises and tradeoffs

- **The closing validation exercised Tier A only.** Task 20's acceptance
  needs at least one Tier A or B item, and the documentation review
  recorded five Tier A items. No Tier B citation and no Tier C stop under
  the new gate has been seen on a real run yet. The tally will show the
  first ones as they come.
- **Two tasks' tallies cannot be read in full** (§0, Triage). The epic
  ships the reader, but this epic's own roll-up is incomplete until
  #1958 lands. The malformed line on #5573 cannot be edited after the
  fact.
- **The matched-recommendation rate is 0/0.** No task in this epic posted
  a recommendation that a human ruling could match, so the rate tells
  nothing yet.
- **The `design-guard` job uses its caller's token scope**, so its
  read-only behaviour depends on each caller granting read-only
  permissions. This was ruled on #1483; the docs no longer claim more than
  holds.
- **The tally line's wording is deliberate but awkward**: it says
  `(1 records)`. The spec's example line chose that form, and the tests
  pin it.
- **Known limitations accepted by ruling, with no issue filed:**
  - `--post` re-reads the comment stream up to three times on a failure
    (#5577 N0.2).
  - Why some submit tests pass without one patch was not established
    (#5579 N0.9).
  - One reviewer suggestion was declined (#5576 N0.6).

## 4. New problems and opportunities

**Unaddressed-findings sweep.** I swept 24 tasks, the epic issue and the
planning issue, and read the 16 merged PRs:

- Every `Awaiting a ruling` item has a closing ruling, and every `fix`
  ruling was carried out.
- No item was filed without a ruling.
- The PRs carry no review comments.
- Every finding of the planning issue's design reviews was accepted, or
  rejected or discarded with a stated reason.
- `vrg-issue-read` skipped no untrusted content.

What the epic surfaced, and where each item went:

- **`status` and `tally` cannot read a superseded ruling** (F1).
  **Filed:** vergil-project/.github#1958, open. It also blocks
  vergil-actions#1483's row of the Triage table.
- **A validation task in one repo cannot run a commit-per-step procedure
  in a scratch worktree of another repo** (F2). **Filed:**
  vergil-project/.github#1961, open.
- **The gate's ruling lines** (F3). **Filed and done:**
  vergil-project/.github#1969, closed by vergil-project/.github#1970.
- **The malformed ruling line on vergil-tooling#5573.** **Dropped** by the
  human. The line was written before the tally tool shipped, it cannot be
  edited, and the tool already reports it loudly.
- **A design-review round marker defect**, seen twice on the planning
  issue. **Found:** vergil-project/vergil-claude-plugin#1037, open.
- **Security-class findings raised in this sweep:** 1, recorded on the
  human's ruling and tracked by vergil-project/.github#1971.

**Opportunities.** The tally gives later epics a per-task record of how
often a run stopped and why. Over a few epics, it can show whether the
tier rules need tightening or loosening. The machine-record module is the
base for vergil-project/.github#1942.

## 5. What's next

- **vergil-project/.github#1942**, the follow-on epic that moves the
  fleet's parsed-text state to versioned JSON records on top of
  `machine_record.py`. Background is in vergil-project/.github#1941, and
  the fleet direction in vergil-project/.github#1932.
- **vergil-project/.github#1958 and #1961**, in intake.
- The first real Tier B citation and Tier C one-reply gate will come from
  the next epic's runs. Their tally lines are the check.
