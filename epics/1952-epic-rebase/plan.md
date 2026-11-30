# epic-rebase: a skill for stale specs and plans — implementation plan

- **Epic:** vergil-project/.github#1952
- **Planning issue:** vergil-project/.github#1645 (review history is in its
  comments)
- **Status:** approved

> **For agentic workers:** each implementation task is one PR, run with
> `issue-implement`; operational tasks are run with `issue-deploy` or
> `issue-validate`. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** a user-run skill, `/vergil:epic-rebase <epic-ref>`, brings a
stale epic's spec, plan, epic body and open tasks up to date with what has
landed since they were last checked, through the same human-gated review
rounds `epic-create` uses, and costs one comment when nothing has changed.

**Architecture:** one small vergil-tooling change, then everything else
lands in vergil-claude-plugin, as Markdown:

- `vrg-design-sources fetch` gains a `--rev <ref>` option (Task 6), so a
  rebase task's merge review reads the spec and plan of the branch under
  review through the same tool, with the same paths, checks and Evolution
  handling, instead of a bypass;

- a new skill, `skills/epic-rebase/SKILL.md`, which calls existing tools
  only (`vrg-gh issue view`, `vrg-epic-audit`, `vrg-issue-read`,
  `vrg-issue-create`, `vrg-epic-create --proxy-for`, `vrg-release-group`,
  `vrg-state-dir`, `vrg-security-record`, `vrg-design-approval`,
  `vrg-design-guard`, `merge-review`, `vrg-pr-workflow`, `vrg-submit-pr`);
- the paad review doctrine generalised from the planning issue to the
  **tracking issue** (the planning issue, or a rebase task);
- the skill's entries in the README, the site docs and the lists of
  docs-PR skills in its neighbouring skills;
- two behaviour changes in neighbouring skills, both keyed on a task whose
  body carries the `Rebase task:` line: `merge-review` takes the branch's
  own spec and plan as the design sources (`vrg-design-sources fetch
  --rev HEAD`), and `pr-repair` hands back to `epic-rebase` any push the
  design guard would refuse;
- one sentence in `epic-implement`'s plan-evolution rule, on top of
  vergil-project/vergil-claude-plugin#1608's version of that paragraph.

