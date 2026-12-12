# workflow-diagrams: diagram the epic workflows — implementation plan

- **Epic:** vergil-project/.github#2157
- **Planning issue:** vergil-project/.github#2156 (review history is in its
  comments)
- **Status:** draft

> **For agentic workers:** each code task is one PR, run with
> `issue-implement`; each validation task is run with `issue-validate`.
> Tasks 3, 4 and 5 are **interactive**: the human runs each with
> `/vergil:issue-implement <ref>` in a main session (spec §7.4.1).
> `epic-implement` has no stop keyed to an interactive code task, so it may
> dispatch one to a `vergil:task-runner`. No skill defines an outcome for
> that case: the stop rests on the runner reading the interactive statement
> at the top of the body and ending without changing anything, and it
> reaches the human as a run that ended in error, which `epic-implement`
> stops on. A defined task category for interactive work is
> vergil-project/.github#2162, outside this epic. Steps use checkbox
> (`- [ ]`) syntax for tracking.

**Goal:** the `docs` site's workflow page carries a top-layer D2 sequence
diagram of each of `epic-create`, `epic-implement` and `epic-rebase`, in
prose reviewed and brought up to date with the human, each accepted by the
human on the rendered site; the visuals convention gains a D2 sequence
template; and the documentation-review bookend treats diagrams as
documentation and always checks the org's aggregate repos.

**Architecture:** the D2 sequence template (Task 2) generalizes the
`epic-create` source as the human accepted it on the rendered site (V3), so
the two later diagrams start from an accepted convention. The three
diagram tasks (Tasks 3–5) each review a part of
`docs/site/docs/management/workflow.md` with the human, then place the
diagram's `.d2` source and rendered `.svg` beside it, as
`platform/architecture` is. Each is accepted by its own validation task
(V3–V5), whose precondition is the human's attestation that the rendered
page is right. The plugin change (Task 6) is independent of the rest.

**Tech Stack:** D2 (the pinned version, through `vrg-container-run --
vrg-diagram render`); MkDocs Material (the `docs` and `vergil-tooling`
sites); markdown skills (`vergil-claude-plugin`).

**Spec:** [`spec.md`](spec.md) in this directory. Section references (§7.2)
are to it.

## Global Constraints

- **The skill text is the source of truth** (§6). Every diagram and every
  line of prose is checked against the skill as it stands on the plugin's
  `develop` when its task runs. A mismatch is fixed in the diagram or the
  prose, or raised as a separate issue against the skill, never by editing
  the skill (§5); Task 6 is the one exception.
- **The §7.2 conventions**, for every diagram and the template: three
  columns, left to right (the human, the skill drawn, what it calls); one
  labelled frame per stage, in the skill's order; a repeated stage labelled
  `round 1, 2, ... n (usually 2+, no limit)` and closed by the human's
  `another round? (repeat until satisfied)`; artifact versions as notes on
  the skill's column; autonomous stages marked in their frame label; the
  diagram ends with the hand-off to the next skill; no audit-trail column.
- **The D2 gotchas** (§3.3): quote every label that holds punctuation (an
  unquoted `;` ends the statement); repetition is a labelled frame, since D2
  sequences have no loop construct.
- **Shared style for a sequence** (§7.2, §7.7): the pinned D2 version and
  `vrg-diagram render` only. A sequence source copies **no** layer-class
  block.
- **Render, never hand-edit, the SVG.** Each `.svg` is rendered from its
  `.d2` with `vrg-container-run -- vrg-diagram render <path>.d2` (the path
  given explicitly, never a bare `render`) and committed in the same commit
  as its source.
- **The page stays complete without the picture** (§6, §7.5). Each diagram is
  introduced and read in a few lines of prose, and its alt text is a
  sentence or two carrying its content, as `platform/architecture.md`'s is.
- **The exchanges are recorded in the issues** (§5, §7.5): the prose beside
  each diagram says so and links to where that is documented; the diagram
  draws no audit trail.
- **The `docs` site's URL** for the workflow page is
  `https://vergil-project.github.io/docs/management/workflow/` (or the page
  the prose review moves a diagram to), deployed from `develop` by the
  repo's `cd.yml` on every push.
