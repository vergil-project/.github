# Superpowers review and adoption — design

- **Epic:** vergil-project/.github#2020
- **Planning issue:** vergil-project/.github#1550 (review history is in its comments)
- **Status:** draft

## 1. Intent

Adopt [Superpowers](https://github.com/obra/superpowers) deliberately
rather than by accident. Superpowers and paad are the two pieces of
external AI tooling the fleet relies on, apart from Claude Code itself.
paad was reviewed and adopted completely, with a policy and deviations
register (`docs/paad-policy.md` in vergil-claude-plugin). Superpowers has
been used heavily for about a year without the same review.

The review behind this design found that the fleet's workflow use of
Superpowers is already settled and working, and that the real value lies
elsewhere: in `superpowers:writing-skills`, the suite's guidance for
writing skills, against which vergil's own skills score poorly on
discovery and context cost, and in a live bug that review surfaced. This
epic records the adoption in a policy doc, fixes the bug and keeps it from
recurring, and brings vergil's skills in line with `writing-skills` where
that can be done without testing infrastructure. Testing skills is left to
a follow-on epic, which this one ends by brainstorming.

## 2. Why

- **Adoption is implicit.** Where Superpowers skills overlap vergil's own
  tooling, vergil wins, but nothing says so: the precedence comes from
  CLAUDE.md rules, hooks and tool refusals written to stop the overlapping
  skills getting in the way, and no vergil file names a Superpowers skill
  it overrides. A later reader cannot tell what is used, what is replaced,
  or why.
- **Five skills lose most of their triggers.** Their descriptions are cut
  short when Claude Code loads them (section 3.3), so the trigger phrases
  that make the skills fire never reach the model.
- **vergil's skills are expensive to load and hard to discover.** The
  largest run to about 18,000 words and are loaded whole on every run, and
  most descriptions summarize their workflow, which `writing-skills` found
  makes agents follow the summary instead of reading the skill
  (section 3.4).
- **Outside expertise is available.** vergil's skills were written ad hoc,
  by asking the agent how to do it. `writing-skills` is the distilled
  practice of a team that has been successful at this, and it bundles
  Anthropic's skill-authoring best practices.

## 3. Findings this design rests on

### 3.1 The suite and how it is installed

Superpowers 7.0.2 is installed from Anthropic's official marketplace
(`superpowers@claude-plugins-official`), enabled in the user-level
`~/.claude/settings.json` and copied to the agent VMs. It is unpinned and
unforked: `vrg-host plugins` and `vrg-vm update` install the latest
release. It has 15 skills and a SessionStart hook that loads
`using-superpowers` into every session.

| Skill | Fleet use |
| --- | --- |
| `brainstorming` | Used, inside epic-create's `brainstorm` stage; epic-create overrides its ending (spec location, builder check, handoff). |
| `writing-plans` | Used, inside epic-create's `plan` stage; epic-create sets the plan's location and content. |
| `systematic-debugging` | Used regularly, as is, for finding what broke. |
| `diagnosing-superpowers` | Available as a debugging tool for Superpowers sessions. |
| `writing-skills` | Not used; adopted by this epic. |
| `using-git-worktrees` | Replaced by vergil's worktree convention. |
| `finishing-a-development-branch` | Replaced by `vrg-pr-workflow report-ready`, `vrg-submit-pr` and `vrg-finalize-pr`. |
| `subagent-driven-development`, `executing-plans`, `dispatching-parallel-agents` | Replaced by epic-implement and issue-implement. |
| `requesting-code-review` | Replaced by merge-review, which drew on it (merge-review's crafted-context reviewer). |
| `receiving-code-review` | Replaced by pr-repair's handling of review comments. |
| `test-driven-development`, `verification-before-completion` | Not invoked by any vergil skill; their rules are covered by vergil's validation gate. |
| `using-superpowers` | Loaded by Superpowers' own SessionStart hook. |

The table is the starting inventory; the policy doc (section 7.1) owns it
from then on.

### 3.2 Workflow overlap is not a problem

The overlapping skills no longer get in the way, and the drift in
`brainstorming`'s ending (7.0.2 reworked how it questions and how it ends)
has not changed how epic-create works: agents adapt to it. So this epic
records the overrides and changes none of them.

### 3.3 The description truncation bug

A skill's `description` is a YAML scalar in the SKILL.md frontmatter.
Unquoted, `#` starts a YAML comment, so a description that quotes an
example like `"implement epic #135"` is cut there. Parsed with a strict YAML
parser, as of vergil-claude-plugin 2.1.112:

| Skill | Description as written | As loaded |
| --- | --- | --- |
| `epic-implement` | 1,413 chars | 160 chars |
| `issue-implement` | 1,068 chars | 147 chars |
| `issue-deploy` | 634 chars | 258 chars |
| `issue-validate` | 530 chars | 234 chars |
| `issue-coordinated-release` | 515 chars | 310 chars |

The cut versions are what Claude Code's skill listing shows. Three more
(`epic-create`, `hoshin`, `pr-repair`) are not valid YAML at all (an
unquoted `:` inside the scalar); Claude Code's lenient parser happens to
accept them.

### 3.4 Scorecard against `writing-skills`

All 17 vergil skills, measured against the checkable rules of
`writing-skills` and the Anthropic best practices it bundles
(`references/anthropic-best-practices.md`, `references/discovery.md`):

| Rule | Result |
| --- | --- |
| The description says only when to use the skill, starting "Use when…", and never summarizes its workflow | Poor: 16 of 17 summarize their process. |
| The description is at most 1024 characters (a hard limit), ideally under 500 | Poor: 3 exceed 1024 (`epic-implement`, `pr-repair`, `issue-implement`); 12 exceed 500. |
| The SKILL.md body is under 500 lines | Poor: 8 of 17 exceed it; `issue-implement` 1,983 lines, `epic-create` 1,949, `merge-review` 1,367, `epic-implement` 942, `fixture-run` 695, `pr-repair` 651, `epic-review` 560, `epic-rebase` 488 (near). |
| Progressive disclosure: detail in reference files one level deep, read only when needed | Weak: most skills are one file; `hoshin` and `issue-deploy` do it well. |
| Mechanical constraints are automated, prose kept for judgment | Strong: `vrg-*` refusals, hooks and the checkpoint tools enforce what prose would only ask. |
| Cross-reference other skills instead of repeating them | Good. |
| Test a skill before shipping it (RED→GREEN with subagents) | None, by decision: testing needs agents to run it, which was not affordable (vergil-claude-plugin#187 designed a harness and was closed not planned for lack of time). |

The 500-line target was written for small technique skills; a workflow
skill such as epic-create cannot shrink to it. It can still move detail
that only some stages or modes need into reference files, so a run loads
less.

## 4. Goals

1. A Superpowers policy doc, modelled on the paad policy, recording the
   inventory, what is used, what vergil replaces and how, and a deviations
   register (section 7.1).
2. The truncation bug fixed, and a frontmatter check in `vrg-validate` that
   keeps it and the 1024-character limit from recurring (section 7.2).
3. Every vergil skill description rewritten to state when to use the skill,
   keeping every trigger it has today (section 7.3).
4. Each oversized skill restructured so that detail only some runs need
   lives in reference files (section 7.4).
5. A follow-on brainstorm on how vergil develops and tests skills, ending in
   a planning issue (section 7.5).

## 5. Non-goals

- Testing skills (RED→GREEN). That is the follow-on epic.
- Pinning or forking Superpowers. It stays unpinned; pinning is revisited
  with the follow-on epic.
- Changing how any overlapping Superpowers skill is overridden.
- Rewording any skill's content beyond its description.

## 6. Anti-goals

- **A skill that stops firing** because a description rewrite dropped a
  trigger phrase.
- **A skill that behaves differently after a restructure**, because text
  was reworded, lost, or moved somewhere the agent no longer reads it when
  it needs to.
- **A broken link**: an anchor link into a moved section that no longer
  resolves.

## 7. Design

The approach chosen: **use `superpowers:writing-skills` directly** as the
fleet's skill-authoring guidance, and record where vergil departs from it
in the policy's deviations register. It already loads whenever an agent
edits a skill, it costs nothing to maintain, and it improves when upstream
does, which also makes unpinned drift harmless here. This is paad-first
applied to the part of Superpowers that does not overlap vergil's tooling.

Approaches considered:

- **A. Use `writing-skills` directly, deviations in the policy (chosen).**
- **B. Write a vergil skill-authoring standard** distilled from it. Fully
  under our control, but one more doc to maintain, and it would drift
  behind upstream: the problem this epic exists to fix. Rejected.
- **C. A plus a short vergil addendum for workflow skills.** Only worth it
  if the deviations do not fit as register entries; they do. Rejected.

### 7.1 The policy doc

`docs/superpowers-policy.md` in vergil-claude-plugin, beside
`paad-policy.md` and in its shape: how the fleet uses Superpowers, and a
living deviations register, each entry a decision with its reason. It
holds:

- the install: marketplace, unpinned, how hosts and VMs get it;
- the inventory of section 3.1, with each skill's status (used, replaced,
  not used) and, for a replaced skill, what replaces it and how the
  precedence is enforced today (the CLAUDE.md rules, hooks and tool
  refusals that make vergil's tooling win);
- epic-create's overrides of `brainstorming` and `writing-plans`, by
  reference to epic-create rather than restated;
- `writing-skills` as the authoring guidance for every vergil skill;
- the deviations register, seeded with:
  - **Unpinned, drift accepted.** Revisited with the follow-on epic.
  - **No RED→GREEN testing of skills.** Skills are validated in live use
    until the follow-on epic decides otherwise.
  - **Workflow skills may exceed 500 lines** of SKILL.md once the detail
    only some stages or modes need is in reference files.
  - **Project conventions live in skills.** `writing-skills` says to put
    project-specific conventions in the instructions file; vergil's skills
    are its conventions, distributed by its plugin.

The docs repo's `docs/management/workflow.md`, which describes the
Superpowers packages, links to the policy.

### 7.2 The frontmatter check

A check in `vrg-validate` that, for each `skills/*/SKILL.md` in the repo
it runs on:

- parses the frontmatter with a strict YAML parser, failing on a parse
  error;
- fails when a parsed `description` differs from its source text in a way
  that shows truncation (a comment cut it), or fails outright on an
  unquoted `#`, the builder's choice;
- fails on a `description` over 1024 characters or a missing `name` or
  `description`.

It is tested with the inputs that broke: each of the five truncated
descriptions and the three unparseable ones, plus ordinary frontmatter that
must pass.

**Order.** vergil-claude-plugin's own CI runs the released `vrg-validate`,
so the plugin's descriptions must be fixed and merged before a
vergil-tooling release ships the check; otherwise the plugin's CI goes
red. The plan sets that order; whether it needs a coordinated release or
only a release gate is the planner's call.

### 7.3 The description rewrite

Every description is rewritten to say only when to use the skill, under
`writing-skills`' rules: start with "Use when…" (or an equivalent trigger
phrasing), list the situations and the phrases a human uses, never
summarize the workflow, stay under 1024 characters and preferably under
500, and quote the YAML scalar so `#` and `:` are safe.

**Every trigger phrase in today's description survives** the rewrite: the
example requests, the slash-command forms and the situations. A trigger
is dropped only when it is genuinely wrong, and the PR says which. What is
dropped is the summary of what the skill does, which belongs in its body.

### 7.4 The restructure

Each skill over 500 lines (section 3.4) moves the detail that only some
runs need into reference files in its directory, one level deep, linked
from SKILL.md at the point a run needs it. SKILL.md keeps the core path
every run takes.

- **Text moves verbatim.** A restructure PR moves and links; it never
  rewords. Its review is a check that the moved text is unchanged, and
  that every place that needs a moved section now points to it.
- **Inbound links are repointed** in the same PR: anchor links into a moved
  section from other skills, docs and site docs (45 point into
  `issue-implement`, 9 into `epic-create`).
- **One skill per PR**, ordered by payoff: `issue-implement` first (every
  task run loads it whole), then `epic-create`, `merge-review`,
  `epic-implement`, `pr-repair`, `fixture-run`, `epic-review`, and
  `epic-rebase` if it is still over the line.
- **The seams already visible**, as guidance, not as a prescription:
  `issue-implement`'s writer (541 lines) and batch mode (513);
  `epic-create`'s design review rounds (needed only in the review stages)
  and operational tasks (needed only in `plan` and `file-tasks`); the
  resume and repair paths of `merge-review`, `epic-implement` and
  `pr-repair`.

Behaviour is validated in live use, since there are no skill tests.

### 7.5 The follow-on brainstorm

The epic's last task before its closing bookends is a brainstorm on how
vergil develops and tests skills: applying `writing-skills`' RED→GREEN
method to workflow skills, which need agents and subagents to test and are
interactive today, and revisiting pinning. It ends in a planning issue
that captures what is known, whether the follow-on epic starts at once or
is deferred.

## 8. Follow-up

- **Testing skills** and **pinning Superpowers**: the follow-on epic of
  section 7.5.

## 9. Left to the builder

- Where each oversized skill's seams fall, guided by `writing-skills` and
  section 7.4.
- The frontmatter check's exact truncation test, and where it sits in
  `vrg-validate`.
- Whether the plugin-before-tooling order (section 7.2) is a coordinated
  release or a release gate.
- The policy doc's layout within the paad-policy shape.
