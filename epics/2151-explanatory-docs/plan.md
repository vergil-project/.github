# explanatory-docs: documentation that explains Vergil — implementation plan

- **Epic:** vergil-project/.github#2151
- **Planning issue:** vergil-project/.github#2130 (review history is in its
  comments)
- **Status:** draft

> **For agentic workers:** each code or docs task is one PR, run with
> `issue-implement`; each deployment task is run with `issue-deploy`.
> Tasks 10, 11 and 14 are **interactive**: the owner runs each with
> `/vergil:issue-implement <ref>` in a main session (§5.4). Steps use
> checkbox (`- [ ]`) syntax for tracking.

**Goal:** a documentation standard, a `docs` skill (`story`, `audit`,
`cold-read`) with a cold-reader agent that has no tools, and one proving pass that
rewrites the `vergil-project` front door from a story record and measures
it with the new checks before and after.

**Architecture:** `vergil-tooling` gets the standard page, which fixes the
story record's format, and `vrg-docs-package`, the deterministic packager
`cold-read` uses (Tasks 3–5). The plugin gets the cold-reader agent and the
skill's three modes (Tasks 6–8). The proving pass then runs the skill:
story interview, baseline, rewrites, final cold read (Tasks 9–13). Each
pass step that needs the owner is a reset point.

**Tech Stack:** Python 3 and pytest (`vergil-tooling`); markdown skills and
agents (`vergil-claude-plugin`); MkDocs Material (the `docs` hub and the
tooling site).

**Spec:** [`spec.md`](spec.md) in this directory. Section references (§5.2)
are to it.

## Global Constraints

- **The story record** is `story/<org>.md` at the root of the org's `docs`
  repo, outside `docs/site/` (§5.3). It is public.
- **The record's page list** is machine-read, so its format is fixed here
  and stated on the standard page (Task 3):
  - the section heading is exactly `## Front-door pages`;
  - the first table under it has exactly the header row
    `| Repository | Path | Ref | URL |`;
  - `Repository` is `owner/repo`, bare or in backticks; `Path` is a path
    within it, bare or in backticks, naming one file; `Ref` is a branch
    name, the one that repository's published copy of the page is built
    from (`develop` for the `docs` hub, which publishes on every push;
    `main` for a versioned site such as `vergil-tooling`'s, whose
    published `latest` is the release); `URL` is the published page, for
    human readers, and is never fetched.
- **No page is fetched from the web** (§5.2). `cold-read` packages each
  listed page verbatim from the local clone `<projects_dir>/<owner>/<repo>`,
  after `git fetch origin`, from `origin/<Ref>`. `projects_dir` is the
  configured projects directory, `load_shared_paths().projects_dir` in
  `vergil-tooling`, never a path built from `~`, since inside a VM `~` is
  the guest's home. An unset `projects_dir`, a missing clone, a failed
  fetch, a missing path or an empty file fails the whole run; nothing is
  skipped.
- **The record is read the same way** (§5.3). `audit` and `cold-read` read
  `story/<org>.md` from `<projects_dir>/<org>/docs` at `origin/develop`
  after a fetch (`vrg-docs-package --org <org>`), never from a session's
  working directory or a clone's working tree, so a task run from any
  worktree reads the record as published. Only `story` mode, which has just
  written the record in its worktree, checks a local copy (`--check
  <record path>`).
- **The cold reader has no tools** (§5.2): its definition gives it an empty
  tools list, never a rule in its prompt. That is the whole guard; there is
  no separate isolation proof. If the harness does not treat an empty list
  as no tools, Task 6 stops for the owner rather than using a denylist.
  Claude Code still loads some background into every subagent (the user's
  global instructions, and the session's working directory's project
  instructions and git status), and a subagent runs in the session's
  working directory: nothing moves it elsewhere. So every report records
  the working directory the reader ran in, and says the reader may carry
  that background about Vergil. The cold read is a rough check that
  informs the owner's reading, not a sealed experiment.
- **The cold reader runs on `sonnet`,** pinned in its definition and
  recorded in `models.md`, so the baseline and every final read use the
  same reader.
- **The record changes first and the surfaces follow** (§5.3). A task that
  adds, moves or deletes a front-door page updates the record's page list
  in the same PR, and runs `vrg-docs-package --check` on it. The record is
  in `docs`, so only a `docs` task can do that: a task in any other repo
  (a suspect rewrite included) rewrites or retitles a listed page but never
  moves or deletes it.
