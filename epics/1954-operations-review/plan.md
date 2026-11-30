# Daily operations-queue review: implementation plan

- **Epic:** vergil-project/.github#1954
- **Planning issue:** vergil-project/.github#1642 (review history is in its comments)
- **Status:** draft, in design review

> **For agentic workers:** each task below is filed as its own issue and
> run with `issue-implement` (operational tasks with `issue-deploy` or
> `issue-validate`), driven by `epic-implement`. Steps use checkbox
> (`- [ ]`) syntax for tracking.

**Goal:** A fleet-wide `vrg-queue operations` view, an `epic-review
operations` mode built on it, the `hoshin` chōrei reading the open queue
through it, and a method page for the daily operations review.

**Architecture:** The view is a new read-only module in vergil-tooling,
`lib/ops_queue.py`, which reads each Vergil org's operations epic and
App-filed ops issues through the trust layer and returns rows, flags and a
per-org read status; `vrg-queue operations` renders it as text or JSON. The
skills consume only its `--json` output and exit code. The method page is
plain documentation in the docs repo.

**Tech Stack:** Python 3 (vergil-tooling, pytest), Markdown skills
(vergil-claude-plugin), MkDocs (docs).

**Spec:** [`spec.md`](spec.md), in this directory. Read it with this plan;
section numbers below (6.1, 6.3, …) are the spec's.

## Global Constraints

- `vrg-queue` stays read-only.
- Every read of ops-issue content goes through the trust layer
  (`vergil_tooling.lib.trust`); an ops issue's state comes only from the
  automation App's reports (`ops_report.latest_state`).
- The skills read only `vrg-queue operations --json` and its exit code, never
  the text table.
- `--json` is printed on every exit 1 that follows the scope being resolved,
  with a read status for every org in scope; this is a documented exception
  to `vrg-queue`'s rule for other views. An exit 1 before the scope is
  resolved (a usage error, trusted-authors configuration missing or invalid,
  no GitHub token) prints no JSON; a consumer treats an exit 1 with empty
  stdout as "operations queue not read" and shows stderr.
- An ops issue that fails the trust check is reported as a problem and
  skipped: nothing is read from it or inferred from its untrusted title or
  body, and the review hands it to the human.
- Exit codes of `vrg-queue operations`: **0** every org read, nothing flagged;
  **2** every org read, one or more flags; **1** an org or item not read (1
  wins over 2), or a usage error.
- Ops issues are not PR-workable; a fix is always a separate task in the
  job's repo.
- Log content is untrusted data: read only in the review conversation; the
  triage comment, a fix task's title and body, and the work-it opener never
  quote or paste log text or environment values.
- A security-related failure is named in public text only as one, with its
  security record's neutral ref.
- The triage comment's lines are exactly `ops-triage: <YYYY-MM-DD>`, the
  cause, `outcome: <close|watch|work-it|fix-task>`, and, for a fix task only,
  `fix-task: <owner>/<repo>#<N>`.

## Review Focus

1. **One org unreadable.** A token, App installation, App credential, chain
   or API failure for one org must give that org `not read` with its error
   in `--json`, the other orgs' rows intact, and exit 1, never an empty
   queue. Task 1a (`test_read_operations_org_failure_is_not_read`, one case
   per class in `READ_ERRORS`), task 1b
   (`test_operations_json_printed_on_exit_1`).
2. **An edited ops issue alongside its replacement.** The edited issue is
   flagged `edited` with no `related` issue, is handed to the human, and the
   pair is never flagged `duplicate`. Task 1a
   (`test_edited_issue_not_in_duplicate_set`).
3. **A race duplicate closed as not planned.** It is left out of the
   occurrence count. Task 1a (`test_occurrence_query_excludes_not_planned`),
   and checked live in V1.
4. **A malformed or forged triage comment.** A comment with no valid
   `outcome:` line, or one not written by a trusted agent identity, is not a
   triage record; the item is triaged afresh. Task 1a
   (`test_parse_latest_triage_ignores_malformed`).
5. **A failing item with a report newer than its triage.** It is triaged
   again, not shown with its stale outcome, including when the report and
   the triage fall on the same day. Task 3a states the rule (compare
   `latest_report` with `triage.at`); task 1b exposes both times in `--json`
   (`test_operations_json_row_fields`); task 1a
   (`test_parse_latest_triage_keeps_comment_time`).

## Files

