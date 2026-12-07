# Make visuals a habitual part of the epic workflow — design

- **Epic:** vergil-project/.github#2053
- **Planning issue:** vergil-project/.github#2052 (review history is in its comments)
- **Status:** draft

## 1. Intent

Make visual representation a deliberate, habitual part of how the fleet
designs and documents its work, starting with `epic-create`. Every epic's
spec carries a context diagram and every plan a task dependency graph,
generated from the plan. Richer architecture pictures, written in D2 and
rendered to committed SVG, become possible and cheap. A convention, a shared
style and starter templates keep them consistent. The epic also ships the
first real one: an architecture diagram of Vergil itself, on the main docs
site.

## 2. Why

Nearly everything the fleet produces is text: specs, plans, epic bodies,
retrospectives and docs. Text suits agents, but much of it would be clearer
as a picture: what Vergil is and how its parts fit, how an epic's tasks
depend on each other, and where a design sits in the wider architecture.
The fleet's documentation has no diagrams at all, and earlier diagram work
was never finished.

The Superpowers brainstorming visual companion, which can show such
pictures during design, rarely appears in fleet brainstorms. Since
Superpowers v6.0.0 it is offered only when a question would read better
shown than told, fleet brainstorms are mostly conceptual, and `epic-create`
narrows brainstorming further. Left to a skill's heuristics, visuals do not
happen. Even conceptual designs benefit from a picture of the problem, the
solution and the architecture they live in, so visuals need to be built
into the workflow rather than triggered by chance.

## 3. Findings this design rests on

### 3.1 The fleet today

- **No diagrams.** The `docs` site and `vergil-tooling/docs/site` hold no
  images, SVG or Mermaid blocks. This epic sets a convention; it does not
  change one.
- **The task graph's data exists, but in no fixed format.** Recent plans
  list each task with its repo, kind, group and blockers in a delivery
  table, but the heading (`## Delivery` or `## Delivery table`), the column
  names and order, and how an empty blocker is written all vary, and older
  plans use prose lists. No tool parses the table today.
- **The docs sites are MkDocs Material** and already load
  `pymdownx.superfences`, but neither configures the Mermaid custom fence.

### 3.2 Forgejo is the primary target

