# operations-review — retrospective

- **Epic:** vergil-project/.github#1954
- **Spec:** [`spec.md`](spec.md)
- **Plan:** [`plan.md`](plan.md); it has no `## Evolution during execution`
  section (§1 explains why none was needed)
- **Planning issue:** vergil-project/.github#1642

## Span

| Window | Start | End | Elapsed |
| --- | --- | --- | --- |
| Whole epic | Mon 30 Nov 2026, 18:34 UTC | Thu 3 Dec 2026, 20:44 UTC | 3 d 2 h 10 min |
| Planning | Wed 25 Nov 2026, 12:00 UTC | Mon 30 Nov 2026, 22:40 UTC | 5 d 10 h 40 min |
| Implementation | Mon 30 Nov 2026, 22:40 UTC | Thu 3 Dec 2026, 20:44 UTC | 2 d 22 h 3 min |

The planning window runs from the day the idea was filed in the planning
queue. The design work itself (`epic-create`, epic opened to docs PR merged)
ran on 30 Nov from 18:34 to 22:40 UTC. The implementation window runs from
the merge of the spec and plan PR (vergil-project/.github#1963) to the last
task PR merged (vergil-project/vergil-claude-plugin#1670, a task the
documentation sweep spawned). No task ran between 30 Nov and 3 Dec. All the
implementation ran on 3 Dec, from the dispatch of release group G1 at 17:57
UTC to that last merge at 20:44 UTC: about 2 h 47 min, including the
human's tooling release.

## 0. At a glance

The epic set out to give the operations queue (the ops issues Vergil's
unattended jobs file when they fail) a review cadence, so that it does not go
stale as more jobs report and the fleet grows. It shipped as planned:

- `vrg-queue operations` is a read-only, fleet-wide view of every open ops
  issue. Its JSON carries a read status for every org and is printed even
  on a failed read, so one unreadable org never blanks the review. It is in
  vergil-tooling v2.1.370 and was checked against the live fleet: four orgs
  read, six rows, all matching the chōrei's old open-queue search.
- `epic-review operations` triages the queue, records an `ops-triage:`
  comment, and takes one confirmation for the whole table.
- The `hoshin` chōrei reads its open queue through the view and hands
  open ops issues to the review.
- A method page sits in the docs site's Management section.

The two plugin changes are merged but are not yet in a vergil-claude-plugin
release (§4).

### Pull requests

| PR | Task | What it did |
| --- | --- | --- |
| vergil-project/.github#1963 | docs (#1955) | Added the spec and plan. |
| vergil-project/vergil-tooling#5680 | 1a + 1b (#5599, #5600), release group G1 | Added `lib/ops_queue.py` (operations-epic and App-filed reads through the trust layer, rows, flags, occurrence counts, triage parse, weekly-check marker) and the `vrg-queue operations` view (text and JSON, per-org read status, exit codes). Exposed `created_at` on the trust layer's `IssueContent`, made `EDITED_SKIPS` public and shared the App-filed search with `ops_report`. |
| vergil-project/vergil-claude-plugin#1666 | 3a (#1618) | Added the `epic-review operations` mode: flags, table, quick triage, triage comments, item and flag outcomes, the weekly check, and the public-text rules. |
| vergil-project/vergil-claude-plugin#1667 | 3b (#1619) | Switched the chōrei's open queue to `vrg-queue operations --json`, added the fleet-coverage check and the hand-off to the operations review, and amended `logbook.md` for a check partly switched to its tool. |
| vergil-project/docs#223 | 4 (#216) | Added the operations-review method page, its nav entry and links. |
| vergil-project/vergil-tooling#5687 | doc-review (#5603) | Described the view in the CLI reference, the package architecture page and the GitHub issues standard. |
| vergil-project/docs#225 | doc-review spawn (docs#224) | Described the view and the review on the Management tools-and-skills page. |
| vergil-project/vergil-claude-plugin#1670 | doc-review spawn (vergil-claude-plugin#1668) | Described the operations mode and the hoshin hand-off in the plugin README and skills reference. |

### Counts

- Repos touched: 4 with PRs (.github, vergil-tooling, vergil-claude-plugin,
  docs).
- Tasks: 12 children (the docs task, 7 plan tasks, 2 bookends and 2 tasks
  spawned by the documentation sweep), against the planning estimate of
  about 3. There were 8 PRs. 1 deployment task and 1 validation task had no
  PR and were each recorded as a comment (vergil-project/vergil-tooling#5601
  and #5602).
- Releases cut for the epic: vergil-tooling v2.1.370 (3 Dec, 19:06 UTC,
  carrying G1) and v2.1.371 (3 Dec, 21:12 UTC, carrying the sweep's
  reference docs). No vergil-claude-plugin release yet carries 3a, 3b or
  their docs.
- Design review: 49 findings over 7 rounds (spec pushback 2, plan pushback
  3, alignment 2). 46 were accepted and 3 rejected (P3.4, P3.5, P3.7), each
  with its reason. There were 7 security findings, each tracked by an
  advisory. One was rejected (GHSA-2qwr-fj69-jqr7, closed on 30 Nov). The
  other six were retargeted to the tasks that fix them: GHSA-2fhg-mjwq-9rvq,
  GHSA-xpmq-3vqr-q6r7 and GHSA-j28w-hhmc-9cg5 to 1a; GHSA-5fcc-2g9f-74hq and
  GHSA-99rg-3q38-3h9j to 3a; GHSA-4g46-pxc8-xc4q to V1.
- Merge reviews: 11 records over 9 tasks. All were eligible on the first
  pass, with 0 findings.
- Human rulings during implementation: 1 (a `file`, matching its
  recommendation).

### Triage

From `vrg-non-review-item tally --issue <task> --json`.

| Task | A | B | C | Untiered | Legacy | Out of scope | Defect | accept | fix | decline | dismiss | file | Matched / total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| .github#1955 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-tooling#5599 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-tooling#5600 | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-tooling#5601 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-tooling#5602 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-claude-plugin#1618 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-claude-plugin#1619 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| docs#216 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-tooling#5603 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| docs#224 | 3 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-claude-plugin#1668 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 / 1 |
| **Total** | 17 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 / 1 (100%) |

## 1. How the plan evolved

During execution, not at all. The task list, the G1 batch, the one planned
reset point (the human's vergil-tooling release after G1), the blocking of
3a and 3b on the live validation, and the order of the bookends all ran as
the plan set them out. The two docs tasks spawned by the sweep
(docs#224 and vergil-claude-plugin#1668) are the kind the sweep is designed
to spawn, so no Evolution entry was needed.

The design moved a great deal during planning instead. The epic was sized
S with about 3 tasks: a small `epic-review` change and its docs. Three
things in the review rounds turned it into a tooling epic with a release
in the middle:

- **The view needed its own failure contract.** Spec round 1 (S1.1) found
  that `vrg-queue`'s rule (a failed `--json` read prints nothing) would let
  one unreadable org blank the whole fleet review. The answer, a per-org
  read status and JSON printed on every exit after the scope is resolved,
  shaped the rest of the design. Plan round 1 (P1.1, P1.7), plan round 3
  (P3.3) and alignment round 2 (A2.4) refined which failures are per org,
  per item or fatal.
- **The trust layer drove most of the work.** Spec round 1 (S1.4) found
  that an App-filed ops issue edited by another identity would be
  mislabelled. That started a series of flags (`edited`, `untrusted`, `not
  read`, `duplicate`, `unlinked`, not App-filed) whose overlaps were
  repaired across five rounds (S2.2, A1.2, A2.5). The same round raised the
  first security finding, which made this a security run.
- **Not everything under an operations epic is an ops issue.** Alignment
  round 2 (A2.1) found that the spec treated every child the App did not
  file as a bug. The tooling deliberately supports placing operational
  items there by other routes, so the view gained its "other items" list.
  A2.2 added the fleet-coverage check, because the view covers configured
  orgs while the chōrei covers `fleet.md`.

The plan grew in each of the last three plan rounds, and round 3 stopped on
that signal. Most findings in the last rounds were repairs of earlier
accepted findings, not new problems.

## 2. Lessons learned

- **The rounds front-loaded all the correction.** 49 findings in planning,
  then 11 merge-review records with no findings and 1 ruling asked of the
  human during implementation. The implementation took under three hours of
  wall time, including a release.
- **Size estimates miss trust-layer work.** Sizing saw a skill change. The
  epic became a library, a view, a release, a live validation, two skill
  changes and four docs PRs. In this fleet, any feature that reads
  App-filed content inherits the trust layer's skip, edit and failure
  cases. Expect that work whenever an idea reads issues another identity
  could touch.
- **Blocking the skills on the live validation was right and cheap.** P3.1
  held 3a and 3b until V1 had checked the view against the live fleet. V1
  took two minutes after the deploy, and the skills switched over to a tool
  already known to agree with the old search.
- **One planning task can make another planning task wrong.** S1.6 caught
  that moving item decisions out of the chōrei could orphan failures that
  file no ops issue. That boundary (the chōrei keeps everything outside the
  operations queue) is the kind of thing a method page has to state, and
  it does.
- **The sweep caught the docs that no task owned.** The plan's file table
  listed one CLI reference line. The sweep found the plugin README, the
  skills reference, the Management tools-and-skills page, the package
  architecture page and the GitHub issues standard. That is the bookend
  doing its job, but a plan that names its user-facing surfaces up front
  would have filed those tasks at planning.

Next time: the same epic-create discipline. When sizing, add a line asking
whether the idea reads App-filed or other trust-gated content.

## 3. Compromises & tradeoffs

- **The weekly check misses jobs that failed and recovered.** Occurrence
  counts exist only for open issues, so a job that failed and recovered
  with no issue open is not raised (A2.3). This was accepted because each
  new failure opens a fresh issue that the daily review sees. The spec,
  skill and method page state the limit.
- **Three design findings were rejected as cases that cannot arise.** These
  were an ops-report issue outside the operations epic (P3.4), an org with
  no operations epic (P3.5), and a report landing between the queue read and
  the triage comment (P3.7). Each rests on how the tooling works today. If
  ops issues are ever filed by another route, P3.4 comes back.
- **The live validation exercised the happy path.** V1 found six rows, no
  flags and no closed-as-not-planned duplicates in the last 30 days, so the
  occurrence exclusion held only vacuously. Every flag path is covered by
  unit tests but none has been seen live.
- **The plugin half is not yet usable.** 3a and 3b are merged, but no
  plugin release carries them. The daily chōrei still runs its old
  open-queue search until the next plugin release. The plan chose this on
  purpose (no reset point for the plugin release).
- **Some terminology is unsettled.** The new prose says "operations epic"
  while existing hoshin wording says "operations queue", and the
  tools-and-skills page lists `vrg-queue operations` under the intake,
  planning and deferred heading. The docs tasks left both as the issues
  asked. Both are now filed (§4).

## 4. New problems & opportunities

Unaddressed-findings sweep: 11 tasks swept (every child but this one),
with the epic issue, the planning issue's round comments and the eight
merged PRs' conversations. Every record read was trusted and nothing was
skipped. No PR has review comments. The one `Awaiting a ruling` item
(vergil-claude-plugin#1668 N0.3) was ruled `file` and filed. Every
planning finding has an outcome: 46 accepted, and 3 rejected with reasons.
The one defect found during planning was filed in intake. The open items
found:

| Problem | Outcome |
| --- | --- |
| `epic-implement` and `epic-rebase` do not refuse an operations epic, and the docs' refusal text matches the skills (vergil-claude-plugin#1668 N0.3) | Filed on the human's ruling: vergil-project/vergil-claude-plugin#1669 (open) |
| `vrg-ops-report`'s previous-occurrence lookup can name a race duplicate closed as not planned (spec round 2) | Filed in intake during planning: vergil-project/vergil-tooling#5593 (open) |
| The method page says security-related failures follow hoshin's security procedure, but `hoshin-kanri.md` does not describe that procedure, so the page has no link target (docs#216 N0.1) | Filed on the human's ruling: vergil-project/.github#2025 (intake) |
| The Management pages mix "operations epic" and "operations queue" (docs#224 N0.4) | Filed on the human's ruling, with the next row: vergil-project/.github#2026 (intake) |
| The tools-and-skills page lists `vrg-queue operations` under the "Intake, planning and deferred" heading, though it is not one of those queues (docs#224 N0.5) | Filed on the human's ruling, with the row above: vergil-project/.github#2026 (intake) |
| vergil-claude-plugin#1666, #1667 and #1670 merged after v2.1.112 and are in no release yet | Logged, not yet acted on: they ship with the next plugin release |
| Security: 1 item | Recorded on the human's ruling (security: 1 finding, 1 recorded) |

## 5. What's next

No follow-on epic. Watch the first operations reviews after the next
plugin release. They are the first live run of the triage comment, the
flag outcomes and the weekly check, and the first time a real `edited`,
`duplicate` or `unlinked` flag reaches the human. vergil-project/vergil-claude-plugin#1669
closes the remaining refusal gap.
