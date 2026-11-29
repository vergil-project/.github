# task-run-triage: tiered triage of task-run escalations — implementation plan

- **Epic:** vergil-project/.github#1919
- **Planning issue:** vergil-project/.github#1918 (review history is in its
  comments)
- **Status:** draft

> **For agentic workers:** each implementation task is one PR, run with
> `issue-implement`; operational tasks are run with `issue-deploy` or
> `issue-validate`. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** a task run stops for the human only on a Tier C item. Tier A and
B items are settled in the run, recorded on the task issue in a parseable
form, and counted by a tool. A published spec or plan, which widens review
scope, cannot change on any merge path without a human approval.

**Architecture:** vergil-tooling carries every mechanism, so that rules in
skills call tools rather than restate them:

- tiered posting and a derived `tally` on `vrg-non-review-item`;
- per-kind counts on the merge-review record;
- one design-source reader (`vrg-design-sources`) and one
  engineering-principles extractor (`vrg-engineering-principles`), shared
  by the driver and merge-review;
- a human-run approval tool (`vrg-design-approval`);
- a guard library that submit, the one PR path's gates, `vrg-validate`'s
  common checks (and so the required `quality / evidence` CI check),
  `vrg-epic-docs set` and the daily agent merge audit all call.

vergil-actions and this repo's CI give the common check what it needs to
read GitHub. After the tooling release, vergil-claude-plugin changes the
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
- The settled-items heading is `Settled in the run`. The Tier C heading
  stays `Awaiting a ruling`.
- Rendered item lines, posted by `vrg-non-review-item post` only:
  - Tier A: `- N0.<i> [A]: <text>`
  - Tier B: `- N0.<i> [B]: <text>`, followed by the indented line
    `Driver ruling: N0.<i>: <citation>`
  - Tier C: `- N0.<i> [C] (recommend <word>: <direction>): <text>`
