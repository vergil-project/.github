# An epic-rebase skill for stale specs and plans — design

- **Epic:** vergil-project/.github#1952
- **Planning issue:** vergil-project/.github#1645 (review history is in its comments)
- **Status:** approved

## 1. Intent

Give the fleet a defined, repeatable way to bring a stale epic's spec and plan
up to date with the current state of the ecosystem. A new user-run skill,
`epic-rebase`, treats the spec and plan as a set of intended changes made
against an old baseline. It finds what has landed since that baseline, decides
how the spec, the plan and the epic's open tasks must change in response,
and puts those changes through the same human-gated review rounds that
`epic-create` uses. When to rebase is the human's call: nothing checks an
epic's age or prompts for a rebase.

## 2. Why

An epic is sometimes fully specced and planned, then left unbuilt while
priorities shift. Its spec and plan then describe Vergil as it stood when they
were written. The fleet has rebased four such epics by hand, each with a
prompt typed afresh and a process improvised for the occasion:

| Epic | Rebase task | Docs PR | What moved underneath it |
|---|---|---|---|
| vergil-project/.github#213 | vergil-project/.github#528 | vergil-project/.github#529 | Epic vergil-project/.github#407 delivered most of the first stage |
| vergil-project/.github#1384 | vergil-project/.github#1551 | vergil-project/.github#1554 | The trust layer, hoshin's security signals, release records |
| vergil-project/.github#1609 | vergil-project/.github#1644 | vergil-project/.github#1646 | Epic vergil-project/.github#1384 (agents submit their own PRs) |
| vergil-project/.github#1581 | vergil-project/.github#1875 | vergil-project/.github#1876 | Epic vergil-project/.github#1384 and smaller changes |

They share a shape that no document defines:

- the rebase is a task under the epic, homed in `.github`, closed by a docs PR;
- the spec and plan are edited in place, and the plan records the rebase in
  its `## Evolution during execution` log;
- the epic body and the open task bodies are edited to match, outside the PR,
  and some tasks are closed as superseded or replaced by new ones;
- each ran before any implementation task had started;
- each was triggered by another epic landing that changed a premise, never by
  elapsed time alone;
- none ran a review round, so the rebased documents went unreviewed.

The planning queue is about to be worked down: many planning items will be
expanded into planned epics, which then wait until they can be built. So
rebases are expected to become routine, often run on an epic just before its
implementation starts.

## 3. Goals

1. A user-run skill, `/vergil:epic-rebase <epic-ref>`, in
   vergil-project/vergil-claude-plugin. The human decides when to run it.
2. A rebase that finds nothing relevant costs little: a change list, one
   comment on the epic, and no issue, worktree, review round or PR.
3. A rebase that finds something produces an updated spec and plan, reviewed
   in human-gated rounds under the paad review doctrine, and an epic body and
   open tasks that match them.
4. A rebase can run on a partly built epic. Keeping it away from tasks in
   flight is the human's judgment, not a mechanism.

## 4. Non-goals

- A `vrg-checkpoint` stage list for `epic-rebase`. A resumed run finds where
  it stopped from the rebase task (§6.10). Revisit only if use shows it is
  needed.
- Detecting in-flight work. Neither the skill nor `epic-implement` checks
  whether a task is being built; the skill tells the human that a rebase must
  not touch one (§6.1), and the rest is the human's call.
- Any trigger or reminder. No skill checks an epic's age or suggests a
  rebase: the human chooses when to run one, and an out-of-date plan shows
  itself early in implementation, when the code no longer matches it.
- Rebasing a planning item, or a spec and plan that are not yet published.
  Those are still inside `epic-create`.

## 5. Anti-goals

- A process about as heavy as `epic-create`. A rebase works from the
  differences, not from a fresh design; a skill that rebuilds the spec from
  scratch, or adds stages beyond those below, has failed.

## 6. Approach

The skill is a new skill in vergil-claude-plugin, alongside
`epic-retrospective`, not a mode of `epic-create`. `epic-create` is built
around a planning issue and its stage checklist, neither of which a rebase
has, and a mode would add an exception to most of its rules. Extending the
documentation-review or retrospective machinery was ruled out too: both look
back at finished work, and a rebase looks forward from a stale plan.

