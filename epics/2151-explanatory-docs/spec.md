# Documentation that explains Vergil — design

- **Epic:** vergil-project/.github#2151
- **Planning issue:** vergil-project/.github#2130 (review history is in its comments)
- **Status:** draft, in design review

## 1. Intent

The code Vergil's owner publishes is, in practice, the body of work that shows
what they can do. People who come across it need to be able to tell what it
is, why it was built and how it works. Today they cannot, because the docs
don't say.

The readers are **evaluating engineers**: potential employers, coworkers and
collaborators who arrive cold at the org hub, the org profile or a repository.
The bar is the experience that started this epic. The owner found a tool on
GitHub whose docs gave no sense of what it was, and had to ask an agent to read
its code just to find out whether it mattered to them. Vergil's docs must not
put a reader in that position.

### 1.1 What the docs have to convey

- **What Vergil is.** It is a working software factory, in daily use for about
  a year, and also an experiment. The experiment asks whether one engineer
  can build software almost automatically with AI agents, working at the
  level of spec, plan, architecture and design without reading or writing the
  implementation. The experiment is the *why*; the factory is the *what*.
- **What it has produced.** Real output, not a toy. The work produced under
  the `logical-minds-foundry` org in about three months was built with Vergil.
  Since then the factory has mostly been improving itself. All of it, Vergil
  and its output alike, is public and released under the MIT license.
- **Where it is going.** The forge is moving from GitHub to a self-hosted
  Forgejo, toward a self-sufficient engineering environment at home that is
  built up layer by layer.
- **What it is not.** It is not a product, and nobody else is meant to install
  it. It is bespoke tooling, shared the way a company might share parts of its
  internal platform, so that others can take ideas from its design.

### 1.2 The diagnosis

Recon for this design found three things:

- **The reference is fine.** The `vergil-tooling` site is mostly reference:
  33 reference pages, 44 standards and the release notes.
