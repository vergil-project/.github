# pr-repair-rename: rename the `pr-watch` skill to `pr-repair` — implementation plan

- **Epic:** vergil-project/.github#1882
- **Planning issue:** vergil-project/vergil-claude-plugin#1214 (review
  history is in its comments)
- **Status:** draft

> **For agentic workers:** each task is one PR, run with `issue-implement`.
> The epic has no operational task. Steps use checkbox (`- [ ]`) syntax for
> tracking.

**Goal:** the plugin skill `pr-watch` becomes `pr-repair`, described as
what it is (the repair of a submitted PR that did not merge), and no
current text in the fleet names it `pr-watch` or describes it as a
watcher.

**Architecture:** one rename task per repo, each moving that repo's code,
tests and docs in one PR, plus one `.github` task for the open epics'
documents. Implementation starts only once epic
vergil-project/.github#1823 is closed (spec §7.5). The four tasks are
independent and land in any order. The documentation review then sweeps all four repos for anything
missed, and the retrospective closes the epic.

**Tech Stack:** Markdown skills and Zensical site docs
(vergil-claude-plugin, vergil-tooling, docs), Bash hook tests
(vergil-claude-plugin), Python 3 and pytest (vergil-tooling).

**Spec:** [`spec.md`](spec.md) in this directory. Section references (§7.1)
are to it.

## Global Constraints

- The new name is exactly `pr-repair`: directory `skills/pr-repair/`,
  frontmatter `name: pr-repair`, slash command `/vergil:pr-repair`, Skill
  invocation `vergil:pr-repair`, title `# PR repair` (§2, §7.1).
- No `pr-watch` stub, alias or redirect skill (§4, §6).
- No behaviour change: no step, guard, exit code or tool output changes
  except text that names or describes the skill (§3).
- **History keeps the old name** (§3): `releases/*.md`, `CHANGELOG.md`,
  `docs/specs/` and `docs/plans/` in every repo, the documents of closed
  epics in `.github`, this epic's own documents
  (`epics/1882-pr-repair-rename/`, which name the old name on purpose),
  recorded test fixtures (`tests/vergil_tooling/fixtures/`), and the
  bodies of existing issues (Task 5 comments on them instead). Never edit
  them.
- **The repo's completeness check** is the grep below, run from the task's
  worktree. It must print nothing (exit 1). Each task uses it with its
  repo's exclusions:

  ```bash
  vrg-git grep -n -i 'pr-watch\|pr_watch' -- . \
    ':!releases' ':!CHANGELOG.md' ':!docs/specs' ':!docs/plans' \
    ':!tests/vergil_tooling/fixtures' ':!epics/archive'
  ```

  Task 5 replaces this with its own check (it keeps closed epics' text,
  this epic's documents and history inside open epics' documents).
- **The framing check** catches the known watcher wording, including a
  phrase split across a line break (`one watch$`). Run it from a repo's
  worktree with the completeness check's exclusions (in `.github`, over the
  open epics' documents Task 5 names); every line it prints must be history
  or no longer describe the skill:

  ```bash
  vrg-git grep -n -i -E \
    'watch procedure|post-(submit|PR) loop|PR watching|wait-and-report loop|one watch$|wait on (the open|a submitted) PR|until it auto-merges|(whose|second|run of the) watch|blocks on|monitors? (an open|the) PR' \
    -- . ':!releases' ':!CHANGELOG.md' ':!docs/specs' ':!docs/plans' \
    ':!tests/vergil_tooling/fixtures' ':!epics/archive'
  ```

  A phrase list lags the prose, so a clean run is not proof: whoever runs
  it also reads each line that names `pr-repair` and judges its framing.

- **Framing** (§2, §7.1): a reference that says what the skill does leads
  with repair. It may say the skill waits on `vrg-pr-await` after a fix; it
  never calls the skill the PR's watcher, "the one watch procedure" or "the
  post-submit loop". A sentence that only names the skill is renamed and
  keeps its meaning (§8).