For its review rounds the skill links to the paad review doctrine rather than
restating it, as `epic-create` does.

### 6.1 Preflight

1. Confirm the USER agent (`vrg-whoami --mode` prints `user`).
2. Classify the epic from its own state and labels, with the label tests
   the skills already make (`vrg-epic-parent` classifies a task's epic, not
   an epic ref): it must be an open development epic. Refuse a queue epic
   (intake, planning, deferred), an
   ad-hoc epic, a proxy epic (rebase its primary instead) and a non-epic, each
   with a message saying why. Refuse, too, an epic whose spec and plan are
   not at `epics/<N>-<slug>/spec.md` and `plan.md` with the current header
   (a `Planning issue` line and a `Status` line, doctrine §2.8): such an epic
   is too old to rebase, and the message recommends planning it again from
   scratch with `epic-create`.
3. Read the epic body and every task through the trust layer
   (`vrg-issue-read`). An untrusted body or a read failure stops the run for
   the human.
4. **Security stop.** If the epic or any of its tasks carries the `security`
   label, stop and hand the run to the human. The first version does not
   apply `epic-create`'s public-wording rule.
5. **An open rebase task.** A rebase task is identified by its
   `Rebase task: <YYYY-MM-DD>` body line (§6.5), never by its title. If the
   epic has an open one, the run resumes it (§6.10) rather than starting a
   new rebase; if it has more than one open, the run stops for the human.
   Rebase tasks, open or closed, are left out of the sort below
   and of every task change.
6. **Sort the tasks** (from `vrg-epic-audit --epic <ref>`, which includes the
   tasks of every proxy epic):
   - **Closed:** history. Never edited or reopened. The spec and plan may be
     corrected to describe what such a task shipped, but the task is not
     touched.
   - **Open:** free to rewrite, close as superseded or replace.

   The documentation task and the closing bookends are sorted like any other
   task; on an unstarted epic only the documentation task is closed.
7. **The in-flight warning.** The skill lists the open tasks and tells the
   human that a rebase must not touch a task someone is building, and asks
   them to confirm before it goes on. It checks nothing itself: if a task was
   in flight, the human lets it land first or accepts the consequence. The
   warning also tells the human not to run `epic-implement` on the epic
   until the rebase's docs PR merges, since the task bodies change before
   `develop`'s plan does (§6.8); nothing enforces it.

### 6.2 The baseline

The baseline is the moment the epic's spec and plan were last brought up to
date as a whole: the latest of

- the `closedAt` of the epic's documentation task, closed as completed (its
  docs PR merged). The documentation task is the one the latest trusted
  `Docs task:` marker on the epic's planning issue names (the issue the epic
  body's `Planning:` line names); if that does not resolve, the run stops
  for the human;
- the `closedAt` of any rebase task of the epic (§6.5), closed as completed;
  and
- the `created_at` of the latest trusted `Rebase check` comment on the epic
  (§6.4).

Each is a timestamp from issue state or a trusted comment, and "since the
baseline" means after that timestamp. Dates written in comment text are for
people only. Any other change to the
spec or plan (a fleet-wide wording sweep, an Evolution entry added during
execution, a small amendment) does not move the baseline: nobody re-checked
the epic's premises against the ecosystem.

### 6.3 The change list

The agent lists what has landed since the baseline that could bear on the
epic:

- epics closed since the baseline in the epic's org (their titles and
  retrospectives);
- PRs merged since the baseline in each repo the spec and plan name;
- changes to the tools and skills the spec and plan depend on (commands,
  flags, skill steps, conventions), found through the PRs merged in the
  repos that ship them, vergil-tooling for `vrg-*` commands and
  vergil-claude-plugin for skills, even when the documents do not name
  those repos.

Every item is read through the trust layer (§7): an item from an untrusted
identity stops the run for the human rather than being counted or left out
silently.

Each item gets exactly one verdict:

| Verdict | Meaning |
|---|---|
| no effect | Nothing in the spec, plan or tasks depends on it. |
| wording | A name, path, flag or reference is stale; the design is unchanged. |
| premise | A premise of the design changed: a step, task or constraint must change. |
| done elsewhere | Work the plan calls for has already shipped elsewhere. |