| Repo | File | Change | Task |
|---|---|---|---|
| vergil-tooling | `src/vergil_tooling/lib/ops_queue.py` | create: read, rows, flags, occurrences, triage parse, sort | 1a |
| vergil-tooling | `tests/vergil_tooling/test_ops_queue.py` | create | 1a |
| vergil-tooling | `src/vergil_tooling/lib/trust.py` | expose `created_at: str` on `TrustedHit` and `IssueContent` | 1a |
| vergil-tooling | `tests/vergil_tooling/test_trust.py` | test the new `created_at` fields | 1a |
| vergil-tooling | `tests/vergil_tooling/test_vrg_issue_read.py` | test that `vrg-issue-read --json` serialises `created_at` | 1a |
| vergil-tooling | every other test file that constructs `IssueContent` or `TrustedHit` (about a dozen; find them with `vrg-git grep`) | pass `created_at` | 1a |
| vergil-tooling | `src/vergil_tooling/lib/ops_report.py` | make `EDITED_SKIPS` public | 1a |
| vergil-tooling | `src/vergil_tooling/bin/vrg_queue.py` | add the `operations` view: scope, text, JSON, exit codes, module docs | 1b |
| vergil-tooling | `tests/vergil_tooling/test_vrg_queue.py` | add the view's tests | 1b |
| vergil-tooling | `docs/site/docs/reference/cli-tools-overview.md` | name the new view | 1b |
| vergil-claude-plugin | `skills/epic-review/SKILL.md` | the operations mode | 3a |
| vergil-claude-plugin | `skills/hoshin/references/daily.md` | the chōrei's open queue and hand-off | 3b |
| docs | `docs/site/docs/management/operations-review.md` | create: the method page | 4 |
| docs | `docs/site/mkdocs.yml`, `docs/site/docs/management/index.md`, `docs/site/docs/management/hoshin-kanri.md` | nav entry and links | 4 |

## Delivery

| ID | Task | Repo | Kind | Group | Blocked by |
|---|---|---|---|---|---|
| 1a | `ops_queue` library: read the operations queue | vergil-tooling | code | G1 | - |
| 1b | `vrg-queue operations` view | vergil-tooling | code | G1 | 1a |
| D1 | Deploy: the vergil-tooling release that ships `vrg-queue operations` | vergil-tooling | deployment | - | 1a, 1b |
| V1 | Validate: `vrg-queue operations` against the live fleet | vergil-tooling | validation | - | D1 |
| 3a | `epic-review operations` mode | vergil-claude-plugin | code | - | D1, V1 |
| 3b | `hoshin` chōrei reads the open queue from `vrg-queue operations` | vergil-claude-plugin | code | - | D1, V1, 3a |
| 4 | Method page: the daily operations review | docs | code | - | 3a |
| doc-review | Documentation review: operations-review | vergil-tooling | doc review | - | 1b, 3a, 3b, 4 |
| retrospective | Retrospective: operations-review | .github | retrospective | - | doc-review, V1 |

**Groups.**

- **G1** (vergil-tooling), build order: 1a, 1b. 1b consumes 1a's interface
  directly and neither is useful alone; both are code tasks in one repo with
  no task between them.

**Security advisories.** GHSA-5fcc-2g9f-74hq is fixed by task 3a,
GHSA-2fhg-mjwq-9rvq by task 1a, and GHSA-4g46-pxc8-xc4q by task V1;
`file-tasks` retargets each from the planning issue to its task.

**No fixture runs.** The epic changes no language support, container image,
shared CI workflow or release tooling.

## Reset points

1. **After 1a and 1b (G1) merge: the vergil-tooling release.** The human cuts
   it, which installs the new `vrg-queue` on the release host and every
   running VM:

   ```bash
   cd ~/dev/projects/vergil-project/vergil-tooling
   vrg-release
   ```

   D1 then checks the release records and V1 becomes runnable. 3a and 3b
   wait for V1, so no skill switches to the view before it is checked live.

This is the only planned stop. The vergil-claude-plugin release that ships
3a and 3b is needed by no later task of this epic, so it is not a reset
point: the human cuts it on the usual cadence and runs `/reload-plugins` in
the reusable operations session afterwards.

---

### Task 1a: `ops_queue` library

**Files:**

- Create: `src/vergil_tooling/lib/ops_queue.py`
- Test: `tests/vergil_tooling/test_ops_queue.py`

**Interfaces:**

