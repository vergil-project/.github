# A home for fleet steering that loads — implementation plan

- **Epic:** vergil-project/.github#1985
- **Planning issue:** vergil-project/.github#1984 (review history is in its comments)
- **Status:** approved

> **For agentic workers:** each code task is one issue and one PR in the repo
> named in its heading, worked with `issue-implement`. The deployment tasks are
> worked with `issue-deploy` and the validation with `issue-validate`. Steps use
> checkbox (`- [ ]`) syntax for tracking.

**Goal:** every task run and writer dispatched for a member-repo task, and
every merge review of one, receives that repo's own CLAUDE.md steering,
delivered by code, or is refused with the reason.

**Architecture:** vergil-tooling gains `vrg-repo-steering`, which prints a
repo's own steering: its merged CLAUDE.md minus the template region and the
standard header (Task 2a). A dispatch mode finds the task repo's main clone
from the session's launch directory and prints the framed block to append
(Task 2b). `vrg-merge-review-request` carries the same text as `repo_steering`
(Task 3). The plugin's batch task-run forms are changed to name their repo (Task
4). `guard-task-dispatch.sh`, once its existing refusals pass, appends the
block to task-run and writer prompts through `updatedInput` (Task 5). The
merge reviewer judges the change against `repo_steering` (Task 6). The
tooling release is a gate (Task 7) that Tasks 5 and 6 wait on, so no plugin
release can carry the hook before the command exists. A plugin deployment
(Task 8) and a live validation (Task 9) close the loop.

**Tech Stack:** Python 3 and pytest (vergil-tooling); bash 3.2-compatible
hook scripts with `jq`, shell tests, TypeScript (`register.tsx`) and Markdown
skills and agents (vergil-claude-plugin).

**Spec:** [`spec.md`](spec.md) in this directory. Executors read both.

## Global Constraints

- Steering is read only from committed text: `origin/develop` in the task
  repo's main clone for dispatches, `base_sha` in the task worktree for merge
  review. Never a working tree's copy (spec §6.2, §6.3, §6.4).
- The hook never fetches and makes no network call. The fleet check is local
  (spec §6.3).
- The projects root is the grandparent of the session repo's main clone, as a
  physical path with symlinks resolved, derived from `CLAUDE_PROJECT_DIR` and
  never from the hook input's `cwd` or `default_repo_roots` (spec §6.3).
- `<owner>` and `<repo>` from a ref are each used as a path component only
  after a check that each is a single plain component: matching
  `[A-Za-z0-9_.-]+`, and not `.` or `..` (spec §6.3).
- The text injected is the repo's own text only, never the template region
  (spec §5).
- Fail closed: any failure to deliver denies the dispatch, naming the repo,
  the file and the cause (spec §3, §6.3).
- The hook's whole-input replacement keeps every `tool_input` field and changes
  only `prompt`. No refusal of `guard-task-dispatch.sh` is weakened (spec §7).
- The hook reads the tooling command's exit code and passes its stdout
  through as text; it never parses prose (spec §7).
- Bounded run time: an explicit `timeout` in the hook registration, and a
  deadline below it inside `vrg-repo-steering`'s dispatch mode, whose
  failure exit makes the hook deny (spec §7). The hook runs the command in
  the foreground: no background process or watchdog.
- The CLAUDE.md files, the template, the nightly sync and the config audit
  are unchanged (spec §4).
- Every linter, formatter and test runs through `vrg-container-run`; a task
  is done only when `vrg-container-run -- vrg-validate` passes.

## Review Focus

- **A cloud VM session.** `CLAUDE_PROJECT_DIR` is a host-style path that is
  a symlink to `/vergil/projects/<org>/<repo>`; the root must come out as
  `/vergil/projects`, not the symlink's grandparent. Task 2b, Step 1
  (`test_projects_root_resolves_symlinked_launch_dir`).
- **A task in the session's own repo** (a `.github` retrospective or
  documentation task run): no steering, no refusal, prompt unchanged. Task
  2b, Step 1 (`test_session_repo_prints_nothing`); Task 5, Step 1
  (`session repo passes unchanged`).
- **Fields other than `prompt` survive the rewrite**, including
  `run_in_background`, `model: "sonnet"` on an escalated writer, and fields
  the hook does not know. Task 5, Step 1 (`rewrite keeps every other field`).
- **A hung or slow lookup** must end at the command's own deadline with a
  failure exit, which the hook turns into a deny, never let the dispatch go
  ahead on Claude Code's own timeout. Task 2b, Step 1
  (`test_deadline_exits_failure`); Task 5, Step 1 (`stub exit 5 denies with
  its message`).
- **A path-traversal ref** (`../x#1`, `./.#1`, `a/..#1`) never reaches a
  filesystem path. Task 2b, Step 1 (`test_rejects_unsafe_ref_components`).

## Delivery table

