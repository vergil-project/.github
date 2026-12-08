# Home network redesign and rollout: implementation plan

- **Epic:** vergil-project/.github#2068
- **Planning issue:** vergil-project/.github#2067 (review history is in its comments)
- **Status:** draft

> **For agentic workers:** each task below is filed as its own issue in the
> repo its PR lands in (the network tasks in `vergil-project/.github`, which
> stands in for the work), and run with `issue-implement` (code tasks) or
> `issue-deploy` / `issue-validate` (operational tasks), driven by
> `epic-implement`. Tasks marked live-change run with the owner present, in
> the mode tasks 2a and 2b add.

**Goal:** the home network rebuilt to the local design, one verified change
at a time, with the household online throughout, its documentation proven
by a full rebuild, and two general improvements to the fleet's operational
skills that let this and later hands-on epics run through the epic cycle.

**Architecture:** three fleet skill changes in `vergil-claude-plugin`
(tasks 1, 2a and 2b, one batch) are released and loaded first (R1). A
tooling change the tasks' bodies need,
`vergil-project/vergil-tooling#5773`, is released before the tasks are
filed. Every
network phase is then an operational task in `vergil-project/.github`: a
deployment task per phase, and a validation task at each real gate. Public
text stays general; procedures, evidence and decisions live in the local
repo, cited by path.

**Tech stack:** Markdown skill text (vergil-claude-plugin); the fleet's
operational task kinds; the local repo (plain files, committed with raw
`git` once R1 is closed).

**Spec:** [`spec.md`](spec.md), in this directory. Section numbers below
(§5, §7.3, …) are the spec's.

## Global constraints

- **Public text is general** (§5): no device models, vendors, addresses,
  segment numbers, layout, provider name or configuration in this plan, any
  issue body, result comment, commit message or PR. Raw output goes to the
  local repo and is cited by path.
- **The local repo** is `/Users/pmoore/dev/projects/wphillipmoore/home-network`,
  no remote, never pushed. Paths below are relative to it.
- **Evidence directory:** each operational task writes its raw output under
  `evidence/<task-id>/` (for example `evidence/V3/`), where `<task-id>` is
  the plan task ID. Result comments cite that directory by path and give
  only general-terms counts.
- **Commits to the local repo** (§7.2): only after R1 is closed, by the
  agent with raw `git -C <local repo>`, one commit per task step that
  writes files, message `<task-id>: <what changed>`. A task never commits
  anywhere else. Each task writes it as block COMMIT (below).
- **Live-change mode** (§7.4): every network task from S1 on carries the
  line `Mode: live-change` alone, as the first line of its `## Intro`, and
  the step form task 2a
  defines. It runs with the owner present; `epic-implement` never
  dispatches it unattended.
- **Loaded skills, every session** (§7.2, §7.3): the preconditions of L1
  and of every live-change task include
  `vrg-plugin-loaded --task vergil-project/vergil-claude-plugin#<2b>`
  exiting 0, since it checks the session that runs the task, not the one
  that ran R1. `file-tasks` writes it into each body.
- **Live-window connectivity** (§7.3): every task that changes the live
  network, or moves the workstation's wired connection, opens with block
  LW (below), and runs it again at the start of every session that resumes
  the task. A failure stops the task before its first change.
- **Path binding** (§7.3): with the system's primary default route on the
  hotspot, every
  speed test and every internet-reach check names the interface it is
  bound to (the wired interface, by interface or source address) in its
  `Host check:`, so it measures the network under test and never the
  hotspot. The wired interface keeps the default route scoped to it,
  which binding needs; only the primary (unscoped) default route must use
  the hotspot. The guest segment's isolation probes run from a switch port
  assigned to it for the check, like any other segment's; only the check
  that guest Wi-Fi reaches the internet runs on a second device (a phone
  joined to it), as an `Owner:` step whose result the owner reports, never
  by moving the workstation's Wi-Fi.
- **Recovery targets** (§5): each owner step's rollback restores the
  previous working state within 15 minutes; a whole task's `## Backout`
  restores the internet link within 30 minutes, never by contacting the
  provider. Two exceptions: the rebuild (W1), with F1's fallback as its
  backout; and the provider's own service change in U1, which only the
  provider can undo, scheduled at a low-impact time.
- **Window limits** (§5): every task that changes the live network (T1,
  C1, A1, F1, W1) files a `## Time limit` section, counted from its first
  change. At the limit the run stops as for a failed check: the backout,
  then `waiting: owner ruling` (task 2a, step 4). A recovery target is how
  fast a backout restores the link; a window limit is how long the change
  may run before the backout starts.
- **Offline procedure** (§7.3): every task that changes the live network
  has `procedures/<task-id>-offline.md`, written before the task's first
  live step, which the owner can follow alone, rollback and backout
  included.
- **Agent credentials** (§5): kept under `~/.config/home-network/` on the
  workstation (outside the projects tree, and not mounted into agent VMs).
  Every check that needs them is a `Host check:` (task 2a): the owner runs
  the command in a host shell and pastes back the output, which the agent
  judges. Each such command reads its credential from its file under
  `~/.config/home-network/` inside the command, never on the command line,
  and never prints it (no verbose or debug output, and no session token
  in the output); the agent redacts anything credential-shaped in the
  pasted output before writing it as evidence (task 2a). No credential is
  ever written to the local repo or to any issue.
- **Named blocks.** The plan writes two repeated steps once, below, and
  each task names them. `file-tasks` writes each block out in full in
  every body that names it, so each body is self-contained.
  - **Block LW** (live-window connectivity):

    ```text
    Owner: join the workstation's Wi-Fi to the phone hotspot, and put
      Wi-Fi above the wired service in the network service order (or
      switch to a saved network location that does).
      Host check: `networksetup -listnetworkserviceorder` lists Wi-Fi
        before the wired service, and `route -n get default` names the
        hotspot interface (the system's primary default route uses the
        hotspot; a default route scoped to the wired interface is
        allowed).
      Rollback: restore the previous service order (or location); the
        same restore ends the task, after its last step or its backout.
    ```

  - **Block COMMIT** (`<files>`, `<what changed>` filled per task):

    ```text
    Agent: git -C /Users/pmoore/dev/projects/wphillipmoore/home-network add <files> &&
      git -C /Users/pmoore/dev/projects/wphillipmoore/home-network commit -m "<task-id>: <what changed>"
    ```