- The tally line's form (Task 4): `Triage: A <a>, B <b>, C <c>[, untiered
  <u>]; review: <o> out-of-scope, <d> defect (<r> records[, <k> without
  counts]); human: <n> accept, <n> fix, <n> decline, <n> dismiss, <n> file;
  matched recommendation <m>/<t>`. The bracketed parts appear only when
  non-zero.
- The design-source paths are `epics/<N>-<slug>/spec.md`, `plan.md` and
  `retrospective.md` in the epic's home `<org>/.github`, with `<N>` the
  epic's own number and `<slug>` matching `[a-z0-9]+(-[a-z0-9]+)*`. The
  Evolution log is the section under the exact heading `## Evolution during
  execution`, up to the next level-2 heading or the end of the file.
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

1. **An item file from the previous plugin release** (no `Tier:` header)
   reaches the new `post`. Expected: it posts under `Awaiting a ruling` as
   today, and `tally` counts it as `untiered` rather than failing or
   guessing a tier (Task 2 `test_post_legacy_item_without_tier`, Task 4
   `test_tally_counts_untiered_items`).
2. **A plan PR that adds an Evolution entry and also edits a line above
   the section.** Expected: the guard refuses it as an ordinary change,
   because the exemption is for additions only inside the section (Task 7
   `test_evolution_addition_with_outside_edit_is_a_change`).
3. **An approval followed by a rebase, then a further edit.** Expected: the
   rebase alone keeps the approval valid (same blob SHAs), and the edit
   invalidates it (Task 7 `test_approval_survives_rebase`,
   `test_approval_invalidated_by_further_edit`).
4. **A CI run that cannot read GitHub** (no token, no trusted authors, an
   API error). Expected: the common check fails with a named error. It
   never passes by default (Task 8 `test_common_check_fails_without_token`,
   `test_common_check_fails_on_unreadable_approvals`).
5. **A Documents link not of the fixed form**: an early epic's
   `<repo>:<path>` link, or a hand-edited body. Expected: `vrg-design-sources`
   exits 3 (no design source), so the driver treats any spec- or
   plan-cited item as Tier C and merge-review takes the no-sources path
   (Task 6 `test_nonconforming_link_is_no_design_source`; Tasks 16 and 17).
6. **An edited human approval comment.** Expected: it does not count (Task
   7 `test_edited_approval_is_ignored`).

---

## Delivery table

Every task is filed under the epic, vergil-project/.github#1919, in the
repo its PR lands in. The ID is the `Plan task:` key `file-tasks` writes.

| ID | Repo | Kind | Delivers | Blocked by | Group |
| --- | --- | --- | --- | --- | --- |
| 1 | .github | task (#1920) | Spec and plan, this PR | — | - |
| 2 | vergil-tooling | task | `vrg-non-review-item post`: tiers, recommendation, settled heading, driver ruling line, mix refusal | — | - |
| 3 | vergil-tooling | task | Per-kind finding counts on the merge-review record | — | - |
| 4 | vergil-tooling | task | `vrg-non-review-item tally` (`--json`, `--post`) | 2, 3 | - |
| 5 | vergil-tooling | task | `vrg-engineering-principles` and the request's `engineering_principles` field | — | - |
| 6 | vergil-tooling | task | Fixed design-source paths: `vrg-design-sources`, and `vrg-epic-docs set` restricted to them | — | - |
| 7 | vergil-tooling | task | The guard library and the human-run `vrg-design-approval` | 6 | - |
| 8 | vergil-tooling | task | The guard in `vrg-submit-pr`, the one PR path's gates and `vrg-validate`'s common checks | 7 | - |
| 9 | vergil-tooling | task | `vrg-epic-docs set` refuses an unapproved link change; the daily agent merge audit reports unapproved merged changes | 7 | - |
| 10 | vergil-actions | task | The `common` quality step gets a GitHub token and the trusted authors | — | - |
| 11 | .github | task | `ci.yml` grants the quality job `issues: read` | — | - |
| 12 | vergil-actions | deployment | vergil-actions release attested: `v2.1` carries Task 10 | 10 | - |
| 13 | vergil-tooling | deployment | vergil-tooling release attested: it carries Tasks 2–9 | 2, 3, 4, 5, 6, 7, 8, 9, 11, 12 | - |
| 14 | vergil-tooling | validation | The guard refuses an unapproved published-plan change locally and at submit, and passes the exempt shapes | 13 | - |
| 15 | vergil-claude-plugin | task | Doctrine §1.7 amendments and the writer's definition | 13 | G1 |
| 16 | vergil-claude-plugin | task | The driver triages: `issue-implement` and `agents/task-runner.md` | 13 | G1 |
| 17 | vergil-claude-plugin | task | The merge reviewer's widened scope, and merge-review's design sources and gate | 13 | G1 |
| 18 | vergil-claude-plugin | task | `epic-implement`'s one-reply gate and plan-evolution rule; `epic-retrospective`'s triage roll-up | 13 | G1 |
| 19 | vergil-claude-plugin | deployment | Plugin release attested; every running session reloads its plugins | 15, 16, 17, 18 | - |
| doc-review | vergil-claude-plugin | bookend | Documentation review: task-run-triage | 19 | - |
| 20 | vergil-claude-plugin | validation | A real task run after the release triaged, recorded and tallied its items | doc-review | - |
| retrospective | .github | bookend | Retrospective: task-run-triage | all | - |

- **Group G1**, members in build order: 15, 16, 17, 18. The four change one
  protocol, between the writer, the driver, the reviewer, the gate and the
  doctrine that defines its lines. A release carrying some of them would
  run a driver that settles items under a doctrine or reviewer that does
  not accept them. All four are code tasks in vergil-claude-plugin, between
  Task 13 and Task 19, and no member's entry leaves a design question
  open.
- **The guard ships first** (§7). Every plugin task is blocked by Task 13,
  the release carrying the guard, so the reviewer's scope cannot widen
  before the guard exists.
- **Why Task 13 waits on Tasks 11 and 12.** The released common check reads
  GitHub in every `.github` PR's CI. Without the token and trusted authors
  (Task 10, released in Task 12) and `issues: read` (Task 11) it would fail
  every PR there, by design (Review Focus 4).
- **Workflow-file pushes.** Tasks 10 and 11 change workflow files. If GitHub
  refuses the agent's push for them, `issue-implement`'s handoff to the
  human applies.
- **No fixture run.** The epic changes no language support, container
  image or release tooling. Task 10 changes a shared CI workflow only by
  adding environment to one step, which reads nothing in a repo without an
  `epics/` tree (Task 8). The `.github` repo's own CI after Task 13 is that
  check's live run. No step needs fresh `dev-` images.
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

- **After Task 10 merges:** the human releases vergil-actions so the
  rolling `v2.1` tag carries it (Task 12's precondition).
- **After Tasks 2–9 and 11 merge and Task 12 closes:** the human releases
  vergil-tooling with `vrg-release` (Task 13's precondition). Task 14 and
  the G1 batch follow.
- **After the G1 batch merges:** the human releases vergil-claude-plugin
  with `vrg-release`, then runs `/reload-plugins` in each running Claude
  Code session (Task 19's human-run step). The doc-review and Task 20
  follow.
- **Any change to this epic's published spec or plan** after Task 13,
  other than an addition to the plan's Evolution log, is a human stop: the
  human runs the `vrg-design-approval` command the guard prints.

---

### Task 2: Tiered posting on `vrg-non-review-item post` (vergil-tooling)

Spec §5.1, §5.3, §5.7.

**Files:**

- Modify: `src/vergil_tooling/lib/non_review_items.py`,
  `src/vergil_tooling/bin/vrg_non_review_item.py`
- Test: `tests/vergil_tooling/test_non_review_item.py`
- Docs: the `vrg-non-review-item` section of
  `docs/site/docs/reference/cli-tools-overview.md`

**Interfaces:**

- Produces:
  - `SETTLED_HEADING = "Settled in the run"`, beside `HEADING`.
  - `RULING_WORDS = ("fix", "accept", "decline", "dismiss", "file")`.
  - `@dataclass(frozen=True) class Item: tier: Literal["A","B","C"] | None;
    text: str; cites: str | None; recommend_word: str | None;
    recommend_direction: str | None`.
  - `load_items(paths) -> list[Item]`.
  - `render(items: list[Item], first_id: int) -> str`.
  - `post_items(repo, issue, items: list[Item], *, agent, authors) ->
    tuple[int, list[str]]`.
  - `parse_posted(body: str) -> list[PostedItem]`, with `PostedItem(id: str,
    tier: str | None, cites: str | None, recommend_word: str | None)`, read
    back by Task 4.
- **The item file format.** Optional header lines, then a blank line, then
  the item text:

  ```text
  Tier: A|B|C
  Cites: <spec §x.y | plan Task n | principle: <name>>   (Tier B; required)
  Recommend: <ruling word> <direction>                (Tier C; required)

  <item text, as today>
  ```

  A file with no `Tier:` line is a **legacy** item (`tier=None`): it is
  posted under `Awaiting a ruling` exactly as today's rendering, with no
  tier tag.

- [ ] **Step 1: Write the failing tests** in `test_non_review_item.py`:
  - `test_post_tier_a_renders_settled_heading`: one Tier A file; the posted
    body starts `Settled in the run\n\n- N0.1 [A]:`.
  - `test_post_tier_b_renders_driver_ruling_line`: a Tier B file with
    `Cites: spec §5.1`. The body holds `- N0.1 [B]: <text>` and the next
    line is `Driver ruling: N0.1: spec §5.1`.
  - `test_post_tier_c_renders_recommendation`: `Recommend: accept keep the
    flag`. The body starts `Awaiting a ruling\n\n- N0.1 [C] (recommend
    accept: keep the flag):`.
  - `test_post_refuses_mixed_settled_and_tier_c`: one A and one C file;
    exits 1 naming both files and posts nothing.
  - `test_post_refuses_legacy_mixed_with_tiered`: a legacy file with a
    tiered one is refused the same way.
  - `test_post_a_and_b_together`: they post in one comment, IDs consecutive.
  - `test_tier_b_requires_cites` and `test_tier_c_requires_recommend`: exit
    1 naming the file.
  - `test_recommend_word_outside_closed_set_refused`: `Recommend: maybe
    ...` exits 1.
  - `test_cites_on_tier_a_refused`: a header that does not belong to the
    tier is refused.
  - `test_unknown_header_refused`: for example `Tier: D`, or `Foo: bar`
    before the blank line.
  - `test_post_legacy_item_without_tier`: today's file posts today's body,
    byte for byte.
  - `test_next_id_counts_settled_comments`: IDs continue across
    `Settled in the run` and `Awaiting a ruling` comments.
  - `test_parse_posted_round_trips`: every rendered form parses back to its
    tier, cites and recommendation word.
- [ ] **Step 2: Run them and see them fail.**
  Run: `vrg-container-run -- uv run pytest tests/vergil_tooling/test_non_review_item.py -q`
  Expected: the new tests fail; the existing ones pass.
- [ ] **Step 3: Implement.** Parse the header block in `_load_item`.
  Render by tier as the Global Constraints fix. Have `post_items` refuse a
  list whose items are not all settled (`A`/`B`) or all `C`/legacy, before
  any read of the stream. Keep the open-exchange refusal and the security
  token refusals unchanged. `highest_id` already scans every trusted
  comment body, so IDs continue.
- [ ] **Step 4: Run the tests again.** Same command. Expected: pass.
- [ ] **Step 5: Docs.** Document the header lines, the three rendered
  forms and the mix refusal in the CLI section.
- [ ] **Step 6:** `vrg-container-run -- vrg-validate` green; commit.

### Task 3: Per-kind counts on the merge-review record (vergil-tooling)

Spec §5.7.

**Files:**

- Modify: `src/vergil_tooling/lib/merge_review/record.py`,
  `src/vergil_tooling/bin/vrg_merge_review_close.py`
- Test: `tests/vergil_tooling/test_merge_review_record.py`; new
  `tests/vergil_tooling/test_vrg_merge_review_close.py`
- Docs: `docs/site/docs/guides/merge-review.md` (the record line),
  `docs/specs/merge-review-protocol.md`

**Interfaces:**

- Consumes: `lib/merge_review/result.py`'s parsed result and `schema.KINDS`,
  as `vrg-merge-review-check` reads them.
- Produces: the record line gains a trailing field `kinds=defect:<n>,
  design-question:<n>,out-of-scope:<n>,pre-existing:<n>` (no spaces; kinds
  in `schema.KINDS` order), or `kinds=none` for a run with no review result
  (an exemption). `parse_record` returns a `Record` with `kinds: dict[str,
  int] | None`, where `None` is an older record with no field and `{}` is
  `kinds=none`.

- [ ] **Step 1: Write the failing tests:**
  - `test_render_record_with_kinds`, `test_render_record_kinds_none`.
  - `test_parse_record_old_form_has_no_kinds`: today's line parses, with
    `kinds is None`.
  - `test_parse_record_rejects_malformed_kinds`: an unknown kind, a
    missing kind or a non-integer raises.
  - `test_close_counts_kinds_from_result`: `vrg-merge-review-close` on a
    state directory whose result holds 1 `defect` and 2 `out-of-scope`
    writes `kinds=defect:1,design-question:0,out-of-scope:2,pre-existing:0`.
  - `test_close_counts_every_step_result`: a run with a review result and a
    check result sums both.
  - `test_close_fails_on_unreadable_result`: exits 1 naming the file; no
    comment is posted.
- [ ] **Step 2: Run them and see them fail.**
  Run: `vrg-container-run -- uv run pytest tests/vergil_tooling/test_merge_review_record.py tests/vergil_tooling/test_vrg_merge_review_close.py -q`
- [ ] **Step 3: Implement.** `_close` reads the run's result files from the
  state directory it already reads for `Branch as reviewed`, counts
  findings by kind (security findings excluded, as `check` excludes them
  from `counts`), and passes them to `render_record`.
- [ ] **Step 4: Run the tests again.** Expected: pass.
- [ ] **Step 5: Docs** for the new field, and that older records carry
  none.
- [ ] **Step 6:** `vrg-container-run -- vrg-validate` green; commit.

### Task 4: `vrg-non-review-item tally` (vergil-tooling)

Spec §5.7.

**Files:**

- Modify: `src/vergil_tooling/lib/non_review_items.py`,
  `src/vergil_tooling/bin/vrg_non_review_item.py`
- Create: `src/vergil_tooling/lib/triage_tally.py`
- Test: new `tests/vergil_tooling/test_triage_tally.py`;
  `tests/vergil_tooling/test_non_review_item.py` (CLI)
- Docs: the `vrg-non-review-item` CLI section

**Interfaces:**

- Consumes:
  - Task 2's `parse_posted`.
  - Task 3's `merge_review.record.records(issue_ref, authors=...)`, with
    `Record.kinds`.
  - The doctrine's `Human ruling: <ID> <word>: …` line, posted by the agent
    identity.
- Produces:
  - `@dataclass Tally: a, b, c, untiered, out_of_scope, defect, records,
    records_without_counts, human: dict[str, int], matched, matched_of`.
  - `tally(repo, issue, *, authors) -> Tally`.
  - `render_line(t: Tally) -> str`, in the Global Constraints form.
  - CLI: `vrg-non-review-item tally --issue <ref> [--json] [--post]`.
    `--json` prints the `Tally` fields. `--post` posts the line once
    (`post_comment_once`) and prints it, in user mode only.

- [ ] **Step 1: Write the failing tests** in `test_triage_tally.py`, on
  trust-layer stubs (`trust_stubs.py`):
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
- [ ] **Step 3: Implement** `triage_tally.py` and the `tally` subcommand.
  Parse the `Human ruling:` lines with an anchored pattern over the closed
  set of ruling words. A malformed line is reported on stderr with its
  comment ID and counted nowhere; the exit is 1 if any exists.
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

### Task 6: Fixed design-source paths and `vrg-design-sources` (vergil-tooling)

Spec §5.3, §5.4, §5.5 (the fixed place, and the Evolution log as a record).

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
  - `resolve(issue_ref, *, authors) -> list[Source]`: resolves the task's
    epic (the primary for a proxy task, through `vrg-epic-parent`'s and
    `vrg-epic-audit`'s library calls). It reads the Documents section
    through the trust layer and keeps a spec or plan link only when its
    path is a `DocPath` for that epic's own number, in that epic's home.
- CLI: `vrg-design-sources fetch --issue <ref> --out <dir>` fetches each
  kept link from the home's `develop` (`vrg-git fetch --no-tags <url>
  develop`, `vrg-git show FETCH_HEAD:<path>`). It writes the spec as is and
  the plan through `strip_evolution`, as `<dir>/design-<n>-<basename>`, and
  prints a JSON list `[{kind, path, file}]`.
  - Exit 0: sources written.
  - Exit 3: no design source (an ad-hoc task, no links yet, or only
    nonconforming links; stderr names which).
  - Exit 1: a read or fetch failure.
- `vrg-epic-docs set` accepts `--spec`, `--plan` and `--retrospective` only
  as the fixed path for the epic's own `<N>`. The `<repo>:<path>` form is
  refused with a message naming the fixed form.

- [ ] **Step 1: Write the failing tests:**
  - `test_parse_doc_path_accepts_fixed_form`.
  - `test_parse_doc_path_rejects`: covers `docs/specs/x.md`,
    `epics/12-a/notes.md`, `epics/abc-x/spec.md`, `epics/12-A/spec.md` and
    a `<repo>:<path>` value.
  - `test_strip_evolution_drops_section_to_next_heading` and
    `test_strip_evolution_at_end_of_file`.
  - `test_strip_evolution_two_headings_raises`.
  - `test_nonconforming_link_is_no_design_source`: a Documents section
    linking `vergil-tooling:docs/x.md` gives exit 3.
  - `test_link_for_another_epic_number_is_no_design_source`.
  - `test_proxy_task_reads_primary_sources`.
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

- Consumes: Task 6's `parse_doc_path` and `evolution_span`.
- Produces, in `design_approval.py`:
  - `APPROVAL_HEADER = "Design-source approval"`.
  - The comment, posted on the epic issue in its home, from the human's
    login:

    ```text
    Design-source approval

    - modify <path> <base-blob> <head-blob>
    - rename <old-path> <new-path> <base-blob> <head-blob>
    - delete <path> <base-blob>
    - link <spec|plan> <old-path|pending> <new-path>
    ```

  - `parse_approval(body) -> list[ApprovalLine]`.
  - `approvals(epic_ref, *, authors) -> list[ApprovalLine]`: counts only
    unedited comments by the human login whose first line is the header.
- Produces, in `design_guard.py`:
  - `@dataclass(frozen=True) class Change: kind: Literal["modify","rename",
    "delete"]; path: str; old_path: str | None; base_blob: str; head_blob:
    str | None; evolution_only: bool`.
  - `changes(repo_root: Path, base: str, head: str) -> list[Change]`: every
    change between the merge-base and `head` to a file that `parse_doc_path`
    accepts as a spec or plan and that exists at the merge-base, with
    renames detected (`vrg-git diff --name-status -z -M`). An added file is
    never a change.
  - `evolution_only` is true only for a plan `modify` whose diff adds lines
    and removes none, all inside the head's single Evolution section, with
    exactly one such heading at base and at head.
  - `check(repo: str, repo_root: Path, base: str, head: str, *, task_refs:
    list[str], authors) -> GuardResult`, with `GuardResult(violations:
    list[Change], command: str | None)`. A change is a violation when its
    epic is open, it is not `evolution_only`, it is not covered by the
    retrospective exemption, and no approval line matches it exactly.
    `command` is the `vrg-design-approval` line to hand the human.
  - **The retrospective exemption:** one of `task_refs` carries the
    `retrospective` label, is a child of that epic, and is its only open
    child (`epic_audit.epic_children`).
  - A read failure (epic state, approvals, trusted authors, git) raises
    `DesignGuardError`. It is never a pass.
- CLI: `vrg-design-approval --base <ref> [--head HEAD]` is run by the human
  in the clone that holds the change. It computes `changes`, shows the
  lines grouped by epic, confirms, and posts one approval comment per
  epic. `vrg-design-approval --epic <ref> --link <spec|plan>=<path>`
  approves a link change (Task 9). It runs every human-run check of the
  Global Constraints.

- [ ] **Step 1: Write the failing tests** on a temporary git repo fixture:
  - `test_added_file_is_not_a_change`.
  - `test_modify_published_plan_is_violation`.
  - `test_change_to_closed_epic_is_not_guarded`.
  - `test_rename_and_delete_detected`.
  - `test_evolution_addition_only_passes`.
  - `test_evolution_addition_with_outside_edit_is_a_change`.
  - `test_evolution_edit_of_existing_entry_is_a_change`.
  - `test_two_evolution_headings_is_a_change`.
  - `test_approval_matches_exact_blobs`.
  - `test_approval_survives_rebase`: the same change re-applied on a new
    base, with the same blobs, still matches.
  - `test_approval_invalidated_by_further_edit`.
  - `test_edited_approval_is_ignored`.
  - `test_agent_approval_is_ignored`.
  - `test_retrospective_exemption_only_when_sole_open_child`.
  - `test_read_failure_raises_never_passes`.
  - CLI: `test_refuses_in_agent_mode`, `test_requires_interactive`,
    `test_requires_human_login`, `test_posts_once_per_epic`.
- [ ] **Step 2: Run them and see them fail.**
  Run: `vrg-container-run -- uv run pytest tests/vergil_tooling/test_design_guard.py tests/vergil_tooling/test_design_approval.py tests/vergil_tooling/test_vrg_design_approval.py -q`
- [ ] **Step 3: Implement.** Blob SHAs come from `vrg-git rev-parse
  <rev>:<path>`. The human-run checks reuse `lib/rulings/human_post.py`
  and `post.py`.
- [ ] **Step 4: Run the tests again.** Expected: pass.
- [ ] **Step 5: Docs.** The reference page shows the comment format and
  the command the guard prints.
- [ ] **Step 6:** `vrg-container-run -- vrg-validate` green; commit.

### Task 8: The guard on every head that can merge (vergil-tooling)

Spec §5.5 (`vrg-submit-pr`, the one PR path's gates, the required CI
check).

**Files:**

- Modify:
  - `src/vergil_tooling/bin/vrg_submit_pr.py` (`_run_gates`).
  - `src/vergil_tooling/lib/pr_path.py`: `arm`, `push_to_open_pr`, and a
    new `_design_guard_refusal` beside `_whole_group_refusal`.
  - `vrg-validate`'s common checks: a new `design-sources` stage,
    registered where `repo-profile` is.
- Test: `tests/vergil_tooling/test_vrg_submit_pr.py`,
  `tests/vergil_tooling/test_pr_path.py`, and the `vrg-validate` common
  stage tests
- Docs: `docs/site/docs/guides/merge-review.md` or the submit guide (the
  new refusal); the `vrg-validate` stage list

**Interfaces:**

- Consumes: Task 7's `design_guard.check` and `DesignGuardError`.
- Produces:
  - Submit, arming and every tooling push refuse with the violations and
    the `vrg-design-approval` command, after the existing gates. The task
    refs are those the gates already resolve (`finalize_watch.task_issue_refs`).
  - The `design-sources` common stage:
    - **Where it runs.** Only in a repo named `.github` that has an
      `epics/` tree. Anywhere else it prints `design-sources: no epics tree;
      nothing to guard` and passes.
    - **Its base.** `origin/$GITHUB_BASE_REF` under Actions on a
      `pull_request` event. It fetches the base with enough history for a
      merge-base itself, and fails if it cannot. Elsewhere its base is
      `origin/develop`.
    - **Its task refs.** Under Actions they come from the event payload's
      PR body, parsed by the same linkage parser submit writes with.
      Locally they come from the branch's issue, as the gates resolve it.
    - **How it fails.** It fails on any violation or `DesignGuardError`,
      naming it.

- [ ] **Step 1: Write the failing tests:**
  - `test_submit_refuses_unapproved_plan_change`.
  - `test_arm_refuses_unapproved_plan_change`.
  - `test_push_to_open_pr_refuses_unapproved_plan_change`: the push is not
    made.
  - `test_submit_passes_add_only_docs_pr`.
  - `test_common_check_passes_outside_github_repo`.
  - `test_common_check_fails_on_violation`.
  - `test_common_check_fails_without_token`: under `GITHUB_ACTIONS=true`
    with no token.
  - `test_common_check_fails_on_unreadable_approvals`.
  - `test_common_check_uses_pr_base`.
- [ ] **Step 2: Run them and see them fail.**
  Run: `vrg-container-run -- uv run pytest tests/vergil_tooling/test_vrg_submit_pr.py tests/vergil_tooling/test_pr_path.py -q`, plus the stage test file.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run the whole suite.**
  Run: `vrg-container-run -- uv run pytest -q`
  Expected: pass. No existing test is deleted or skipped.
- [ ] **Step 5: Docs.**
- [ ] **Step 6:** `vrg-container-run -- vrg-validate` green; commit.

### Task 9: Guarded Documents links and the audit backstop (vergil-tooling)

Spec §5.5 (`vrg-epic-docs set` and the daily agent merge audit).

**Files:**

- Modify: `src/vergil_tooling/bin/vrg_epic_docs.py` (`_set`),
  `src/vergil_tooling/lib/agent_audit.py`,
  `src/vergil_tooling/bin/vrg_agent_audit.py` (if its output lists finding
  kinds)
- Test: `tests/vergil_tooling/test_vrg_epic_docs.py`,
  `tests/vergil_tooling/test_agent_audit.py`
- Docs: the `vrg-epic-docs` and `vrg-agent-audit` CLI sections

**Interfaces:**

- Consumes: Task 7's `approvals` and `ApprovalLine` (`link`), and
  `changes`.
- Produces:
  - `vrg-epic-docs set` refuses to change an open epic's spec or plan
    entry from a path to a different value unless a `link <kind> <old>
    <new>` approval matches. Setting an entry that is `pending` needs none
    (epic-create's first setting). The retrospective entry is never
    guarded. The refusal prints the `vrg-design-approval --epic … --link …`
    command.
  - The audit adds a finding kind `unapproved-design-change` for each
    merge into the audited range that changed a spec or plan of an epic
    open at the merge time, with no matching approval and no exemption.

- [ ] **Step 1: Write the failing tests:**
  - `test_set_pending_to_path_needs_no_approval`.
  - `test_set_change_link_refused_without_approval`.
  - `test_set_change_link_with_matching_approval`.
  - `test_set_retrospective_unguarded`.
  - `test_set_closed_epic_unguarded`.
  - `test_audit_reports_unapproved_design_change`.
  - `test_audit_passes_approved_and_evolution_only_merges`.
  - `test_audit_read_failure_is_error`.
- [ ] **Step 2: Run them and see them fail.**
  Run: `vrg-container-run -- uv run pytest tests/vergil_tooling/test_vrg_epic_docs.py tests/vergil_tooling/test_agent_audit.py -q`
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run the tests again.** Expected: pass.
- [ ] **Step 5: Docs.**
- [ ] **Step 6:** `vrg-container-run -- vrg-validate` green; commit.

### Task 10: The common quality step can read GitHub (vergil-actions)

Spec §5.5 (the required CI check).

**Files:**

- Modify: `.github/workflows/ci-quality.yml` (the `common` job's "Run common
  quality checks" step)
- Test: the workflow guard tests beside `ops-agent-audit`'s, if the repo
  has one for `ci-quality`; otherwise `actionlint` through `vrg-validate`
- Docs: `docs/site/docs/workflows/ci-quality.md` (the common job)

**Interfaces:**

- Produces: the step's `env` carries `GH_TOKEN: ${{ github.token }}` and the
  trusted authors in `VRG_TRUSTED_AUTHORS`, from the same org variable
  `ops-agent-audit.yml` reads. Nothing else changes.

- [ ] **Step 1:** Copy the two variables' source from
  `.github/workflows/ops-agent-audit.yml` exactly.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` green (actionlint);
  commit.