The fleet is moving its development to a self-hosted Forgejo forge, with
GitHub kept as a mirror (see vergil-project/.github#1996 and #2029). So
**every visual is designed to render on Forgejo first and GitHub second, from
the same committed files.** This is a design goal that guides the choice of
formats, not a check: the fleet has no Forgejo yet, and this epic does not
verify rendering on one.

Data:

- Forgejo renders ` ```mermaid ` fenced blocks in markdown
  (<https://docs.codeberg.org/markdown/introduction-to-markdown/>).
- Forgejo refuses to render a Mermaid source over
  `[markup] MERMAID_MAX_SOURCE_CHARACTERS`, default 5000; the admin sets it,
  and `-1` disables the check
  (<https://forgejo.org/docs/latest/admin/config-cheat-sheet/>).
- Forgejo renders SVG files as images, embeddable in markdown
  (`[ui.svg] ENABLE_RENDER`, default true; same page).
- Forgejo's v17 branch bundles Mermaid 11.17.2
  (<https://codeberg.org/forgejo/forgejo/raw/branch/v17.0/forgejo/package.json>);
  #1996 targets Forgejo v17 on the stable track.

Judgment: the fleet runs its own Forgejo, so the Mermaid size limit is a
setting, not a constraint. If a large task graph exceeds it, the fleet's
Forgejo configuration raises it.

### 3.3 Mermaid and D2 compared

During the brainstorm one picture of Vergil's architecture was drawn three
ways: as a Mermaid flowchart, as a Mermaid `architecture-beta` diagram and in
D2 (rendered with D2 0.10.1 and the ELK layout). Both Mermaid sources parse
under Mermaid 11.17.2.

- **Mermaid** renders natively on both forges, so it suits small diagrams
  inline in markdown. Its layout is automatic, with little control over
  placement, and its look is plain. The architecture type is marked beta
  (<https://mermaid.js.org/intro/syntax-reference.html>).
- **D2** (<https://d2lang.com>) gave a much better layout and look, and its
  source reads as clearly as Mermaid's. Neither forge renders it natively,
  so it needs a render step from source to SVG, a single command.

The human chose both: Mermaid for small inline diagrams, D2 for
architecture and other rich pictures. The render step is accepted, since
committing a rendered diagram is not committing compiled code.

## 4. Goals

1. A **visuals convention**: the two tiers, where visuals live, which docs
   must carry which visual, and the Forgejo-first rule.
2. A **`vrg-diagram` command** in `vergil-tooling` that renders D2 and
   generates an epic's task graph, with a **fixed delivery-table format**
   for plans that it reads.
3. A **pinned D2 binary** in the `vergil-containers` image, so rendering runs
   through `vrg-container-run` and gives identical output everywhere.
4. **`epic-create` produces visuals by default**: the context diagram drawn
   in the brainstorm, carried in the spec, the task graph in the plan, and
   both checked by the review rounds.
5. A **shared D2 style and starter templates**, so visuals are consistent
   and cheap to produce.
6. **Mermaid rendering in the six Vergil docs sites** (§7.6), and in the
   docs site of every new repo.
7. **The Vergil architecture diagram**, polished and published once, on the
   main `docs` site, as the first real D2 diagram and an end-to-end proof of
   the pipeline.

## 5. Non-goals

These are follow-on work, not part of this epic:

- Visuals in `epic-implement` (progress against the task graph, from the
  live issues' `Blocked-by:` links) and new visuals in `epic-rebase` (what a
  rebase changed). Keeping a rebased plan's task graph current is in scope
  (§7.4).
- Mermaid in the docs sites of the `vergil-fixture-*` repos and of other
  orgs' repos. Each can add the fence when one of its pages first needs it.
- Finishing the IBM MQ lab visuals.
- A fleet-wide sweep for other places a visual earns its place.
- Native D2 rendering in Forgejo through its external renderer
  (`[markup.<name>]`). It can be added later on top of the committed SVG.
- Changing the fleet's Forgejo build. The Mermaid size limit is recorded as
  a requirement for #1996 (§7.7), not set here.
- Verifying any visual on Forgejo (§3.2).
- Adding task graphs to plans written before this epic. An old plan gets one
  only if someone edits it into the new delivery-table format by hand.

## 6. Anti-goals

- **A visual designed to render only on GitHub**, or only on our own
  Forgejo. The same committed files are meant for both.
- **A picture that replaces the text.** Agents build on text, so a D2
  diagram's source is committed and readable, and a spec's prose stays
  complete without its diagrams.
- **Standing checks on finished documents.** Specs, plans and their
  diagrams rarely change once an epic is planned, so nothing re-checks them
  on every validation run. Whoever changes a diagram's source or a plan's
  delivery table regenerates the picture in the same commit, and an
  unchanged source renders to the same bytes, so a stale picture shows as a
  diff in review. A stale picture that slips through costs one ad hoc fix.
- **Visuals left to a heuristic.** The required diagrams are produced by
  default, and skipped only by the human's recorded waiver.

## 7. Design

The context of the change, across the fleet's repos:

```mermaid
flowchart LR
  containers["vergil-containers<br/>pinned D2 binary"]
  tooling["vergil-tooling<br/>vrg-diagram,<br/>delivery-table format,<br/>convention, style, templates,<br/>repo-init Mermaid fence"]
  plugin["vergil-claude-plugin<br/>epic-create, epic-rebase,<br/>review rounds"]
  sites["Vergil docs sites<br/>Mermaid fence"]
  docs["docs<br/>Vergil diagram"]
  github[".github<br/>epic specs and plans"]
  containers --> tooling
  tooling --> plugin
  tooling --> sites
  tooling --> docs
  tooling --> github
```

### 7.1 The two tiers

- **Mermaid**, in a ` ```mermaid ` fenced block inside the markdown it
  explains, for small diagrams: task graphs, flows, sequences and state
  machines. It renders with no build step on Forgejo, GitHub and (after
  §7.6) the docs sites.
- **D2**, for architecture diagrams and any picture Mermaid draws poorly. A
  D2 diagram is two committed files side by side, `<name>.d2` and
  `<name>.svg`, and the markdown embeds the SVG as an image. Whoever commits
  or changes the source commits the render with it.
- **Where visuals live.** A visual lives beside the document it explains:
  an epic's in `epics/<N>-<slug>/` (D2 files in its `diagrams/`
  subdirectory), a site page's in that site's docs tree. There is no central
  diagrams repository.