- Consumes: `trust.search_items`, `trust.read_issue`, `trust.Role`,
  `trust.Skipped`, `trust.TrustedHit.created_at` and
  `trust.IssueContent.created_at` (added by this task: expose the
  `_Content.created_at` the trust layer already reads, as an ISO 8601
  `str` like `TrustedComment.at`, a required field with no default;
  `ops_queue` parses it to a timezone-aware `datetime`), `ops_report.LABEL`, `ops_report.latest_state`,
  `ops_report.MARKER_FAILURE`, `MARKER_CANCELLED`, `MARKER_RECOVERED`,
  `ops_report._EDITED_SKIPS` (promote it to a public `EDITED_SKIPS` in
  `ops_report.py`, keeping its users), `epics.OPERATIONS`,
  `epic_chain.chain_child_states` (each child with its state),
  `epics.EpicRefusalError`, `github.target_org`,
  `github.NoInstallationError`, `github.AppAuthError`.
- Produces:
  - `TriageOutcome = Literal["close", "watch", "work-it", "fix-task"]`
  - `@dataclass(frozen=True) class Triage: day: date; at: datetime; outcome: TriageOutcome; fix_task: IssueRef | None`
    (`day` from the `ops-triage:` line, `at` the comment's time from
    `TrustedComment.at`)
  - `@dataclass(frozen=True) class OpsRow: org: str; ref: IssueRef; job: str; state: Literal["failing", "recovered"]; failures: int; cancels: int; recoveries: int; first_report: datetime; latest_report: datetime; run_url: str; triage: Triage | None; occurrences: int`
  - `FlagKind = Literal["not App-filed", "edited", "duplicate", "unlinked", "untrusted", "no operations epic", "more than one operations epic", "not read"]`
  - `@dataclass(frozen=True) class OpsFlag: kind: FlagKind; org: str; ref: IssueRef | None; related: IssueRef | None; error: str | None`
    (`related` is the receiver for `duplicate`, and `None` for every other
    kind)
  - `@dataclass(frozen=True) class OrgStatus: org: str; read: bool; error: str | None; open_count: int; epic: IssueRef | None; weekly_check: date | None`
    (`epic` the org's operations epic when exactly one is found, else
    `None`; `weekly_check` from the latest weekly-check marker on it, below)
  - `@dataclass(frozen=True) class OpsQueue: rows: tuple[OpsRow, ...]; flags: tuple[OpsFlag, ...]; orgs: tuple[OrgStatus, ...]`
  - `parse_latest_triage(comments: Sequence[trust.TrustedComment]) -> Triage | None`
  - `job_of(title: str) -> tuple[str, str] | None` (repo name, job) from
    `ops: <repo> / <job> failing`
  - `occurrence_query(repo: str, title: str, *, since: date) -> str` (`repo`
    is `owner/name`)
  - `read_operations(orgs: Sequence[str], *, now: datetime, authors: TrustedAuthors | None = None) -> OpsQueue`
  - `sort_rows(rows: Iterable[OpsRow]) -> list[OpsRow]`

Decisions the implementer cannot make alone:

- **Operations epic:** a trusted search in `<org>/.github` for open issues
  labelled `epic` + `operations` whose title starts with
  `epics.OPERATIONS.title_prefix`. Zero gives `no operations epic`, more than
  one `more than one operations epic`; in either case the org's open
  App-filed issues are still listed, and no `unlinked` or `not App-filed`
  flag is computed for it, and `epic` and `weekly_check` are `None`.
- **Weekly-check marker:** `trust.read_issue` on the operations epic with
  `roles={AGENTS}`; the latest `AGENTS` comment whose whole body is one line
  matching `^ops-weekly-check: (\d{4}-\d{2}-\d{2})$` gives `weekly_check`.
  Any other comment is ignored.
- **App-filed ops issues:** one `trust.search_items(f"org:{org} is:open
  label:{ops_report.LABEL}", kind="issue", roles={AUTOMATION})`. Hits whose
  `body_role` is `AUTOMATION` and whose title parses with `job_of` are the
  trusted set; skipped records whose `(kind, field)` is in `EDITED_SKIPS` are
  `edited`. A hit whose `body_role` is `AUTOMATION` but whose title does not
  parse with `job_of` is a `not read` flag on the item (error `title does not
  parse`), whether or not it is under the epic, and gives no row; it counts
  as App-filed, so it is never `not App-filed` or `unlinked`. Every other
  skipped record of that search is an `untrusted` flag naming its ref, with
  `error` the skip's kind and cause; nothing else is read from it. The
  command prints all of the search's skipped records on stderr with
  `trust.report_skipped`, metadata only, so `--json` and stderr agree.
- **`not App-filed`:** an **open** child of the epic (from
  `epic_chain.chain_child_states`, closed children left out) in neither the
  trusted set nor the edited set. **`unlinked`:** a trusted hit not among the
  epic's children.
- **`duplicate`:** within the trusted set only, more than one issue with the
  same `(repo, title)`; flag each issue but the oldest (lowest number), with
  `related` the oldest. An edited issue is never in this set.
