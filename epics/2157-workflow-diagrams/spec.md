# Diagram the epic workflows — design

- **Epic:** vergil-project/.github#2157
- **Planning issue:** vergil-project/.github#2156 (review history is in its comments)
- **Status:** draft

## 1. Intent

Draw how the three epic lifecycle skills, `epic-create`, `epic-implement` and
`epic-rebase`, work, as one top-layer sequence diagram each, and publish them
on the `docs` site's workflow page. Review and bring up to date the prose they
sit in as each diagram goes in, and accept each one by the human's review of
the rendered site, not by a merged PR alone. Add a D2 sequence-diagram
template to the visuals convention so the next diagram of this kind is cheap.

## 2. Why

`epic-create` now produces complex designs that `epic-implement` builds
successfully. Each epic still meets a few surprises during implementation,
but the design process catches most of the complexity early. As the fleet
starts documenting how this workflow operates, many of its steps are easier
to understand as a picture than as prose: who talks to whom, which steps the
human gates, and which ones repeat until the human is satisfied. The
diagramming tooling from vergil-project/.github#2053 is ready, and these are
among its first real uses.

The three skills work together (`epic-create` → `epic-implement`, with
`epic-rebase` refreshing an epic left unbuilt), so a picture of one alone
would leave the lifecycle half drawn.

## 3. Findings this design rests on

### 3.1 The docs today

- The `docs` site's `management/workflow.md` describes the pipeline and the
  interaction doctrine in prose and tables, with no diagram. Its sections
  include "The pipeline", "The interaction doctrine" and "Refreshing a stale
  epic".
- The page has **no section on `epic-implement`'s development path**. It
  names the skill only in passing and in "Working the ad-hoc tasks", so an
  `epic-implement` diagram has no prose to sit in.
- The `docs` site already carries one D2 diagram: `platform/architecture.d2`
  and its rendered `architecture.svg` beside `architecture.md`, which embeds
  the SVG as an image with descriptive alt text. That is the precedent this
  epic follows.
- The `docs` site deploys on every push to `develop` (`.github/workflows/cd.yml`),
  so a merged PR is visible on the site soon after it merges.

### 3.2 The visuals convention

- The convention (vergil-tooling `docs/site/docs/standards/visuals.md`) has two
  tiers: Mermaid, inline, for small diagrams such as sequences; D2, rendered to
  a committed SVG by `vrg-container-run -- vrg-diagram render`, for richer
  pictures. A visual lives beside the document it explains.
- Its templates include a Mermaid sequence template and D2 context,
  architecture and problem-and-solution templates. There is **no D2 sequence
  template**.

### 3.3 D2 against Mermaid for these diagrams

During the brainstorm the `epic-create` top layer was drawn both ways, from
the same content. The Mermaid source was about 2,000 characters, well under
Forgejo's 5,000-character default, so size did not decide it. The human
compared the two renders and chose **D2**: its layout and look read better
for this picture.

Two D2 gotchas surfaced while drawing it:

- A `;` inside an unquoted label ends the statement. In a sequence diagram the
  rest of the line is then parsed as something else, and the enclosing group
  was turned into a fourth participant column. Quote any label that holds
  punctuation.
- D2 sequence groups are labelled frames, with no loop construct. Repetition
  is shown by the frame's label (`round 1, 2, ... n`) and a closing "another
  round?" message.

## 4. Goals

1. A **top-layer sequence diagram of `epic-create`**, as approved in the
   brainstorm (§7.3), published on the `docs` site.
2. A **top-layer sequence diagram of `epic-implement`**, following the same
   conventions, designed with the human in its task.
3. A **top-layer sequence diagram of `epic-rebase`**, the same way.
4. The **prose around each diagram reviewed and brought up to date** with the
   human, not left as it stands, and written with the human where the page
   has none (§7.4, §7.5).
5. Each diagram **accepted by the human's review of the rendered site**, with
   the iterations that review asks for done within the epic (§7.6).
6. A **D2 sequence template** in the visuals convention, carrying the
   gotchas of §3.3 (§7.7).
7. The **documentation-review bookend covers diagrams** and always checks
   the org's aggregate repos, so every later epic that changes a drawn
   skill updates its diagram too (§7.9).

## 5. Non-goals

- **The audit trail.** How the planning issue, and the task issues, record
  every exchange is a separate topic. These diagrams show the architecture of
  the conversation; the planning issue appears only as the skill's required
  input. The prose around each diagram says the exchanges are recorded in the
  issues and links to where that is documented. Any diagram of it is
  follow-on work.