### 7.2 `vrg-diagram`

A new `vergil-tooling` command with two jobs:

- **`render`** turns `.d2` sources into `.svg`, with the fleet's pinned D2
  version and layout engine, through `vrg-container-run`. It is a thin
  wrapper that checks nothing in the source.
- **`task-graph`** reads a plan's delivery table (§7.2.1) and writes a
  Mermaid flowchart of its tasks and their blocker edges into the plan,
  between markers it owns, beside the table. It is generated from the plan,
  not from the filed issues: the plan exists before any task is filed.

There is no standing check, and `vrg-validate` does not look at diagrams
(§6). The agent that writes or edits a document runs these commands on it
before publishing, and the review rounds look at the result (§7.4).

#### 7.2.1 The delivery-table format

A fixed format for a plan's delivery table, written down in the convention
doc (§7.5): the section heading, the required columns by header name, the
task ID syntax (lettered sub-tasks such as `13a`, letter-prefixed
operational tasks such as `D1`, and full
`<owner>/<repo>#<N>` refs for proxy tasks), how a blocker outside the
plan is written (a full ref, drawn as its own node) and how an empty
blocker is written. `epic-create` writes every new plan's table in it, and
`task-graph` refuses any table that does not match, with an error naming
the rule it broke. Plans written before the format are left as they are.

### 7.3 The D2 binary

`vergil-containers` adds the native D2 binary, at a pinned version, to the
image that `vrg-container-run` uses, so rendering never runs on the host and
every machine renders the same SVG. `vrg-diagram render` uses it.

### 7.4 `epic-create`

In `vergil-claude-plugin`:

- **Brainstorm.** Early in every brainstorm, the agent draws the change's
  context diagram (where it sits in the fleet: the repos, tools and skills
  it touches) and shows it in the visual companion, where the human
  iterates on it. The agreed source is what goes into the spec, so the
  scratch screen and the committed diagram share one source. This happens
  by default, not when the companion's own heuristic fires. A Mermaid
  diagram is shown in a companion screen that loads a pinned mermaid.js; a
  D2 diagram is rendered with `vrg-diagram render` and its SVG shown in a
  screen. This default overrides brainstorming's just-in-time offer of the
  companion, and the plugin's Superpowers usage policy records the
  override.
- **Spec.** Every spec carries a context diagram, in Mermaid or D2 as its
  richness needs. A problem/solution view or a flow is optional.
- **Plan.** Every plan carries the generated task graph beside its delivery
  table, made by `vrg-diagram task-graph`.
- **Keeping the graph current.** Every skill step that edits the delivery
  table of a plan carrying the generated graph reruns `vrg-diagram
  task-graph` in the same commit, before any approval is asked for:
  `epic-create`'s plan-pushback and alignment rounds, and `epic-rebase`'s
  draft of the rebased plan. A plan without the graph's markers (one
  written before the format, or one whose graph was waived) is left alone.
- **Waiver.** The human may waive either required diagram when it adds
  nothing (a three-task epic in one repo, say). The waiver is a line of
  prose in the spec or plan where the diagram would be, so the absence is
  visible.
- **Review rounds.** In every pushback and alignment round, the session
  that walks the human through the findings checks that each diagram agrees
  with the text it illustrates, opening any D2 source the document embeds;
  a diagram that contradicts its document is a finding like any other.

### 7.5 The convention, style and templates

In the `vergil-tooling` docs site, which humans and agents read alike:

- **The convention doc**: §7.1's tiers and placement, the required visuals
  of §7.4, the delivery-table format of §7.2.1, the rule that a skill
  editing a plan's delivery table regenerates its task graph, the
  Forgejo-first design goal, and how to render.
