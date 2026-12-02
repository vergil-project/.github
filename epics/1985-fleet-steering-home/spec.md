# A home for fleet steering that loads — design

- **Epic:** vergil-project/.github#1985
- **Planning issue:** vergil-project/.github#1984 (review history is in its comments)
- **Status:** approved

## 1. Intent

Make each member repo's own CLAUDE.md steering reach the agents that work in
that repo. A plugin hook on the `Agent` tool appends the task repo's own
steering to the prompt of every task-run and writer dispatch, and the merge
review request file carries the same text to the merge reviewer. The
CLAUDE.md files, the managed template and its sync stay as they are.

## 2. Why

Fleet sessions belong to an org, not a repo. The human starts a session in
the org's `.github` repo and drives epics with `epic-create` and
`epic-implement`. The epics usually span repos, and agents run
`issue-implement`, `issue-validate` and `issue-deploy` for each task. Nobody
has run `issue-implement` by hand inside a member repo for well over a month.

Claude Code loads the CLAUDE.md files in the launch directory and the
directories above it, and loads the files in subdirectories of the launch
directory on demand
([memory.md](https://code.claude.com/docs/en/memory.md)). A sibling repo such
as `../vergil-tooling` is neither, so its CLAUDE.md never loads. In the
session of epic #1928 on 2026-12-02, all eight sub-agents that worked in
vergil-tooling and vergil-claude-plugin worktrees loaded only `.github`'s
CLAUDE.md.

About 360 lines of repo-specific steering across 14 repos therefore reach no
agent. The planning issue holds the inventory. No failure has been traced to
this yet, but each rule was written to prevent a problem, and the steering
review of epic #558 kept each one on purpose. A reader of a repo's CLAUDE.md
believes the rules there are in force. Today they are not, and this epic
makes them so.

## 3. Goals

- Every task run (`Task …` and `Batch …` dispatches of `vergil:task-runner`)
  starts with its task repo's own steering in its prompt.
- Every writer dispatch (`vergil:implementer`) starts with the same.
- Every merge review reads the task repo's own steering from its request
  file, beside the engineering principles.
- Delivery is mechanical: code puts the text in front of the agent, and no
  agent decides whether to read it.
- A dispatch whose steering cannot be delivered is refused, with the reason.

## 4. Non-goals

- **Ad-hoc work** outside the skills, in the main session, is not covered. It
  runs outside the tooling and behaves differently by nature.
- **The CLAUDE.md files, the template, the nightly sync and the config audit**
  are unchanged. Factoring the template out is later work.
- **Cloud VMs.** Their clone layout (repos under `/vergil/projects`, a
  symlink at the host path) is not changed here. A separate intake item
  proposes keeping the full clone collection at the configured projects root
  on cloud VMs, so paths match local VMs.
- **Engineering principles.** Merge review reads them from the task repo's
  CLAUDE.md template region today. Moving them to one published file is a
  separate intake item.
- **A parent-directory CLAUDE.md** (a fleet file above the clones) was
  considered and rejected: it needs install, update and drift machinery on
  the host and every VM.

## 5. Anti-goals

- A dispatch that silently goes ahead without the steering. Failure is loud.
- Prose that only tells an agent to read a file. That is the delivery this
  epic replaces.
- Loading the template region a second time. `.github`'s CLAUDE.md already
  loads it, so the text injected is the repo's own text only.

## 6. Approach

### 6.1 Approaches considered

- **A. A skill step that tells the agent to read the file.** Smallest change,
  but it works only when the agent chooses to, as the memory docs warn.
  Rejected.
- **B. A tooling command whose output the skills paste into briefs.** The
  merge review request file is built by code, so the reviewer is covered,
  but the task-run driver and the writer brief still depend on an agent
  following prose. Kept only for the merge reviewer.
- **C. A `PreToolUse` hook on `Agent` that rewrites the dispatch prompt.**
  Code runs on every dispatch and appends the text. **Chosen,** with B's
  request-file field for the merge reviewer.
- **`SubagentStart` with `additionalContext`.** Delivers context, but its
  input carries no prompt or description, so it cannot tell which repo a
  sub-agent is for. Rejected.
- **`CLAUDE.local.md` for the repo's own text.** Documented as personal and
  git-ignored, and it loads by the same rule as CLAUDE.md, so it fixes
  nothing. Rejected.

A throwaway test on Claude Code 2.1.330 on 2026-12-02 confirmed both hook
mechanisms: a `PreToolUse` hook on `Agent` returning `updatedInput` with
`permissionDecision: "allow"` appended a line the sub-agent saw, and a
`SubagentStart` hook's `additionalContext` reached the sub-agent too. The
`PreToolUse` input held `tool_input.description` and `tool_input.prompt`; the
`SubagentStart` input held only `agent_id`, `agent_type`, `cwd` and session
fields.

### 6.2 vergil-tooling: the repo's own steering

A command (name left to the builder, for example `vrg-repo-steering`) prints a
repo's own steering: its CLAUDE.md with the template region cut out, using the
marker parser `repo_config.py` already has (`CLAUDE_MD_MARKER_BEGIN` and
`_END`).

- **Source:** a path to a checkout (a worktree), reading its working tree,
  or a repo and a revision (`origin/develop` in the repo's main clone,
  `<projects dir>/<owner>/<repo>`), reading the committed file.
- **Exits:** distinct exit codes for success (text printed, possibly empty),
  a missing CLAUDE.md, broken or missing markers, and a read failure, each
  failure with a message naming the file and the cause.
- **Empty is success.** A repo with nothing outside the template (the
  fixtures, roughly) prints nothing and exits 0.
- **Repo-only header.** The standard three-line header the template puts
  above the region, and blank lines, are not counted as own text. The
  builder decides how exactly to recognise it.

### 6.3 vergil-claude-plugin: the dispatch hook

A `PreToolUse` hook on `Agent` (a new script, or an extension of
`guard-task-dispatch.sh`, the builder's call) appends the repo's own steering
to the dispatch prompt and returns the whole input with `updatedInput` and
`permissionDecision: "allow"`.

- **Which dispatches.** Task runs (`vergil:task-runner`, every task-run form)
  and writer dispatches (`vergil:implementer`, description
  `Write <owner>/<repo>#<N>`). Every other dispatch passes unchanged.
- **Finding the repo.** From the full issue ref in the description
  (`Task … <owner>/<repo>#<N>`, `Write <owner>/<repo>#<N>`). The batch forms
  today carry only bare `#<N>` refs, so the hook cannot find their repo from
  the description. The plan changes the batch forms to name the repo
  (in `epic-implement` and `guard-task-dispatch.sh` together), or finds the
  repo another mechanical way; either way, every task-run form must yield
  its repo.
- **Which copy.**
  - A writer gets its worktree's copy, the branch it is writing. The
    worktree path is in the writer's prompt, as `issue-implement` requires.
  - A task run gets the repo's `origin/develop` copy from its main clone,
    because its worktree may not exist yet. Whether the hook fetches first
    is the builder's call; the file changes rarely.
- **The session's own repo is skipped.** When the task repo is the repo the
  session started in, its CLAUDE.md is already loaded and the hook adds
  nothing. This works the same in every org.
- **Framing.** The text is appended under a heading that names the repo and
  the source (for example `## Steering for vergil-project/vergil-tooling
  (its CLAUDE.md, outside the managed template)`), with one line saying these
  rules apply to work in that repo, in addition to the session's CLAUDE.md,
  and govern that repo's work where the two differ, the more specific rule
  winning, as Claude Code orders its own CLAUDE.md files.
- **Fail closed.** If the repo cannot be found from a dispatch that needs it,
  or the command exits with a failure, the hook denies the dispatch with a
  reason naming the repo, the file and the cause. Unparseable hook input
  fails closed, as the existing hooks do.
- **Gated** on managed-repo detection, like the other hooks.
- **Re-dispatch.** A re-dispatched or escalated writer (`model: "sonnet"`)
  passes through the same hook and gets the text again.

### 6.4 vergil-tooling and vergil-claude-plugin: merge review

The merge reviewer's prompt is one line, the request file's path, so the hook
leaves it alone. `vrg-merge-review-request` adds the task repo's own steering
to the request file, read from the worktree at the base revision, the same
way it reads the engineering principles. The `vergil:merge-reviewer`
definition and the merge-review skill say the reviewer judges the change
against it too. A change in `.github`, the session's own repo, carries empty
steering.

### 6.5 Docs

The documentation review covers:

- the Claude config ownership guide (`claude-config-ownership.md`), which
  must say how member repos' own text now reaches agents and that ad-hoc
  work does not get it;
- the `steering-audit` skill, so a review of a repo's CLAUDE.md knows its own
  text is delivered this way;
- the plugin's hook documentation, for the new hook.

### 6.6 Release and validation

The hook depends on the tooling command, so the vergil-tooling release goes
first, then the vergil-claude-plugin release. A validation after both runs a
real task run and writer dispatch on a member repo and confirms from their
transcripts that each sub-agent's prompt held that repo's steering, and that
a merge review's request file held it.

## 7. Constraints

- The hook's whole-input replacement must keep every field of the original
  `tool_input` (`description`, `subagent_type`, `model`,
  `run_in_background` and any others), changing only `prompt`.
- The hook must not weaken `guard-task-dispatch.sh`'s refusals. A dispatch
  that guard denies stays denied.
- Machine-readable output and exit codes, per the engineering principles. The
  hook calls the tooling command and reads its exit code, never parses prose.
- Hook ordering: Claude Code runs matching hooks in parallel, so the deny
  guard and the rewrite must not depend on each other's output. Combining them
  in one script avoids the question; the builder decides.
- Works on host and local VMs alike: both see the clones at the same path.

## 8. Left to the builder

- The tooling command's name, flags and exact exit codes.
- How the three-line header above the template is recognised.
- Whether the hook is a new script or part of `guard-task-dispatch.sh`.
- The new batch description form, or another mechanical way to find a
  batch's repo.
- Whether the task-run read fetches `origin` first.
- The exact heading and wording of the framing.
