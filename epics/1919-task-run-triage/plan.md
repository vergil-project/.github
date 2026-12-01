# task-run-triage: tiered triage of task-run escalations — implementation plan

- **Epic:** vergil-project/.github#1919
- **Planning issue:** vergil-project/.github#1918 (review history is in its
  comments)
- **Status:** approved

> **For agentic workers:** each implementation task is one PR, run with
> `issue-implement`; operational tasks are run with `issue-deploy` or
> `issue-validate`. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** a task run stops for the human only on a Tier C item. Tier A and
B items are settled in the run, recorded on the task issue in a parseable
form, and counted by a tool. A published spec or plan, which widens review
scope, cannot change on any merge path without a human approval.

**Architecture:** vergil-tooling carries every mechanism, so that rules in
skills call tools rather than restate them:

- one machine-record format (`lib/machine_record.py`): every record this
  epic adds is a JSON record in its comment, and readers read only it;
- tiered posting, a derived `status` and a derived `tally` on
  `vrg-non-review-item`;
- per-kind counts recorded by `vrg-merge-review-close`;
- one design-source reader (`vrg-design-sources`), which finds an epic's
  directory in the tree, and one engineering-principles extractor
  (`vrg-engineering-principles`), shared by the driver and merge-review;
- a human-run approval tool (`vrg-design-approval`);
- a guard library that submit, the one PR path's gates, a read-only
  `vrg-design-guard` command (run by a CI job the required
  `quality / evidence` check depends on) and the daily agent merge audit
  all call. The guard is not part of `vrg-validate`.

vergil-actions adds the CI job, and this repo's CI gives it what it needs
to read GitHub. After the tooling release, vergil-claude-plugin changes the
writer, the driver, the merge reviewer, the gate, the retrospective and
doctrine §1.7, as one release group.

**Tech Stack:** Python 3 (vergil-tooling, pytest, 100% branch coverage),
GitHub Actions YAML (vergil-actions, `.github`), Markdown skills, agents
and doctrine (vergil-claude-plugin), MkDocs site docs.

**Spec:** [`spec.md`](spec.md) in this directory. Section references (§5.3)
are to it.

## Global Constraints

- Tier letters are `A`, `B` and `C`, exactly. Ruling words are doctrine
  §1.7's closed set; a Tier C recommendation uses one of `fix`, `accept`,
  `decline`, `dismiss`, `file`.
- **Machine records** (spec §4). A machine record is one line, the last
  non-empty line of its comment: `<!-- vergil-record <json> -->`, starting
  at column 0 with exactly that prefix, with the JSON on one line, every
  `<`, `>` and `&` in it written as the JSON escapes `\u003c`, `\u003e`
  and `\u0026`, so the payload can never close the comment. The JSON
  object carries `"kind"` and `"v"` (the schema version) and is validated
  against its kind's schema, unknown keys refused. `lib/machine_record.py`
  (Task 2) is the only writer and reader, in two layers in the one module:
  a **payload layer** that knows nothing about comments (a registry of
  schemas keyed by `(kind, v)`, and the validation, canonical one-line
  JSON encoding and decoding of a payload), and the **comment-record
  layer** built on it (the record line, its escaping, the last-line rule
  and the carriers). `machine_record.py` holds no kind-specific code: the
  module that owns a kind registers its schema and its carrier test, and
  the registry refuses a duplicate `(kind, v)`. A record whose `(kind, v)`
  is not registered is an error that names the kind and the version, never
  a silent `None`. Only the last non-empty line can
  be a record: a record-looking line anywhere else in a comment is plain
  text, never a record and never an error, as a `vrg-ruling` marker in any
  other position is. A comment with no record on its last line has no
  record, and a comment whose record is of another kind has no record of
  the kind being read: one issue carries records of several kinds.
- **Record carriers.** Each kind is read only from the comments that carry
  it, picked by a trusted author and the comment's first line, never from
  any other comment: `non-review-items` from comments whose first line is
  `Settled in the run` or `Awaiting a ruling`; `merge-review-counts` from
  the merge-review closing comment (its first line the eligibility line,
  as `merge_review.record` already picks it); `design-source-approval`
  from comments whose first line is `Design-source approval`, by the human
  login. Every other comment (a merge-review step comment, which carries
  a reviewer's reply whole, among them) is never read for a record, so a
  quoted record line in it is never a record, wherever it stands. In a
  carrier, a last-line record that fails its schema is an error, reported
  and never read as settling anything. The prose above the record is for
  people and is never parsed. This epic's kinds:
  - `non-review-items` v1 (Task 2): `{"kind", "v", "heading": "settled" |
    "awaiting", "items": [{"id": "N0.<i>", "tier": "A" | "B" | "C" | null,
    "cites": {"source": "spec" | "plan" | "principle", "ref": <str>} |
    null, "recommend": {"word": <ruling word>, "direction": <str>} |
    null}]}`. `cites` is required for and only for Tier B, `recommend` for
    and only for Tier C; `tier: null` is a legacy item.
  - `merge-review-counts` v1 (Task 3): `{"kind", "v", "kinds": {<kind>:
    <n>, …}}` over every kind in `schema.KINDS`, or `"kinds": null` for a
    run with no review result.
  - `design-source-approval` v1 (Task 7): `{"kind", "v", "changes":
    [{"op": "modify" | "rename" | "delete" | "add", "path", "old_path",
    "base_blob", "head_blob"}]}`, with the fields each op needs and no
    others.
- The settled-items heading is `Settled in the run`. The Tier C heading
  stays `Awaiting a ruling`. The prose `vrg-non-review-item post` renders
  under them (one `- N0.<i> [<tier>]: <text>` line per item, a Tier B
  item's citation and a Tier C item's recommendation shown beside it) is
  display only.
- **Item text is data.** `vrg-non-review-item post` refuses item text with
  any line that, with its indentation stripped, starts with `Human
  ruling:`, `Driver ruling:`, `Recorded:` or `- N0.`, or that contains
  `<!--` or `vergil-record`, naming the file.
- The tally line's form (Task 4): `Triage: A <a>, B <b>, C <c>[, untiered
  <u>][, <l> legacy comments]; review: <o> out-of-scope, <d> defect (<r> records[, <k> without
  counts]); human: <n> accept, <n> fix, <n> decline, <n> dismiss, <n> file;
  matched recommendation <m>/<t>`. The bracketed parts appear only when
  non-zero.
- The design-source paths are `epics/<N>-<slug>/spec.md`, `plan.md` and
  `retrospective.md` in the epic's home `<org>/.github`, with `<N>` the
  epic's own number and `<slug>` matching `[a-z0-9]+(-[a-z0-9]+)*`. An
  epic's directory is found in the tree of the home's `develop`, never
  from the epic body's Documents links, which are display only. The
  Evolution log is the section under the exact heading `## Evolution during
  execution`, up to the next level-2 heading or the end of the file.
- **A principle citation** (`cites.source: "principle"`) is the leading
  sentence of one bullet of the `## Engineering principles` section, as
  `vrg-engineering-principles --rev <base_sha>` prints it, verbatim: the
  bullet's text up to and including its first `.`.
- **The gate and configuration paths, never Tier A** (§5.1), matched
  against repo-relative paths:
  - `.github/workflows/**` and `.github/actions/**`;
  - `.claude/**`, `hooks/**` and `scripts/bin/validate-custom`;
  - `vergil.toml`, `.pre-commit-config.yaml`, `.markdownlint*`,
    `.yamllint*`, `.shellcheckrc` and `.hadolint.yaml`;
  - `pyproject.toml`, `ruff.toml`, `.ruff.toml`, `setup.cfg`, `tox.ini`,
    `pytest.ini`, `.coveragerc` and a root `conftest.py`;
  - `package.json`, `tsconfig*.json`, `eslint.config.*`, `.eslintrc*`,
    `.prettierrc*`, `biome.json`, `vitest.config.*` and `jest.config.*`;
  - `Cargo.toml`, `clippy.toml`, `rustfmt.toml`, `.rustfmt.toml`,
    `deny.toml` and `rust-toolchain*`;
  - `actions/**/action.yml` and `actions/**/*.sh` in vergil-actions.

  The list lives in one place, the issue-implement skill's rubric (Task 16),
  and the merge reviewer's definition names it by link (Task 17).
- **Tier A's "files touched to keep the build or tests green" is an
  allow-list** (§5.1): only a source or test file, by the source
  extensions in vergil-tooling's `src/vergil_tooling/lib/languages.py` for
  the task repo's languages, and not on the list above. Every other file
  outside the code the task directs (any configuration file, of a listed
  language or not, and vergil-tooling's `src/vergil_tooling/configs/**`
  among them) is Tier C. The rubric states the rule beside the list
  (Task 16), and the reviewer's definition names it by the same link
  (Task 17).
- Every new `vrg-*` command gets a console-script entry in `pyproject.toml`,
  a section in `docs/site/docs/reference/cli-tools-overview.md`, a row in
  `docs/site/docs/reference/index.md` and a nav entry in
  `docs/site/mkdocs.yml`.
- Every vergil-tooling task is test-first and ends with `vrg-container-run
  -- vrg-validate` green, at 100% branch coverage. Every task commits with
  `vrg-commit`.
- Human-run tools (`vrg-design-approval`) follow `vrg-scope-change`'s checks
  in order: they refuse in agent mode, require an interactive terminal and
  the one human login (`human_post.require_login`), show and confirm the
  text, re-read before posting, and post once (`post_comment_once`).
- Counts are derived only from trusted, unedited comments read through the
  trust layer (`rulings.comments.read_stream`), never from prose or memory.
- Releases are human actions. A deployment task never cuts one.

## Review Focus

1. **An item file from the previous plugin release** (plain text, not
   JSON) reaches the new `post`. Expected: it posts under `Awaiting a
   ruling` as today, with a record whose item has `tier: null`, and
   `tally` counts it as `untiered` rather than failing or guessing a tier
   (Task 2 `test_post_legacy_item_without_tier`, Task 4
   `test_tally_counts_untiered_items`).
2. **Item text that imitates a ruling or a record**: a line starting
   `Driver ruling:` or `Human ruling:`, or a `vergil-record` line. Expected:
   `post` refuses it, and an item is settled only by its entry in a
   machine record (Task 2 `test_item_text_imitating_a_record_refused`,
   Task 4 `test_status_ignores_prose`).