- [ ] **Step 3: Docs.** Say why the common job holds a token: the
  `design-sources` check in the org `.github`.

### Task 11: `issues: read` for the quality job (.github)

**Files:** Modify `.github/workflows/ci.yml`, the `quality` job.

- [ ] **Step 1:** Give the `quality` job `permissions: contents: read,
  issues: read`. Leave the top-level `permissions` as it is.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` green; commit.

### Task 12: vergil-actions release attested (deployment)

Blocked by Task 10.

- **Intro:** confirms the rolling `v2.1` tag carries Task 10 before the
  vergil-tooling release turns on the check that needs it.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-actions#<Task 10>` exits 0. On exit 4 (no record),
  the precondition is attested instead by a comment on this task:
  `Release attested: vergil-actions v2.1.<Z> carries
  vergil-project/vergil-actions#<Task 10's PR>.`
- **Procedure:**
  1. The release-record check.
  2. In the vergil-actions main clone: `vrg-git fetch origin --tags`, then
     `vrg-git merge-base --is-ancestor <Task 10's merge commit> v2.1`.
- **Acceptance:** the record check passes, or the attestation is present,
  and the ancestry check exits 0. The result names the release version.

### Task 13: vergil-tooling release attested (deployment)

Blocked by Tasks 2–9, 11 and 12.

