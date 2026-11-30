# Audit B: release, PR pipeline and record keeping. Where we parse text we wrote

Scope: `vergil-tooling/src/vergil_tooling` release, PR-pipeline and record-keeping modules and their `bin/` entrypoints, as briefed.
Paths are relative to `vergil-tooling/src/vergil_tooling/` unless prefixed. All line numbers are from the `develop` main checkout as read on 2026-11-30.
Other auditors own `rulings`, `merge_review`, `epics`, `issue_body`, `pr_body` and `linkage`. Where a finding here depends on one of those parsers, I say so and name the parser, but I do not audit it again.

Priority key:

- **P1**: gating or control flow that depends on text we produce.
- **P2**: text we produce, read back only for reporting or display, or for low-impact control.
- **P3**: third-party or human text, or very low impact.

---

## Part 1. Conversion candidates (we produce the text we parse)

### B1. Release tracking issue: the JSON state block inside markdown (hybrid) (P1)

- **Parser:** `lib/release/state.py:267` `parse_state`. `_span` at `:157` finds the markers with the regexes at `:29-31`, and `_FENCE_RE` at `:31` extracts the JSON. Callers:
  - `lib/release/tracking.py:387` `read_state`, and `:415` `write_state`, which does a read-modify-write through `state.upsert_state` at `state.py:324`.
  - `lib/release/resume.py:169` `_found_state`.
  - `lib/release/supersede.py:209`, `lib/release/rebuild.py:338` and `lib/release/preflight.py:680,1838`.
