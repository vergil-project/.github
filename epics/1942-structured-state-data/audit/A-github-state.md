# Audit A: the GitHub issue, comment and PR-body state surface

Scope: `vergil-tooling/src/vergil_tooling` (paths below are relative to it unless they
start with `skills/`, which means `vergil-claude-plugin/skills/`). Read-only audit; nothing
was edited. Line numbers are from the `develop` checkout as read on 2026-11-30.

Priority key: **P1** = gating or control flow on text we produce; **P2** = our text used
for reporting, display, sorting or allocation; **P3** = third-party or human text, or low
impact.

A note on the trust layer: almost every reader here gets bodies and comments through
`lib/trust.py` (GraphQL, JSON) via `trust.read_issue`, `trusted_comments.bodies`
(`lib/trusted_comments.py:29`) or `rulings.comments.read_stream`
(`lib/rulings/comments.py:85`). So *who wrote* a comment is already structured; the
fragility audited here is *what the comment says*, which is parsed back from text.

---

## P1 findings (gating or control flow on our own text)

### A1. Ruling marker: a hidden HTML comment as the last line of a comment

- **Parser:** `lib/rulings/marker.py:51-52` (`_REQUEST_RE`, `_RESPONSE_RE`),
  `:98` `_marker_line`, `:128` `parse_marker`, `:134` `malformed_marker`.
- **Producer:** `lib/rulings/marker.py:69` `render_marker`, called from
  `lib/rulings/items.py:215-234` (`render_request`, `render_response`) and
  `lib/rulings/approvals.py:98` (`_body`); posted by `bin/vrg_ruling.py:189` (request),
  `:202` (exemption request) and `:340` (response).
- **Carrier:** issue comment on the task issue.
- **Mechanism:** the last line, after `rstrip`, must start with `<!-- vrg-ruling`, be the
  only such line in the body, and `fullmatch` one of two regexes
  (`kind=request [type=…]` or `kind=response request=<id> reply=<id>`). Only counts when
  the comment's author is the derived agent login.
- **Producer:** ours (agent tool).
- **Decisions:** the whole turn protocol. `lib/rulings/exchange.py:47` `read_reply` and
  `:111` `check_respond` raise `FatalCheck` on any turn violation. `:135` `open_request`
  blocks a new request (`bin/vrg_ruling.py`) and blocks non-review posts
  (`lib/non_review_items.py:126`). Exemption approvals depend on it too (A3).
- **Failure modes the code guards against:** a second prefix line voids the marker; a
  malformed last line is fatal only for the exchange in hand. Text is screened by
  `lib/rulings/plain_text.py:17`, which refuses any line containing the marker prefix in
  any letter case, so prose cannot forge a marker.
- **JSON alongside:** the *inputs* are JSON items files (`lib/rulings/items.py:65`), but
  they are rendered to prose and thrown away. The posted comment is the only durable
  record.
- **JSON direction:** keep the "last line, agent-authored, sole marker" envelope, which
  is well defended, but make its payload a versioned JSON object, for example
  `<!-- vrg-state {"schema":"vrg-ruling/2","kind":"request","type":null,"items":[…]} -->`,
  so the item IDs and recommendations survive in machine form (see A2). This is a
  **hybrid by design**: JSON inside an HTML comment found by a text rule. The strict
  rules in `marker.py` are the model for the shared envelope.
- **Priority:** P1. Already the strictest parser in scope, so it is the template, not
  the first slice.

### A2. Ruling item lines: `<id>: <text> Recommendation: <rec>` and the drafted reply

- **Parser:** none in the tooling. The agent reads the request, reply and response
  bodies as text (`bin/vrg_ruling.py:270` `read` prints the reply body raw, or
  `{"request","reply","body"}` with `--json`, where `body` is still the human's
  free text).
- **Producer:** `lib/rulings/items.py:220` `render_request`, `:231` `render_response`,
  `:206` `render_reply`. The reply is drafted by the agent as `<id>: <text>` lines, pushed
  over a git ref (A27) and posted verbatim **as the human** by `vrg-ruling-reply`.
- **Carrier:** issue comments (request, reply, response).
- **Producer:** mixed. The template is ours, the reply is posted (and may be hand-edited)
  by the human.