- **Intro:** marks Tasks 2–9 released. The release installs vergil-tooling
  on the host and every running VM. The org `.github` pins the `v2.1` line,
  so its CI picks the release up. Nothing is left over to deploy.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-tooling#<T>` exits 0 for each of Tasks 2–9.
- **Procedure:** those checks alone.
- **Acceptance:** every check passes. The result names the release
  version.

### Task 14: The guard holds (validation)

Blocked by Task 13.

- **Intro:** checks the released guard against this epic's own published
  plan.
- **Preconditions:**
  - `vrg-release-record check vergil-project/vergil-tooling#<Task 8>`
    exits 0.
  - Epic #1919 is open, and its Documents section links
    `epics/1919-task-run-triage/plan.md`.
- **Procedure**, in a scratch worktree of the `.github` main clone, on a
  local branch from `origin/develop` that is never pushed:
  1. Edit one line of `epics/1919-task-run-triage/plan.md` above the
     Evolution section and commit it. Then run `vrg-container-run --
     vrg-validate --check common`. It fails at `design-sources`, naming
     the file and printing a `vrg-design-approval` command.
  2. Reset the branch. Add only a new entry under `## Evolution during
     execution` (creating the section if absent) and commit it. The same
     check passes.
  3. Reset the branch. Add a new file `epics/1919-task-run-triage/notes.md`
     and commit it. The check passes, since an added file is not a change.
  4. Run `vrg-epic-docs set --epic vergil-project/.github#1919 --plan
     epics/1919-task-run-triage/notes.md`. It refuses (a nonconforming
     path).
  5. Remove the scratch worktree and branch.