The list is the rebase's evidence. It names each item by ref (issue, PR or
commit), so the human and the reviewers can check it.

### 6.4 The quick exit

If every item is `no effect`, the run shows the human the change list and
its verdicts, and only once the human confirms them posts one comment on the
epic and stops. If the human disputes a verdict, the item takes the verdict
the human gives, and the run goes on to the rebase task (§6.5). Its first line is `Rebase check <YYYY-MM-DD>: nothing since
<baseline> affects this epic.`, followed by the change list. It files no
task, makes no worktree, runs no round and opens no PR. The comment is the
next baseline (§6.2).

### 6.5 The rebase task

Otherwise the run files a rebase task under the epic in its home `.github`:
`vrg-issue-create --epic <home>#<N> --repo <home> --title "Rebase: <slug>
(<YYYY-MM-DD>)" --body-file <tmp>`, whose body states the scope (rebase the
spec, plan, epic body and open task bodies of the epic onto the changes
in its change list) and carries a `Rebase task: <YYYY-MM-DD>` line, alone on
its line, by which the skill finds it (§6.1, §6.2, §6.10). It makes the
task's worktree under the worktree convention and posts the change list as
the task's first progress comment. The rebase task carries no `Plan task:`
key: it is not a plan task.

### 6.6 The draft

On the rebase task's worktree the agent:

- edits `spec.md` and `plan.md` in place for every `wording`, `premise` and
  `done elsewhere` item. This holds on a partly built epic too:
  `epic-rebase` is the one sanctioned exception to `epic-implement`'s rule
  that a plan's task list is not rewritten once its first task ships
  (§6.11). The text it replaces stays in git history;
- adds an entry to the plan's `## Evolution during execution` log (creating
  the section if the plan has none), dated, naming the rebase task and
  summarising what changed and why. On a partly built epic the entry also
  names every plan task whose text the rebase rewrote, so the gap between
  the shipped tasks and the plan stays explained for `epic-retrospective`.
  A release or human-run deployment task the rebase adds is named in the
  entry as a reset point, as `epic-implement` already reads such entries;
- adds a `Rebase task: <ref> (review history is in its comments)` line to
  the header of the spec and of the plan, below the `Planning issue` line
  and any earlier rebase's line, and sets their `Status` to
  `in design review` until the end of the rounds (§6.8), where it returns to
  `approved`;
- drafts the **task changes**: each open task to rewrite (and how),
  each to close as superseded (and by what), and each new task to file (its
  repo, title, plan task ID and `Blocked-by:` refs). New tasks follow
  `epic-create`'s task-sizing and placement rules, including proxy epics for
  another org. The list is posted as a progress comment on the rebase task,
  never committed.

The Evolution entry cites its authority, as epic
vergil-project/.github#1919 requires of every entry: the rebase task and the
human's design approval on the epic (§6.8). The spec and plan otherwise
follow the doctrine's no-review-history rule: the entry records what changed
and on whose authority, never which round or finding changed it. The draft is committed as an ordinary commit, and the human reviews it
and the task changes before any round runs. The human's edits are committed
as an ordinary commit.

### 6.7 Review rounds

Three stages, as `epic-create` runs them: spec pushback, plan pushback, then
alignment, each made of rounds, the human deciding every round and every
stage stop. The rounds follow the paad review doctrine, and its reviewer
prompt's reality check already tells the reviewer to read the recent
`origin/develop` history of the repos the documents name, which is the
staleness check itself. A stage may stop after one round. When every item in
the change list that is not `no effect` is `wording`, the human may skip the
review stages; the merge review and the design approval (§6.8) still run.

Three steps of `epic-create`'s rounds do not carry over, because a rebase
edits no issue before the design approval and has no stage checklist (§4):

- no epic body sync after a round that changed the spec or plan; the sync
  runs once, in the apply step (§6.8 step 4);
- the round comment goes on the rebase task, not the planning issue;
- no checkpoint pause, `vrg-checkpoint status` or stage tick: a resumed run
  finds where it stopped as §6.10 says.