- **Fix tasks** (§7.3, §7.4): a failed operational task is not retried
  without the owner's ruling; the owner rules resume or fail (task 2a),
  and a failed task's fix is a new live-change deployment task (the marker,
  the step form and its own `## Backout`), titled and written in general
  terms.
- **Security-class failures** (task 2a): a failed check that is
  security-class (an isolation probe that answers where it should be
  blocked, say) keeps the lifecycle's security screening and its state
  directory: its details stay in the operational task's private,
  git-ignored state directory until the owner's ruling. Because this epic
  records no advisories, no `record` ruling is offered: the owner rules
  the details deleted or moved to the private location the owner keeps
  this epic's security records in, never named in public text. The public
  fix task says only "security-class failure".
- **Backout and time limit sections.** The `Backout:` and `Time limit:`
  entries in the tasks below are filed as the `## Backout` and
  `## Time limit` sections that `vergil-project/vergil-tooling#5773` adds
  to `vrg-issue-create`.

## Review focus

The conditions most likely to bite that no single task's acceptance
covers on its own:

1. **The hotspot drops mid-window.** The owner continues from the offline
   procedure, and the agent's checks run once the session is back; every
   live task's offline procedure must cover its rollback without the agent.
   The resumed session first asks the owner what was done offline (task
   2a, step 4).
2. **A delivery is missing or wrong.** Each deployment task's delivery
   precondition fails before any change; the task stays open and is not
   worked around.
3. **The provider's address lease does not follow the new router.** The
   cutover's backout (C1) reuses the hardware address the lease is bound
   to; F1 proves the same for the rebuild fallback.
4. **The television guide misbehaves for reasons unrelated to the
   change.** The baseline S1 records separates ordinary instability from a
   regression (V2, V4).
5. **An agent account turns out to accept writes.** B1 records each
   account's role; V1 checks that a write is refused where the role is
   read-only, V7 checks it again after the rebuild, and X1 removes any
   read-write account.

## Files

**Fleet (`vergil-claude-plugin`):**

| File | Tasks |
| --- | --- |
| `skills/issue-deploy/SKILL.md` | 1, 2a |
| `skills/issue-validate/SKILL.md` | 1, 2a |
| `skills/issue-validate/references/operational-task-lifecycle.md` | 1, 2a |
| `skills/epic-create/references/operational-tasks.md` | 2b |
| `skills/epic-implement/SKILL.md` | 2b |
| `skills/issue-implement/references/side-paths.md` | 2b |

**Local repo** (created or changed by the network tasks):

| Path | Purpose | Written by |
| --- | --- | --- |
| `plans/2027-01_implementation_plan.md` | step-by-step procedure, no status | L1 |
| `survey/on-site-survey.md` | the survey record | S1 |
| `decisions/<date>_tv-design.md` | the television decision record (§7.5), citing the research behind the alternatives by path | S1, V2 |
| `decisions/<date>_segmentation.md` | segments, rules and each isolation probe's expected result | B1 |
| `decisions/<date>_agent-accounts.md` | each agent account's role, read-only or named read-write | B1 |
| `runbooks/rebuild.md` | the rebuild runbook, written as the bench build runs | B1, W1 |
| `procedures/<task-id>-offline.md` | each live task's offline procedure | each live task |
| `config/home.yml` | inventory and firmware, as built | B1, X1 |
| `evidence/<task-id>/` | raw output | every operational task |

## Delivery

| ID | Task | Repo | Kind | Group | Blocked by |
| --- | --- | --- | --- | --- | --- |
| 1 | Operational skills: commit scope for a local repository | vergil-claude-plugin | code | G1 | - |
| 2a | Operational skills: the live-change mode in `issue-deploy` and `issue-validate` | vergil-claude-plugin | code | G1 | 1 |
| 2b | Operational skills: planning and dispatching live-change tasks | vergil-claude-plugin | code | G1 | 2a |
| R1 | Gate: the skill and tooling changes and the hook guard are released and loaded | .github | deployment | - | 1, 2a, 2b, vergil-project/vergil-tooling#5757, vergil-project/vergil-tooling#5773 |
| L1 | Turn the local plan's checklists into procedure | .github | deployment | - | R1 |
| S1 | On-site survey | .github | deployment | - | R1 |
| B1 | Bench build | .github | deployment | - | S1 |
| B2 | Router records for the stability gate | .github | deployment | - | B1 |
| V1 | Validate the bench build | .github | validation | - | B1, B2 |
| U1 | Internet service upgrade | .github | deployment | - | V1 |
| T1 | Television live test | .github | deployment | - | S1, V1, U1 |
| V2 | Validate the television test and record the decision | .github | validation | - | T1 |
| C1 | Core cutover | .github | deployment | - | V1, U1, V2 |
| V3 | Validate the cutover | .github | validation | - | C1 |
| V4 | Validate television function after the cutover | .github | validation | - | C1 |
| V5 | Validate the stability period | .github | validation | - | V3, V4 |
| A1 | Secondary-area switch swap | .github | deployment | - | V5 |
| V6 | Validate Wi-Fi coverage in each room | .github | validation | - | A1 |
| F1 | Prove the rebuild fallback | .github | deployment | - | A1, V6 |
| W1 | Reproducibility rebuild | .github | deployment | - | F1 |
| V7 | Validate the rebuild | .github | validation | - | W1 |
| X1 | Decommission and as-built documentation | .github | deployment | - | V7 |
| doc-review | Documentation review: home-network-redesign | .github | doc review | - | X1 |
| retrospective | Retrospective: home-network-redesign | .github | retrospective | - | doc-review |

**Groups.** G1, in build order: 1, 2a, 2b. All three change the same
operational skill files in `vergil-claude-plugin`, and 2a and 2b together
make one mode, so they ship as one batch PR and one plugin release.

**Cross-repo dependencies.** R1 is blocked by
`vergil-project/vergil-tooling#5757`, epic 1996's hook guard task (closed;
released), and by `vergil-project/vergil-tooling#5773`, which adds the
`## Backout` and `## Time limit` sections to `vrg-issue-create`.

**A precondition of filing.** `vergil-project/vergil-tooling#5773` is not a
task of this epic: it is a standalone task in `vergil-tooling`'s ad-hoc
epic, because this plan's own tasks cannot be filed until it is released.
`file-tasks` runs only once its release is installed
(`vrg-release-record check vergil-project/vergil-tooling#5773` exits 0);
R1 checks it again.

