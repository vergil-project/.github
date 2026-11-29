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
   writer's notes"): "The driver does no classification of its own." The
   driver holds the spec, the plan and the code, yet must forward every item
   verbatim.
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
  (doctrine §1.2). Driver ruling lines are posted from the agent identity,
  which the trust layer already trusts for ruling lines.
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
  driver accepts the item, records it on the issue tagged A, and lists it
  in the PR notes. The run does not stop.
- **Tier B, settled by the design or the principles.** A departure from the
  literal issue or plan that the spec, the plan or the engineering
  principles determine (for example, a traceback that the principles say
  must be a named exit, or a rule the spec spells out). The driver decides
  it, records the item tagged B with the passage it cites and a driver
  ruling line, and, where the ruling needs a change, re-dispatches the
  writer to make it in the same run. The run does not stop, unless the
  merge reviewer challenges it (§5.4).
- **Tier C, genuine judgment.** Scope added or dropped; a change to a
  contract with an external consumer (an output shape, a command's
  interface another component relies on); behaviour the spec leaves open;
  anything the driver cannot settle by citing a passage. The run stops for
  the human, as today, under `Awaiting a ruling`, and every Tier C item
  carries the driver's recommendation.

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
classification of its own" with the triage of §5.1. The driver:

- tiers each item, citing for a Tier B item the spec or plan section or the
  engineering principle that settles it;
- records every item on the task issue with `vrg-non-review-item post`,
  with its tier (§5.6): Tier A and B items in a comment that does not ask
  for a ruling, Tier C items under `Awaiting a ruling`;
- posts a driver ruling line for each Tier B item, in a fixed form distinct
  from `Human ruling:`, so the record never confuses the two;
- stops only if any Tier C item is pending; Tier A and B items count as
  settled once recorded.

The non-review gate of doctrine §1.7 keeps its rule (an item counts as
settled only with a trusted author's ruling line on the issue): a Tier A
item's record and a Tier B item's driver ruling line are those lines.

### 5.4 The merge reviewer

The reviewer's trust boundary does not change: only the human's own
comments amend the scope. Its judgment of `out-of-scope` widens:

- Work is in scope when the issue body, the human's comments **or the
  intent of the design sources** (the epic's spec and plan, which the
  caller fetches from the epic's home repo) ask for it. The plan's file
  lists and signatures express intent, not an exhaustive literal
  boundary.
- Tier A categories (§5.1) are never `out-of-scope`.

The reviewer never sees the driver's tiers or ruling lines, so it checks
each Tier B decision independently, against the same design sources. When
it raises an `out-of-scope` or `defect` finding on work a Tier B item
produced, that item is **escalated**: the finding goes to the human through
the merge review's own channel, as today, and the driver records the link
from the item to the finding so the tally (§5.6) counts it.

### 5.5 The gate

`epic-implement`'s gate, and `issue-implement` with the human present,
present all of a gate's Tier C items together, each with its
recommendation. The human answers once: accept every recommendation, or
accept all except named items, with the ruling for each exception. The
agent then posts every ruling line from that answer.

The Tier C items whose rulings change scope are bundled into **one**
drafted `Scope change` text per task (`vrg-ruling draft-scope`), so the
human runs one `vrg-scope-change` per task, not one per item. The existing
ordering rule stands: draft only when no ruling exchange is open.

### 5.6 Observability

`vrg-non-review-item` (vergil-tooling) gains:

- **On `post`:** a tier for each item (A, B or C) and, for a Tier C item,
  the driver's recommendation, written into the item's record in a fixed,
  parseable form.
- **A `tally` subcommand** that reads the task issue's trusted comments
  (the item records, the driver and human ruling lines, and the escalation
  links) and prints the task's tally line, for example:

  ```text
  Triage: A 4, B 2 (agreed 2, escalated 0), C 1; human: 1 accept, 0 fix, 0 decline, 0 dismiss, 0 file; matched recommendation 1/1
  ```

  - A: Tier A items recorded.
  - B agreed / escalated: Tier B items the reviewer let stand, and those
    escalated (§5.4).
  - C: Tier C items sent to the human.
  - human: the human's rulings, counted by ruling word.
  - matched recommendation: how many of the human's rulings matched the
    recommendation.

The driver posts the tally line on the task issue at handoff, with the
report-ready record, and it goes in the PR notes. `epic-retrospective`
runs `tally` for every task of the epic and rolls the lines up into a table
(totals per tier, per task, and the match rate) in the retrospective.
Nothing acts on these numbers.

### 5.7 Unchanged

- The security path (doctrine §1.6 and §2.7), end to end.
- The merge review's items, IDs and channel.
- The human's ruling on every Tier C item.
- Human-posted scope changes for scope that is added or dropped.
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

1. **vergil-tooling:** the tier and recommendation on `vrg-non-review-item
   post`, and the `tally` subcommand, with tests.
2. **Release** of vergil-tooling (a human action), so the plugin can rely
   on the new options.
3. **vergil-claude-plugin:** `agents/implementer.md`,
   `skills/issue-implement`, `agents/merge-reviewer.md` and
   `skills/merge-review` where it describes the scope, `skills/epic-implement`
   (the gate), `skills/epic-retrospective` (the roll-up) and
   `docs/paad-review-doctrine.md` §1.7.
4. **Documentation:** the versioned site docs in both repos that describe
   the writer's notes, the non-review items and the gate.

## 8. Left to the builder

- The exact wording of the driver ruling line and of the escalation link,
  within §5.3 and §5.4.
- The exact record format for a tier and recommendation, and the tally
  line's exact syntax, within §5.6 (fixed and parseable).
- How the tier rubric is worded in the skill, provided it keeps the
  categories of §5.1 and the "when unsure, Tier C" rule.
- How the plan splits the plugin changes into reviewable PRs.