- **Headings inside the skill keep their text**, so every anchor into it
  (`#kinds-of-fix`, `#batch-prs--fold-every-fix-into-its-issues-commit`,
  `#finalizes-reasons--what-to-do-for-each` and the rest) still resolves.
  Only the H1 changes.

## Review Focus

These are the failure modes the spec implies that no test exercises, most
likely to bite first. Each is pinned in the task that owns it.

1. **A missed `vergil:pr-watch` Skill invocation or a `../pr-watch/` link
   in another skill.** The agent would invoke a skill that no longer
   exists, or follow a dead link, at exactly the moment a PR has failed.
   `issue-implement`'s exit-code table ("Run the **`pr-watch`** skill
   (`vergil:pr-watch`)") and its `../pr-watch/SKILL.md#kinds-of-fix` link
   are the known cases. Pinned in Task 2 by the completeness grep and by a
   grep for `vergil:pr-repair` in that table.
2. **A description that drops a trigger.** If "watch", "monitor",
   "babysit", "red check", "conflict", "fix", re-entry or the
   submit/finalize report leaves the description, the skill stops firing
   when the human says "watch the PR" or when a report names a PR not
   merged. Pinned in Task 2 by the per-trigger description checks and the
   side-by-side comparison.
3. **A renamed heading inside the skill**, which breaks the anchors the
   other skills and the site docs link to. Pinned in Task 2 by the
   heading-diff check.
4. **The site docs' `#pr-watch` anchor.** `skills/index.md`'s section
   heading `## pr-watch` becomes `## pr-repair`, so every `(#pr-watch)`
   link on that page, and every link from another page to
   `skills/index.md#pr-watch`, has to change with it. Pinned in Task 2 by
   the completeness grep, which matches the anchor text.
5. **New `pr-watch` text landing after a rename task merges**, from an
   in-flight PR of another epic, or an open issue whose body tells its
   implementer to use `pr-watch`. Starting only after #1823 closes removes
   the known in-flight source (spec §7.5). Pinned in Task 5's issue
   comments and in the documentation review,
   which re-runs every completeness grep against `origin/develop` and the
   open-issue search.

---

## Delivery

Every task is filed under the epic, vergil-project/.github#1882, in the
repo its PR lands in. The plan task ID is the `Plan task:` key
`file-tasks` writes.