- **Lower layers.** The inside of one review round (dispatch, output checks,
  classification, the round comment) and other zoomed-in views are not drawn
  here. They may be proposed as follow-ons (§7.8).
- **Changing the skills.** The diagrams describe the skills as they are. A
  mismatch found while drawing is fixed in the diagram, or raised as a
  separate issue against the skill, never by editing the skill in this epic.
  The one exception is the documentation-review bookend's wording (§7.9),
  which this epic changes so that the diagrams stay current.
- **The visual companion's port forward.** Since vergil-project/vergil-tooling#5694,
  Lima agent VMs forward no automatic ports, so the companion is reached
  through an SSH tunnel for now. Restoring a standard forward is
  vergil-project/.github#2159, in planning.
- **Verifying rendering on Forgejo**, as in #2053.

## 6. Anti-goals

- **A diagram dropped into stale prose.** A picture beside text that no
  longer matches the skill is worse than no picture.
- **A picture that replaces the text.** The prose stays complete without the
  diagram; the D2 source is committed and readable.
- **A diagram that disagrees with its skill.** The skill text is the source of
  truth; the diagram is checked against it, stage by stage, when it is drawn,
  and kept in step afterwards by every epic's documentation review (§7.9).
- **Acceptance by a green PR alone.** A diagram is done when the human has
  looked at it on the rendered site and is satisfied.

## 7. Design

The context of the change, across the fleet's repos:

```mermaid
flowchart LR
  plugin["vergil-claude-plugin<br/>epic-create, epic-implement,<br/>epic-rebase skills<br/>(what is drawn)<br/>CHANGED: doc-review covers diagrams,<br/>always checks aggregate repos"]
  tooling["vergil-tooling<br/>visuals convention,<br/>vrg-diagram render,<br/>NEW: D2 sequence template,<br/>CHANGED: tier guidance, shared style,<br/>sweep-scope text"]
  containers["vergil-containers<br/>pinned D2 binary"]
  docs["docs<br/>management/workflow.md<br/>NEW: three sequence diagrams,<br/>refreshed prose"]
  github[".github<br/>this epic's spec and plan"]
  containers --> tooling
  tooling --> docs
  tooling --> github
  plugin -. depicted in .-> docs
```

### 7.1 Approaches considered

- **Format: Mermaid or D2.** Both were drawn (§3.3). Mermaid needs no render
  step and has a native loop block; D2 gives a better layout and look and
  matches the site's existing architecture diagram. The human chose D2.
- **Shape: one detailed end-to-end diagram, or layers.** One diagram holding
  every stage and every step inside a review round would run to hundreds of
  messages. The human chose layers: a top layer per skill, three columns at
  the skill-call level, with lower layers left as follow-ons.
- **Scope: `epic-create` alone, or the three lifecycle skills.** `epic-create`
  alone is a single docs PR, which is a task, not an epic. The human chose
  the three skills, plus the template, the prose review and the iteration on
  the rendered site.

### 7.2 Conventions every top-layer diagram follows

- **Three columns, left to right:** the human, the skill being drawn (the
  driving agent), and what it calls. For `epic-create` the third column is
  "Skills epic-create calls". For `epic-implement` and `epic-rebase` the
  third column is settled with the human in their tasks (for
  `epic-implement`, likely the sub-agents it dispatches).
- **One labelled frame per stage,** in the skill's order.
- **A stage the human repeats is labelled as rounds:** `round 1, 2, ... n
  (usually 2+, no limit)`, ending with the human's "another round? (repeat
  until satisfied)". There is no fixed round count. The human stops a stage
  once satisfied, which is usually after two rounds or more, and has run to
  five or six on complex epics.
- **Artifact versions as notes** on the skill's column, so the reader sees
  what each stage produces (for example `spec v1 (initial)`, `spec final`).
- **Autonomous stages are marked as such** in their frame label.
- **The diagram ends with the hand-off** to the next skill in the lifecycle.
- **No audit-trail column** (§5).
- **D2, in the shared style,** in a source beside the page it explains, with
  the SVG rendered from it and committed in the same commit. For a sequence
  diagram the shared style means the pinned D2 version and its render only:
  the convention's layer classes (host, VM, containers, forge) do not apply
  to a sequence's participants and are not used.

### 7.3 The `epic-create` top layer (approved)

![epic-create top layer: the human starts epic-create on a planning issue;
bootstrap creates the epic and docs task; the brainstorm with
superpowers:brainstorming produces spec v1; spec pushback rounds with
paad:pushback revise it; the human's spec review gives the final spec;
superpowers:writing-plans writes plan v1 autonomously; plan pushback rounds
give the final plan; alignment rounds with paad:alignment reconcile the spec
and plan; then tasks are filed, the docs PR passes merge review and merges,
and the epic is ready for epic-implement.](diagrams/epic-create-sequence.svg)