**No coordinated release task.** The plugin and tooling releases need not
ship together: R1 gates on each, in either order.

**No security advisories** (§7.1). By the owner's decision, review security
findings are recorded privately outside GitHub.

**No fixture runs, and no `dev-` image validation.** The epic changes no
language support, image, shared workflow or release tooling.

**No follow-on task** (§7.7). The owner captures the observability epic
through `intake-capture` when they choose.

## Reset points

**Before filing: the tooling release.** This stop comes in the planning
run, before any task exists. Once `vergil-project/vergil-tooling#5773` has
merged, the owner cuts the tooling release and installs it; `file-tasks`
waits for it:

```bash
cd ~/dev/projects/vergil-project/vergil-tooling && vrg-release
```

The reset points of the epic's run:

1. **R1: the plugin release.** Once G1 has merged, the owner cuts the
   plugin release, then reloads the plugin in the session:

   ```bash
   cd ~/dev/projects/vergil-project/vergil-claude-plugin && vrg-release
   ```

2. **S1: the owner is home.** The survey needs the owner on site.
3. **B1: the bench deliveries.** The router, its memory and storage, then
   the switches, access points and controller as each arrives.
4. **U1: the provider.** The owner orders the upgrade and the handoff
   change from the provider, and waits for it.
5. **T1 and V2: the television evening.** A planned date with every set
   available.
6. **C1, V3, V4: the cutover window.** A planned date; the core deliveries
   in hand.
7. **V5: the stability period.** At least seven days of elapsed time.
8. **A1, V6: the secondary area.** Its delivery in hand.
9. **F1, W1: the rebuild window.** A planned date with low household
   impact.
10. **V7: the post-rebuild stability period.** At least seven days of
    elapsed time after W1.
11. **X1: decommission.** The owner powers off and resets the legacy
    equipment.

Every network task from S1 on is a human stop in itself (live-change mode):
the reset points above are where a long run is expected to reset.

---

### Task 1: Operational skills: commit scope for a local repository

**Files:**

- Modify: `skills/issue-deploy/SKILL.md` (the "No worktree, no commits, no
  PR, and no release" invariant, line 371 on `origin/develop`, and the
  description in the front matter)