- **No generated release files.** `CHANGELOG.md` and `releases/` are
  written by `vrg-release`; no PR edits them.

## Review Focus

The failure modes the spec implies that no task's main check exercises, most
likely to bite first. Each is pinned in the task that owns it.

1. **A stale SVG.** A `.d2` edited after its render, so the committed picture
   disagrees with its source. Pinned in Tasks 2–5: each renders its `.d2`
   after its last edit to the source and commits the `.svg` in the same
   commit as the source.
2. **An unquoted label that changes the picture.** A `;` or other punctuation
   in an unquoted label that silently adds a participant column. Pinned in
   Tasks 2–5: after the render, the SVG is checked to show exactly three
   participant columns; in Task 2, which no human views before merge, by a
   count of the participant elements in the SVG text.
3. **An interactive task reached with no human present.** Pinned in the
   filing of Tasks 3–5: the interactive statement (below) is the first lines
   of each body, before any other text.
4. **A validation that closes on a merged PR alone.** Pinned in V3–V5: the
   precondition is the human's attestation comment, never the merge or the
   CD run.
5. **A broken image path or navigation on the built site.** A relative image
   path or a new page left out of the `docs` navigation fails only at the
   strict build. Pinned in Tasks 3–5: the full `vrg-validate` gate and the
   site build run before the merge review.

---

## Delivery

Every task is filed under the epic, vergil-project/.github#2157, in the
repo its PR lands in. The plan task ID is the `Plan task:` key `file-tasks`
writes.

