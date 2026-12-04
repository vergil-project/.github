# vm-session-hygiene — retrospective

- **Epic:** vergil-project/.github#1976
- **Spec:** [`spec.md`](spec.md)
- **Plan:** [`plan.md`](plan.md); it has no `## Evolution during execution`
  section (§1 explains why none was written)
- **Planning issue:** vergil-project/.github#1525

## Span

| Window | Start | End | Elapsed |
| --- | --- | --- | --- |
| Whole epic | Tue 1 Dec 2026, 15:51 UTC | Thu 3 Dec 2026, 22:24 UTC | 2 d 6 h 32 min |
| Planning | Mon 23 Nov 2026, 12:41 UTC | Wed 2 Dec 2026, 19:45 UTC | 9 d 7 h 3 min |
| Implementation | Wed 2 Dec 2026, 19:45 UTC | Thu 3 Dec 2026, 22:24 UTC | 1 d 2 h 39 min |

The planning window runs from the day the problem was filed in the planning
queue. The design work itself (`epic-create`, from the epic opening to the
spec and plan PR merging) ran from 1 Dec, 15:51 UTC, to 2 Dec, 19:45 UTC.
The implementation window starts at that docs PR (vergil-project/.github#2002)
and ends at the last task PR merged (vergil-project/vergil-tooling#5697,
the documentation review). No task ran on 2 Dec after the docs PR: all the
code, deployment and validation work ran on 3 Dec, from the first code PR
merged at 15:33 UTC to that last merge at 22:24 UTC (6 h 51 min), including
three vergil-tooling releases cut by the human.

## 0. At a glance

The planning issue reported that `vrg-vm session` listed the same label many
times over (up to 36 rows for one name), read that as a broken
reconnection guard, and asked for clearer listings, retention and a
clean-up. Design showed the guard was not broken: every `/clear` starts a
new transcript under the same name, and the list showed one row per
transcript. Claude Code was also deleting every transcript 30 days after it
was last written, so an epic's planning and implementation conversations
were being lost. The epic shipped as specified:

- **Retention.** Claude Code's `cleanupPeriodDays` is 365 on the host,
  copied into every VM at session launch (H1).
- **Labels.** A closed label table in three retention classes (archived,
  temporary, reused), enforced at `--label`. An issue label is checked
  against GitHub before anything launches: `epic-implement-<N>` needs an
  open development epic, `epic-create-<M>` an open planning-queue issue.
- **Two verbs.** `--label` creates and `--resume` attaches. `--fresh`, slot
  naming, legacy-instance adoption and the session store's rename are gone,
  so Vergil no longer writes into any transcript.
- **The list.** One row per name, the newest copy, with its short session
  ID and a `(+k earlier)` count.
- **Shared paths.** `shared_root` and `projects_dir` are global settings of
  `identities.toml`, provisioned into every VM as
  `~/.config/vergil/shared-paths.toml`, so the host and the VMs build the
  live store and the archive from the same paths.
- **`vrg-transcripts`.** `sweep`, `archive` and `list`: the sweep moves the
  quiet sessions of closed epics, and of the planning issues that became
  them, into `.vergil-transcripts/<org>/` under the shared projects mount,
  each copy checked before its source is deleted, and deletes temporary,
  abandoned-planning and stale reused sessions. Its first live run archived
  22 sessions in 5 items with no failures, and a second run found nothing
  more to do (V1).
- **Skills.** `hoshin start` runs the sweep as a chōrei check, and the epic
  skills state the session label they run under in place of the `/rename`
  line. Both changes are merged but are not yet in a vergil-claude-plugin
  release (§5).

### Pull requests

| PR | Task | What it did |
| --- | --- | --- |
| vergil-project/.github#2002 | docs (#1977) | Added the spec and plan. |
| vergil-project/vergil-tooling#5668 | 1 (#5648) | Added the global `shared_root` and `projects_dir` settings, `lib/shared_paths.py`, and their provisioning into each VM at every lifecycle step and session launch; both `identities.toml` layouts are read during the transition. |
| vergil-project/vergil-tooling#5670 | 2a (#5649) | Added the closed label table and its retention classes, and the `--label` GitHub check with a refusal that launches nothing; `epic_kind` now returns the epic's state. |
| vergil-project/vergil-tooling#5678 | 2b (#5650) | Removed `--fresh`, slot naming, legacy-instance adoption and the store's rename (1,783 lines deleted), and made `--resume` parse names strictly. |
| vergil-project/vergil-tooling#5681 | 3 (#5651) | Listed one row per session name with its session ID and earlier-copy count, and ignored the removed `session_recent_days` with a warning. |
| vergil-project/vergil-tooling#5677 | 4a (#5652) | Added the transcript archive library: moves sessions into the archive with per-session manifests, through a write helper that never passes through a symlinked directory. |
| vergil-project/vergil-tooling#5679 | 4b (#5653) | Added `vrg-transcripts` with `sweep`, `archive` and `list`. |
| vergil-project/vergil-tooling#5686 | 5 (#5655) | Added the "Sessions and transcripts" site guide. |
| vergil-project/vergil-claude-plugin#1671 | 6b (#1650) | Stated the session label in `epic-create`, `epic-implement` and `epic-retrospective`, and removed `epic-implement`'s rename step, renumbering its steps and every cross-reference. |
| vergil-project/vergil-claude-plugin#1672 | 6a (#1649) | Added the transcript-sweep check to `hoshin start`. |
| vergil-project/vergil-tooling#5697 | doc-review (#5661) | Marked the detached-rename section of the session-surface probe record as historical. |

### Counts

- Repos touched: 3 with PRs (.github, vergil-tooling,
  vergil-claude-plugin).
- Tasks: 15 children (the docs task, 12 plan tasks and 2 bookends), against
  the planning estimate of about 5 tasks (size S, low confidence). There
  were 11 PRs. 2 deployment tasks (H1 vergil-project/vergil-tooling#5647,
  D1 vergil-project/vergil-tooling#5658), 1 validation task (V1
  vergil-project/vergil-tooling#5659) and 1 follow-on task (F1
  vergil-project/.github#1998) had no PR and were each recorded as a
  comment. The documentation sweep spawned no task in another repo.
- Releases cut for the epic: vergil-tooling v2.1.369 (tasks 1 and 2a),
  v2.1.370 (2b, 4a and 4b) and v2.1.371 (3 and 5), all on 3 Dec. No
  vergil-claude-plugin release yet carries 6a or 6b.
- Design review: 79 findings over 10 rounds (spec pushback 4, plan pushback
  4, alignment 2), plus 2 broken rounds that produced nothing (§4). 63 were
  accepted, 15 rejected and 1 dropped, each with its reason. Security: 10
  findings, 9 accepted and tracked by an advisory, which `file-tasks`
  retargeted to tasks 1, 4a, 4b and 6a (the plan's advisory table); 1 was
  rejected (GHSA-2x46-r5rr-8r9m). 4 findings outside the spec went to
  intake (§4).
- Merge reviews: 11 records over 11 tasks. All were eligible at the first
  review, with no findings raised.

### Triage

From `vrg-non-review-item tally` for each task. No task is from before the
triage release.

| Task | A | B | C | Untiered | Legacy | Out-of-scope | Defect | Accept | Fix | Decline | Dismiss | File | Matched |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| docs #1977 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| H1 #5647 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 1 #5648 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 2a #5649 | 2 | 2 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1/1 |
| 2b #5650 | 3 | 1 | 2 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 2/2 |
| 3 #5651 | 1 | 2 | 3 | 0 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 3/3 |
| 4a #5652 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 4b #5653 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 5 #5655 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| D1 #5658 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| V1 #5659 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0/0 |
| 6a plugin#1649 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 6b plugin#1650 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| F1 #1998 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| doc-review #5661 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1/1 |
| **Total** | **9** | **5** | **7** | **0** | **0** | **0** | **0** | **6** | **0** | **0** | **2** | **0** | **7/7 (100%)** |

V1's one ruling (accept) was on an item its run recorded with no
recommendation, so the tally counts it among the rulings but not in the
matched column. Task numbers without a repo are vergil-tooling, except the
docs task and F1 (.github).

## 1. How the plan evolved

The plan has no `## Evolution during execution` entries. No task was added,
dropped or re-ordered, and the delivery table ran as written. H1 and tasks
1 and 2a ran in parallel, then 2b, 4a and 4b, then 3 and 5. The plan's
reset point 1 held as designed: the human cut v2.1.369 to v2.1.371 and ran
D1's set-up, and D1 and V1 followed.

Two things diverged from the plan text without an entry:

- **F1 ran early.** The plan had F1 capture the cloud-box follow-up "once V1
  has closed", recording what V1 and the first weeks of sweeps showed. The
  human ruled on 3 Dec to capture it at once, with V1's counts only, and to
  defer it a month (vergil-project/.github#2031), since the cloud VM is
  unused and may be retired. The ruling is on F1 itself; it did not change
  scope, so it needed no plan entry, but a later reader of the plan alone
  would not see it.
- **The plugin release is still outstanding.** The plan said the release
  that ships 6a and 6b is cut on the usual cadence and is not a reset
  point. That holds, but it means the epic closes with `hoshin start` not
  yet running the sweep and `epic-implement` still printing the rename
  line in any session on the v2.1.112 plugin (this retrospective's own
  session did).

The design itself moved a long way from the planning issue. The issue
asked for a fix to a reconnection bug. The brainstorm found no bug: the
duplicates were one row per `/clear`. The real problems were the list's
shape and the 30-day deletion of transcripts. Most of the epic (labels,
archive, sweep, shared paths) came out of the design rounds, which is why
it grew from about 5 tasks to 12 plan tasks (§2).

## 2. Lessons learned

- **Sizing before design is a weak guess when the problem statement is a
  symptom.** The planning issue was sized S, about 5 tasks, at low
  confidence, against a hypothesis (a broken guard) that the brainstorm
  disproved. The epic delivered 12 plan tasks. The low-confidence flag was
  right; the size was not. Next time, a sizing whose reason names a
  suspected root cause should be re-sized once the brainstorm has confirmed
  or replaced it.
- **The transitional read paid for itself.** Plan finding P1.1 caught that
  task 1's strict new `identities.toml` layout would have broken every
  `vrg-vm` command from its release until D1's edit, days later. Reading
  both layouts during the transition, with only disagreeing values
  refusing, let three releases go out ahead of the configuration change
  with nothing broken. The cost is a removal task
  (vergil-project/vergil-tooling#5640) that still has to be done.
- **A "Security run: no" planning issue can still produce a security
  epic.** The planning issue had no security signals, yet the design rounds
  raised 10 security findings, and 4 tasks carry the `security` label. A
  tool that moves and deletes files across a host/VM mount is security
  work even when the request is about list clutter. The security cut in the
  review rounds caught this; the intake screen did not.
- **Many design rounds, no merge-review findings.** The epic took 10
  design rounds and 79 findings, past the typical count, and every one of
  the 11 merge reviews then passed at the first review with no findings.
  On this evidence the cost was spent in the right place: the spec and
  plan settled the interfaces and edge cases, and implementation ran from
  first code merge to last in under 7 hours.
- **A human-attested step is the honest way to check a tool the agent
  cannot run.** `vrg-vm` refuses agent identities, so V1 asked the human
  for the host listing and checked all 14 session IDs in it against the
  live store. That was slower than an agent-only check, but it validated
  the real host path.
- **The same next time:** keeping `vrg-transcripts` separate from `vrg-vm`
  so that an agent may run it, and keeping session names out of every
  public record (V1, F1 and the hoshin check carry counts only).

## 3. Compromises & tradeoffs

- **Transitional configuration reads.** Both `identities.toml` layouts are
  still read, and a leftover `session_recent_days` only warns, on every
  `load_config` call (ruled on 3 Dec for task 3). Removing them is
  vergil-project/vergil-tooling#5640, to be done now that D1 has closed.
- **The shared root covers the archive only.** Other paths the host and VMs
  share are still built from `~`. Converting them is
  vergil-project/.github#1982.
- **Cloud boxes are out of scope.** `vrg-transcripts` refuses on a cloud
  box, so cloud sessions are neither swept nor archived. The follow-up,
  vergil-project/.github#2031, is deferred until 3 Jan 2027 or the decision
  to keep or retire the cloud VM.
- **No migration tooling.** Existing sessions were renamed or moved out of
  the live store by hand at D1. The first sweep reported 2 off-convention
  entries and 1 unexpected regular file in one org; the human ruled to
  tidy them by hand, with no follow-up.
- **`--resume` keeps old names attachable.** It does not go through the
  label table, so sessions under pre-table names stay resumable (ruled on
  2a). It does now refuse malformed names, so a full multi-colon archived
  name can no longer be attached (ruled on 2b).
- **The in-VM list still drops unnamed sessions.** The one-row-per-unnamed-
  session rule applies to the host list only (ruled on task 3).
- **`--active` and `--idle` filter before grouping**, so the
  `(+k earlier)` count covers only the filtered sessions (ruled on task 3).
- **No refactor step in the code tasks.** The alignment rounds asked for
  one in six tasks (A1.8 to A1.13, A2.11 to A2.16). It was rejected as
  speculative scope; merge review was left to judge code quality, and
  raised nothing.
- **Retention could have landed late.** Plan finding P3.5, that the
  30-day cleanup might delete transcripts before the raise, was rejected
  on the expectation of landing within a week. H1 in fact landed on 3 Dec,
  the first day of implementation.

## 4. New problems & opportunities

### Filed during the epic

- vergil-project/.github#1982 — use the shared root for every path the
  host and VMs must agree on (spec follow-up; open).
- vergil-project/vergil-tooling#5640 — remove the transitional
  `identities.toml` layout reads (open; ready now that D1 has closed).
- vergil-project/vergil-tooling#5636 — `_read_reservations` silently skips
  unreadable reservation files (outside the spec, spec round 4; open).
- vergil-project/vergil-tooling#5646 — `is_repo_not_found` matches any
  error text containing "not found" (outside the spec, plan round 3; open).
- vergil-project/.github#2031 — transcripts on cloud boxes (F1; deferred).
- vergil-project/.github#2036 — the design-review security cut breaking
  again on a repeated start marker (filed by this retrospective's sweep,
  U1 below; intake).

### Unaddressed-findings sweep

The sweep read, through the trust layer, all 14 closed tasks, their 11
merged PRs (conversation, reviews and inline review comments), the epic
issue and the planning issue's round comments. No content was skipped as
untrusted. Every `Awaiting a ruling` item on a task has a ruling that ends
it (8 rulings over 5 tasks), and no task filed anything without a ruling.
Every design-review finding not accepted has its reason in its round
comment. One ruling cited vergil-project/vergil-tooling#5233 as tracking
the docs-nav hub-link warnings; that issue closed as completed shortly
after.

Untracked problems found: 4, of which 1 was filed and 3 dropped, each on
the human's ruling:

- **U1. Two design-review rounds broke on the security cut.** Plan
  pushback round 4 and alignment round 1 each returned a result with two
  start markers and no end marker, so nothing was posted and each round was
  run again. vergil-project/.github#939, the same failure, is closed, so
  this is a recurrence; vergil-project/vergil-claude-plugin#1040 is a
  different shape rule. Recommendation: **file** an intake issue for the
  recurrence, citing #939 and these two rounds. **Filed** on the human's
  ruling as vergil-project/.github#2036.
- **U2. The documentation review closed without recording one of its
  sweep items.** Task 5's item, to check the guide's "Which label a
  skill's session uses" table against the skills once 6a and 6b landed,
  has no recorded outcome on the review task or its PR. Checked during
  this retrospective: the table agrees with what `epic-create`,
  `epic-implement` and `epic-retrospective` now say. Recommendation:
  **drop**, as resolved; the check is recorded here. **Dropped** by the
  human, for that reason.
- **U3. `hoshin` and `epic-review` do not state their session label.**
  Task 6b's scope was the three epic skills, so only the guide says that
  `hoshin` runs as `hoshin-kanri` and `epic-review` as
  `epic-review-<queue>`. Recommendation: **drop**; each has one fixed label
  and the guide states it. **Dropped** by the human, for that reason.
- **U4. `load_shared_paths()` can raise `SystemExit` rather than
  `SharedPathsError`**, through `load_config`, when the host layout is
  inconsistent (task 1's merge reviewer, noted as not a finding).
  Recommendation: **drop**; it is `load_config`'s existing behaviour, the
  failure is loud and its message names the setting. **Dropped** by the
  human, for that reason.

## 5. What's next

- **Cut the vergil-claude-plugin release** that carries 6a and 6b, and run
  `/reload-plugins` in the sessions that use it. Until then `hoshin start`
  does not run the sweep, and the epic skills still print the rename line.
- **vergil-project/vergil-tooling#5640**, now unblocked: remove the
  transitional reads.
- **vergil-project/.github#2031**, revisited on 3 Jan 2027 or with the
  cloud VM decision.
- **vergil-project/.github#1982**, the wider shared-root conversion.
- The archive now exists to be mined: vergil-project/.github#1647
  (measuring how long agents wait on the human, from the session
  transcripts) is one consumer of it.

## Appendix A — Operational notes

The deployment order on 3 Dec, for a later epic that changes shared
configuration under live VMs:

1. **H1 (15:43 UTC).** The human set `cleanupPeriodDays` to 365 in the
   host's `~/.claude/settings.json`; a new VM session copied it, and the
   agent read `365` there. The VM file's modification time confirmed it was
   copied after the edit.
2. **Releases.** The human cut vergil-tooling v2.1.369 (16:37), v2.1.370
   (19:30) and v2.1.371 (21:27). The transitional read kept the old
   `identities.toml` layout working throughout.
3. **D1 (21:41 to 21:43).** On v2.1.371, the human moved `shared_root` and
   `projects_dir` to the top level of `identities.toml` and removed
   `session_recent_days`, ran `vrg-vm update --all` to provision
   `shared-paths.toml` into every running VM, renamed the sessions in use to
   table labels and moved every other session tree out of the live store.
   The agent checked the release records, the provisioned file and
   `vrg-transcripts list`.
4. **V1 (21:45 to 21:56).** Two sweeps (22 sessions archived, then none),
   an archived transcript parsed and absent from the live store, and the
   human's host listing (14 rows, 14 names, every ID still live).
5. **6b, 6a and F1 (21:52 to 22:02).** The plugin PRs merged, and F1 was
   captured and closed.