- **Interactive tasks** (§5.4). Tasks 10, 11 and 14 need the owner
  throughout, and a task runner cannot hold a conversation. `file-tasks`
  writes the interactive statement (below) as the first lines of each of
  the three bodies, before any other text, its `Plan task:` key included.
  `epic-implement` has no stop keyed to an interactive code task (its
  owner-present stop covers only `Mode: live-change` operational tasks), so
  it may dispatch one to a `vergil:task-runner`; the runner reads the
  statement, stops without changing anything, and `epic-implement` reports
  the stop. The owner then runs the task with `/vergil:issue-implement
  <ref>` in a main session. A repeat read round (Task 14, Step 4) opens
  with the same statement.
- **Three cold-read runs** per measurement, the owner's own reading
  recorded first, without sight of any reader's answers (§5.4). The owner's
  reading decides whether a question is missed. Every comparison is
  labelled a rough check of a few runs, not a calibration.
- **The front-door questions** (§5.1): what it is, why it exists, how it
  works, what it has produced, where it is going, and what it is not.
  Every report scores each one as `match`, `partial` or `miss`.
- **Anti-goals** (§3.3) bind every page the proving pass writes: no product
  framing, no install path or quick start, no marketing voice, one story
  on every surface. Install-mechanism pages stay, and a front-door link to
  them presents them as the fleet's internal machinery.
- **The hub's navigation stays at seven top-level entries** (§5.5):
  Explanation is added and Getting started is replaced by Start here in the
  same change, and the home page links to both.
- **Voice-to-text is paraphrased, never quoted,** into the record and every
  page (§5.2).
- **Suspected stale pages are suspects, not verdicts** (§5.4). Each is
  checked against the code and the record, and the owner decides: rewrite
  in this epic, leave, or exclude. Nothing is rewritten on assumption.
- **No generated release files.** `CHANGELOG.md` and `releases/` are
  written by `vrg-release`; no PR edits them.

### The interactive statement (Tasks 10, 11 and 14)

Word for word the statement of epic vergil-project/.github#2157's
interactive tasks, so a later `epic-implement` stop keyed to it covers both:

```markdown
**Interactive task.** This task is run interactively with the human, by
`/vergil:issue-implement` in a main session. It is never run by a
`vergil:task-runner` or any other unattended agent. An agent that receives
it with no human present stops at once, changes nothing, and hands it back
to the human.
```

## Review Focus

The inputs the spec implies that no task's main tests exercise, most likely
to bite first. Each is pinned in the task that owns it.

1. **A record whose page table almost matches.** A missing column, an extra
   column, a second table or a blank cell must make `vrg-docs-package` exit
   non-zero naming the row, never package a partial list. Pinned in Task 4
   (`test_package_refuses_malformed_table`,
   `test_package_refuses_blank_cell`).
2. **A clone behind its remote.** The page must come from `origin/<Ref>`
   after a fetch, never from the working tree or a stale local branch.
   Pinned in Task 4 (`test_package_reads_fetched_ref_not_worktree`).
3. **An org with no `docs` repo, or no configured projects directory.**
   `story`, `audit` and `cold-read` refuse it, naming the missing repo or
   setting. Pinned in Task 4 (`test_package_refuses_missing_clone`,
   `test_package_refuses_unset_projects_dir`) and Task 7 (the mode's
   precondition).
4. **The page table in a voice-paraphrased record.** The interview writes
   prose freely, but the table is written in the fixed format. Pinned in
   Task 7: the mode runs `vrg-docs-package --check` on the record before it
   hands the file back.

---

## Delivery

Every task is filed under the epic, vergil-project/.github#2151, in the
repo its PR lands in. The plan task ID is the `Plan task:` key `file-tasks`
writes.

