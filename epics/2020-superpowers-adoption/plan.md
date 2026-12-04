# Superpowers review and adoption: implementation plan

- **Epic:** vergil-project/.github#2020
- **Planning issue:** vergil-project/.github#1550 (review history is in its
  comments)
- **Status:** draft, in design review

> **For agentic workers:** each task below is filed as its own GitHub issue
> in the repo its PR lands in, and run with `issue-implement` (the
> validation task with `issue-validate`; Task 8 is human-run). Steps use
> checkbox (`- [ ]`) syntax for tracking.

**Goal:** record the fleet's adoption of Superpowers in a policy doc, fix
the description truncation bug behind a rebuilt frontmatter check, rewrite
every vergil skill description to say when to use the skill, and move the
detail of each oversized skill into reference files.

**Architecture:** almost all of the work is in vergil-claude-plugin. One
code change (the rebuilt frontmatter check in `scripts/bin/validate-custom`)
ships first with the YAML fixes, and a second moves the agent checks onto
the same parser. Everything else is documentation: a policy doc, rewritten
frontmatter descriptions, and one restructure PR per oversized skill that
moves prose verbatim and rewrites only link targets.

**Tech stack:** bash (`validate-custom` and its tests under `hooks/tests/`),
mikefarah `yq` from the base image as the YAML parser, Markdown skills and
docs.

**Spec:** `epics/2020-superpowers-adoption/spec.md`.

## Measurement at planning time

Re-measured on vergil-claude-plugin `origin/develop` at `a682ac38`
(v2.1.112 plus 14 commits), parsing each frontmatter block with a strict
YAML parser. This supersedes the spec's §3.3 and §3.4 snapshot where they
differ. Each task re-measures on its own `develop`.

| Skill | SKILL.md lines | Description as written | As parsed |
| --- | --- | --- | --- |
| `issue-implement` | 1,983 | 1,068 | 147 (cut by `#`) |
| `epic-create` | 1,957 | 1,020 | parse error |
| `merge-review` | 1,367 | 921 | 921 |
| `epic-implement` | 945 | 1,413 | 160 (cut by `#`) |
| `epic-review` | 855 | 1,172 | 1,172 |
| `fixture-run` | 695 | 601 | 601 |
| `pr-repair` | 651 | 1,185 | parse error |
| `epic-rebase` | 488 | 741 | 741 |
| `issue-coordinated-release` | 409 | 515 | 310 (cut by `#`) |
| `epic-retrospective` | 401 | 481 | 481 |
| `issue-deploy` | 397 | 634 | 258 (cut by `#`) |
| `hoshin` | 344 | 965 | parse error |
| `steering-audit` | 221 | 887 | 887 |
| `issue-validate` | 205 | 530 | 234 (cut by `#`) |
| `summarize` | 143 | 345 | 345 |
| `deprecation-triage` | 110 | 420 | 420 |
| `intake-capture` | 68 | 459 | 459 |

The four agents (`agents/*.md`) use block scalars and parse in full.

What changed since the spec's snapshot: `epic-review`'s description is now
over 1024 characters too, so four descriptions are over the limit
(`epic-implement`, `pr-repair`, `epic-review`, `issue-implement`), and
`epic-create` sits at 1,020 before any quoting. `epic-rebase` is under
500 lines (488), so it gets no restructure task; Task 7g's last step
re-measures every skill and files a restructure task for any over 500.

Absolute links into skill sections (`https://github.com/vergil-project/vergil-claude-plugin/blob/develop/skills/…#anchor`),
from other repos and from the plugin's own site docs (`develop` branch,
specs and plans excluded), each of which needs a stub heading if its
section moves (spec §7.4). An absolute URL is not checked by markdownlint,
and GitHub reports no error for a missing anchor:

| Skill | Anchor | Linked from |
| --- | --- | --- |
| `issue-implement` | `#batch-mode--a-list-of-issues` | docs |
| `issue-implement` | `#keep-the-shell-in-the-main-clone` | vergil-tooling |
| `issue-implement` | `#what-to-batch` | plugin `docs/site/docs/skills/index.md` |
| `issue-implement` | `#the-writer` | plugin `docs/site/docs/skills/index.md` |
| `epic-implement` | `#2-reconstruct-state-from-github-starting-at-the-epic-issue` | vergil-tooling |
| `epic-implement` | `#2-work-the-runnable-frontier` | plugin `docs/site/docs/skills/index.md`, `docs/site/docs/hooks/index.md` |
| `epic-implement` | `#the-run-watchdog` | plugin `docs/site/docs/skills/index.md` |
| `epic-create` | `#task-sizing--split-a-task-too-big-for-one-pr` | vergil-tooling |
| `epic-create` | `#stages` | vergil-tooling |
| `merge-review` | `#in-a-batch` | plugin `docs/site/docs/skills/index.md` |
| `merge-review` | `#fix-to-an-open-pr` | plugin `docs/site/docs/skills/index.md` (twice) |
| `pr-repair` | `#batch-prs--fold-every-fix-into-its-issues-commit` | plugin `docs/site/docs/skills/index.md` |

## Global constraints

- Every description is a quoted YAML scalar (double- or single-quoted) or
  a block scalar, never a plain scalar.
- A description is at most 1024 characters as parsed; the target is under
  500 (spec §7.3).
- No trigger phrase is dropped from a description unless it is genuinely
  wrong, and the PR names each one dropped (spec §7.3).
- Routing sentences stay: the consequence of bypassing the skill, its
  refusals and routing, and the agent identity it runs as. They follow the
  triggers (spec §7.3).
- A restructure PR rewords nothing. It moves prose verbatim, rewrites link
  targets, and adds only a stub heading (unchanged, with one pointer line)
  for each moved section an absolute URL targets, from another repo or
  from the plugin itself (spec §7.4).
- The frontmatter parser is mikefarah `yq`, already in the base image that
  `vrg-container-run` and CI's `quality` job use. The base image's
  `python3` has the standard library only, with no YAML library.
- A description's length is counted in Unicode characters, never bytes.
- Reference files sit one level deep in the skill's own directory:
  `skills/<skill>/references/<name>.md`, linked from SKILL.md at the point
  a run needs them.
- `writing-skills` is a reference, not a gate: no tool, agent brief,
  review or CLAUDE.md line loads or enforces it (spec §5).
- Validation is `vrg-container-run -- vrg-validate` only.

## Review focus

1. **A description that parses but still loses text.** Expected: the
   rebuilt check fails a plain scalar cut by `#` and passes the same text
   quoted. Task 1 step 1 pins both, with the five real cut descriptions.
2. **A description that grows past 1024 once quoted** (escaped `"` add
   characters). Expected: the check measures the parsed string, not the
   raw line, in characters rather than bytes. Task 1 step 1 pins
   descriptions of exactly 1024 and 1025 parsed characters, with and
   without multibyte characters.
3. **A link from a moved reference file that resolves from SKILL.md but
   not from `references/`.** Expected: every relative link and same-file
   anchor resolves from where the text now is. Each Task 7 step 5 checks
   every markdown file in the plugin.
4. **An absolute-URL anchor that stops resolving.** Expected: each anchor
   in the table above, from another repo or from the plugin's own docs,
   still resolves on the plugin's `develop` after the restructure. Each
   Task 7 step 4 keeps its stub heading, and step 5 checks every absolute
   URL in the plugin.
5. **An agent whose frontmatter the old awk helper misread.** Expected:
   the tools and model checks read the parsed value, and frontmatter with
   a duplicated key fails. Task 5 step 1 pins a `tools:` value written as a
   YAML flow list, a `model:` value with a trailing comment, and duplicated
   `tools:`, `name:`, `description:` and `model:` keys.

---

### Task 1: rebuild the frontmatter check and fix the broken descriptions

Repo: vergil-project/vergil-claude-plugin. Ships first, on its own
(spec §7.2).

**Files:**

- Modify: `scripts/bin/validate-custom` (replace `check_skill_frontmatter`;
  leave `frontmatter_value` for Task 5)