The one change to the doctrine is where the record lives. The doctrine today names the
planning issue as the issue that holds the round comments, keys the state
directory, is barred from the reviewer, is named in every spec and plan
header as the home of the review history (§2.8), is the issue an accepted
security finding's advisory is attached to and handed on from (§2.7), and is
the permanent record of the design review (§2.9). It is generalised to the
**tracking issue**:
the planning issue for `epic-create`, the rebase task for `epic-rebase`. The
§2.8 header rule gains the `Rebase task:` line and the `in design review`
status of §6.6. The reviewer prompt's `{{ISSUE_REF}}`, the issue the
reviewer must not read, becomes a list: every tracking issue of the epic, so
for a rebase the epic's planning issue, every earlier rebase task and the
current one. Classification (doctrine §1.2) reads the same list: a finding
is known when a round comment on any tracking issue of the epic raised it, so
a rebase's rounds classify against the epic's whole review history and walk
only what is new. This is a doctrine change in vergil-claude-plugin's
`docs/paad-review-doctrine.md`, shipped in the same task as the skill.

**A security finding stops the run.** If a rebase round raises any security
finding, the run stops after the round's walk-through and recording, and the
rebase is handed to the human, as the `security`-label stop in §6.1 does. The
first version gives a rebase no advisory handoff of its own: the human hands
each advisory the rebase task holds on to the task that fixes it. Running the
skill again resumes the rebase only once no advisory tracks the rebase task
(`vrg-security-record list`); until then it stops with the advisories named.
The same check runs before submit (§6.9).

### 6.8 Merge review, design approval and apply

Epic vergil-project/.github#1919's design guard (`vrg-design-approval`,
vergil-project/vergil-tooling#5578) lets a change to an open epic's
`spec.md` or `plan.md` merge only once the human has approved that exact
change on the epic issue. A rebase is that case. The approval is bound to the
exact change, so it also fixes the spec and plan: the task changes are
applied only once it is given. Once the human stops the alignment stage, in
this order:

1. **Close the documents.** The spec's and plan's `Status` return to
   `approved` in a last ordinary commit. `vrg-container-run -- vrg-validate`
   runs to green, then `merge-review` on the rebase task, which may still
   fix the spec or plan.
2. **Design approval.** The agent first fetches and rebases the branch onto
   `origin/develop`, so the approval binds the base submit will use; if that
   rebase edits the spec or plan (a conflict resolved), step 1 runs again.
   It then hands the human the paste-ready
   `vrg-design-approval` command for the branch, as the guard prints it, and
   waits until the approval is posted on the epic.
3. **Rebuild and confirm.** The agent rebuilds the task changes from the
   approved plan, always against the epic's tasks as they are now (read with
   `vrg-epic-audit` and their `Plan task:` keys), never against the preflight
   sort: a task that already matches the plan is left alone, and a task an
   earlier apply filed that the plan now drops is closed as superseded. It
   posts the rebuilt list as a progress comment on the rebase
   task, and has the human confirm it. No issue is edited before that
   confirmation.
4. **Apply.** The agent:
   1. runs `epic-create`'s epic body sync against the rebased spec and plan;
   2. rewrites each open task body the task changes name, keeping its
      `Plan task:` key and its `Blocked-by:` lines consistent with the plan;
   3. closes each superseded task as not planned, with a comment naming the
      rebase task and what supersedes it;
   4. files each new task with `vrg-issue-create` (or `vrg-epic-create
      --proxy-for` first, for another org), carrying its `Plan task:` key and
      `Blocked-by:` refs, and records any release group the plan adds with
      `vrg-release-group set`.

   Each issue edit is listed in the rebase task's progress comment, so a
   resumed run can tell what is done.

The approval binds the spec's and plan's blobs at both the merge base and
the head, as the guard does. Any later change to either (a commit that
touches them, such as a fix during PR repair, or a rebase onto a `develop`
whose spec or plan has changed) needs a fresh approval: the guard's printed
command is the cue, and steps 2 to 4 run again against the newly approved
plan, with step 1's merge review first if the spec or plan was edited,
before the PR is submitted again.

### 6.9 The docs PR