- **The `docs` hub already explains things, but not what or why.** It has
  explanation-style pages under Platform and Management (architecture with a
  D2 picture, workflow, epics and tasks, tools and skills). Its home page says
  what Vergil is in one line ("a fleet-management and repository-governance
  system") but not why it exists, what it has produced, or how it relates to
  what the reader already does. Its Getting Started page is a one-line TODO.
- **The opening lines are stale.** The `vergil-tooling` README is still titled
  "Standard Tooling" and opens with "shared development tooling for all
  managed repositories". The `vergil-project` org profile's "a lab, not a
  product" section is the one place that does position the project.

## 2. Context

```mermaid
flowchart LR
  human(["Engineer (Vergil's owner)"])
  reader(["Evaluating engineer<br/>employer, coworker, collaborator"])

  subgraph plugin["vergil-claude-plugin"]
    docs["docs skill<br/>modes: story, audit, cold-read"]
    coldreader["cold-reader agent<br/>no tools"]
  end

  subgraph tooling["vergil-tooling"]
    std["Documentation standard<br/>front-door questions, Diátaxis, C4 mapping"]
    vis["Visuals convention<br/>context / architecture templates"]
    pkg["vrg-docs-package<br/>packages listed pages from local clones"]
    readme["README<br/>(rewritten)"]
    site["Site home and Getting Started<br/>(rewritten)"]
  end

  subgraph hub["docs repo (org hub)"]
    record["Story record<br/>story/vergil-project.md"]
    home["Home page"]
    start["Start here<br/>(reading path)"]
    expl["Explanation section<br/>incl. Ideas worth taking"]
  end

  profile[".github org profile"]
  intake["Intake: one follow-on<br/>epic per other org"]

  human -->|interviewed by| docs
  docs -.->|story mode writes| record
  std -.-> docs
  vis -.->|C4 levels| std
  record -.-> home
  record -.-> start
  record -.-> expl
  record -.-> profile
  record -.-> readme
  record -.-> site
  profile -.->|docs link repointed| home
  docs -.->|audit / cold-read| hub
  docs -.->|cold-read calls| pkg
  pkg -.->|reads page list| record
  docs -.->|page text only| coldreader
  reader --> home
  reader --> readme
  reader --> profile
  docs -.->|at close| intake
```

Solid lines exist today; dashed lines are what this epic adds or rewrites.

## 3. Goals, non-goals and anti-goals

### 3.1 Goals

1. The Vergil story is told **once**, in a canonical story record, and every
   front-door surface is drawn from it.
2. The `vergil-project` front door (§5.4) answers the front-door questions
   (§5.1) for a reader who has never seen the code.
3. Agents have repeatable tools to capture a story, audit a doc set and check
   it cold, so the follow-on epics for the other orgs are mostly mechanical.
4. The cold-read check gets a first, rough check of whether it can be
   trusted: its results on today's docs and on the rewritten docs are
   recorded against the owner's own reading, so we have early evidence
   before relying on it in the follow-on epics. A few runs is a crude
   approximation, not a statistical calibration, and the record says so.

### 3.2 Non-goals

- **Other orgs.** `logical-minds-foundry` and `mnemosys-project` each have a
  different purpose, and their docs will look different. Each gets its own
  follow-on epic, filed as an intake item when this epic closes (§5.6). Work
  on `logical-minds-foundry` is on hold. The inactive orgs, which have no
  `docs` repo, are out of scope altogether.
- **Other member repositories' READMEs** of `vergil-project`, apart from
  `vergil-tooling`. Once the tools are proven, that is a sweep for a
  follow-on epic (§5.6).
- **A Diátaxis restructure** of the `vergil-tooling` site, also a follow-on
  epic (§5.6).
- **Mechanical prose checks**: Vale and Doc Detective stay deferred. They fix
  mechanics, not understanding.
- **Moving the docs to Forgejo.** Hosting is out of scope. The story describes
  the move as direction, and nothing written here should assume GitHub stays.
- **Wiring `audit` and `cold-read` into every epic's documentation review.**
  That is a candidate follow-on once the checks have proven out.

### 3.3 Anti-goals

The epic fails, even if every task closes, if the front-door surfaces
(§5.4) or the Start here reading path:

- present Vergil as a product, or offer an install path, a quick start or
  any suggestion that the reader could adopt Vergil as it stands;
- read as marketing copy rather than an engineer's account of their work;
- tell the story differently on different surfaces.

This anti-goal is about how Vergil is presented, not about hiding how it
runs. Vergil is the owner's own tooling, but what it produces can be
installable by others: for example, the products the `logical-minds-foundry`
work was heading toward. The pages that document Vergil's own install
mechanisms stay, because they describe how the fleet gets the tooling onto
the macOS host, into the VMs and into the containers. These are the
`vergil-tooling` README's setup notes, the `vergil-tooling` site's pages and
the hub's package repository page. Where a front-door surface links to them,
it presents them as the fleet's internal machinery, never as an invitation.
The `vergil-tooling` README keeps its setup notes, below the story, under a
heading that says they are for working on the repository.

## 4. Approaches considered

Three ways to build the tooling were considered.

- **A. Three separate skills**: a new story interview, an adopted third-party
  Diátaxis skill and a new cold-read skill. Rejected: every Diátaxis candidate
  surveyed is a prompt, not a rule-based tool, so adopting one saves little.
  It would also add another outside plugin with its own policy doc, as paad
  and superpowers have.
- **B. One `docs` skill with modes** (`story`, `audit`, `cold-read`), following
  the mode pattern of `epic-review` and `summarize`, with the audit mode built
  from the Diátaxis framework itself. **Chosen.** There is one skill to
  maintain and no new dependency, and the three modes share the standard and
  the story record. This departs from the planning issue's initial leaning to
  adopt a Diátaxis skill; the candidates are still read for ideas (§5.2).
- **C. Standard plus interview only**, with the audit and cold read as manual
  procedures written into the standard. Rejected: agents get no repeatable
  check, and a manual cold read drifts into "it looked fine".

The scope was also chosen from three options: tooling only; tooling plus one
proving pass over the front door; or tooling plus a full Diátaxis
restructure. **Tooling plus one proving pass** was chosen, so the tools are
proven on the pages readers land on first. Tooling alone would leave them
untested, and a full restructure is several epics in one.

## 5. Design

### 5.1 The documentation standard

A new standard page in the `vergil-tooling` site, under Standards →
Authoring, beside the markdown and visuals standards. It defines:

1. **The front-door questions** that an org's front door must answer for a
   cold reader: what it is, why it exists, how it works, what it has produced
   and where it is going. It also requires the front door to say plainly what
   the thing is *not*, where that matters (for Vergil: not a product, not
   installable).
2. **The four Diátaxis types** (tutorial, how-to, reference, explanation),
   with a one-line test for each, and the rule that a page is one type.
   Tutorials and how-tos are optional for an org whose code is not meant to be
   used by others; reference and explanation are not.
3. **Positioning against the reader's own practice.** Positioning follows
   April Dunford's *Obviously Awesome*: a reader understands a new thing by
   fitting it to what they already do. When nothing is being replaced, the
   alternative is the reader's current practice (for Vergil, building software
   with AI coding assistants while reviewing every diff). The opening line
   follows the Good Docs Project README pattern, "Unlike (alternative),
   (project) (verb) (noun)…", but the line is about ideas and approach, not
   adoption.