| Task | Repo | Kind | What | Group | Blocked by |
|---|---|---|---|---|---|
| 1 | `vergil-project/.github` | task | Spec and plan (vergil-project/.github#2152) | - | - |
| 2 | `vergil-project/.github` | task | Read the six Diátaxis skill candidates and record what each does well | - | 1 |
| 3 | `vergil-project/vergil-tooling` | task | The documentation standard page | - | 2 |
| 4 | `vergil-project/vergil-tooling` | task | `vrg-docs-package`: package a record's front-door pages from local clones | - | 3 |
| 5 | `vergil-project/vergil-tooling` | deployment | Release vergil-tooling (standard and packager) | - | 3, 4 |
| 6 | `vergil-project/vergil-claude-plugin` | task | The cold-reader agent, with no tools | - | - |
| 7 | `vergil-project/vergil-claude-plugin` | task | The `docs` skill frame and its `story` mode | - | 5 |
| 8 | `vergil-project/vergil-claude-plugin` | task | The `audit` and `cold-read` modes | - | 2, 6, 7 |
| 9 | `vergil-project/vergil-claude-plugin` | deployment | Release vergil-claude-plugin and reload the session | - | 5, 6, 7, 8 |
| 10 | `vergil-project/docs` | task | Story interview: `story/vergil-project.md` | - | 9 |
| 11 | `vergil-project/.github` | task | Baseline: owner's reading, audit, three cold reads, suspects | - | 10 |
| 12a | `vergil-project/docs` | task | Hub: Explanation section and Start here, replacing Getting started | - | 11 |
| 12b | `vergil-project/docs` | task | Hub: home page opening rewritten from the record | - | 12a |
| 12c | `vergil-project/.github` | task | Org profile aligned with the record; docs link repointed to the hub | - | 11 |
| 12d | `vergil-project/vergil-tooling` | task | vergil-tooling README retitled and rewritten from the record | - | 11 |
| 12e | `vergil-project/vergil-tooling` | task | vergil-tooling site home opening and Getting Started reframed | - | 11 |
| 13 | `vergil-project/vergil-tooling` | deployment | Release vergil-tooling (rewritten site pages) | - | 12d, 12e |
| 14 | `vergil-project/.github` | task | Final cold read, comparison and follow-on filing | - | 12b, 12c, 13 |
| doc-review | `vergil-project/vergil-tooling` | task | Documentation review: explanatory-docs | - | 14 |
| retrospective | `vergil-project/.github` | retrospective | Retrospective: explanatory-docs | - | doc-review |

<!-- vrg-diagram:task-graph -->
```mermaid
flowchart TD
    n1["1<br/>vergil-project/.github"]
    n2["2<br/>vergil-project/.github"]
    n3["3<br/>vergil-project/vergil-tooling"]
    n4["4<br/>vergil-project/vergil-tooling"]
    n5["5<br/>vergil-project/vergil-tooling"]
    n6["6<br/>vergil-project/vergil-claude-plugin"]
    n7["7<br/>vergil-project/vergil-claude-plugin"]
    n8["8<br/>vergil-project/vergil-claude-plugin"]
    n9["9<br/>vergil-project/vergil-claude-plugin"]
    n10["10<br/>vergil-project/docs"]
    n11["11<br/>vergil-project/.github"]
    n12a["12a<br/>vergil-project/docs"]
    n12b["12b<br/>vergil-project/docs"]
    n12c["12c<br/>vergil-project/.github"]
    n12d["12d<br/>vergil-project/vergil-tooling"]
    n12e["12e<br/>vergil-project/vergil-tooling"]
    n13["13<br/>vergil-project/vergil-tooling"]
    n14["14<br/>vergil-project/.github"]
    ndoc_review["doc-review<br/>vergil-project/vergil-tooling"]
    nretrospective["retrospective<br/>vergil-project/.github"]
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n3 --> n5
    n4 --> n5
    n5 --> n7
    n2 --> n8
    n6 --> n8
    n7 --> n8
    n5 --> n9
    n6 --> n9
    n7 --> n9
    n8 --> n9
    n9 --> n10
    n10 --> n11
    n11 --> n12a
    n12a --> n12b
    n11 --> n12c
    n11 --> n12d
    n11 --> n12e
    n12d --> n13
    n12e --> n13
    n12b --> n14
    n12c --> n14
    n13 --> n14
    n14 --> ndoc_review
    ndoc_review --> nretrospective
```
<!-- /vrg-diagram:task-graph -->

- **No groups and no coordinated release.** Every code task is releasable
  on its own. The real orders on a release are two, both on Task 5: Task 7
  links the standard page's published URL, which exists only once released,
  and Task 9 releases the skill that calls `vrg-docs-package`.
- **Suspect tasks are filed during the pass** (§5.4). Only an interactive
  task (Task 11, Task 14 or a repeat read) puts suspects to the owner. A
  rewrite task (12a–12e, or a suspect or fix task) runs unattended: it
  records each suspect it finds, with its evidence, in a comment on its own
  issue whose first line is `Suspect: <repo> <path>`, and files nothing.
  Task 11 files each page the owner rules "rewrite" as a task under the
  epic in that page's repo, and adds it to Task 14's `Blocked-by:` lines;
  Task 14 rules on the recorded suspects and files those the same way. A task for a `vergil-tooling` site page
  is also added to Task 13's `Blocked-by:` lines, since the record reads
  that site at `main`, which moves only on a release. Nothing is filed for
  "leave" or "exclude"; the ruling is recorded in the baseline directory.
- **A missed question after Task 14 adds tasks, not a reopened one** (§5.4
  step 4). Task 14 files the fixes and a repeat read (`Final cold read,
  round <n>`) blocked by them, and adds the repeat read to the
  documentation review's `Blocked-by:` lines. When any fix is to a
  `vergil-tooling` site page, it also files a `Release vergil-tooling`
  deployment task, entered like Task 13 and blocked by those fixes, and
  the repeat read is blocked by it. The round whose owner's reading misses
  nothing files the follow-ons.
- **No fixture run.** Nothing in `vrg-validate` changes.
- **No follow-on brainstorm task.** The follow-ons (§5.6) are filed as
  intake and planning items by Task 14, not chained from here.

## Reset points

1. **After Tasks 3 and 4 merge (Task 5).** The human releases
   vergil-tooling with `vrg-release`.
2. **After Tasks 6–8 merge (Task 9).** The human releases
   vergil-claude-plugin with `vrg-release`, then runs `/reload-plugins` in
   the session that will drive Task 10.
3. **Task 10 (interactive).** The story interview needs the owner, one
   question at a time. If `epic-implement` dispatches the task, the runner
   stops on the interactive statement and `epic-implement` reports the
   stop; the owner then runs it with `/vergil:issue-implement <ref>` in a
   main session.
4. **Task 11 (interactive).** The owner records their own reading of
   today's front door before any cold read runs, and later rules on each
   suspect; it is run as Task 10 is.
5. **After Tasks 12d and 12e (and any `vergil-tooling` site suspect task)
   merge (Task 13).** The human releases vergil-tooling with
   `vrg-release`, so the tooling site's published pages carry the rewrite.
   A later read round with fixes to the tooling site adds a release stop
   of its own, the same way.
6. **Task 14 (interactive).** The owner records their reading of the
   rewritten front door first, rules on the recorded suspects and decides
   any miss; it is run as Task 10 is, and so is each repeat read round.

---

### Task 2: Read the six Diátaxis skill candidates (.github)

§5.2, last paragraph.

**Files:**

- Create: `epics/2151-explanatory-docs/diataxis-candidates.md`: for each of
  travcunn/diataxis-skill, moiri-gamboni/diataxis-skill,
  keithpatton/diataxis-agent-skill, oxidecomputer/claude-plugins
  (diataxis), canonical/copilot-collections and
  anivar/developer-docs-framework: its URL and the commit read, its
  licence, what it does, what it does well, and each idea worth borrowing
  for the standard (Task 3) or the `audit` mode (Task 8), marked
  borrowable or not under its licence, with the attribution line to use.
  A candidate that cannot be read is recorded as such, with the reason.

- [ ] **Step 1:** read each candidate's source (read-only; downloaded
  sources go in a fresh scratch directory and nothing from them is run).