- Modify: `skills/issue-validate/SKILL.md` (the "No worktree, no commits,
  no PR" invariant, line 180, and the description)
- Modify: `skills/issue-validate/references/operational-task-lifecycle.md`
  (the "Not PR-workable" invariant, line 11)

- [ ] **Step 1:** In each of the three places, replace "no commits" with
  the rule §7.4 gives, in one shared sentence: the run makes no commit
  through the Vergil tooling to a tracked repository; ad hoc commits
  (working notes, documentation, decision records and raw evidence) are
  allowed only to a local repository with no `vergil.toml` in its ancestry
  and no remote, which the task's `## Procedure` names, made with raw
  `git -C <that repository>`.
- [ ] **Step 2:** Add to the lifecycle reference the check a run makes
  before such a commit: walking up from the named repository to `/`, no
  `vergil.toml` exists, and `git -C <repo> remote` prints nothing. Either
  failing stops the run, with no commit.
- [ ] **Step 3:** `vrg-container-run -- vrg-validate` passes.
- [ ] **Step 4:** Commit with `vrg-commit`.

### Task 2a: Operational skills: the live-change mode in `issue-deploy` and `issue-validate`

**Files:**

- Modify: `skills/issue-deploy/SKILL.md`
- Modify: `skills/issue-validate/SKILL.md`
- Modify: `skills/issue-validate/references/operational-task-lifecycle.md`
  (the mode's shared definition lives here; both skills link to it)

**Interfaces:**

- Produces: the opt-in marker, the line `Mode: live-change` alone in a
  task's `## Intro`; and the step form of a live-change `## Procedure`, a
  numbered list in which each step is one of:

  ```text
  1. Agent: <what the agent runs>
  2. Host check: <what is checked, the command and the expected result>
  3. Owner: <the physical or manual action>
     Check: <the agent's check> | Host check: <…> | Owner attests: <fixed text>
     Rollback: <how the action is undone>
  4. For each <item> in <local record>:
     Owner: … / Check: … / Rollback: …   (the step repeated per item)
  ```

  and two task sections after `## Procedure`, which
  `vergil-project/vergil-tooling#5773` adds to `vrg-issue-create`:
  `## Time limit` (optional), and `## Backout`, how the whole task is
  undone, back to the working state before its first change (required on
  a live-change deployment task).

- [ ] **Step 1:** Define the mode in the lifecycle reference: the marker,
  the step form, and that every `Owner:` step is followed by its check
  and its `Rollback:`. A `Host check:` is a check that needs the owner's
  host (credentials or the host's own network link, never mounted into an
  agent VM): the run gives the owner the command as a paste-ready block,
  the owner runs it in a host shell and pastes back the output, and the
  agent judges it against the stated expected result and writes the raw
  output where the procedure says. A host check that uses a credential
  reads it from a file inside the command, never from the command line,
  and never prints it (no verbose or debug output, no session token); the
  agent redacts anything credential-shaped in the pasted output before it
  writes the output anywhere. A `For each` step repeats its owner
  step, check and rollback once per item of the named record, each
  repetition checked before the next. In a live-change task, owner steps
  live in `## Procedure` (deployment and validation alike);
  `## Human-run steps` is not used.
- [ ] **Step 2:** The run, for a task with the marker: works the
  procedure strictly in order; at each `Owner:` step, hands the action to
  the owner and waits for their report; then runs the check (or records
  the owner's attestation verbatim), and records each passing check in
  the task's result comment as it passes. On a failed check, it guides
  the owner through that step's `Rollback:`, then through the task's
  `## Backout`, confirms the working state from before the task is back,
  and stops `waiting: owner ruling`, with no outcome yet.
- [ ] **Step 3:** The run refuses to start a task with the marker unless
  the owner is present in the session (it asks and waits; a dispatched
  run with no owner ends `waiting: owner` with no outcome).
- [ ] **Step 4:** Failure handling for a task with the marker replaces the
  default: no retry, ever, without the owner's ruling recorded in the
  session. On `waiting: owner ruling` (a failed check, or a time limit
  the procedure names), the owner rules **resume** or **fail**. On
  **resume**, a later run (another date allowed) starts again from step 1
  when the stop ran the `## Backout`, since the backout undid every earlier
  step. A stop that ran no backout (the session lost, or the owner
  pausing) may have been followed by the owner working on alone from the
  offline procedure, so the resumed session first asks the owner what was
  done offline: which steps, which rollbacks, and whether the backout ran.
  If any rollback or the backout ran, it starts again from step 1. If the
  owner went forward, it runs the check of each step done offline, in
  order, records each as done offline, and goes on from the first step
  with no recorded passing check; a failed check there is a failed check
  like any other. Every session that resumes a task first runs its
  connectivity checks again, whatever step it resumes at. On **fail**, the run records
  `Outcome: FAILURE`, and the fix task is filed with `--kind deployment`
  (never an implementation task), its title and body in general terms; it
  carries the marker, uses the step form and has its own `## Backout`, so
  it too runs only with the owner present. A closed live-change task is
  never reopened, and further work is a new task.
- [ ] **Step 5:** Security-class failures keep the lifecycle's security
  screening: a failed check that is security-class is handled as a
  security item, not written into the result comment or the fix task.
  Its details are kept in the task's operational state directory, with
  that directory's checks, until the owner's ruling, exactly as the
  lifecycle keeps any security item today; the item is recorded with
  `vrg-security-record` only on a `record` ruling. Where the task's epic
  records no advisories (its plan says so), the `record` ruling is not
  offered: the owner rules the details deleted or moved to the owner's
  own private store, and the public fix task says only "security-class
  failure".
- [ ] **Step 6:** Each skill's description and invariant list mentions the
  mode in one line, linking to the lifecycle reference.
- [ ] **Step 7:** `vrg-container-run -- vrg-validate` passes.
- [ ] **Step 8:** Commit with `vrg-commit`.

### Task 2b: Operational skills: planning and dispatching live-change tasks

**Files:**

- Modify: `skills/epic-create/references/operational-tasks.md` (how a
  plan writes a live-change task: when to use the mode, the marker, the
  step form, owner steps in validation tasks)
- Modify: `skills/epic-implement/SKILL.md` (dispatch, near line 335 on
  `origin/develop`)
- Modify: `skills/issue-implement/references/side-paths.md` (the body
  sections it lists for operational tasks)

**Interfaces:**

- Consumes: the marker and step form from 2a.

- [ ] **Step 1:** `operational-tasks.md`: a "Live-change tasks" section,
  stating that operational tasks cover any operational change to an
  environment, not only syncs of merged code, and when a plan marks a task
  live-change (it changes a live environment through a person's hands, or
  is not safe to re-run).
- [ ] **Step 2:** `epic-implement`: a runnable task with the marker is
  never dispatched to a task-runner; it is listed as a stop for the human
  ("runs with the owner present"), with the command the owner runs
  (`/vergil:issue-deploy <ref>` or `/vergil:issue-validate <ref>`).
- [ ] **Step 3:** `side-paths.md`: add the marker, the step form (`Host check:`,
  `For each`) and the `## Time limit` and `## Backout` sections to the
  sections it lists, linking to 2a's definition.
- [ ] **Step 4:** `vrg-container-run -- vrg-validate` passes.
- [ ] **Step 5:** Commit with `vrg-commit`.

### Task R1: Gate: the skill and tooling changes and the hook guard are released and loaded (deployment)

- **Intro:** The epic's first committing task and its first live-change
  task both wait on released, loaded skills, on the released tooling
  change that adds the backout and time limit sections, and on the
  released hook guard (§7.2, §7.3, §7.4). This task is that gate.
- **Preconditions:** `vrg-release-record check vergil-project/vergil-claude-plugin#<1>`,
  `#<2a>` and `#<2b>` exit 0; `vrg-release-record check vergil-project/vergil-tooling#5757`
  and `vrg-release-record check vergil-project/vergil-tooling#5773` exit 0.
- **Procedure:** `vrg-plugin-loaded --task vergil-project/vergil-claude-plugin#<2b>`.
- **Acceptance:** every check exits 0.

### Task L1: Turn the local plan's checklists into procedure (deployment)

- **Intro:** Once the tasks are filed, the issues are the only progress
  record (§7.1). The local plan's per-phase checklists become step-by-step
  procedure with no status. Until L1 runs, the local checklists still
  carry status beside the issues; no network task can start before R1
  either, so nothing is tracked in both places in that window.
- **Preconditions:** R1 is closed; `vrg-plugin-loaded --task
  vergil-project/vergil-claude-plugin#<2b>` exits 0.
- **Procedure:**
  1. Agent: in `plans/2027-01_implementation_plan.md`, turn every `- [ ]`
     and `- [x]` item into a plain numbered step, and add under each phase
     heading the plan task ID that tracks it.
  2. Agent: correct the two places the spec supersedes: the rebuild's
     "saved configs" (now §7.3's rule, as W1 gives it) and the request to
     the provider to release the lease at the swap (now §5's hardware
     address reuse).
  3. Block COMMIT (`plans/2027-01_implementation_plan.md`).
- **Acceptance:** no checkbox remains in the file (`grep -c '\[[ x]\]'`
  prints 0); every phase names its task ID; the commit exists.

### Task S1: On-site survey (deployment, live-change)

- **Intro:**

  ```text
  Mode: live-change
  ```

  Record the current network as it is, the
  remaining ordering items, the inputs to the bench build, and the
  television baseline. Nothing is changed.
- **Preconditions:** R1 is closed; the owner is on site.
- **Procedure:**
  1. Owner: check the current service bill and get the upgrade quote.
     Check: Owner attests: "bill and quote recorded in survey/on-site-survey.md".
     Rollback: none (no change).
  2. Owner: trace the current path from the provider's terminal to every
     router and switch, and the handoff type.
     Check: the agent reads it back into `survey/on-site-survey.md` and the
     owner confirms it.
     Rollback: none.
  3. Owner: list the set-top boxes and how each gets its data; count the
     active room jacks; choose each access point's mount; check the
     closet's heat and power headroom; list the secondary area's wired
     devices.
     Check: each item is in `survey/on-site-survey.md`.
     Rollback: none.
  4. Agent: from steps 2 and 3, write the choice between the two
     television forms (§7.5) into a new `decisions/<date>_tv-design.md`,
     citing by its local path the research behind the alternatives, the
     provider comparison included, and confirming that it is in the
     local repo.
  5. Owner: start the television baseline: note every guide or on-demand
     fault on any set until T1, with its date.
     Check: the baseline section exists in `decisions/<date>_tv-design.md`.
     Rollback: none.
  6. Owner: buy the patch cables for the counted jacks.
     Check: Owner attests: "patch cables in hand".
     Rollback: none.
  7. Block COMMIT (`survey/on-site-survey.md`, `decisions/<date>_tv-design.md`).
- **Backout:** none: the task changes nothing on the network, so there is
  nothing to undo.
- **Acceptance:** the survey record covers every item of steps 1–3; the
  television decision record names the chosen form and holds a baseline
  section; the commit exists.

### Task B1: Bench build (deployment, live-change)

- **Intro:**

  ```text
  Mode: live-change
  ```

  Build the new router, then each switch,
  access point and controller as it arrives, on the bench behind the
  current router, writing every step into the rebuild runbook as it is
  done. The live network is not changed.
- **Preconditions:** the router, its memory and its storage are delivered
  (owner attests in a comment: "router parts delivered").
- **Procedure:**
  1. Block LW.
  2. Owner: install the memory and storage; run the memory test overnight.
     Check: Owner attests: "memory test: overnight, 0 errors"; the agent
     records the part number in `config/home.yml`.
     Rollback: replace the memory module and repeat.
  3. Owner: install the current router operating system release, and move
     the workstation's wired connection to the bench router.
     Host check: the router's admin interface answers on the bench.
     Rollback: reinstall; move the wired connection back to the current
     router.
  4. Agent: finalise `decisions/<date>_segmentation.md` from the local
     draft and the survey: each segment, its purpose, the rules between
     segments, and **each isolation probe with its expected result,
     blocked or allowed**, every path into the management segment from a
     less-trusted segment expected blocked (§7.3). For the reverse
     direction, it names a target device in each less-trusted segment,
     which the probes from the trusted segment (and from management, where
     reachable) are aimed at.
  5. Owner: configure the segments, addressing, name resolution and
     firewall rules from that record, guided step by step.
     Host check: the router reports each segment's interface up.
     Rollback: restore the previous step's state from the runbook.
  6. For each segment in `decisions/<date>_segmentation.md`:
     Owner: move the workstation's wired connection into it.
     Host check: the wired interface gets an address in that segment and
     resolves names; raw output in `evidence/B1/`.
     Rollback: move the wired connection back.
  7. Owner: for each switch, access point and the controller, as each
     arrives: bring it up, adopt it, update its firmware, build the
     wireless networks mapped to segments.
     Host check: its adoption status; the agent records its firmware in
     `config/home.yml`.
     Rollback: factory-reset the device and repeat.
  8. Owner: create the agent's account on the router and on the
     controller: read-only where the device offers a simple read-only
     role covering the checks, otherwise a read-write account named for
     the agent; store each credential under `~/.config/home-network/`.
     Check: the agent writes `decisions/<date>_agent-accounts.md` naming
     each account's role (never the credential) and, for each read-only
     account, the one harmless setting V1's write test changes and that
     setting's current value.
     Rollback: delete the account.
  9. Owner: export each device's configuration to
     `~/.config/home-network/exports/` on the workstation, outside the
     projects tree and every agent VM mount (§5 secrets).
     Check: Owner attests: "exports stored under ~/.config/home-network/exports/".
     Rollback: none.
  10. Agent: `runbooks/rebuild.md` holds every step done above, in order,
      with no step that depends on an export.
  11. Block COMMIT (`config/home.yml`, `decisions/<date>_segmentation.md`,
      `decisions/<date>_agent-accounts.md`, `runbooks/rebuild.md`,
      `evidence/B1/`).
- **Backout:** power down the bench equipment and move the wired
  connection back to the current router; the live network was never
  touched.
- **Acceptance:** each step's check passed; `config/home.yml`, the
  segmentation and agent-account records and the runbook are committed;
  the result names every device as "adopted" by count only.

### Task B2: Router records for the stability gate (deployment, live-change)

- **Intro:**

  ```text
  Mode: live-change
  ```

  The stability gate (V5) is met from the
  router's and controller's own records (§7.3). Confirm they cover at
  least seven days, or extend whichever falls short.
- **Preconditions:** B1 is closed.
- **Procedure:**
  1. Block LW.
  2. Owner: move the workstation's wired connection into the bench
     router's trusted segment.
     Host check: the router's admin interface answers.
     Rollback: move the wired connection back to the current router.
  3. Host check: how far back the router's uptime, WAN event log and
     reboot history, and the controller's, are kept; the agent writes the
     answer to `evidence/B2/retention.md`.
  4. Owner (only if the router keeps less than seven days): enable the
     router's persistent logging of those three, as the agent guides.
     Host check: a test event is written and survives a reboot.
     Rollback: disable it.
  5. Owner (only if the controller keeps less than seven days): raise the
     controller's retention to at least seven days, or send its events to
     the router's persistent log, as the agent guides.
     Host check: a test event is written and survives a reboot of the
     controller.
     Rollback: restore the previous retention, or stop sending the events.
  6. Agent: add the steps done to `runbooks/rebuild.md`.
  7. Block COMMIT (`evidence/B2/`, `runbooks/rebuild.md`).
- **Backout:** undo steps 4 and 5 where they ran (the previous logging and
  retention settings) and move the wired connection back to the current
  router; the bench equipment is otherwise as B1 left it, and the live
  network was never touched.
- **Acceptance:** both devices' records are shown to cover at least seven
  days.

### Task V1: Validate the bench build (validation, live-change)

- **Intro:**

  ```text
  Mode: live-change
  ```

  Gate before anything touches the live
  network.
- **Preconditions:** B1 and B2 are closed.
- **Procedure:**
  1. Block LW.
  2. Owner: move the workstation's wired connection into the bench
     router's trusted segment.
     Host check: the router answers; every adopted device shows adopted
     and on its recorded firmware.
     Rollback: move the wired connection back to the current router.
  3. For each segment in `decisions/<date>_segmentation.md`:
     Owner: move the workstation's wired connection into it.
     Host check: the wired interface gets an address in that segment and
     resolves names; raw output in `evidence/V1/`.
     Rollback: move the wired connection back to the trusted segment.
  4. For each account `decisions/<date>_agent-accounts.md` records as
     read-only:
     Host check: a write attempt with that account, changing the harmless
     setting the record names, is refused.
     Rollback: if the write was accepted, the owner restores the setting
     to the value the record gives, with the owner's admin account.
  5. Agent: `runbooks/rebuild.md` covers every device in `config/home.yml`.
  6. Block COMMIT (`evidence/V1/`).
- **Backout:** move the wired connection back to the current router; the
  live network was never touched.
- **Acceptance:** every check passes; the result gives counts only (for
  example "segments: all addressed; devices: all adopted; read-only
  writes refused: 2 of 2").

### Task U1: Internet service upgrade (deployment, live-change)

- **Intro:**

  ```text
  Mode: live-change
  ```

  Upgrade the service tier on the
  *current* setup first, one variable at a time, and have the provider
  enable the Ethernet handoff the cutover needs. Neither changes on-site
  equipment.
- **Preconditions:** V1 is closed; the owner has the quote from S1.
- **Procedure:**
  1. Block LW.
  2. Owner: order the upgrade and the Ethernet handoff from the provider,
     for a low-impact time.
     Check: Owner attests: "provider confirms upgrade and handoff date".
     Rollback: none (no on-site change).
  3. Agent: write `procedures/U1-offline.md` (the power-cycle recovery,
     and when to call the provider).
  4. Owner: on the date, after the provider's change, connect the
     workstation's wired connection at the current router.
     Host check: a speed test bound to the wired interface is at least
     80% of the new tier; raw output in `evidence/U1/`.
     Rollback: if the link is down, the current router is unchanged, so
     power-cycle the provider's terminal and the router. If that does not
     restore it, recovery needs the provider: the provider's own change is
     the stated exception to the rollback rule (Global constraints).
  5. Block COMMIT (`procedures/U1-offline.md`, `evidence/U1/`).
- **Backout:** step 4's rollback; nothing on site has changed.
- **Acceptance:** the speed check passed and the Ethernet handoff is
  confirmed enabled.

### Task T1: Television live test (deployment, live-change)

- **Intro:**

  ```text
  Mode: live-change
  ```

  For one evening, put the bench-built
  router in front of the provider's router in the form S1 chose (§7.5),
  observe every set, then back out.
- **Preconditions:** S1, V1 and U1 are closed (the Ethernet handoff is
  enabled); a planned date with every set available, recorded in a
  comment.
- **Procedure:**
  1. Block LW.
  2. Agent: write `procedures/T1-offline.md` (the setup, the observation
     list, the backout).
  3. Owner: re-cable so the new router sits between the provider's
     terminal and the provider's router, reusing the hardware address the
     provider's lease is bound to.
     Host check: the new router has an internet address.
     Rollback: the backout.
  4. Owner: on every set, try live channels, the guide, on demand and the
     recorder.
     Check: the owner's per-set observations, written by the agent to
     `evidence/T1/observations.md`.
     Rollback: the backout.
  5. Owner: the backout.
     Host check: the internet link is back through the old path.
     Rollback: none.
  6. Block COMMIT (`procedures/T1-offline.md`, `evidence/T1/`).
- **Time limit:** three hours from step 3. At the limit, the run stops as
  for a failed check: the backout, then `waiting: owner ruling`.
- **Backout:** restore the previous cabling, the provider's router back
  directly on the provider's terminal, within 30 minutes.
- **Acceptance:** the observations exist for every set; the backout
  passed. The verdict is V2's.

### Task V2: Validate the television test and record the decision (validation, live-change)

- **Intro:**

  ```text
  Mode: live-change
  ```

  An attestation-only gate (§7.3, §7.5).
- **Preconditions:** T1 is closed; the owner comments exactly "Owner
  attests: during T1, every set showed live channels, guide, on demand and
  the recorder working, beyond the baseline's ordinary faults", or
  comments the failures.
- **Procedure:**
  1. Agent: write the dated decision into `decisions/<date>_tv-design.md`:
     the design confirmed, or the design alternative the owner chooses
     with each §5 constraint it relaxes named.
  2. Block COMMIT (`decisions/<date>_tv-design.md`).
- **Acceptance:** the attestation comment exists and the decision record
  is dated and committed. A failed test with no alternative chosen is a
  FAILURE; any re-test is a new task.

### Task C1: Core cutover (deployment, live-change)

- **Intro:**

  ```text
  Mode: live-change
  ```

  Move the household onto the new core,
  one action at a time.
- **Preconditions:** V1, U1 and V2 are closed; the decision record
  confirms the design, or, for a design alternative, this plan and this
  task's body have been corrected for it (§7.2); the core switch, the
  access points and the battery backup are delivered (owner attests in a
  comment); a planned date.
- **Procedure:**
  1. Block LW.
  2. Agent: write `procedures/C1-offline.md`.
  3. Owner: install the battery backup, the router and the core switch in
     the closet; load-test the battery backup.
     Check: Owner attests: "battery backup load test passed".
     Host check: the router and switch answer.
     Rollback: power down the new equipment; nothing live has moved.
  4. Owner: connect the new router's WAN port to a LAN port of the current
     router, so the new core sits behind the existing path (a temporary
     double NAT) and the household's uplink is unchanged.
     Host check: the new router has an upstream address and reaches the
     internet; a speed test bound to the wired interface, as a sanity
     check only (U1's figure is checked at step 7).
     Rollback: disconnect the new router's WAN port.
  5. For each room jack in `survey/on-site-survey.md`:
     Owner: move it to the core switch.
     Host check: the jack's device has an address on its recorded segment
     and reaches the internet.
     Rollback: move that jack back to the old equipment, which still
     carries the uplink.
  6. For each access point in `config/home.yml`:
     Owner: connect it to its jack.
     Host check: it is adopted and broadcasting.
     Rollback: disconnect it.
  7. Owner: move the provider's terminal from the current router to the
     new router's WAN port, reusing the hardware address the lease is
     bound to.
     Host check: the new router has an internet address; a speed test
     bound to the wired interface meets U1's figure.
     Rollback: return the provider's terminal to the current router and
     the new router's WAN behind it, as after step 4, within 30 minutes.
  8. Owner: place the provider's router per the decision record.
     Host check: the television segment is up.
     Rollback: return it to its old position.
  9. Agent: update `runbooks/rebuild.md` and `config/home.yml`.
  10. Block COMMIT (`procedures/C1-offline.md`, `runbooks/rebuild.md`,
      `config/home.yml`, `evidence/C1/`).
- **Time limit:** four hours from step 3. At the limit, the run stops as
  for a failed check: the backout, then `waiting: owner ruling`.
- **Backout:** return the provider's router, the provider's terminal and
  every moved jack and access point to the old equipment, in the reverse
  order of the steps done, within 30 minutes; the new equipment stays
  powered but carries nothing. Its return of the provider's terminal and
  router is tested by T1's backout, which puts the provider's router back
  directly on the terminal without the provider; the jacks and access
  points go back to equipment whose uplink is still in place.
- **Acceptance:** every step's check passed; the old equipment is kept
  untouched for F1.

### Task V3: Validate the cutover (validation, live-change)

- **Intro:**

  ```text
  Mode: live-change
  ```

  Verify the live network from each
  segment (§7.3).
- **Preconditions:** C1 is closed.
- **Procedure:**
  1. Block LW.
  2. Host check: from the trusted segment, a speed test bound to the
     wired interface, and the reverse isolation probes toward the target
     device the segmentation record names in each less-trusted segment
     (and from management, where reachable), each compared with its
     expected result; raw output in `evidence/V3/`.
  3. For each less-trusted segment in `decisions/<date>_segmentation.md`:
     Owner: move the workstation's wired connection into it.
     Host check: that segment's outbound isolation probes and its
     internet reach, each bound to the wired interface and compared with
     its expected result; raw output in `evidence/V3/`.
     Rollback: move the wired connection back.
  4. Owner: assign a switch port to the guest segment for the check, and
     move the workstation's wired connection to it.
     Host check: the guest segment's outbound isolation probes, toward
     the trusted and management segments, and its internet reach, each
     bound to the wired interface and compared with its expected result
     in the segmentation record; raw output in `evidence/V3/`.
     Rollback: move the wired connection back and restore the port's
     previous assignment.
  5. Owner: join a phone to the guest wireless network and open an
     internet site.
     Check: Owner attests: "guest Wi-Fi reaches the internet".
     Rollback: none.
  6. Block COMMIT (`evidence/V3/`).
- **Backout:** restore any port assigned to the guest segment, and move
  the wired connection back to the trusted segment.
- **Acceptance:** the speed meets U1's figure; every probe matches its
  expected result (for example "isolation: 24 of 24 as expected"); guest
  is internet-only.

### Task V4: Validate television function after the cutover (validation, live-change)

- **Intro:**

  ```text
  Mode: live-change
  ```

  An attestation-only gate (§7.3).
- **Preconditions:** C1 is closed; the owner comments exactly "Owner
  attests: after the cutover, every set shows live channels, guide, on
  demand and the recorder working, beyond the baseline's ordinary
  faults".
- **Procedure:** Agent: confirm the comment exists.
- **Acceptance:** the attestation comment exists.

### Task V5: Validate the stability period (validation, live-change)

- **Intro:**

  ```text
  Mode: live-change
  ```

  Stability is measured, not judged (§7.3).
- **Preconditions:** V3 and V4 are closed; at least seven days have passed
  since C1 closed.
- **Procedure:**
  1. Host check: a read of the router's and the controller's uptime, WAN
     event log and reboot history over the period; raw output in
     `evidence/V5/`.
  2. Block COMMIT (`evidence/V5/`).
- **Acceptance:** no unplanned reboot of either and no WAN loss longer
  than 5 minutes in the period.

### Task A1: Secondary-area switch swap (deployment, live-change)

- **Intro:**

  ```text
  Mode: live-change
  ```

  Replace the secondary area's switch and
  mount its access point.
- **Preconditions:** V5 is closed; the secondary area's switch and access
  point are delivered (owner attests in a comment).
- **Procedure:**
  1. Block LW.
  2. Agent: write `procedures/A1-offline.md`.
  3. Owner: replace the old switch with the new one on the existing uplink.
     Host check: it is adopted and each recorded wired device has an
     address on its segment.
     Rollback: put the old switch back.
  4. Owner: mount and connect the access point.
     Host check: it is adopted and broadcasting.
     Rollback: disconnect it.
  5. Agent: update the runbook and `config/home.yml`.
  6. Block COMMIT (`procedures/A1-offline.md`, `runbooks/rebuild.md`,
     `config/home.yml`).
- **Time limit:** two hours from step 3. At the limit, the run stops as
  for a failed check: the backout, then `waiting: owner ruling`.
- **Backout:** put the old switch back on the uplink and disconnect the
  new access point, within 30 minutes. It never touches the household's
  internet link, whose path the swap leaves unchanged, so it needs no
  earlier test of its own.
- **Acceptance:** every check passed.

### Task V6: Validate Wi-Fi coverage in each room (validation, live-change)

- **Intro:**

  ```text
  Mode: live-change
  ```

  An attestation-only gate (§7.3).
- **Preconditions:** A1 is closed; the owner comments exactly "Owner
  attests: Wi-Fi works in every room listed in survey/on-site-survey.md".
- **Procedure:** Agent: confirm the comment exists.
- **Acceptance:** the attestation comment exists.

### Task F1: Prove the rebuild fallback (deployment, live-change)

- **Intro:**

  ```text
  Mode: live-change
  ```

  The rebuild's precondition (§7.3): a
  fallback that carries the whole household, its internet link, its
  Wi-Fi and its room jacks, proven by switching all of it in.
- **Preconditions:** A1 and V6 are closed; the legacy equipment is still
  in place.
- **Procedure:**
  1. Block LW.
  2. Agent: write `procedures/F1-offline.md`, which is also the rebuild's
     fallback procedure: the gateway, the household Wi-Fi and the room
     jacks, each with its way back.
  3. Owner: switch in the provider's equipment as a temporary gateway,
     with the hardware address the lease is bound to.
     Host check: an internet address is obtained with no provider
     contact; a speed test bound to the wired interface passes.
     Rollback: switch the new router back in.
  4. Owner: turn on the household Wi-Fi of the provider's router; join a
     phone to it and open an internet site.
     Check: Owner attests: "household Wi-Fi reaches the internet through
     the fallback".
     Rollback: turn that Wi-Fi off.
  5. For each room jack in `survey/on-site-survey.md`:
     Owner: move it from the core switch to the legacy switching.
     Host check: the jack's device has an address and reaches the
     internet.
     Rollback: move that jack back to the core switch.
  6. For each room jack moved in step 5:
     Owner: move it back to the core switch.
     Host check: the jack's device has an address on its recorded segment.
     Rollback: none (step 5's state is a working fallback).
  7. Owner: turn off the provider's router's household Wi-Fi and switch
     the new router back in.
     Host check: V3's speed test passes again.
     Rollback: none.
  8. Block COMMIT (`procedures/F1-offline.md`, `evidence/F1/`).
- **Time limit:** three hours from step 3. At the limit, the run stops as
  for a failed check: the backout, then `waiting: owner ruling`.
- **Backout:** the new network back in, in the reverse order of the steps
  done (jacks to the core switch, the provider's Wi-Fi off, the new router
  in), within 30 minutes.
- **Acceptance:** the whole fallback (gateway, household Wi-Fi and every
  room jack) was switched in, and the new network switched back, within
  30 minutes each.

### Task W1: Reproducibility rebuild (deployment, live-change)

- **Intro:**

  ```text
  Mode: live-change
  ```

  The one exception to one change at a
  time (§7.3): reset every device and rebuild from `runbooks/rebuild.md`
  alone. Allowed artifacts: installer and firmware images, and the
  runbook's own files. No configuration export or controller backup of
  any device.
- **Preconditions:** F1 is closed; a planned date, recorded in a comment
  with a four-hour time limit.
- **Procedure:**
  1. Block LW.
  2. Agent: write `procedures/W1-offline.md`, for the owner working
     without the agent: the reset order; follow `runbooks/rebuild.md`
     step by step, noting each gap on paper for the agent to record once
     it is back; the time limit and its deadline for this date; and, at
     the limit or on any failure the owner cannot clear, switch in the
     fallback by `procedures/F1-offline.md`.
  3. Owner: factory-reset the router, the switches, the access points and
     the controller.
     Check: Owner attests: "all devices reset".
     Rollback: F1's fallback procedure.
  4. Owner: rebuild each device by `runbooks/rebuild.md`, step by step.
     The agent records each gap (a step needed but not written) in
     `evidence/W1/gaps.md`.
     Check: each runbook step's own check.
     Rollback: F1's fallback procedure.
  5. Block COMMIT (`procedures/W1-offline.md`, `evidence/W1/gaps.md`,
     `runbooks/rebuild.md`).
- **Time limit:** four hours from step 3. At the limit, the run stops as
  for a failed check: the backout, then `waiting: owner ruling`; the
  owner rules **resume** (on another date, from step 1, since the backout
  ran) or **fail** (task 2a, step 4).
- **Backout:** F1's whole fallback procedure: the provider's equipment as
  gateway, its household Wi-Fi on, and every room jack on the legacy
  switching, which carry the household until the rebuild resumes.
- **Acceptance:** the rebuild finished within the time limit.

### Task V7: Validate the rebuild (validation, live-change)

- **Intro:**

  ```text
  Mode: live-change
  ```

  The rebuild proves the documentation
  complete (§4, §7.3).
- **Preconditions:** W1 is closed; at least seven days have passed since
  W1 closed.
- **Procedure:**
  1. Block LW.
  2. Host check: from the trusted segment, a speed test bound to the
     wired interface, and the reverse isolation probes toward the target
     device the segmentation record names in each less-trusted segment
     (and from management, where reachable), each compared with its
     expected result; raw output in `evidence/V7/`.
  3. For each less-trusted segment in `decisions/<date>_segmentation.md`:
     Owner: move the workstation's wired connection into it.
     Host check: that segment's outbound isolation probes and its
     internet reach, each bound to the wired interface and compared with
     its expected result; raw output in `evidence/V7/`.
     Rollback: move the wired connection back.
  4. Owner: assign a switch port to the guest segment for the check, and
     move the workstation's wired connection to it.
     Host check: the guest segment's outbound isolation probes, toward
     the trusted and management segments, and its internet reach, each
     bound to the wired interface and compared with its expected result
     in the segmentation record; raw output in `evidence/V7/`.
     Rollback: move the wired connection back and restore the port's
     previous assignment.
  5. Owner: join a phone to the guest wireless network and open an
     internet site.
     Check: Owner attests: "guest Wi-Fi reaches the internet".
     Rollback: none.
  6. Host check: a read of the router's and the controller's uptime, WAN
     event log and reboot history since W1 closed; raw output in
     `evidence/V7/`.
  7. For each account `decisions/<date>_agent-accounts.md` records as
     read-only:
     Host check: a write attempt with that account, changing the harmless
     setting the record names, is refused.
     Rollback: if the write was accepted, the owner restores the setting
     to the value the record gives, with the owner's admin account.
  8. Agent: `evidence/W1/gaps.md` lists no gap.
  9. Block COMMIT (`evidence/V7/`).
- **Backout:** restore any port assigned to the guest segment, and move
  the wired connection back to the trusted segment.
- **Acceptance:** the speed meets U1's figure; every probe matches its
  expected result; guest is internet-only; no unplanned reboot of either
  device and no WAN loss longer than 5 minutes since W1; every read-only
  account's write is refused (for example "read-only writes refused: 2 of
  2"); and there were no gaps. A gap is a FAILURE: its fix is a runbook update and a new rebuild
  task.

### Task X1: Decommission and as-built documentation (deployment, live-change)

- **Intro:**

  ```text
  Mode: live-change
  ```

  Retire the legacy equipment, finish the
  documentation and remove any read-write agent account.
- **Preconditions:** V7 is closed.
- **Procedure:**
  1. Owner: power off and factory-reset each legacy device.
     Check: Owner attests: "legacy equipment reset".
     Rollback: none.
  2. Owner: delete every account `decisions/<date>_agent-accounts.md`
     records as read-write.
     Host check: a login with each deleted account is refused.
     Rollback: none.
  3. Agent: update `config/home.yml` to as-built (models, serials,
     firmware, port maps, segments, addressing).
  4. Block COMMIT (`config/home.yml`).
- **Backout:** none: the live network is not changed, and the legacy
  equipment it retires is no longer needed once V7 has passed.
- **Acceptance:** every check passed; `config/home.yml` is committed.

### Task doc-review: Documentation review: home-network-redesign

Filed in `vergil-project/.github` (§7.6). Check that the local repo
describes the network as built (`config/home.yml`, the decision records and
`runbooks/rebuild.md`), and that G1 has landed. Spawn a doc task in
`vergil-claude-plugin` wherever its documentation of operational tasks
(`docs/site/docs/skills/index.md` and any page describing deployment or
validation runs) does not yet describe the live-change mode.

### Task retrospective: Retrospective: home-network-redesign

Filed in `vergil-project/.github` with `--kind retrospective`; written
with `epic-retrospective`. It records the observability follow-on epic
(§7.7), with its intake reference if the owner has captured it.