Before submit, the run refuses while any advisory still tracks the rebase
task (§6.7). Then `vrg-pr-workflow report-ready`, with the merge review's
eligibility line in `--notes`, and `vrg-submit-pr`, watched to the merge as
`issue-implement` says. The merge closes the rebase task as completed, which
is the next baseline (§6.2). A docs PR that cannot merge after its issues
were edited is a repair problem, handled by `pr-repair`, with one
difference: before any push on a rebase task's PR, `pr-repair` runs the
design guard, and a push the guard would refuse goes back to `epic-rebase`,
which runs §6.8 steps 2 to 4 again.

### 6.10 Resuming

There is no stage checklist. A run on an epic with an open rebase task
(found by its `Rebase task:` line, §6.1) resumes it, finding where it
stopped from the task's trusted comments and branch, in this order: the
change-list comment; the draft commit and the drafted task-changes comment;
each stage's round comments and the progress comment that stops it, and any
security stop (§6.7); the merge review's closing comment; the design
approval on the epic, checked against the branch's current spec and plan;
the rebuilt task-changes comment and its confirmation; the apply comment's
list of issue edits; the report-ready record. A dirty worktree is
shown to the human, who commits or discards it, as in `epic-create`.

### 6.11 `epic-implement`'s plan rule

`epic-implement` says that a plan evolves append-only once its first task
ships: its task list is not rewritten, and each change is a dated entry in
`## Evolution during execution`. The rule stays for every run of
`epic-implement`. It gains one sentence: an `epic-rebase` may have rewritten
the plan in place, under the human's design approval, and its Evolution
entry records what it rewrote, why and on whose authority (§6.6). This edit
ships in its own task (§8).

Epic vergil-project/.github#1919 rewrites the same paragraph
(vergil-project/vergil-claude-plugin#1608, which puts it under the design
guard). This epic's edit is worded against that version, and its task is
blocked by vergil-project/vergil-claude-plugin#1608.

## 7. Constraints

- Everything is agent-run under the USER identity through `vrg-git`,
  `vrg-gh` and the `vrg-*` tools, except the design approval (§6.8), which
  only the human can post. No new tool is needed. One tooling change is:
  `vrg-design-sources fetch` gains a `--rev <ref>` option, so the merge
  review of a rebase task reads the spec and plan of the branch under
  review through the same tool (§6.8).
- Epic vergil-project/.github#1919's design guard and its
  `vrg-design-approval` command must be released before the first real
  rebase (§8).
- Issue and PR content is read only through the trust layer.
- The placement law holds: the rebase task lives in `.github`, where its PR
  lands; new tasks live where their PRs land.
- Releases stay human. The plugin release that ships the skill is a
  human-gated precondition of its deployment.

## 8. Delivery outline

Implementation lands in vergil-project/vergil-claude-plugin, except one
vergil-tooling change:

1. The `epic-rebase` skill, its site docs entry, the doctrine's
   tracking-issue change (§6.7), and two rebase-task cases in neighbouring
   skills: `merge-review` reads the branch's own spec and plan as the
   design sources (§6.8), and `pr-repair` runs the design guard before a
   push (§6.9). It comes after the vergil-tooling change of §7.
2. The `epic-implement` plan-rule sentence (§6.11),
   blocked by vergil-project/vergil-claude-plugin#1608.
3. The vergil-tooling and plugin releases (human) and a deployment task:
   `/reload-plugins` in running sessions.
4. A validation task: the first real rebase, run with the released skill on a
   stale epic from the planning backlog, checking the change list, the
   quick exit or the rebase task, the rounds, the design approval and the
   apply step. It is blocked by the deployment and by the releases that carry
   epic vergil-project/.github#1919's design guard.
5. The closing bookends: the documentation review and the retrospective.

## 9. Left to the builder

- Confirming that `vrg-state-dir --kind design-review --issue <ref>` accepts
  a rebase task, not only a planning issue, and saying so in the plan if a
  tooling change is needed after all.
- The exact `vrg-design-approval` arguments for a rebase branch, from the
  guard's own output.
- How the change list finds the repos the spec and plan name, and how it
  bounds the history it reads in a busy repo.
- The exact wording of the `Rebase check` comment, within §6.4.
- Where the doctrine's tracking-issue change is worded, section by section.
