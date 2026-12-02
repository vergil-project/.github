# Read security advisories with vrg-security-record show — implementation plan

- **Epic:** vergil-project/.github#1928
- **Planning issue:** vergil-project/.github#1466 (review history is in its comments)
- **Status:** approved

> **For agentic workers:** each task is one issue and one PR in the repo named
> in its heading, worked with `issue-implement`. The operational task is worked
> with `issue-deploy`. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** an agent that checks or acts on a `security` item reads its
advisories with `vrg-security-record show`, and no skill, steering file or
tool message sends it to a token instead.

**Architecture:** vergil-tooling rewrites the advisory hold's "cannot be
read" advice (Task 2) and adds one line to the fleet CLAUDE.md template
(Task 3). The plugin's skills then name `show` where they read an advisory,
and quote the new note (Task 4), so Task 4 waits on Task 2's merge. Both repos
are released by the human. A deployment (Task 5) confirms both releases
carry the tasks and the plugin is loaded. The template line reaches the
other repos on its own, through the nightly sync or the human's own
`vrg-github-repo-config update`; no task tracks that.

**Tech Stack:** Python 3 and pytest (vergil-tooling), Markdown (skills, site
docs, CLAUDE.md template).

**Spec:** [`spec.md`](spec.md) in this directory. Executors read both.

## Global Constraints

- Out of scope: any change to how `vrg-security-record show`, the advisory
  listing or the advisory hold behave; a tool that surfaces an item's
  advisories on its own; the accurate App-access statements, such as
  `vrg_queue.py`'s module docstring and `vrg-queue`'s documented
  preconditions (spec §3).
- The note's "cannot be read" part keeps its count, subject and GHSA list;
  only its advice changes. It never points to `show` (spec §6.1).
- Advisory details read with `show` stay in the terminal: never in an
  item's paragraph, a sizing reason, a commit, a PR, a comment or any other
  public text.
- Release notes, `CHANGELOG.md` and `releases/` record history and are not
  edited.
- Every linter, formatter and test runs through `vrg-container-run`; a task
  is done only when `vrg-container-run -- vrg-validate` passes.

## Review Focus

- **The docs-PR skip reason repeats the note.** `planning_close` calls
  `hold_reason`, and `tests/vergil_tooling/test_planning_close.py` (around
  line 354) asserts the old advice, a file the spec does not name. Task 2,
  Step 1.
- **The plural note reads correctly.** Two unlisted advisories give "them"
  and "IDs", not "it" and "ID". Task 2, Step 1.
- **vergil-tooling's own CLAUDE.md follows the template in the same PR.**
  Its in-tree audit checks the repo's region against the source-tree
  template, so a template change alone fails its own CI. Task 3, Step 2.
- **No repo's CLAUDE.md goes over the 200-line limit**, which the sync cannot
  fix. The longest copy today is vergil-tooling's, 148 lines; the change adds
  at most three. Task 3, Step 3.
- **A `show` refusal is not proof of absence.** Every new skill passage that
  runs `show` says a "does not exist" refusal means the listing does not
  return the advisory, and hands it to the human. Task 4, Step 2.

## Delivery table