- **Decisions:** what the agent does per item (fix, file, defer, won't fix). The merge
  review's branch-as-reviewed rule reads the run's `ruling-*.json` files, not these
  comments (`lib/merge_review/record.py:388`).
- **Failure modes:** the per-item decision is recovered by an LLM reading prose. Only the
  exemption kind has a strict parser (A4).
- **JSON alongside:** the items files on disk in the private merge-review directory
  (`ruling-<step>.json`, `draft-<step>.json`, `respond-<step>.json`;
  `skills/merge-review/SKILL.md:149-150`).
- **JSON direction:** carry the item array in the A1 envelope. For the reply, have
  `vrg-ruling-reply` append a tool-rendered decision trailer (item ID to decision enum)
  that the human confirms on screen, and parse that rather than prose.
- **Priority:** P1 on the agent side (control flow), P2 for the tooling. Pass to the
  agent-side audit.

### A3. Exemption request body: `Reason:` and `Fingerprint:` lines

- **Parser:** `lib/rulings/approvals.py:179` `_request_fingerprint` (`:168` `_values`,
  `:172` `_only`), then a re-render equality check: the body must equal
  `render_exemption_request(reason, fingerprint)` byte for byte.
- **Producer:** `lib/rulings/approvals.py:105` `render_exemption_request`, posted by
  `bin/vrg_ruling.py:202`.
- **Carrier:** issue comment.
- **Producer:** ours.
- **Decisions:** **merge gating.** `verified_approvals` (`approvals.py:229`) feeds
  `lib/agent_gates.py:218`, the one gate evaluator for `vrg-submit-pr`, the finalize
  watch and the daily agent audit (`agent_gates.py:1-45`).
- **Failure modes:** any template wording change invalidates every past exemption,
  because of the byte-for-byte re-render check. That is a versioning hazard: there is no
  schema version, so the template cannot evolve without breaking history.
- **JSON alongside:** none.
- **JSON direction:** put `{"schema":"vrg-exemption/1","fingerprint":…,"reason":…}` in
  the A1 marker payload and keep the prose for display only.
- **Priority:** P1.

### A4. Exemption decision line: `Decision: approve` or `Decision: refuse`

- **Parser:** `lib/rulings/approvals.py:124` `parse_decision`. It requires exactly one
  line starting with `decision:` (case-insensitive, after leading whitespace), and that
  line must be exactly one of `DECISION_LINES` (`:66-69`).
- **Producer:** the human, through `vrg-ruling-reply`. The request prints the two
  ready-made commands (`bin/vrg_ruling.py` docstring, lines 10-15).
- **Carrier:** issue comment (the human's reply).
- **Producer:** human, from our template.
- **Decisions:** merge gating (A3).
- **Failure modes:** an edited reply, or a reply with prose that starts a line with
  "decision:", is refused (strictly, and loudly). That is safe but brittle.
- **JSON direction:** the human's comment must stay plain text
  (`lib/rulings/plain_text.py`). `vrg-ruling-reply`, our tool, could post a
  tool-rendered trailer line that carries the decision as JSON, so the parse is of
  something our code wrote.
- **Priority:** P1. It is human-posted, but the gate depends on it.

### A5. Merge-review record line under an agent-written eligibility line

- **Parser:** `lib/merge_review/record.py:83-94` (`_RECORD_RE`, `_ELIGIBILITY_RE`,
  `_BRANCH_RE`), `:168` `parse_record`, `:193` `records`, `:238` `accepted_risk`.
- **Producer:** `record.py:151` `render_record` and `:247` `closing_body`, posted by
  `bin/vrg_merge_review_close.py:138-154`. The **eligibility line**
  (`Merge review: done: <outcome>; accepted-risk <w>`) and the rest of the body are
  written by the merge-review **skill** in `--body-file`
  (`skills/merge-review/SKILL.md:66,1214`).
- **Carrier:** issue comment on the task issue.
- **Mechanism:** the first line must `fullmatch` the eligibility regex. The record line
  must sit at index 1, or at index 2 after a `Branch as reviewed:` line. Its outcome must
  equal the eligibility outcome, and only one line may start with
  `Merge review record:`. The comment must be agent-role and unedited (`:206`).
- **Producer:** mixed. The tool computes head, fingerprint and branch line; the agent
  writes the eligibility line and the free text below it.
- **Decisions:** **merge gating.** `agent_gates.py:222-224` takes `records()` for
  `vrg-submit-pr`, `vrg-finalize-pr`'s watch and `agent_audit`. `accepted_risk` (parsed
  from the agent's line) feeds `branch_as_reviewed` (`bin/vrg_merge_review_close.py:131`).
- **Failure modes:** the code comments say the strict placement exists so that a record
  line quoted elsewhere (for example in a step comment's appended reviewer reply) is never
  a record (`record.py:21-23`). Tests: `test_merge_review_record.py:261,282` (the human
  scope-change comment is read, never counted, #5387).
- **JSON alongside:** none on GitHub. The run's private files are JSON (A6).
- **JSON direction:** **this is a hybrid.** A machine line is placed under an
  agent-authored prose line that the parser also depends on. Emit one marker payload,
  `{"schema":"merge-review-record/2","head","fingerprint","outcome","reason","accepted_risk","branch_as_reviewed"}`,
  built entirely by `vrg-merge-review-close` from its flags and files. The eligibility
  line then becomes display only.
- **Priority:** P1. The merge gate parses our text, and part of it is LLM-written.

### A6. `stop-reason.txt` and the run's state files

- **Parser:** `lib/merge_review/record.py:382`:
  `stop_reason.strip() == "human-ruling"`. The JSON files beside it are read with
  `json.loads` (`:334`).
- **Producer:** the merge-review skill writes `stop-reason.txt` by hand
  (`skills/merge-review/SKILL.md:154,908`).
- **Carrier:** a file in the private state directory.
- **Producer:** ours (the agent).
- **Decisions:** the `Branch as reviewed: yes|no` value, which pr-repair uses to decide
  whether to push (`skills/pr-repair/SKILL.md:349-361`).
- **Failure modes:** an unreadable file counts as "not met", so the value is `no`
  (fail-closed, `record.py:330-347`).
- **JSON alongside:** yes. `request-review.json`, `screen-review.json`, `ruling-*.json`
  and `open-request.json` are all JSON.
- **JSON direction:** fold the stop reason into a JSON state file (for example a
  `stop` key in `open-request.json` or a new `run.json`) written by a tool, not by hand.
- **Priority:** P1, small.

### A7. Reviewer result: a fenced JSON block plus `Diff read:` prose lines

- **Parser:** `lib/merge_review/result.py:75-87` (`_OPENING_BLOCK`, `_ANY_RESULT_FENCE`),
  `:369` `_extract_block`, `:250-300` the coverage lines
  (`schema.py:67-76` `DIFF_READ_RE`, `FIX_READ_RE` and the refused old forms).
- **Producer:** the `vergil:merge-reviewer` subagent (an LLM). Its last message is
  captured byte for byte by the plugin's SubagentStop hook, with a JSON capture record
  (`lib/merge_review/capture.py:1-17`).
- **Carrier:** a file (`result-<step>.md`).
- **Mechanism:** a regex finds the single ```` ```merge-review-result ```` fence; leading
  prose is tolerated and flagged; a second block is refused. The JSON is parsed with
  duplicate-key and NaN refusal. The last one or two non-empty lines must read
  `Diff read: through line <n>` (and `Fix diff read: …` for a check step).
- **Producer:** ours (the LLM).
- **Decisions:** whether the review step is valid. That gates the merge-review outcome
  and, through it, A5.
- **Failure modes:** the code handles the old `<read> of <total> lines` form, refused by
  name (`result.py:267,283`), and the off-by-one phantom line when a patch ends with a
  newline (`result.py:313-345`).
- **JSON alongside:** yes. The block is JSON with a schema (`schema.py`).
- **JSON direction:** **a hybrid.** JSON is located by regex in markdown, and coverage
  lives in prose outside it. Move `diff_read` and `fix_diff_read` into the JSON object.
  Since the producer is an LLM, the fence envelope is probably the least fragile option
  available; the parser is already strict.
- **Priority:** P1, though it is the closest of the hybrids to done.

### A8. PR body linkage lines (`- Ref #N`, `- Closes #N`)

- **Parser:** `lib/linkage.py:26` `LINKAGE_RE` (multiline, case-insensitive,
  `Ref|Close[sd]?`, optional bullet, colon and repo), `:36` `AUTOCLOSE_RE`, `:162`
  `extract_tracking_issue`, `:194` `extract_tracking_refs`, `:212` `closing_lines`.
- **Producer:** `lib/pr_body.py:49` `build_pr_body`
  (`# Pull Request / ## Summary / ## Issue Linkage / ## Notes`), called at
  `bin/vrg_submit_pr.py:1697,1920,2047`. A free-text guard
  (`linkage.py:95` `_FREETEXT_LINKAGE_RE`) keeps keywords out of summary and notes.
- **Carrier:** PR body.
- **Producer:** ours. The body can be edited by humans; the trust layer judges editors.
- **Consumers and decisions:**
  - `lib/finalize_watch.py:625` `task_issue_refs`: the PR's task issues, input to
    `agent_gates.evaluate` (merge gate). It falls back to the trusted ready-state JSON
    when the body has none: a JSON plus text hybrid.
  - `lib/pr_workflow/batch_rules.py:100-110`: **more than one `Closes` line means a
    batch PR.**
  - `lib/merge_review/open_pr.py:111`: single-issue versus batch, and which issues a fix
    review covers.
  - `lib/pending_release.py:743`: trusted closing refs, which decide what counts as
    closed or released.
  - `bin/vrg_pr_workflow.py:1203`, `bin/vrg_resolve_tracking_issue.py:177`,
    `lib/epic_audit.py:150` (task drift), `lib/agent_audit.py:671`,
    `bin/vrg_issue_read.py:211` (JSON `linked_issues`).
  - `bin/vrg_gh.py:681` and `lib/github.py:1579`: guards that refuse an edit changing
    the multiset of closing lines.
- **Failure modes:** the planning-issue close is rendered as
  `- Planning issue: Closes <ref>` (`pr_body.py:62-77`) **specifically so that
  `LINKAGE_RE` does not see it**, while GitHub still does. The control flow depends on a
  regex blind spot. Issue refs in code show earlier breakage: #2213 (bare-number bypass,
  `pr_body.py:30`), #3966 (shell `#`, `linkage.py:118`), #2111 (cross-repo ref,
  `epic_audit.py:162`). `update_deps/pr.py:56-65` escapes `#` to defeat the regex in
  dependency PR bodies.
- **JSON alongside:** the trusted ready state (`lib/pr_workflow/state.py:136`) holds
  the issues as JSON, but only as a fallback.
- **JSON direction:** the `Closes` lines must stay, because GitHub's auto-close reads
  them. Add an agent-authored machine block to the PR body (or rely on the ready-state
  ref) with `{"schema":"vrg-pr-linkage/1","tasks":[…],"planning_close":…,"batch":bool}`,
  and make every consumer above read that. Keep `closing_lines` only as a consistency
  check between the block and the GitHub-visible lines.
- **Priority:** P1. This is the most widely consumed text in scope.

### A9. Commit subject issue suffix `(#N)`

- **Parser:** `lib/merge_review/record.py:105,436` `subject_issue`, `:471`
  `batch_member_span`; `lib/merge_review/open_pr.py:56,205`;
  `lib/pr_workflow/batch_rules.py:71`; `lib/agent_gates.py:270`; `lib/linkage.py:142-160`
  `extract_merge_pr` (also `Merge pull request #N from`).
- **Producer:** `vrg-commit` (ours) for batch member commits; GitHub for squash and merge
  subjects (third-party).
- **Carrier:** commit message. Read through `git rev-list --format=%H%x1f%P%x1f%s`
  (`record.py:418-433`), which is a good field-separated read.
- **Decisions:** **merge gating** for batches. Each issue's own commit is found by its
  subject suffix, and the `fixup!` prefix is matched as a string (`record.py:106,490`).
- **Failure modes:** the code refuses a member with zero or more than one owning commit,
  and an unfolded or out-of-order fixup (`record.py:496-517`).
- **JSON direction:** a git trailer (`Vergil-Issue: owner/repo#N`) written by
  `vrg-commit`, read with `git interpret-trailers --parse` or `%(trailers:key=…)`.
  Likely overlaps the commit-message auditor.
- **Priority:** P1.

### A10. Planning progress markers: `Epic:`, `Docs task:`, `Tasks filed:`

- **Parser:** `lib/queue_view.py:152-160` (regexes), `:268` `parse_planning_markers`
  (latest wins, any line of any trusted comment), `:285` `parse_epic_markers`.
- **Producer:** **no tool.** The epic-create skill writes these lines into free-form
  progress comments (`skills/epic-create/SKILL.md:738-743`). The module comment says the
  constants are "the single source of the format" that "the skill quotes … verbatim"
  (`queue_view.py:148-151`).
- **Carrier:** comments on the planning issue.
- **Producer:** ours (the agent, by hand).
- **Decisions:**
  - `lib/planning_close.py:137`: whether a docs task's PR **also closes the planning
    issue**. That adds the `Planning issue: Closes` line to the PR body
    (`bin/vrg_submit_pr.py:1619`, `bin/vrg_pr_workflow.py:414`).
  - `lib/queue_view.py:443` `_planning_state`: `ready-to-close` requires an epic, a docs
    task and `Tasks filed: yes`.
  - `lib/intake_route.py:628` `_planning_epic_states`: refuses to drop, defer or route a
    planning item while an epic named by an `Epic:` line is open.
- **Failure modes:** any trusted line counts, including a human quoting an older marker,
  and the latest wins. Tests: `test_queue_view.py:140-194` (latest wins, markers inside
  multiline comments, `Tasks filed: no` overriding `yes`, case-insensitive `yes`, malformed
  lines ignored) and `:521` (forged markers are ignored and reported).
- **JSON alongside:** none.
- **JSON direction:** add a `vrg-planning-marker` tool (or a `vrg-checkpoint`
  subcommand) that posts the A1-style marker
  `{"schema":"vrg-planning/1","epic":…,"docs_task":…,"tasks_filed":true}`. Readers
  accept only agent-authored markers.
- **Priority:** P1. Our text is hand-typed by an LLM and drives an automatic issue close.

### A11. `Planning: <owner>/<repo>#<M>` line in an epic body

- **Parser:** `lib/planning_close.py:58` `_PLANNING_LINE_RE`, `:89` `planning_refs`;
  `lib/intake_route.py:636-649` (a `gh search issues` full-text query, then the same
  line regex, then a re-read through the trust layer).
- **Producer:** the epic-create skill writes it into the `--body` of `vrg-epic-create`
  (`skills/epic-create/SKILL.md:753`). The tool does not render it.
- **Carrier:** issue body (epic).
- **Producer:** ours (the agent).
- **Decisions:** the planning-issue auto-close (A10), and the guard on routing planning
  items.
- **Failure modes:** GitHub search is full text and blind to punctuation, so every hit is
  re-verified by regex and through the trust layer (the same lesson as #2259 in
  `epics.py:372`).
- **JSON direction:** have `vrg-epic-create --planning <ref>` render it inside a body
  metadata block (see the cross-cutting section). Make the relationship native if
  GitHub ever supports it.
- **Priority:** P1.

### A12. `Outcome: SUCCESS` on operational tasks

- **Parser:** `lib/operational_close.py:33` `SUCCESS_OUTCOME_RE`
  (`^\s*[-*]?\s*Outcome:\s*(SUCCESS|PASS)\s*$`, multiline, case-insensitive), `:38`
  `records_success` (`any` over every trusted comment).
- **Producer:** no tool. The issue-validate and issue-deploy skills post it with raw
  `vrg-gh issue comment` (`skills/issue-validate/SKILL.md:121-124`,
  `skills/issue-deploy/SKILL.md:274-277`).
- **Carrier:** issue comment.
- **Producer:** ours (the agent).
- **Decisions:** **gate on closing an issue.** `bin/vrg_gh.py:532` refuses
  `issue close` as completed without it (#4997). `lib/epic_audit.py:559` flags an
  operational task closed without it.
- **Failure modes:** `any()` means a later `Outcome: FAILURE` never revokes an earlier
  `SUCCESS`. A success line in a fenced code block, or quoted by a human, counts. The test
  `test_operational_close.py:36-46` pins that the unresolved template line
  `Outcome: SUCCESS / FAILURE` is not a success, and that `PASS` is a legacy alias.
- **JSON direction:** add a `vrg-operational-result --outcome success|failure
  --evidence-file` tool that posts an agent-authored marker
  `{"schema":"vrg-op-result/1","outcome":…,"at":…}`. The gate then reads the latest
  marker, so the latest outcome wins.
- **Priority:** P1. It is small, has two readers, and is a good first slice (see the
  end).

### A13. `Parent:` and `Blocked-by:` lines in issue bodies

- **Parser:** `lib/epics.py:119-126` (regexes), `:358` `_body_declares_parent`, `:367`
  `_reflink_child_states` (`gh search` full text, then regex, then a trusted re-read),
  `:569` `blockers_of`, `:889` `parent_of` (the fallback when there is no native parent).
- **Producer:** `Blocked-by:` comes from `lib/epics.py:560` `render_blocked_by`, used by
  `bin/vrg_issue_create.py:412,443` under `## Dependencies` headings. For `Parent:` I
  found **no current producer** in `src` (by grep); it is a legacy or hand-written
  fallback.
- **Carrier:** issue body.
- **Producer:** ours (`Blocked-by:`); legacy or human (`Parent:`).
- **Decisions:**
  - `lib/pr_workflow/batch_rules.py:210-218`: refuses a batch when a member is blocked
    by an open deployment task.
  - Runnable or blocked classification: `queue_view.py:886`, `epic_audit.py:441,490,1447`
    and `release_groups/audit.py:92`.
  - Which epic a task belongs to (`parent_of`, which feeds planning_close, intake_route
    and epic_audit).
- **Failure modes:** #2259 (search false positives), #5094 and #5110 (native blockers
  must be counted too).
- **JSON alongside:** yes, natively. GitHub sub-issues and native blockers are read as
  GraphQL JSON (`epics.py:462` `native_blockers_of`); the body lines are a mirror.
- **JSON direction:** finish the migration to native relationships and retire the body
  mirrors, keeping a read-only audit that flags body-only links (as
  `epic_audit.py:2392` already reports "Body-only Parent: links").
- **Priority:** P1.

### A14. `Continues:` and `Container:` lines on continuation epics

- **Parser:** `lib/epic_chain.py:99-104` (`_CONTINUES_RE`, `_CONTINUES_CLAIM_RE`),
  `:136` `parse_continues` (`None` unless exactly one head is named), `:88`
  `_CONTAINER_LINE_RE` (rewritten on adoption).
- **Producer:** `lib/epic_chain.py:689-695` `_continuation_body`.
- **Carrier:** issue body.
- **Producer:** ours.
- **Decisions:** chain walking and head resolution (`epics.parent_of`, `:894`), and
  chain-drift refusals (`ChainDriftError`, `epic_chain.py:91-97`).
- **JSON direction:** a body metadata block
  `{"schema":"vrg-continuation/1","head":…,"container":k}`.
- **Priority:** P1.

### A15. Proxy links: `Primary:` in the proxy's body, `Proxy:` in a comment on the primary

- **Parser:** `lib/proxies.py:52-53`, `:91` `_marker_lines`, `:107` `primary_of`, `:145`
  `proxies_of`.
- **Producer:** `lib/proxies.py:64` `primary_line`, `:69` `proxy_line`, `:217`
  `proxy_body`, `:227` `proxy_comment`, all through `vrg-epic-create --proxy-for`.
- **Carrier:** issue body and issue comment.
- **Producer:** ours.
- **Decisions:** which primary a proxy task's design sources come from
  (`skills/merge-review/SKILL.md:455-468`); the audit's proxy drift checks
  (`epic_audit.py:1472-1643`); `release_groups/record.py:375`.
- **Failure modes:** the readers fail loudly on zero or several lines
  (`proxies.py:134-142`).
- **JSON direction:** the same marker or body block envelope.
- **Priority:** P1.

### A16. Standing and archive epics identified by exact title

- **Parser:** `lib/epics.py:1277-1371` (`title_prefix` per kind), `:1415` `_ARCHIVE_RES`
  (`<prefix><name> — YYYY-Qn( (N))?`, with a U+2014 em dash), `:1436`
  `_LEGACY_ADHOC_ARCHIVE_RE`, `:1459` `_find_epic_by_title` (exact title plus labels).
- **Producer:** ours (`ensure_*` creators in `epics.py`).
- **Carrier:** issue title.
- **Decisions:** which issue is "the" intake, planning, deferred or ad-hoc epic, and so
  where routing links items. Archive segment roll-over (#2872); duplicate tolerance
  (#2698); truncation (#3822).
- **Failure modes:** a hand rename hides a standing epic from the finders. The code
  handles ambiguity loudly.
- **JSON direction:** a body metadata block
  `{"schema":"vrg-standing/1","kind":…,"name":…,"quarter":…,"segment":…}`, or labels
  alone plus a recorded ref. Titles become display only.
- **Priority:** P1, though less urgent (labels already narrow the search).

### A17. Release-group records on epic comments

- **Parser:** `lib/release_groups/record.py:29-40`
  (`release-group <Gn> rev <n>: <members>|dissolved`, then `Reason:`).
- **Producer:** `release_groups/record.py:159` `render_record`, via `write.py:161`.
- **Carrier:** issue comment.
- **Producer:** ours.
- **Decisions:** `release_groups/guard.py:26` (routing), `pr_check.py:72-89` (refuses
  a PR), `bin/vrg_pr_workflow.py:979`.
- **Note:** a release-scope module. It is listed here because its carrier is issue
  comments; it may overlap the release auditor.
- **Priority:** P1.

### A18. Checkpoint block in the tracking issue body

- **Parser:** `lib/checkpoint.py:56` `_ITEM_RE` (`- [ ] <stage>` / `- [x]`, with `[X]`
  for a hand tick), `:106` `_blocks`, `:165` `parse` (strict: blank lines, prose and
  duplicate blocks are malformed).
- **Producer:** `checkpoint.py:88` `render`, through `vrg-checkpoint`. Markers are
  `<!-- vrg-checkpoint:<wf> -->` … `<!-- /… -->`.
- **Carrier:** issue body.
- **Producer:** ours, with deliberate human ticks in the web UI.
- **Decisions:** which epic-create stage resumes (`vrg-checkpoint status`, exit codes 4,
  5 and 6).
- **Failure modes:** tests `test_checkpoint.py:58` (uppercase X), `:101` (blank line next
  to a marker), `:111` (duplicate block), `:150` (CRLF body).
- **JSON alongside:** `vrg-checkpoint status --json`, as output only.
- **JSON direction:** the task list is a human-editable view by design. Keep it, and
  treat it as the record only if hand ticks must keep working; otherwise use a hidden
  JSON block in the same region. The sibling `lib/release/checklist.py` is a lenient
  parse (out of scope).
- **Priority:** P1 (control flow), low risk.

---

## P2 findings (our text used for reporting, display, sorting or allocation)

### A19. The epic sizing comment and the cleared marker

- **Parser:** `lib/epic_size.py:53-66`, `:166` `_is_sizing`, `:174` `_parse_sizing`
  (`Key: value` lines), `:208` `size_record` (checked against the
  `epic-size:` label), `:249` `has_size`.
- **Producer:** `epic_size.py:112` `render_sizing_comment` and `:126`
  `render_cleared_marker`, through `lib/intake_route.py:545,833`.
- **Carrier:** issue comment.
- **Producer:** ours.
- **Decisions:** queue view sizes, sorting and errors (`queue_view.py:319,629,664`).
  `has_size` decides whether a one-off route posts a cleared marker
  (`intake_route.py:880`).
- **JSON direction:** a marker payload `{"schema":"vrg-size/1","tasks":…,"confidence":…}`.
  The label stays.
- **Priority:** P2.

### A20. Deferral record: `Deferred <date>: <reason>`, `Revisit when:`, `Deferred from:`

- **Parser:** `lib/queue_view.py:164,244` `parse_latest_deferral`;
  `lib/intake_route.py:200-201,781` `_deferred_from`.
- **Producer:** `intake_route.py:196-198` (`DEFER_COMMENT`, `DEFERRED_FROM_LINE`), at
  `:740-761`.
- **Carrier:** issue comment.
- **Producer:** ours.
- **Decisions:** the deferred queue's order and notes. `Deferred from:` is carried
  forward on a refresh (a provenance chain; refreshes from before vergil-tooling#5224 lack
  it). The epic-create skill reads the latest deferral as text
  (`skills/epic-create/SKILL.md:615`). Test: `test_queue_view.py:545` (a forged deferral
  is ignored).
- **Priority:** P2.

### A21. The epic Documents section

- **Parser:** `lib/epic_docs.py:263` `parse` (`<!-- vrg-epic-docs -->` region,
  `**Documents**` heading, `_ENTRY_RE` and `_LINK_RE` at `:216-217`, path and branch
  split by URL suffix), plus legacy prose detection at `:301-314`.
- **Producer:** `epic_docs.py:201` `render`, through `bin/vrg_epic_docs.py`.
- **Carrier:** issue body.
- **Producer:** ours, with legacy hand-written lines.
- **Decisions:** audit findings (`epic_audit.py:785`), the roadmap's Completed links
  (`roadmap.py:140`), and the upsert in `vrg-epic-docs`.
- **Failure modes:** an ambiguous branch-with-slash link is refused
  (`epic_docs.py:232-240`).
- **JSON direction:** a hidden JSON payload in the same region; the rendered list
  becomes display only. This is a hybrid today (an HTML-comment region plus markdown
  link parsing plus legacy prose).
- **Priority:** P2.

### A22. Non-review item IDs `N0.<i>` under `Awaiting a ruling`

- **Parser:** `lib/non_review_items.py:37` `ID_TOKEN`, `:47` `highest_id` (scans
  **every** trusted comment body for the highest `N0.<i>`), `:56` `next_id`.
- **Producer:** `non_review_items.py:92` `render` (heading plus `- N0.<i>: …`), through
  `vrg-non-review-item post`.
- **Carrier:** issue comment.
- **Producer:** ours. The scan also sees human or agent prose that quotes an ID.
- **Decisions:** ID allocation. Whether an item has been answered is **not recorded in
  any machine form**: hoshin finds open items by full-text search for
  `"Awaiting a ruling"` and judges "no later answer" by reading
  (`skills/hoshin/references/daily.md:508-520`).
- **JSON direction:** a marker payload listing the item IDs, and a resolution marker
  posted by the tool that answers them.
- **Priority:** P2 (P1 if hoshin's open-item report becomes gating).

### A23. Scope change header `Scope change`

- **Parser:** `lib/rulings/scope.py:58` `is_scope_change` (first line equals the
  header, author is the human). Grep found **no caller** in `src`, so only agents read
  scope changes, as text through `vrg-issue-read`.
- **Producer:** `scope.py:40` `render_scope_change`, through `bin/vrg_scope_change.py:163`,
  posted as the human.
- **Carrier:** issue comment.
- **Producer:** human, from our template.
- **Decisions:** agent-side only (task scope).
- **Priority:** P2. Hand to the agent-side audit.

---

## P3 findings (third-party, human, or low impact)

- **A24. `Standalone-confirmed`** (`lib/epic_audit.py:1281,1312`). A human-typed line
  that suppresses a report-only finding. Human, P3.
- **A25. Cross-org issue refs in task bodies** (`lib/epic_audit.py:1285`
  `_BODY_ISSUE_RE`). Human or agent prose, report-only. P3.
- **A26. Security advisory lines** (`Security advisory:`, `Tracking issue:`,
  `Moved from:`, `Moved to:`; `lib/security_records.py:87-92`). These feed
  `queue_view.advisory_hold` (planning ready-to-close) and
  `planning_close.find` (`planning_close.py:162-170`), so they would be P1. They are
  listed here only as a cross-reference: they belong to the security-records surface,
  and probably to another auditor.
- **A27. Ruling and scope draft relay.** `reply.md` and `scope.md` single-file commits
  on `refs/vergil/ruling-draft/<issue>/<id>` and `refs/vergil/scope-draft/<issue>`
  (`lib/rulings/draft_ref.py:1-25`). The text is only checked as plain text and posted
  verbatim; nothing is parsed. P3. It could carry the JSON items beside the rendered
  text.
- **A28. Landed-post detection by exact body equality** (`lib/rulings/post.py:105-108`).
  Correct for a re-read of our own post. P3, no change needed.
- **A29. In-process string control flow** (not stored, but the same smell):
  `lib/intake_route.py:1446` `_NOT_LISTED` placement strings tested with `startswith`
  at `:1422,1431,1551,1556,1563`; `lib/epic_audit.py:789` matches the start of our own
  exception message. P3. These are refactors to enums or dataclasses.
- **A30. Third-party text:**
  - Issue and PR URLs parsed from `gh` stdout: `intake_route.py:234,1582`,
    `:709` `_PR_URL_RE`; `github.create_issue` returns gh's stdout (`github.py:1555`).
  - The `(HTTP 404)` suffix of gh stderr (`rulings/draft_ref.py:54`,
    `epic_docs.py:425`).
  - GitHub's depth-error prose (`epic_chain.py:85`).
  - gh search full text (`epics.py:384`, `intake_route.py:636`), always re-verified.
  - `git rev-list` with `%x1f` separators (`merge_review/record.py:418`,
    `merge_review/open_pr.py:187`), which is the good pattern for git.
  - GitHub merge and squash subjects (`linkage.py:142-143`).

---

## H findings: text written by humans and parsed (a first-class category)

Added after a scope change from the owner. Each entry is free text a human writes that
the tooling or an agent then parses. For each one I name a `vrg` tool that would let the
human produce the structured form instead, the way the vrg tools already mechanize agent
steps. Priority follows what the text gates: **P1** if it controls flow.

**The pattern to copy:** `vrg-ruling-reply` and `vrg-scope-change` already post *as the
human* from the human's shell. They check the login (`rulings/human_post.py:28`
`require_login`) and show the exact bytes and SHA-256 for confirmation (`:51` `show`).
That flow can emit a tool-rendered, schema-versioned JSON trailer with the same guarantee:
the human confirms what is posted, and the parser reads only what our code wrote.

### H1. Exemption decision: `Decision: approve` or `Decision: refuse` (same text as A4)

- **Parser:** `lib/rulings/approvals.py:124` `parse_decision`, through `:196` `_judge`
  and `:229` `verified_approvals`.
- **Who writes it:** the human. The skill prints two ready-made `vrg-ruling-reply`
  commands, but the parse is of the posted text, and a hand-typed reply in the GitHub
  UI is parsed the same way.
- **What it gates:** **merge.** `agent_gates.py:218` serves submit, the finalize watch
  and the audit.
- **Failure modes:** any second line starting with `decision:` refuses; a case or
  spacing variant is "no decision".
- **Replacement tool:** `vrg-ruling-reply --issue … --request <id> --decision
  approve|refuse`. It takes no free text. It posts the human-visible line plus a
  tool-rendered marker, `{"schema":"vrg-ruling-reply/1","request":<id>,"decision":"approve","fingerprint":"<sha>"}`,
  echoing the fingerprint from the request so the approval is bound to the change. To
  keep the "a human comment carries no agent marker" rule (`marker.py:12-14`), the marker
  counts only on a comment by the human login, under a distinct prefix such as
  `<!-- vrg-human`.
- **Priority:** P1.

### H2. Ruling reply items: `<id>: <decision text>` lines (the reply side of A2)

- **Parser:** none in the tooling. The reply is checked only as plain text
  (`exchange.py:87-90`) and handed to the agent raw (`bin/vrg_ruling.py:270`; `--json`
  wraps the prose in `body`). The agent reads which items to fix, file, defer or not fix
  (`skills/merge-review/SKILL.md:957-1031`).
- **Who writes it:** the human. It is usually a draft the agent pushed over the draft
  ref (`rulings/draft_ref.py`, `render_reply` at `items.py:206`) that the human may edit,
  or a reply typed in the UI.
- **What it gates:** the merge-review fix loop, and so what lands in the PR.
- **Failure modes:** a missed or misread item is invisible to the tooling. Only the
  flagged security items have an enum (`RULING_DECISIONS`, `items.py:43`), and only in the
  draft file, not in the posted comment.
- **Replacement tool:** `vrg-ruling-reply --items reply.json`, or an interactive mode
  that walks the request's item IDs, read from the A1 marker payload, and asks for one
  decision per item (`fix|file|defer|wont-fix`, with optional one-line text). It posts
  the readable lines plus a JSON trailer
  `{"schema":"vrg-ruling-reply/1","request":<id>,"items":[{"id":"R1","decision":"fix","text":"…"}]}`.
  `vrg-ruling read --json` then returns the parsed items, not a prose `body`, and refuses
  a reply that does not cover every requested ID.
- **Priority:** P1.

### H3. PR review comments and review bodies

- **Parser:** no tooling parser. `bin/vrg_pr_review_comments.py` and
  `vrg-issue-read --pr --json` deliver trusted human comments as raw `body` text with
  their role, path, line and thread. pr-repair acts on every human item
  (`skills/pr-repair/SKILL.md:200-203,255-275`), and epic-retrospective mines them
  (`skills/epic-retrospective/SKILL.md:176-181`).
- **Who writes it:** the human, in the GitHub UI.
- **What it gates:** pr-repair's fixes and pushes to an open PR. A review comment does
  not hold the merge (`pr-repair/SKILL.md:255-256`), so a comment that races the
  auto-merge can be lost.
- **Failure modes:** whether a comment is a request for change, a question or a
  non-blocking remark, and whether it has been dealt with, are all inferred from prose.
  Nothing records it as resolved.
- **Replacement tool:** `vrg-pr-review --pr <url> --item-file …` (run as the human). It
  posts each request with a JSON trailer
  `{"schema":"vrg-review-item/1","id":"V1","kind":"change|question|nit","blocking":true,"path":…,"line":…}`,
  and it could hold auto-merge while a blocking item is open. GitHub UI comments stay
  allowed, but are treated as unstructured and listed for the human to classify. A
  matching agent-side `respond` would close each ID.
- **Priority:** P1.

### H4. Checkpoint hand ticks (`- [X] <stage>` in the web UI; same block as A18)

- **Parser:** `lib/checkpoint.py:56` `_ITEM_RE` (accepts `[X]` deliberately),
  `bin/vrg_checkpoint.py:141`.
- **Who writes it:** mixed. `vrg-checkpoint tick` (the agent) or a human tick in the UI.
- **What it gates:** which epic-create stage resumes.
- **Failure modes:** a hand edit that adds prose or a blank line makes the block
  malformed (exit 6; `test_checkpoint.py:101,111`).
- **Replacement tool:** already exists. `vrg-checkpoint tick`, or `reconcile --tick` for
  the human, records "the human says it is done". Recommend that skills direct humans to
  it instead of UI ticks, and record the tick's actor in a JSON payload.
- **Priority:** P1 (control flow), low risk.

### H5. Scope change text (same text as A23)

- **Parser:** the header only, in `rulings/scope.py:58`, which has no caller in `src`.
  The body is free text that the agent reads as the task's new scope.
- **Who writes it:** the human, through `vrg-scope-change`, often from an agent draft
  (`draft_ref.py` `push_scope_draft`).
- **What it gates:** what the task implements, and so what merge review judges in scope.
- **Replacement tool:** extend `vrg-scope-change` with `--add`, `--drop` or
  `--acceptance` items. It posts a JSON trailer
  `{"schema":"vrg-scope-change/1","changes":[{"op":"add","text":…}]}` that the merge-review
  request builder can include mechanically.
- **Priority:** P1 on the agent side, P2 for the tooling.

### H6. `Standalone-confirmed` (same text as A24)

- **Parser:** `lib/epic_audit.py:1281,1312` (an exact line in any trusted comment).
- **Who writes it:** the human, by hand.
- **What it gates:** it suppresses a report-only audit finding (an ad-hoc task that looks
  misplaced).
- **Replacement tool:** `vrg-epic-audit confirm-standalone <ref> --reason …`, posting a
  human marker `{"schema":"vrg-standalone/1"}`. Or route it through a `vrg-ruling`
  request on the task.
- **Priority:** P2.

### H7. Hand-written or hand-edited body links (`Parent:` lines, legacy Documents lines)

- **Parser:** `lib/epics.py:119,358,889` (`Parent:`, which no tool produces today, A13);
  `lib/epic_docs.py:301-314` (legacy `Documents:`, `Spec:` and `Plan:` lines,
  hand-written before the marked section existed).
- **Who writes it:** the human (legacy).
- **What it gates:** `Parent:` is the fallback epic membership, which feeds
  planning_close and routing (P1 when it is used). Legacy Documents lines only affect the
  audit and the upsert (P3).
- **Replacement tool:** `vrg-epic-link` and `vrg-epic-move` (native sub-issues) and
  `vrg-epic-docs` already exist. Recommend migrating, with a one-off audit `--close` that
  converts body-only `Parent:` links (`epic_audit.py:2392` already reports them).
- **Priority:** P2. Of the two, only the `Parent:` fallback reaches control flow.

### H8. Intake and task bodies written by humans (prose scanned for issue refs)

- **Parser:** `lib/epic_audit.py:1285` `_BODY_ISSUE_RE` (cross-org refs, report-only).
  `epics.py:120,124` and `security_records.py:87` scan the same bodies for `Parent:`,
  `Blocked-by:` and `Security advisory:` lines wherever they appear, so a hand-written
  body can trigger a blocked or held state.
- **Who writes it:** a human (through `vrg-intake-create` `--body`, or the UI).
- **What it gates:** report-only, except that a stray `Blocked-by:` or
  `Security advisory:` line in a human body is honoured (P1 by reach).
- **Replacement tool:** `vrg-intake-create` and `vrg-issue-create` already own the
  structured parts (`--blocked-by` renders the lines). Recommend that readers accept these
  lines only inside the tool-rendered block, so prose elsewhere in a human body is never
  parsed.
- **Priority:** P2.

**Hotspot summary.** Rulings (H1, H2) and review comments (H3) are the human-text
hotspots that control flow. H1 is already strict but unversioned. H2 and H3 are parsed by
an LLM from prose, with no structured record at all.

---

## Places already on JSON (the good pattern)

- **Trust-layer reads.** All GraphQL JSON; the author and role are structured
  (`lib/trust.py`).
- **Ruling inputs.** Items files with strict schemas (`lib/rulings/items.py`).
- **merge-review private files.** `request-<step>.json`, `capture-<step>.json`
  (`"schema":"merge-review-capture/1"`, `capture.py:1-17`), `open-request.json`,
  `screen-review.json`, `ruling-*.json`.
- **PR workflow state.** The ready state and the batch marker (`pr_workflow/state.py:136`,
  `pr_workflow/batch_marker.py:162`).
- **JSON output flags on the tools.** `vrg-ruling read --json`, `vrg-issue-read --json`
  (with `linked_issues` derived by regex: a hybrid), `vrg-queue --json`,
  `vrg-checkpoint status --json`, `vrg-epic-parent --json`, `vrg-epic-audit --epic`
  (JSON only), `vrg-pr-review-comments --json`.
- **Native GitHub relationships.** Sub-issues and blockers, read as GraphQL JSON
  (A13's target).

**Hybrids to flag:**

- A1: a JSON-less marker inside an HTML comment, found by a last-line rule.
- A5: a tool-computed line that only counts under an agent-written prose line.
- A7: fenced JSON found by regex in markdown, with coverage carried in trailing prose
  lines.
- A8: body regex first, with the ready-state JSON as fallback (`finalize_watch.py:625-628`),
  plus the intentional regex blind spot for `Planning issue: Closes`.
- A18 and A21: HTML-comment-delimited markdown regions.
- `vrg-issue-read --json`: `linked_issues` comes from `LINKAGE_RE`, and comment `body`
  fields are raw text for agents to parse.

---

## Tool text output that agents are told to read (from the plugin skills)

One line each; the agent side is a separate audit.

- `vrg-epic-parent` prints `<epic ref> <kind>` (`skills/epic-create/SKILL.md:602`,
  `skills/epic-retrospective/SKILL.md:115`). It has `--json`, but the skills quote the
  text form.
- `vrg-intake-create` prints `Created <url> (intake, under <epic>).`, and on exit 1
  `created <url> but it is not linked …`; the skill branches on that text
  (`skills/intake-capture/SKILL.md:46-55`).
- `vrg-issue-create` exits 1 with `created …` when the issue was made but not linked
  (`skills/epic-create/SKILL.md:1188`).
- `vrg-non-review-item next-id` prints the next `N0.<i>` ID
  (`skills/issue-implement/SKILL.md:740`).
- `vrg-ruling request` and `respond` print comment IDs. `draft` and `draft-scope` print
  the human's command, which the skill relays (`skills/epic-implement/SKILL.md:477,520`,
  `skills/issue-implement/SKILL.md:91`).
- `vrg-ruling read --json` is used for the reply, but its `body` is prose
  (`skills/merge-review/SKILL.md:957`).
- `vrg-queue planning` exit 1 with `no open 'Epic (planning): <name>' …` is told apart
  by its text (`skills/epic-create/SKILL.md:625-628`).
- The merge-review outcome strings (`eligible`, `not-eligible (<reason>)`,
  `exempt: request <id>`, `stopped: request <id>`, `waiting: non-review items`) drive
  pr-repair's table (`skills/pr-repair/SKILL.md:353-360`). These are skill-to-skill text.
- `vrg-issue-read` (text mode) is the main way skills read bodies and comments, so
  every marker in A10-A23 is also parsed by agents (`skills/epic-create/SKILL.md:612,672`,
  `skills/pr-repair/SKILL.md:159`, `skills/issue-implement/SKILL.md:367`).
- The eligibility line `Merge review: done: …` is copied by agents into report-ready
  `--notes` (`skills/hoshin/references/logbook.md:185`). The tooling does not parse it
  there (grep found no reader outside `record.py`).

---

## Cross-cutting

### Recurring patterns

1. **A `Key: value` line anywhere in a trusted body or comment, one regex per key.**
   `Parent:`, `Blocked-by:`, `Continues:`, `Container:`, `Primary:`, `Proxy:`,
   `Planning:`, `Epic:`, `Docs task:`, `Tasks filed:`, `Outcome:`, `Deferred …:`,
   `Revisit when:`, `Deferred from:`, `Sized …:`, `Epic-size:`, `Security advisory:`,
   `Reason:`, `Fingerprint:`, `Decision:`, `release-group …`. There are about twenty
   regexes, each with its own whitespace, case and anchoring rules. Some allow leading
   whitespace or bullets (`epics.py:120`, `operational_close.py:34`, `linkage.py:27`);
   others are exact.
2. **"Any wins" or "latest wins" over all trusted comments.** The trust layer stops
   outsiders, but not a trusted human or agent *quoting* an old marker (A10, A12, A22).
   Only the ruling marker (A1) and the merge-review record (A5) require an agent author
   and a fixed position.
3. **Markers with no producing tool.** A10, A11 and A12 are typed by an LLM following
   skill prose and posted with raw `vrg-gh issue comment` or `--body`. The format
   constant lives in Python, but nothing renders it.
4. **HTML-comment regions in bodies.** Epic docs, checkpoint, and the release modules
   outside scope. They share `issue_body.split_lines` and `line_ending` but each
   reimplements region finding.
5. **Templates without versions.** A3's byte-for-byte re-render makes any wording change
   a breaking change for history. No text format in scope carries a schema version.
   (The merge-review capture JSON, `merge-review-capture/1`, is the exception and the
   model.)
6. **Titles and search as identity** (A16, A11, A13): gh full-text search, then a regex
   re-verify, then a trust re-read.

### Shared helpers that would become the JSON envelope

- **Envelope grammar:** `lib/rulings/marker.py`. The rules are agent-authored, the last
  line, the only prefix line, and an exact match; it reports malformed markers and
  `render_marker` refuses bad input. Generalize it to
  `<!-- vrg-state {"schema":"<kind>/<n>",…} -->` with a schema registry. The
  `plain_text.check_plain_text` prefix ban (`rulings/plain_text.py:30`) extends to the
  new prefix, so prose can never forge one.
- **Writer:** `rulings/post.py:post_comment_once` (post once, detect a landed post) and
  `issue_body.write_body` and `post_comment`.
- **Reader:** `rulings/comments.read_stream` (IDs, author, role, edited), which is better
  than `trusted_comments.bodies` because it keeps author, role and edit state, which
  "agent-authored only" needs.
- **Body blocks:** `issue_body.split_lines`, `line_content` and `line_ending`, plus a
  shared region finder lifted from `checkpoint._blocks` and `epic_docs._region`.
- **PR linkage:** `linkage.py` and `pr_body.build_pr_body` become one renderer of the
  visible closing lines *and* a machine block, plus one reader.

### A natural first slice

1. **A12 `Outcome: SUCCESS`.** It has one gate (`vrg_gh.py:532`), one audit reader
   (`epic_audit.py:559`) and two skill producers. Adding `vrg-operational-result` and the
   generalized marker proves the envelope end to end, fixes the "a later FAILURE does not
   revoke" gap, and can read both forms during migration.
2. **Then A10 and A11, the planning markers.** These are the highest-risk producer-less
   text, because they drive an automatic close of an issue through the PR body.
3. **Then A5 and A3, the merge gate's own records.** Move the record, exemption
   fingerprint and accepted-risk into the payload, and demote the eligibility line to
   display.
4. **A8, PR linkage, last.** It has the most consumers, and it must keep GitHub-visible
   `Closes` lines, so it needs a "block plus visible lines must agree" rule rather than a
   replacement.

For the human side, a parallel first slice is **H1 plus H2 together**: give
`vrg-ruling-reply` a structured mode (`--decision` and `--items`) with a JSON trailer
under a human-only marker prefix. That establishes the "human produces the structured
form" envelope for H3 (`vrg-pr-review`) and H5 (`vrg-scope-change`) to reuse.