The source is [`diagrams/epic-create-sequence.d2`](diagrams/epic-create-sequence.d2).
The stages it draws, in order:

1. The human runs `/epic-create <planning issue>`; **bootstrap** creates the
   epic and its documentation task.
2. **Brainstorm:** `superpowers:brainstorming` asks the human one question at
   a time until the human approves the design. Output: **spec v1**.
3. **Spec pushback, round 1..n:** `paad:pushback` in a fresh `paad-delegate`
   sub-agent; `epic-create` walks the human through the findings one at a
   time, the human accepts, rejects or drops each, the spec is revised and
   the round committed, and the human decides whether to run another round.
4. **Spec review:** the human edits the spec and says it is done. Output:
   **spec final**.
5. **Plan (autonomous, non-interactive):** `superpowers:writing-plans`.
   Output: **plan v1**.
6. **Plan pushback, round 1..n:** the same shape as spec pushback, on the
   plan. Output: **plan final**.
7. **Alignment, round 1..n:** `paad:alignment` on the spec and plan together,
   the same shape; either or both may be revised.
8. **Publish and hand off:** with spec and plan final, the tasks and bookends
   are filed, the docs PR passes `vergil:merge-review` and merges, publishing
   the spec and plan, and the epic is ready for `epic-implement`. The
   diagram draws the usual path, where the agent submits the docs PR and it
   merges on green; the prose beside it notes the other branch, where a docs
   repo that forbids agent submits leaves the PR for the human's submit.

The source in this directory is the approved draft, and stays here as the
draft of record. The implementing task copies it beside the workflow page;
the `docs` copy is the maintained one. The task may adjust labels to fit the
page, but not the structure, without the human.

### 7.4 The `epic-implement` and `epic-rebase` top layers

Each is designed in its own task, with the human, the way the `epic-create`
layer was: drafts rendered and shown, iterated until the human approves, then
committed. Each follows §7.2.

- **`epic-implement`** is the more involved one. Its sub-agents work
  asynchronously from the human, and the way it records their progress in the
  issues is the part the human most wants made clear, at the top layer's level
  of detail. The audit-trail detail itself stays out (§5). The page has no
  section for it to sit in (§3.1), so its task writes one with the human, at
  the top layer's level: how `epic-implement` picks runnable tasks and
  dispatches each to a `vergil:task-runner`, how sub-agents review the work
  before it merges (`vergil:merge-review` and the rulings it brings to the
  human), the merge watch and repair, the stops where it waits for the
  human, and the hand-off to the closing bookends. "Working the ad-hoc
  tasks" stays a section of its own.
- **`epic-rebase`** refreshes an epic planned and left unbuilt; its diagram
  shows where it sits between `epic-create` and `epic-implement`.

### 7.4.1 Interactive tasks

The three diagram tasks, one per skill, are **interactive**: each needs the
human present for the design (above) and for the prose review (§7.5). They
are a special case. The human runs each one with `/vergil:issue-implement
<ref>` in a main session, working with the agent.

`epic-implement` has no stop keyed to an interactive code task: it
dispatches every runnable code task to a `vergil:task-runner`, and only a
validation or deployment task marked `Mode: live-change` is kept for the
human. So each interactive task says so in the first lines of its body:
that it is run interactively with the human, never by a task-runner, and
that an agent that receives it with no human present stops at once,
changes nothing, and hands it back to the human. A task-runner that
reaches one reads the statement before anything else and ends its run; no
skill defines an outcome for this, so the run reaches the human as one
that ended in error, which `epic-implement` stops on. A task category for
interactive work that `epic-implement` never dispatches is
vergil-project/.github#2162, outside this epic.

The other tasks (the template, the bookend wording, the validation tasks of
§7.6) run as usual.

### 7.5 Reviewing the prose first

Before a diagram goes onto a page, the agent and the human read that page
together, section by section, against the skill as it stands, and bring it up
to date in the same task. Where the page has no prose for the diagram to sit
in (`epic-implement`, §7.4), they write it together, against the same skill
text. The diagram is then placed where it explains the
prose next to it. The prose:

- introduces the diagram and reads it in a few lines, so the page is complete
  without the picture;
- states that every exchange shown is recorded in the issues (the planning
  issue for `epic-create`), linking to where that is documented (§5);
- keeps the existing links to the skill references and the review doctrine.

