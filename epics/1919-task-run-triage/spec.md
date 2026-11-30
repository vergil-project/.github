# task-run-triage: tiered triage of task-run escalations — design

- **Epic:** vergil-project/.github#1919
- **Planning issue:** vergil-project/.github#1918 (review history is in its
  comments)
- **Status:** design approved; in review

## 1. Intent

A task run stops for the human only on a genuine judgment call. Anything the
spec, the plan, the lint rules or the engineering principles already settle
is decided inside the run, recorded on the task issue, and counted, so the
human sees it after the fact instead of being asked to re-confirm it.

The agent hierarchy (an `issue-implement` driver dispatching the
`vergil:implementer` writer, under `epic-implement`) exists to save tokens
and speed delivery. Its escalation rules now work against that: nearly every
writer note reaches the human as a ruling, and nearly every ruling has an
answer already written down.

## 2. Background

### 2.1 Evidence

From epic vergil-project/.github#1818, on 2026-11-29: six tasks
(vergil-tooling #5353, #5354, #5355, #5356, #5358 and #5361) produced 8
ruling stops and about 30 non-review items. The main session recommended a
ruling for every item and the human accepted every recommendation. About 2
of the 30 needed real judgment: which command creates the run identity
(#5354), and a JSON shape change with an external consumer (#5361). The rest
were settled by the spec, the plan, the lint rules or the engineering
principles.

Each ruling-only re-run cost about 100–140k subagent tokens, plus a
human-run `vrg-scope-change` per task and the human round trip. #5354 took
about 65 minutes of run time and about 3 h 45 m waiting on rulings.

### 2.2 Root cause

Three rules in vergil-claude-plugin together make escalation
judgment-free:

1. **The writer reports everything as stopping.** `agents/implementer.md`
   puts every scope choice "even when it looks small" under `Beyond the
   issue:`, and anything but `none` there "stops the run for the human,
   whatever it says".
2. **The driver may not triage.** `skills/issue-implement/SKILL.md` ("The
   writer's notes"): "The driver does no classification of its own."
   `agents/task-runner.md`, the driver `epic-implement` dispatches, says the
   same: a non-empty `Beyond the issue:` line is the item that stops the
   run. The driver must forward every item verbatim. It does not read the
   epic's spec or plan today; only merge-review fetches them.
3. **Every departure from the literal issue needs a human scope change.**
   Doctrine §1.7 ("Scope changes"), with plans that list exact files and
   signatures, makes any departure from the literal text need a
   human-posted `Scope change`. The merge reviewer
   (`agents/merge-reviewer.md`, "The scope") judges `out-of-scope` against
   the issue body and the human's comments only, reading the spec and plan
   only to decide whether a fix stays within the design. So even an
   `accept` costs a draft, a human command and a new run.

## 3. Goals, non-goals and anti-goals

### 3.1 Goals

- Only genuine judgment calls (Tier C, §5.1) stop a task run for the human.
- Decisions the design or the principles settle are made in the run, cite
  what settles them, and leave a record on the task issue.
- An independent second check remains on every in-run decision that is not
  obvious: the merge reviewer.
- At a gate, one human reply settles all of the gate's Tier C items.
- Every task leaves counts of its triage, derived from the evidence on its
  issue, so the process can be tuned later from data.

### 3.2 Non-goals

- **No automatic tuning.** The counts are observability only. Nothing
  changes a tier, a rule or an escalation from them; any tuning is a later,
  human-approved doctrine change.
- **Operational tasks** (`issue-deploy`, `issue-validate`) keep their
  current rules in this epic.
- **The merge review's own items** (`R<n>`, `C<n>`, its stop items) keep
  their channel, `vrg-ruling`, unchanged.

### 3.3 Anti-goals

This epic fails, even if it works mechanically, if:

- the merge reviewer comes to trust agent-written text as amending scope
  (its trust boundary is an injection guard and stays as it is);
- a security item is ever tiered or settled in-run;
- a genuine judgment call (scope added or dropped, an external contract
  change, behaviour the spec leaves open) is decided without the human;
- the counts are self-reported by an agent rather than derived from the
  record.

## 4. Constraints

- **The one-release compatibility rule** between a skill and its agent
  (`docs/site/docs/agents/models.md`) applies to any change to the writer's
  result block. This design changes the block's meaning, not its lines.
- **Trust layer.** Only trusted authors' comments count as records
  (doctrine §1.2). Driver rulings are posted from the agent identity, which
  the trust layer already trusts for ruling lines.
- **New records are machine records.** Every record this epic adds that a
  tool or skill acts on (the tiered items and their driver rulings, the
  merge-review record's per-kind counts, the design-source approval) is a
  JSON machine record in the comment that carries it, validated against
  its kind's schema. Readers read only the machine record; the prose around
  it is for people and is never parsed. A record is only ever the last
  line of its comment, and each kind is read only from the comments that
  carry it, picked by a trusted author and the comment's first line: a
  record-looking line anywhere else, or in any other comment (such as a
  merge-review step comment carrying a reviewer's reply), is plain text,
  never a record and never an error. Item text written by an agent is
  data: it can never form or alter a record or a ruling line. This is the
  fleet's direction for records generally (vergil-project/.github#1932),
  applied here to everything new.
- **Scope changes come from the human's own login** (doctrine §1.7). That
  stays true for Tier C items that change scope.
- **Engineering principles.** Counts come from machine-readable records,
  not from parsing prose or from an agent's memory.
- **Delivery order.** The plugin's rules call the new tool options, so the
  vergil-tooling change is released before the plugin change that uses it.

## 5. Design

### 5.1 The tiers

The driver applies these tiers to each item the writer reports under
`Beyond the issue:`:

- **Tier A, conformance (the obvious ones).** Names forced by lint rules;
  extra tests, test helpers and fixtures; files touched only to keep the
  build or tests green; documentation the issue asked for; wording. The
  driver accepts the item and records it on the issue tagged A; the PR
  notes carry only the tally line's count of such items. The run does not
  stop. **Gate and configuration paths
  are never Tier A:** a change to a CI workflow, lint or test
  configuration, a hook or the validate configuration is Tier C, whatever
  reason the writer gives. The plan fixes the exact list of paths. Beyond
  that list, a file touched only to keep the build or tests green is Tier
  A only when it is a source or test file, by the source extensions
  vergil-tooling's language definitions give for the repo's languages;
  every other file (configuration of any language, or of none) is Tier C,
  so a language added later fails safe.
- **Tier B, settled by the design or the principles.** A departure from the
  literal issue or plan that the spec, the plan or the engineering
  principles (below) determine (for example, a traceback that the
  no-silent-failures principle says must be a named exit, or a rule the
  spec spells out). The driver decides it and, where the ruling needs a
  change, re-dispatches the writer to make it in the same run. Only once
  the ruling is carried out (the change committed, or no change needed)
  does it record the item tagged B, with the passage it cites as its
  driver ruling. If the change cannot be made, the item is Tier C instead.
  The run does not stop, unless the merge reviewer challenges it (§5.4).
- **Tier C, genuine judgment.** Scope added or dropped; a change to a
  contract with an external consumer (an output shape, a command's
  interface another component relies on); behaviour the spec leaves open;
  anything the driver cannot settle by citing a passage. The run stops for
  the human, as today, under `Awaiting a ruling`, and every Tier C item
  carries the driver's recommendation.

**The engineering principles** are exactly the `## Engineering principles`
section inside the template region of the task repo's `CLAUDE.md` (between
the `vergil:template:claude-md` markers), read at the base revision. That
region is held word for word to vergil-tooling's
`src/vergil_tooling/data/claude_md_consumer.md` by the repo-config drift
check, so it changes only through a vergil-tooling release, a human action,
and never from the branch under review. A Tier B citation names one of
those principles by its leading sentence, verbatim, and the citation is
checked against that extraction; general best practice is not a citation,
and an item that rests on it is Tier C.

**Tiers A and B are limited to the task's own work.** Tier A covers only
changes the writer made, in its categories above, which may lie outside
the code the task directs (a file touched to keep the tests green, a new
test helper). Tier B covers a change, made by the writer or to be made on
a re-dispatch, only inside the code the task's issue or plan entry directs
it to change. An item about a problem anywhere else (a bug in a test fake
or helper the task was not asked to change, say), or one that needs a
follow-up issue, is Tier C, whatever category it names or principle it
cites.

**When unsure, Tier C.** An item the driver cannot place with confidence,
or one that fits more than one tier, is Tier C. Stopping stays the default
whenever the run cannot show an item settled.

**Security items are never tiered.** They are screened against doctrine
§1.6 first, as today, and keep their own path entirely.

### 5.2 The writer

The writer's result block keeps its lines and its format. `Beyond the
issue:` still lists every scope choice, every change the issue did not ask
for and every open question. What changes is its meaning: a non-empty value
no longer stops the run by itself; it is the driver's input to triage. The
implementer definition says so, and still tells the writer never to decide
an open design question itself.

### 5.3 The driver

`issue-implement`'s "The writer's notes" replaces "the driver does no
classification of its own" with the triage of §5.1, and
`agents/task-runner.md` changes to match. The driver:

- before triage, fetches the epic's design sources with the same tool as
  merge-review (the spec and plan in the epic's directory in its home
  repo, at its `develop`, the plan without its Evolution log, §5.5), so the
  driver and the reviewer read the same text, and reads the engineering
  principles through the same tool extraction at the base revision (§5.4).
  With no design sources (an ad-hoc task), sources that cannot be
  determined, or a failed fetch, nothing can be cited from the spec or
  plan: an item that would need such a citation is Tier C;
- tiers each item, citing for a Tier B item the spec or plan section or the
  engineering principle that settles it; a spec or plan citation must bear
  on this task's issue, as §5.4 limits the design sources;
- records every item on the task issue with `vrg-non-review-item post`,
  with its tier in the comment's machine record (§5.7): Tier A and B items
  in a comment that does not ask for a ruling, Tier C items under
  `Awaiting a ruling`;
- records each Tier B item's driver ruling (its citation) in that machine
  record, kept apart from `Human ruling:` so the record never confuses the
  two, and only once the ruling is carried out (§5.1);
- stops only if any Tier C item is pending; Tier A and B items count as
  settled once recorded.

The non-review gate of doctrine §1.7 keeps its rule (an item counts as
settled only with a trusted author's record of its ruling on the issue).
The gate's settling records, in merge-review's "Non-review items first"
(step 2), in `issue-implement`'s checklist before `report-ready` and in
doctrine §1.7, gain one entry beside `Human ruling:` and `Recorded:`: the
item's Tier A or Tier B entry in a settled-items machine record. The gate
and the checklist learn each item's state from a tool that reads the
machine records, never by reading the prose. Merge-review's step 5 posts
any item still pending as a Tier C item with a recommendation, and never
tiers an item A or B or settles one. `issue-implement`'s "never decides an
item itself" and the checklist's "with no classification of them" change
to match.

Doctrine §1.7 is amended in two more paragraphs, and `issue-implement`'s
matching passage with them:

- **"Scope changes":** a Tier B item settled by a cited spec or plan
  passage, or by a named engineering principle, needs no human-posted
  `Scope change`, even where it alters a form, command, step, location or
  method the issue spells out. A Tier A item needs none either. Every
  other ruling that settles a question the issue leaves open, or alters
  what it spells out, still needs one.
- **"Rulings":** a driver ruling is a valid source of a ruling for a
  Tier B item, and for nothing else. Every other ruling still comes only
  from the human in the conversation or from `epic-implement`'s dispatch
  prompt.

### 5.4 The merge reviewer

The reviewer's trust boundary does not change: only the human's own
comments amend the scope. Its judgment of `out-of-scope` widens:

- Work is in scope when the issue body, the human's comments **or the
  intent of the design sources** (the epic's spec and plan, which the
  caller fetches from the epic's home repo, the plan without its Evolution
  log, §5.5) ask for it. The plan's file
  lists and signatures express intent, not an exhaustive literal
  boundary.
- The widening covers only the parts of the design sources that bear on
  this task's issue: the plan's entry for the task, and the spec
  requirements that issue implements. Work the design assigns to another
  task (an open task in `epic_open_tasks`, or, on a batch PR, another
  issue of the batch) stays `out-of-scope`, so task boundaries and the
  plan's delivery order hold.
- The engineering principles (§5.1), read from the task repo's base
  revision, are a scope source too, so a Tier B item the principles settle
  is checked against the same text the driver cited.
  `vrg-merge-review-request` extracts that section at `base_sha` and passes
  it in the request as a field of its own; a missing template region or a
  failed extraction is an error, never an empty field. The reviewer reads
  the principles only from that field.
- Tier A categories (§5.1) are never `out-of-scope`. Gate and
  configuration paths, and any file outside the directed code that is not
  a source or test file, are not Tier A, so they stay subject to the
  reviewer's `out-of-scope` judgment.
- A review run without design sources (merge-review's `D1`
  `proceed-without`) treats every Tier B departure that cites the spec or
  plan as unsupported, so it reaches the human.

The reviewer never sees the driver's tiers or driver rulings, so it checks
each Tier B decision independently, against the same sources. A Tier B
decision it disagrees with comes back as an `out-of-scope` or `defect`
finding and goes to the human through the merge review's own channel, as
today.

### 5.5 Changes to a published spec or plan

The design sources are read from `develop`, so the driver and the reviewer
follow the spec and plan as they change during the epic. Because they
widen scope (§5.4), a change to them carries the same weight as a scope
change. The protected object is the epic's **design-source set**, and it
is defined by the repository tree alone, never by text in an issue body.

- **An epic's design sources live at one fixed place:** the epic's
  directory, `epics/<N>-<slug>/`, in the epic's home, `<org>/.github`,
  with `<N>` the epic's own number (for a proxy task, its primary's). The
  design sources are that directory's `spec.md` and `plan.md` on the
  home's `develop`. The driver and merge-review find the directory in the
  tree. An epic with no such directory has no design sources. An epic
  with more than one (two slugs for one `<N>`), or a proxy task whose
  primary cannot be resolved or has no directory, has sources that cannot
  be determined: that is a stop, never a review without them (§5.3, §5.4).
- **The Documents links are for display only.** The epic body's Documents
  section still links the files for people, and `vrg-epic-docs set`
  accepts only paths of the fixed form (`epics/<N>-<slug>/spec.md`,
  `plan.md` and `retrospective.md`, in the home, for the epic's own `<N>`)
  and drops its `<repo>:<path>` form. Nothing the driver or merge-review
  reads comes from those links, so editing them changes no scope.
- **A published spec or plan** is the spec or plan in the directory of an
  open epic: a file `epics/<N>-<slug>/spec.md` or `plan.md` in an org's
  `.github` while epic `<N>` there is open. The guard is a path check on
  the PR's own repo; it searches no other repo.
- **The guard refuses a PR whose commits change the design-source set of
  an open epic** unless a human approval of that exact change exists. A
  change is:
  - a modification, rename or deletion of a published spec or plan that
    exists at the PR's base (`origin/develop`);
  - the addition of any file under a new directory `epics/<N>-<slug>/`
    when another directory for the same open epic `<N>` exists at the
    base.

  Adding a file to an epic's one directory is not a change, and neither
  is adding the epic's first directory. So `epic-create`'s docs PR passes,
  and so does a retrospective PR that adds `retrospective.md`.
- **The check holds for every head that can merge:** it runs in
  `vrg-submit-pr`, in the one PR path's agent gates (arming, and every push
  the tooling makes), and in a CI job on pull requests into `develop` that
  the required quality check depends on. That job is not part of
  `vrg-validate`, which checks only the files in a checkout; the guard
  needs GitHub reads (an epic's state, the approvals, the trusted authors)
  that the local container does not have. The daily agent merge audit also
  reports any merged change to the design-source set of an epic open at
  the time that has no matching approval.
- **The approval is made by a new human-run tool** in vergil-tooling,
  separate from `vrg-scope-change` and `vrg-ruling`, and posted from the
  human's own login under the same trust rule. Its comment carries the
  approved changes as a machine record (§4). The agent hands the human its
  command, ready to paste.
- **The approval is bound to the change, not a commit SHA,** so it
  survives `vrg-submit-pr`'s rebase, and any further edit of those files
  invalidates it.
- **No exemption.** No PR is exempt by its task or its labels: the
  retrospective's own changes (a new `retrospective.md` and Evolution
  entries) already pass, and any other change it makes needs the approval
  like any other PR.

**The plan's Evolution log is a record, not a design source.** A plan's
`## Evolution during execution` section (the section under that exact
level-2 heading, up to the next level-2 heading or the end of the file)
records what changed during the epic for the retrospective; it does not
direct the agents. The one effect an entry may have on a run is to add a
stop: a release or deployment task an entry records is a reset point for
`epic-implement`, as its plan-evolution rule says. Adding a stop never
widens scope.

- The driver and the merge reviewer drop that section from the plan when
  they read the design sources (§5.3, §5.4), so nothing in it widens
  scope.
- A PR whose only change to a published plan adds lines inside that
  section is not a change under the guard above, and needs no approval.
  Neither is one that creates the section: when the base plan has no such
  heading, a PR whose only change appends the heading and its entries
  after the plan's last line passes the same way. Either case passes only
  when the plan with its Evolution log dropped, the text the driver and
  the reviewer read, is unchanged from the base. A plan with more than
  one such heading, or a change anywhere else in a published spec or plan
  (an edit inside the section to an existing entry included), needs the
  approval.
- Each Evolution entry cites the authority for the change it records: the
  human's `Scope change`, ruling or approved new issue (doctrine §1.7).
  The entry records that decision; it never makes one.

Any other spec or plan update during an epic is therefore a human stop.

### 5.6 The gate

`epic-implement`'s gate, and `issue-implement` with the human present,
present all of a gate's Tier C items together, each with its
recommendation. The human answers once: accept every recommendation, or
accept all except named items, with the ruling for each exception. The
agent then posts every ruling line from that answer.

The Tier C items whose rulings change scope are bundled into **one**
drafted `Scope change` text per task (`vrg-ruling draft-scope`), so the
human runs one `vrg-scope-change` per task, not one per item. The existing
ordering rule stands: draft only when no ruling exchange is open.

### 5.7 Observability

`vrg-non-review-item` (vergil-tooling) gains:

- **On `post`:** a tier for each item (A, B or C), for a Tier B item its
  driver ruling's citation, and for a Tier C item the driver's
  recommendation, written into the comment's machine record (§4). Tier A
  and B items are posted under a heading of their
  own that does not ask for a ruling; Tier C items are posted under
  `Awaiting a ruling`. One `post` takes items of one kind only: it refuses
  a mix of settled (A or B) and Tier C items, so each call posts one
  comment, and the driver posts its settled items and its Tier C items in
  separate calls.
- **A Tier C recommendation starts with one ruling word** from doctrine
  §1.7's closed set (`fix`, `accept`, `decline`, `dismiss`, `file`),
  followed by its direction.
- **A `status` subcommand** that reads the task issue's trusted comments
  and reports, from the machine records and the `Human ruling:` and
  `Recorded:` lines, which items are settled and by what. The gate and the
  checklist (§5.3) use it. It recognises every `Human ruling:` form
  doctrine §1.7 defines (security and batch-stop rulings included), and
  only an item ruling on a non-review item settles it. A comment posted
  before this change (an `Awaiting a ruling` comment with no machine
  record) is never read: `status` refuses, naming it, and the remedy is to
  delete it and run the task again, which posts its open items in the new
  form. `tally` counts such a comment as a legacy comment, with no item
  count, and goes on, so a closed task from before this change still gives
  a row. A `Human ruling:` line whose item ID is in no record settles
  nothing.
- **A `tally` subcommand** that reads the task issue's trusted comments
  (the item records with their driver rulings, the human ruling lines, and
  the merge review's records) and prints the task's tally line, for
  example:

  ```text
  Triage: A 4, B 2, C 1; review: 0 out-of-scope, 1 defect (1 records); human: 1 accept, 0 fix, 0 decline, 0 dismiss, 0 file; matched recommendation 1/1
  ```

  - A, B, C: the items recorded in each tier; C is the items sent to the
    human.
  - review: the merge review's `out-of-scope` and `defect` findings on the
    task, shown beside the Tier B count and not attributed to any item.
    `tally` reads them from a machine record of per-kind counts that
    `vrg-merge-review-close` adds to its closing comment (computed from the
    run's result files), never from the closing comment's prose.
    The counts are summed over every merge-review record on the task,
    and the line also gives the number of records, so a finding raised
    again by a later run shows as repeated rather than hidden.
  - human: the human's rulings on Tier C items, counted by ruling word.
  - matched recommendation: how many of those rulings use the same ruling
    word as the item's recommendation.

The driver posts the tally line on the task issue at handoff, with the
report-ready record, and it goes in the PR notes. `epic-retrospective`
runs `tally` for every task of the epic and rolls the lines up into a table
(totals per tier, per task, and the match rate) in the retrospective.
Nothing acts on these numbers.

### 5.8 Unchanged

- The security path (doctrine §1.6 and §2.7), end to end.
- The merge review's items, IDs and channel.
- The human's ruling on every Tier C item.
- Human-posted scope changes for every ruling outside Tier A and Tier B
  (§5.3), scope added or dropped included.
- Operational tasks.

## 6. Approaches

Three ways of building it were considered:

1. **Rules only, in vergil-claude-plugin.** The driver counts the tiers and
   writes the tally line itself. One repo and no release chain, but the
   counts are self-reported, so a miscounting driver leaves wrong data.
   Rejected: it breaks the anti-goal on self-reported counts.
2. **Rules plus recording in the existing tools (chosen).** As 1, plus a
   tier and recommendation on `vrg-non-review-item post` and a `tally`
   subcommand that derives the counts from the issue's trusted comments.
   The counts can be re-derived from the record at any time. It costs a
   vergil-tooling change, a release, then the plugin change.
3. **A new `vrg-triage` tool.** The cleanest separation, but it duplicates
   `vrg-non-review-item`'s ID and trust handling and adds a third item
   channel beside the two doctrine §1.7 polices. Dropped.

Also decided: the **merge reviewer judges for itself** against the issue,
the human's comments and the design sources' intent, rather than trusting
the driver's recorded line, which would open its trust boundary to
agent-written text. The Tier B "agents work it out" pair is the **driver
and the merge reviewer**; the writer is a narrow executor and does not take
part in triage. The gate's one confirmation is **one human reply** plus one
bundled scope change per task, not a new human-run bulk command.

## 7. Delivery

1. **vergil-tooling:** the machine-record format (§4); the tier, citation,
   recommendation and headings on `vrg-non-review-item post`, and its
   `status` and `tally` subcommands; the design-source reader that finds
   an epic's directory in the tree; the human-run approval tool, and the
   guard for changes to an epic's design-source set (which passes
   additions inside a plan's Evolution log), run in `vrg-submit-pr`, the
   one PR path's agent gates, a CI check outside `vrg-validate` and the
   daily agent merge audit, and `vrg-epic-docs set`'s restriction to the
   fixed design-source paths (§5.5); the engineering-principles extraction
   at the base revision, as its own field of `vrg-merge-review-request`'s
   request and for the driver (§5.4); the per-kind counts that
   `vrg-merge-review-close` records (§5.7); each with tests.
2. **vergil-actions and this repo's CI:** the quality workflow runs the
   guard as a job of its own that the required check depends on, with the
   GitHub reads it needs.
3. **Release** of vergil-actions and of vergil-tooling (human actions), so
   CI and the plugin can rely on them.
4. **vergil-claude-plugin:** `agents/implementer.md`,
   `skills/issue-implement` (triage, the design-source fetch, its passage
   matching doctrine §1.7's "Scope changes", and the settling lines of its
   checklist before `report-ready`),
   `agents/task-runner.md`, `agents/merge-reviewer.md`, `skills/merge-review`
   (the scope, the design-source read without the plan's Evolution log, and
   the non-review gate's settling lines in "Non-review items first", steps
   2 and 5), `skills/epic-implement` (the gate, and its plan-evolution
   rule: each Evolution entry cites its authority, and "edit the plan
   freely" gives way to §5.5's guard),
   `skills/epic-retrospective` (the roll-up) and
   `docs/paad-review-doctrine.md` §1.7 (the non-review gate's settling
   lines, "Scope changes" and "Rulings").
5. **Documentation:** the versioned site docs in both repos that describe
   the writer's notes, the non-review items and the gate.

The guard of §5.5 is released before, or together with, the widening of
the merge reviewer's scope in §5.4: no plugin change that widens the scope
lands before the vergil-tooling release that carries the guard.

## 8. Left to the builder

- The display wording of the driver ruling in the prose, within §5.3.
- The approval tool's name and command line, and what binds an approval to
  a change, within §5.5.
- The machine records' schemas (each a JSON record, validated, with unknown
  keys refused), the settled items' heading, and the tally line's exact
  syntax, within §4 and §5.7.
- How the tier rubric is worded in the skill, provided it keeps the
  categories of §5.1 and the "when unsure, Tier C" rule.
- How the plan splits the plugin changes into reviewable PRs.