- **Producer:** `state.py:146` `render_state`, written by `tracking.py:415` `write_state` after every stage and every posted record.
- **Carrier:** the GitHub issue body. The block is `<!-- vrg-release:state:begin -->` followed by a fenced ```` ```json ```` block, then `<!-- vrg-release:state:end -->`.
- **Mechanism:** HTML-comment markers found by an anchored multiline regex, then a fenced-block regex, then `json.loads`. The key set must match exactly (`_check_keys`, `:221`).
- **Who produces it:** us (`vrg-release`, running as the human). Humans can also edit the body, and `tracking._guard` (`:353`) applies the identity rule to that.
- **Decisions that depend on it:** every release resume decision. These include:
  - which stages are `done` (`resume.py:242`, `orchestrator.py:180`)
  - the tag, CD runs and failed jobs
  - `records_posted`, which drives idempotent posting in `records.py:346`
  - `supersedes` and `absorbed`
  - `install_version` and `install_commit`
  - `back-merge-bump` in `done`, which controls branch reuse (`preflight.py:689`)
- **Known failure modes:**
  - CRLF from the web editor is handled by `_lf`. There are tests at `tests/vergil_tooling/test_release_state.py:201,208`.
  - Duplicated or unpaired markers raise errors (`_span`, `:167-175`).
  - **There is no schema version.** Version skew is inferred only from unknown stage names in `done` (`resume.py:185-196`: "written by another tooling version. Resume with that version"). Any added field makes older tooling refuse the block as having "unknown key(s)". Spec #1440 §4.2 states the strict-key rule.
  - The version is cross-checked against the issue title (`tracking.py:402`), so two carriers must agree.
- **JSON already present:** yes. The payload is JSON. Only the envelope (markdown plus marker regex) is fragile.
- **Suggested direction:** add `schema` and `schema_version` keys to the document. Consider one well-known envelope shared across the fleet, such as `<!-- vergil:v1 kind=release-state -->` plus a fenced JSON block, parsed by a single library function. Keep the issue-body carrier, since the identity guard depends on it.

### B2. Release progress checklist in the tracking issue body (P2, with a P1 hazard)

- **Parser:** `lib/release/checklist.py:48` `parse`. `_ITEM_RE` at `:37` matches `- [x] stage`, and the block is delimited by `BEGIN`/`END` at `:17-18`. Used by `tick` at `:80`, which rebuilds the whole block from the parsed names. Called from `tracking.py:445` `tick_stage` and `:431` `ensure_checklist`.
- **Producer:** `checklist.render` at `:25`, via `orchestrator.py:128,221-223`.
- **Carrier:** the issue body, inside an HTML-comment-delimited block of markdown task-list lines.
- **Mechanism:** substring `index()` for the markers, then a per-line regex.
- **Who produces it:** us. A human may tick a box in the UI.
- **Decisions that depend on it:** resume no longer reads it. `resume.py:162` says it is "never a fallback to the checklist", and the state block (B1) is authoritative. However, `tick` raises `ChecklistError` when a stage name is missing from the parsed block. A hand-edited or garbled checklist therefore fails a stage write. The `<!-- vrg-release:progress -->` marker is also a **classification key** (see B3).
- **Known failure modes:**
  - Unlike `state.py`, `_block_inner` uses `body.index()` with no count check, so duplicate markers silently use the first pair.
  - It has no CRLF normalisation. `\s*$` happens to absorb `\r`.
- **JSON form:** the state block's `done` list holds the same facts.
- **Suggested direction:** render the checklist from `StateBlock.done` as display-only. Stop parsing it, so that `tick` becomes "re-render from state".

### B3. Identifying a release tracking issue by title `release: X.Y.Z` and the progress marker (P1)

- **Parsers:**
  - `lib/release/__init__.py:17,54-63` `is_release_tracking_issue`. Its callers in the roadmap, activity log and drift audit exclude these issues.
  - `lib/release/resume.py:40,115`, which discovers open releases to resume or block on. It uses `gh issue list` JSON titles.
  - `lib/release/rebuild.py:60,290`.
  - `lib/release/tracking.py:402`, which requires the title to equal `release: {state.version}`.
- **Producer:** the tracking issue is created by `prepare` with title `release: X.Y.Z` (see the `tracking.py` render).
- **Carrier:** the issue title (free text), plus a body marker.
- **Mechanism:** regex on the title, and a substring test for the marker.
- **Who produces it:** us. A human could open an issue with the same title, which the trust re-read mitigates.
- **Decisions that depend on it:** "is a release in flight" and the resume target (gating a new release), and exclusion from epic observability (issue #1984).
- **Failure modes:** the docstring (`__init__.py:13-17`) records that a bare `release:` prefix once caught a real epic about the release pipeline. The regex was tightened in response.
- **JSON form:** the state block has `version`, but discovery is by title search.
- **Suggested direction:** make discovery a label (for example `vergil:release-tracking`) plus the schema'd state block (B1). Treat the title as display only, or keep it as a cross-check.

### B4. "Released:" records: an HTML-comment key on a prose comment, parsed by two independent readers (P1)

- **Parsers:**
  - `lib/release/records.py:145-158` `counting_record`, an exact marker line match used for idempotency.
  - `bin/vrg_release_record.py:81-83` (`_MARKER_RE`) and `:225-258` (`_newest_record`), which picks the newest version as release evidence.
- **Producer:** `lib/release/records.py:92-130`. `marker()` builds `<!-- vrg-release:released:<owner>/<repo>:vX.Y.Z -->`, and `record_body()` adds the prose lines `Released:`, `- Release:`, `- Closed by:`, `- Install:` and `- Supersedes:`.
- **Carrier:** an issue comment on every task the release contains.
- **Mechanism:** the marker line alone on a stripped line. The prose fields are **not** parsed back. `vrg-release-record` re-derives PRs and merge commits from GitHub and the tag from the version.
- **Who produces it:** us (`vrg-release`, as the human). Only comments whose author and last editor hold the human role count (`RECORD_ROLES`, `:60`).
- **Decisions that depend on it:**
  - Posting idempotency: "no issue gets two".
  - `vrg-release-record check` verdicts pass, fail or none, with exit codes 0, 3 or 4. These are the release evidence consumed by validation tasks (spec #1440 §4.10).
- **Failure modes:**
  - The two readers encode the grammar twice: an f-string in `records.py:94` and a regex in `vrg_release_record.py:82`. Drift between them would make records "found" by one and not the other.
  - The repo segment `[^\s:]+` excludes `:`, which is fine for GitHub names.
- **JSON form:** the output of `vrg-release-record` is JSON (`:24-27`), which is the good pattern. The record itself has no JSON form.
- **Suggested direction:** carry a fenced JSON payload in the comment, holding `{schema, version, repo, tag, release_url, closed_by: [{pr, merge_commit}], install, supersedes}`, with the prose rendered for humans. Use one shared `parse_release_record()`.

### B5. Supersede link: a prose comment searched by GitHub full-text search, then matched by `startswith` (P1)

- **Parser:** `lib/release/rebuild.py:256-311`. `_predecessor` runs `gh issue list --search '"Superseded by release X" in:comments'`, and `_closes_as_superseded` checks `comment.body.startswith(marker)`.
- **Producer:** `lib/release/supersede.py:417`. It posts `Superseded by release {new}: {issue_url}\n\n...` via `gh issue close --comment`.
- **Carrier:** the closing comment on the superseded tracking issue.
- **Mechanism:** search-index phrase match, then a `startswith` on the exact string, which includes the URL.
- **Who produces it:** us, as the human.
- **Decisions that depend on it:** `rebuild` finds the release this one superseded and its issue list (`:338`). More than one match is refused (`:296-298`).
- **Failure modes:**
  - It depends on GitHub search-index latency and phrase tokenisation.
  - Any change to the prose wording breaks the lookup.
  - The new release's own state block already records `supersedes` (B1), so this duplicates a fact.
- **JSON form:** `StateBlock.supersedes` exists on the *new* issue. The *old* issue has no structured back-link.
- **Suggested direction:** add `superseded_by` to the old issue's state block (a final write before close), or derive the predecessor from the new block's `supersedes`.

### B6. Install report scraped from install-command stdout (P1)

- **Parser:** `lib/release/install.py:36-40` (`_REPORTED_RE`, which matches `installed vX.Y.Z (commit <sha>)`) and `:106-117` `reported_install`. The last match in the mixed stdout and stderr wins.
- **Producer:** `bin/vrg_tooling_install.py:46`, which prints `vrg-tooling-install: installed {ref} (commit {sha})`.
- **Carrier:** the stdout of an arbitrary `[publish].install` shell block. The output is interleaved with other commands' output.
- **Mechanism:** an unanchored regex over all the output.
- **Who produces it:** us, but mixed with third-party output in the same stream.
- **Decisions that depend on it:** `install_version` and `install_commit` in the state block (B1), and the `- Install:` line of every Released record (B4).
- **Failure modes:** any other tool printing a similar phrase would be taken as the report, and the last line wins. A missing report is silently "ran (`[publish].install`)" rather than an error. That is by design for non-vergil installs.
- **JSON form:** none.
- **Suggested direction:** `vrg-tooling-install --report-file <path>` (or `$VRG_INSTALL_REPORT`) writes `{schema, version, commit}`, and the release reads that file instead of scraping the output.

### B7. Release groups: a one-line grammar in epic comments (P1)

- **Parser:** `lib/release_groups/record.py:119` `parse_record`. It uses `_FIRST_LINE_RE` (`:37-40`), `_MEMBER_RE` (`:34`) and `Reason:` lines (`:135-138`).
  - The log is read by `read_log` (`:198`) and `groups_of` (`:207`).
  - Consumers:
    - `lib/release_groups/pr_check.py`, the whole-group rule, called from `bin/vrg_submit_pr.py:1107-1138`, `bin/vrg_pr_workflow.py:680,1174` and `lib/pr_workflow/batch_rules.py:317`.
    - `lib/pr_path.py`, through `_whole_group_refusal`.
    - `lib/release_groups/guard.py:18`, which refuses a move, route or transfer.
    - `lib/release_groups/rules.py` and `audit.py`.
- **Producer:** `lib/release_groups/record.py:159` `render_record`, posted by `lib/release_groups/write.py:161-178` and `:380`.
- **Carrier:** comments on the epic. The format is `release-group G<n> rev <m>: <owner/repo#N ...>|dissolved`, plus an optional `Reason:` line. The highest revision wins.
- **Mechanism:** `startswith("release-group ")`, then a fullmatch regex on line 1.
- **Who produces it:** us (the human or agents roles).
- **Decisions that depend on it:**
  - Submit, arm and push refusals of PRs that close part of a group or close it out of order.
  - Refusals of task moves and transfers.