- Create: the parser it calls, built on `yq` (path the builder's choice);
  it runs in the dev container and in the `quality / custom` CI job with
  no image change
- Create: `hooks/tests/skill-frontmatter.test.sh`
- Modify: the frontmatter of every `skills/*/SKILL.md` (all 17 descriptions
  are plain scalars today; each is quoted, and nine also need the fixes of
  step 5)
- Modify: `CLAUDE.md` ("Validation in this repo")

**Interfaces:**

- Produces: `check_skill_frontmatter` in `validate-custom`, covering
  `skills/*/SKILL.md` and `agents/*.md`, and a parser Task 5 reuses for the
  agent checks. The parser function itself rejects a block with any
  duplicated top-level key (comparing `yq`'s `keys` with its unique keys,
  since `yq` accepts duplicates silently and keeps the last value), so
  every caller inherits the rejection whichever check runs. Its output
  names the file and the rule broken, one line per error on stderr, as the
  other checks do.

- [ ] **Step 1: Write the failing tests** in
  `hooks/tests/skill-frontmatter.test.sh`, in the style of
  `agent-models.test.sh` (scratch roots, the check sourced from
  `validate-custom`, exit status and named file asserted). Cases:
  - fails: no frontmatter; frontmatter that does not parse (one case per
    real unparseable description, `epic-create`, `hoshin` and `pr-repair`,
    copied verbatim from `develop`: each has an unquoted `:` inside a plain
    scalar, and `hoshin`'s also holds multibyte characters); missing `name`; missing `description`; skill `name` not
    its directory; agent `name` not its file's basename; any top-level key
    given twice (skill and agent); a description of 1025 parsed
    characters, once in ASCII and once containing multibyte characters
    such as `—` and `→`; a plain-scalar description that parses in full
    (no `#`, and no colon followed by a space); a plain-scalar description cut by `#` (one
    case per real cut description: the five rows marked "cut by `#`" in
    the table above, copied verbatim from `develop`);
  - passes: each of those eight real descriptions quoted; a description of exactly 1024
    parsed characters, written double-quoted with escaped `"` so its raw
    text is longer; a description of exactly 1024 characters containing
    multibyte characters (more than 1024 bytes); a block-scalar agent
    description as in `agents/*.md`.
- [ ] **Step 2: Run them to see them fail:**
  `vrg-container-run -- bash hooks/tests/skill-frontmatter.test.sh`.
  Expected: the parse, agent-name, length, duplicated-key, plain-scalar
  and truncation cases fail.
- [ ] **Step 3: Rebuild `check_skill_frontmatter`** on the parser: extract
  the `---` delimited block at the top syntactically, parse it as YAML
  with `yq`, reject a block with any duplicated key in the parser function
  itself (see Interfaces), and check the parsed
  values, counting a description's length in characters. Enforce the
  global constraint: a description that is a plain scalar fails (`yq`'s
  `style` is empty for one). A `#` can cut only a plain scalar, so this
  rule is the truncation check. Delete nothing else yet.
- [ ] **Step 4: Run the tests to see them pass.**
- [ ] **Step 5: Fix the live descriptions.** Quote all 17 skill
  descriptions, the five cut and three unparseable ones among them; change
  no words. Then, for every description
  over 1024 parsed characters (expected: `epic-implement`, `pr-repair`,
  `epic-review`, `issue-implement`, and `epic-create` if quoting pushes it
  over), make the smallest cut that drops no trigger phrase. List each cut
  in the PR body.
- [ ] **Step 6: Update the plugin `CLAUDE.md`** "Validation in this repo"
  to say the frontmatter check parses YAML, covers agents, and checks the
  1024 limit, duplicated keys and plain-scalar descriptions (the
  truncation check).
- [ ] **Step 7: Validate:** `vrg-container-run -- vrg-validate` passes.
- [ ] **Step 8: Commit** with `vrg-commit --type fix --scope skills`.

### Task 2: validation: Claude Code loads the fixed descriptions in full

Repo: vergil-project/vergil-claude-plugin, `--kind validation`. Blocked by
Task 1.

- **Intro:** the rebuilt check proves the descriptions parse strictly; this
  checks that Claude Code's own skill listing, which used a lenient parser
  and showed the cut text, now shows them in full.
- **Preconditions:** `vrg-release-record check <Task 1 ref>` exits 0, and
  `vrg-plugin-loaded --task <Task 1 ref>` exits 0 in the session running
  the validation.
- **Procedure:** in that session, read the skill listing Claude Code gives
  the model, and for `vergil:epic-implement`, `vergil:issue-implement`,
  `vergil:issue-deploy`, `vergil:issue-validate`,
  `vergil:issue-coordinated-release`, `vergil:epic-create`,
  `vergil:hoshin` and `vergil:pr-repair`, compare the listed description
  with the released SKILL.md's parsed `description`.
- **Acceptance:** all eight listed descriptions match their parsed text,
  including the text after each former `#` cut point.

### Task 3: the Superpowers policy doc

Repo: vergil-project/vergil-claude-plugin.

**Files:**

- Create: `docs/superpowers-policy.md`
- Modify: `docs/development/skills-architecture.md` (the section
  "Authoring skill descriptions — the `description` is the trigger")

- [ ] **Step 1: Write the policy** in the shape of `docs/paad-policy.md`
  (numbered sections, a deviations register of decisions with reasons),
  holding what spec §7.1 lists: the install (marketplace
  `superpowers@claude-plugins-official`, unpinned, user-level settings,
  hosts and VMs via `vrg-host plugins` and `vrg-vm update`); the spec §3.1
  inventory with each skill's status and, for each replaced skill, what
  replaces it and how precedence is enforced today; epic-create's overrides
  of `brainstorming` and `writing-plans`, by link to epic-create; and
  `writing-skills` as the reference, not a gate. Seed the register with
  the five entries of spec §7.1, the routing-sentence entry citing
  vergil-claude-plugin#489.
- [ ] **Step 2: Replace the skills-architecture section** with its heading
  and one line pointing to the policy. Repoint any link in the plugin into
  that section's anchor.
- [ ] **Step 3: Validate** and **commit** (`vrg-commit --type docs
  --scope superpowers`).

### Task 4: link the docs repo's workflow page to the policy

Repo: vergil-project/docs. Blocked by Task 3 (the link resolves once it
merges).

- [ ] **Step 1:** in `docs/site/docs/management/workflow.md`, where it
  describes the Superpowers packages (around line 85), add a link to
  `https://github.com/vergil-project/vergil-claude-plugin/blob/develop/docs/superpowers-policy.md`.
- [ ] **Step 2: Validate** and **commit** (`vrg-commit --type docs
  --scope workflow`).

### Task 5: move the agent checks onto the parsed frontmatter

Repo: vergil-project/vergil-claude-plugin. Blocked by Task 1.

**Files:**

- Modify: `scripts/bin/validate-custom` (`check_agent_tools`,
  `check_agent_models`; delete `frontmatter_value`)
- Modify: `hooks/tests/agent-models.test.sh`; create
  `hooks/tests/agent-tools.test.sh` if no tools test exists

**Interfaces:** consumes Task 1's parser.

- [ ] **Step 1: Write the failing tests:** `tools:` written as a YAML flow
  list (`[Read, Glob, Grep]`) compares equal to the same set written as a
  string; `model: sonnet # pinned` reads as `sonnet`; an agent with two
  `tools:` lines fails, as does one with a duplicated `name:`,
  `description:` or `model:` key, whatever value the second line holds.
  Every existing agent-models case still passes.
- [ ] **Step 2: Run them to see them fail.**
- [ ] **Step 3: Move both checks onto the parser** and delete
  `frontmatter_value`, so `validate-custom` has one parser. Both checks
  inherit the parser's own rejection of duplicated keys, so each rejects
  them when it runs alone, as `test_two_model_lines_fails` runs
  `check_agent_models`.
- [ ] **Step 4: Run the tests to see them pass.**
- [ ] **Step 5: Refactor:** remove the per-check awk counting of `tools:`
  and `model:` lines that the parser's duplicate-key rejection now covers,
  and any helper left unused; run the tests again to see them still pass.
- [ ] **Step 6: Validate** and **commit** (`vrg-commit --type refactor
  --scope validate`).

### Tasks 6a and 6b: rewrite the descriptions

Repo: vergil-project/vergil-claude-plugin. Each blocked by Task 1. Split
in two so each PR's trigger inventory stays reviewable:

- **6a:** `epic-create`, `epic-implement`, `epic-rebase`,
  `epic-retrospective`, `epic-review`, `issue-implement`, `issue-deploy`,
  `issue-validate`, `issue-coordinated-release`.
- **6b:** `merge-review`, `pr-repair`, `fixture-run`, `hoshin`,
  `intake-capture`, `deprecation-triage`, `steering-audit`, `summarize`.

**Files:** the frontmatter `description` of each named
`skills/<skill>/SKILL.md`; nothing else.

- [ ] **Step 1: Inventory the triggers.** For each skill, list from its
  `develop` description every example request, slash-command form,
  situation and routing sentence. Put the inventory in the PR body.
- [ ] **Step 2: Rewrite** each description under spec §7.3: start "Use
  when…" (or an equivalent trigger phrasing), keep every inventoried
  trigger and routing sentence (routing after triggers), drop the
  step-by-step summary, quote the scalar.
- [ ] **Step 3: Check the inventory** against each new description: every
  item present, or named in the PR body as dropped and why.
- [ ] **Step 4: Measure:** every description at most 1024 parsed
  characters; report each one's length and which stay over 500.
- [ ] **Step 5: Validate** and **commit** (`vrg-commit --type docs
  --scope skills`).

### Tasks 7a to 7g: restructure each oversized skill

Repo: vergil-project/vergil-claude-plugin. One skill per task, in payoff
order, each blocked by the one before so link repoints never collide:

| Task | Skill | Seams already visible (guidance, spec §7.4) |
| --- | --- | --- |
| 7a | `issue-implement` | Batch mode; the conditional subsections of "The writer" (Escalation, Resume, the writer-commits ledger, After a driver rebase, Background work, the human-run path). The rule, The dispatch and Check the writer's result stay. |
| 7b | `epic-create` | The design review rounds; the operational tasks. |
| 7c | `merge-review` | The resume and repair paths. |
| 7d | `epic-implement` | The resume and repair paths. |
| 7e | `epic-review` | Per-mode detail (intake, planning, deferred, operations). |
| 7f | `fixture-run` | The builder finds them. |
| 7g | `pr-repair` | The resume and repair paths. |

**Files:** `skills/<skill>/SKILL.md`; create
`skills/<skill>/references/*.md`; modify any file in the plugin that links
into a moved section (other skills, `agents/*.md`, `docs/`, the site docs).

Each task's steps:

- [ ] **Step 1: Re-measure** the skill's line count on current `develop`.
  If it is under 500 lines, close the task as not needed, with the count.
- [ ] **Step 2: Choose the seams:** the detail only some runs need. Record
  in the PR body each moved section, its reference file, and the lines
  SKILL.md drops.
- [ ] **Step 3: Move the prose verbatim** into
  `skills/<skill>/references/`, linking each reference file from SKILL.md
  at the point a run needs it. Rewrite every link target in moved and
  remaining text to resolve from where the text now is; repoint every
  inbound link from elsewhere in the plugin.
- [ ] **Step 4: Keep the stub headings.** Re-find absolute links into the
  skill from the `develop` branches of vergil-project/docs,
  vergil-project/vergil-tooling, vergil-project/.github and the plugin
  itself (specs, plans and `epics/` excluded; the table above is the
  starting list). For each moved section one targets, leave its heading in
  SKILL.md unchanged with one line pointing to its reference file.
- [ ] **Step 5: Check the move:** the prose is unchanged (old SKILL.md
  against new SKILL.md plus reference files), with link targets ignored
  and exactly the allowed additions excluded: the one link line step 3
  adds in SKILL.md where each moved section left, and each stub heading
  step 4 keeps with its one pointer line (spec §7.4); every
  link in every markdown file in the plugin resolves, relative file paths
  and anchors included; and every absolute
  `vergil-claude-plugin/blob/develop/…#anchor` URL in the plugin resolves
  against the tree after the move. Whether this check is a script is the
  builder's call; 7a's choice is reused by the later tasks.
- [ ] **Step 6: Validate** and **commit** (`vrg-commit --type refactor
  --scope <skill>`).

7g only, after its commit:

- [ ] **Step 7: Re-measure every skill.** Count every `skills/*/SKILL.md`
  on current `develop`. For each over 500 lines with no restructure task
  in this epic (`epic-rebase` the likely one), file one under the epic
  with these same steps, blocked by 7g, and name it in the PR body. Task
  8's blocked-by list gains each one filed.

### Task 8: brainstorm the follow-on epic

Repo: vergil-project/.github. Human-run. Blocked by Tasks 1 to 7g.

The human starts `epic-create` from a free-text idea covering how vergil
develops and tests skills (applying `writing-skills`' RED→GREEN method to
workflow skills), whether to pin Superpowers, and whether to wire
`writing-skills` into the tooling (spec §7.5, §8). The task closes once
that planning issue exists, with a comment naming it.

### Bookends

- **Documentation review** (`Plan task: doc-review`), filed in
  vergil-project/vergil-claude-plugin, blocked by every task above. Sweeps
  the plugin's site docs (`docs/site/docs/skills/`) and README for skill
  structure and description guidance the epic changed, the docs repo, and
  vergil-tooling's links into the plugin's skills, filing a same-repo
  sibling task for each repo that needs a change.
- **Retrospective** (`Plan task: retrospective`), in
  vergil-project/.github, terminal.

## Delivery

| Task | Repo | Kind | Group | Blocked by |
| --- | --- | --- | --- | --- |
| 1 frontmatter check and broken descriptions | vergil-claude-plugin | impl | - | - |
| 2 descriptions load in full | vergil-claude-plugin | validation | - | 1 |
| 3 policy doc | vergil-claude-plugin | impl | - | - |
| 4 workflow page link | docs | impl | - | 3 |
| 5 agent checks on the parser | vergil-claude-plugin | impl | - | 1 |
| 6a descriptions: epic and issue skills | vergil-claude-plugin | impl | - | 1 |
| 6b descriptions: the other skills | vergil-claude-plugin | impl | - | 1 |
| 7a restructure `issue-implement` | vergil-claude-plugin | impl | - | - |
| 7b restructure `epic-create` | vergil-claude-plugin | impl | - | 7a |
| 7c restructure `merge-review` | vergil-claude-plugin | impl | - | 7b |
| 7d restructure `epic-implement` | vergil-claude-plugin | impl | - | 7c |
| 7e restructure `epic-review` | vergil-claude-plugin | impl | - | 7d |
| 7f restructure `fixture-run` | vergil-claude-plugin | impl | - | 7e |
| 7g restructure `pr-repair` | vergil-claude-plugin | impl | - | 7f |
| 8 follow-on brainstorm | .github | human-run | - | 1, 2, 3, 4, 5, 6a, 6b, 7g |
| Documentation review | vergil-claude-plugin | bookend | - | 8 |
| Retrospective | .github | bookend | - | all |

No release groups and no coordinated release: every PR is releasable when
it merges, and Task 4 needs only Task 3 merged. No fixture runs: nothing
changes language support, images, shared CI or release tooling.

## Reset points

1. **After Task 1 merges: release the plugin.** Task 2 needs a released
   plugin that carries Task 1. The human runs, in vergil-claude-plugin:

   ```bash
   vrg-release
   ```

   then reloads each running session (`/reload-plugins`) before Task 2
   runs. Work on Tasks 3 to 7g does not wait on it.
2. **Task 8: the follow-on brainstorm.** The human starts the
   `epic-create` run themselves; the epic waits there until its planning
   issue exists.

## Evolution during execution

Written at the retrospective from the epic issue's record; no entry was
added while the tasks ran.

- **2026-12-04, Task 7a (vergil-project/vergil-claude-plugin#1682):** the
  move and link checks are Python, in a new `tools/` directory, because the
  gate runs ShellCheck over everything under `scripts/`. The human accepted
  the location as merged; the writer-escalation rule stays strict.
  `issue-implement` ended at 1,088 lines, over the 500-line target; the
  human ruled no follow-up (F1, on the epic issue).
- **2026-12-04, Task 7d (vergil-project/vergil-claude-plugin#1685):** also
  moved the `adhoc` mode, beyond the seams named here, since only adhoc
  runs need it.
- **2026-12-04, Task 7g (vergil-project/vergil-claude-plugin#1688):**
  step 7's re-measure filed no task: every skill still over 500 lines
  (`issue-implement`, `epic-create`, `merge-review`, `epic-implement`)
  already had one, and `epic-rebase` stayed at 488.
- **2026-12-04, Task 8 (vergil-project/.github#2038):** on the human's
  decision, the follow-on brainstorm is not run within this epic. It moved
  to the planning queue (vergil-project/.github#439), and its
  `Blocked-by` line and native link were removed from the documentation
  review (vergil-project/vergil-claude-plugin#1689), so the review no
  longer waited on it.
- **2026-12-04, documentation review:** filed one sibling,
  vergil-project/vergil-tooling#5733, for a dead `epic-implement` anchor
  that predates this epic.
