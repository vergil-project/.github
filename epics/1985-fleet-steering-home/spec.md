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
  on a member-repo task starts with its task repo's own steering in its
  prompt.
- Every writer dispatch (`vergil:implementer`) starts with the same.
- Every merge review reads the task repo's own steering from its request
  file, beside the engineering principles.
- Delivery is mechanical: code puts the text in front of the agent, and no
  agent decides whether to read it.
- A dispatch whose steering cannot be delivered is refused, with the reason.

## 4. Non-goals

- **Work outside the production workflow is not supported.** The design
  covers the primary way agents use the tooling: `epic-implement` task runs,
  their writers and their merge reviews. Anything out of band is a corner
  case, stated as unsupported: ad-hoc work in the main session, and a skill
  run directly in the main session on a member-repo task (`issue-implement`
  or a standalone `pr-repair`, say), whose driver gets no steering. Out-of-band
  work already runs under both human and agent scrutiny, which handles its
  edge cases. The steering is a set of per-repo refinements, and no failure
  has been traced to its absence, so it must count in the production
  workflow, not everywhere.
- **Coordinated-release runs** get no member-repo steering. Their task lives
  in `.github`, the session's own repo, so the hook adds nothing. Each member
  PR was written and reviewed with its repo's steering before the release
  run, which only submits the PRs and hands the releases to the human, and no
  repo's own text governs submitting or releasing.
- **Orgs not actively developed.** The design targets the orgs under active
  development: `vergil-project`, `logical-minds-foundry` and
  `vergils-nemesis`, whose managed repos carry the template markers, except
  `vergils-nemesis/.github`. Managed repos whose CLAUDE.md lacks them (on
  2026-12-02, five unarchived `mq-rest-admin-project` repos, `diogenes-project/diogenes`
  and the `.github` repos of `mq-rest-admin-project`, `diogenes-project` and
  `vergils-nemesis`) are out of scope, and their dispatches are refused until
  they catch up; none has seen work in months. The plan files one catch-up
  issue in each such repo, under its ad-hoc epic, and nothing more is done
  for them here.
- **The CLAUDE.md files, the template, the nightly sync and the config audit**
  are unchanged. Factoring the template out is later work.
- **The cloud VM clone layout.** Repos under `/vergil/projects`, with a
  symlink at the host path, is not changed here. A separate intake item
  proposes keeping the full clone collection at the configured projects root
  on cloud VMs, so paths match local VMs. The feature itself must work on
  cloud VMs with today's layout, and keep working after that change.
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

- **Source:** always a committed file, never a working tree: a clone and a
  revision (`origin/develop` in the repo's main clone, found as §6.3 says,
  for the hook; the base revision in the task worktree, for merge review).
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
to the dispatch prompt and returns the whole input with `updatedInput`. It
sets no `permissionDecision` unless Claude Code applies `updatedInput` only
with one, and then `"allow"` only after every refusal has passed.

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
- **Finding the projects root.** The hook takes the session's launch
  directory from `CLAUDE_PROJECT_DIR`, never from the hook input's `cwd`,
  which follows the session's `cd`, and passes it to the tooling command.
  One rule on every platform, with no human input: the projects root is the
  grandparent of the session repo's main clone, taken as a physical path
  with symlinks resolved, the way
  `default_repo_roots` already derives it on a local VM. On the host and a
  local VM that is the projects directory itself. On a cloud VM the session
  starts at a host-style path that is a symlink to
  `/vergil/projects/<org>/<repo>`, so the rule lands on `/vergil/projects`,
  where every clone lives; it keeps working unchanged once the cloud layout
  holds the whole clone collection at the projects root. It derives the root
  only from the directory the hook passes, never from `default_repo_roots`,
  which has no default on the physical host. A proxy task in another org
  sits under the same root.