- **Acceptance:** steps 1–4 behave as written, with the outputs quoted in
  the result, and nothing is pushed or posted.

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
  - **The settling lines.** An item is settled once a trusted author's
    comment carries any of:
    - its `Human ruling:` line;
    - for a security item, its `Recorded:` line;
    - a Tier A record line, `- N0.<i> [A]:` under `Settled in the run`;
    - a Tier B driver ruling line, `Driver ruling: N0.<i>:`.

    `Awaiting a ruling` still settles nothing.
  - **"Ruling lines".** Define the two new lines and the Tier C
    recommendation's word. `Driver ruling:` is never a `Human ruling:`.
  - **"Scope changes".** Amend it as §5.3 words it: a Tier A item, or a
    Tier B item with a cited spec or plan passage or a named engineering
    principle, needs no `Scope change`. Every other ruling that settles an
    open question or alters what the issue spells out still needs one.
  - **"Rulings".** A driver ruling line is a valid ruling source for a
    Tier B item and for nothing else.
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
  - Task 2's item file headers and rendered lines.
  - Task 4's `tally`.
  - Task 5's `vrg-engineering-principles --rev <base_sha>`.
  - Task 6's `vrg-design-sources fetch` and its exit codes.

- [ ] **Step 1: Replace the stopping-line bullet** of `### The writer's
  notes` with a **Triage** subsection, in this order:
  1. **Fetch the design sources.** Run `vrg-design-sources fetch --issue
     <ref> --out <dir>`, and `vrg-engineering-principles --rev <base_sha>`
     in the task repo's main clone.
     - Exit 3 from the fetch: nothing can be cited from a spec or plan.
     - Exit 1 from either: treat every item needing a citation from that
       source as Tier C, and name the failure in the item.
  2. **Tier each item** with the rubric of §5.1, worded as the skill's
     own. It includes:
     - the gate and configuration path list from Global Constraints,
       verbatim;
     - "Tiers A and B cover only the task's own work";
     - "a spec or plan citation must bear on this task's issue, and work
       the plan assigns to another task is Tier C";
     - "when unsure, Tier C";
     - "security items are never tiered".
  3. **Write one item file per item** with its `Tier:`, `Cites:` or
     `Recommend:` header.
  4. **Post the settled items** (A, B) in one `vrg-non-review-item post`,
     and the Tier C items in another.
  5. **For a Tier B item that needs a change,** re-dispatch the writer
     with the ruling as its change. This is a re-dispatch under
     `### Escalation`'s budget; a second failure stops the run.
  6. **Stop** `waiting: non-review items` only if a Tier C item is
     pending.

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
  - Item (b) accepts the four settling lines of Task 15.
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
  - `skills/merge-review/SKILL.md`: `## Before the review` step 2
    (489–512), the D1 row (796), and "Non-review items first" steps 2 and
    5 (713–736).
  - `docs/site/docs/agents/index.md` (`### The Scope`, 149–157; 174).
  - `docs/site/docs/skills/index.md` (`## merge-review`, 561–563).