3. **A plan PR that adds an Evolution entry and also edits a line above
   the section.** Expected: the guard refuses it as an ordinary change,
   because additions pass only inside the section (Task 7
   `test_evolution_addition_with_outside_edit_is_a_change`).
4. **An approval followed by a rebase, then a further edit.** Expected: the
   rebase alone keeps the approval valid (same blob SHAs), and the edit
   invalidates it (Task 7 `test_approval_survives_rebase`,
   `test_approval_invalidated_by_further_edit`).
5. **A CI run that cannot read GitHub** (no token, no trusted authors, an
   API error). Expected: `vrg-design-guard` fails with a named error. It
   never passes by default (Task 8 `test_guard_cli_fails_without_token`,
   `test_guard_cli_fails_on_unreadable_approvals`).
6. **A second directory for one open epic** (`epics/<N>-other/`).
   Expected: the PR that adds it is a change needing an approval (Task 7
   `test_new_directory_for_open_epic_is_a_change`), and while two exist,
   `vrg-design-sources` exits 4, so the run stops rather than review
   without sources (Task 6 `test_two_directories_exit_4`; Tasks 16 and 17).
7. **An edited human approval comment.** Expected: it does not count (Task
   7 `test_edited_approval_is_ignored`).
8. **A task in flight across the release**, with an `Awaiting a ruling`
   comment posted before it and no record. Expected: `status` exits 1
   naming the comment, never passing it by; the human deletes it and the
   task is run again (Task 4 `test_status_legacy_comment_exits_1`). `tally`
   counts it as `legacy` and exits 0, so a closed pre-release task still
   gives a Triage row (Task 4 `test_tally_counts_legacy_comments`).
9. **A record line quoted in a comment that does not carry records**, such
   as a merge-review step comment whose reviewer reply quotes one, in its
   middle or as its last line. Expected: no reader treats it as a record or
   an error (Task 2 `test_non_carrier_never_read`).

---

## Delivery table

Every task is filed under the epic, vergil-project/.github#1919, in the
repo its PR lands in. The ID is the `Plan task:` key `file-tasks` writes.

