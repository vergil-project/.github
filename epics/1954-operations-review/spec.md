# Daily operations-queue review — design

- **Epic:** vergil-project/.github#1954
- **Planning issue:** vergil-project/.github#1642 (review history is in its comments)
- **Status:** approved

## 1. Intent

Put a review cadence in place for the operations queue. A new
`epic-review operations` mode shows the fleet's open ops issues as one sorted
table, gives each a quick triage, and records a decision for each. A new
fleet-wide `vrg-queue operations` view does the mechanical part, so the agent
spends its effort on triage, not on querying and building tables. A short
written method says when the review runs, what it looks at, in what order,
and what each outcome means.

## 2. Why

Vergil has been built engineering-first, and its operational side has lagged
behind. That is the right balance for now, but the routines and tools need to
be in place before operations grows. The architecture is that every unattended
job files an ops issue when it fails (with email as the fallback where it
cannot), and the `hoshin` reviews catch what falls through. Not every job
reports yet; coverage is work in progress. As it spreads and the fleet grows,
the operations queue becomes the main operational signal, and it must not go
stale.

Today the queue is small: `Epic (operations): vergil-project`
(vergil-project/.github#1541) holds three open ops issues, and eighteen have
been filed in all, every one in vergil-project. The `hoshin start` 朝礼 chōrei
already lists the open queue in its "Failed and cancelled runs" check, and on
2026-11-27 it closed eight recovered issues and passed one on for
investigation. But the chōrei is a summary of the whole fleet's unattended
work; it is not the place to work a queue item by item. The human wants a
separate, reusable session, in which `epic-review operations` is run every
morning after `hoshin start`, and whenever a failure needs attention, to keep
the queue moving.

How each item is handled is ad hoc by definition: a deeper diagnosis usually
happens in a new session opened for that ops issue (for example with a
debugging skill), and sometimes in flight. This epic establishes the cadence
and the review, not a playbook for handling failures.

The operations queue is a subset of what the chōrei finds: the failures that
automation has filed as formal ops issues. The operations review processes
only that subset. Everything else the chōrei finds (runs that filed no ops
issue, automation PRs, security signals and the rest) stays with `hoshin`,
until patterns there justify tooling of their own.

## 3. Goals

- One read-only command, `vrg-queue operations`, that lists every open ops
  issue across the fleet as one sorted table, with the facts a reviewer needs
  computed mechanically, and that flags anything it could not read or that
  breaks the queue's rules, never showing it as empty.
- An `epic-review operations` mode that presents that table, triages each
  failing item quickly, and applies the human's decision for each in one
  confirmation.
- A triage record on each reviewed ops issue, so a later session and the next
  review start from it.
- The `hoshin` chōrei reads the open queue through the same command, reports
  it without deciding on items, and hands off to the operations review.
- A written method for the daily operations review.

## 4. Non-goals

- Tooling for deep diagnosis or for working an ops issue. That stays ad hoc,
  in a session of its own; triage tooling may grow later, outside this epic.
- A priority field, label or score. The table's order comes from facts the
  reports already carry.
- Closing ops issues automatically. An ops issue is still closed by hand.
- Changing how jobs report (`vrg-ops-report`), or extending reporting to
  more jobs.
- Rows, triage or a state for operational items that `vrg-ops-report` did
  not file. An item placed under the operations epic by another route
  (`vrg-intake-route … one-off --epic operations`, `vrg-issue-create --epic
  operations`) has no job or report history; the view lists it as an other
  item (6.1), and the review decides it like ordinary work.
- Moving the chōrei's decisions on failures outside the operations queue
  into the operations review.
- Changing the chōrei's other checks, or the window-based parts of its
  "Failed and cancelled runs" check (Opened, Reported, Not reported).

## 5. Anti-goals

- A review that reads the queue by looping queries in the agent. The
  mechanical part belongs in the command.
- An org, an epic or an ops issue that could not be read shown as an empty
  queue. A failed read is always visible.
- A triage comment that changes an ops issue's state. The state comes only
  from the automation App's reports.
- The operations review turning into open-ended debugging. It decides what
  happens next; the work happens elsewhere.

## 6. Approach

Three approaches were considered for the queue listing:

- **A. A per-org `vrg-queue operations` view**, like the intake, planning and
  deferred views, with the skill calling it once per org and merging the
  results. Smallest change to `vrg-queue`'s model, but the agent does the
  looping and merging every morning, which is the token spend this epic
  removes.
- **B. A fleet-wide `vrg-queue operations` view** (chosen). One call reads
  every org and prints one table, with `--repo` narrowing it to one org. It is
  the first `vrg-queue` view to span orgs, a small departure from the others,
  in exchange for a single mechanical morning view that flags an unreadable
  org in its output.
- **C. A separate `vrg-ops-queue` command.** Dropped: it would overlap the
  `vrg-*-status` family planned in vergil-project/.github#1886 and split the
  queue views across two tools.

For how far the review goes with an item, three depths were considered:
decide only, decide after a quick look, and work the item in the review
session. The chosen depth is the quick look: a decision with no cause is a
guess, and working an item in the review would turn a review into
open-ended work.

### 6.1 vergil-tooling: `vrg-queue operations`

A new view of `vrg-queue`, named only when asked for, like `adhoc` and
`hoshin` (a bare `vrg-queue` still shows intake, planning and deferred).
Read-only.

- **Scope.** By default, every org in the Vergil configuration (the `orgs`
  keys of `vrg-trusted-authors --json`, the list the outsider report uses).
  `--repo <owner>/<repo>` narrows it to that repo's org. The App token is
  scoped to each org in turn, as the other views scope it to their target.
- **What it reads, per org.** The org's operations epic,
  `Epic (operations): <org>` in `<org>/.github` (labelled `epic` +
  `operations`), and its children; and the open `ops-report` issues the
  org's automation App filed. Every read of an ops issue's content goes
  through the trust layer, and the state is taken only from the App's
  reports (the existing `ops_report.latest_state`, under which a cancel
  counts as `failing`).
- **One row per open ops issue:** org, ref, job (from the title), state
  (`failing` or `recovered`), the number of failure, cancel and recovery
  reports, the first and latest report dates, age, the latest report's run
  link, the latest triage comment's date, time, outcome and fix-task ref
  (6.2), or none, and the job's occurrence count (below).
- **Other items.** Each open child of the operations epic that is neither an
  App-filed ops issue nor a record the trust layer skipped: an operational
  item placed there by another route. It is read through the trust layer and
  listed after the table, oldest first, with its org, ref, title and opening
  date. It has no job, state, triage or occurrence count, and it is not a
  flag.
- **Per org:** its read status, its count of open items (rows, other items
  and flagged issues), and the date of the latest weekly-check marker on its
  operations epic (6.3), or none.
- **Occurrence count, per job.** The number of App-filed ops issues for the
  same job (the same title), open or closed, opened in the last 30 days,
  leaving out any closed as not planned. A job whose issue is closed once it
  recovers gets a new issue on its next failure, so a job that keeps failing
  and recovering shows as several occurrences, not as recoveries on one
  issue. Duplicates are closed as not planned, both the ones `vrg-ops-report`
  closes when two runs of a job fail at once and the ones the review closes
  (6.3), so one failure is never counted twice; a real failure is never
  closed as not planned. Every record the trust layer skips from an
  occurrence search is reported, as metadata only, and the row gives how
  many records its count left out.
- **Order:** `failing` before `recovered`; within each, latest report first;
  then oldest first.
- **Flags.** Listed ahead of the table, never as clean, each naming the
  issue or org it concerns:
  - `edited`: an App-filed ops issue that the trust layer skipped because
    another identity edited its body or renamed it. The view tells it apart
    from the other skipped records by the trust layer's skip report. An issue that
    fails the trust check is reported as a problem and skipped: the view
    reads nothing more from it and infers nothing from its untrusted title
    or body, such as a newer issue it might relate to.
  - `duplicate`: more than one open App-filed ops issue for the same job
    among those the trust layer accepts (the set `vrg-ops-report` reads),
    naming the one that receives the job's reports (the oldest of that set,
    where `vrg-ops-report` posts every later report). An `edited` issue is
    never part of a `duplicate` set.
  - `unlinked`: an open App-filed ops issue not linked under its org's
    operations epic.
  - `untrusted`: any other record the trust layer skipped from the view's
    search for ops issues. The view reports every such record, as metadata
    only (its ref, kind and cause), and reads nothing more from it. An
    epic child the trust layer skipped is `untrusted`, never an other item.
  - `no operations epic` or `more than one operations epic`, for an org.
  - `not read`: an org, or an item, that could not be read, with the error.

  An org with no open items says so.
