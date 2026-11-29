# pr-repair-rename: rename the `pr-watch` skill to `pr-repair` — design

- **Epic:** vergil-project/.github#1882
- **Planning issue:** vergil-project/vergil-claude-plugin#1214 (review
  history is in its comments)
- **Status:** approved

## 1. Intent

The vergil-claude-plugin skill `pr-watch` is named and described as a
watcher: "monitor and reconcile an open PR", "the one watch procedure".
Watching a submitted PR is now `vrg-finalize-pr`'s job. The skill's real
job is to repair a submitted PR that did not merge: resolve a conflict, fix
a failed or cancelled check, or address a review comment, then get the PR
back to green with every push guarded.

This epic renames the skill to `pr-repair` and rewrites its name, title and
description so they say what it is for. The skill's body (its procedure and
its guards) is sound and is not redesigned.

## 2. Goals

- The skill is `pr-repair` (`/vergil:pr-repair`), at `skills/pr-repair/`.
- Its description leads with repair: the skill the agent runs, at once, on
  a submitted PR that did not merge.
- No current text in the fleet names the skill `pr-watch`: the plugin's
  skills, README, site docs and hook tests; vergil-tooling's code, help
  text, tool output, tests and site docs; the `docs` repo; and the
  specs and plans of open epics, which prescribe work still to come.
- No current text describes the skill as a watcher: every reference that
  says what the skill does, and not only its name, describes it as repair.

## 3. Non-goals

- **No change to the skill's behaviour.** Its guards stay as they are:
  every fix is validated and merge-reviewed before it is pushed (only a
  clean rebase skips the review); a batch PR folds each fix into its own
  issue's commit and passes `batch-check`; it stops on auto-merge off, a
  provenance violation, a closed PR or a `Logbook:` PR; it acts only on
  review comments from trusted authors. Its wait on `vrg-pr-await` after
  each fix stays too.
- **No change to `vrg-finalize-pr`, `vrg-pr-await` or any other tool's
  behaviour.** Only text that names the skill changes.
- **No rewrite of history.** Release notes (`releases/*.md`) and
  `CHANGELOG.md`, the specs, plans and retrospectives of closed epics, the
  pre-epic design documents under `docs/specs/` and `docs/plans/`, and
  recorded test fixtures (such
  as the commit message in
  `tests/vergil_tooling/fixtures/pr_provenance/own_pr_merge_close_next_second.json`)
  keep the old name: they record what was true when written. So do this
  epic's own documents (`epics/1882-pr-repair-rename/`), which name the old
  name on purpose, and the bodies of existing issues (§7.4 comments on the
  open ones instead).

## 4. Anti-goals

- A rename that changes what the skill does, or loosens any of its guards.
- Two names in use at once: no `pr-watch` stub or alias skill (§6).

## 5. Current state

- **vergil-claude-plugin:** `skills/pr-watch/SKILL.md` (name, title,
  description and a few self-references), and references in
  `issue-implement`, `merge-review`, `epic-implement`, `epic-create`,
  `epic-retrospective` and `hoshin` (`SKILL.md` and
  `references/logbook.md`), `README.md`,
  `docs/development/skills-architecture.md`, `docs/repository-standards.md`,
  `docs/site/docs/index.md` (its "PR watching" summary of the skills),
  `docs/site/docs/skills/index.md`, `docs/site/docs/agents/models.md` (its
  model table), `docs/site/docs/hooks/index.md`, and
  `hooks/tests/guard-task-dispatch.test.sh` (a test function name and a
  comment).
- **vergil-tooling:** no tool prints the `/vergil:pr-watch` command any
  more; `vrg-submit-pr`'s tests assert that its output does not name the
  skill. The name appears in docstrings and comments (`vrg_pr_await.py`,
  `vrg_submit_pr.py`, `lib/pr_await.py`, `lib/worktrees.py`), one help
  string (`vrg_pr_workflow.py`), two `vrg-repo-status` notes
  (`pr-watch is resolving it (rebase in progress)` and `pr-watch updating
  it`) with the tests that assert them (`test_vrg_repo_status.py`), test
  docstrings and asserts (`test_pr_await.py`, `test_vrg_submit_pr.py`), the
  test function name `test_main_dry_run_omits_pr_watch_oneliner`
  (`test_vrg_submit_pr.py`), and
  the site docs (`guides/account-setup.md`, `guides/git-workflow.md`,
  `reference/cli-tools-overview.md`, `reference/dev/finalize-pr.md`).
- **docs:** `docs/site/docs/management/tools-and-skills.md`.
- **.github:** the documents of open epic #1818 prescribe plugin skill
  text not yet written: `epics/1818-epic-repo-ownership/plan.md` (a submit
  step that watches each PR "with `pr-watch` on a failure") and its
  `spec.md`. Epic #1823 (`epics/1823-model-tiering/`) also names the skill,
  but this epic is implemented only after #1823 closes (§7.5), so its
  documents are then a closed epic's history. Every other epic whose
  documents name the skill is closed.