| ID | Repo | Kind | Delivers | Blocked by | Group |
| --- | --- | --- | --- | --- | --- |
| 1 | .github | task (#1986) | Spec and plan, this PR | — | - |
| 2a | vergil-tooling | task | `vrg-repo-steering --repo-root --rev`: a repo's own steering at a revision | — | - |
| 2b | vergil-tooling | task | `vrg-repo-steering --task-repo --project-dir`: root, clone, fleet check, session skip, framed block | 2a | - |
| 3 | vergil-tooling | task | `repo_steering` in the merge-review request | 2a | - |
| 4 | vergil-claude-plugin | task | Batch task-run forms name their repo | — | - |
| 5 | vergil-claude-plugin | task | `guard-task-dispatch.sh` appends the steering to task runs and writers | 4, 7 | - |
| 6 | vergil-claude-plugin | task | The merge reviewer judges against `repo_steering` | 7 | - |
| 7 | vergil-tooling | deployment | The tooling release carries 2a, 2b and 3 | 2a, 2b, 3 | - |
| 8 | vergil-claude-plugin | deployment | The plugin release carries 4, 5 and 6, and is loaded | 4, 5, 6 | - |
| 9 | vergil-tooling | validation | A live task run, writer and merge-review request carry vergil-tooling's steering | 8 | - |
| doc-review | vergil-tooling | bookend | Documentation review: fleet-steering-home | 8 | - |
| retrospective | .github | bookend | Retrospective: fleet-steering-home | all | - |

- **Why Tasks 5 and 6 wait on Task 7, not on 2b and 3.** The hook denies
  every task run when `vrg-repo-steering` is missing (spec §6.6: the tooling
  release goes first). Gating the merge on the release record means no
  plugin release can ever carry Task 5 or 6 ahead of the tooling. That
  needs no coordinated release task, and its release order is enforced, not
  attested. Task 4 is harmless on any release, so it waits on nothing.
- **Why 2a and 2b are separate.** The own-text extraction and the
  dispatch-time resolution are separately reviewable: a reviewer could
  reject the root and clone rules while approving the extraction, and Task 3
  needs only 2a.
- **Why the hook extends `guard-task-dispatch.sh`** (spec §8 left it open):
  Claude Code runs matching hooks in parallel, so a separate rewrite hook
  could allow a dispatch the guard denies. One script runs every refusal
  first and rewrites only after them (spec §7).
- **Why the doc review waits on Task 8.** Its own task run then carries
  vergil-tooling's steering, a second live sample beside Task 9.
- **No groups, no coordinated release task.** Every code task ships alone.
  The one real release order is carried by Task 7's gate.
- **No fixture run, no CD-build validation.** The change touches no
  language support, container image, shared workflow or release tooling,
  and no step runs against `dev-` images.
- **No follow-on brainstorm task.** No enabling chain is known. The two
  intake items found while designing (vergil-project/.github#1989,
  vergil-project/.github#1990) are already filed.
- **Filing.** Tasks 2a–9 and the two bookends are filed at epic-create's
  `file-tasks` stage, each in its repo, linked under #1985, with the
  `Blocked-by:` refs above. Task 1 is #1986. The catch-up issues below are
  filed in the same stage, outside the epic.

## Reset points

- **After Tasks 2a, 2b and 3 merge:** the human releases vergil-tooling with
  `vrg-release`. Its `Released:` records on 2a, 2b and 3 are Task 7's
  precondition. Tasks 5 and 6 cannot start before then.
- **After Tasks 4, 5 and 6 merge:** the human releases vergil-claude-plugin
  with `vrg-release`.
- **At Task 8:** the human runs `/reload-plugins` in every running Claude Code
  session, on every box (its human-run step), before Task 9 and the doc
  review run.

---

### Task 2a: A repo's own steering at a revision (vergil-tooling)

Spec §6.2.

**Files:**

- Create: `src/vergil_tooling/lib/repo_steering.py`
- Create: `src/vergil_tooling/bin/vrg_repo_steering.py`
- Modify: `pyproject.toml` (the `[project.scripts]` entry, beside
  `vrg-engineering-principles`)
- Test: `tests/vergil_tooling/test_repo_steering.py`,
  `tests/vergil_tooling/test_vrg_repo_steering.py`
- Docs: `docs/site/docs/reference/cli-tools-overview.md` (a
  `### vrg-repo-steering` section beside `### vrg-engineering-principles`)
  and `docs/site/docs/reference/index.md` (a row in its command table)

**Interfaces:**

- Consumes: `repo_config.claude_md_marker_lines(lines) -> tuple[int, int]`
  and `ClaudeMdMarkerError` (the one marker parser), `repo_config.CLAUDE_MD_PATH`.
- Produces, in `vergil_tooling.lib.repo_steering`:
  - `class MissingClaudeMdError(Exception)`: no CLAUDE.md at the revision.
  - `own_steering(claude_md: str) -> str`: the text outside the template
    region. Drop the standard header: a leading `# CLAUDE.md` line, and the
    paragraph after it that starts `This file provides guidance to Claude
    Code` (up to its first blank line). Then join the remaining text above
    and below the region with one blank line, strip leading and trailing
    blank lines, and end it with one newline. Return `""` when nothing is
    left. Raises `ClaudeMdMarkerError` for missing or broken markers.
  - `own_steering_at(repo_root: Path, rev: str) -> str`: as
    `repo_config.engineering_principles_at` does: a `rev` that is empty or
    starts with `-` raises `ValueError`. The revision is checked with `git
    rev-parse --verify --quiet <rev>^{commit}`, and a failure raises
    `CalledProcessError`. Then `git cat-file -e <rev>:CLAUDE.md`, and a
    non-zero exit raises `MissingClaudeMdError`. Then `git show` and
    `own_steering`.
  - Exit codes of `vrg-repo-steering`, as module constants:
    `EXIT_OK = 0`, `EXIT_READ = 1` (a git or read failure), `2` usage
    (argparse), `EXIT_NO_CLAUDE_MD = 3`, `EXIT_MARKERS = 4`,
    `EXIT_UNRESOLVED = 5` (used by 2b). Each failure prints one line,
    `vrg-repo-steering: <repo or path>: <cause>`, on stderr.
- Produces the command `vrg-repo-steering --repo-root <path> --rev <rev>`,
  which prints `own_steering_at` on stdout (nothing for `""`). `--repo-root`
  defaults to the current directory. 2b adds the other mode, and the two
  modes are mutually exclusive.

- [ ] **Step 1: Write the failing tests.** In `test_repo_steering.py`:
  `test_own_text_above_and_below_region` (text both sides comes back joined,
  the region gone); `test_standard_header_dropped` (both header wordings
  in use: vergil-tooling's wrapped `(claude.ai/code)` one and the
  fixtures' one-line one); `test_only_template_is_empty` (`""`);
  `test_fixture_project_name_kept` (`**Project name**: x\n`);
  `test_broken_markers_raise` (none, two begins, end before begin);
  `test_reads_committed_not_worktree` (a tmp git repo whose working-tree
  CLAUDE.md differs from `HEAD`'s; the `HEAD` text comes back);
  `test_missing_claude_md_at_rev`; `test_unknown_rev`;
  `test_option_like_rev_refused`. In `test_vrg_repo_steering.py`: one case
  per exit code 0, 1, 3 and 4, asserting stdout, the exit code and the
  stderr line's prefix.
- [ ] **Step 2: Run them and see them fail.**
  Run: `vrg-container-run -- uv run pytest tests/vergil_tooling/test_repo_steering.py tests/vergil_tooling/test_vrg_repo_steering.py`
  Expected: import errors (no module).
- [ ] **Step 3: Implement** the module and the command, with the command
  shaped like `vrg_engineering_principles.py`: `@cli_main`, `parse_args`, and
  the module docstring stating usage and every exit code.
- [ ] **Step 4: Run the tests again.** Same command; expected: all pass.
- [ ] **Step 5: Refactor** with the tests green: remove any duplication between the module and
  `vrg_engineering_principles.py`'s shape, without changing behaviour. Run the tests
  again; expected: all pass.
- [ ] **Step 6: Live check.** `vrg-container-run -- uv run vrg-repo-steering
  --rev origin/develop` in the worktree prints vergil-tooling's own text,
  with no template line and no header.
- [ ] **Step 7: Docs.** Add the command's `### vrg-repo-steering` section to
  `cli-tools-overview.md`, beside `### vrg-engineering-principles`, and its
  row to the command table in `reference/index.md`.
- [ ] **Step 8:** `vrg-container-run -- vrg-validate` green; commit with
  `vrg-commit`.

### Task 2b: The dispatch mode (vergil-tooling)

Blocked by Task 2a. Spec §6.3.

**Files:**

- Modify: `src/vergil_tooling/lib/repo_steering.py`,
  `src/vergil_tooling/bin/vrg_repo_steering.py`
- Test: `tests/vergil_tooling/test_repo_steering.py`,
  `tests/vergil_tooling/test_vrg_repo_steering.py`
- Docs: the command's module docstring; `cli-tools-overview.md`'s
  `### vrg-repo-steering` section and `reference/index.md`'s row

**Interfaces:**

- Consumes: Task 2a's `own_steering_at` and exit codes;
  `repo_owner.clones.main_clone(repo, roots)` and `MissingCloneError`;
  `repo_owner.clones._origin_slug` (made public as `origin_slug` in this
  task, one call site updated), or the same `git.remote_url` and
  `github.github_remote_repo` pair.
- Produces, in `vergil_tooling.lib.repo_steering`:
  - `class SteeringResolveError(Exception)`: the message names the repo or
    path and the cause.
  - `parse_task_repo(ref: str) -> tuple[str, str]`: `<owner>/<repo>` into
    its two components, each checked as the Global Constraints say. Raises
    `SteeringResolveError`.
  - `session_clone(project_dir: Path) -> Path`: the main clone holding
    `project_dir`, resolved physically. It is the parent of `git -C
    <project_dir> rev-parse --path-format=absolute --git-common-dir`, put
    through `Path.resolve()`.
  - `projects_root(project_dir: Path) -> Path`: `session_clone(...).parent.parent`.
  - `task_clone(owner: str, repo: str, root: Path) -> Path`: first
    `<root>/<owner>/<repo>`, accepted only if it is a git checkout whose
    origin slug equals `owner/repo` (case-insensitively); otherwise
    `clones.main_clone(f"{owner}/{repo}", [root])`. Raises
    `SteeringResolveError` when neither finds it.
  - `check_fleet_repo(owner: str, repo: str, clone: Path, root: Path) -> None`:
    `git -C <clone> cat-file -e origin/develop:vergil.toml` succeeds, and
    `task_clone(owner, ".github", root)` resolves. Raises
    `SteeringResolveError` otherwise. No network call.
  - `task_clone` and `check_fleet_repo` catch every error the lookups they
    call can raise (`in_flight.InFlightError`, `RepoOwnerError`,
    `live_branches.RepoSetError` and `subprocess.CalledProcessError`) and
    re-raise it as `SteeringResolveError`, keeping the original message, so
    a failed lookup exits 5 with one line naming the repo and the cause,
    never a traceback.
  - `framed(repo: str, text: str) -> str`: the block appended to a prompt:

    ```text
    ## Steering for <owner>/<repo> (its CLAUDE.md, outside the managed template)

    These rules apply to work in <owner>/<repo>, in addition to the session's
    CLAUDE.md. Where the two differ, these govern that repo's work: the more
    specific rule wins.

    <text>
    ```

- Produces the command mode `vrg-repo-steering --task-repo <owner>/<repo>
  --project-dir <path>`. It prints nothing and exits 0 when the task repo
  is the session clone's origin repo (case-insensitively). Otherwise it
  resolves the root, the clone and the fleet check, and reads
  `own_steering_at(clone, "origin/develop")`. It prints `framed(...)` when
  that text is non-empty, and nothing otherwise. It exits
  `EXIT_UNRESOLVED` (5) for any `SteeringResolveError`, a `project_dir`
  outside a git checkout included. Codes 1, 3 and 4 keep their meanings,
  and their messages name `<owner>/<repo>` and `CLAUDE.md at
  origin/develop`. Exit 4's message adds the fix: "bring its CLAUDE.md in
  line with the managed template (the template sync, or the config audit's
  fix), then fetch the repo's main clone on each box that dispatches its
  tasks".
- **The deadline.** The dispatch mode bounds its whole run:
  `--deadline-seconds <n>` (default 20), enforced by `signal.alarm` alone,
  set before any lookup. Its handler raises a dedicated
  `SteeringDeadlineError`, which interrupts any `subprocess.run` in
  progress (`subprocess.run` kills its child on any exception), so no
  subprocess call takes a `timeout` of its own and no shared code changes.
  The lookup wrappers above never catch it; the command's top level turns
  it into `EXIT_UNRESOLVED` (5) with `vrg-repo-steering: <owner>/<repo>:
  timed out after <n>s`. The deadline stays below the hook registration's 30-second
  `timeout` (Task 5).

- [ ] **Step 1: Write the failing tests**, building tmp projects trees of
  real git repos (an origin URL set with `git remote add`, `origin/develop`
  made with `git update-ref`):
  `test_projects_root_from_main_clone`;
  `test_projects_root_from_worktree_launch` (`project_dir` inside a linked
  worktree of the session clone gives the same root);
  `test_projects_root_resolves_symlinked_launch_dir` (the cloud layout: a
  launch dir that is a symlink into another tree, the root being the
  target's grandparent);
  `test_rejects_unsafe_ref_components` (`../x`, `a/..`, `./b`, `a/b/c`,
  `a`, `a/`, `/b`);
  `test_task_clone_conventional_path`;
  `test_task_clone_wrong_origin_falls_back` (the conventional dir has another
  origin; the clone elsewhere under the root is found);
  `test_task_clone_missing`;
  `test_task_clone_two_clones_is_resolve_error` (two clones of the repo
  under the root, neither at the conventional path);
  `test_unreadable_origin_is_resolve_error` (a checkout under the root
  whose origin cannot be read); `test_not_fleet_without_vergil_toml`;
  `test_not_fleet_without_org_home`; `test_session_repo_prints_nothing`
  (even when its CLAUDE.md has no markers); `test_framed_block` (exact text
  above); `test_empty_own_text_prints_nothing`;
  `test_deadline_exits_failure` (a lookup stubbed to run a real `git`
  subprocess that sleeps past a 1-second `--deadline-seconds` exits 5 with
  the timed-out line, well before the sleep ends, and the child is gone). Command cases: exit 0
  framed, exit 0 empty, exit 3, exit 4 with the fix in its message, exit 5
  (including the two-clones case, whose stderr is the one-line form, with
  no traceback).
- [ ] **Step 2: Run them and see them fail.** The Task 2a command, same
  files; expected: the new cases fail.
- [ ] **Step 3: Implement** the functions and the mode, `--repo-root`/`--rev`
  and `--task-repo`/`--project-dir` being two mutually exclusive argparse
  groups (a mix is a usage error, exit 2).
- [ ] **Step 4: Run the tests again.** Expected: all pass, Task 2a's cases
  included.
- [ ] **Step 5: Refactor** with the tests green: the dispatch mode and Task 2a's revision mode share
  their framing and refusal paths, without changing behaviour. Run the tests
  again; expected: all pass.
- [ ] **Step 6: Live check** on the host, from the worktree:
  `uv run vrg-repo-steering --task-repo vergil-project/vergil-claude-plugin
  --project-dir <the .github main clone>`. It prints the plugin's framed
  steering, and with `--task-repo vergil-project/.github` it prints
  nothing. This step runs the built command against the host's real
  projects tree, which the container does not mount, so it runs on the
  host. It is not a linter, formatter or test: those still run through
  `vrg-container-run`.
- [ ] **Step 7:** `vrg-container-run -- vrg-validate` green; commit with
  `vrg-commit`.

### Task 3: `repo_steering` in the merge-review request (vergil-tooling)

Blocked by Task 2a. Spec §6.4.

**Files:**

- Modify: `src/vergil_tooling/lib/merge_review/request.py`
  (`read_engineering_principles` neighbour, `RequestFields`,
  `build_request`), `src/vergil_tooling/bin/vrg_merge_review_request.py`
  (the call beside `req.read_engineering_principles`, around line 297; the
  module docstring's field list)
- Test: `tests/vergil_tooling/test_merge_review_request.py`
- Docs: `docs/specs/merge-review-protocol.md` (a row after
  `engineering_principles`, around line 200)

**Interfaces:**

- Consumes: `repo_steering.own_steering_at(worktree, base_sha)` and its
  errors.
- Produces: the request field `repo_steering`: a string, the task repo's
  own steering at `base_sha` (raw text, not framed), `""` when it has none.
  It is always present, whatever repo the session started in. A missing
  CLAUDE.md or broken markers refuse the request (exit 1), naming
  `CLAUDE.md` at the base, as `engineering_principles` already does. The
  schema stays `merge-review-request/1`: the field is additive, and a
  reviewer that does not know it ignores it. Task 6 documents it for the
  reviewer.

- [ ] **Step 1: Write the failing tests:** a request built over a base whose
  CLAUDE.md has own text carries it in `repo_steering`; one with none
  carries `""`; a worktree edit to CLAUDE.md after the base does not change
  the field; a base with broken markers refuses with exit 1.
- [ ] **Step 2: Run them and see them fail.**
  Run: `vrg-container-run -- uv run pytest tests/vergil_tooling/test_merge_review_request.py`
- [ ] **Step 3: Implement** `read_repo_steering(worktree: Path, base_sha: str)
  -> str` in `request.py`, refusing as `read_engineering_principles` does,
  plus the `RequestFields.repo_steering: str` field and its key in
  `build_request`.
- [ ] **Step 4: Run the tests again.** Expected: all pass.
- [ ] **Step 5: Refactor** with the tests green: factor the refusal shape that
  `read_repo_steering` and `read_engineering_principles` share, without
  changing behaviour. Run the tests
  again; expected: all pass.
- [ ] **Step 6: Docs.** The protocol table's row states the field as above,
  and that `vrg-repo-steering --rev <base_sha>` prints the same text.
- [ ] **Step 7:** `vrg-container-run -- vrg-validate` green; commit with
  `vrg-commit`.

### Task 4: Batch task-run forms name their repo (vergil-claude-plugin)

Spec §6.3, "Finding the repo".

**Files:**

- Modify: `hooks/scripts/guard-task-dispatch.sh` (`FORM_BATCH`,
  `FORM_BATCH_NO_ID`, and the three deny messages that list the forms)
- Modify: `skills/epic-implement/SKILL.md` (the task-description table,
  around line 228, and its prose)
- Modify: `docs/site/docs/hooks/index.md` (the regex block, around lines
  355–360; the Agent row labels section's examples)
- Test: `hooks/tests/guard-task-dispatch.test.sh`,
  `hooks/tests/register.test.tsx`

**Interfaces:**

- Produces the batch forms, which Task 5 reads the repo from:
  - `Batch <id>/<id>… <owner>/<repo>#<N1> #<N2>…`, regex
    `^Batch [^ #][^ #]* [A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+#[0-9]+( #[0-9]+)*$`
  - `Batch <owner>/<repo>#<N1> #<N2>…`, regex
    `^Batch [A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+#[0-9]+( #[0-9]+)*$`

  The first member carries the full ref, which names the batch's one repo,
  and the rest keep bare refs. The old bare-only forms are no longer task-run
  forms: a description in them starts like a task run and is refused by the
  existing malformed-form rule, its message listing the new forms. The task
  forms are unchanged.

- [ ] **Step 1: Change the tests first.** In `guard-task-dispatch.test.sh`,
  the batch cases use the new forms (`Batch 6b/6c vergil-project/vergil-tooling#4917
  #4918`, `Batch vergil-project/vergil-tooling#5012 #5013`, and a one-member
  batch) and pass. `Batch #5012 #5013` and `Batch 6b #4917` are refused as
  malformed. An ID token holding `#` is not read as an ID. In
  `register.test.tsx`, the new batch form labels as
  `Batch 6b/6c (vergil-tooling#4917, #4918)`.
- [ ] **Step 2: Run them and see them fail.**
  Run: `vrg-container-run -- bash hooks/tests/guard-task-dispatch.test.sh`, and
  the plugin's TypeScript test command for `register.test.tsx` as
  `vrg-validate` runs it.
- [ ] **Step 3: Change the two regexes and the deny messages.** Change
  `register.tsx` only if its test fails.
- [ ] **Step 4: Run the tests again.** Same commands; expected: all pass.
- [ ] **Step 5: Refactor** with the tests green: the regexes and deny messages repeated across the
  forms, without changing behaviour. Run the tests
  again; expected: all pass.
- [ ] **Step 6: Change `epic-implement`'s table** (both batch rows and their
  examples) and its prose: a batch names its repo once, on the first
  member's ref. Then the hooks page's regex block and examples. Check
  `docs/site/docs/skills/index.md` for any statement of the batch form.
- [ ] **Step 7: The search.** `vrg-git grep -n -e 'Batch #' -e 'Batch( #' --
  . ':!CHANGELOG.md' ':!releases/'` prints only lines that are refused-form
  test cases.
- [ ] **Step 8:** `vrg-container-run -- vrg-validate` green; commit with
  `vrg-commit`.

### Task 5: The hook appends the steering (vergil-claude-plugin)

Blocked by Tasks 4 and 7. Spec §6.3, §7.

**Files:**

- Modify: `hooks/scripts/guard-task-dispatch.sh` (header comment; a steering
  step after every existing refusal)
- Modify: `hooks/hooks.json` (the `Agent` entry: `"timeout": 30`)
- Test: `hooks/tests/guard-task-dispatch.test.sh`
- Docs: `docs/site/docs/hooks/index.md` (the `guard-task-dispatch` section)

**Interfaces:**

- Consumes: Task 4's forms. Task 2b's command `vrg-repo-steering
  --task-repo <owner>/<repo> --project-dir "$CLAUDE_PROJECT_DIR"`, its exit
  0 with stdout the block to append (possibly empty), and any other exit a
  failure whose stderr is the reason.
- Produces: for a task run (any of the four forms) or a writer
  (`subagent_type` `vergil:implementer`), with non-empty steering, the
  output `{hookSpecificOutput: {hookEventName: "PreToolUse", updatedInput:
  (.tool_input + {prompt: (.tool_input.prompt + "\n\n" + $block)})}}`,
  built with `jq` from the hook input. With empty steering, no output (the
  dispatch passes unchanged).
- **No permission decision.** The output sets no `permissionDecision`, so
  the dispatch keeps the permission handling it would have had without the
  hook. If Claude Code applies `updatedInput` only together with a
  decision, the hook sets `"allow"`, and only after every refusal in the
  script has passed; the builder records that finding, with the Claude
  Code docs or the probe that showed it, in the PR, and Task 9 confirms
  which form the shipped hook uses.

The steering step, run only after every existing deny has passed:

- **The repo.** A task form's full ref, or a batch form's first full ref. For
  a writer, the description must match `^Write
  ([A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+)#[0-9]+( .*)?$`; any other writer
  description is denied, the reason naming the form. Every other dispatch
  exits 0 with no output, as today.
- **`CLAUDE_PROJECT_DIR`** unset or empty denies. `tool_input.prompt` that is
  not a string fails closed (`hook_input_fail_closed`).
- **The run.** The command runs in the foreground; its deadline is its own
  (Task 2b), so the hook starts no background process. The registration's
  `timeout` of 30 seconds stays above the command's 20-second deadline.
- **Any non-zero exit** denies: `cannot deliver the steering for <repo>:
  <stderr, first line>` (exit 127, the command missing, says so), the
  command's timed-out exit included.

- [ ] **Step 1: Write the failing tests**, putting a stub `vrg-repo-steering`
  first on `PATH`, which records its arguments and prints or exits as each
  case sets, with `CLAUDE_PROJECT_DIR` set:
  `task run gets the block appended` (prompt is the original, `\n\n`, the
  stub's text; no `permissionDecision` key, unless the builder's finding
  above requires `"allow"`); `batch run uses the first ref's repo`;
  `writer gets the block appended`; `escalated writer (model sonnet) gets it
  too`; `rewrite keeps every other field` (`description`, `subagent_type`,
  `model`, `run_in_background` and an unknown `extra` field are
  byte-identical); `session repo passes unchanged` (the stub prints
  nothing: no output); `explorer dispatch is untouched` (the stub is never
  called); `off-form writer description denied`; `stub exit 4 denies with
  its message`; `stub exit 5 denies with its message` (the timed-out line);
  `stub missing (exit 127) denies`; `CLAUDE_PROJECT_DIR unset denies`;
  `non-string prompt fails closed`; `existing refusal wins` (a task run
  sent to `general-purpose` is denied as before, and the stub is never
  called); `unmanaged cwd is a no-op`. The existing cases still pass.
- [ ] **Step 2: Run them and see them fail.**
  Run: `vrg-container-run -- bash hooks/tests/guard-task-dispatch.test.sh`
- [ ] **Step 3: Implement** the steering step and the registration
  `timeout`.
- [ ] **Step 4: Run the tests again.** Expected: all pass.
- [ ] **Step 5: Refactor** with the tests green: the regexes and deny messages repeated across the
  forms, and the duplicated `.tool_input` jq reads in
  `guard-task-dispatch.sh`, without changing behaviour. Run the tests
  again; expected: all pass.
- [ ] **Step 6: Docs.** The hooks page's section says what the hook now
  appends, to which dispatches, from which copy, and when it denies, and
  gives the 30-second timeout and the command's 20-second deadline.
- [ ] **Step 7:** `vrg-container-run -- vrg-validate` green; commit with
  `vrg-commit`.

### Task 6: The merge reviewer reads `repo_steering` (vergil-claude-plugin)

Blocked by Task 7. Spec §6.4.

**Files:**

- Modify: `agents/merge-reviewer.md` (the field list, around line 60; the
  scope rules, around line 139)
- Modify: `skills/merge-review/SKILL.md` (where it describes what the
  request carries)

**Interfaces:**

- Consumes: Task 3's `repo_steering` field.

- [ ] **Step 1: The field list.** Add `repo_steering`: the task repo's own
  CLAUDE.md steering at `base_sha`, outside the managed template; empty when
  the repo has none.
- [ ] **Step 2: The scope rule.** Beside "The principles are read only from
  `engineering_principles`": the change is also judged against
  `repo_steering`, the task repo's own rules. A departure from it is raised
  as a finding like a departure from the principles. Where it and the
  principles differ, `repo_steering` governs that repo's work, the more
  specific rule winning.
- [ ] **Step 3: The skill.** `merge-review`'s description of the request
  names `repo_steering` beside `engineering_principles`.
- [ ] **Step 4: The search.** `vrg-git grep -n engineering_principles --
  agents skills` shows `repo_steering` beside each hit that lists what the
  reviewer judges against, or the hit needs no change.
- [ ] **Step 5:** `vrg-container-run -- vrg-validate` green; commit with
  `vrg-commit`.

### Task 7: The tooling release carries the command (deployment, vergil-tooling)

Blocked by Tasks 2a, 2b and 3. Spec §6.6.

- **Intro:** confirm that the vergil-tooling release carries Tasks 2a, 2b and
  3, so the plugin's hook and reviewer can merge (Tasks 5 and 6 wait on this
  task). The release installs the tooling on the host that ran it and every
  running VM, so nothing is left over.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-tooling#<2a>`, `#<2b>` and `#<3>` each exit 0.
- **Procedure (agent-safe):** run the three release-record checks.
- **Acceptance:** all three exit 0.

### Task 8: The plugin release is loaded (deployment, vergil-claude-plugin)

Blocked by Tasks 4, 5 and 6. Spec §6.6.

- **Intro:** confirm that the vergil-claude-plugin release carries Tasks 4, 5
  and 6, and that every running session has loaded it, so dispatches carry
  the steering.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-claude-plugin#<4>`, `#<5>` and `#<6>` each exit 0.
- **Procedure (agent-safe):**
  1. The release-record checks above.
  2. `vrg-plugin-loaded --task vergil-project/vergil-claude-plugin#<5>`
     exits 0.
- **Human-run steps:** `/reload-plugins` in every running Claude Code
  session, on every box, before step 2.
- **Acceptance:** every release-record check passes and `vrg-plugin-loaded`
  exits 0.

### Task 9: Steering reaches live agents (validation, vergil-tooling)

Blocked by Task 8. Spec §6.6. Filed in vergil-tooling, so its own task run is
a hooked dispatch on a member repo.

- **Intro:** confirm on a live run that a task run, a writer and a
  merge-review request for a vergil-tooling task carry vergil-tooling's own
  steering, and that a repo without template markers is refused.
- **Preconditions:** Task 8 is closed as completed. This run was dispatched
  by `epic-implement` as a task run (`Task 9 vergil-project/vergil-tooling#<9>`)
  from a session started in `vergil-project/.github`.
- **Procedure:**
  1. Print the expected text: `vrg-repo-steering --task-repo
     vergil-project/vergil-tooling --project-dir <the .github main clone>`
     into a scratch file.
  2. **The task run.** Under `~/.claude/projects/*/*/subagents/`, find the
     `agent-*.jsonl` transcript whose first record's message is this run's
     prompt (it names `vergil-project/vergil-tooling#<9>`). That message
     contains the scratch file's text exactly.
  3. **A writer.** Dispatch one `vergil:implementer`, with no model and
     `description: "Write vergil-project/vergil-tooling#<9>"`, and a prompt
     telling it to change nothing and reply only with the line of its
     prompt that starts `## Steering for`. The reply is that heading for
     `vergil-project/vergil-tooling`, and its transcript's first message
     contains the scratch file's text, as in step 2.
  4. **A merge-review request.** In the vergil-tooling main clone, make
     `.worktrees/issue-<9>-steering-probe` on `feature/<9>-steering-probe`
     from `origin/develop`. Commit one docs-only line, run
     `vrg-container-run -- vrg-validate`, then `vrg-merge-review-request
     --issue vergil-project/vergil-tooling#<9> --base origin/develop --step
     review`. `jq -r .repo_steering <printed path>` equals
     `vrg-repo-steering --repo-root <worktree> --rev <its base_sha>`. Then
     remove the request's private directory, the worktree and the branch,
     which was never pushed. A refusal of `vrg-merge-review-request` for a
     reason other than steering stops the run for the human.
  5. **A refusal.** If a catch-up issue (below) is still open for a repo
     whose main clone is on this box, `vrg-repo-steering --task-repo <that
     repo> --project-dir <the .github main clone>` exits 4, naming its
     `CLAUDE.md` and the fix. With none open, record that this step was
     skipped and why.
  6. **The decision form.** Read the installed hook script under the
     loaded plugin root and record whether its steering output sets
     `permissionDecision`. If it sets `"allow"`, confirm in the same script
     that the line producing it is reached only after every refusal.
- **Acceptance:** steps 2, 3 and 4 show the exact text, step 5 exits 4 or
  is recorded as skipped with its reason, and step 6 records the form (no
  decision, or `"allow"` reached only after every refusal). No probe branch
  is left behind.

### Documentation review (bookend, vergil-tooling)

Blocked by Task 8. Spec §6.5. Title `Documentation review:
fleet-steering-home`. A sweep that covers:

- `docs/site/docs/guides/claude-config-ownership.md` (vergil-tooling): how a
  member repo's own CLAUDE.md text now reaches agents (the hook for task runs
  and writers, `repo_steering` for merge review, merged text only). Also
  that out-of-band work (ad-hoc work, and a skill run directly in the main
  session on a member-repo task) and coordinated-release runs do not get it,
  and that a repo without template markers has its dispatches refused.
- `skills/steering-audit/SKILL.md` (vergil-claude-plugin, a spawned sibling
  task): a review of a repo's CLAUDE.md knows its own text is delivered this
  way.
- Anything Tasks 4–6 left in the plugin's site docs, and the tooling
  reference pages Tasks 2a–3 touched.

### Retrospective (bookend, .github)

Title `Retrospective: fleet-steering-home`, written with
`epic-retrospective`, blocked by every other task.

## Catch-up issues (outside the epic)

Spec §4 (orgs not actively developed). One issue in each managed repo whose
merged CLAUDE.md lacks the template markers, filed at `file-tasks` under the
repo's ad-hoc epic (`vrg-issue-create --epic adhoc --repo <repo>`). They are
not tasks of this epic and carry no `Plan task:` key. Repos, checked on
2026-12-02 against `origin/develop` (`mq-rest-admin-ruby` and
`mq-rest-admin-java` are archived, so they take no issue and are left out):

- `mq-rest-admin-project/mq-rest-admin-common`
- `mq-rest-admin-project/mq-rest-admin-dev-environment`
- `mq-rest-admin-project/mq-rest-admin-go`
- `mq-rest-admin-project/mq-rest-admin-python`
- `mq-rest-admin-project/mq-rest-admin-rust`
- `diogenes-project/diogenes`
- `mq-rest-admin-project/.github`
- `diogenes-project/.github`
- `vergils-nemesis/.github`

Title: `Bring CLAUDE.md in line with the managed template`. Body: the
repo's CLAUDE.md has no template markers. Once the plugin release of epic
vergil-project/.github#1985 is loaded, task runs and writers dispatched for
this repo are refused until it has them. The fix is the template sync or the
config audit's fix (`vrg-github-repo-config`), then a fetch of the repo's
main clone on each box that dispatches its tasks, since the hook reads
`origin/develop` as it stands. The work is out of band, not a task run.

**Filing without duplicates.** These are invisible to the keyed-filing
listing, so before filing each, list the repo's issues with that exact title
(`vrg-gh issue list --repo <repo> --state all --search 'in:title "Bring
CLAUDE.md in line with the managed template"' --json number,title`) and file
only when none matches exactly. Name every ref, filed or found, in the
`file-tasks` progress comment.