- **A shared D2 style**: one fill colour per layer of the fleet (host, VM,
  containers, forge), taken from the brainstorm's architecture diagram, so
  every Vergil picture reads the same way. It is a snippet on the
  convention page that each `.d2` copies in, so every source stays
  self-contained; nothing imports it across repos or enforces it.
- **Starter templates**: D2 for a context diagram, an architecture diagram
  and a problem/solution view; Mermaid for a flow, a sequence and a state
  machine. The task graph has no template, since it is generated.

The skills point to the convention and templates rather than restating
them.

### 7.6 Docs sites

The six Vergil MkDocs Material sites, and every new repo's, configure the
Mermaid custom fence of `pymdownx.superfences`, so site pages render the
same ` ```mermaid ` blocks as the forges. Each site loads the Mermaid
runtime at an exact version, 11.17.2, with an integrity hash, rather than
whatever version the theme would fetch by default. It loads the runtime
through a theme override, ahead of the theme's own scripts, so the theme
finds it already loaded and fetches nothing of its own. The pin is the
sites' own, held for integrity and a fixed version; it does not track the
Mermaid a forge bundles, and a forge upgrade does not move it. The `vergil-fixture-*` sites and
other orgs' sites are left out (§5). The fence is added as follows:

- **New repos:** the docs-site template in `vergil-tooling`'s repo init
  (`render_mkdocs_yml`) adds the fence. `mkdocs.yml` is written once at
  repo init and is not a synced managed file.
- **Existing sites:** each is edited to add it: `docs`, and the sites of
  `vergil-tooling`, `vergil-vm`, `vergil-containers`, `vergil-actions` and
  `vergil-claude-plugin`.

D2 diagrams need nothing: the sites show the committed SVG as an image.

### 7.7 Forgejo configuration

The fleet's Forgejo must render Mermaid sources as large as the fleet's
largest generated task graph. This is recorded as a requirement on the
Forgejo build of #1996 (a note on that epic, or a task the plan files
there), setting `[markup] MERMAID_MAX_SOURCE_CHARACTERS` as needed. This
epic does not change the Forgejo build itself.

### 7.8 The Vergil architecture diagram

The brainstorm's first pass is saved as
`epics/2053-epic-visuals/diagrams/vergil-architecture.d2` and its
`.svg`. It shows the macOS host, the VERGIL-VM sandbox (Claude Code,
VERGIL-Claude-Plugin, VERGIL-Tooling, the project tree, and the
VERGIL-Containers that run inside the VM), and the forge (GitHub today,
Forgejo planned, VERGIL-Actions CI using the same images).

That first pass is a sample, kept here only as the input to the task that
publishes the diagram. The epic reviews and polishes it against the real
architecture, restyles it with the shared style, and moves it to a single
home on the main `docs` site, as its `.d2` and `.svg`. Once it is
published there, the sample is deleted from this epic's folder, so exactly
one copy is maintained. A link to it from the `.github` org profile is a
nice-to-have, not a requirement. It is the first published D2 diagram
rendered with the released tool in a repo other than `vergil-tooling`, so
it proves the pipeline end to end.

## 8. Approaches considered

- **A. Tooling first (chosen).** `vrg-diagram` in `vergil-tooling`, D2 in
  the container image, and the skills calling the command. It touches
  several repos whose releases must be ordered (container image, then
  tooling, then plugin), but it is deterministic and keeps the fleet's rule
  that every tool runs through `vrg-container-run`.
- **B. Skills only.** The agent runs `npx @d2lang/d2` itself and writes the
  task graph by hand. Cheap, but renders differ between machines, a
  hand-written graph drifts from its table, and it runs a tool on the host.
  Rejected.
- **C. Forgejo renders D2 natively.** Commit only `.d2`, rendered by a
  Forgejo external renderer. No render step, but neither GitHub nor the docs
  sites would render it, and it works only on our own Forgejo. Rejected as
  the base; it may be added later on top of A (§5).

## 9. Left to the builder

- `vrg-diagram`'s exact flags.
- The exact delivery-table format (§7.2.1), the markers around the generated
  task graph, and how the graph shows a task's kind, repo or group.
- The template and style file names and layout.
- The pinned D2 version and how the image installs it.
- The task breakdown and the release order between repos.