| ID | Repo | Kind | Delivers | Blocked by | Group |
| --- | --- | --- | --- | --- | --- |
| 1 | .github | task (#1929) | Spec and plan, this PR | — | - |
| 2 | vergil-tooling | task | The `held:` note's new advice, its docstrings, tests and site docs | — | - |
| 3 | vergil-tooling | task | The CLAUDE.md template line, and vergil-tooling's own copy | — | - |
| 4 | vergil-claude-plugin | task | `show` named in `epic-review`, `epic-create` and `issue-implement`; their hold passages follow the new note | 2 | - |
| 5 | vergil-tooling | deployment | Both releases attested; plugin loaded; the human reminded to sync CLAUDE.md where wanted | 2, 3, 4 | - |
| doc-review | vergil-tooling | bookend | Documentation review: security-advisory-read | 2, 3, 4 | - |
| retrospective | .github | bookend | Retrospective: security-advisory-read | all | - |

- **Why Task 4 waits on Task 2.** The plugin's hold passages quote the
  note's text, which Task 2 sets (spec §6.3). They need it merged, not
  released: the text is fixed at merge.
- **Why Tasks 2 and 3 are separate.** One changes a tool's message and the
  other the fleet steering; either could be rejected while the other ships.
- **No groups.** Tasks 2 and 3 are independent and each ships alone.
- **No fixture run, no CD-build validation.** The change touches no language
  support, container image, shared workflow or release tooling, and no step
  runs against `dev-` images.
- **No validation task for agent behaviour.** Whether an agent runs `show`
  is steering, not something a check can run without a live `security`
  item. Task 5 checks that the releases are out and the plugin is loaded;
  the retrospective records whether the guidance held.
- **No fleet-wide CLAUDE.md check.** A repo whose copy has not synced yet
  only falls back to today's behaviour, which the human corrects by hand.
  So the epic does not wait on the sync: the nightly job delivers the line
  within a day, and the human runs `vrg-github-repo-config update` where
  they want it sooner.
- **Filing.** Tasks 2–5 and the two bookends are filed at epic-create's
  filing step, each in its repo, linked under #1928, with the `Blocked-by:`
  refs above. Task 1 is #1929.

## Reset points

- **After Tasks 2 and 3 merge:** the human releases vergil-tooling with
  `vrg-release`. Its `Released:` records on Tasks 2 and 3 are part of Task
  5's precondition.
- **After Task 4 merges:** the human releases vergil-claude-plugin with
  `vrg-release`. Its `Released:` record on Task 4 is the rest of Task 5's
  precondition.
- **At Task 5:** the human runs `/reload-plugins` in every running Claude Code
  session (its human-run step).

---

### Task 2: The `held:` note's advice (vergil-tooling)

Spec §6.1.

**Files:**

- Modify: `src/vergil_tooling/lib/queue_view.py` (`hold_reason`, around line
  549; the module docstring, lines 34–36)
- Test: `tests/vergil_tooling/test_queue_view.py` (`_CANNOT_READ`, around
  line 646, and the plural case around line 803),
  `tests/vergil_tooling/test_planning_close.py` (around line 354)
- Docs: `docs/site/docs/guides/security-records.md` (the prose at lines
  519–524 and the quoted note at line 545),
  `docs/site/docs/reference/dev/security-record.md` (the quoted note at line
  660)

**Interfaces:**

- Produces: the "cannot be read" part of `hold_reason(ref, hold, *,
  subject)`, exactly:
  - one advisory: `1 advisory <subject> names cannot be read (<GHSA>): the
    advisory listing does not return it; check the GHSA ID on the Security
    advisory: line, and have the human check the advisory`
  - several: `<n> advisories <subject> names cannot be read (<GHSA>, …): the
    advisory listing does not return them; check the GHSA IDs on the
    Security advisory: lines, and have the human check the advisories`

  Task 4 quotes these strings. The `tracking` part, the `;` join and the
  retarget suffix are unchanged.

- [ ] **Step 1: Change the tests first.** Replace `_CANNOT_READ` in
  `test_queue_view.py` with the singular advice above, and give the plural
  case (`test_planning_items_holds_only_unreadable`) its own expected plural
  advice. In `test_planning_close.py`, the skip-reason assertion takes the
  singular advice with its `it names` subject.
- [ ] **Step 2: Run them and see them fail.**
  Run: `vrg-container-run -- uv run pytest tests/vergil_tooling/test_queue_view.py tests/vergil_tooling/test_planning_close.py`
  Expected: the hold-note and skip-reason cases fail on the old advice.
- [ ] **Step 3: Change `hold_reason`** to build the advice above, choosing
  `it`/`them`, `ID`/`IDs`, `line`/`lines` and `advisory`/`advisories` by
  count. Change the module docstring's sentence (lines 35–36) to the same
  advice.
- [ ] **Step 4: Run the tests again.** Same command; expected: all pass.
- [ ] **Step 4a: Refactor.** Build the count-dependent words in one place,
  not as two string literals, and check the module and `AdvisoryHold`
  docstrings in `queue_view.py` against the new note. Run the tests again;
  expected: all pass.
- [ ] **Step 5: Docs.** In `security-records.md`, replace "Re-run with a
  token that can read the repository's advisories, or have the human check
  the advisory" with what the listing miss means and the same two actions,
  and update the quoted `held:` note. Update the quoted note in
  `security-record.md`.
- [ ] **Step 6: The search.** `vrg-git grep -n -i "re-run with a token" --
  . ':!CHANGELOG.md' ':!releases/'` prints nothing.
- [ ] **Step 7:** `vrg-container-run -- vrg-validate` green; commit with
  `vrg-commit`.

### Task 3: The CLAUDE.md template line (vergil-tooling)

Spec §6.2.

**Files:**

- Modify: `src/vergil_tooling/data/claude_md_consumer.md`
- Modify: `CLAUDE.md` (its template region)

**Interfaces:**

- Produces: one template line saying, in substance: a security item's
  private advisories are read with `vrg-security-record show
  <GHSA-id|owner/repo#N>`, and an agent never concludes that an advisory is
  unreadable without running it.

- [ ] **Step 1: Add the line** to the template. Its place is the builder's
  call (spec §8); a short `## Security advisories` section, or a line under
  `## Git and GitHub`, both fit.
- [ ] **Step 2: Copy the template** into the template region of
  vergil-tooling's `CLAUDE.md`, between the
  `<!-- vergil:template:claude-md:begin -->` and `…:end -->` markers.
- [ ] **Step 3: Check the length limit.**
  Run: `wc -l < CLAUDE.md`, and `vrg-container-run -- uv run pytest
  tests/vergil_tooling/test_repo_config.py tests/vergil_tooling/test_in_tree_audit.py`.
  Expected: at most 200 lines, and the tests pass. (`vrg-github-repo-config
  audit --in-tree-templates` audits `develop`, not the branch, so it proves
  nothing here; the PR's CI runs the in-tree audit on the branch.)
- [ ] **Step 4:** `vrg-container-run -- vrg-validate` green; commit with
  `vrg-commit`.

### Task 4: Name `show` in the skills (vergil-claude-plugin)

Blocked by Task 2. Spec §6.3.

**Files:**

- Modify: `skills/epic-review/SKILL.md` (step 3, "Present a batch of 4",
  around line 173; the planning-mode held-item passage, around lines
  425–437)
- Modify: `skills/epic-create/SKILL.md` (step 0's security run; step 10's
  `held:` note bullets, around lines 1805–1825)
- Modify: `skills/issue-implement/SKILL.md` (`## Implement`, around lines
  300–311; `### The rule`, around line 339; the writer-commits ledger's
  `security-fix` kind, around lines 451, 602 and 615; the driver-work marker
  under Resume, around lines 532–533; the merge-review hand-off, around
  lines 953 and 991)

**Interfaces:**

- Consumes: Task 2's note text, quoted exactly.

- [ ] **Step 1: `epic-review` step 3.** Add a bullet to the per-item checks:
  for a `security`-labelled item, read its advisories with
  `vrg-security-record show <owner>/<repo>#<N>` before recommending
  anything. The details stay in the terminal, out of the item's paragraph,
  its sizing reason and every other public text.
- [ ] **Step 2: The failure rule**, in that bullet: if `show` refuses, or
  reports advisories `not shown:`, relay its message as it is and hand that
  advisory to the human; never read a refusal as "unreadable" or "gone", and
  never call an advisory unreadable without having run `show`. A "does not
  exist" refusal means the advisory listing does not return the advisory:
  check its GHSA ID, then hand it to the human.
- [ ] **Step 3: `epic-review`'s held-item passage.** Replace its last
  sentence: an advisory that cannot be read is one the listing does not
  return; the item's paragraph says to check its GHSA ID and have the human
  check the advisory, never to re-read it with another token, and never
  proof that the advisory does not exist.
- [ ] **Step 4: `epic-create`.** In step 0's security run, before the
  brainstorm: read the planning issue's advisories with
  `vrg-security-record show <owner>/<repo>#<M>`, the details kept in the
  terminal under the public-wording rule, with Step 2's failure rule. Then
  step 10's second bullet quotes Task 2's
  note and gives its two actions in place of "re-run with such a token";
  remove "(reading the advisories needs Repository security advisories
  access on the org's `.github`)". The planning-state rule, and its wording
  "the advisory listing does not return it", stay.
- [ ] **Step 5: `issue-implement`.** At the start of `## Implement`: for a
  `security`-labelled task, read its advisories with `vrg-security-record
  show <owner>/<repo>#<N>` before designing the fix, the details kept out of
  commits, the PR and all public text under the skill's existing security
  rules, with Step 2's failure rule. The label is the trigger, since
  `retarget` labels every fix task. In `### The rule`, extend the
  security-fix exception to the fix of a `security`-labelled task: the
  driver makes it itself, under the driver-work marker, and never passes the
  advisory's details to the writer. Update every other passage that states
  the exception's scope or the writer-only flow to match: the opening of
  `## Implement` ("you never patch it yourself"), the driver-work marker
  under Resume, the writer-commits ledger's `security-fix` kind, and the
  merge-review hand-off. Acceptance: `vrg-git grep -n -i "security item's
  fix" -- skills/issue-implement/SKILL.md`, and each hit either covers a
  `security`-labelled task's fix or is confirmed to need no change.
- [ ] **Step 6: The search.** In the worktree, `vrg-git grep -n -i -e
  "re-run with a token" -e "security advisories access" -- .
  ':!CHANGELOG.md' ':!releases/'` prints nothing. In the vergil-tooling
  clone, after `vrg-git fetch origin`, `vrg-git grep -n -i "re-run with a
  token" origin/develop -- . ':!CHANGELOG.md' ':!releases/'` prints nothing
  (Task 2 merged).
- [ ] **Step 7:** `vrg-container-run -- vrg-validate` green; commit with
  `vrg-commit`.

### Task 5: The guidance is live (deployment)

Blocked by Tasks 2, 3 and 4. Spec §6.4.

- **Intro:** confirm that both releases carry the epic's tasks and that the
  released plugin is loaded in every running session. The CLAUDE.md line
  reaches the other repos on its own; this task only reminds the human of
  that.
- **Preconditions:** `vrg-release-record check` exits 0 for Task 2 and
  Task 3 (vergil-tooling) and Task 4 (vergil-claude-plugin).
- **Procedure (agent-safe):**
  1. The release-record checks above.
  2. `vrg-plugin-loaded --task vergil-project/vergil-claude-plugin#<Task 4>
     --json` exits 0.
  3. The result reminds the human: the new CLAUDE.md line reaches each repo
     through its nightly sync, and `vrg-github-repo-config update --repo
     <owner>/<repo>` applies it at once to any repo they want it in sooner.
- **Human-run steps:** `/reload-plugins` in every running Claude Code
  session, on every box, before step 2.
- **Acceptance:** every release-record check passes, `vrg-plugin-loaded`
  exits 0, and the result carries the reminder.

## Evolution during execution

These entries were written at the retrospective (2026-12-02), from the task
records named in each, and approved by the human with the retrospective.
They were not appended when each change happened.

- **2026-12-02 — Task 3 removed the template's 60-line cap.** The managed
  CLAUDE.md template was already 60 lines, and
  `test_template_within_line_budget` failed the new line. The run stopped
  with a recommendation to raise the cap to 64
  (vergil-project/vergil-tooling#5564, N0.1). The human changed the scope
  instead: the cap, a design target from epic #558, was deleted outright;
  the 200-line CLAUDE.md audit is unchanged. The epic's F1 follow-up (make
  the cap advisory) was declined for the same reason.
- **2026-12-02 — a planning item filed from Task 3's stop.** Investigating
  the cap showed that no CLAUDE.md outside `.github` loads in sessions
  started there. The human ruled it filed (the epic's F2) as
  vergil-project/.github#1984. No task of this epic changed.
- **2026-12-02 — one task added by the documentation sweep.** Task 4's
  driver and merge reviewer found three passages outside its scope
  (`pr-repair`, `merge-review`, the skills catalogue) that still stated the
  security-fix exception's old scope. They were recorded on the
  documentation-review bookend, vergil-project/vergil-tooling#5566, and the
  sweep spawned vergil-project/vergil-claude-plugin#1641 for them under the
  epic, which also added the catalogue line spec §8 left open. It merged as
  vergil-project/vergil-claude-plugin#1642.