The plugin changes are written against epic vergil-project/.github#1919's
versions of `merge-review` and `issue-implement`
(vergil-project/vergil-claude-plugin#1607 and #1606), which land first. No
other tooling change is needed: `vrg-state-dir --kind design-review
--issue <owner/name#N>` keys the directory by issue number only and checks
only that the clone is the `.github` docs repo
(`src/vergil_tooling/bin/vrg_state_dir.py`), so a rebase task, which lives
in `.github`, is accepted as it stands. The key stays unique: planning
issues now live in `.github` too (vergil-tooling `4d8bffe270` moves a
member-repo planning item into its home), so a planning issue and a rebase
task are numbered in one repo and never share a number.

**Tech Stack:** Markdown skills and doctrine (vergil-claude-plugin), MkDocs
site docs; `vrg-container-run -- vrg-validate` (markdownlint, link checks)
is the gate.

**Spec:** [`spec.md`](spec.md) in this directory. Section references (§6.4)
are to it.

## Global Constraints

- The skill runs as the USER agent (`vrg-whoami --mode` prints `user`),
  through `vrg-git`, `vrg-gh` and the `vrg-*` tools only. The one human
  step is `vrg-design-approval`, run by the human in their own shell, never
  with `!` in the agent's session.
- Issue and PR content is read only through `vrg-issue-read` (text, or
  `--json`, whose comments carry `role` and `at`). An exit 3 (untrusted
  body) or 1 (read failure) stops the run for the human.
- Exact strings, copied from the spec:
  - rebase task body line, alone on its line: `Rebase task: <YYYY-MM-DD>`;
  - rebase task title: `Rebase: <slug> (<YYYY-MM-DD>)`;
  - quick-exit comment first line: `Rebase check <YYYY-MM-DD>: nothing
    since <baseline> affects this epic.`;
  - verdicts: `no effect`, `wording`, `premise`, `done elsewhere`;
  - spec and plan header line: `Rebase task: <ref> (review history is in
    its comments)`, below `Planning issue` and any earlier rebase's line;
  - `Status` is `in design review` from the draft until the documents are
    closed (§6.8 step 1), then `approved`.
- Every baseline part is a timestamp (`closedAt`, or a comment's `at`);
  dates in comment text are for people only.
- The doctrine keeps every existing heading, so the many links to its
  anchors (`#29-the-planning-issue`, `#28-no-review-history`, …) from
  `epic-create` and elsewhere still resolve.
- Outside `epic-rebase` itself, behaviour changes only in
  `vrg-design-sources` (Task 6, a new option; its default is unchanged),
  `epic-implement` (Task 3) and the two rebase-task cases of
  `merge-review` and `pr-repair` (Task 2 Step 10). Otherwise the neighbouring skills change
  only where they list the skills that hand off a docs PR of their own.
- The design approval is checked only by `vrg-design-guard --base
  origin/develop` exiting 0, never by finding an approval comment: an
  approval matches a change only on its exact operation, paths and blobs.
- Releases are human actions. A deployment task never cuts one.

## Review Focus

The skill is Markdown run by an agent, so no unit test exercises it. Each
line below names an input the spec implies but does not walk through, the
behaviour a reasonable person would expect, and the sentence in
`SKILL.md` (Task 2) that pins it; the merge review checks that the
sentence is there, and Task 5 exercises what a real run reaches.

1. **A planning issue whose `Docs task:` markers include an abandoned
   skeleton's** (an earlier marker naming a task closed as not planned).
   Expected: the baseline uses the task the **latest** trusted marker
   names, and if that task is not closed as completed the run stops for
   the human, never falling back to an earlier marker (Task 2 Step 3).
2. **A `Rebase check` comment or a `Rebase task:` line written by an
   untrusted identity.** Expected: an untrusted comment is never printed
   by `vrg-issue-read`, so it never moves the baseline; an untrusted body
   edit makes `vrg-issue-read` exit 3, which stops the run (Task 2 Steps
   2–3).
3. **Apply interrupted halfway**, then the skill run again. Expected: the
   rebuild compares the approved plan with the epic's tasks as they are
   now, by `Plan task:` key, so finished edits are left alone and nothing
   is filed twice (Task 2 Step 8).
4. **The branch rebased onto a `develop` where another PR changed this
   epic's spec or plan.** Expected: the guard's approval no longer
   matches, the skill hands the human the fresh `vrg-design-approval`
   command, and the rebuild, confirmation and apply run again (Task 2
   Step 8).
5. **An epic with tasks in another org** (a proxy epic), where the rebase
   adds a task there. Expected: the new task is filed under that org's
   proxy, created with `vrg-epic-create --proxy-for` if absent. The plan
   names it by its plan task ID only, as it names every task, since the
   plan cannot change after the approval; its full ref is written in
   every `Blocked-by:` that names it and in its `Rebase apply:` comment
   (Task 2 Step 8).

---

## Delivery table

Every task is filed under the epic, vergil-project/.github#1952, in the
repo its PR lands in. The ID is the `Plan task:` key `file-tasks` writes.

| ID | Repo | Kind | Delivers | Blocked by | Group |
| --- | --- | --- | --- | --- | --- |
| 1 | .github | task (#1953) | Spec and plan, this PR | — | - |
| 6 | vergil-tooling | task | `vrg-design-sources fetch --rev <ref>`: read the design sources at a local ref instead of the home's `develop` | — | - |
| 2 | vergil-claude-plugin | task | The `epic-rebase` skill, the doctrine's tracking-issue change, the rebase-task cases in `merge-review` and `pr-repair`, and the skill's README, site docs and docs-PR-list entries | 6, vergil-project/vergil-claude-plugin#1606, vergil-project/vergil-claude-plugin#1607 | - |
| 3 | vergil-claude-plugin | task | `epic-implement`'s plan-evolution rule gains the `epic-rebase` sentence | vergil-project/vergil-claude-plugin#1608 | - |
| 4 | vergil-claude-plugin | deployment | Releases attested: the vergil-tooling release carries Task 6 and the plugin release Tasks 2 and 3; every running session reloads its plugins | 2, 3, 6 | - |
| doc-review | vergil-claude-plugin | bookend | Documentation review: epic-rebase | 4 | - |
| 5 | vergil-claude-plugin | validation | A real rebase with the released skill | 4, vergil-project/vergil-tooling#5581, vergil-project/vergil-actions#1484 | - |
| retrospective | .github | bookend | Retrospective: epic-rebase | all | - |

- **No group.** Task 6 is in another repo from Tasks 2 and 3. Task 2
  ships the skill and its doctrine together in one PR, after Task 6, whose
  option its `merge-review` case calls. Task 3 is one sentence that waits
  on another epic's task. Task 4 is blocked by all three, so the releases
  it attests carry them. Task 6 is listed before Task 2 because Task 2
  depends on it; IDs are keys, not an order.
- **Epic #1919's plugin tasks come first.** Task 2 rewrites passages of
  `merge-review` step 2 and `issue-implement` that
  vergil-project/vergil-claude-plugin#1607 and #1606 rewrite, so it is
  blocked by both and written against their versions.
- **Epic vergil-project/.github#1919's guard comes first** (§7). Task 5 is
  blocked by that epic's vergil-tooling release
  (vergil-project/vergil-tooling#5581, which ships `vrg-design-approval`
  and the guard in submit) and its vergil-actions release
  (vergil-project/vergil-actions#1484, the CI `design-guard` job). Task 3 is
  blocked by vergil-project/vergil-claude-plugin#1608, which rewrites the
  paragraph Task 3 edits.
- **No fixture run.** The epic changes no language support, container
  image, shared CI workflow or release tooling. No step needs fresh `dev-`
  images.
- **Filing.** Tasks 6 and 2–5 and the two bookends are filed at `file-tasks`,
  each in its repo, linked under #1952, with the `Blocked-by:` refs above
  (the cross-epic ones as full refs). Task 1 is #1953.
- **Advisories.** GHSA-9233-w7vc-m9vh tracks the planning issue. Before
  `Tasks filed: yes`, retarget it to the task whose entry implements its
  fix, chosen from the advisory's own notes. Every candidate task is in
  `vergil-project`, so it does not move.

## Reset points

- **After Tasks 6, 2 and 3 merge:** the human releases vergil-tooling and
  vergil-claude-plugin with `vrg-release`, then runs `/reload-plugins` in
  each running Claude Code session (Task 4's preconditions and human-run
  step). The doc-review follows.
- **Before Task 5:** the releases of epic vergil-project/.github#1919
  (vergil-project/vergil-tooling#5581, vergil-project/vergil-actions#1484)
  must be closed; they are that epic's human stops. Then the human runs
  the rebase in their own session (Task 5's precondition), including the
  `vrg-design-approval` step it hands them.

---

### Task 6: `vrg-design-sources fetch --rev` (vergil-tooling)

Spec §6.8 (the merge review of the rebased documents). Blocked by
nothing.

**Files:**

- Modify: `src/vergil_tooling/bin/vrg_design_sources.py` (argument
  parsing and its docstring), `src/vergil_tooling/lib/design_sources.py`
  (`resolve` and `read_sources`), their tests, and the tool's reference
  page under `docs/site/docs/reference/`.

- [ ] **Step 1: RED.** Write the tests. With `--rev <ref>`, the sources
  are read from `<ref>`'s tree in the current clone, with no fetch; the
  paths, the `design-<n>-<basename>` names, the JSON listing, the
  Evolution log left out of the plan and every exit (3, 4, 1) are as
  without it. A `--rev` run from a clone whose `origin` is not the epic's
  home exits 1, naming both, and so does a `<ref>` that does not resolve.
  Without `--rev`, behaviour is unchanged. Run them and confirm the new
  ones fail, with `--rev` rejected as an unrecognised argument (exit 2).
- [ ] **Step 2: GREEN.** `resolve` takes an optional rev; with one, it
  checks the current clone's `origin` against the home and resolves
  `<rev>` instead of fetching, and `read_sources` reads from it in place
  of `FETCH_HEAD`. Every test passes.
- [ ] **Step 3: REFACTOR.** One read path serves both cases: the
  resolution carries the tree-ish to read (`FETCH_HEAD` or the resolved
  rev), so `read_sources` has no branch on the option. Tests stay green.
- [ ] **Step 4:** The docstring and the reference page name the option
  and its one use, a rebase task's merge review.
- [ ] **Step 5:** `vrg-container-run -- vrg-validate` green; commit with
  `vrg-commit`.

### Task 2: The `epic-rebase` skill and the tracking-issue doctrine (vergil-claude-plugin)

Spec §3, §6.1–§6.10, §7. Blocked by Task 6,
vergil-project/vergil-claude-plugin#1606 and
vergil-project/vergil-claude-plugin#1607. Every line reference below is
to the files as those two tasks leave them; re-read each passage on
`origin/develop` before editing it.

**Files:**

- Create: `skills/epic-rebase/SKILL.md`
- Modify:
  - `docs/paad-review-doctrine.md`: §1.2, the §1.5 `design-review` row,
    §2.2 (step 6), §2.3 (`{{ISSUE_REF}}` and the git history rule), §2.4,
    §2.6, §2.7, §2.8, and a new §2.10 after §2.9, with its entry in the
    contents list at the top.
  - `README.md`: the skills table (after `epic-retrospective`).
  - `docs/site/docs/skills/index.md`: the catalogue at a glance, and a new
    `## epic-rebase` section after `## epic-retrospective`.
  - `docs/site/docs/agents/models.md`: the skill table (`epic-rebase`, the
    human's session, `opus`), and the docs-PR skill lists in the
    `merge-reviewer` row and the `merge-review` row.
  - `skills/merge-review/SKILL.md`: the `description`, the overview
    paragraph (around line 12), **Human present** (around line 128) and
    **Who fixes** (around line 815) lists of docs-PR callers, and the step
    that fetches the design sources with `vrg-design-sources fetch` (#1607's
    version of steps 1 and 2), for the rebase-task case.
  - `skills/pr-repair/SKILL.md`: the docs-PR caller list (around line 37)
    and the guard check before a push on a rebase task's docs PR.
  - `skills/issue-implement/SKILL.md` (around line 966): the same list.

**Interfaces:**

- Consumes: the tools in the Architecture list, and Task 6's
  `vrg-design-sources fetch --rev`.
- Produces: the `Rebase task:` body line and the `Rebase check` comment,
  which Task 3's sentence and Task 5's checks rely on; the doctrine's term
  **tracking issue** and §2.10.

- [ ] **Step 1: The doctrine's tracking issue.**
  - New §2.10 **The tracking issue**: the issue that holds a design
    review's round comments, keys its state directory and is named in the
    documents' headers. For `epic-create` it is the planning issue; for
    `epic-rebase`, the rebase task. **The tracking issues of an epic** are
    its planning issue and every rebase task under it (found by the
    `Rebase task:` body line), open or closed.
  - §1.2: the record issue becomes the tracking issue being reviewed, and
    the round comments classification reads are those on **every tracking
    issue of the epic**, each read with `vrg-issue-read`.
  - §1.5 `design-review` row: `<M>` is the tracking issue's number, and
    `--issue` the tracking issue; the directory is unchanged.
  - §2.2 steps 4 and 6, §2.4, §2.6 and §2.7: "the planning issue" becomes
    "the tracking issue" where it names the issue a dropped finding's
    intake item links, where the round comment is posted, the state
    directory is keyed or the scratch copy lives. In §2.7 also: the
    `--issue` of `vrg-security-record create` for an accepted finding, the
    sentence on handing each advisory on to its fix task, and the deletion
    of the state directory once the docs PR is handed off all name the
    tracking issue.
  - §2.3: `{{ISSUE_REF}}` becomes "every tracking issue of the epic, as a
    list of `<owner>/<repo>#<N>` refs, whose comments hold the earlier
    rounds", and the git history rule says the review never reads any of
    them. For an `epic-create` run the list is the planning issue alone.
  - §2.8: a rebased spec or plan also carries a `Rebase task: <ref>
    (review history is in its comments)` line per rebase, below
    `Planning issue`, in the order they ran.
  - §2.9 keeps its heading and text, with one line pointing to §2.10.
- [ ] **Step 2: Frontmatter, overview and preflight** in `SKILL.md`.
  - Frontmatter `name: epic-rebase`; a `description` naming its triggers
    ("rebase epic `<ref>`", "refresh this epic's spec and plan", "bring the
    plan up to date", "the plan is stale") and that it refuses queue,
    ad-hoc and proxy epics.
  - Overview: §1's intent, §5's anti-goal, and that the human decides when
    to run it (§4). It links the paad review doctrine and `epic-create`'s
    "Design review rounds" rather than restating them.
  - Preflight, as §6.1 items 1–7, in order. Item 2 classifies the epic
    from `vrg-gh issue view <N> --repo <home> --json state,labels`
    (metadata only), with the label tests the skills already make: it must
    be open and carry `epic`, and an `intake`, `planning`, `deferred`,
    `ad-hoc` or `proxy` label each gets its own refusal saying why (the
    proxy one naming its `Primary:`, read with `vrg-issue-read`); no `epic`
    label is the not-an-epic refusal. `vrg-epic-parent` classifies a
    task's epic, not an epic ref, so it is not used here. Item 2 then
    checks
    `epics/<N>-<slug>/spec.md` and `plan.md` on `origin/develop` of the
    epic's home and that each header carries `Planning issue` and
    `Status`; otherwise it refuses and recommends planning the epic again
    with `epic-create`.
  - Item 5: rebase tasks are the epic's children (`vrg-epic-audit --epic
    <ref>`) whose body, read with `vrg-issue-read --json`, has a line
    matching `^Rebase task: [0-9]{4}-[0-9]{2}-[0-9]{2}$`. An open one is
    resumed (Step 9); more than one open stops for the human.
  - Item 7, the in-flight warning, is shown in full and waits for the
    human's confirmation; it names both cautions (a task being built, and
    `epic-implement` until the docs PR merges).
- [ ] **Step 3: Baseline and change list** (§6.2, §6.3).
  - Baseline: the latest of the three timestamps of §6.2. The
    documentation task is the one the **latest** trusted `Docs task:`
    marker on the planning issue names (the epic body's `Planning:` line
    gives the planning issue); if it does not resolve or is not closed as
    completed, stop for the human (Review Focus 1). `closedAt` and
    `stateReason` come from `vrg-gh issue view <N> --repo <repo> --json
    state,stateReason,closedAt`. `Rebase check` comments are the epic's
    comments with `role` `agents` in `vrg-issue-read --json` (any trusted
    agent identity) whose first line matches the whole Global Constraints form,
    anchored: `^Rebase check [0-9]{4}-[0-9]{2}-[0-9]{2}: nothing since
    <ISO 8601 timestamp> affects this epic\.$`, timed by their `at`.
    Any other comment, a human's that begins with the same words
    included, never moves the baseline.
  - Repos: every `<owner>/<repo>` ref and every member repo name the spec
    and plan contain, plus the epic's home. Add vergil-tooling when the
    documents name any `vrg-*` command, and vergil-claude-plugin when they
    name any plugin skill, even if neither repo is named (§6.3's third
    source). From a repo added only this way, keep just the PRs whose
    `files` touch a named tool or skill.
  - Sources, each bounded by the baseline, every list read through the
    trust layer: epics closed in the org (`vrg-issue-read --repo
    <owner>/.github --search "label:epic closed:><baseline>" --state
    closed --json`), leaving out any titled `[archived]`, with their
    retrospectives read with `vrg-issue-read` too; PRs merged in each repo
    (`vrg-issue-read --repo <repo> --pr --search "merged:><baseline>"
    --state merged --json`). Only metadata comes from raw `vrg-gh`, keyed
    by the numbers the trusted lists return: `closedAt` (`vrg-gh issue
    list … --json number,closedAt --limit 500`) and `mergedAt` and `files`
    (`vrg-gh pr list … --json number,mergedAt,files --limit 500`), never a
    title or body. An item `vrg-issue-read` reports as untrusted stops the
    run for the human, naming it, rather than being counted or dropped,
    and so does a query that reaches its limit rather than being read in
    part. There is no separate commit source: every `develop` commit lands
    through a PR, and each merged PR's `files` already lists the paths it
    touched, so no local clone of a named repo is needed.
  - Each item gets one verdict from §6.3's table, by ref. An item is read
    beyond its title and files only when they touch something the
    documents name. `no effect` items are listed one line each, after the
    others.
- [ ] **Step 4: Quick exit** (§6.4). Shown to the human with its verdicts;
  only on the human's confirmation it posts the epic comment, first line
  as in Global Constraints with `<baseline>` the ISO timestamp, then the
  change list. A verdict the human changes takes the human's verdict; any
  that is no longer `no effect` sends the run to Step 5.
- [ ] **Step 5: Rebase task** (§6.5): filed with `vrg-issue-create --epic
  <home>#<N> --repo <home> --title "Rebase: <slug> (<YYYY-MM-DD>)"
  --body-file <tmp>`, the body stating the scope and carrying the
  `Rebase task:` line; no `Plan task:` key. Worktree
  `.worktrees/issue-<T>-rebase-<slug>/` on `feature/<T>-rebase-<slug>`
  from `origin/develop`, under the worktree convention. Its first
  progress comment's first line is `Rebase change list: baseline
  <timestamp>`, then the list.
- [ ] **Step 6: Draft** (§6.6). Edits in place; the Evolution entry
  (heading `### <YYYY-MM-DD>: rebased onto <short summary>`, an
  **Authority:** line naming the rebase task and "the human's design
  approval of this change on the epic", written at draft time and never
  edited after the approval, since any edit to the plan voids it (§6.8);
  then what changed and why; on a partly built epic
  the plan task IDs whose text it rewrote; any release or human-run
  deployment task it adds named as a reset point); the header lines and
  `Status: in design review`. The task changes are posted as a progress
  comment whose first line is `Rebase task changes: draft`, listing, as
  §6.6 does, each open task to rewrite and how, each to close as
  superseded and by what, and each new task with its repo, title, plan
  task ID and `Blocked-by:` refs. New tasks follow `epic-create`'s "Task
  sizing" rule and the placement law, a task in another org going under
  that org's proxy epic. One ordinary
  commit; the human reviews the draft and the comment, and their edits
  are a second ordinary commit.
- [ ] **Step 7: Review rounds** (§6.7). The three stages run as
  `epic-create`'s "Design review rounds", with the rebase task as the
  tracking issue and `{{ISSUE_REF}}` the epic's tracking issues (§2.10),
  and with three of its steps replaced, which `SKILL.md` names: no epic
  body sync after a round (it runs only in Step 8's apply); the round
  comment is posted on the rebase task; and no checkpoint pause,
  `vrg-checkpoint status` or stage tick, a resumed run following Step 9's
  resume order instead.
  Each stop posts a progress comment whose first line is `Rebase stage
  stopped: <spec pushback|plan pushback|alignment>`. When every non-`no
  effect` verdict is `wording`, the human may skip the stages; the
  comment is then `Rebase stage stopped: review skipped (wording only)`.
  A security finding ends the round's walk-through and recording, posts
  `Rebase stopped: security finding`, and stops; a later run resumes only
  when `vrg-security-record list` shows no advisory tracking the rebase
  task, and otherwise stops naming them.
- [ ] **Step 8: Close, approve, rebuild, apply** (§6.8), in its four steps.
  - Step 1 sets both `Status` lines to `approved` in an ordinary commit,
    validates to green and runs `merge-review --issue '<home>#<T>'`, whose
    design sources are the branch's own spec and plan (Step 10).
  - Step 2 runs `vrg-git fetch origin` and `vrg-git rebase origin/develop`
    in the worktree (a conflict in the spec or plan sends the run back to
    step 1), then hands the human, as a separate copy-paste block for
    their own terminal: `cd <worktree>` and `vrg-design-approval --base
    origin/develop`. Once the human says it is posted, it runs
    `vrg-design-guard --base origin/develop --json` in the worktree:
    exit 0 goes on to step 3; exit 3 hands the human the command it prints
    again and waits; exit 1 (or any other) stops for the human. Nothing
    else counts as the approval (Review Focus 4).
  - Step 3 posts the rebuilt list as `Rebase task changes: rebuilt`, built
    against `vrg-epic-audit` and each task's `Plan task:` key (Review
    Focus 3), and, on the human's confirmation, `Rebase task changes:
    confirmed by the human`.
  - Step 4 applies, in §6.8's order, posting after each edit a comment
    whose first line is `Rebase apply: <ref> <synced|rewritten|closed|filed|group
    recorded>` (`synced` for the epic body sync, with the epic's ref). Tasks in another org go under its proxy (Review Focus 5).
- [ ] **Step 9: Docs PR and resuming** (§6.9, §6.10). Before submit:
  refuse while an advisory tracks the rebase task, and run
  `vrg-design-guard --base origin/develop --json` once more (exit 0
  required; otherwise back to Step 8's step 2). Then `vrg-pr-workflow
  report-ready --issue <home>#<T>` with the eligibility line in `--notes`,
  and `vrg-submit-pr`, watched as `issue-implement`'s "Submit and watch to
  the merge" says.
  - **A guard refusal at submit** (the approval no longer matches, because
    something changed after the pre-check): `vrg-pr-workflow unfreeze`,
    then Step 8's steps 2–4 again, then `report-ready` again at the new
    head, then `vrg-submit-pr`.
  - **A repair the guard would refuse.** Once the PR is open, before any
    push, `pr-repair` runs `vrg-design-guard --base origin/develop --json`
    in the worktree; an exit 3 hands the run back to
    `/vergil:epic-rebase` (Step 10). This catches a clean rebase onto a
    `develop` that changed the spec's or plan's blob as well as a fix that
    edits them. The resumed run re-runs Step 8 from step 2 (from step 1
    when the commit edited the documents), so the issues match the newly
    approved plan, then pushes and finalizes.
  - **Resuming:** the order is §6.10's, matched by the first lines above;
    the approval is re-checked with `vrg-design-guard`, never by finding a
    comment. A dirty worktree is shown to the human, who commits or
    discards it.
- [ ] **Step 10: Listings.** README row: `epic-rebase` | USER agent: bring
  a stale epic's spec, plan, epic body and open tasks up to date with what
  has landed since they were last checked — a change list, a one-comment
  quick exit, or a rebase task with design review rounds, the human's
  design approval and a docs PR. Site docs: the catalogue row and a
  `## epic-rebase` section summarising Steps 2–9 at the depth of `##
  epic-retrospective`. `models.md`, `merge-review`, `pr-repair` and
  `issue-implement`: add `epic-rebase` (on the rebase task) to each list
  of skills that hand off a docs PR of their own. Two behaviour changes,
  each keyed on a task whose body carries the `Rebase task:` line:
  - `merge-review`'s design-sources step: for such a task it runs
    `vrg-design-sources fetch --issue <task> --rev HEAD --out <dir>` from
    the task's worktree instead of the plain `fetch`, so the design
    sources are the spec and plan of the branch under review, not
    `develop`'s, which the task's own diff replaces. Everything else in
    the step (the plan's Evolution log left out, the exits and the D1 and
    D2 stops on them) is as for any task.
  - `pr-repair`: on such a task's PR, before any push, it runs
    `vrg-design-guard --base origin/develop --json` in the worktree. Exit
    0 goes on; exit 3 does not push, and hands the run to
    `/vergil:epic-rebase <epic-ref>`, naming the rebase task; exit 1 (or
    any other) stops for the human.

  Nothing else in them changes.
- [ ] **Step 11:** `vrg-container-run -- vrg-validate` green; commit with
  `vrg-commit`.

### Task 3: `epic-implement`'s plan rule (vergil-claude-plugin)

Spec §6.11. Blocked by vergil-project/vergil-claude-plugin#1608.

**Files:**

- Modify: `skills/epic-implement/SKILL.md`, the plan-evolution paragraph
  of §2 as #1608 leaves it (today it begins "**Plans evolve append-only
  once execution starts.**"), and the matching passage of `##
  epic-implement` in `docs/site/docs/skills/index.md`, if it states the
  rule.

- [ ] **Step 1:** Read the paragraph on `origin/develop` after #1608's
  merge. Add one sentence after the rule that the plan's task list is not
  rewritten: "An `epic-rebase` may have rewritten the plan in place, under
  the human's design approval; its entry under `## Evolution during
  execution` records what it rewrote, why and on whose authority." Change
  nothing else in the paragraph.
- [ ] **Step 2:** The site docs passage, if any, to match.
- [ ] **Step 3:** `vrg-container-run -- vrg-validate` green; commit.

### Task 4: Releases attested (deployment)

Blocked by Tasks 2, 3 and 6.

- **Intro:** the vergil-tooling release carries Task 6 and the plugin
  release carries Tasks 2 and 3. Per `release-coverage.md`, each release
  installs itself on the host that ran it and in every running VM, which
  leaves nothing over for vergil-tooling. What the plugin release leaves
  over is `/reload-plugins` in each running session.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-tooling#<T>` exits 0 for Task 6, and
  `vrg-release-record check vergil-project/vergil-claude-plugin#<T>` for
  each of Tasks 2 and 3.
- **Procedure:** those checks.
- **Human-run steps:** `/reload-plugins` in each running Claude Code
  session, attested by a comment on this task: `Plugins reloaded: every
  running session reloaded on <date>.`
- **Acceptance:** every check passes and the attestation is present.

### Task 5: A real rebase (validation)

Blocked by Task 4, vergil-project/vergil-tooling#5581 and
vergil-project/vergil-actions#1484.

- **Intro:** confirms, on the first real rebase run with the released
  skill, that each part of the run leaves its record.
- **Preconditions:**
  - Task 4, vergil-project/vergil-tooling#5581 and
    vergil-project/vergil-actions#1484 are closed.
  - Human-attested: the human has run `/vergil:epic-rebase <epic-ref>` on
    an open development epic known to have drifted (a later epic or
    change is known to have altered one of its premises), the run took
    the rebase-task path, and the human posted a comment on this task:
    `Rebase run: <epic ref>, <rebase task ref>`.
- **Procedure:**
  1. Read the epic and the rebase task with `vrg-issue-read`.
  2. Rebase task: its body carries the `Rebase task:` line; its comments
     carry, in order, `Rebase change list`, `Rebase task changes: draft`,
     the round comments and `Rebase stage stopped:` lines of each stage
     (or the skipped-review line), a merge-review closing comment,
     `Rebase task changes: rebuilt` and `confirmed by the human`, and one
     `Rebase apply:` comment per edit.
  3. The `Rebase change list` comment names every item by ref, gives each
     exactly one of the four verdicts, and gives as its baseline the
     timestamp §6.2 yields for the epic (recomputed from the documentation
     task's and earlier rebase tasks' `closedAt` and the `Rebase check`
     comments).
  4. The epic carries a trusted `Design-source approval` comment, and the
     docs PR merged, closing the rebase task as completed.
  5. The merged spec and plan carry the `Rebase task:` header line and
     `Status: approved`, and the plan's Evolution entry names the rebase
     task and the approval.
  6. Each `Rebase apply:` edit is visible on its issue (body rewritten,
     task closed as not planned with a comment naming the rebase task, or
     task filed with its `Plan task:` key).
- **Acceptance:** steps 2–6 hold. A run that ended in a quick exit does
  not meet the precondition.

### Bookends

- **Documentation review** (vergil-claude-plugin, `Plan task:
  doc-review`), blocked by Task 4. Confirm that the site docs describe
  `epic-rebase` (its stages, the quick exit, the human's approval) and the
  doctrine's tracking issue, and that the `docs` repo's higher-level
  summary of the epic lifecycle names it. Spawn a per-repo doc task for
  any repo that still needs a change.
- **Retrospective** (.github, `Plan task: retrospective`), blocked by
  every other task.