- **Finding the main clone.** The tooling command identifies the main clone
  only by its origin. It looks first at the conventional
  `<projects root>/<owner>/<repo>`, taking `<owner>` and `<repo>` from the
  ref only once each is checked to be a single plain path component (never
  `.`, `..` or one containing `/`), and accepts it only if its origin is
  that repo. Otherwise it falls back to the clone matching
  `repo_owner/clones.py` already has, so the matching lives in one place.
- **Fleet repos only.** The command reads steering only from a fleet repo:
  one whose `vergil.toml` is present at the revision read, in an org whose
  `.github` main clone is present under the projects root. The check is
  local, with no network call. Any other repo, and a root or clone that
  cannot be found or confirmed, refuses the dispatch with that reason.
- **Which copy: reviewed, merged text only.** Task runs and writers alike get
  the repo's `origin/develop` copy from its main clone, never a worktree's.
  Steering comes only from text that has been reviewed and merged: a
  branch's own CLAUDE.md edits are work in progress, and a failed writer's
  uncommitted changes, which escalation keeps, must never reach the next
  writer as binding rules. Reading no worktree also means the hook needs no
  worktree path, and a task that edits CLAUDE.md cannot block its own
  dispatch with half-edited markers. The hook never fetches: it reads the
  main clone's `origin/develop` as it stands, so it needs no network and has
  no fetch failure to handle. A command that only reads does not refresh the
  clone as a side effect. Routine operations keep each main clone's
  `develop` closely synced, and the steering is low-churn guidance, not a
  rule that must take effect the moment it merges. A steering change that
  must take effect at once is pushed through synchronously, as part of the
  epic that needs it.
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
- **A repo without template markers is refused.** A managed repo whose
  merged CLAUDE.md is missing, or lacks its template markers or has them
  broken, has a configuration defect, which merge review already refuses.
  The hook refuses its task runs and writers too, never treating the repo as
  having no own steering. The refusal names the fix: bring the repo's
  CLAUDE.md in line with the template (the template sync, or the config
  audit's fix). That repair is out-of-band work, not a task run.
- **Gated** on managed-repo detection, like the other hooks.
- **Re-dispatch.** A re-dispatched or escalated writer (`model: "sonnet"`)
  passes through the same hook and gets the same merged text again.

### 6.4 vergil-tooling and vergil-claude-plugin: merge review

The merge reviewer's prompt is one line, the request file's path, so the hook
leaves it alone. `vrg-merge-review-request` adds the task repo's own steering
to the request file, read from the worktree at the base revision, the same
way it reads the engineering principles. The base revision is the merged
text the branch is judged against, so the reviewer, like the writer, sees
only reviewed steering; the two copies differ only if CLAUDE.md changes on
`develop` mid-task, which is harmless. The `vergil:merge-reviewer`
definition and the merge-review skill say the reviewer judges the change
against it too. The tool always includes the task repo's own text, whatever
repo the session started in: for a change in `.github` that repeats text the
reviewer already has loaded, which is harmless, and the tool needs no
knowledge of the session.

### 6.5 Docs

The documentation review covers:

- the Claude config ownership guide (`claude-config-ownership.md`), which
  must say how member repos' own text now reaches agents, and that
  out-of-band work (ad-hoc work, and a skill run directly in the main
  session on a member-repo task) and coordinated-release runs do not get it;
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
- Works on the host, local VMs and cloud VMs alike, with the one projects-root
  rule of §6.3 on each.
- Bounded run time. The hook sets an explicit `timeout` in its hook
  registration, and the tooling command the hook runs enforces its own
  deadline below that timeout, exiting with a failure when the deadline
  passes, so the hook denies the dispatch. Claude Code lets a tool call go
  ahead when a hook times out or exits with an unexpected code, so only the
  command's own deadline keeps a slow run failing closed.

## 8. Left to the builder

- The tooling command's name, flags and exact exit codes.
- How the three-line header above the template is recognised.
- Whether the hook is a new script or part of `guard-task-dispatch.sh`.
- The new batch description form, or another mechanical way to find a
  batch's repo.
- The exact heading and wording of the framing.