- **Failure modes:**
  - A first line that starts `release-group` but is malformed raises an error, scoped to its group, and the PR is refused (fail closed).
  - A human comment that happens to begin `release-group` becomes an error.
  - Revision ordering depends on parsed ints.
- **JSON form:** `vrg-release-group list --json` exists for output (`bin/vrg_release_group.py:9-10`). The record itself has none.
- **Suggested direction:** a fenced JSON record per comment, holding `{schema, group, rev, members, dissolved, reason}`, with a one-line prose summary for humans.

### B8. Batch PR detection and merge method from counting `Closes` lines in the PR body (P1)

- **Parsers:**
  - `lib/pr_workflow/batch_rules.py:98-108`. `batch_closes` returns the body's `Closes` refs when there is more than one.
  - `lib/pr_path.py:335`, where `merge_method` returns `"REBASE" if batch_rules.batch_closes(body) else "SQUASH"`.
  - `bin/vrg_pr_workflow.py:1203-1211`, the batch-check.
  - `lib/epic_audit.py:142-153` `_refs_to_check`, which selects the tasks to close as drift.
  - `lib/pr_workflow/batch_rules.py:416` `check_closing_refs`, which cross-checks against GitHub's closing references.
- **Producer:** the PR body that `vrg-submit-pr` and `report-ready` render. That rendering is the other auditor's (`pr_body`). The underlying regex is `lib/linkage.py:26` `LINKAGE_RE` and `:194` `extract_tracking_refs`.
- **Carrier:** the PR body (markdown).
- **Mechanism:** a linkage regex. More than one `Closes` line means a batch.
- **Who produces it:** us. A human may edit the body, and the trust layer judges that.
- **Decisions that depend on it:**
  - **The merge method** (squash or rebase) armed on GitHub.
  - Batch rules, the whole-group check and drift auto-closing.
- **Failure modes:**
  - A human who adds a second `Closes` line silently turns a PR into a "batch", which changes the merge method. `check_closing_refs` catches some disagreement with GitHub's own list.
  - The relay-ref JSON (`pr-workflow.json`, field `issues`) already knows whether this is a batch, but it is not used here.
- **JSON form:** yes. The relay ref's `WorkflowState.issues` (`lib/pr_workflow/state.py`, `SCHEMA_VERSION = 2`) and the batch marker (B13).
- **Suggested direction:** decide batch-ness and merge method from the trusted relay-ref JSON or GitHub's `closingIssuesReferences`. Use body lines only as the GitHub autoclose side-effect, never as input.

### B9. PR's task issues for the agent gates: body linkage first, relay JSON as fallback (hybrid) (P1)

- **Parsers:**
  - `lib/finalize_watch.py:616-628` `task_issue_refs`. It reads the trusted PR body's linkage refs. Only **when there are none** does it use the trusted relay-ref JSON `issues` (`ready_state`, `:554-581`).
  - `lib/agent_audit.py:660-673` `_task_refs`, the same body parse with no fallback.