| Task | Repo | Kind | What | Group | Blocked by |
|---|---|---|---|---|---|
| 1 | `vergil-project/.github` | task | Spec and plan (vergil-project/.github#2158) | - | - |
| 2 | `vergil-project/vergil-tooling` | task | D2 sequence template, tier guidance and the shared style for sequences | - | V3 |
| 3 | `vergil-project/docs` | task | Interactive: the `epic-create` diagram and its prose | - | 1 |
| V3 | `vergil-project/docs` | validation | Human acceptance of the `epic-create` diagram on the rendered site | - | 3 |
| 4 | `vergil-project/docs` | task | Interactive: the `epic-implement` diagram and its prose | - | 2, V3 |
| V4 | `vergil-project/docs` | validation | Human acceptance of the `epic-implement` diagram on the rendered site | - | 4 |
| 5 | `vergil-project/docs` | task | Interactive: the `epic-rebase` diagram and its prose | - | 2, V4 |
| V5 | `vergil-project/docs` | validation | Human acceptance of the `epic-rebase` diagram on the rendered site | - | 5 |
| 6 | `vergil-project/vergil-claude-plugin` | task | The documentation-review bookend treats diagrams as documentation and always checks the aggregate repos | - | - |
| doc-review | `vergil-project/docs` | task | Documentation review: workflow-diagrams | - | 2, 6, V3, V4, V5 |
| retrospective | `vergil-project/.github` | retrospective | Retrospective: workflow-diagrams | - | doc-review |

<!-- vrg-diagram:task-graph -->
```mermaid
flowchart TD
    n1["1<br/>vergil-project/.github"]
    n2["2<br/>vergil-project/vergil-tooling"]
    n3["3<br/>vergil-project/docs"]
    nV3["V3<br/>vergil-project/docs"]
    n4["4<br/>vergil-project/docs"]
    nV4["V4<br/>vergil-project/docs"]
    n5["5<br/>vergil-project/docs"]
    nV5["V5<br/>vergil-project/docs"]
    n6["6<br/>vergil-project/vergil-claude-plugin"]
    ndoc_review["doc-review<br/>vergil-project/docs"]
    nretrospective["retrospective<br/>vergil-project/.github"]
    nV3 --> n2
    n1 --> n3
    n3 --> nV3
    n2 --> n4
    nV3 --> n4
    n4 --> nV4
    n2 --> n5
    nV4 --> n5
    n5 --> nV5
    n2 --> ndoc_review
    n6 --> ndoc_review
    nV3 --> ndoc_review
    nV4 --> ndoc_review
    nV5 --> ndoc_review
    ndoc_review --> nretrospective
```
<!-- /vrg-diagram:task-graph -->

- **The diagram tasks run in order, each after the one before is
  accepted.** Tasks 3, 4 and 5 all edit `workflow.md`, so each later one is
  blocked by the validation of the one before it (Task 4 by V3, Task 5 by
  V4), and Tasks 4 and 5 by the template (Task 2) they start from. Task 2
  is blocked by V3, so the template is drawn from the `epic-create` diagram
  as the human accepted it, and no follow-up of V3 edits `workflow.md`
  while Task 4 does. Task 3 does not wait for the template: its diagram is
  the source the template is drawn from.
- **Follow-up tasks are filed during implementation.** A change the human
  asks for in a validation task is filed then, as a task of this epic in
  `vergil-project/docs`, and the validation stays open (§7.6). A further
  diagram found in a prose review is a follow-on task or an intake item
  (§7.8). Neither is planned here.
- **No groups.** The `docs` repo deploys on every push to `develop` and is
  not released, and no two code tasks in `vergil-tooling` or the plugin
  must ship together.
- **No coordinated release and no deployment task.** Nothing in this epic
  needs a release to run: Tasks 4 and 5 read the template from
  `vergil-tooling`'s `develop`, and no task depends on the bookend wording
  being installed. The template reaches the versioned tooling site, and the
  wording the fleet's sessions, at each repo's next ordinary release.
- **No fixture run.** Nothing changes in language support, the containers,
  the shared CI workflows or the release tooling.
- **No follow-on brainstorm task.** The follow-ons (the audit-trail diagram
  and lower layers, §5) have no enabling chain this epic builds toward.
- **The documentation review is filed in `docs`**, where the bulk of the
  epic's documentation lands. Tasks 2 and 6 update their own repos' docs in
  the same PR, so the sweep checks them and spawns a per-repo task only for
  what they missed.

## Reset points

1. **At each of Tasks 3, 4 and 5, once it is runnable.** If `epic-implement`
   dispatches it, the task-runner reads the interactive statement and ends
   without changing anything, and `epic-implement` stops on that run as a
   failed one (no skill defines an interactive outcome yet). The human then
   runs the task with `/vergil:issue-implement <ref>` in a main
   session (§7.4.1).
2. **At each of V3, V4 and V5, once its diagram task merges.** The human
   reviews the rendered page after the `docs` deploy and posts the
   attestation comment, or asks for changes, which are filed as follow-up
   tasks (§7.6). No skill defines a stop for this precondition, so before
   the attestation a run of the task ends blocked and reaches the human at
   the gate, and each `epic-implement` re-entry may run it again, posting
   another `blocked` comment and changing nothing else (§7.6).

---

### The interactive statement (Tasks 3, 4 and 5)

The first lines of each interactive task's body, before any other text,
including its `Plan task:` key:

```markdown
**Interactive task.** This task is run interactively with the human, by
`/vergil:issue-implement` in a main session. It is never run by a
`vergil:task-runner` or any other unattended agent. An agent that receives
it with no human present stops at once, changes nothing, and hands it back
to the human.
```

### Task 2: D2 sequence template, tier guidance and the shared style for sequences (vergil-tooling)

§7.7. Starts from the accepted source, `vergil-project/docs`
`docs/site/docs/management/epic-create-sequence.d2` on `develop`, as V3
accepted it (with any follow-ups filed from V3 merged).

**Files:**

- Create: `docs/site/docs/standards/visuals-templates/sequence-d2.d2`: a
  generic shape of the accepted source, with placeholder labels: the
  three §7.2 columns (`human: Human {shape: person}`, the skill drawn as
  the driving agent, and what it calls); one ordinary stage frame; one
  rounds frame labelled `round 1, 2, ... n (usually 2+, no limit)` ending
  with `another round? (repeat until satisfied)`; one autonomous stage
  frame marked `(autonomous)`; artifact notes on the skill's column
  (`"artifact v1 (initial)"`, `"artifact final"`); and a closing hand-off
  message. No layer-class block. Every label with punctuation quoted.
- Create: `docs/site/docs/standards/visuals-templates/sequence-d2.svg`,
  rendered from it.
- Create: `docs/site/docs/standards/visuals-templates/sequence-d2.md`: on
  the pattern of `architecture.md` (title `# D2 sequence template`, a
  paragraph on when to use it, the source in a `d2` fence, the rendered
  SVG), plus a `## Conventions` list (§7.2) and a `## Gotchas` list (§3.3:
  quote labels with punctuation; frames, not loops, for repetition).
- Modify: `docs/site/mkdocs.yml`: a nav entry `- Sequence (D2):
  standards/visuals-templates/sequence-d2.md` after the existing
  `Sequence` entry; rename that entry `Sequence (Mermaid)`.
- Modify: `docs/site/docs/standards/visuals.md`:
  - **Two tiers and placement:** sequences are Mermaid for a small inline
    sequence, and D2 for one with stage frames or too rich for Mermaid.
  - **Shared D2 style:** a sequence diagram uses the pinned D2 version and
    its render only, and does not copy the layer-class block.
  - **Templates:** add the D2 sequence template to the D2 list.
- Modify: `docs/site/docs/standards/visuals-templates/sequence.md`: one
  line pointing to the D2 template for a sequence with stage frames.

- [ ] **Step 1: Write the template source** as above.
- [ ] **Step 2: Render it.** Run: `vrg-container-run -- vrg-diagram render
  docs/site/docs/standards/visuals-templates/sequence-d2.d2`. Expected:
  exit 0 and `sequence-d2.svg` written.
- [ ] **Step 3: Check the render mechanically.** Find the element D2 0.10.1
  writes once per sequence participant in the SVG (compare against the
  `epic-create` SVG in `vergil-project/docs`, which has three), record the
  `grep -c` pattern in the PR notes, and confirm the template's SVG has
  exactly 3. Confirm each frame label and both artifact notes appear in the
  SVG text.
- [ ] **Step 4: Write the page, the nav entries and the `visuals.md`
  changes.**
- [ ] **Step 5: Validate.** Run: `vrg-container-run -- vrg-validate`.
  Expected: pass, including the strict site build.
- [ ] **Step 6: Commit** with `vrg-commit --type docs --scope visuals`,
  then `vrg-git status --short` shows a clean tree.

### Task 3: The `epic-create` diagram and its prose (docs, interactive)

§7.3, §7.5. Its body opens with the interactive statement.

**Files:**

- Create: `docs/site/docs/management/epic-create-sequence.d2`: a copy of the
  approved source from `vergil-project/.github`
  `epics/2157-workflow-diagrams/diagrams/epic-create-sequence.d2` on
  `develop`. Labels may change to fit the page; the structure only with
  the human (§7.3).
- Create: `docs/site/docs/management/epic-create-sequence.svg`, rendered
  from it.
- Modify: `docs/site/docs/management/workflow.md`: the `epic-create`
  sections ("`epic-create` is the entry point", "The pipeline", "The
  interaction doctrine"), and, if the review decides on a page of its own
  (§8), a new page beside it with its `docs/site/mkdocs.yml` nav entry.

- [ ] **Step 1: Review the prose with the human,** section by section,
  against `vergil-claude-plugin` `skills/epic-create/SKILL.md` and its
  references on `develop`. Bring each section up to date; record each
  mismatch with the skill that the prose or the diagram cannot fix as an
  intake item (`vrg-intake-create`), never a skill edit.
- [ ] **Step 2: Decide the placement with the human:** an existing section
  of `workflow.md`, or a page of its own.
- [ ] **Step 3: Copy the source and check it against the skill,** stage by
  stage, as it stands today. Show the human any label change.
- [ ] **Step 4: Write the prose around it:** introduce it and read it in a
  few lines; name the other branch of the hand-off, where a docs repo that
  forbids agent submits leaves the docs PR for the human's submit (§7.3);
  say that every exchange shown is recorded in the planning issue and link
  to where that is documented (`management/epics-and-tasks.md`, or the
  plugin's review doctrine); keep the existing links to the skill
  references and the doctrine. Embed the SVG with alt text, as
  `platform/architecture.md` does.
- [ ] **Step 5: Render.** Run: `vrg-container-run -- vrg-diagram render
  docs/site/docs/management/epic-create-sequence.d2`. Check the SVG: three
  participant columns, every stage frame present. Show the human the
  render.
- [ ] **Step 6: Validate.** Run: `vrg-container-run -- vrg-validate`.
  Expected: pass, including the strict site build.
- [ ] **Step 7: Commit** with `vrg-commit --type docs --scope workflow`,
  then `vrg-git status --short` shows a clean tree.

### V3: Human acceptance of the `epic-create` diagram (docs, validation)

§7.6. Filed with `--kind validation`, blocked by Task 3. V4 and V5 are the
same, for Tasks 4 and 5 and their diagrams.

- **Intro:** the `epic-create` diagram is accepted only by the human's
  review of the rendered page, not by its PR merging. This task records
  that acceptance, and holds the epic's closing bookends until it is given.
- **Preconditions:** a human-attested statement. A comment on this task
  posted from the human's own login, once they have reviewed the rendered
  page after the last merged PR of this diagram (Task 3 or a follow-up
  filed from this task), saying they accept it, in this shape:
  `Accepted: reviewed <page URL> on the rendered site.` Only a comment
  whose author has the human role counts, never one from an agent
  identity. Until that comment exists, the run comments `blocked:
  preconditions not met` and stops, closing nothing. The agent never judges
  the page itself, and never checks when the page was deployed: the
  human's attestation covers that.
- **Procedure:**
  1. Read the task's human comments with `vrg-issue-read <ref> --roles
     human`, and find the latest `Accepted:` comment.
  2. List the follow-up tasks filed from this task (each recorded on a
     `Follow-up: <ref>` line of a trusted comment on this task), and
     confirm each is closed as completed.
- **Acceptance:** an `Accepted:` comment from the human's login exists, and
  every follow-up task filed from this task is closed as completed.
- **Requested changes:** when the human asks for changes instead, file each
  as a task of this epic in `vergil-project/docs`, record each on a
  `Follow-up: <ref>` line, alone on its line, in a comment on this task,
  and leave this task open. Each follow-up that changes the diagram is interactive, and opens
  with the interactive statement.

### Task 4: The `epic-implement` diagram and its prose (docs, interactive)

§7.4, §7.5. Its body opens with the interactive statement. As Task 3,
except:

**Files:**

- Create: `docs/site/docs/management/epic-implement-sequence.d2` and its
  `.svg`, drawn with the human from the D2 sequence template (Task 2).
- Modify: `docs/site/docs/management/workflow.md`: a **new section** on
  the development path of `epic-implement`, which the page does not have
  today (it mentions the skill only in passing and in "Working the ad-hoc
  tasks"). If the review with the human makes it a page of its own
  instead, create it beside `workflow.md` with its `docs/site/mkdocs.yml`
  nav entry, and link it from `workflow.md`.

The new section is written, not reviewed (§3.1, §7.4). It covers the
development path at the top layer's level: how `epic-implement` picks
runnable tasks and dispatches each to a `vergil:task-runner`, how the work
is reviewed by sub-agents before it merges (the `vergil:merge-review` step
and its reviewer, and the rulings it brings back to the human), the merge
watch and repair, the human stops as the skill lists them (rulings,
failures, release and human-gated preconditions, live-change tasks,
release locks and refused bodies), and the terminal hand-off to the
closing bookends. It also says that an interactive task has no stop of its
own today and reaches the human only as a failed run (§7.4.1,
vergil-project/.github#2162). "Working the ad-hoc
tasks" stays a separate section, and points to the new one for what the
two modes share.

- [ ] **Step 1: Review the surrounding prose with the human,** against
  `skills/epic-implement/SKILL.md` and its references, as Task 3 Step 1:
  the passing mentions of `epic-implement` and "Working the ad-hoc tasks".
  Then write the new section with the human, section by section, against
  the same skill text.
- [ ] **Step 2: Settle the third column with the human** (likely the
  sub-agents `epic-implement` dispatches, §7.2), and draw the stages from
  the skill.
- [ ] **Step 3: Draft, render and show the human,** iterating until the
  human approves. The draft makes clear, at the top layer's level, how the
  sub-agents work asynchronously from the human and how their progress is
  recorded in the issues (§7.4), with no audit-trail column.
- [ ] **Step 4: Write the prose around it,** as Task 3 Step 4, the
  recording being in the epic's task issues.
- [ ] **Steps 5–7:** render, validate and commit, as Task 3.

### Task 5: The `epic-rebase` diagram and its prose (docs, interactive)

§7.4, §7.5. Its body opens with the interactive statement. It follows Task
3's shape (review the existing prose, then place the diagram), drawn from
the D2 sequence template (Task 2), with these specifics:

**Files:**

- Create: `docs/site/docs/management/epic-rebase-sequence.d2` and its
  `.svg`, drawn with the human from the template.
- Modify: `docs/site/docs/management/workflow.md`: the existing
  "Refreshing a stale epic" section, reviewed and brought up to date. No
  new section is written. If the review makes it a page of its own, create
  it beside `workflow.md` with its `docs/site/mkdocs.yml` nav entry, and
  link it from `workflow.md`.

- [ ] **Step 1: Review the prose with the human,** section by section,
  against `skills/epic-rebase/SKILL.md` and its references, as Task 3
  Step 1.
- [ ] **Step 2: Settle the third column with the human** for
  `epic-rebase` (§7.2), and draw the stages from the skill.
- [ ] **Step 3: Draft, render and show the human,** iterating until the
  human approves. The diagram shows where `epic-rebase` sits between
  `epic-create` and `epic-implement`.
- [ ] **Step 4: Write the prose around it,** as Task 3 Step 4, the
  recording being in the epic's rebase task, where `epic-rebase` records
  its exchanges.
- [ ] **Steps 5–7:** render, validate and commit, as Task 3.

### Task 6: The documentation-review bookend treats diagrams as documentation and always checks the aggregate repos (vergil-claude-plugin)

§7.9.

**Files:**

- Modify: `skills/epic-create/SKILL.md`: the documentation-review
  bookend's description ("The epic architecture — bookend tasks") and its
  filing in step 8.
- Modify: `skills/epic-implement/references/terminal-handoff.md`: the
  documentation-review task's description.
- Modify: `docs/site/docs/skills/index.md`: the bookend's summary.
- Modify: any other skill or reference that restates the sweep's scope,
  found by Step 1.

- [ ] **Step 1: Find every restatement.** Run: `grep -rn -i
  "documentation.review\|doc-review" skills docs/site docs/*.md`. List each
  place that says what the sweep covers (not the ones that only name the
  task or its ordering).
- [ ] **Step 2: Add the two rules to each:**
  - **Diagrams are documentation.** A change to the text a diagram
    illustrates, or to the process it draws, updates the diagram's source
    and its rendered image in the same sweep.
  - **The aggregate repos are always in scope.** Every sweep checks the
    org's `docs` repo and its profile repo (`.github` on GitHub, `.profile`
    on Forgejo), whether or not the epic touched them, because they hold
    the aggregate documentation that describes the other repos (the
    workflow diagrams among it). A change they need is a per-repo doc task,
    as for any other repo.
- [ ] **Step 3: Validate.** Run: `vrg-container-run -- vrg-validate`.
  Expected: pass.
- [ ] **Step 4: Commit** with `vrg-commit --type docs --scope epic-create`.

### doc-review: Documentation review: workflow-diagrams (docs)

The closing sweep. It checks the `docs` workflow page and diagrams as
accepted, the visuals convention and template pages in `vergil-tooling`,
and the plugin's bookend wording and site, and spawns a per-repo doc task
for any repo outside `docs` that needs a change.

It also brings the fleet docs outside the plugin that restate the sweep's
scope into line with Task 6's two rules (§7.9): `docs`
`docs/site/docs/management/epics-and-tasks.md`, which it updates itself,
and vergil-tooling `docs/site/docs/standards/github-issues.md`, which says
the sweep covers "every repo the epic touched", through a per-repo doc
task in `vergil-tooling`.

Its filed body states that scope and the two rules Task 6 adds: the sweep
treats diagrams as documentation, so a change to the text a diagram
illustrates, or to the process it draws, updates the diagram's source and
its rendered image in the same sweep; and it always checks the org's
`docs` repo and its profile repo (`vergil-project/.github`). The sweep so
applies the rules whichever plugin release the driving session has
installed.

### retrospective: Retrospective: workflow-diagrams (.github)

Authored with `epic-retrospective` once every other task is closed. §5 of
the retrospective records the follow-on diagrams the prose reviews found
(§7.8).