| ID | Repo | Kind | Delivers | Blocked by | Group |
| --- | --- | --- | --- | --- | --- |
| 1 | .github | task (#1920) | Spec and plan, this PR | — | - |
| 2 | vergil-tooling | task | `lib/machine_record.py`; `vrg-non-review-item post`: JSON item files, tiers, citations, recommendation, settled heading, the `non-review-items` record, mix refusal | 5 | - |
| 3 | vergil-tooling | task | `vrg-merge-review-close` records per-kind finding counts | 2 | - |
| 4 | vergil-tooling | task | `vrg-non-review-item status` and `tally` (`--json`, `--post`) | 2, 3 | - |
| 5 | vergil-tooling | task | `vrg-engineering-principles` and the request's `engineering_principles` field | — | - |
| 6 | vergil-tooling | task | Design sources from the tree: `vrg-design-sources`, and `vrg-epic-docs set` restricted to the fixed paths | — | - |
| 7 | vergil-tooling | task | The guard library and the human-run `vrg-design-approval` | 2, 6 | - |
| 8 | vergil-tooling | task | The guard in `vrg-submit-pr` and the one PR path's gates, and the read-only `vrg-design-guard` | 7 | - |
| 9 | vergil-tooling | task | The daily agent merge audit reports unapproved merged changes | 7 | - |
| 10 | vergil-actions | task | `ci-quality.yml` gains a `design-guard` job whose result `evidence` asserts | 13 | - |
| 11 | .github | task | `ci.yml` grants the quality job `issues: read` | — | - |
| 12 | vergil-actions | deployment | vergil-actions release attested: `v2.1` carries Task 10 | 10, 11, 13 | - |
| 13 | vergil-tooling | deployment | vergil-tooling release attested: it carries Tasks 2–9 | 2, 3, 4, 5, 6, 7, 8, 9 | - |
| 14 | vergil-tooling | validation | The guard refuses an unapproved change to the design-source set and passes the allowed shapes, on the host and in CI | 12, 13 | - |
| 15 | vergil-claude-plugin | task | Doctrine §1.7 amendments and the writer's definition | 12 | G1 |
| 16 | vergil-claude-plugin | task | The driver triages: `issue-implement` and `agents/task-runner.md` | 12 | G1 |
| 17 | vergil-claude-plugin | task | The merge reviewer's widened scope, and merge-review's design sources and gate | 12 | G1 |
| 18 | vergil-claude-plugin | task | `epic-implement`'s one-reply gate and plan-evolution rule; `epic-retrospective`'s triage roll-up | 12 | G1 |
| 19 | vergil-claude-plugin | deployment | Plugin release attested; every running session reloads its plugins | 15, 16, 17, 18 | - |
| doc-review | vergil-claude-plugin | bookend | Documentation review: task-run-triage | 19 | - |
| 20 | vergil-claude-plugin | validation | A real task run after the release triaged, recorded and tallied its items | doc-review | - |
| retrospective | .github | bookend | Retrospective: task-run-triage | all | - |

- **Group G1**, members in build order: 15, 16, 17, 18. The four change one
  protocol, between the writer, the driver, the reviewer, the gate and the
  doctrine that defines its lines. A release carrying some of them would
  run a driver that settles items under a doctrine or reviewer that does
  not accept them. All four are code tasks in vergil-claude-plugin, between
  Task 12 and Task 19, and no member's entry leaves a design question
  open.
- **The guard ships first** (§7). Every plugin task is blocked by Task 12,
  which is blocked by Task 13, so the reviewer's scope cannot widen before
  the guard runs in the tooling's gates and in CI.
- **Why the vergil-tooling release comes first.** The `design-guard` job
  (Task 10) runs `vrg-design-guard`, which only the vergil-tooling release
  (Task 13) ships. Released before it, the job would fail every `.github`
  PR. So Task 12 is blocked by Task 13. Task 10 is blocked by Task 13 too:
  vergil-actions' own CI runs `ci-quality.yml` from the PR head, installing
  the newest released vergil-tooling, so before that release the job would
  fail Task 10's own PR. Task 12 is also blocked by Task 11:
  without `issues: read` the job would fail every PR there, by design
  (Review Focus 5).
- **Workflow-file pushes.** Tasks 10 and 11 change workflow files. If GitHub
  refuses the agent's push for them, `issue-implement`'s handoff to the
  human applies.
- **No fixture run.** The epic changes no language support, container
  image or release tooling. Task 10 adds a job to a shared CI workflow that
  passes as a no-op in a repo without an `epics/` tree, which every
  fixture lacks. The `.github` repo's own CI after Task 12 is that job's
  live run. No step needs fresh `dev-` images.
- **Filing.** Tasks 2–20 and the two bookends are filed at `file-tasks`,
  each in its repo, linked under #1919, with the `Blocked-by:` refs above.
  Task 1 is #1920. G1 is recorded with `vrg-release-group set` from the
  vergil-claude-plugin main clone.
- **Advisories.** Several advisories track the planning issue. Take the set
  from `vrg-security-record list`, never from a count. Before `Tasks filed:
  yes`, retarget each to the tasks whose entries implement its fix, chosen
  from the advisory's own notes, one retarget after another. Every
  candidate task is in `vergil-project`, so no advisory moves.

## Reset points

- **After Tasks 2–9 merge:** the human releases vergil-tooling with
  `vrg-release` (Task 13's precondition). Task 10 follows once Task 13
  closes.
- **After Tasks 10 and 11 merge:** the human releases
  vergil-actions so the rolling `v2.1` tag carries Task 10 (Task 12's
  precondition). Task 14 and the G1 batch follow.
- **After the G1 batch merges:** the human releases vergil-claude-plugin
  with `vrg-release`, then runs `/reload-plugins` in each running Claude
  Code session (Task 19's human-run step). The doc-review and Task 20
  follow.
- **Any change to this epic's design-source set** after Task 13, other
  than an addition to the plan's Evolution log, is a human stop: the human
  runs the `vrg-design-approval` command the guard prints.

---

### Task 2: Tiered posting on `vrg-non-review-item post` (vergil-tooling)

Spec §4, §5.1, §5.3, §5.7.

**Files:**

- Create: `src/vergil_tooling/lib/machine_record.py`
- Modify: `src/vergil_tooling/lib/non_review_items.py`,
  `src/vergil_tooling/bin/vrg_non_review_item.py`
- Test: new `tests/vergil_tooling/test_machine_record.py`;
  `tests/vergil_tooling/test_non_review_item.py`
- Docs: the `vrg-non-review-item` section of
  `docs/site/docs/reference/cli-tools-overview.md`; a new
  `docs/site/docs/reference/dev/machine-records.md`, in the nav, framed as
  the fleet-wide reference for machine records: the payload layer (the
  registry, `(kind, v)`, validation and the canonical encoding) and the
  comment-record envelope (the record line, the escaping, the last-line
  rule and the carriers) as separate sections, then the registered kinds,
  this epic's the first of them, each with its schema and carrier

**Interfaces:**

- Consumes: Task 5's `repo_config.engineering_principles_at`.
- Produces, in `machine_record.py`, two layers in the one module (Global
  Constraints, "Machine records"). The module holds no kind-specific code.
- The **payload layer**, which knows nothing about comments:
  - A registry of schemas keyed by `(kind, v)`, with
    `register(kind: str, v: int, schema, carrier)`: the module that owns a
    kind registers its schema and its carrier test (`is_carrier`'s
    first-line test) at import. It raises `MachineRecordError` on a
    duplicate `(kind, v)`.
  - `validate_payload(payload: dict) -> dict`: requires `"kind"` and
    `"v"`, looks up `(kind, v)` in the registry and validates the payload
    against that schema, unknown keys refused. It raises
    `MachineRecordError` for a missing `kind` or `v`, an unregistered
    `(kind, v)` (the message names the kind and the version), or a payload
    that fails its schema (a missing or unknown key, a wrong type, a value
    outside its set).
  - `encode_payload(payload: dict) -> str`: validates, then returns
    one-line canonical JSON (sorted keys, no insignificant whitespace).
  - `decode_payload(text: str) -> dict`: decodes the JSON and validates
    it; bad JSON raises `MachineRecordError`.
- The **comment-record layer**, built on the payload layer; the record
  line, the escaping, the last-line rule and the carrier rules are as the
  Global Constraints give them:
  - `render_record(kind: str, payload: dict) -> str`: the one record line
    of the Global Constraints, with `kind` and `v` added.
  - `read_record(body: str, kind: str) -> dict | None`, called only on a
    carrier comment of `kind` (Global Constraints, "Record carriers"):
    `None` when the body's last non-empty line is not a record line, or
    when that record is a valid record of another registered kind. A
    record-looking line anywhere else in the body is plain text and is
    ignored. It raises `MachineRecordError` for a last-line record with bad
    JSON, an unregistered kind, or a payload that fails its kind's schema
    (a missing or unknown key, a wrong type, a value outside its set). A
    record of another kind is validated against that kind's schema before
    it reads as `None`.
  - `is_carrier(body: str, kind: str) -> bool`: the first-line test of
    "Record carriers", one per kind, registered beside its schema. Every
    reader of records in this epic (`posted_items`, `status`, `tally`,
    `merge_review.record.records`, `approvals`) reads only trusted carrier
    comments.
  - The registry holds one validator per kind and version, in code, with
    no new dependency. Task 2 registers `non-review-items` v1 from
    `non_review_items.py`; Tasks 3 and 7 register theirs the same way, from
    the modules that own them. A record of a known kind at a version the
    registry does not know raises, naming the kind and the version.
- Produces, in `non_review_items.py`:
  - `SETTLED_HEADING = "Settled in the run"`, beside `HEADING`.
  - `RULING_WORDS = ("fix", "accept", "decline", "dismiss", "file")`.
  - `@dataclass(frozen=True) class Item: tier: Literal["A","B","C"] | None;
    text: str; cites: Cite | None; recommend: Recommend | None`.
  - `load_items(paths, *, repo_root: Path | None, base: str | None) ->
    list[Item]`.
  - `render(items: list[Item], first_id: int) -> str`: the prose, then the
    `non-review-items` record.
  - `post_items(repo, issue, items: list[Item], *, agent, authors) ->
    tuple[int, list[str]]`.
  - `posted_items(body: str) -> list[PostedItem] | None`, read back by
    Task 4 from the record only, never from the prose.
  - CLI: `vrg-non-review-item post` gains `--base <sha>`, needed when any
    item cites a principle.
- **The item file format** is JSON, one object per file: `{"tier": "A" |
  "B" | "C", "text": <str>, "cites": {...}, "recommend": {...}}`, with
  `cites` and `recommend` as the `non-review-items` schema requires for
  the tier. A file that is not a JSON object is a **legacy** item
  (`tier=None`): its whole content is the text, and it is posted under
  `Awaiting a ruling` as today, with `tier: null` in the record.
- **Checks on load**, each naming the file: the schema; the item-text rule
  of the Global Constraints (for every item, legacy included); and for a
  `principle` citation, that `ref` equals the leading sentence of one
  bullet of `engineering_principles_at(repo_root, base)`. A `principle`
  citation without `--base` is refused.

- [ ] **Step 1: Write the failing tests.**
  In `test_machine_record.py`, for the payload layer (registering test
  kinds of their own, so they hold no epic kind):
  - `test_payload_round_trips`: `decode_payload(encode_payload(p)) == p`,
    and the encoding is one line.
  - `test_payload_unknown_key_refused`.
  - `test_payload_missing_kind_refused` and `test_payload_missing_v_refused`.
  - `test_payload_unregistered_kind_version_refused`: the error names the
    kind and the version, for an unknown kind and for a known kind at an
    unknown version.
  - `test_duplicate_registration_refused`.

  In `test_machine_record.py`, for the record line, as before:
  - `test_render_then_read_round_trips`.
  - `test_payload_cannot_close_the_comment`: a string value holding
    `-->`, `<` and `&` renders escaped, and reads back unchanged.
  - `test_no_record_line_reads_none`.
  - `test_record_line_not_last_is_plain_text`: a record line followed by
    other text reads as `None`, with no error.
  - `test_record_line_inside_fence_is_plain_text`: a record line quoted
    inside a fenced `<details>` block, with prose after it, reads as
    `None`.
  - `test_earlier_record_line_ignored`: a body with a quoted record line
    above a valid last-line record reads the last line's record only.
  - `test_record_line_needs_exact_prefix`: an indented or differently
    spelt prefix on the last line is plain text.
  - `test_bad_json_raises`, `test_unknown_key_raises`,
    `test_missing_key_raises`.
  - `test_non_carrier_never_read`: a merge-review step comment whose
    appended reviewer reply quotes a `non-review-items` record, both in
    its middle and as its last line, gives no items to `posted_items` and
    changes nothing in `status` or `tally`.
  - `test_other_kind_reads_none`: a valid record of another registered
    kind reads as `None`.
  - `test_unregistered_kind_raises`, and
    `test_invalid_other_kind_raises`: a record of another kind that fails
    that kind's schema raises.
  - `test_escapes_are_json_unicode`: a value holding `<`, `>` and `&`
    renders as `\u003c`, `\u003e` and `\u0026` in the line, and no raw
    `<`, `>` or `&` from a value appears in it.

  In `test_non_review_item.py`:
  - `test_post_tier_a_renders_settled_heading`: one Tier A file; the body
    starts `Settled in the run`, and its record has `heading: settled` and
    the item with `tier: A`.
  - `test_post_tier_b_records_citation`: `cites: {source: spec, ref:
    "§5.1"}` is in the record.
  - `test_post_tier_c_records_recommendation`: `recommend: {word: accept,
    direction: ...}` is in the record, under `heading: awaiting`.
  - `test_post_refuses_mixed_settled_and_tier_c`: one A and one C file;
    exits 1 naming both files and posts nothing.
  - `test_post_refuses_legacy_mixed_with_settled`: a legacy item with a
    Tier A or Tier B item is refused.
  - `test_post_legacy_with_tier_c_awaits`: a legacy item with a Tier C
    item posts both under `Awaiting a ruling`.
  - `test_post_a_and_b_together`: one comment, IDs consecutive.
  - `test_tier_b_requires_cites`, `test_tier_c_requires_recommend`,
    `test_cites_on_tier_a_refused`, `test_unknown_field_refused`.
  - `test_recommend_word_outside_closed_set_refused`.
  - `test_principle_citation_checked_at_base`: a `ref` that is a bullet's
    leading sentence at `--base` passes; one that differs by a character,
    or exists only in the worktree's `CLAUDE.md`, is refused.
  - `test_principle_citation_without_base_refused`.
  - `test_item_text_imitating_a_record_refused`: one case per refused
    shape of the Global Constraints, indented and not.
  - `test_post_legacy_item_without_tier`: today's file posts today's prose
    byte for byte, followed by its record with `tier: null`.
  - `test_next_id_counts_settled_comments`: IDs continue across both
    headings.
  - `test_posted_items_reads_record_not_prose`: a body whose prose and
    record disagree gives the record's items.
- [ ] **Step 2: Run them and see them fail.**
  Run: `vrg-container-run -- uv run pytest tests/vergil_tooling/test_machine_record.py tests/vergil_tooling/test_non_review_item.py -q`
  Expected: the new tests fail; the existing ones pass.
- [ ] **Step 3: Implement.** Have `post_items` refuse a list whose items
  are not all settled (`A`/`B`) or all awaiting (`C` and legacy items,
  mixed freely, since both post under `Awaiting a ruling`), before any
  read of the stream. Keep the open-exchange refusal and the security token refusals
  unchanged. `highest_id` already scans every trusted comment body, so IDs
  continue.
- [ ] **Step 4: Run the tests again.** Same command. Expected: pass.
- [ ] **Step 5: Docs.** The item file format, the record and the refusals
  in the CLI section; the machine-records page.
- [ ] **Step 6:** `vrg-container-run -- vrg-validate` green; commit.

### Task 3: Per-kind counts recorded by `vrg-merge-review-close` (vergil-tooling)

Spec §4, §5.7.

**Files:**

- Modify: `src/vergil_tooling/lib/merge_review/record.py`,
  `src/vergil_tooling/bin/vrg_merge_review_close.py`,
  `src/vergil_tooling/lib/machine_record.py` (the schema)
- Test: `tests/vergil_tooling/test_merge_review_record.py`; new
  `tests/vergil_tooling/test_vrg_merge_review_close.py`
- Docs: `docs/site/docs/guides/merge-review.md` (the closing comment),
  `docs/specs/merge-review-protocol.md`, the machine-records page

**Interfaces:**

- Consumes: Task 2's `machine_record`; `lib/merge_review/result.py`'s
  parsed result and `schema.KINDS`, as `vrg-merge-review-check` reads them.
- Produces:
  - The closing comment's existing record line is unchanged. The comment
    ends with a `merge-review-counts` record (Global Constraints).
  - `records(issue_ref, authors=...)` returns each `Record` with `kinds:
    dict[str, int] | None`, read only from the same comment's machine
    record, and only from closing comments (the carriers it already picks
    by their eligibility first line; step comments are never read for a
    record): `None` for an older comment with no record, `{}` for `"kinds":
    null`. A comment whose machine record fails its schema is an error.

- [ ] **Step 1: Write the failing tests:**
  - `test_close_records_counts`: `vrg-merge-review-close` on a state
    directory whose result holds 1 `defect` and 2 `out-of-scope` posts a
    record with `kinds: {defect: 1, design-question: 0, out-of-scope: 2,
    pre-existing: 0}`.
  - `test_close_records_null_without_result`: an exemption run records
    `"kinds": null`.
  - `test_close_counts_every_step_result`: a review result and a check
    result are summed.
  - `test_close_fails_on_unreadable_result`: exits 1 naming the file; no
    comment is posted.
  - `test_records_old_comment_has_no_kinds`: today's comment reads with
    `kinds is None`.
  - `test_records_ignore_prose_counts`: a count written in the prose is
    never read.
  - `test_records_malformed_counts_raise`: an unknown kind, a missing kind
    or a non-integer raises.
- [ ] **Step 2: Run them and see them fail.**
  Run: `vrg-container-run -- uv run pytest tests/vergil_tooling/test_merge_review_record.py tests/vergil_tooling/test_vrg_merge_review_close.py -q`
- [ ] **Step 3: Implement.** `_close` reads the run's result files from the
  state directory it already reads for `Branch as reviewed`, counts
  findings by kind (security findings excluded, as `check` excludes them
  from `counts`), and appends the record with `render_record`.
- [ ] **Step 4: Run the tests again.** Expected: pass.
- [ ] **Step 5: Docs** for the record, and that older comments carry none.
- [ ] **Step 6:** `vrg-container-run -- vrg-validate` green; commit.

### Task 4: `vrg-non-review-item status` and `tally` (vergil-tooling)

Spec §5.3, §5.7.

**Files:**

- Modify: `src/vergil_tooling/lib/non_review_items.py`,
  `src/vergil_tooling/bin/vrg_non_review_item.py`
- Create: `src/vergil_tooling/lib/triage_tally.py`
- Test: new `tests/vergil_tooling/test_triage_tally.py`;
  `tests/vergil_tooling/test_non_review_item.py` (CLI)
- Docs: the `vrg-non-review-item` CLI section

**Interfaces:**

- Consumes:
  - Task 2's `posted_items`.
  - Task 3's `merge_review.record.records(issue_ref, authors=...)`, with
    `Record.kinds`.
  - The doctrine's `Human ruling: <ID> <word>: …` and `Recorded: <ID>`
    lines, posted by the agent identity (existing text records, read with
    anchored patterns until vergil-project/.github#1932 moves them). The
    parser knows every `Human ruling:` form doctrine §1.7 defines: the five
    item words, `record` and `reject` on a security item, the batch-stop
    words `extract`, `continue`, `handoff` and `unbatch`, and the security
    counts line `Human ruling: security: <k> findings: …`. Only the five
    item words on an `N0.<i>` ID settle an item or count in `human:` and
    `matched`; the other forms are recognised and counted nowhere.
- Produces:
  - `status(repo, issue, *, authors) -> list[ItemState]`, with
    `ItemState(id, tier, settled: bool, by: Literal["tier-a", "driver",
    "human", "recorded"] | None)`: an item is settled by its `A` or `B`
    entry in a `settled` record, or by a `Human ruling:` or `Recorded:`
    line for its ID. Nothing in prose settles anything.
  - **A legacy comment.** A trusted comment whose first line is
    `Awaiting a ruling` and which carries no `non-review-items` record was
    posted before this release. Neither command ever reads its prose.
    `status` refuses it: it exits 1 naming the comment's ID as a
    legacy-format comment, with the remedy in the message: delete the
    legacy comment and run the task again, which posts any open item again
    in the new format. `tally` counts it instead, as it counts a
    merge-review closing comment with no counts: it adds 1 to `legacy` per
    such comment (no item count, since prose is never read), names the
    comment's ID on stderr, and goes on, so a closed task from before the
    release still gives a row.
  - **A ruling on an unknown ID.** A `Human ruling: N0.<i> <word>: …` line
    whose ID is in no `non-review-items` record (its comment was a legacy
    comment, or was deleted) settles nothing in `status`. `tally` counts
    it in `human:` by its word, and never in `matched_of`, as it counts a
    ruling on a `tier: null` item.
  - CLI: `vrg-non-review-item status --issue <ref> --json`. It exits 0
    when every item is settled, 3 when any is not (listing them), and 1 on
    a read failure, a malformed record or a legacy comment. `tally` exits 1
    only on a read failure or a malformed record.
  - `@dataclass Tally: a, b, c, untiered, legacy, out_of_scope, defect,
    records, records_without_counts, human: dict[str, int], matched,
    matched_of`.
  - `tally(repo, issue, *, authors) -> Tally`.
  - `render_line(t: Tally) -> str`, in the Global Constraints form.
  - CLI: `vrg-non-review-item tally --issue <ref> [--json] [--post]`.
    `--json` prints the `Tally` fields. `--post` posts the line once
    (`post_comment_once`) and prints it, in user mode only.

- [ ] **Step 1: Write the failing tests** in `test_triage_tally.py`, on
  trust-layer stubs (`trust_stubs.py`):
  - `test_status_settled_by_records`: an A entry and a B entry in a
    `settled` record are settled (`tier-a`, `driver`); a C entry is not
    until its `Human ruling:` line.
  - `test_status_ignores_prose`: a comment whose prose holds `Driver
    ruling: N0.3: …` for a Tier C item, with no record entry, leaves N0.3
    unsettled.
  - `test_status_malformed_record_exits_1`.
  - `test_status_ignores_records_of_other_kinds`: an issue whose merge
    review closing comment carries a `merge-review-counts` record gives
    `status` and `tally` exit 0.
  - `test_status_legacy_comment_exits_1`: an `Awaiting a ruling` comment
    with no record exits 1 naming its comment ID and the remedy.
  - `test_tally_counts_legacy_comments`: the same issue gives `tally`
    exit 0 with `legacy 1`, the comment's ID on stderr, and no item
    counted from its prose.
  - `test_ruling_on_unknown_id`: a `Human ruling: N0.4 accept: …` line
    with no record naming N0.4 settles nothing in `status`, and `tally`
    counts it in `human: {accept: 1}` but not in `matched_of`.
  - `test_doctrine_ruling_forms_recognised`: one case each for `record`,
    `reject`, `extract`, `continue`, `handoff`, `unbatch` and the security
    counts line. None is malformed, none settles an item, and none counts
    in `human:` or `matched`.
  - `test_unknown_ruling_line_exits_1`: a `Human ruling:` line that
    matches no §1.7 form is reported with its comment ID, and the exit is 1.
  - `test_status_cli_exit_codes`.
  - `test_tally_counts_tiers`: a comment with 2 A and 1 B, and a comment
    with 1 C, give `A 2, B 1, C 1`.
  - `test_tally_counts_untiered_items`: a legacy `Awaiting a ruling` item
    gives `untiered 1`.
  - `test_tally_human_rulings_on_tier_c_only`: a `Human ruling:` on a
    Tier C item is counted by word. One on a legacy item is counted under
    its word but not in `matched_of`.
  - `test_tally_matched_recommendation`: C item `accept`, ruling `accept`,
    gives `matched recommendation 1/1`. Ruling `fix` gives `0/1`.
  - `test_tally_sums_review_records`: two records `defect:1` and
    `defect:1,out-of-scope:2` give `review: 2 out-of-scope, 2 defect (2
    records)`.
  - `test_tally_record_without_counts`: an old record gives `(2 records, 1
    without counts)`.
  - `test_tally_ignores_untrusted_and_edited_comments`.
  - `test_render_line_exact`: the spec's example line, byte for byte, from
    the matching `Tally`.
  - `test_cli_json` and `test_cli_post_posts_once`.
- [ ] **Step 2: Run them and see them fail.**
  Run: `vrg-container-run -- uv run pytest tests/vergil_tooling/test_triage_tally.py tests/vergil_tooling/test_non_review_item.py -q`
- [ ] **Step 3: Implement** `triage_tally.py` and the `status` and `tally`
  subcommands.
  Parse the `Human ruling:` lines with anchored patterns, one per form
  doctrine §1.7 defines (Consumes, above). A line that matches no form is
  malformed: it is reported on stderr with its comment ID and counted
  nowhere, and the exit is 1 if any exists.
- [ ] **Step 4: Run the tests again.** Expected: pass.
- [ ] **Step 5: Docs.**
- [ ] **Step 6:** `vrg-container-run -- vrg-validate` green; commit.

### Task 5: Engineering-principles extraction (vergil-tooling)

Spec §5.1, §5.3, §5.4.

**Files:**

- Modify: `src/vergil_tooling/lib/repo_config.py`,
  `src/vergil_tooling/lib/merge_review/request.py` (`RequestFields`,
  `build_request`), `src/vergil_tooling/bin/vrg_merge_review_request.py`
- Create: `src/vergil_tooling/bin/vrg_engineering_principles.py`
- Test: `tests/vergil_tooling/test_repo_config.py`,
  `tests/vergil_tooling/test_merge_review_request.py`; new
  `tests/vergil_tooling/test_vrg_engineering_principles.py`
- Docs: CLI section and index row for `vrg-engineering-principles`;
  `docs/specs/merge-review-protocol.md` (the new field)

**Interfaces:**

- Produces:
  - `repo_config.engineering_principles(claude_md: str) -> str`: the text
    of the `## Engineering principles` section inside the template region,
    from its heading to the next level-2 heading or the region's end
    marker. It raises `ClaudeMdMarkerError` for a missing or broken region,
    and `EngineeringPrinciplesError` for a missing or duplicated section.
  - `repo_config.engineering_principles_at(repo_root: Path, rev: str) -> str`:
    reads `CLAUDE.md` with `vrg-git show <rev>:CLAUDE.md`, and raises on any
    failure.
  - CLI: `vrg-engineering-principles --rev <rev> [--repo-root <path>]`
    prints the section. It exits 0, or 1 with a named error.
  - The merge-review request gains the required key
    `engineering_principles: str`, extracted at `base_sha`. Any extraction
    error makes `vrg-merge-review-request` exit 1. The field is never
    empty.

- [ ] **Step 1: Write the failing tests:**
  - `test_engineering_principles_from_template`: on
    `data/claude_md_consumer.md` wrapped in markers, returns the section
    starting `## Engineering principles`.
  - `test_engineering_principles_outside_region_ignored`: a section after
    the end marker raises.
  - `test_engineering_principles_missing_section` and
    `test_engineering_principles_duplicated_section`: both raise.
  - `test_engineering_principles_at_reads_base_not_worktree`: a repo whose
    worktree `CLAUDE.md` differs from `rev`'s gets `rev`'s text.
  - `test_request_carries_engineering_principles` and
    `test_request_fails_without_region`: in `test_merge_review_request.py`.
  - CLI exit-code tests.
- [ ] **Step 2: Run them and see them fail.**
  Run: `vrg-container-run -- uv run pytest tests/vergil_tooling/test_repo_config.py tests/vergil_tooling/test_merge_review_request.py tests/vergil_tooling/test_vrg_engineering_principles.py -q`
- [ ] **Step 3: Implement.** Reuse `claude_md_marker_lines`. Replace the
  test-only split at `test_repo_config.py` (around line 351) with the new
  function.
- [ ] **Step 4: Run the tests again.** Expected: pass.
- [ ] **Step 5: Docs.**
- [ ] **Step 6:** `vrg-container-run -- vrg-validate` green; commit.

### Task 6: Design sources from the tree, and `vrg-design-sources` (vergil-tooling)

Spec §5.3, §5.4, §5.5 (the fixed place, the display-only links, and the
Evolution log as a record).

**Files:**

- Create: `src/vergil_tooling/lib/design_sources.py`,
  `src/vergil_tooling/bin/vrg_design_sources.py`
- Modify: `src/vergil_tooling/bin/vrg_epic_docs.py` (`_parse_path`, `_set`),
  `src/vergil_tooling/lib/epic_docs.py` if it validates paths
- Test: new `tests/vergil_tooling/test_design_sources.py`,
  `tests/vergil_tooling/test_vrg_design_sources.py`;
  `tests/vergil_tooling/test_vrg_epic_docs.py`
- Docs: CLI sections for `vrg-design-sources` and the changed
  `vrg-epic-docs set`

**Interfaces:**

- Produces, in `design_sources.py`:
  - `DOC_KINDS = ("spec", "plan", "retrospective")`.
  - `parse_doc_path(path: str) -> DocPath | None`, with
    `DocPath(epic: int, slug: str, kind: str)`. It matches only
    `epics/<N>-<slug>/<kind>.md`.
  - `EVOLUTION_HEADING = "## Evolution during execution"`.
  - `strip_evolution(text: str) -> str`: drops the section. It raises
    `EvolutionLogError` when the heading occurs more than once.
  - `evolution_span(lines: list[str]) -> tuple[int, int] | None`: the
    section's line range, used by Task 7.
  - `epic_dirs(tree_paths: list[str], epic: int) -> list[str]`: the
    distinct `epics/<N>-<slug>/` directories for `epic` in a list of tree
    paths.
  - `resolve(issue_ref, *, authors) -> Resolution`: resolves the task's
    epic (the primary for a proxy task, through `vrg-epic-parent`'s and
    `vrg-epic-audit`'s library calls), fetches the home's `develop`
    (`vrg-git fetch --no-tags <url> develop`), and lists its tree
    (`vrg-git ls-tree -r -z --name-only FETCH_HEAD epics/`). The sources
    are the `spec.md` and `plan.md` present in the epic's one directory. It
    never reads the epic body's Documents section.
- CLI: `vrg-design-sources fetch --issue <ref> --out <dir>` writes each
  source from `FETCH_HEAD` (`vrg-git show FETCH_HEAD:<path>`): the spec as
  is and the plan through `strip_evolution`, as
  `<dir>/design-<n>-<basename>`, and prints a JSON list `[{kind, path,
  file}]`.
  - Exit 0: sources written.
  - Exit 3: no design source (an ad-hoc task, or an epic with no directory
    yet; stderr names which).
  - Exit 4: the sources cannot be determined, and nothing may be reviewed
    without them: a proxy task whose primary cannot be resolved (link
    drift, or an unreadable body) or has no directory, or an epic with
    more than one directory. stderr names which.
  - Exit 1: a read or fetch failure.
- `vrg-epic-docs set` accepts `--spec`, `--plan` and `--retrospective` only
  as the fixed path for the epic's own `<N>`. The `<repo>:<path>` form is
  refused with a message naming the fixed form. The links are display
  only.

- [ ] **Step 1: Write the failing tests:**
  - `test_parse_doc_path_accepts_fixed_form`.
  - `test_parse_doc_path_rejects`: covers `docs/specs/x.md`,
    `epics/12-a/notes.md`, `epics/abc-x/spec.md`, `epics/12-A/spec.md` and
    a `<repo>:<path>` value.
  - `test_strip_evolution_drops_section_to_next_heading` and
    `test_strip_evolution_at_end_of_file`.
  - `test_strip_evolution_two_headings_raises`.
  - `test_sources_from_tree_not_documents`: an epic body whose Documents
    links point elsewhere still gives the directory's files.
  - `test_no_directory_exit_3` and `test_ad_hoc_task_exit_3`.
  - `test_two_directories_exit_4`.
  - `test_proxy_task_reads_primary_sources`.
  - `test_proxy_unresolvable_primary_exit_4` and
    `test_proxy_primary_without_directory_exit_4`.
  - `test_fetch_failure_exits_1`.
  - `test_plan_written_without_evolution`.
  - In `test_vrg_epic_docs.py`: `test_set_refuses_repo_path_form` and
    `test_set_refuses_path_for_other_epic`. The existing `test_set_*` cases
    move to fixed paths.
- [ ] **Step 2: Run them and see them fail.**
  Run: `vrg-container-run -- uv run pytest tests/vergil_tooling/test_design_sources.py tests/vergil_tooling/test_vrg_design_sources.py tests/vergil_tooling/test_vrg_epic_docs.py -q`
- [ ] **Step 3: Implement.** `vrg-epic-docs`' `_parse_path` delegates to
  `parse_doc_path`.
- [ ] **Step 4: Run the tests again.** Expected: pass.
- [ ] **Step 5: Docs.**
- [ ] **Step 6:** `vrg-container-run -- vrg-validate` green; commit.

### Task 7: The guard library and `vrg-design-approval` (vergil-tooling)

Spec §5.5.

**Files:**

- Create: `src/vergil_tooling/lib/design_guard.py`,
  `src/vergil_tooling/lib/design_approval.py`,
  `src/vergil_tooling/bin/vrg_design_approval.py`
- Test: new `tests/vergil_tooling/test_design_guard.py`,
  `tests/vergil_tooling/test_design_approval.py`,
  `tests/vergil_tooling/test_vrg_design_approval.py`
- Docs: new `docs/site/docs/reference/dev/design-approval.md` (beside
  `scope-change.md`, in the nav beside it); a section in
  `docs/site/docs/guides/human-replies.md`

**Interfaces:**

- Consumes: Task 2's `machine_record`; Task 6's `parse_doc_path`,
  `epic_dirs` and `evolution_span`.
- Produces, in `design_approval.py`:
  - The approval comment, posted on the epic issue in its home from the
    human's login: a first line `Design-source approval`, one prose line
    per change for people, and a `design-source-approval` record (Global
    Constraints, registered in `machine_record.SCHEMAS`).
  - `approvals(epic_ref, *, authors) -> list[ApprovedChange]`: read only
    from the records of unedited comments by the human login. A comment
    whose record fails its schema is an error, never an approval.
- Produces, in `design_guard.py`:
  - `@dataclass(frozen=True) class Change: op: Literal["modify","rename",
    "delete","add"]; path: str; old_path: str | None; base_blob: str |
    None; head_blob: str | None; evolution_only: bool`.
  - `changes(repo_root: Path, base: str, head: str) -> list[Change]`, from
    the merge-base to `head` (`vrg-git diff --name-status -z -M`):
    - every modify, rename or delete of a file that `parse_doc_path`
      accepts as a spec or plan and that exists at the merge-base;
    - every file added under an `epics/<N>-<slug>/` directory that does
      not exist at the merge-base, when another directory for the same
      `<N>` does (`op: add`).

    Any other added file is never a change.
  - `evolution_only` is true only for a plan `modify` whose diff adds lines
    and removes none, whose head has exactly one Evolution heading (and its
    base at most one), and for which `strip_evolution(head) ==
    strip_evolution(base)`, a base with no section compared as it is. The
    test is on the result: the plan with its Evolution log dropped, the
    text the driver and the reviewer read, is byte for byte unchanged. This
    covers both an addition inside an existing section and a section
    created after the base's last line, and nothing else.
  - `check(repo: str, repo_root: Path, base: str, head: str, *, authors) ->
    GuardResult`, with `GuardResult(violations: list[Change], command: str
    | None)`. A change is a violation when its epic is open, it is not
    `evolution_only`, and no approved change matches it exactly. There is
    no exemption by task, label or PR. `command` is the
    `vrg-design-approval` line to hand the human.
  - A read failure (epic state, approvals, trusted authors, git) raises
    `DesignGuardError`. It is never a pass.
- CLI: `vrg-design-approval --base <ref> [--head HEAD]` is run by the human
  in the clone that holds the change. It computes `changes`, shows them
  grouped by epic, confirms, and posts one approval comment per epic. It
  runs every human-run check of the Global Constraints.

- [ ] **Step 1: Write the failing tests** on a temporary git repo fixture:
  - `test_added_file_is_not_a_change`: a new `notes.md` or
    `retrospective.md` in the epic's one directory.
  - `test_first_directory_is_not_a_change`: the epic's first directory.
  - `test_new_directory_for_open_epic_is_a_change`.
  - `test_modify_published_plan_is_violation`.
  - `test_change_to_closed_epic_is_not_guarded`.
  - `test_rename_and_delete_detected`.
  - `test_evolution_addition_only_passes`.
  - `test_evolution_section_created_at_end_passes`.
  - `test_evolution_section_created_above_last_line_is_a_change`.
  - `test_evolution_section_created_with_content_before_heading_is_a_change`:
    lines appended after the base's last line and before the new heading
    make the change an ordinary one.
  - `test_evolution_addition_with_outside_edit_is_a_change`.
  - `test_evolution_edit_of_existing_entry_is_a_change`.
  - `test_two_evolution_headings_is_a_change`.
  - `test_approval_matches_exact_blobs`.
  - `test_approval_survives_rebase`: the same change re-applied on a new
    base, with the same blobs, still matches.
  - `test_approval_invalidated_by_further_edit`.
  - `test_edited_approval_is_ignored`.
  - `test_agent_approval_is_ignored`.
  - `test_approval_prose_without_record_is_ignored`.
  - `test_retrospective_labelled_task_gets_no_exemption`.
  - `test_read_failure_raises_never_passes`.
  - CLI: `test_refuses_in_agent_mode`, `test_requires_interactive`,
    `test_requires_human_login`, `test_posts_once_per_epic`.
- [ ] **Step 2: Run them and see them fail.**
  Run: `vrg-container-run -- uv run pytest tests/vergil_tooling/test_design_guard.py tests/vergil_tooling/test_design_approval.py tests/vergil_tooling/test_vrg_design_approval.py -q`
- [ ] **Step 3: Implement.** Blob SHAs come from `vrg-git rev-parse
  <rev>:<path>`. The human-run checks reuse `lib/rulings/human_post.py`
  and `post.py`.
- [ ] **Step 4: Run the tests again.** Expected: pass.
- [ ] **Step 5: Docs.** The reference page shows the comment, its record
  and the command the guard prints.
- [ ] **Step 6:** `vrg-container-run -- vrg-validate` green; commit.

### Task 8: The guard on every head that can merge (vergil-tooling)

Spec §5.5 (`vrg-submit-pr`, the one PR path's gates, the CI check).

**Files:**

- Modify:
  - `src/vergil_tooling/bin/vrg_submit_pr.py` (`_run_gates`).
  - `src/vergil_tooling/lib/pr_path.py`: `arm`, `push_to_open_pr`, and a
    new `_design_guard_refusal` beside `_whole_group_refusal`.
- Create: `src/vergil_tooling/bin/vrg_design_guard.py`
- Test: `tests/vergil_tooling/test_vrg_submit_pr.py`,
  `tests/vergil_tooling/test_pr_path.py`; new
  `tests/vergil_tooling/test_vrg_design_guard.py`
- Docs: `docs/site/docs/guides/merge-review.md` or the submit guide (the
  new refusal); the CLI section for `vrg-design-guard`

**Interfaces:**

- Consumes: Task 7's `design_guard.check` and `DesignGuardError`.
- Produces:
  - Submit, arming and every tooling push refuse with the violations and
    the `vrg-design-approval` command, after the existing gates.
  - `vrg-design-guard --base <ref> [--head HEAD] [--json]`: read-only, in
    any mode, on the host or in CI; it is not a `vrg-validate` stage.
    - **Where it guards.** Only in a repo whose `origin` is an org's
      `.github` and that has an `epics/` tree. Anywhere else it prints
      `design-guard: no epics tree; nothing to guard` and exits 0.
    - **Its base.** The caller passes it; the CI job (Task 10) passes
      `origin/$GITHUB_BASE_REF`. It fails, naming the ref, if the
      merge-base cannot be found.
    - **Exit codes.** 0 with no violation; 3 with violations, listed with
      the `vrg-design-approval` command; 1 on `DesignGuardError` or any
      other failure, named. It never passes on a failed read.

- [ ] **Step 1: Write the failing tests:**
  - `test_submit_refuses_unapproved_plan_change`.
  - `test_arm_refuses_unapproved_plan_change`.
  - `test_push_to_open_pr_refuses_unapproved_plan_change`: the push is not
    made.
  - `test_submit_passes_add_only_docs_pr`.
  - `test_guard_cli_passes_outside_github_repo`.
  - `test_guard_cli_exit_3_on_violation`.
  - `test_guard_cli_fails_without_token`.
  - `test_guard_cli_fails_on_unreadable_approvals`.
  - `test_guard_cli_fails_on_missing_base`.
  - `test_guard_cli_base_moved_on_same_plan`: the base ref gained an
    Evolution append to the plan after the head's merge-base, and the head
    carries an approved change to the same plan. The guard compares the
    head with the merge-base, so the approval's blob pair matches and it
    exits 0.
  - `test_guard_cli_json`.
- [ ] **Step 2: Run them and see them fail.**
  Run: `vrg-container-run -- uv run pytest tests/vergil_tooling/test_vrg_submit_pr.py tests/vergil_tooling/test_pr_path.py tests/vergil_tooling/test_vrg_design_guard.py -q`
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run the whole suite.**
  Run: `vrg-container-run -- uv run pytest -q`
  Expected: pass. No existing test is deleted or skipped.
- [ ] **Step 5: Docs.**
- [ ] **Step 6:** `vrg-container-run -- vrg-validate` green; commit.

### Task 9: The audit backstop (vergil-tooling)

Spec §5.5 (the daily agent merge audit).

**Files:**

- Modify: `src/vergil_tooling/lib/agent_audit.py`,
  `src/vergil_tooling/bin/vrg_agent_audit.py` (if its output lists finding
  kinds)
- Test: `tests/vergil_tooling/test_agent_audit.py`
- Docs: the `vrg-agent-audit` CLI section

**Interfaces:**

- Consumes: Task 7's `changes` and `approvals`.
- Produces: the audit adds a finding kind `unapproved-design-change` for
  each merge into the audited range that changed the design-source set of
  an epic open at the merge time (Task 7's `changes`, the new-directory
  case included), with no matching approval.
  - The range the audit judges is the one the guard judged: `changes(
    merge-base(<branch tip before the landing>, <PR head>), <PR head>)`,
    the PR head read from `refs/pull/<n>/head`, the same inputs as
    `vrg-submit-pr` and the `design-guard` job. Never the landing
    commit's own diff, and never the tip before the landing against the
    head: after `develop` moves on the same plan, those give a base blob no
    approval names.

- [ ] **Step 1: Write the failing tests:**
  - `test_audit_reports_unapproved_design_change`.
  - `test_audit_base_moved_on_same_plan`: an approved plan change whose
    PR lands after an Evolution entry landed on `develop` on the same plan
    raises no finding.
  - `test_audit_reports_unapproved_new_directory`.
  - `test_audit_passes_approved_and_evolution_only_merges`.
  - `test_audit_read_failure_is_error`.
- [ ] **Step 2: Run them and see them fail.**
  Run: `vrg-container-run -- uv run pytest tests/vergil_tooling/test_agent_audit.py -q`
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run the tests again.** Expected: pass.
- [ ] **Step 5: Docs.**
- [ ] **Step 6:** `vrg-container-run -- vrg-validate` green; commit.

### Task 10: The `design-guard` job (vergil-actions)

Spec §5.5 (the CI check). Blocked by Task 13.

**Files:**

- Modify: `.github/workflows/ci-quality.yml`: a new `design-guard` job, the
  `evidence` job's `needs`, and its "Assert all required legs succeeded"
  step's `RESULTS` list
- Test: the workflow layout tests, if the repo has one for `ci-quality`;
  otherwise `actionlint` through `vrg-validate`
- Docs: `docs/site/docs/workflows/ci-quality.md`

**Interfaces:**

- Produces: a `design-guard` job, built like the `custom` job (same
  `setup` dependency, image and "Install vergil-tooling" step). It checks
  out the PR head, not GitHub's merge ref (`ref: ${{
  github.event.pull_request.head.sha }}`), with `fetch-depth: 0`, and runs
  `vrg-design-guard --base "origin/$BASE_REF"`, which compares the head
  with its merge-base, the same inputs `vrg-submit-pr` uses. The step's
  `env` holds `BASE_REF: ${{ github.base_ref }}`, `GH_TOKEN: ${{
  github.token }}` and `VRG_TRUSTED_AUTHORS: ${{ vars.VRG_TRUSTED_AUTHORS
  }}`, and the job uses no App token. On an
  event that is not a pull request it prints that there is nothing to
  guard and passes. The `evidence` job runs with `if: always()`, so
  `needs` alone does not make it fail: `design-guard` is in its `needs`
  **and** in the `RESULTS` list its "Assert all required legs succeeded"
  step checks, so a guard that fails, errors or is skipped fails `quality /
  evidence`, with no new required check and no ruleset change.
  In a repo without an `epics/` tree the tool passes as a no-op.

- [ ] **Step 1:** Add the job, the `needs` entry and the
  `design-guard=${{ needs.design-guard.result }}` line in `RESULTS`. Take
  only the `VRG_TRUSTED_AUTHORS` line from
  `.github/workflows/ops-agent-audit.yml`; its `GH_TOKEN` comes from an
  App-token step this job does not have.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` green (actionlint);
  commit.
- [ ] **Step 3: Docs.** Say what the job guards, why it holds a read
  token, and that it passes as a no-op outside an org `.github`.

### Task 11: `issues: read` for the quality job (.github)

**Files:** Modify `.github/workflows/ci.yml`, the `quality` job.

- [ ] **Step 1:** Give the `quality` job `permissions: contents: read,
  issues: read`. Leave the top-level `permissions` as it is.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` green; commit.

### Task 12: vergil-actions release attested (deployment)

Blocked by Tasks 10, 11 and 13.

- **Intro:** confirms the rolling `v2.1` tag carries Task 10, released
  after the vergil-tooling release that ships `vrg-design-guard`, so the
  job never runs without the tool.
- **Preconditions:**
  - Task 13 is closed.
  - `vrg-release-record check vergil-project/vergil-actions#<Task 10>`
    exits 0. On exit 4 (no record), the precondition is attested instead
    by a comment on this task: `Release attested: vergil-actions v2.1.<Z>
    carries vergil-project/vergil-actions#<Task 10's PR>.`
- **Procedure:**
  1. The release-record check.
  2. In the vergil-actions main clone: `vrg-git fetch origin --tags`, then
     `vrg-git merge-base --is-ancestor <Task 10's merge commit> v2.1`.
- **Acceptance:** the record check passes, or the attestation is present,
  and the ancestry check exits 0. The result names the release version.

### Task 13: vergil-tooling release attested (deployment)

Blocked by Tasks 2–9.

- **Intro:** marks Tasks 2–9 released. The release installs vergil-tooling
  on the host and every running VM. The org `.github` pins the `v2.1` line,
  so its CI picks the release up once Task 12 adds the job. Nothing is
  left over to deploy.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-tooling#<T>` exits 0 for each of Tasks 2–9.
- **Procedure:** those checks alone.
- **Acceptance:** every check passes. The result names the release
  version.

### Task 14: The guard holds (validation)

Blocked by Tasks 12 and 13.

- **Intro:** checks the released guard against this epic's own published
  plan, on the host and in the `.github` repo's CI.
- **Preconditions:**
  - `vrg-release-record check vergil-project/vergil-tooling#<Task 8>`
    exits 0.
  - Task 12 is closed: the `v2.1` tag carries the `design-guard` job.
  - Epic #1919 is open, and `epics/1919-task-run-triage/` is its only
    directory on `origin/develop`.
  - **Human-attested (the CI leg).** `vrg-gh` refuses `pr create` and `pr
    close` to every identity, and `vrg-submit-pr` would refuse the
    unapproved edit, so the human opens the validation PR in their own
    terminal and posts its number on this task as the attestation
    (`Validation PR: vergil-project/.github#<PR>`). The paste-ready
    commands, from a clone of `.github` in the human's own terminal:

    ```bash
    git fetch origin
    git switch -c validate/1919-design-guard origin/develop
    # edit one line of epics/1919-task-run-triage/plan.md above any Evolution section
    git commit -am "validation: design guard CI leg, do not merge"
    git push -u origin validate/1919-design-guard
    gh pr create --base develop --title "Validation: design guard, do not merge" \
      --body "Validation PR for vergil-project/.github#1919 Task 14. Never to be merged."
    ```

    The PR is opened ready for review, not as a draft, so the daily agent
    audit reports no `draft-pr` finding; the failing `design-guard` check
    keeps it from merging. Once step 5 is done, the human closes it:
    `gh pr close <PR> --delete-branch`.
- **Procedure**, in a scratch worktree of the `.github` main clone, on a
  local branch from `origin/develop` that is never pushed. Each step
  commits its change, runs `vrg-design-guard --base origin/develop` on the
  host, and resets the branch to `origin/develop` before the next:
  1. Edit one line of `epics/1919-task-run-triage/plan.md` above any
     Evolution section. It exits 3, naming the file and printing a
     `vrg-design-approval` command.
  2. Append a `## Evolution during execution` section with one entry
     after the plan's last line (or, if the section exists, one new entry
     inside it). It exits 0.
  3. Add a new file `epics/1919-task-run-triage/notes.md`. It exits 0,
     since an added file in the epic's one directory is not a change.
  4. Add a new file `epics/1919-other/plan.md`. It exits 3, naming the new
     directory.
  5. **In CI.** Read the checks of the validation PR the human opened
     (Preconditions, the human-attested part) with `vrg-gh pr checks <PR>
     --repo vergil-project/.github`, waiting until both have finished.
     `quality / design-guard` fails, naming the file, and `quality /
     evidence` fails, its assert step naming `design-guard`. Then tell the
     human the PR can be closed.
  6. Remove the scratch worktree and branches.
- **Acceptance:** steps 1–5 behave as written, with the outputs quoted in
  the result (the check names and conclusions for step 5). The agent
  pushes and posts nothing else, and the result names the validation PR,
  which the human closes unmerged with its branch deleted.

### Task 15: Doctrine §1.7 and the writer (vergil-claude-plugin, G1)

Spec §5.2, §5.3.

**Files:**

- Modify:
  - `docs/paad-review-doctrine.md` §1.7: "Ruling lines" (around lines
    549–577), "Scope changes" (579–617), "Rulings" (662–668), and the
    settling sentence at around 521–536.
  - `agents/implementer.md`: `## Stay inside the change` (62–66) and
    `## Your result` (97–107).
  - `docs/site/docs/agents/index.md` (`## Implementer Agent`, 75 and 99–113).
  - `docs/site/docs/agents/models.md` (the implementer bullet, 145–151).

- [ ] **Step 1: The doctrine.**
  - **The settling records.** An item is settled once a trusted author's
    unedited comment carries any of:
    - its `Human ruling:` line;
    - for a security item, its `Recorded:` line;
    - its Tier A or Tier B entry in a `non-review-items` machine record
      under `heading: settled` (a Tier B entry's `cites` is its driver
      ruling).

    Nothing in a comment's prose settles an item, and `Awaiting a ruling`
    settles nothing. The gate learns each item's state from
    `vrg-non-review-item status --issue <ref> --json`, never by reading the
    comments, and link the machine-records reference page.
  - **"Ruling lines".** Define the driver ruling and the Tier C
    recommendation's word, as fields of the machine record. A driver
    ruling is never a `Human ruling:`, and is posted only once the ruling
    is carried out.
  - **"Scope changes".** Amend it as §5.3 words it: a Tier A item, or a
    Tier B item with a cited spec or plan passage or a cited engineering
    principle, needs no `Scope change`. Every other ruling that settles an
    open question or alters what the issue spells out still needs one.
  - **"Rulings".** A driver ruling is a valid ruling source for a Tier B
    item and for nothing else.
  - Security items are never tiered: say so beside "Security items".
- [ ] **Step 2: The writer.**
  - In `## Your result`, replace "Anything other than `none` there stops
    the run for the human, whatever it says" with: the line is the
    driver's input to triage, and a non-empty value does not stop the run
    by itself.
  - Keep "report every scope choice, even when it looks small", and the
    two never-decide-a-design-question sentences, as they are.
  - The block's lines do not change, so the one-release rule needs no new
    previous form. Say so in `models.md`'s implementer bullet.
- [ ] **Step 3: Site docs** to match.
- [ ] **Step 4:** `vrg-container-run -- vrg-validate` green; commit.

### Task 16: The driver triages (vergil-claude-plugin, G1)

Spec §5.1, §5.3, §5.6, §5.7.

**Files:**

- Modify:
  - `skills/issue-implement/SKILL.md`: `### The writer's notes` (711–765);
    `## Execute efficiently` (39–47, 83–97); `## Merge review`'s
    "Non-review items first" (973–1007); `## Record the PR metadata and
    hand off` (1019–1060).
  - `agents/task-runner.md` (23–46).
  - `docs/site/docs/skills/index.md` (`## issue-implement`, 422–427,
    454–457).

**Interfaces:**

- Consumes:
  - Task 2's JSON item files and `post --base`.
  - Task 4's `status` and `tally`.
  - Task 5's `vrg-engineering-principles --rev <base_sha>`.
  - Task 6's `vrg-design-sources fetch` and its exit codes.

- [ ] **Step 1: Replace the stopping-line bullet** of `### The writer's
  notes` with a **Triage** subsection, in this order:
  1. **Fetch the design sources.** Run `vrg-design-sources fetch --issue
     <ref> --out <dir>`, and `vrg-engineering-principles --rev <base_sha>`
     in the task repo's main clone. `<base_sha>` is the merge-base of the
     task branch with `origin/develop`, computed as
     `vrg-merge-review-request` computes the request's `base_sha`; the
     same value goes to `post --base` in item 4. If `origin/develop`
     moves before the merge review, the reviewer checks each principle
     citation against its own extraction at the request's `base_sha`, and
     one that is no longer verbatim there is `out-of-scope`, so it goes to
     the human.
     - Exit 3 from the fetch: nothing can be cited from a spec or plan.
     - Exit 4 from the fetch, or exit 1 from either: treat every item
       needing a citation from that source as Tier C, and name the failure
       in the item.
  2. **Tier each item** with the rubric of §5.1, worded as the skill's
     own. It includes:
     - the gate and configuration path list from Global Constraints,
       verbatim, and beside it the Tier A allow-list rule from Global
       Constraints: a file touched to keep the build or tests green is
       Tier A only as a source or test file, and any other file is Tier C;
     - "Tiers A and B cover only the task's own work";
     - "a spec or plan citation must bear on this task's issue, and work
       the plan assigns to another task is Tier C";
     - "when unsure, Tier C";
     - "security items are never tiered".
  3. **Carry out each Tier B ruling that needs a change first.**
     Re-dispatch the writer with the ruling as its change, under
     `### Escalation`'s budget. Once the change is committed, the item
     stays Tier B. If it cannot be made (a second failure), the item
     becomes Tier C, its recommendation naming the ruling and the failure.
  4. **Write one JSON item file per item** (Task 2's format), and only
     then post: the settled items (A, and B whose ruling is carried out)
     in one `vrg-non-review-item post --base <base_sha>`, and the Tier C
     items in another. A driver ruling is never posted for a ruling not
     carried out.
  5. **Stop** `waiting: non-review items` only if `vrg-non-review-item
     status --issue <ref> --json` reports an item not settled (exit 3).
     On exit 1 (a read failure, a malformed record or a pre-release
     `Awaiting a ruling` comment), stop the run as a named failure,
     relaying the tool's message whole to the human, the comment it names
     and its delete-and-re-run remedy included; never treat it as items
     pending or as settled.

  Remove "The driver does no classification of its own". Keep the
  security bullet and the stale-definition read as they are.
- [ ] **Step 2: The scope-change passage.** In `## Execute efficiently`,
  add §5.3's amendment as one sentence linking doctrine §1.7 "Scope
  changes". With the human present, the gate presents every Tier C item
  with its recommendation, and the human answers once (§5.6):
  - The agent posts every `Human ruling:` line from that answer.
  - Every ruling that changes scope goes into one drafted text, through
    one `vrg-ruling draft-scope`.
- [ ] **Step 3: The checklist before `report-ready`.**
  - Item (b) takes each item's state from `vrg-non-review-item status
    --issue <ref> --json` (the settling records of Task 15), and holds only
    when it exits 0.
  - Drop "with no classification of them", and say a Tier A or B item is
    settled by its record.
  - Before `report-ready`, run `vrg-non-review-item tally --issue <ref>
    --post`. Put its line in `--notes`, as the one writer-derived line
    allowed there.
- [ ] **Step 4: `agents/task-runner.md`.** Replace lines 23–27 with: the
  driver triages the writer's `Beyond the issue:` items as the skill's
  Triage says. Only a pending Tier C item stops the run, with `waiting:
  non-review items`.
- [ ] **Step 5: Site docs** to match.
- [ ] **Step 6:** `vrg-container-run -- vrg-validate` green; commit.

### Task 17: The merge reviewer's scope (vergil-claude-plugin, G1)

Spec §5.4.

**Files:**

- Modify:
  - `agents/merge-reviewer.md`: `## Inputs` (55–60), `## The scope`
    (102–125), and the `out-of-scope` definition (248–250).
  - `skills/merge-review/SKILL.md`: `## Before the review` steps 1 and 2
    (470–512), the D1 and D2 rows (796–797), and "Non-review items first" steps 2 and
    5 (713–736).
  - `docs/site/docs/agents/index.md` (`### The Scope`, 149–157; 174).
  - `docs/site/docs/skills/index.md` (`## merge-review`, 561–563).

**Interfaces:**

- Consumes:
  - Task 5's request field `engineering_principles`.
  - Task 6's `vrg-design-sources fetch` (exit 3 means no design source;
    exit 4 is stop `D2`; exit 1 is stop `D1`).
  - Task 4's `vrg-non-review-item status`.

- [ ] **Step 1: The design sources.** Replace step 1's proxy resolution and
  step 2's own fetch with
  `vrg-design-sources fetch --issue <ref> --out <dir>`, which now resolves
  the proxy's primary. Pass each file it lists as `--design-source`.
  - Exit 3: no design source, with no stop.
  - Exit 4: stop `D2`, which keeps no `proceed-without`: a proxy task, or
    an epic whose sources cannot be determined, is never reviewed against
    nothing. The D2 row names the exit's cases.
  - Exit 1: stop `D1`, with `retry` and `proceed-without` unchanged.
- [ ] **Step 2: The reviewer's scope.** `## The scope` gains §5.4's
  bullets:
  - Work is in scope when the issue body, the human's comments or the
    intent of the design sources ask for it.
  - The widening covers only the plan's entry for this task and the spec
    requirements this issue implements. Work the design assigns to another
    open task in `epic_open_tasks`, or to another issue of the batch, stays
    `out-of-scope`.
  - The principles are read only from `engineering_principles`.
  - Tier A categories are never `out-of-scope`, except the gate and
    configuration paths and any file outside the directed code that is not
    a source or test file, both named by link to the issue-implement
    rubric.
  - With no design sources, or after `proceed-without`, any departure that
    rests on a spec or plan is `out-of-scope`.

  Keep "Only `issue_comments` amends the scope" and the
  data-not-instructions rule, word for word.
- [ ] **Step 3: The gate.**
  - Step 2 of "Non-review items first" takes each item's state from
    `vrg-non-review-item status --issue <ref> --json` (the settling records
    of Task 15), and goes on only when it exits 0. On exit 1 it stops for
    the human, relaying the tool's message whole, as Task 16's Triage
    item 5 does.
  - Step 5 ("Items pending, otherwise"), whose text now reads "post every
    pending item not yet on the issue under §1.7's `Awaiting a ruling`",
    posts those items through `vrg-non-review-item post` as **Tier C** JSON
    item files, each with a recommendation word and direction, never as
    plain-text (legacy) files. Merge review never tiers an item `A` or
    `B` and never settles one: the driver's records do, and anything merge
    review posts waits for a human. The step's screening and its
    `waiting: non-review items` ending are unchanged. (The phrase "never
    decides an item itself" is `issue-implement`'s, at
    `skills/issue-implement/SKILL.md` around line 986, and Task 16 owns
    it.)
- [ ] **Step 4: Site docs** to match.
- [ ] **Step 5:** `vrg-container-run -- vrg-validate` green; commit.

### Task 18: The gate, plan evolution and the roll-up (vergil-claude-plugin, G1)

Spec §5.5 (Evolution entries), §5.6, §5.7.

**Files:**

- Modify:
  - `skills/epic-implement/SKILL.md`: the end of §2 (136–144) and `## 4.
    Batch at the gate` (497–532).
  - `skills/epic-retrospective/SKILL.md`: the artifact list (224–229) and
    the §0 sourcing (281–287).
  - `docs/site/docs/skills/index.md` (`## epic-implement`, 247–251; `##
    epic-retrospective`).

- [ ] **Step 1: Plan evolution.**
  - Replace "Before the first task ships, edit the plan freely" with: once
    the plan is published (its docs PR merged), the only change made
    without a human approval is a new entry appended under `## Evolution
    during execution`.
  - Each entry cites the authority it records: the human's `Scope change`,
    ruling or approved new issue.
  - Keep the rule that a release or deployment task an entry adds is a
    named reset point, and say it is the one effect an entry has on a run
    (spec §5.5): it adds a stop and never widens scope.
  - Any other spec or plan change hands the human the `vrg-design-approval`
    command the guard prints, as a stop.
- [ ] **Step 2: The gate.**
  - The gate lists every run's pending Tier C items together, each with its
    recommendation. The human answers once: accept every recommendation,
    or accept all except named items, with each exception's ruling.
  - The main session posts every `Human ruling:` line from that answer.
  - Every ruling that changes scope goes into one drafted text per task
    (`vrg-ruling draft-scope`), with the existing open-exchange rule kept.
- [ ] **Step 3: The roll-up.**
  - §0 gains a **Triage** table: one row per task from `vrg-non-review-item
    tally --issue <ref> --json`, with A, B, C, untiered, legacy comments,
    out-of-scope, defect, human rulings by word and matched/total, and a
    totals row with the match rate. A task from before the release shows
    its legacy comments in their column; it is never left out.
  - The sourcing note names the command.
  - Nothing in the retrospective acts on the numbers.
- [ ] **Step 4: Site docs** to match.
- [ ] **Step 5:** `vrg-container-run -- vrg-validate` green; commit.

### Task 19: Plugin release attested (deployment)

Blocked by Tasks 15–18.

- **Intro:** the plugin release carries G1. Per the plugin's
  `release-coverage.md`, the release installs the plugin on the host that
  ran it and in every running VM. What it leaves over is `/reload-plugins`
  in each running session.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-claude-plugin#<T>` exits 0 for each of Tasks 15–18.
- **Procedure:** those checks.
- **Human-run steps:** `/reload-plugins` in each running Claude Code
  session, attested by a comment on this task: `Plugins reloaded: every
  running session reloaded on <date>.`
- **Acceptance:** every check passes and the attestation is present.

### Task 20: A real run triaged (validation)

Blocked by doc-review.

- **Intro:** confirms, on the first task run after the release (the
  documentation review), that items are tiered, recorded and tallied.
- **Preconditions:**
  - The doc-review task is closed, and its PR merged.
  - Task 19 is closed.
- **Procedure:**
  1. `vrg-non-review-item status --issue <doc-review ref> --json`: every
     non-review item on it has a tier in its machine record, each Tier B
     item carries its citation, and none is unsettled.
  2. The tally line posted on the issue before report-ready equals the one
     in its PR's notes, byte for byte. `vrg-non-review-item tally --issue
     <doc-review ref>` then prints a line. It may differ from the posted one
     only where the issue gained a merge-review closing comment or a
     `Human ruling:` line after the posted tally comment (a pr-repair
     re-review, a later ruling); the result names each such comment and
     the counts it changed. Any other difference is a failure.
  3. The same checks on any per-repo doc task the review spawned.
- **Acceptance:** steps 1–3 hold, and across the doc-review and the tasks
  it spawned at least one Tier A or Tier B item is recorded. If none is,
  the task stays open and the same checks run on each next task run, in
  any epic, after the release, until one records a Tier A or B item; the
  result names the runs checked. Any Tier A or B item that stopped the run
  is a failure.

### Bookends

- **Documentation review** (vergil-claude-plugin, `Plan task: doc-review`),
  blocked by Task 19. Confirm that the site docs in vergil-claude-plugin
  and vergil-tooling describe:
  - the tiers;
  - the settled heading and the machine records;
  - the driver ruling;
  - the one-reply gate;
  - the tally;
  - the design-source guard and `vrg-design-approval`.

  Spawn a per-repo doc task for any repo that still needs a change.
- **Retrospective** (.github, `Plan task: retrospective`), blocked by
  every other task. Its §0 carries the Triage table of Task 18 for this
  epic's own tasks.

## Evolution during execution

### 2026-11-30: `machine_record.py` split into a payload layer and a comment-record layer

**Authority:** the human's instruction in the `epic-implement` session of
2026-11-30, given before Task 2 (vergil-project/vergil-tooling#5575) was
dispatched, with no PR open for it. Carried by vergil-project/.github#1945.

**What changed.** Task 2's entry and the Global Constraints' "Machine
records" bullet, and nothing else:

- `lib/machine_record.py` has two layers in the one module. The payload
  layer knows nothing about comments: a registry of schemas keyed by
  `(kind, v)`, `validate_payload`, `encode_payload` (one-line canonical
  JSON) and `decode_payload`. The comment-record layer is built on it:
  `render_record`, `read_record` and `is_carrier`, as the plan already
  gave them. The record line, the escaping, the last-line rule and the
  carrier rules are unchanged.
- `machine_record.py` holds no kind-specific code. The module that owns a
  kind registers its schema and its carrier test: `non_review_items` for
  `non-review-items`. The registry refuses a duplicate `(kind, v)`.
- A record of a `(kind, v)` the registry does not know is an error that
  names the kind and the version, never a silent `None`.
- Task 2 adds payload-layer tests; its record-line tests stay as written.
- The machine-records page is the fleet-wide reference for machine
  records, with the payload layer and the comment-record envelope as
  separate sections, and this epic's kinds as the first registered ones.

**Why.** `machine_record.py` is to be the foundation of the follow-on epic
vergil-project/.github#1942, which moves the fleet's parsed-text state to
versioned JSON records (background in vergil-project/.github#1941). Those
records need the payload layer without the comment envelope, and kinds
owned by other modules.

**Effect on other tasks.** No new kind, and no change to any carrier,
schema or record line. Task 3's Files line naming `machine_record.py`
("the schema") and Task 7's "registered in `machine_record.SCHEMAS`" are
read under this entry: each registers its kind, with its carrier test,
from the module that owns it (`merge_review/record.py` for
`merge-review-counts`, `design_approval.py` for `design-source-approval`),
and changes nothing in `machine_record.py`. Their entries are otherwise
unchanged.

### 2026-11-30: citations are written in plain ASCII

**Authority:** the human's ruling `accept` on N0.7 of Task 2
(vergil-project/vergil-tooling#5575), the matching `Scope change` the human
posted there, and the human's instruction in the `epic-implement` session
of 2026-11-30 to record it here. Carried by vergil-project/.github#1948.

**What changed.** `vrg-non-review-item post` keeps its existing plain-text
rule (printable ASCII and newline only) for every text it handles, a
citation's `ref` and a recommendation's `direction` included. A spec or
plan citation is written `section 5.1`, never with the section sign, so
Task 2's test example `test_post_tier_b_records_citation` is read with
`ref: "section 5.1"`.

**Why.** The rule keeps look-alike and invisible characters out of the
text the ruling tools handle. Loosening it for citations is not worth
that.

**Effect on other tasks.** Task 16's rubric (its step 4, writing the item
files) tells the driver to write a spec or plan citation's `ref` in that
ASCII form, and any example citation in Tasks 15 to 18 is written the same
way. Their entries are otherwise unchanged.

### 2026-11-30: the run posts each Human ruling line

**Authority:** the human's Scope change on
vergil-project/vergil-claude-plugin#1608 (comment 7294896550), carried out
in vergil-project/vergil-claude-plugin#1620. This task is
vergil-project/.github#1969, filed on the human's ruling `file` on F3 in
the `epic-implement` session of 2026-11-30.

**What changed.** Task 18 Step 2's "The main session posts every
`Human ruling:` line from that answer" is replaced: the run posts each
`Human ruling:` line once it has carried the ruling out. The gate still
lists every run's pending Tier C items together and takes one answer. The
gate also keeps passing only a task's rulings with no trusted author's
ruling or `Recorded:` line yet, and the plan is frozen once published
(its docs PR merged).

**Why.** A `Human ruling:` line settles its item, so a line posted before
its fix is made would show the item settled before the fix exists, against
doctrine section 1.7's rule that a ruling line is recorded only once the
ruling is carried out.

**Effect on other tasks.** None beyond the shipped skill text. It adds no
stop and widens no scope.