4. **The C4 mapping onto the visuals convention.** The convention's *context*
   template is C4 level 1 (context) and its *architecture* template is C4
   level 2 (container). The standard says which to use where on a front door.
   No new diagram tooling is added. arc42 is cited as the checklist for what
   an architecture explanation covers (goals, constraints, solution strategy,
   building blocks, decisions), not as a required document structure.
5. **The story record format** (§5.3).

### 5.2 The `docs` skill

A new skill in `vergil-claude-plugin`, invoked as `/vergil:docs <mode>`, with
three modes. It works for any org that follows the fleet's standard org
layout (§5.3), not only `vergil-project`. The skill and its agents are the
start of a standing technical-writing capability: machinery applied
throughout the regular workflow to keep the fleet's public face
comprehensible, rather than documentation done last. This epic builds and
proves the first pieces; wiring them into every epic is a follow-on (§3.2).

- **`story <org>`**: interviews the human, one question at a time, to write or
  update the org's story record (§5.3). It asks only what the human alone
  knows (history and motive). It drafts
  everything else from the repositories and the existing docs, for the human
  to correct. Voice-to-text answers are paraphrased into written prose, never
  quoted. The record lands through the normal worktree and PR flow in the
  `docs` repo.
- **`audit <org> [<paths>]`**: classifies each page as one Diátaxis type (or
  as mixed), lists the front-door questions that no page answers, and
  reports pages that contradict the org's story record. With no paths it
  audits the pages the record lists. It shares the other modes'
  precondition (the org's `docs` repo, §5.3). It reports and never edits.
- **`cold-read <org>`**: packages the org's front-door pages, as the org's
  story record lists them (§5.3), and hands that package alone to a fresh
  **cold-reader agent** that has **no tools** (no web, file or shell
  access). The pages are read from the fleet's local clones, not fetched
  from the web: each listed path is read verbatim from its repository's
  clone, fetched first and read at the ref the org's docs publish from, so
  the package holds exactly the source of what is published, with no
  summary and no site chrome. A listed path that is missing or empty fails
  the run. The report records each page's repository, path, ref and size.
  The packaging is deterministic, so it is a tested `vergil-tooling`
  command, `vrg-docs-package`, that the mode calls, not prose the agent
  follows.

  The cold-reader agent is a deliverable of its own: a new agent in the
  plugin, alongside the task runner and the merge reviewer. Its definition
  gives it an empty tools list, never a rule in its prompt; if the harness
  does not treat an empty list as no tools, the builder stops for the owner
  rather than falling back to a denylist. That list is the whole guard. The
  reader is not sealed: Claude Code loads some background into every
  subagent (the user's global instructions, and the session's working
  directory's project instructions and git status), and a subagent runs in
  the session's working directory. So every report records the working
  directory the reader ran in, and says the reader may carry that
  background about Vergil. The cold read is therefore a rough check that
  informs the owner's reading (§5.4), not a sealed experiment. The report
  names the agent type that ran.

  The package may include the pages the front door links to directly, so
  the reader sees what a reader who follows one link would see. Which of
  them are listed is the owner's decision, made in the story interview and
  stated in the record, so every measurement packages the same kind of
  page set. The reader
  answers the front-door questions in its own words. The mode then compares
  its answers with the story record, question by question, and reports a
  match, a partial or a miss for each, with the reader's answer quoted. The
  report lists every page the reader was given.

Before the skill is built, one task reads the six candidate Diátaxis skills
named in the planning issue (travcunn, moiri-gamboni, keithpatton, oxide,
canonical, anivar) and records, in the epic directory, what each does well.
Ideas are borrowed only where the licence allows, with attribution.

### 5.3 The story record

One file per org, `story/<org>.md`, in **that org's own `docs` repo**. An
org in scope follows the fleet's standard org layout, which gives it both a
`.github` and a `docs` repo, so a `docs` repo is a precondition: the skill
refuses an org without one, naming the missing repo. It sits outside the published site: it is agent input, not a page.
Keeping it with its org keeps the standard org-neutral, so a new org needs no
`vergil-tooling` release to be documented. It is public like the rest of
the repository, and holds only what the docs will say. It holds:

- the answer to each front-door question, in the owner's words as paraphrased
  and approved;
- the positioning: the reader's alternative and the "Unlike X…" line;
- the transferable ideas, each with a pointer to where it lives;
- the org's front-door pages, each as a repository and a path within it
  (with its published URL for readers of the record): the pages `cold-read`
  packages;
- the date of the last interview.

Every front-door surface is written from the record. When the story changes,
the record changes first and the surfaces follow.

`audit` and `cold-read` read the record as published, from the fleet's local
clone of the org's `docs` repo, fetched first and read at the branch the
docs publish from, the same way they read the pages. They never read it from
whatever directory the session happens to be in, or from a clone's
unfetched working tree.

### 5.4 The proving pass: the `vergil-project` front door

1. **Story interview.** Run `story vergil-project` with the owner, producing
   `story/vergil-project.md`. It lists today's front-door pages, which the
   baseline reads, and it is what the baseline is scored against.
2. **Baseline.** Before anything is rewritten, the owner first records their
   own reading of today's front door: match, partial or miss for each
   front-door question, without seeing any reader's answers. Then run
   `audit` once and `cold-read` three times on the same pages, and commit
   the owner's reading and the reports, with the per-question spread across
   the three runs, to `epics/2151-explanatory-docs/`. The cold read is
   expected to miss most questions.
3. **Rewrites from the record:**
   - the **hub home page**: what Vergil is, the "Unlike…" line, what it has
     produced and where it is going, ahead of the existing section map, which
     the navigation standard still requires;
   - **Start here**, replacing the TODO Getting Started page: a reading path
     of four or five pages, in order, for an engineer sizing up the work, with
     no install steps;
   - a new hub **Explanation** section: why Vergil is built this way (the
     agent, tooling and human split, design-level engineering, the direction),
     and **Ideas worth taking**, which lists the transferable designs (the
     hook guard, the epic and task model, the hōshin cadence and others the
     interview names), each with a pointer to where it is documented;
   - the **`vergil-project` org profile** in this repo, aligned with the
     record;
   - the **`vergil-tooling` README**, retitled and rewritten from the record;
   - the **`vergil-tooling` site's home page**, whose opening section is
     rewritten from the record;
   - the **`vergil-tooling` site's Getting Started page**, retitled and
     reframed as a description of the fleet's own procedure rather than a
     quickstart for adopting the tooling;
   - the org profile's **Documentation link**, repointed from the
     `vergil-tooling` site to the hub, the org's docs front door.

   The existing Platform and Management pages stay where they are. The
   Explanation section links to them rather than moving them.

   **Stale pages found along the way are fixed here, not deferred.** When the
   audit, a cold read or the rewrites turn up a `vergil-project` page that
   looks stale or contradicts the standard or the story record, it is a
   suspect, not a verdict. Pages that each epic's documentation review keeps
   current are often accurate; pages no recent epic has touched are the
   likeliest to be stale. Each suspect is checked against the code (and the
   record) first, and the evidence goes to the owner, who decides whether it
   is rewritten in this epic, left as it is, or excluded. Nothing is
   rewritten on the assumption that it is stale. A rewrite that runs without
   the owner records each suspect it finds, with its evidence, and files
   nothing; the suspects reach the owner at the final read.
4. **Final cold read.** On the published result, the owner again records
   their own reading first, then `cold-read vergil-project` runs three
   times. Commit both beside the baseline, and compare the runs with each
   other, with the owner's reading and with the baseline. The owner's reading
   decides whether a question is missed; the cold-read runs inform it but
   do not decide it. If the owner's reading still misses a question, fix the
   docs, then repeat the owner's reading and the three cold-read runs. Where
   the runs disagree with
   each other or with the owner's reading, record that the check is not yet
   trustworthy on that question, and why. The comparison is labelled a
   rough check of a few runs, not a calibration.

The story interview, the baseline and the final read need the owner
throughout, so they are **interactive** tasks. The owner runs each one with
`/vergil:issue-implement <ref>` in a main session, never through an
unattended task runner. Each says so in the first lines of its body: that it
is run interactively with the owner, never by a task runner, and that an
agent that receives it with no human present stops at once, changes nothing
and hands it back. This is the same statement, word for word, as the
interactive tasks of epic vergil-project/.github#2157, so that a later
`epic-implement` stop keyed to it covers both. Until such a stop exists,
`epic-implement` may dispatch one to a task runner, which reads the
statement and stops, and `epic-implement` reports that stop to the owner.

### 5.5 Navigation

The hub keeps the navigation standard's limits (at most seven top-level
entries, and a home page that maps every section). Adding Explanation as a
top-level section brings the hub to seven, so Getting Started is replaced by
Start here rather than added beside it. If the count cannot hold, Explanation
goes under an existing section; the plan decides.

### 5.6 Follow-on intake

When the proving pass is done, one intake item per other fleet org is filed
(`logical-minds-foundry` and `mnemosys-project`), each naming this epic's standard and skill as its starting
point. A further intake item proposes wiring `audit` and `cold-read` into the
epic documentation review.

Two follow-ons come straight out of this epic's non-goals (§3.2), and are
filed as planning issues when the proving pass is done, so they are picked
up at the epic's close rather than lost: the sweep of `vergil-project`'s
other member READMEs, and the Diátaxis restructure of the `vergil-tooling`
site.

## 6. Constraints

- The standard and the skill follow the fleet's existing conventions:
  markdown authoring, the visuals convention, the navigation standard, and
  the plugin's skill layout.
- All edits go through worktrees and PRs in the repository that owns the file;
  each task lands in its own repo (the placement law).

## 7. Left to the builder

- The exact wording of the front-door pages, within the story record.
- The standard's page name and its place in the Authoring nav.
- The layout of the audit and cold-read reports.
- Which four or five pages Start here lists, once the record exists.