- **`edited`:** the flag names only the skipped issue's ref, from the trust
  layer's skip record. Nothing else about the issue is read: no title, body
  or comment, and no newer issue is inferred. `related` is `None`.
- **Row facts:** `trust.read_issue(repo, number, roles={AUTOMATION, AGENTS})`.
  Report counts come from the body and the `AUTOMATION` comments by their
  first-line marker. The body report's time is the issue's creation time
  (`IssueContent.created_at`), which is also `first_report`; each comment
  report's time is its `TrustedComment.at`; `latest_report` is the latest of
  these. `run_url` from the latest report, matched on its line form: a
  failure or cancel report's `^- run: (https://\S+)$` line, or a recovery
  report's `^Recovered on \d{4}-\d{2}-\d{2}, (https://\S+)\.$` line (the
  trailing period not part of the URL); a latest report with neither
  form is a `not read` flag on the item, never an empty URL. State from
  `ops_report.latest_state`. Triage from the `AGENTS` comments only.
- **Triage parse:** the latest `AGENTS` comment whose first line matches
  `^ops-triage: (\d{4}-\d{2}-\d{2})$` and which has exactly one line matching
  `^outcome: (close|watch|work-it|fix-task)$`; `fix-task` requires exactly one
  `^fix-task: <owner>/<repo>#<N>$` line, and no other outcome may carry one.
  A comment that fails is not a triage record; the parse falls back to the
  next-latest valid one.
- **Occurrence count:** one search per distinct `(repo, title)` among the
  org's rows: `occurrence_query` returns
  `repo:<repo> label:ops-report in:title "<title>" created:>=<since> -reason:"not planned"`,
  where `repo` is `owner/name`, taken from the row's `ref` (never the bare
  name `job_of` gives), as `ops_report._search` builds it,
  with `since = now - 30 days`; count hits with the exact title and
  `body_role` `AUTOMATION`.