| Task | Repo | Kind | What | Group | Blocked by |
|---|---|---|---|---|---|
| 1 | `.github` | task | Spec and plan (vergil-project/.github#1883) | - | — |
| 2 | `vergil-claude-plugin` | task | Rename the skill to `pr-repair`, reword its framing, update every reference | - | — |
| 3 | `vergil-tooling` | task | Rename the skill in notes, help, docstrings, comments, tests and site docs | - | — |
| 4 | `docs` | task | Rename the skill in `tools-and-skills.md` | - | — |
| 5 | `.github` | task | Rename the skill in the open epics' forward-looking documents | - | — |
| doc-review | `vergil-claude-plugin` | task | Documentation review: sweep all four repos | - | 2, 3, 4, 5 |
| retrospective | `.github` | retrospective | Retrospective: pr-repair-rename | - | doc-review |

- **No groups.** Every task is standalone: they share no interface.
- **No operational tasks.** Nothing downstream needs either release, so
  there is no deployment, validation or fixture run (§7.5). The change
  touches no language support, container image, shared CI workflow or
  release tooling.
- **No follow-on brainstorm task.** No enabling chain is known.
- **Notes for `file-tasks`:** the documentation review is filed in
  `vergil-claude-plugin`, where most of the skill's docs live; it spawns a
  per-repo doc task for any miss it finds in another repo (§7.6). Each
  task body names the spec and its section (§7.1 to §7.4).

## Reset points

None. No task needs a release or a human-run step: each repo's next
ordinary release ships its change, and nothing in the epic waits on it.

---

### Task 2: Rename the skill in the plugin (vergil-claude-plugin)

Spec §7.1.

**Files:**

- Move: `skills/pr-watch/` → `skills/pr-repair/` (`vrg-git mv`)
- Modify: `skills/pr-repair/SKILL.md` (frontmatter, H1, framing,
  self-references at about lines 3, 7, 13–25 and 250)
- Modify: `skills/issue-implement/SKILL.md`, `skills/merge-review/SKILL.md`,
  `skills/epic-implement/SKILL.md`, `skills/epic-create/SKILL.md`,
  `skills/epic-retrospective/SKILL.md`, `skills/hoshin/SKILL.md`,
  `skills/hoshin/references/logbook.md`
- Modify: `README.md`, `docs/development/skills-architecture.md`,
  `docs/repository-standards.md`, `docs/site/docs/index.md`,
  `docs/site/docs/skills/index.md`, `docs/site/docs/agents/models.md`,
  `docs/site/docs/hooks/index.md`
- Modify: `hooks/tests/guard-task-dispatch.test.sh` (the function at about
  line 256, its comment at 258 and its call at 453)

- [ ] **Step 1: Move the directory and set the name.** `vrg-git mv
  skills/pr-watch skills/pr-repair`; set `name: pr-repair`; change the H1
  to `# PR repair`. Change no other heading.

- [ ] **Step 2: Rewrite the description.** It leads with repair: the skill
  the agent runs, at once and without handing the command back, on a
  submitted PR that did not merge. It keeps:
  - the reasons submit or finalize report: a conflict, a failed or
    cancelled check, or a timeout;
  - that the skill finds review comments itself, since the wait never
    returns on a review;
  - every current trigger: such a report, the human reporting a red check
    or a conflict, the human asking to fix the PR, and the standalone
    entry for re-entering an open PR;
  - "watch", "monitor" and "babysit" among its trigger phrases;
  - its current statements of the guards (merge-review of every fix but a
    clean rebase, the batch check, `vrg-finalize-pr` rerun after a push,
    never `--release`).

- [ ] **Step 3: Reword the skill's own framing.** The opening paragraphs
  (about lines 7–25) stop calling it "the post-submit loop" and "the one
  watch procedure"; they describe it as the repair of a submitted PR. Its
  own `/vergil:pr-watch <PR_URL>` line becomes `/vergil:pr-repair
  <PR_URL>`, and "So pr-watch finds the" (about line 250) names
  `pr-repair`. No step of the procedure changes.

- [ ] **Step 4: Update every other reference.** Rename every hit of the
  completeness grep in the files listed above, including `vergil:pr-watch`
  invocations, `../pr-watch/SKILL.md` links, the
  `blob/develop/skills/pr-watch/SKILL.md` link in the site skills index,
  the `## pr-watch` section heading and its `(#pr-watch)` links, the two
  model-table rows and the bullet in `agents/models.md`, and the hook test
  function, renamed to `test_pr_repair_reentry_form_allowed_as_task_runner`
  at its definition and its call.

- [ ] **Step 5: Reword the framing sites.** Lead with repair in:
  `issue-implement`'s description (line 3, "pr-watch's watch
  procedure") and body (about line 1181, "holds the one watch /
  procedure", split over two lines, and about line 1178, "the human's next
  run of the watch"); `epic-implement`'s body where it calls a run of the
  skill a watch (about lines 424 and 634); `docs/repository-standards.md:23`
  ("post-PR loop"); `docs/site/docs/agents/models.md:217` ("the
  wait-and-report loop"); the `README.md` skills table row (about line
  285); the `docs/site/docs/skills/index.md` table row (about line 74) and
  its section (about lines 629–700: "post-submit loop … blocks on
  `vrg-pr-await`"); and the `docs/site/docs/index.md` "PR watching"
  summary. `epic-implement`'s description needs only the rename: its
  "watches it to the merge" is the task run's, not the skill's. Check
  every other renamed sentence: one that describes what the skill does is
  reworded the same way.

- [ ] **Step 6: Run the checks.** Each must hold:

  ```bash
  # completeness: prints nothing, exit 1
  vrg-git grep -n -i 'pr-watch\|pr_watch' -- . \
    ':!releases' ':!CHANGELOG.md' ':!docs/specs' ':!docs/plans'
  # issue-implement's exit-code table invokes the new skill: prints the row
  vrg-git grep -n 'vergil:pr-repair' -- skills/issue-implement/SKILL.md
  # only the H1 changed among the skill's headings: the only heading lines
  # printed are "-# PR watch" and "+# PR repair" (a renamed "#" comment
  # inside a code block may also show; no "##" heading line may)
  vrg-git diff -M origin/develop -- skills/pr-watch skills/pr-repair \
    | grep -E '^[-+]#'
  # the description keeps each trigger: every line prints "ok"
  d=$(sed -n 3p skills/pr-repair/SKILL.md)
  for t in 'watch' 'monitor' 'babysit' 'red check' 'conflict' 'fix' \
           're-enter' 'vrg-submit-pr' 'vrg-finalize-pr'; do
    w=-w; [ "$t" = 're-enter' ] && w=
    printf '%s ' "$t"; grep -q -i $w -F -- "$t" <<<"$d" && echo ok || echo MISSING
  done
  ```

  `-w` keeps "watching" from passing for "watch"; `re-enter` is matched
  without it, so "re-entering" passes. The framing check
  (Global Constraints) prints only history lines. Then set the old and new
  descriptions side by side (`vrg-git show
  origin/develop:skills/pr-watch/SKILL.md | sed -n 3p` against the new
  line 3) and confirm each trigger phrase of the old one ("watch, monitor
  or babysit", the reported reasons, the human's red check or conflict,
  fixing the PR, re-entering an open PR) has its counterpart in the new
  one.

  Then `vrg-container-run -- vrg-validate`, which runs the hook tests:
  green, with `test_pr_repair_reentry_form_allowed_as_task_runner` passing.

- [ ] **Step 7: Commit.** One commit, `vrg-commit --type refactor --scope
  skills`, an ordinary type with no `!` and no `BREAKING CHANGE` footer.
  Its body carries the release-note text, exactly:

  ```text
  The pr-watch skill is renamed pr-repair: /vergil:pr-watch is gone, and
  /vergil:pr-repair replaces it. Its behaviour is unchanged.
  ```

### Task 3: Rename the skill in the tooling (vergil-tooling)

Spec §7.2. Only text changes; no tool's behaviour does.

**Files:**

- Modify: `src/vergil_tooling/bin/vrg_repo_status.py` (the docstring at
  about line 376 and the notes at 385 and 391)
- Modify: `src/vergil_tooling/bin/vrg_pr_await.py` (docstring, lines 4 and
  20), `src/vergil_tooling/bin/vrg_pr_workflow.py` (help string, line 299),
  `src/vergil_tooling/bin/vrg_submit_pr.py` (docstring, line 2308),
  `src/vergil_tooling/lib/pr_await.py` (line 48),
  `src/vergil_tooling/lib/worktrees.py` (line 640)
- Test: `tests/vergil_tooling/test_vrg_repo_status.py` (lines 442, 469),
  `tests/vergil_tooling/test_pr_await.py` (line 544),
  `tests/vergil_tooling/test_vrg_submit_pr.py` (lines 732, 741, 1643, 3826)
- Modify: `docs/site/docs/guides/account-setup.md`,
  `docs/site/docs/guides/git-workflow.md`,
  `docs/site/docs/reference/cli-tools-overview.md`,
  `docs/site/docs/reference/dev/finalize-pr.md`

- [ ] **Step 1: Change the tests first.** In `test_vrg_repo_status.py` the
  expected notes become exactly:

  ```python
  "conflict with its base; pr-repair is resolving it (rebase in progress)\n"
  "(pr-repair updating it)\n"
  ```

  In `test_vrg_submit_pr.py`, rename the test to
  `test_main_dry_run_omits_pr_repair_oneliner`, and change both negative
  asserts to `assert "pr-repair" not in ...` (§7.2). Rename the docstrings
  at `test_pr_await.py:544` and `test_vrg_submit_pr.py:3826`.

- [ ] **Step 2: Run the status tests to see them fail.**
  `vrg-container-run -- pytest tests/vergil_tooling/test_vrg_repo_status.py -v`:
  the two note tests FAIL on the old text.

- [ ] **Step 3: Rename the notes, help string, docstrings and comments**
  in the source files listed. The notes read `pr-repair is resolving it
  (rebase in progress)` and `PR #{pr} is open; its branch is mid-rebase
  (pr-repair updating it)`. A docstring or comment that says what the skill
  does leads with repair ("the agent running pr-repair deals with it").

- [ ] **Step 4: Run the tests to see them pass.** `vrg-container-run --
  pytest tests/vergil_tooling/test_vrg_repo_status.py
  tests/vergil_tooling/test_vrg_submit_pr.py tests/vergil_tooling/test_pr_await.py`:
  PASS.

- [ ] **Step 5: Update the site docs** listed, rewording any sentence that
  describes the skill as the watcher (for example `git-workflow.md:356`,
  "the agent's `pr-watch` handles it").

- [ ] **Step 6: Run the checks.** The completeness grep (Global
  Constraints) prints nothing; the framing check (Global Constraints)
  prints only history lines, and each line naming `pr-repair` reads as
  repair; the fixture file
  `tests/vergil_tooling/fixtures/pr_provenance/own_pr_merge_close_next_second.json`
  still names `pr-watch` (unchanged, as history); `vrg-container-run --
  vrg-validate` is green.

- [ ] **Step 7: Commit.** `vrg-commit --type refactor`, with a message
  naming the rename.

### Task 4: Rename the skill in the docs repo (docs)

Spec §7.3.

**Files:** Modify `docs/site/docs/management/tools-and-skills.md` (its one
hit).

- [ ] **Step 1: Rename the line** to `pr-repair`, describing the skill as
  repair if the line describes it.
- [ ] **Step 2: Run the checks.** The completeness grep prints nothing;
  the framing check (Global Constraints) prints nothing that describes the
  skill, and the renamed line reads as repair; `vrg-container-run --
  vrg-validate` is green.
- [ ] **Step 3: Commit.** `vrg-commit --type docs`.

### Task 5: Rename the skill in the open epics' documents (.github)

Spec §7.4.

**Files:** Modify the documents of each epic still open when the task
runs: today `epics/1818-epic-repo-ownership/plan.md` and `spec.md`.
Epic #1823 is closed before this epic starts (spec §7.5), so its
documents are history and are not edited.

- [ ] **Step 1: Find the open epics.** List the epics whose documents name
  the skill, and keep those still open:

  ```bash
  vrg-git grep -l -i 'pr-watch' -- epics ':!epics/archive' \
    ':!epics/1882-pr-repair-rename' \
    | cut -d/ -f2 | sort -u | cut -d- -f1 \
    | while read -r n; do
        printf '%s %s\n' "$n" \
          "$(vrg-gh issue view "$n" --repo vergil-project/.github --json state -q .state)"
      done
  ```

  Work only the `OPEN` lines. Never read `epics/archive/`, and never edit
  this epic's own documents.

- [ ] **Step 2: Rename the forward-looking text.** In each open epic's
  documents, rename `pr-watch` to `pr-repair` (and `skills/pr-watch/SKILL.md`
  to `skills/pr-repair/SKILL.md`) where the text prescribes work still to
  come: a step, file list or requirement for a task not yet closed. Reword
  any watcher framing there as the Global Constraints say. Text recording
  what already happened (an evolution log, a task already closed, a
  research note) keeps the old name.

- [ ] **Step 3: Run the checks.** Every remaining `pr-watch` hit in an open
  epic's documents is history, and the PR's report-ready notes list each
  one kept, with its reason. The framing check (Global Constraints), run
  over the open epics' documents, prints only history lines, and each
  line naming `pr-repair` reads as repair. `vrg-container-run --
  vrg-validate` is green.

- [ ] **Step 4: Comment on the open issues that name the skill.** Their
  bodies stay as they are (history); a comment tells their implementers
  the new name (spec §7.4). List them with this search, run at task time:

  ```bash
  for r in vergil-claude-plugin vergil-tooling docs .github; do
    vrg-issue-read --repo "vergil-project/$r" \
      --search 'pr-watch in:body' --state open
  done
  ```

  Skip the planning issue (vergil-project/vergil-claude-plugin#1214), this
  epic's own issues, and any issue that already has such a comment. On
  each other one, post with `vrg-gh issue comment <N> --repo <repo>
  --body-file <tmp>`:

  ```text
  The `pr-watch` skill is renamed `pr-repair` (`/vergil:pr-repair`) by
  epic vergil-project/.github#1882. Where this issue's body names
  `pr-watch`, read it as `pr-repair`.
  ```

  Record each commented issue in the PR's report-ready notes.

- [ ] **Step 5: Commit.** `vrg-commit --type docs --scope epics`.

### Documentation review and retrospective

- **Documentation review** (`Plan task: doc-review`, vergil-claude-plugin,
  title `Documentation review: pr-repair-rename`). Blocked by Tasks 2–5.
  Re-run each repo's completeness grep against `origin/develop` in all four
  repos (Task 5's check for `.github`), the framing check (Global
  Constraints) in all four repos, reading each line that names `pr-repair`
  for its framing, and Task 5 step 4's open-issue search,
  catching anything an in-flight PR of another epic added, or an issue
  filed, after a rename task merged; comment on any new issue it finds as
  Task 5 does. Fix a miss in vergil-claude-plugin in this
  task's own PR; for a miss in another repo, spawn a doc task there, linked
  under the epic, closed by a same-repo PR. Check the published site pages
  read well with the new name.
- **Retrospective** (`Plan task: retrospective`, `.github`, `--kind
  retrospective`, title `Retrospective: pr-repair-rename`). Blocked by the
  documentation review. Authored with `epic-retrospective`; its merge
  closes the epic.

## Evolution during execution

### 2026-11-29: the start condition waived, withdrawn and waived again

**Why.** Spec §7.5 deferred implementation until epic #1823 closed,
because #1823's plugin tasks were editing `skills/pr-watch/SKILL.md`. At
14:26 UTC #1823's code tasks (vergil-project/vergil-claude-plugin#1570,
vergil-project/vergil-tooling#5505) were closed, and the human waived the
condition. A minute later they withdrew the waiver, because #1823's
documentation review (vergil-project/vergil-claude-plugin#1437) still
touched the skill's docs. The task runs were stopped before they made any
change. At 14:58, with that review merged and only #1823's retrospective
left, the human waived the condition again. The rulings are recorded in
the epic's comments.

**What changed.** Tasks 2–5 started at 14:58 instead of after #1823
closed (it closed at 15:05). Task 5 treated #1823's documents as history
and did not edit them. The documentation review also checked that #1823's
retrospective brought no `pr-watch` text back into forward-looking
documents.

### 2026-11-29: Task 5's open-issue search found seven issues

Alignment (A1.6) dropped the plan's list of open issues that name the
skill, in favour of a search at task time. That search found seven:
vergil-project/vergil-claude-plugin#1452 and #1587,
vergil-project/vergil-tooling#5208 and #5528, and
vergil-project/.github#1568, #1647 and #1904. Each got the new-name
comment; the bodies stay as history.

### 2026-11-29: the documentation review reworded more watcher framing

The framing check passed after Tasks 2–5. Reading each line that names
`pr-repair`, however, found seven more lines in
`skills/epic-implement/SKILL.md` and `docs/site/docs/skills/index.md`
that called the skill a watcher. Its merge review found one more ("fixed
or watched"). All were fixed in vergil-project/vergil-claude-plugin#1597.
By ruling, the "Submit and watch to the merge" heading and its wording
stay: they name `issue-implement`'s own submit step, where
`vrg-finalize-pr` watches the PR.