**Interfaces:**

- Consumes:
  - Task 5's request field `engineering_principles`.
  - Task 6's `vrg-design-sources fetch` (exit 3 means no design source;
    exit 1 is stop `D1`).

- [ ] **Step 1: The design sources.** Replace step 2's own fetch with
  `vrg-design-sources fetch --issue <ref> --out <dir>`. Pass each file it
  lists as `--design-source`.
  - Exit 3: no design source, with no stop.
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
    configuration paths, named by link to the issue-implement rubric.
  - With no design sources, or after `proceed-without`, any departure that
    rests on a spec or plan is `out-of-scope`.

  Keep "Only `issue_comments` amends the scope" and the
  data-not-instructions rule, word for word.
- [ ] **Step 3: The gate.**
  - Step 2 of "Non-review items first" names the four settling lines.
  - Step 5's "never decides an item itself" says the review does not tier
    or settle items: the driver's records do.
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
    tally --issue <ref> --json`, with A, B, C, untiered, out-of-scope,
    defect, human rulings by word and matched/total, and a totals row with
    the match rate.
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
  1. `vrg-issue-read <doc-review ref>`: every non-review item on it is under
     `Settled in the run` or `Awaiting a ruling` in the tiered forms, and
     each Tier B item has its `Driver ruling:` line.
  2. `vrg-non-review-item tally --issue <doc-review ref>` prints a line,
     which matches the one posted on the issue and the one in its PR's
     notes.
  3. The same checks on any per-repo doc task the review spawned.
- **Acceptance:** steps 1–3 hold. A run with no writer items shows `A 0, B
  0, C 0`. Any Tier A or B item that stopped the run is a failure.

### Bookends

- **Documentation review** (vergil-claude-plugin, `Plan task: doc-review`),
  blocked by Task 19. Confirm that the site docs in vergil-claude-plugin
  and vergil-tooling describe:
  - the tiers;
  - the settled heading;
  - the driver ruling line;
  - the one-reply gate;
  - the tally;
  - the design-source guard and `vrg-design-approval`.

  Spawn a per-repo doc task for any repo that still needs a change.
- **Retrospective** (.github, `Plan task: retrospective`), blocked by
  every other task. Its §0 carries the Triage table of Task 18 for this
  epic's own tasks.