- **Failures:** `ops_queue.READ_ERRORS` is the tuple of exceptions one org's
  read can raise, defined for this view on its own terms:
  `github.GitHubAPIError`, `trust.TrustReadError`,
  `trusted_authors.TrustedAuthorsNotConfiguredError`, `ValueError` (the set
  `vrg_queue._VIEW_ERRORS` holds), plus `github.NoInstallationError` and
  `github.AppAuthError` (minting the org's App token) and
  `epics.EpicRefusalError` (which covers `epic_chain.ChainDriftError`). The
  library never imports the command. In
  `read_operations`, any of them raised for one org gives `OrgStatus(read=False, error=str(exc))` and a `not read`
  flag. An item whose `read_issue` fails gives a `not read` flag naming the
  item and no row for it, but the org's status stays `read=True`: its other
  rows and its `open_count` (which counts the item) stay valid, and only a
  failure of the org-level reads (the epic search, the App-filed search, the
  epic's children, the weekly-check marker read) sets `read=False`. Either way the view exits 1.
  `github.MissingGitHubTokenError`
  is re-raised.
- **`open_count`:** the org's open ops-labelled issues the view saw: every
  row, plus each item flagged `not read`, `edited` or `untrusted`. A
  `duplicate` issue is already a row; a `not App-filed` child is not counted.
- **Order (`sort_rows`):** `failing` before `recovered`; within each,
  `latest_report` descending; then `first_report` ascending.

- [ ] **Step 1: Write the failing tests.** In `test_trust.py`:
  - `test_trusted_hit_and_issue_content_carry_created_at`: both carry the
    issue's `createdAt` as its ISO 8601 string.

  In `test_vrg_issue_read.py`:
  - `test_json_serialises_created_at`: `vrg-issue-read <ref> --json` exits 0
    and its `issue.created_at` is the issue's `createdAt` string.

  In `test_ops_queue.py`, with `trust.search_items`, `trust.read_issue` and
  `epic_chain.chain_child_states` patched:
  - `test_parse_latest_triage_reads_outcome_and_fix_task`: a valid
    `fix-task` comment posted at `2026-12-01T09:00:00Z` gives
    `Triage(date(2026, 12, 1), datetime(2026, 12, 1, 9, tzinfo=UTC),
    "fix-task", IssueRef("vergil-project", "vergil-tooling", 42))`.
  - `test_parse_latest_triage_keeps_comment_time`: a triage at 09:00Z and a
    report at 15:00Z the same day give `latest_report > triage.at`; a
    report at 06:00Z that day does not.
  - `test_parse_latest_triage_ignores_malformed`: a comment with no
    `outcome:` line, one with two, and a `watch` comment carrying a
    `fix-task:` line are each ignored; an earlier valid one is returned.
  - `test_job_of_parses_report_title`: `"ops: vergil-tooling / nightly
    failing"` gives `("vergil-tooling", "nightly")`; `"something else"` gives
    `None`.
  - `test_occurrence_query_excludes_not_planned`: `occurrence_query(
    "vergil-project/vergil-tooling", "ops: vergil-tooling / nightly failing",
    since=date(2026, 11, 1))` equals the form above, with the qualifier
    `repo:vergil-project/vergil-tooling`.
  - `test_duplicate_names_oldest_trusted`: two trusted issues `#5` and `#9`
    for one job give one `duplicate` flag on `#9` with `related` `#5`.
  - `test_edited_issue_not_in_duplicate_set`: edited `#5` (body-edit skip)
    and trusted `#9` for the same job give one `edited` flag on `#5` with
    `related` `None`, no `duplicate`, and no read of `#5`.
  - `test_not_app_filed_and_unlinked`: an open epic child absent from both
    sets is `not App-filed`; a closed epic child absent from both sets is
    not flagged; a trusted hit not under the epic is `unlinked`.
  - `test_unparsed_app_title_is_not_read`: an `AUTOMATION` hit whose title
    `job_of` cannot parse gives a `not read` flag on the item and no row,
    both when it is an epic child (no `not App-filed` flag) and when it is
    not (no `unlinked` flag).
  - `test_other_skips_are_untrusted`: a skipped record that is not in
    `EDITED_SKIPS` (an issue whose body author is not the App) gives one
    `untrusted` flag with its ref and its kind and cause in `error`, no row,
    and no read of the issue; an `EDITED_SKIPS` record gives `edited`, not
    `untrusted`.
  - `test_weekly_check_marker`: the latest valid `ops-weekly-check:` comment
    on the epic gives `weekly_check`; a malformed one is ignored; none gives
    `None`.
  - `test_epic_count_flags`: zero and two operations epics give their flags,
    no `unlinked` flags, and `epic` `None`; exactly one gives `epic` its ref.
  - `test_row_counts_and_state`: a body failure, a cancel comment and a
    recovery comment give `failures=1, cancels=1, recoveries=1,
    state="recovered"`, and `run_url` is the recovery line's URL without its
    trailing period; a failing row's `run_url` comes from its `- run:` line.
  - `test_sort_rows_order`: the order rule above on four rows.
  - `test_read_operations_org_failure_is_not_read`, parametrized over every
    class in `READ_ERRORS` (`GitHubAPIError`, `TrustReadError`,
    `TrustedAuthorsNotConfiguredError`, `ValueError`, `NoInstallationError`,
    `AppAuthError`, `ChainDriftError` as an `EpicRefusalError`): org B's read
    raises it; org A's rows are returned and B's `OrgStatus` is `read=False`
    with the error, plus a `not read` flag. `MissingGitHubTokenError` is
    re-raised.
  - `test_item_read_failure_keeps_org_read`: in an org with three trusted
    issues, `read_issue` raising `TrustReadError` for one gives a `not read`
    flag naming that issue, rows for the other two, and the org's
    `OrgStatus` `read=True` with `open_count` 3.
  - `test_open_count_sets`: two rows, one `not read` item, one `edited` and
    one `untrusted` issue and one `not App-filed` child give `open_count` 5.
  - `test_weekly_marker_read_failure_is_not_read`: `read_issue` on the
    operations epic raising `TrustReadError` gives the org `read=False` with
    the error and a `not read` flag, never `weekly_check` `None` on a read
    org.
- [ ] **Step 2: Run them and see them fail.**
  `vrg-container-run -- pytest tests/vergil_tooling/test_ops_queue.py
  tests/vergil_tooling/test_trust.py tests/vergil_tooling/test_vrg_issue_read.py -q`:
  fails on the missing module and fields.
- [ ] **Step 3: Implement `ops_queue.py`** with the interfaces and decisions
  above, add the `created_at` fields in `trust.py` and pass a real value at
  every existing construction (tests included, never a default), and make
  `EDITED_SKIPS` public in `ops_report.py`.
- [ ] **Step 4: Run them and see them pass.**
- [ ] **Step 5: Refactor** with the tests green: build the App-filed search
  and its filtering from `ops_report._search`'s query and filter logic,
  shared through a public helper in `ops_report.py`, instead of a second
  copy in `ops_queue`; rerun the tests. Then the full gate:
  `vrg-container-run -- vrg-validate` passes.
- [ ] **Step 6: Commit** with `vrg-commit --type feat --scope ops-queue`.

### Task 1b: `vrg-queue operations` view

**Files:**

- Modify: `src/vergil_tooling/bin/vrg_queue.py`
- Modify: `docs/site/docs/reference/cli-tools-overview.md`
- Test: `tests/vergil_tooling/test_vrg_queue.py`

**Interfaces:**

- Consumes: everything task 1a produces;
  `trusted_authors.vergil_orgs(trusted_authors.load_trusted_authors())`.
- Produces: the command line `vrg-queue operations [--repo OWNER/REPO]
  [--json]`, and this JSON object, which tasks 3a and 3b read:

  ```json
  {
    "orgs": [{"org": "vergil-project", "status": "read", "error": null, "open": 3,
              "epic": {"owner": "vergil-project", "repo": ".github", "number": 1541},
              "weekly_check": "2026-11-30"}],
    "flags": [{"kind": "duplicate", "org": "vergil-project",
               "ref": {"owner": "…", "repo": "…", "number": 9},
               "related": {"owner": "…", "repo": "…", "number": 5},
               "error": null}],
    "rows": [{"org": "…", "ref": {…}, "job": "nightly", "state": "failing",
              "failures": 2, "cancels": 0, "recoveries": 1,
              "first_report": "2026-11-28T06:00:00Z",
              "latest_report": "2026-11-30T06:00:00Z",
              "age_days": 2, "run_url": "https://…",
              "triage": {"date": "2026-11-29", "at": "2026-11-29T09:12:00Z",
                         "outcome": "fix-task",
                         "fix_task": {"owner": "…", "repo": "…", "number": 42}},
              "occurrences": 2}]
  }
  ```

  `status` is `read` or `not read`; `epic` is `null` when the org has no
  operations epic or more than one; `weekly_check` is `null` when the org
  has no marker or no single epic; `triage` is `null` when there is none; `fix_task` is `null`
  unless the outcome is `fix-task`; `related` is `null` except on a
  `duplicate` flag; `age_days` is the whole days from the row's
  `first_report` to the `now` the command passes to `read_operations`;
  `open` is the org's `open_count`.

Decisions:

- `operations` is a third task-view-like choice, outside `_VIEWS`, so a bare
  `vrg-queue` never shows it. `--sort`, `--size` and `--root` are refused
  with it, as for the other non-planning views. It is dispatched before
  `main` calls `github.current_repo()`, which it never calls: its default
  scope needs no current repo, so it runs outside a git checkout.
- Scope: with no `--repo`, every org of `vergil_orgs`; with `--repo`, that
  repo's owner only. Each org is read inside `github.target_org(org)`.
- Text output: the flags first, one line each, then one table of rows in
  `sort_rows` order, then a line per org with no open ops issues
  (`<org>: no open ops issues`) or not read (`<org>: not read: <error>`).
- `--json` is printed on every exit once the scope is resolved, 1 included.
  A usage error, a trusted-authors configuration error or a missing token
  before that exits 1 with no JSON, as the other views do.
- The module docstring gains an `operations` paragraph stating the scope,
  the exit codes and the `--json` exception, and why.

- [ ] **Step 1: Write the failing tests,** with
  `ops_queue.read_operations` patched to return fixed `OpsQueue`s:
  - `test_operations_json_row_fields`: the JSON object matches the shape
    above field for field.
  - `test_operations_age_days`: with `now` fixed, a row whose
    `first_report` is 2 days and 23 hours earlier gives `age_days` 2.
  - `test_operations_exit_0_clean`, `test_operations_exit_2_flags`,
    `test_operations_exit_1_not_read` (1 also when flags exist, and when the
    only failure is an item's `not read` flag in an org whose status is
    `read`).
  - `test_operations_json_printed_on_exit_1`: stdout parses as JSON and holds
    the read org's rows and the `not read` org.
  - `test_operations_no_json_before_scope`: a missing trusted-authors
    configuration exits 1 with empty stdout and the error on stderr.
  - `test_operations_repo_narrows_to_owner`: `--repo vergil-project/docs`
    calls `read_operations(["vergil-project"], …)`.
  - `test_operations_default_scope_is_vergil_orgs`.
  - `test_operations_needs_no_current_repo`: with `github.current_repo`
    raising, `vrg-queue operations --json` still reads `vergil_orgs` and
    prints JSON.
  - `test_operations_refuses_sort_size_root`.
  - `test_bare_run_omits_operations`.
- [ ] **Step 2: Run them and see them fail.**
  `vrg-container-run -- pytest tests/vergil_tooling/test_vrg_queue.py -q`.
- [ ] **Step 3: Implement** the view in `vrg_queue.py` and add it to
  `cli-tools-overview.md`'s `vrg-queue` entry.
- [ ] **Step 4: Run them and see them pass.**
- [ ] **Step 5: Refactor** with the tests green: serialise refs and dates
  through the helpers the existing `vrg-queue` views use for their `--json`,
  not new ones; rerun the tests. Then `vrg-container-run -- vrg-validate`
  passes.
- [ ] **Step 6: Commit** with `vrg-commit --type feat --scope vrg-queue`.

### Task D1: Deploy the vergil-tooling release (deployment)

- **Intro:** Gate the skill changes on the vergil-tooling release that ships
  `vrg-queue operations` (spec 6.6). The release installs it on the release
  host and every running VM, so nothing is left over; this task is the
  release's gate.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-tooling#<1a>` and `#<1b>` each exit 0.
- **Procedure:** run the two checks above and record the release version the
  records name.
- **Acceptance:** both checks exit 0; the comment names the release version.

### Task V1: Validate `vrg-queue operations` against the live fleet (validation)

- **Intro:** The unit tests patch every GitHub read. This checks the view
  against the real orgs, App tokens and search qualifiers.
- **Preconditions:** D1 is closed.
- **Procedure:**
  1. `vrg-queue operations --json > <scratch>/ops.json; echo $?`.
  2. For each org in `vrg-trusted-authors --json`'s `orgs`, run the chōrei's
     current open-queue search,
     `vrg-issue-read --owner <org> --state open --roles automation --json --search 'label:ops-report'`,
     and compare its JSON refs with that org's rows. Compare that org's
     `edited` flags with the skipped-item lines the same command prints on
     stderr for an `edit` of `body` or an `event` on `title`, and its
     `untrusted` flags with every other skipped-item line there.
  3. Pick one job with an issue closed as not planned in the last 30 days, if
     any, found through the trust layer with
     `vrg-issue-read --owner <org> --state closed --roles automation --json --search 'label:ops-report reason:"not planned" created:>=<since>'`,
     and check its row's `occurrences` leaves it out.
  4. `vrg-queue operations; echo $?` and check the text output shows the
     same flags and rows.
- **Acceptance:** every org's `status` is `read`; for every org the rows
  match step 2's JSON refs and the `edited` and `untrusted` flags together
  match its skipped-item lines; step 3 holds, or no such issue exists and the comment says so;
  the exit code is 0 or 2 and agrees with the flags present.

### Task 3a: `epic-review operations` mode

**Files:** Modify `skills/epic-review/SKILL.md`.

**Interfaces:** Consumes 1b's JSON object and exit codes. Produces the
triage comment format (Global Constraints) that 1a parses.

Changes:

- **Frontmatter `description`:** add the operations mode and its trigger
  phrases ("review operations", "ops review", "review the operations queue"),
  and "four counts".
- **Choosing the mode:** the `operations` keyword (fleet-wide by default,
  `--repo` narrows to that org); the trigger phrases; a label-table row
  `epic` + `operations` → operations mode with `--repo <owner>/<repo>`,
  placed above the development-epic row. **No argument:** four counts, the
  three from bare `vrg-queue` plus the fleet-wide operations count from
  `vrg-queue operations --json` (the sum of `open` over read orgs), with any
  `not read` org named beside it; its exit 1 does not stop the menu, and an
  exit 1 with empty stdout shows the count as "not read" with stderr.
- **Refusals:** the not-an-epic line names operations too.
- **A new `## Operations mode` section,** with the steps of spec 6.3 as
  written: Collect (flags, then the table; exit 2 is flags, exit 1 is `not
  read` orgs reported as not read, the rest reviewed, and an item's `not
  read` flag handed to the human while its org's other rows are reviewed as
  usual; an exit 1 with empty
  stdout stops the review with stderr shown, as the queue was not read);
  Triage (only failing items with no triage or with `latest_report` after
  `triage.at`; the
  failed log read with `vrg-gh run view <id> --repo <repo> --log-failed` in
  the conversation only, a one-line cause in the agent's own words; other
  failing items shown with their recorded outcome and fix-task ref);
  recovered items with how long they have been green; one confirmation for
  the whole table, no batches of four (say so, since the shared procedure
  batches); item outcomes; flag outcomes (close as duplicate as not planned;
  unlinked placed under the org's operations epic with `vrg-epic-move
  --epic <owner>/<repo>#<number> --task <ref>`, the epic taken from the
  org's `epic` in the JSON, which links an issue with no parent and
  re-parents one under another epic; `edited`, `untrusted` and the rest handed to the
  human, the review reading and changing nothing about them);
  Record (a triage comment only on each item triaged in this review, and on
  an already-triaged item whose outcome the human changed; an item shown
  with its recorded outcome and kept gets none; each written to a temp file
  and posted with `vrg-gh issue comment … --body-file`; **close** as
  completed, **close as duplicate** as not planned; fix tasks filed with
  `vrg-issue-create --epic adhoc --repo <job's repo>` after the human
  approves the text); the weekly check (run for each read org whose `epic`
  is not `null` and whose `weekly_check` is `null` or falls before the
  current ISO week's Monday; it raises that org's rows whose `age_days` is
  above 7 and those whose `occurrences` is above 1, each decided with the
  usual item outcomes in the same confirmation; once it is done, post a comment whose whole
  body is `ops-weekly-check: <YYYY-MM-DD>` on the epic the org's `epic`
  names, so later reviews that week skip it; an org whose `epic` is `null`
  carries an epic-count flag and is skipped, which the tallies say);
  tallies.
- **The log-text rule** of §7, stated in the Triage and Record steps and
  applied to the work-it opener and fix-task text.

- [ ] **Step 1:** make the changes above.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` passes.
- [ ] **Step 3:** commit with `vrg-commit --type feat --scope epic-review`.

### Task 3b: the `hoshin` chōrei reads the open queue from `vrg-queue operations`

**Files:** Modify `skills/hoshin/references/daily.md`.

Changes:

- **Check: Failed and cancelled runs, output 3 (Open queue):** from
  `vrg-queue operations --json`: the count, then each row's ref, job and
  state; the view's flags listed plainly, never as clean, in place of the
  check's own flag list for the open queue. A `not read` org is named as
  **not read** with its error; an exit 1 with empty stdout reports the
  whole open queue as **not read**, with stderr.
- **Tool:** replace the per-org epic search, `vrg-epic-audit` and the
  open-queue search with `vrg-queue operations --json`. Keep the window
  searches (Opened, Reported), the per-issue reads they need, and the
  run-history backstop unchanged. The check's `Tool:` field then reads:
  `vrg-queue operations --json` for the Open queue; `none yet` for Opened,
  Reported and Not reported, followed by their remaining queries.
- **Brief:** the check is a changed `Tool: none yet` check, so under
  `logbook.md`'s brief rule this task posts the check's refreshed brief, as
  merged, as a comment on the planning issue the check names
  (vergil-project/.github#1317), naming the brief it replaces. The task
  closes when its PR merges, before any plugin release exists, so the brief
  links `daily.md` at the PR's merge commit rather than at a release tag.
- **Chōrei checklist step 6:** open ops issues are not decided here; they
  are handed to the operations review. Everything else, the Not reported
  failures included, is still decided here.
- **Chōrei end:** point the human to `/vergil:epic-review operations`.
- The shūrei's use of the check needs no separate change; confirm it still
  reads correctly.

- [ ] **Step 1:** make the changes above.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` passes.
- [ ] **Step 3:** commit with `vrg-commit --type feat --scope hoshin`.
- [ ] **Step 4:** once the PR merges, post the refreshed brief on
  vergil-project/.github#1317 as above.

### Task 4: method page

**Files:** Create `docs/site/docs/management/operations-review.md`; modify
`docs/site/mkdocs.yml` (nav entry `Operations review:
management/operations-review.md` after `Hoshin kanri`),
`docs/site/docs/management/index.md` and
`docs/site/docs/management/hoshin-kanri.md` (a link each).

The page covers spec 6.5: when (every working morning after `hoshin start`,
in a reusable operations session; on demand; the weekly check in the first
review of each week, recorded by a marker on each org's operations epic); what, in order (flags, failing, recovered); what to
decide for each item and flag, and what each outcome means, as task 3a's
skill states them; what the review does not cover (failures outside the
operations queue, which the chōrei handles); what happens after (working an
item in its own session, closing the ops issue by hand once dealt with).

- [ ] **Step 1:** write the page and links.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` passes.
- [ ] **Step 3:** commit with `vrg-commit --type docs --scope management`.

### Task doc-review: Documentation review: operations-review

Filed in vergil-tooling, where the bulk of the sweep lands (the `vrg-queue`
reference and guides). Sweep vergil-tooling's site docs, the plugin's skill
docs (`docs/site/docs/skills/index.md`), the docs repo's Management section,
and `.github` for anything the epic left stale; spawn a same-repo doc task in
each repo that needs work.

### Task retrospective: Retrospective: operations-review

Filed in `.github` with `--kind retrospective`, run with
`epic-retrospective` once every other task is closed.