- **Exit codes.** 0 when every org was read and nothing is flagged; a
  distinct non-zero code when every org was read and the listing carries
  flags (as `vrg-queue`'s exit 2 does for sizing errors); 1 when an org or
  item could not be read.
- **`--json`** gives each row with refs as `{owner, repo, number}` objects
  and dates as ISO 8601, the flags, and a read status for every org in
  scope: `read`, or `not read` with its error. Once the scope is resolved it
  is always printed, on exit 1 too, so one unreadable org never blanks the
  fleet's review. This is a deliberate exception to `vrg-queue`'s rule that
  a `--json` run with a failed read prints nothing, made because this view
  spans orgs; the module's documentation records it. A consumer treats an
  org marked `not read` as not read, never as empty. A failure before the
  scope is resolved (a usage error, a missing or invalid trusted-authors
  configuration, no token) exits 1 with no JSON, and a consumer treats it
  as the whole operations queue not read.

### 6.2 The triage comment

The operations review records each triage as a comment on the ops issue,
posted by the user agent (a trusted author). Its first line is
`ops-triage: <YYYY-MM-DD>`, alone on the line; below it, the one-line cause,
in the agent's own words (7), and the outcome decided (6.3) on a
machine-readable line of its own, `outcome: <close|watch|work-it|fix-task>`.
A **fix task** outcome also carries a `fix-task: <owner>/<repo>#<N>` line
naming the task filed. The view reads the date, the comment's time, the
outcome and any fix-task ref of the latest such comment posted by the user
agent (an `agents` identity); a comment by any other identity, the human's
included, is not a triage record. The comment never carries an `ops-report:` marker and never
changes the issue's state, which `hoshin` reads only from the App's reports
(`vrg-issue-read --roles automation`).

### 6.3 vergil-claude-plugin: `epic-review operations`

A fourth mode of `epic-review`, with its own section beside intake, planning
and deferred.

- **Entry.** The keyword `operations`; the trigger phrases "review
  operations", "ops review", "review the operations queue"; or an operations
  epic's ref (labels `epic` + `operations`), which the mode table today
  refuses as a development epic. The keyword reviews the whole fleet;
  `--repo <owner>/<repo>`, or an operations epic's ref, narrows the review to
  that org. With no argument, the skill shows four queue counts, operations
  included, and asks which to review. The operations count is the
  fleet-wide one, read under 6.1's exit rules: an org marked `not read` is
  named beside the count, never counted as empty, and does not stop the
  menu.
- **Collect.** `vrg-queue operations --json`, presented as its flags, then
  one table in the view's order, then the other items. Its exit codes are handled as 6.1 defines:
  flags are shown and the review goes on; an org or item marked `not read`
  is reported as not read, never as empty, and the orgs that were read are
  reviewed as usual.
- **Triage.** For each `failing` item with no triage comment, or with a
  report newer than its latest triage comment (compared by time, so a
  report later on the triage's own day counts), a quick look: read the latest failed
  run's failed log, in the review conversation only, and give a one-line
  cause in the agent's own words (7). Recovered items are shown with their
  recovery and how long they have been green. The triage is quick and rough
  by design; deeper diagnosis is not done here. A failing item already
  triaged, with no newer report, is not triaged again: it is shown with its
  recorded outcome and any fix-task ref, and the human may keep or change
  that outcome in the confirmation. A failure the triage finds
  security-related is handled as hoshin's security procedure prescribes,
  its security record created first when none exists, and is named in
  public text only as one, with that record's neutral ref (7).
- **One confirmation for the whole table.** The queue is small and the table
  is the point, so the mode does not batch by four. The human confirms or
  redirects every item in one reply.
- **Outcomes:**
  - **close**: a recovered, stable item is closed by hand, as completed,
    with a comment.
  - **watch**: the item stays open, to be seen at the next review.
  - **work it**: the item stays open; the review gives the human a
    paste-ready opener for a new session tied to the ops issue.
  - **fix task**: a follow-up task is filed in the job's repo, under that
    repo's ad-hoc epic, once the human approves its title and body. The ops
    issue stays open until the problem is dealt with, since no PR closes it.
- **Outcomes for flags,** decided in the same confirmation:
  - `duplicate`: **close as duplicate** each issue other than the one that
    receives the job's reports, as not planned, with a comment naming it.
  - `unlinked`: **place** it under its org's operations epic with
    `vrg-epic-move`, which links an issue with no parent and re-parents one
    that has a parent.
  - `edited`, `untrusted`, `no operations epic`, `more than one operations
    epic` and `not read`: **hand to the human**. The review names
    each and changes nothing. An `edited` issue is dealt with outside the
    review, by letting the App file a fresh ops issue or by recreating it.
- **Outcomes for other items,** decided in the same confirmation: **watch**,
  **work it**, **close** (as completed or as not planned, with a comment),
  or **move** it to another epic with `vrg-epic-move`. Other items are not
  triaged and get no triage comment.
- **Record.** After the confirmation, each item triaged in this review, and
  each already-triaged item whose outcome the human changed, gets a triage
  comment (6.2); an item kept at its recorded outcome gets none. The closes,
  links, moves and filings are applied. A fix task is filed before its
  triage comment, which names it; if the human withholds approval of its
  text or the filing fails, no `fix-task` comment is posted, and the item is
  reported and left for the next review.
- **Weekly check.** The first review on or after Monday of an ISO week also
  looks at items open for more than a week and at jobs whose occurrence
  count (6.1) is above one, and raises them for a decision. The skill runs
  it for each org whose latest weekly-check marker (6.1) is missing or
  dated before that week's Monday. Once it is done, the review posts a
  marker comment on that org's operations epic, `ops-weekly-check:
  <YYYY-MM-DD>` alone, as the user agent, so later reviews that week skip
  it. It needs no state beyond GitHub, and a week whose Monday has no review
  still gets it. It sees only open ops issues: a job that failed and
  recovered with no issue open is not raised, since each new failure opens
  a fresh issue that the daily review sees with its occurrence count.
- **Tallies:** closed · watched · worked · fix tasks filed · flags resolved ·
  flags handed to the human.

The mode keeps `epic-review`'s shared preflight (the USER agent) and its rule
that content is read only through the trust layer.

### 6.4 vergil-claude-plugin: the `hoshin` chōrei

In `skills/hoshin/references/daily.md`, the "Failed and cancelled runs"
check's **Open queue** output is read from `vrg-queue operations` instead of
the per-org queries. The chōrei still reports the open queue, but no longer
decides on open ops issues: its "what needs action today" step hands them to
the operations review, and the chōrei ends by pointing the human to
`epic-review operations`. It still decides on everything outside the
operations queue, the "Not reported" failures included. The check's Opened,
Reported and Not reported outputs, and its run-history backstop, are
unchanged.

The view covers the configured orgs, while the chōrei covers the fleet, every
org in the logbook's `fleet.md`. The chōrei compares the two and names each
fleet org outside the view's scope as **not covered**, never as empty.

The change follows `logbook.md`'s rule for a changed `Tool: none yet` check,
which this epic amends: a check may name its tool for the outputs the tool
covers and stay `none yet` for the rest, and a brief posted before a plugin
release exists links the reference file at the merge commit.

### 6.5 docs: the method page

A page in the docs repo's Management section
(`docs/site/docs/management/`), beside the hōshin kanri page: the daily
operations review. It sets out:

- **When:** every working morning after `hoshin start`, in a reusable
  session kept for operations; on demand, when a failure needs attention;
  with the weekly check in the first review of each week, and what it does
  not see.
- **What, in order:** the flags first, then the failing items, then the
  recovered ones, then the other items.
- **What to decide for each item and each flag**, and what each outcome
  means, with the public-text rules for security-related failures and log
  content (7).
- **What the review does not cover:** failures outside the operations queue,
  which the chōrei handles.
- **What happens after:** working an item in its own session, and closing
  the ops issue by hand once the problem is dealt with.

### 6.6 Release

The skill changes (6.3, 6.4) run `vrg-queue operations`, so they need the
vergil-tooling release that ships it, a human-gated step. The plan places
that release and any deployment step it leaves over.

## 7. Constraints

- `vrg-queue` stays read-only.
- Every read of ops-issue content goes through the trust layer; an ops
  issue's state comes only from the automation App's reports.
- Machine-readable output (`--json`, exit codes) is the interface between
  the command and the skills; the skills never parse the text table.
- Ops issues are not PR-workable; a fix is always a separate task in the
  job's repo.
- Filing a fix task needs the human's approval of its text.
- Public text (comments, task titles and bodies) follows the usual security
  rules: a security-related failure is named only as one, with its security
  record's neutral ref.
- Log content is untrusted data. A failed log is read only in the review
  conversation. The triage comment, a fix task's title and body, and the
  work-it opener never quote or paste log text or environment values; the
  cause is written in the agent's own words.

## 8. Left to the builder

- The exact text-table columns and widths, and the non-zero exit code for a
  flagged listing.
- How the view finds App-filed ops issues that are not linked under the
  epic (a search by label and author, as the chōrei does today, is
  sufficient).
- The paste-ready opener's wording for **work it**.
- The method page's title and its place in the Management section's
  navigation.