Several of the plugin's references describe the skill as the watcher, not
only by name: `issue-implement`'s description ("pr-watch's watch
procedure") and body ("holds the one watch procedure"), `epic-implement`'s
body text that calls a run of the skill a watch (its description only
names the skill), `docs/repository-standards.md` ("post-PR loop"),
`docs/site/docs/agents/models.md` ("the wait-and-report loop"), the
`README.md` skills table row and the
`docs/site/docs/skills/index.md` table row ("wait on the open PR … until it
auto-merges"), that page's `pr-watch` section ("post-submit loop … blocks
on `vrg-pr-await`"), and the `docs/site/docs/index.md` summary ("PR
watching"). A literal rename of these would read "`pr-repair` holds the one
watch procedure".

The planning issue assumed `vrg-submit-pr` printed `/vergil:pr-watch
<PR_URL>`, which would have forced the plugin release out before the
tooling one. It no longer does (vergil-project/vergil-claude-plugin#1213
is closed), so the repos' changes need no order.

## 6. Approaches

- **One rename task per repo, each with its own docs, unordered (chosen).**
  Each repo's code and docs move in one PR, so no repo is knowingly
  stale after its merge, and the three can land in any order (with the
  wording window §7.5 accepts). A fourth task, in `.github`, updates the
  open epics' documents (§7.4), also in any order.
- **A temporary `pr-watch` stub, removed in a later release (rejected).**
  It would keep a typed `/vergil:pr-watch` working, at the cost of a
  deprecation task, a removal task and two names in use meanwhile. The
  human chose a clean rename: a typed old name gets "unknown skill".
- **Ordered plugin-then-tooling releases (rejected).** The ordering mattered
  only while a tool printed the slash command; none does.
- **Code-only tasks, docs left to the documentation review (rejected).** It
  leaves docs stale between merges for no gain.

## 7. Design

### 7.1 Plugin

- Move `skills/pr-watch/` to `skills/pr-repair/` (a git rename), and set
  `name: pr-repair`.
- Retitle the skill (`# PR repair`) and rewrite its description. The
  description leads with repair: the skill the agent runs, at once and
  without handing the command back, when `vrg-submit-pr` or
  `vrg-finalize-pr` reports a submitted PR not merged (a conflict, a failed
  or cancelled check, or a timeout). Review comments are not among the
  reasons they report: the skill finds review comments itself, since the
  wait never returns on a review. The description keeps every trigger of
  the current one: such a report, the human reporting a red check or a
  conflict, the human asking to fix the PR, and the standalone entry for
  re-entering an open PR. It keeps "watch", "monitor" and "babysit" the PR
  among its trigger phrases, since the skill still waits on `vrg-pr-await`
  after each fix and is still the one way back into an open PR. It keeps
  the description's statements of the guards.
- Reword the skill's own framing where it calls itself "the one watch
  procedure" or "the post-submit loop", so it reads as repair; the
  procedure's steps do not change.
- Update every current reference listed in §5 to `pr-repair`, including
  the model table rows in `agents/models.md` and the hook test's function
  name (`test_pr_repair_reentry_form_allowed_as_task_runner`) and comment.
- Reword every reference that describes what the skill does, not only its
  name, so it leads with repair: at least the framing sites §5 lists
  (`issue-implement`'s description and body, `epic-implement`'s body,
  `docs/repository-standards.md`, `docs/site/docs/agents/models.md`, the
  `README.md` skills table, the `docs/site/docs/skills/index.md` table row
  and section, and the `docs/site/docs/index.md` summary). A reference may
  still say the skill waits on `vrg-pr-await` after a fix; it does not call
  the skill the PR's watcher or its watch procedure.
- The plugin's release notes are generated from merged commit bodies, so
  the rename's commit body carries the release-note text: `/vergil:pr-watch`
  is gone, and `/vergil:pr-repair` is its replacement. The commit uses an
  ordinary conventional type, with no `!` and no `BREAKING CHANGE` footer.
  The reload reminder needs no text: `vrg-release` already prints it.

### 7.2 Tooling

- Reword the two `vrg-repo-status` notes to name `pr-repair`, and update
  the tests that assert them.
- Update the help string, docstrings, comments, test docstrings, the test
  function name (to `test_main_dry_run_omits_pr_repair_oneliner`) and the
  site-doc pages listed in §5. The `vrg-submit-pr` tests asserting that the
  output does not name the skill assert the new name instead.
- Where a docstring, comment or site-doc sentence describes what the skill
  does, reword it to lead with repair, as §7.1 does for the plugin.

### 7.3 docs repo

- Update the one line in `tools-and-skills.md`, describing the skill as
  repair if the line describes it.

### 7.4 .github

- In the documents of every epic that is still open when the task runs
  (#1818 today, found again with `vrg-git grep pr-watch` over `epics/`),
  replace `pr-watch` with `pr-repair` in the text that prescribes work
  still to come, and reword any watcher framing there as §7.1 does. Text
  recording what has already happened in those documents keeps the old
  name.
- Comment on each open issue in the four repos whose body names
  `pr-watch`, giving the new name; the body itself stays as history (§3).

### 7.5 Order, release and deployment

Implementation starts only once epic #1823 is closed: its plugin tasks
edit `skills/pr-watch/SKILL.md`, and starting after them means no
in-flight work brings the old name back.

The four changes are independent and may merge in any order. Each repo's
next ordinary release ships its change; nothing downstream needs either
release, so the epic carries no deployment or validation task.

Between the first of the two releases (plugin or tooling) and the second,
one repo's text names the skill as `pr-repair` while the other's installed
release still says `pr-watch`: a `vrg-repo-status` note can name a skill
the installed plugin does not have yet, or the reverse. No tool prints the
slash command, so this is a window of stale wording, not a broken flow.
It is accepted, and the releases stay unordered.

### 7.6 Closing bookends

The documentation review sweeps the three repos and the open epics'
documents for any reference the rename tasks missed, and for any reference
that still describes the skill as a watcher. The retrospective closes the
epic.

## 8. Left to the builder

- The exact wording of the new description and of the reworded framing,
  within §7.1.
- How to word each renamed docstring or doc sentence that only names the
  skill, as long as it names `pr-repair` and keeps its meaning. A sentence
  that describes what the skill does follows §7.1's rewording instead.