- **Producers:** the PR body (other auditor's `pr_body`) and the relay ref `refs/vergil/pr-workflow/<branch>` holding `pr-workflow.json` (`lib/pr_workflow/github_transport.py:38-40`).
- **Carrier:** the PR body (markdown) and a git ref payload (JSON).
- **Mechanism:** `linkage.extract_tracking_refs`, then `json.loads` of the relay blob.
- **Who produces it:** us.
- **Decisions that depend on it:** `agent_gates.evaluate`, which is the merge-review coverage gate in the finalize watch, plus the daily agent-merge audit findings.
- **Failure modes:** the body wins over JSON, so the less structured source takes precedence. The relay ref may be deleted after merge, which is presumably why the body is primary.
- **JSON form:** yes (the relay ref).
- **Suggested direction:** persist the task list durably in a structured carrier that survives the merge. Options are a fenced JSON block in the PR body written by submit, or a merge-time note or ref. Make it primary and the body linkage a cross-check.

### B10. Release issue list: GitHub closing refs intersected with body `Closes` lines (hybrid) (P1)

- **Parser:** `lib/pending_release.py:680-776`. `trusted_closing_refs` and `_closing_refs` count a closing reference only if a `LINKAGE_RE` close-family line in a trusted body names it (`:743-749`), or a trusted actor hand-linked it.
- **Producer:** the PR body (`pr_body`, another auditor's scope). The closing references themselves are GitHub's JSON.
- **Carrier:** the PR body, plus GraphQL.
- **Mechanism:** a regex over the body, intersected with structured `closingIssuesReferences`.
- **Who produces it:** mixed. We write the body, and GitHub produces the closing-reference graph.
- **Decisions that depend on it:** `StateBlock.issues`, meaning which tasks get Released records (B4). Also `vrg-release-record check` (`bin/vrg_release_record.py:261-300`), which decides which closing PRs' merge commits must be ancestors of the tag.
- **Failure modes:** a body reworded so the line no longer matches drops an issue from the release, with only a warning (`:770`).
- **JSON form:** yes, `closingIssuesReferences`. The body acts as the trust filter.
- **Suggested direction:** the trust intent ("a trusted actor declared this closing") could be met by a trusted structured record, such as the B9 JSON task list, rather than a body regex.

### B11. Writer-commits ledger: TSV matched by commit subject (P1)

- **Parser:** `lib/writer_ledger.py:167-196` (`_lines` and `parse_entries`, which split on `\t` into exactly three fields), and `:249` `check`, the gate.
- **Producer:** the same module's append path (`commit_entry`). The subject is read from git.
- **Carrier:** the file `build/.vergil-state/issue-implement/<N>/writer-commits`.
- **Mechanism:** line and tab split. Commits are matched **by subject, not SHA** (docstring `:17-23`).
- **Who produces it:** us.
- **Decisions that depend on it:** the issue-implement gate, which refuses a run whose `<base>..HEAD` commits are not all in the ledger, including after a rebase.
- **Failure modes:**
  - Subjects containing tab, CR or LF are refused at write.
  - Two commits with the same subject are ambiguous. The `after_rebase` "exactly once" check partially guards this.
  - There is no format version.
- **JSON form:** none. Sibling state (`batch` marker, `merge-review/`) is JSON.
- **Suggested direction:** JSON Lines with `{schema, kind, sha, subject, patch_id?}`. A `git patch-id` would be a far stronger rebase-stable key than the subject.

### B12. Commit subjects as control keys: `(#N)` suffixes, release chore subjects, freeze subject (P1)

- **Parsers:**
  - `lib/pr_workflow/batch_rules.py:71` (`_SUBJECT_REF_RE = r" \(#([0-9]+)\)$"`) and `:358-391` `check_commit_per_issue`, with one commit per issue in order.
  - `bin/vrg_pr_workflow.py:1236-1246`, which uses `merge_review.record.subject_issue` (`lib/merge_review/record.py:436`, another auditor's scope).
  - `lib/release/prepare.py:224-227`. `_prepare_commit_exists` checks whether `chore(release): prepare X` is in `git log --format=%s` output, which makes that stage idempotent.
  - `lib/release/bump.py:18,237-244`. It reuses an existing bump branch when its single commit subject equals `chore(release): bump version to X`.
  - `lib/promote.py:50,181-189,232-236`. A freeze commit is recognised by its exact subject `chore(release): freeze internal refs to <tag>`. The diff check follows.
  - `lib/linkage.py:142-143` `_MERGE_PR_RE` and `_SQUASH_PR_RE`, used by `lib/ci_evidence.py:787-800` (the fallback) and `bin/vrg_resolve_tracking_issue.py`.
- **Producers:**
  - `vrg-commit`, which builds the subject with `lib/commit_message.py:51-69`.
  - `prepare.py:252` and `bump.py`.
  - The freeze commit comes from vergil-actions CD via `vrg-freeze-refs`, in another repo.
  - GitHub generates squash and merge subjects from our PR titles.
- **Carrier:** git commit messages.
- **Mechanism:** an exact string or suffix regex on the subject.
- **Who produces it:** us, except the GitHub merge-subject wrappers.
- **Decisions that depend on it:**
  - Batch validity at submit, report-ready and batch-check.
  - Release stage idempotency and branch reuse.
  - Whether `promote` accepts a tag that is not on `main`.
- **Failure modes:**
  - `" (#N)"` is overloaded. It is our issue-ref convention on batch commits and GitHub's PR-number convention on squash subjects. `pending_release.py:14-16` notes that rebase-merged batch commits "carry issue numbers, not the PR number". `extract_merge_pr` would misread a batch commit's issue number as a PR number. It is only a fallback in `ci_evidence` and the manual `vrg-resolve-tracking-issue`, so the likely impact is low, but the ambiguity is structural.
  - The subjects are also consumed by git-cliff (`lib/changelog.py`) for the changelog.
- **JSON form:** none.
- **Suggested direction:** use git trailers with a machine prefix (for example `Vergil-Issue: owner/repo#N` and `Vergil-Kind: release-prepare`), parsed with `git interpret-trailers --parse` or `%(trailers:key=...)`. Keep subjects for humans and git-cliff.

### B13. Batch marker file (JSON, the good pattern) (P2, context)

- **Parser:** `lib/pr_workflow/batch_marker.py:162-185` `_parse`. The key set must equal `{issues, base_sha}` exactly.
- **Producer:** `:147-157` `write_markers`, written atomically with mode 600.
- **Carrier:** the file `build/.vergil-state/issue-implement/<N>/batch`.
- **Decisions that depend on it:** batch resume, `extract`, and in-flight detection (`lib/in_flight.py`).
- **Note:** this is already JSON, with no `schema_version`. Strict keys mean any added field breaks older readers. It sits next to `security-*.md` detail files (`:59`), which are markdown and owned by `merge_review`.
- **Suggested direction:** add `schema_version` only.

### B14. PR-workflow state and relay ref (JSON with a schema version, the reference pattern) (P2, context)

- `lib/pr_workflow/state.py:34` sets `SCHEMA_VERSION = 2`. `from_json` and `validate` are at `:133-182`. Carriers are `.vergil/pr-workflow.json` and the git ref `refs/vergil/pr-workflow/<branch>` (`github_transport.py:38-40`), read by `finalize_watch.py:554-581` and `in_flight.py:300-340`. Trust comes from the ref commit's author.
- **Hazard:** `lib/pr_workflow/freeze.py:183-190`. An unreadable state file yields `FreezeCheck(frozen=False, read_error=...)`. This **fails open** by design (the docstring at `:46-49` says "proceeds rather than hard-blocking"). It is worth revisiting under the "no silent fallbacks" principle.
- `ref_store` discovery of relay refs parses `git ls-remote` (`github_transport.py:80-82`), which is third-party output and well-defined.

### B15. Release lock, arming refs, lock history and repo-owner refs (JSON, the good pattern) (P2, context)

- `lib/release_lock/model.py:147-174`. `to_json` and `from_json` are strict on fields, and the record is validated in `__post_init__`. The carrier is the one-file commit on `refs/vergil/release-lock`.
- `lib/release_lock/arming.py:38`. The payload is `{"nonce","pr"}` JSON, but the **PR number is read from the ref name** (`:80-87`, `_PR.fullmatch(suffix)`), not from the payload. That is fine and explicit.
- `lib/release_lock/history.py:76`, `lib/ref_store/history.py:152,219` and `lib/repo_owner/model.py:114-124`, `run.py:111,218,239` and `take.py:189,278` are all JSON.
- **Gap:** none of these carries a schema version. Strict "unknown fields" refusal (`model.py:164-167`) means a rolling upgrade needs lockstep tooling across every host that touches the lock.

### B16. `vrg-validate` last-run record (JSON) (P2, context, gating for merge review)

- `lib/validate_record.py:50,146,162`. Its consumer is the merge-review request builder, which refuses an unvalidated head.
- The docstring (`:24-25`) records the forward-compatibility hazard explicitly: "A reader released before `skip` existed refuses a record that carries one as malformed." It has no `schema_version`.

### B17. Security records: `Key: value` reference lines in advisory descriptions and issue bodies (P1)

- **Parsers:** `lib/security_records.py`:
  - `:87-92`: `_ADVISORY_RE` (`Security advisory: <org>/.github GHSA-…`), `_TRACKING_RE` (`Tracking issue: owner/repo#N`), `_MOVED_FROM_RE` and `_MOVED_TO_RE`.
  - The same grammar is **duplicated in jq** at `:96-108`, as `_JQ_TRACKING_TEST`, `_JQ_MOVED_*` and `_LIST_JQ`.
  - A per-GHSA regex is built dynamically at `:556-558`.
  - Line stripping and insertion at `:566-573`.
  - Note handling at `:1895-1990`: `note_header` (`Note (YYYY-MM-DD):`) and `_ends_with_note`, an idempotency check by suffix match.
- **Producers:** `:247-264` `advisory_line`, `tracking_line`, `moved_from_line` and `moved_to_line`, and `with_note`.
- **Carriers:** the draft GHSA `description` (which also holds the confidential details), and the neutral issue body.
- **Mechanism:** anchored multiline regexes on whole lines.
- **Who produces it:** us (`vrg-security-record`), on documents a human also edits. The details file is human-written, and `refuse_move_lines` (`:1911-1926`) blocks humans from injecting control lines.
- **Decisions that depend on it:**
  - Pairing, the sync in `records_pass` and `sync_issues` (run by `vrg-finalize-pr` on merged PRs).
  - `retarget` and cross-org moves.
  - `close_record`, which closes advisories and their tracked issues.
  - Label removal when no `Security advisory:` line remains (`:562-563`).
- **Failure modes:**
  - CRLF and trailing spaces are tolerated, with tests at `tests/vergil_tooling/test_security_records.py:121,132,162,338,648,719`.
  - A quoted `> Moved from:` line is not a reference (test `:340`).
  - Two regex dialects (Python and jq) must stay in sync.
  - Note idempotency is by text suffix.
- **JSON form:** none. Text was chosen deliberately so that only the reference lines leave GitHub via `--jq`, never the description.
- **Suggested direction:** a fenced JSON block at the end of the description, such as `{schema, tracking:[…], moved_from, moved_to}`, extracted in jq with a single fixed delimiter. This needs care to keep the "text never reaches stdout" property. The issue side could use a JSON block or a hidden comment, `<!-- vergil:security {"advisories":[…]} -->`.

### B18. Ops report: first-line markers and title-as-key (P1, low blast radius)

- **Parsers:**
  - `lib/ops_report.py:237-256` `latest_state`. The first line of the last trusted App body or comment, matched against `_STATE_OF_MARKER` (`:96-100`), decides failing or recovered.
  - `:148-152` `report_title`, plus `_search` at `:181-210`. The issue is found by an exact title `ops: <repo> / <job> failing`, plus a label and author.
- **Producer:** `:270-300` `_text`, whose first line is `ops-report: failure|cancelled|recovered`.
- **Carrier:** the issue body, comments and title.
- **Mechanism:** a first-line exact match, and a search phrase plus exact title equality.
- **Who produces it:** us (the automation App).
- **Decisions that depend on it:** whether to create an issue, comment on one, or post a recovery, and duplicate self-close (module docstring `:17-30`).
- **Failure modes:** a body edited by a non-App identity counts as "failing" (`:242-244`). The title wording is the key, so renaming breaks lookup, which is detected via skipped edits.
- **JSON form:** none.
- **Suggested direction:** a hidden JSON comment, `<!-- vergil:ops-report {"schema":1,"repo":…,"job":…,"result":…,"run":…} -->`. Look issues up by label plus a JSON key rather than by title.

### B19. Release-tracking phase and lock comments (write-only markers) (P2)

- Producers:
  - `lib/release/tracking.py:228-244` writes `<!-- vrg-release:<phase>:complete|failed -->`.
  - `lib/release/preflight.py:581,597,783` writes `lock-takeover` and `lock-resumed`.
  - `lib/release/abandon.py:145` writes `abandoned`.
- There is **no reader** in this scope: a grep for these markers found only the producers. Their markup suggests they are meant to be machine-readable, but nothing reads them.
- **Suggested direction:** either drop the markers or make them schema'd events (JSON in a hidden comment) if a future audit is to read them.

### B20. Session names `<identity>:<NN>:<path>` (P2)

- **Parser:** `lib/session.py:107-131` `parse_name`, which rejects `archived@` names and splits on `:` into three fields. The label rules are at `:90-104`.
- **Producer:** our session naming (same module). The carrier is a Claude Code session name, a single opaque string owned by a third party.
- **Decisions that depend on it:** slot allocation and reuse.
- **Note:** the carrier cannot hold JSON. Keep the grammar, but centralise it.
- `lib/session_store.py:184-201,218-222` handles reservation JSON, which is ours. A malformed file is **silently skipped** (`except OSError, json.JSONDecodeError: continue`) or deleted. That is a silent-failure pattern worth flagging.

### B21. CI-evidence skip records: semantics encoded in the filename and cross-checked against JSON (P2)

- **Parser:** `lib/ci_evidence.py:214,229-238` (`is_skip_record` by filename substring `-not-bootstrapped-`) and `:241-290` `load_skip_record`. The name must equal `_skip_record_name(leg, version)`.
- **Producer:** vergil-actions, which is ours but lives in another repo (docstring: "The name vergil-actions gives").
- **Decisions that depend on it:** whether a missing gate payload is an accepted skip in the release evidence bundle (completeness gate, `:675-680`).
- The JSON content is strict, and the manifest has `SCHEMA_VERSION = "1.0"` (`:63`), which is good. The filename-as-type convention is a second channel that must agree with the payload.

### B22. `epic_audit` text keys within this scope (P2)

- `lib/epic_audit.py:777-791`. `_epic_docs_problems` matches **our own exception message prefix** `"malformed Documents section: "` (raised in `lib/epic_docs.py:181`) to avoid saying it twice. This parses our own error string. A typed error attribute would remove it.
- `:1281-1322`. `Standalone-confirmed` (a trusted comment line) and a title prefix of `Logbook:` drive the misplaced-ad-hoc report, which is report only.
- The `Parent:`, `Primary:`/`Proxy:` and Documents parsers are the other auditor's (epics/proxies).

---

## Part 1b. Category H: human-authored text that we parse

This category was added after a scope change from the owner. Each entry is text a person (or an agent acting like one) types freely, which our code then parses. Each names the tool that would let the author produce the structured form instead.

### H1. Issue ref typed into a batch commit subject, `... (#N)` (P1)

- **Parsers:**
  - `lib/pr_workflow/batch_rules.py:71,358-391` `check_commit_per_issue`
  - `lib/merge_review/record.py:436` `subject_issue` (another auditor's scope), used in `bin/vrg_pr_workflow.py:1236-1246` `_batch_gate_candidates`
  - `lib/writer_ledger.py:249`, which matches by subject (B11)
- **Who produces it:** `vrg-commit --message` (`bin/vrg_commit.py:165`) takes a free description. The tool has **no `--issue` flag**, so the trailing `(#N)` is typed by hand (agent or human) into the subject.
- **Gates:** batch validity at report-ready, batch-check and submit, and the per-commit merge-review gate.
- **Failure modes:**
  - A typo or a missing suffix refuses the batch.
  - The suffix collides with GitHub's squash `(#PR)` suffix (B12).
- **Replacement tool:** `vrg-commit --issue <N>`. It emits a `Vergil-Issue: owner/repo#N` trailer, and optionally the display suffix. Readers use `git log --format=%(trailers:key=Vergil-Issue,valueonly)`.

### H2. `Closes`/`Ref` lines in a PR body that a human can edit (P1)

- **Parsers:** see B8, B9 and B10. The main ones are `lib/pr_workflow/batch_rules.py:98-108`, `lib/pr_path.py:335`, `lib/finalize_watch.py:616-628` and `lib/pending_release.py:743-749`. All rely on `lib/linkage.py:26,194`.
- **Who produces it:** our renderer first. After that the body is free text that a human can edit in the GitHub UI, and the trust layer only checks that the editor holds a role.
- **Gates:**
  - The merge method: a second `Closes` line silently turns the PR into a rebase-merged batch.
  - The agent-gate task list.
  - The release issue list and its Released records.
  - Drift auto-close.
- **Replacement tool:** `vrg-pr-workflow link|unlink --issue <ref> [--closes]`. It edits the structured task list (relay JSON, or a durable JSON block in the body) and re-renders the prose lines, so a human never hand-edits linkage.

### H3. Prose scanned for auto-close keywords to refuse it (P1 guard)

- **Parsers:**
  - `lib/commit_message.py:29-48` `find_autoclose`, used by `bin/vrg_commit.py:95` and `bin/vrg_reword.py:87`
  - `lib/pr_workflow/engine.py:25-40`, which checks the free-text report-ready fields (`--summary`, `--notes`, `--title`)
  - `lib/release_groups/pr_check.py:38-45`, the closing-keyword superset over the PR body
- **Who produces it:** humans and agents writing prose.
- **Gates:** it refuses the commit, report-ready or submit. This is a negative guard: it parses prose only to *forbid* a GitHub side effect.
- **Replacement tool:** none can remove it. GitHub itself parses the prose, so the guard must stay text-based. The structured `--issue` (`engine.py:26-27`) already covers the legitimate need. **List it but keep it.** The epic should not try to convert it.

### H4. `Standalone-confirmed` typed alone on a line in a comment (P2)

- **Parser:** `lib/epic_audit.py:1281,1310-1322` `_standalone_confirmed`, which strips each line of each trusted comment and compares for equality.
- **Who produces it:** a human (or an agent) typing a magic word. I found no tool in `lib` or `bin` that writes it.
- **Gates:** it suppresses the "misplaced ad-hoc task" report entry (report only).
- **Replacement tool:** `vrg-epic-audit confirm-standalone <task> --reason ...`, or a flag on `vrg-intake-route`. It would write a hidden JSON record `{schema, kind:"standalone-confirmed", by, reason}`, or a label.

### H5. Documentation-review identity from a title prefix or body line (P1, producer unverified)

- **Parser:** `lib/release_groups/rules.py:52-53,139-144`. It checks whether the title starts with `Documentation review:`, or whether the trusted body has `Plan task: doc-review`.
- **Who produces it:** no writer exists in `lib` or `bin`. The text is typed at task filing, by skills or hand-written plans (the epics area, another auditor's scope).
- **Gates:** the release-group rules exemption for doc-review tasks.
- **Replacement tool:** the task-filing tool (`vrg-epic` or `epic-create` task filing) sets a structured kind, either a `doc-review` label or a JSON task-meta block. The rule then reads that.

### H6. Security-record human text: details first line, notes, and hand edits of descriptions and issue bodies (P1 for the guards, P2 for the summary)

- **Parsers:**
  - `bin/vrg_security_record.py:176-183` `_summary_of`. Without `--summary`, the **first line of the human-written details file** becomes the advisory summary.
  - `lib/security_records.py:1898-1926`. `check_note` and `refuse_move_lines` scan the human note, details, summary and issue body for exact `Tracking issue:`, `Moved from:` and `Moved to:` lines, and refuse them, to stop injection.
  - The sync and retarget regexes (B17) also parse advisory descriptions and issue bodies that a human can edit in the GitHub UI.
- **Who produces it:** humans (and agents) writing finding details and notes. These sit in the **same document** as our control lines.
- **Gates:** whether a create or note is refused, and every action of the sync, retarget and close (B17) when a human edits a reference line by hand.
- **Replacement tool:**
  - Move the control data into a JSON block that only `vrg-security-record` writes (see B17). The injection guard then becomes a check that the human text contains no copy of the delimiter.
  - Make `--summary` required, so no first-line inference is needed.
  - Use `vrg-security-record note --file` (which exists) for notes, and have it write each note as a structured `{date, text}` entry rather than a `Note (date):` header that is later matched by suffix.

### H7. Human tick of the release checklist (P3)

- `lib/release/checklist.py:37,48`. A box ticked in the UI is parsed by `tick`'s read-modify-write but drives no decision (B2).
- **Replacement:** render-only (B2). No tool is needed.

### H8. Free-text reasons stored but not parsed (no finding)

- `vrg-release-lock break --reason` (`bin/vrg_release_lock.py:21`) and the release-group `Reason:` line (`lib/release_groups/record.py:135-138`, parsed only to enforce "one line") are typed by a human. They are already carried as fields and are not interpreted. This is the right pattern. It is listed only for completeness.

### Outside this scope's code

PR review comments and human answers are read by skills (`pr-repair` and `merge-review` through `vrg-ruling`), not by Python in this scope. Rulings belong to the other auditor.

## Part 2. Third-party text (brief, P3)

| ID | Where | What | Note |
|---|---|---|---|
| B23 | `lib/ref_store/transport.py:57,197-206` | git push stderr `! [rejected] … (stale info)` decides lease-lost vs error | `git push --porcelain` gives a stable machine format, so prefer it. Check the locale pin. |
| B24 | `lib/ref_store/transport.py:95-97`, `lib/pr_workflow/github_transport.py:80-82`, `lib/finalize_watch.py:566`, `lib/in_flight.py:306-311`, `lib/pending_release.py:228,344`, `lib/promote.py:119`, `lib/release/install.py:160-169` | `git ls-remote` tab-split | Stable format. Acceptable. |
| B25 | `lib/pr_merge.py:180-200` | Substring signatures in GitHub API error stderr ("repository rule violation", "protected branch", head moved) | GitHub's prose. Prefer status code plus JSON `message` or `errors[].code` where `gh api` exposes them. |
| B26 | `bin/vrg_finalize_pr.py:2043-2055` | Container runtime stderr signatures, plus exit 125 | Third-party. The exit code is primary. |
| B27 | `bin/vrg_finalize_pr.py:1158-1168,1219` | `git status --porcelain` with `ln[3:]` paths | Quoted or renamed paths are misread. Use `--porcelain=v1 -z`. |
| B28 | `lib/agent_audit.py:297` | Splits the headers off `gh api -i` output with a regex to reach the JSON | Fragile envelope. Use `gh api` without `-i` and detect 404 via the exit or the `--jq` path. |
| B29 | `lib/agent_audit.py:193,655`, `lib/pr_provenance.py:269` | Timeline event names `auto_\w+_enabled` | GitHub's enum. Fine. |
| B30 | `lib/release/package_index.py:94-114` | Debian `Packages` stanzas `Key: value` | Third-party format. Fine. |
| B31 | `lib/change_fingerprint.py:135-191` | `git diff --raw -z` meta and patch lines, for merge-review coverage | Uses `-z`. Third-party but gating. Keep as is. |
| B32 | `lib/promote.py:187-189,211,248` | `git cat-file commit` headers and `diff-tree -z --raw` | Third-party, well-defined. |
| B33 | `lib/version.py:23-26,167-185,338-339` | Regex rewrites of `Cargo.toml`/`Cargo.lock` and a Go `Version =` line | Manifest formats, with `tomllib` cross-checks. Fine. |
| B34 | `lib/freeze_refs.py:35-84`, `lib/vergil_refs.py:29-37` | Regex over workflow YAML `uses:` lines | Source files, not exchange. Low. |
| B35 | `bin/vrg_reword.py:201-204` | git rebase todo lines | git's format. |
| B36 | `lib/release_groups/pr_check.py:38-45`, `lib/commit_message.py:29-48` | Autoclose-keyword regexes over PR and commit bodies | These deliberately emulate GitHub's own parser, as a superset to refuse. They must remain text-based. |
| B37 | `lib/release/preflight.py:100,920-931` (+ `lib/update_deps/pr.py:37,94`) | `Fix task: <url>` line in a deps PR body | **Ours** (vrg-update-deps). It gates the release (pending deps PRs with or without a fix task). Promote to P1 if update_deps is in scope for the epic. A JSON hidden comment would replace it. |
| B38 | `lib/release_groups/rules.py:52-53,139-144` | `Documentation review:` title prefix or `Plan task: doc-review` body line identifies a doc-review task, which is exempt from group rules | Produced by epic and plan tooling (skills or the other auditor's scope). Our text, gating group rules: **P1 by reference.** |
| B39 | `lib/pending_release.py:102,284-297` | PR classification by branch prefix and conventional-commit title type | Our branch names and titles. Display rows in repo-status (P2). |

---

## Part 3. Cross-cutting patterns

1. **There is no common envelope.** Our machine-read text arrives in at least six shapes:
   - an HTML-comment marker plus fenced JSON (B1)
   - an HTML-comment key on prose (B4, B19)
   - a first-line keyword grammar (B7, B18)
   - `Key: value` lines (B17, B37, B38)
   - commit-subject conventions (B12)
   - TSV (B11)

   Each has its own regex, sometimes in two dialects (B4: an f-string and a regex. B17: Python and jq). One shared `vergil_payload` codec, with a fixed delimiter, a `schema` and `schema_version`, and a strict parse, would collapse most of them.
2. **The JSON already in use lacks versioning.** The release lock, arming, history, repo-owner, batch marker, validate record and state block all refuse unknown keys with no `schema_version`. Only `pr_workflow/state.py` (`SCHEMA_VERSION = 2`) and the CI-evidence manifest (`"1.0"`) are versioned. Strictness plus no version means every additive change is a fleet-wide flag day (B1, B15, B16 docstrings). The epic should define an explicit compatibility rule: readers accept versions they know, and refuse newer majors with a "upgrade tooling" message.
3. **Hybrids put the less-structured source first.** Examples are B8 (body `Closes` count picks the merge method while the JSON relay knows the batch), B9 (body linkage before the relay JSON) and B10 (closing refs filtered through a body regex). In each, a human body edit can change control flow even though a trusted structured record exists.
4. **The same fact is held in two carriers that must agree.** Examples:
   - title and state-block version (B1/B3)
   - checklist and `done` (B2)
   - the supersede prose comment and `supersedes` (B5)
   - the filename and the skip-record payload (B21)
   - the arming ref name and its payload (B15)

   Each pair is a drift hazard and a second parser.
5. **Some write-only markers have no reader** (B19). They imply a contract that nothing enforces.
6. **Commit subjects are overloaded** (B12). Our `(#issue)` suffix collides with GitHub's `(#PR)` squash suffix. Trailers are the natural structured carrier.
7. **Some text discovery depends on GitHub search** (B3 title search, B5 phrase in comments, B18 title phrase). Labels plus a structured key would avoid index lag and tokenisation.
8. **Some reads fail open or silently.** `freeze.py:183-190` captures an unreadable relay state as not frozen. `session_store.py:187,221` skips or deletes bad JSON. These are outside the "no silent failures" principle and worth folding into the epic's parse-error policy.
9. **The trust layer is orthogonal.** Every GitHub-hosted payload is already read through `trust.read_issue` or `require_trusted_commit`. A JSON conversion keeps that. Only the envelope parsing changes.

## Part 4. Natural first slices

1. **Shared codec plus versioning of existing JSON** (low risk, unblocks the rest). Add a `vergil_tooling.lib.payload` module to render and parse fenced or hidden-comment JSON with `schema` and `schema_version`. Retrofit `schema_version` into B1, B13, B15 and B16 with a reader rule that tolerates older versions.
2. **Release tracking issue** (B1, B2, B3, B5, B19). Version the state block, render the checklist from `done`, add `superseded_by` to replace the supersede-comment search, and use a label for discovery. This is all one module family, `lib/release/`, and one human-run tool.
3. **Released records** (B4, B6). A JSON payload in the record comment with a single parser shared by `records.py` and `vrg-release-record`, and an install report file from `vrg-tooling-install`.
4. **PR batch and task identity** (B8, B9, B10, B12). Make the trusted relay JSON, or a durable successor written at submit, the source of batch-ness, merge method and task list. Move issue refs from subjects to trailers. This must be coordinated with the `pr_body`, `linkage` and `merge_review` auditors.
5. **Release groups** (B7). JSON records in epic comments. This is a self-contained module with clear tests.
6. **Writer ledger** (B11). JSONL keyed by patch-id. Local file only, so the blast radius is small.
7. Later: security records (B17, which needs the confidentiality design), ops report (B18) and `Fix task:` (B37).