The diagrams' home is `docs` `docs/site/docs/management/`, beside
`workflow.md`, with each `.d2` source and its `.svg` side by side, as
`platform/architecture` is. Whether a diagram sits in an existing section of
`workflow.md` or warrants its own page is decided during that review.

### 7.6 Acceptance by the rendered site, and iteration

A diagram task's PR merging is not its acceptance. Once it merges, the `docs`
site redeploys from `develop`, and the human reviews the rendered page.

Acceptance is carried by one `validation` task per diagram, blocked by that
diagram's task. Its `## Preconditions` is a human-attested statement: a
comment posted from the human's own login on the task, saying they have
reviewed the rendered page, at its URL, and accept it; a comment from an
agent identity never counts. Until that comment exists, a run of
the task stops with `blocked: preconditions not met` and closes nothing, so
the agent never judges the page itself. A change the human asks for is filed
as a follow-up task of this epic, and the precondition stays unmet until a
later review of the rendered page passes. So the epic's closing bookends
cannot become runnable before every diagram is accepted, and the cycle
repeats until the human is satisfied.

`epic-implement` defines no stop for this precondition: its stop list names
a task blocked on a release or on a human-gated deployment precondition,
not a validation waiting on the human's review of a page. So a run that
finds no attestation ends blocked and reaches the human at the gate, and
each `epic-implement` re-entry before the attestation may run the task
again, posting another `blocked` comment and changing nothing else. That
repetition is harmless. A defined category for human-gated work is the kind
of change vergil-project/.github#2162 covers, outside this epic.

### 7.7 A D2 sequence template

Add a D2 sequence template to the visuals convention in vergil-tooling, as
`visuals-templates/sequence-d2.d2`, its rendered `sequence-d2.svg` and its
page `sequence-d2.md`, listed beside the existing Mermaid sequence template
(`sequence.md`), which stays, for small inline sequences. The distinct stem
keeps the convention's one page per template. The template encodes §7.2's
conventions (three columns, stage frames, a rounds frame, artifact notes) in
the shared style as §7.2 defines it for sequences, and its page records the
gotchas of §3.3.

The convention's tier guidance in `standards/visuals.md` ("Two tiers and
placement"), which lists sequences as a Mermaid use, is updated in the same
change: Mermaid for a small inline sequence, D2 for a sequence with stage
frames or one too rich for Mermaid. Its "Shared D2 style" section, which has
every D2 source copy the layer-class block in, is amended in the same change:
a sequence diagram uses the pinned D2 version and its render only, and does
not copy the layer classes (§7.2).

### 7.8 Further diagrams found along the way

Reviewing the pages is expected to surface other places where a diagram would
explain better than prose. Each is captured as a follow-on, not drawn in this
epic: a follow-on task of this epic when it is small and the human wants it
now, otherwise an intake item. The retrospective records them.

### 7.9 Keeping the diagrams current

The diagrams live in `docs`, and the skills they draw live in
vergil-claude-plugin, so a skill change can leave its diagram behind without
any check noticing. Every epic already ends with a documentation-review
bookend that sweeps the docs in every repo its changes touch, so an epic
that changes only a skill never reaches `docs`. This epic changes how that
bookend is specified, wherever the fleet's documentation specifies it: in
the plugin (`epic-create`'s bookend description, and any skill or reference
that restates it), and in the fleet docs outside the plugin that restate
the sweep's scope, vergil-tooling `docs/site/docs/standards/github-issues.md`
(which says the sweep covers "every repo the epic touched") and `docs`
`docs/site/docs/management/epics-and-tasks.md`. It changes them in two
ways:

- the sweep treats diagrams as documentation, so a change to the text a
  diagram illustrates, or to the process it draws, updates the diagram and
  its rendered image in the same sweep;
- every sweep checks the org's `docs` repo and its profile repo (`.github`
  on GitHub, `.profile` on Forgejo), whether or not the epic touched them,
  because they hold the aggregate documentation that describes the other
  repos, these diagrams among it.

This is the only skill change in the epic (§5), and it is small enough to
ship inside it rather than as separate work. The plugin's text changes with
the skill. The two fleet docs are brought into line by this epic's own
documentation review, which names them in its scope: it updates the `docs`
page itself and files a per-repo doc task for the vergil-tooling one.

## 8. Left to the builder

- The exact placement of each diagram on its page, and whether a skill's
  diagram warrants its own page (decided with the human in the prose review,
  §7.5).
- Label wording, to fit the page, without changing a diagram's structure.
- The alt text of each embedded SVG, written as the existing architecture
  diagram's is: a sentence or two that carries the picture's content.