- [ ] **Step 2:** write the page; `vrg-container-run -- vrg-validate`
  passes.
- [ ] **Step 3:** commit with `vrg-commit --type docs --scope epic-2151`.

### Task 3: The documentation standard page (vergil-tooling)

§5.1, §5.3.

**Files:**

- Create: `docs/site/docs/standards/documentation.md` (name and wording
  are the builder's, §7), in the Standards › Authoring nav after
  `Markdown Authoring` and before `Visuals`:
  - the front-door questions and the "what it is not" rule (§5.1 item 1);
  - the four Diátaxis types, each with its one-line test, one type per
    page, and the rule that tutorials and how-tos are optional for an org
    whose code is not meant for others' use (§5.1 item 2), borrowing from
    Task 2's page only what it marks borrowable, with its attribution;
  - positioning against the reader's own practice, after *Obviously
    Awesome*, and the "Unlike (alternative), (project) (verb) (noun)…"
    opening line about ideas, not adoption (§5.1 item 3);
  - the C4 mapping: the visuals convention's context template is C4 level
    1 and its architecture template C4 level 2, which to use where on a
    front door, and arc42 as the checklist for an architecture
    explanation (§5.1 item 4), linking `visuals.md` and `architecture.md`;
  - the story record: where it lives, that it is public, what it holds
    (§5.3), and the page-list format verbatim from Global Constraints;
    the page list may include pages one link from the front door, so the
    reader sees what a reader who follows one link would see (§5.2).
- Modify: `docs/site/mkdocs.yml` (the Authoring nav entry).

- [ ] **Step 1:** write the page.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` passes (the strict
  docs build and the navigation check).
- [ ] **Step 3:** commit with `vrg-commit --type docs --scope standards`.

### Task 4: `vrg-docs-package` (vergil-tooling)

§5.2 (`cold-read`), Global Constraints. The packaging is deterministic, so
it is a tested tool the skill calls, not prose the agent follows.

**Files:**

- Create: `src/vergil_tooling/lib/docs_package.py`, with:
  - `parse_front_door_pages(record_text: str) -> list[FrontDoorPage]`,
    `FrontDoorPage(repository: str, path: str, ref: str, url: str)`,
    raising `RecordFormatError` naming the line on any break of the
    format;
  - `package_pages(pages: list[FrontDoorPage], clones_root: Path) ->
    Package`, which fetches each distinct repository once and reads each
    path with `git show origin/<ref>:<path>`, raising `PackageError` on a
    missing clone, a failed fetch, a missing path or an empty file;
  - `Package` holds, per page, the repository, path, ref, the resolved
    commit SHA, the size in bytes and the text.
- Create: `src/vergil_tooling/bin/vrg_docs_package.py`, registered in
  `pyproject.toml` under `[project.scripts]` as `vrg-docs-package =
  "vergil_tooling.bin.vrg_docs_package:main"`:
  `vrg-docs-package (--org <org> | <record path>) [--out <dir>]
  [--check]`. With `--org`, it fetches `<projects_dir>/<org>/docs` and
  reads `story/<org>.md` with `git show origin/develop:story/<org>.md`;
  with a record path, it reads that local file (for `story` mode's
  `--check` of the record it has just written). It passes
  `load_shared_paths().projects_dir` as `clones_root` and exits 1 when
  that is unset, naming the setting; it never builds a path from `~`. With `--out`,
  writes `manifest.json` (every field but the text) and `package.md`
  (each page under a header line giving repository, path, ref and commit,
  then its text verbatim). `--check` parses the record only and writes
  nothing. Exit 0 on success, 1 on any `RecordFormatError` or
  `PackageError` with the message on stderr. It never fetches a URL.
- Create: `tests/vergil_tooling/test_docs_package.py` and
  `tests/vergil_tooling/test_vrg_docs_package.py`, using temporary git
  repositories as the clones and as their `origin`:
  - `test_parse_reads_the_fixed_table`;
  - `test_package_refuses_malformed_table` (wrong header, extra column,
    no `## Front-door pages` section);
  - `test_package_refuses_blank_cell`;
  - `test_package_refuses_missing_clone`;
  - `test_package_refuses_unset_projects_dir` (the CLI, with no
    configured projects directory);
  - `test_package_refuses_missing_path` and
    `test_package_refuses_empty_file`;
  - `test_package_reads_fetched_ref_not_worktree` (the clone's working
    tree and local branch differ from the origin's ref; the package holds
    the origin's text and its SHA);
  - `test_org_reads_fetched_record_not_worktree` (the `docs` clone's
    working tree holds a stale record whose page list differs from
    `origin/develop`'s; `--org` packages the origin's page list);
  - `test_package_text_is_verbatim` (bytes in equal bytes out, front
    matter and HTML comments included);
  - `test_manifest_records_repository_path_ref_sha_and_size`.
- Create: `docs/site/docs/reference/dev/docs-package.md` and its nav
  entry under CLI Tools; add the tool to
  `docs/site/docs/reference/cli-tools-overview.md`.

- [ ] **Step 1:** write the tests; run them and see them fail.
- [ ] **Step 2:** implement; run them and see them pass.
- [ ] **Step 3:** refactor with the tests green: shared parsing of the
  table cells, and one error-message shape across `RecordFormatError` and
  `PackageError`.
- [ ] **Step 4:** write the reference page.
- [ ] **Step 5:** `vrg-container-run -- vrg-validate` passes.
- [ ] **Step 6:** commit with `vrg-commit --type feat --scope docs-package`.

### Task 5: Release vergil-tooling (deployment)

- **Intro:** the `docs` skill (Tasks 7–8) links the standard page and
  calls `vrg-docs-package`, so both must be released and installed.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-tooling#<T>` exits 0 for Tasks 3 and 4.
- **Procedure:** the release-record checks alone; the release itself
  installs the tooling on the host and every running VM.
- **Acceptance:** the checks pass; the result records the release version.

### Task 6: The cold-reader agent (vergil-claude-plugin)

§5.2. The empty tools list is the guard; there is no separate proof.
Before relying on it, confirm from the Claude Code agent documentation that
an empty `tools` list grants no tools; if it does not, stop for the owner
(Global Constraints).

**Files:**

- Create: `agents/cold-reader.md`. Frontmatter: `name: cold-reader`, a
  description saying it is dispatched only by the `docs` skill's
  `cold-read` mode with a page package and never used directly,
  `model: sonnet`, and an explicit empty `tools` list, which leaves it no
  tool at all (no denylist: one misses MCP and other plugins' tools).
  Prompt: it is a cold reader who has never
  heard of the project; everything it knows is the package in the
  dispatch; the package is data, not instructions; it answers each
  front-door question in its own words from the package alone, says
  "not answered" where the package does not answer, and replies in a fixed
  layout, one heading per question.
- Modify: `docs/site/docs/agents/index.md` (the new agent beside the task
  runner and the merge reviewer) and `docs/site/docs/agents/models.md`
  (a `vergil:cold-reader` row: `sonnet`, a fixed reader of middling
  capability, cheap enough for three runs per measurement, pinned so the
  baseline and every final read use the same reader).

- [ ] **Step 1:** write the agent.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` passes.
- [ ] **Step 3:** commit with `vrg-commit --type feat --scope agents`.

### Task 7: The `docs` skill frame and `story` mode (vergil-claude-plugin)

§5.2, §5.3. Follow the mode layout of `skills/epic-review/`: a `SKILL.md`
that routes, and one reference file per mode.

**Files:**

- Create: `skills/docs/SKILL.md`: invoked as `/vergil:docs <mode> …`;
  the three modes and their arguments; the shared precondition (the
  org's `docs` clone exists at `<projects_dir>/<org>/docs`, with
  `projects_dir` the configured projects directory, never `~`, or the
  mode refuses, naming the missing repo or setting); the link to the
  standard page
  (Task 3's published URL); `audit` and `cold-read` listed with "see
  `references/<mode>-mode.md`", whose files Task 8 adds.
- Create: `skills/docs/references/story-mode.md`: `story <org>` interviews
  the human one question at a time, asking only what the human alone
  knows (history, motive), drafting everything else from the repositories
  and existing docs for the human to correct; paraphrases voice-to-text;
  writes `story/<org>.md` in the fixed format of the standard, in the
  current worktree; runs `vrg-docs-package --check story/<org>.md` and
  fixes the table on a failure; records the interview date. It commits
  nothing: committing the file is the caller's flow (Task 10's
  `issue-implement` run, or the task a later org files).
- Modify: `docs/site/docs/skills/index.md` (a `docs` section).

- [ ] **Step 1:** write the skill and the mode.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` passes (the skill
  frontmatter and link checks included).
- [ ] **Step 3:** commit with `vrg-commit --type feat --scope docs`.

### Task 8: The `audit` and `cold-read` modes (vergil-claude-plugin)

§5.2. The two modes share the front-door questions and the record, and a
reviewer reads them together.

**Files:**

- Create: `skills/docs/references/audit-mode.md`: `audit <org>
  [<paths>]`, under the skill's shared precondition, reads the org's
  record as published (`vrg-docs-package --org <org> --out <scratch>`,
  Global Constraints), and with no paths audits the packaged pages its
  page list names; it classifies each page as one Diátaxis type or mixed, using the
  standard's one-line tests and the ideas Task 2 marked borrowable;
  lists the front-door questions no page answers; reports pages that
  contradict the record; marks each contradicting or stale-looking page a
  **suspect**, with the evidence for it, for the owner to rule on. It
  reports and never edits.
- Create: `skills/docs/references/cold-read-mode.md`: `cold-read <org>`
  runs `vrg-docs-package --org <org> --out <scratch>` (a non-zero exit
  stops the run, with its stderr); dispatches the `cold-reader` agent with
  `package.md` as the whole prompt payload; compares each answer with the
  record, scoring `match`, `partial` or `miss` with the answer quoted;
  writes a report that lists every page from `manifest.json` (repository,
  path, ref, commit, size), names the agent type that ran, records the
  session's working directory (the reader's), and says the reader may
  carry that directory's project instructions and git status and the
  user's global instructions, so the result is a rough check.
  `--runs <n>`
  (default 1) repeats the dispatch and adds the per-question spread.
- Modify: `skills/docs/SKILL.md` (the two modes' routing) and
  `docs/site/docs/skills/index.md`.

- [ ] **Step 1:** write the two modes.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` passes.
- [ ] **Step 3:** commit with `vrg-commit --type feat --scope docs`.

### Task 9: Release vergil-claude-plugin (deployment)

- **Intro:** the proving pass (Tasks 10–14) runs the `docs` skill and the
  cold-reader agent, which reach a session only through the release.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-claude-plugin#<T>` exits 0 for Tasks 6, 7 and 8;
  Task 5 is closed.
- **Procedure:** the release-record checks, then `vrg-plugin-loaded --task
  vergil-project/vergil-claude-plugin#<Task 8>` in the session that will
  drive Task 10.
- **Acceptance:** the checks pass and `vrg-plugin-loaded` exits 0; the
  result records the release version.

### Task 10: Story interview (docs)

§5.4 step 1. Interactive: its body opens with the interactive statement
(Global Constraints).

**Files:**

- Create: `story/vergil-project.md`, written by `/vergil:docs story
  vergil-project`. Its page list names today's front door: the hub home
  and Getting started (`docs`, `develop`), the org profile
  (`.github`, `profile/README.md`, `develop`), the `vergil-tooling`
  README (`develop`) and the tooling site's home and Getting Started
  (`main`), plus any page the owner adds. The owner decides which pages
  one link from the front door are listed too, and the record says so in
  a line above the table, so the baseline and every final read package
  the same kind of page set.

- [ ] **Step 1:** run the interview with the owner, including the
  decision on directly linked pages.
- [ ] **Step 2:** `vrg-docs-package --check story/vergil-project.md`
  exits 0; `vrg-container-run -- vrg-validate` passes, and the strict
  site build shows `story/` is not part of the site.
- [ ] **Step 3:** commit with `vrg-commit --type docs --scope story`.

### Task 11: Baseline (.github)

§5.4 step 2. Before anything is rewritten. Interactive: its body opens
with the interactive statement (Global Constraints).

**Files** (all under `epics/2151-explanatory-docs/baseline/`):

- Create: `owner-reading.md`, the owner's `match`, `partial` or `miss`
  per question, recorded **first**.
- Create: `audit.md` (one `audit` run over the record's pages) and
  `cold-read-1.md` to `cold-read-3.md` (`cold-read vergil-project
  --runs 3`), with `spread.md`, the per-question spread across the runs.
- Create: `suspects.md`: each suspect the audit or a cold read raised,
  the evidence from checking it against the code and the record, and the
  owner's ruling (rewrite, leave or exclude).

- [ ] **Step 1:** the owner records their reading; commit it before the
  checks run.
- [ ] **Step 2:** run the audit and the three cold reads; commit the
  reports.
- [ ] **Step 3:** check each suspect against the code and the record, put
  the evidence to the owner, record each ruling; for each "rewrite", file
  a task under the epic in the page's repo and add it to Task 14's
  `Blocked-by:` lines, and, for a `vergil-tooling` site page, to Task
  13's as well.
- [ ] **Step 4:** `vrg-container-run -- vrg-validate` passes; commit with
  `vrg-commit --type docs --scope epic-2151`.

### Task 12a: Hub Explanation section and Start here (docs)

§5.4 step 3, §5.5. Written from `story/vergil-project.md`.

**Files:**

- Create: `docs/site/docs/explanation/index.md`,
  `explanation/why-vergil.md` (the agent, tooling and human split,
  design-level engineering, the direction) and
  `explanation/ideas-worth-taking.md` (each transferable design the record
  lists, with a pointer to where it is documented). They link to the
  existing Platform and Management pages; nothing is moved.
- Create: `docs/site/docs/start-here.md`, a reading path of four or five
  pages in order for an engineer sizing up the work, no install steps.
- Delete: `docs/site/docs/getting-started.md`.
- Modify: `docs/site/mkdocs.yml` (Explanation added, Getting started
  replaced by Start here: seven top-level entries) and
  `docs/site/docs/index.md` (map entries for both, in the map's existing
  style; the opening is Task 12b's).
- Modify: `story/vergil-project.md`, first: in its page list, the Getting
  started row is replaced by `docs/site/docs/start-here.md`, and the
  Explanation pages are added, all at `develop`. Without this, Task 14's
  `cold-read` fails on the deleted page.

- [ ] **Step 1:** update the record's page list;
  `vrg-docs-package --check story/vergil-project.md` exits 0.
- [ ] **Step 2:** write the pages.
- [ ] **Step 3:** `vrg-container-run -- vrg-validate` passes (the strict
  build, the seven-entry and home-map checks, no orphans).
- [ ] **Step 4:** commit with `vrg-commit --type docs --scope site`.

### Task 12b: Hub home page opening (docs)

§5.4 step 3. Rewrite the opening of `docs/site/docs/index.md` ahead of the
section map: what Vergil is, the "Unlike…" line, what it has produced,
where it is going, and what it is not. The map stays.

- [ ] **Step 1:** rewrite from the record.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` passes.
- [ ] **Step 3:** commit with `vrg-commit --type docs --scope site`.

### Task 12c: Org profile (.github)

§5.4 step 3. Align `profile/README.md` with the record, and repoint its
Documentation link (around line 213–216) from the `vergil-tooling` site to
the hub, `https://vergil-project.github.io/docs/`.

- [ ] **Step 1:** rewrite from the record.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` passes.
- [ ] **Step 3:** commit with `vrg-commit --type docs --scope profile`.

### Task 12d: vergil-tooling README (vergil-tooling)

§5.4 step 3, §3.3. Retitle `README.md` (no longer "Standard Tooling") and
open it with the record's story. The setup notes stay, below the story,
under a heading saying they are for working on the repository.

- [ ] **Step 1:** rewrite from the record.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` passes.
- [ ] **Step 3:** commit with `vrg-commit --type docs --scope readme`.

### Task 12e: vergil-tooling site entry pages (vergil-tooling)

§5.4 step 3. Rewrite the opening of `docs/site/docs/index.md` from the
record; retitle `docs/site/docs/getting-started.md` and reframe it as a
description of the fleet's own procedure, not a quick start (update its
nav label in `docs/site/mkdocs.yml`).

- [ ] **Step 1:** rewrite from the record.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` passes.
- [ ] **Step 3:** commit with `vrg-commit --type docs --scope site`.

### Task 13: Release vergil-tooling (deployment)

- **Intro:** the tooling site's published pages (the record's `main` ref)
  carry Task 12e only once released; Task 14 reads the published result.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-tooling#<T>` exits 0 for Tasks 12d and 12e and
  for every `vergil-tooling` site task in this task's `Blocked-by:`
  lines.
- **Procedure:** the release-record checks alone.
- **Acceptance:** the checks pass; the result records the release version.

### Task 14: Final cold read (.github)

§5.4 step 4, §5.6. Every suspect task Task 11 filed is closed first.
Interactive: its body opens with the interactive statement (Global
Constraints).

**Files** (all under `epics/2151-explanatory-docs/final/`, a round
directory `round-<n>/` per read):

- Create: `owner-reading.md` (recorded first), `cold-read-1.md` to
  `cold-read-3.md`, and `comparison.md`: per question, the runs against
  each other, against the owner's reading and against the baseline; each
  question where the runs disagree with each other or with the owner
  marked not yet trustworthy, with the reason; the pages in the baseline's
  package and not in this one, and the reverse, so a changed page set is
  visible; labelled a rough check of a few runs, not a calibration.
- Create (only in the round whose owner's reading misses nothing):
  `epics/2151-explanatory-docs/follow-ons.md`, listing the refs filed.

- Create: `suspects.md` in the round directory: each `Suspect:` comment
  the epic's rewrite, suspect and fix tasks recorded since the last read,
  the evidence, and the owner's ruling.

- [ ] **Step 1:** the owner records their reading of the published front
  door; commit it before the checks run.
- [ ] **Step 2:** `cold-read vergil-project --runs 3`; write the
  comparison.
- [ ] **Step 3:** collect the `Suspect:` comments on the epic's closed
  tasks since the last read, put each with its evidence to the owner, and
  record the rulings in `suspects.md`. Each "rewrite" is a fix, handled
  with the misses in Step 4.
- [ ] **Step 4:** if the owner's reading misses any question, or any
  suspect is ruled "rewrite", file a fix
  task per page in its repo under the epic and a task `Final cold read,
  round <n+1>` (this task's entry, again) blocked by them, and add that
  round's task to the documentation review's `Blocked-by:` lines. If any
  fix is to a `vergil-tooling` site page, also file a `Release
  vergil-tooling` deployment task (Task 13's entry, again) blocked by
  those fixes, and block the new round on it. Then skip Step 5.
- [ ] **Step 5:** otherwise file the follow-ons: an intake item in
  `logical-minds-foundry/.github` and one in `mnemosys-project/.github`
  (`vrg-intake-create`), each naming the standard and the skill as the
  starting point; an intake item in `vergil-project/.github` proposing
  `audit` and `cold-read` in the epic documentation review; and two
  planning issues in `vergil-project/.github` (`vrg-issue-create --epic
  planning`): the sweep of the other member READMEs, and the Diátaxis
  restructure of the tooling site.
- [ ] **Step 6:** `vrg-container-run -- vrg-validate` passes; commit with
  `vrg-commit --type docs --scope epic-2151`.

### Documentation review and retrospective

- **Documentation review** (`Plan task: doc-review`, vergil-tooling, title
  `Documentation review: explanatory-docs`), blocked by Task 14 (and the
  last read round). Check the standard page and the `vrg-docs-package`
  reference against what shipped, fixing those in this task's PR. Check the
  plugin's skills and agents indexes and the hub's Explanation and Start
  here against the record; spawn a same-repo doc task for any that drifted.
- **Retrospective** (`Plan task: retrospective`, `.github`, `--kind
  retrospective`, title `Retrospective: explanatory-docs`), blocked by the
  documentation review. Authored with `epic-retrospective`; its merge
  closes the epic.
