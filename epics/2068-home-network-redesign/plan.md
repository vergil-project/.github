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
(tasks 1, 2a and 2b, one batch) are released and loaded first (R1). Every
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
  anywhere else.
- **Live-change mode** (§7.4): every network task from S1 on carries the
  line `Mode: live-change` in its `## Intro` and the step form task 2a
  defines. It runs with the owner present; `epic-implement` never
  dispatches it unattended.
- **Live-window connectivity** (§7.3): every task that changes the live
  network opens with the same two steps: (1) the owner joins the
  workstation's Wi-Fi to the phone hotspot; (2) a host-session check that
  the workstation's default route uses the hotspot interface and that the
  wired interface carries no default route. A failure stops the task
  before its first change.
- **Rollback time limit** (§5): each owner step's rollback restores the
  previous working state within 15 minutes; a whole task's backout
  restores the internet link within 30 minutes, never by contacting the
  provider. The rebuild (W1) is the one exception, with its own limit.
- **Offline procedure** (§7.3): every task that changes the live network
  has `procedures/<task-id>-offline.md`, written before the task's first
  live step, which the owner can follow alone, rollback included.
- **Agent credentials** (§5): kept under `~/.config/home-network/` on the
  workstation (outside the projects tree, and not mounted into agent VMs).
  Every check that needs them runs from a host session, named in the task
  as "host-session check". No credential is ever written to the local repo
  or to any issue.
- **Fix tasks** (§7.3, §7.4): a failed operational task is not retried
  without the owner's ruling; its fix is a new deployment task, titled and
  written in general terms.

## Review focus

The conditions most likely to bite that no single task's acceptance
covers on its own:

1. **The hotspot drops mid-window.** The owner continues from the offline
   procedure, and the agent's checks run once the session is back; every
   live task's offline procedure must cover its rollback without the agent.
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
   read-only, and X1 removes any read-write account.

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
| `decisions/<date>_tv-design.md` | the television decision record (§7.5) | S1, V2 |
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
| R1 | Gate: the skill changes and the hook guard are released and loaded | .github | deployment | - | 1, 2a, 2b, vergil-project/vergil-tooling#5757 |
| L1 | Turn the local plan's checklists into procedure | .github | deployment | - | R1 |
| S1 | On-site survey | .github | deployment | - | R1 |
| B1 | Bench build | .github | deployment | - | S1 |
| B2 | Router records for the stability gate | .github | deployment | - | B1 |
| V1 | Validate the bench build | .github | validation | - | B1, B2 |
| U1 | Internet service upgrade | .github | deployment | - | V1 |
| T1 | Television live test | .github | deployment | - | S1, V1 |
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

**Cross-repo dependency.** R1 is blocked by
`vergil-project/vergil-tooling#5757`, epic 1996's hook guard task (closed;
its change is not yet in a release).

**No coordinated release task.** The plugin and tooling releases need not
ship together: R1 gates on both, in either order.

**No security advisories** (§7.1). By the owner's decision, review security
findings are recorded privately outside GitHub.

**No fixture runs, and no `dev-` image validation.** The epic changes no
language support, image, shared workflow or release tooling.

**No follow-on task** (§7.7). The owner captures the observability epic
through `intake-capture` when they choose.

## Reset points

1. **R1: the releases.** Once G1 has merged, the owner cuts the plugin
   release and, if no release yet contains `vergil-tooling#5757`, the
   tooling release, then reloads the plugin in the session:

   ```bash
   cd ~/dev/projects/vergil-project/vergil-claude-plugin && vrg-release
   cd ~/dev/projects/vergil-project/vergil-tooling && vrg-release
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
9. **F1, W1, V7: the rebuild window.** A planned date with low household
   impact.
10. **X1: decommission.** The owner powers off and resets the legacy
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
  2. Owner: <the physical or manual action>
     Check: <the agent's check> | Owner attests: <fixed text>
     Rollback: <how the action is undone>
  ```

- [ ] **Step 1:** Define the mode in the lifecycle reference: the marker,
  the step form, and that every `Owner:` step is followed by its `Check:`
  and its `Rollback:`. In a live-change task, owner steps live in
  `## Procedure` (deployment and validation alike); `## Human-run steps`
  is not used.
- [ ] **Step 2:** The run, for a task with the marker: works the
  procedure strictly in order; at each `Owner:` step, hands the action to
  the owner and waits for their report; then runs the `Check:` (or records
  the owner's attestation verbatim); on a failed check, guides the owner
  through that step's `Rollback:`, confirms the previous check passes
  again, and records `Outcome: FAILURE`.
- [ ] **Step 3:** The run refuses to start a task with the marker unless
  the owner is present in the session (it asks and waits; a dispatched
  run with no owner ends `waiting: owner` with no outcome).
- [ ] **Step 4:** Failure handling for a task with the marker replaces the
  default: no retry, ever, without the owner's ruling recorded in the
  session; the fix task is filed with `--kind deployment` (never an
  implementation task), its title and body in general terms; a closed
  live-change task is never reopened, and further work is a new task.
- [ ] **Step 5:** Each skill's description and invariant list mentions the
  mode in one line, linking to the lifecycle reference.
- [ ] **Step 6:** `vrg-container-run -- vrg-validate` passes.
- [ ] **Step 7:** Commit with `vrg-commit`.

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
- [ ] **Step 3:** `side-paths.md`: add the marker and the step form to the
  sections it lists, linking to 2a's definition.
- [ ] **Step 4:** `vrg-container-run -- vrg-validate` passes.
- [ ] **Step 5:** Commit with `vrg-commit`.

### Task R1: Gate: the skill changes and the hook guard are released and loaded (deployment)

- **Intro:** The epic's first committing task and its first live-change
  task both wait on released, loaded skills and on the released hook guard
  (§7.2, §7.3). This task is that gate.
- **Preconditions:** `vrg-release-record check vergil-project/vergil-claude-plugin#<1>`,
  `#<2a>` and `#<2b>` exit 0; `vrg-release-record check vergil-project/vergil-tooling#5757`
  exits 0.
- **Procedure:** `vrg-plugin-loaded --task vergil-project/vergil-claude-plugin#<2b>`.
- **Acceptance:** every check exits 0.

### Task L1: Turn the local plan's checklists into procedure (deployment)

- **Intro:** Once the tasks are filed, the issues are the only progress
  record (§7.1). The local plan's per-phase checklists become step-by-step
  procedure with no status.
- **Preconditions:** R1 is closed.
- **Procedure:**
  1. Agent: in `plans/2027-01_implementation_plan.md`, turn every `- [ ]`
     and `- [x]` item into a plain numbered step, and add under each phase
     heading the plan task ID that tracks it.
  2. Agent: correct the two places the spec supersedes: the rebuild's
     "saved configs" (now §7.3's rule, as W1 gives it) and the request to
     the provider to release the lease at the swap (now §5's hardware
     address reuse).
  3. Agent: commit.
- **Acceptance:** no checkbox remains in the file (`grep -c '\[[ x]\]'`
  prints 0); every phase names its task ID; the commit exists.

### Task S1: On-site survey (deployment, live-change)

- **Intro:** `Mode: live-change`. Record the current network as it is, the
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
     television forms (§7.5) into a new `decisions/<date>_tv-design.md`.
  5. Owner: start the television baseline: note every guide or on-demand
     fault on any set until T1, with its date.
     Check: the baseline section exists in `decisions/<date>_tv-design.md`.
     Rollback: none.
  6. Owner: buy the patch cables for the counted jacks.
     Check: Owner attests: "patch cables in hand".
     Rollback: none.
  7. Agent: commit.
- **Acceptance:** the survey record covers every item of steps 1–3; the
  television decision record names the chosen form and holds a baseline
  section; the commit exists.

### Task B1: Bench build (deployment, live-change)

- **Intro:** `Mode: live-change`. Build the new router, then each switch,
  access point and controller as it arrives, on the bench behind the
  current router, writing every step into the rebuild runbook as it is
  done. The live network is not changed.
- **Preconditions:** the router, its memory and its storage are delivered
  (owner attests in a comment: "router parts delivered").
- **Procedure:**
  1. Owner: install the memory and storage; run the memory test overnight.
     Check: Owner attests: "memory test: overnight, 0 errors"; the agent
     records the part number in `config/home.yml`.
     Rollback: replace the memory module and repeat.
  2. Owner: install the current router operating system release.
     Check: host-session check that the router's admin interface answers
     on the bench.
     Rollback: reinstall.
  3. Agent: finalise `decisions/<date>_segmentation.md` from the local
     draft and the survey: each segment, its purpose, the rules between
     segments, and **each isolation probe with its expected result,
     blocked or allowed**, every path into the management segment from a
     less-trusted segment expected blocked (§7.3).
  4. Owner: configure the segments, addressing, name resolution and
     firewall rules from that record, guided step by step.
     Check: host-session check that each segment's interface is up and
     hands out an address.
     Rollback: restore the previous step's state from the runbook.
  5. Owner: for each switch, access point and the controller, as each
     arrives: bring it up, adopt it, update its firmware, build the
     wireless networks mapped to segments.
     Check: host-session check of its adoption status; the agent records
     its firmware in `config/home.yml`.
     Rollback: factory-reset the device and repeat.
  6. Owner: create the agent's account on the router and on the
     controller: read-only where the device offers a simple read-only
     role covering the checks, otherwise a read-write account named for
     the agent; store each credential under `~/.config/home-network/`.
     Check: the agent writes `decisions/<date>_agent-accounts.md` naming
     each account's role (never the credential).
     Rollback: delete the account.
  7. Owner: export each device's configuration to the workstation, outside
     the local repo (§5 secrets).
     Check: Owner attests: "exports stored outside the repo".
     Rollback: none.
  8. Agent: `runbooks/rebuild.md` holds every step done above, in order,
     with no step that depends on an export; commit.
- **Acceptance:** each step's check passed; `config/home.yml`, the
  segmentation and agent-account records and the runbook are committed;
  the result names every device as "adopted" by count only.

### Task B2: Router records for the stability gate (deployment, live-change)

- **Intro:** `Mode: live-change`. The stability gate (V5) is met from the
  router's and controller's own records (§7.3). Confirm they cover at
  least seven days, or add the router's own persistent logging.
- **Preconditions:** B1 is closed.
- **Procedure:**
  1. Agent: host-session check of how far back the router's uptime, WAN
     event log and reboot history, and the controller's, are kept; write
     the answer to `evidence/B2/retention.md`.
  2. Owner (only if either keeps less than seven days): enable the
     router's persistent logging of those three, as the agent guides.
     Check: host-session check that a test event is written and survives
     a reboot.
     Rollback: disable it.
  3. Agent: add the step to `runbooks/rebuild.md`; commit.
- **Acceptance:** both devices' records are shown to cover at least seven
  days.

### Task V1: Validate the bench build (validation, live-change)

- **Intro:** `Mode: live-change`. Gate before anything touches the live
  network.
- **Preconditions:** B1 and B2 are closed.
- **Procedure:**
  1. Agent: host-session checks: the router answers; every segment hands
     out an address and resolves names; every adopted device shows
     adopted and on its recorded firmware.
  2. Agent: for each account `decisions/<date>_agent-accounts.md` records
     as read-only, a host-session write attempt with that account
     (changing one harmless setting) is refused.
  3. Agent: `runbooks/rebuild.md` covers every device in `config/home.yml`.
- **Acceptance:** every check passes; the result gives counts only (for
  example "segments: all addressed; devices: all adopted; read-only
  writes refused: 2 of 2").

### Task U1: Internet service upgrade (deployment, live-change)

- **Intro:** `Mode: live-change`. Upgrade the service tier on the
  *current* setup first, one variable at a time, and have the provider
  enable the Ethernet handoff the cutover needs. Neither changes on-site
  equipment.
- **Preconditions:** V1 is closed; the owner has the quote from S1.
- **Procedure:**
  1. The live-window connectivity steps (Global constraints).
  2. Owner: order the upgrade and the Ethernet handoff from the provider.
     Check: Owner attests: "provider confirms upgrade and handoff date".
     Rollback: none (no on-site change).
  3. Owner: on the date, after the provider's change, run a wired speed
     test at the current router.
     Check: the result is at least 80% of the new tier; raw output in
     `evidence/U1/`.
     Rollback: if the link is down, the current router is unchanged, so
     power-cycle the provider's terminal and the router. If that does not
     restore it, recovery needs the provider: this is the one step whose
     change is the provider's own, so the owner schedules it at a
     low-impact time and the offline procedure says so.
  4. Agent: commit.
- **Acceptance:** the speed check passed and the Ethernet handoff is
  confirmed enabled.

### Task T1: Television live test (deployment, live-change)

- **Intro:** `Mode: live-change`. For one evening, put the bench-built
  router in front of the provider's router in the form S1 chose (§7.5),
  observe every set, then back out.
- **Preconditions:** S1 and V1 are closed; a planned date with every set
  available, recorded in a comment.
- **Procedure:**
  1. The live-window connectivity steps.
  2. Agent: write `procedures/T1-offline.md` (the setup, the observation
     list, the backout).
  3. Owner: re-cable so the new router sits between the provider's
     terminal and the provider's router, reusing the hardware address the
     provider's lease is bound to.
     Check: host-session check that the new router has an internet address.
     Rollback: restore the previous cabling (the backout), within 30 minutes.
  4. Owner: on every set, try live channels, the guide, on demand and the
     recorder.
     Check: the owner's per-set observations, written by the agent to
     `evidence/T1/observations.md`.
     Rollback: the backout.
  5. Owner: the backout.
     Check: the agent confirms the internet link is back through the old
     path.
     Rollback: none.
  6. Agent: commit.
- **Acceptance:** the observations exist for every set; the backout
  passed. The verdict is V2's.

### Task V2: Validate the television test and record the decision (validation, live-change)

- **Intro:** `Mode: live-change`. An attestation-only gate (§7.3, §7.5).
- **Preconditions:** T1 is closed; the owner comments exactly "Owner
  attests: during T1, every set showed live channels, guide, on demand and
  the recorder working, beyond the baseline's ordinary faults", or
  comments the failures.
- **Procedure:**
  1. Agent: write the dated decision into `decisions/<date>_tv-design.md`:
     the design confirmed, or the design alternative the owner chooses
     with each §5 constraint it relaxes named.
  2. Agent: commit.
- **Acceptance:** the attestation comment exists and the decision record
  is dated and committed. A failed test with no alternative chosen is a
  FAILURE; any re-test is a new task.

### Task C1: Core cutover (deployment, live-change)

- **Intro:** `Mode: live-change`. Move the household onto the new core,
  one action at a time.
- **Preconditions:** V1, U1 and V2 are closed; the core switch, the access
  points and the battery backup are delivered (owner attests in a comment);
  a planned date.
- **Procedure:**
  1. The live-window connectivity steps.
  2. Agent: write `procedures/C1-offline.md`.
  3. Owner: install the battery backup, the router and the core switch in
     the closet; load-test the battery backup.
     Check: Owner attests: "battery backup load test passed"; host-session
     check that the router and switch answer.
     Rollback: power down the new equipment; nothing live has moved.
  4. Owner: move the provider's terminal to the new router, reusing the
     hardware address the lease is bound to.
     Check: the new router has an internet address; a wired speed test
     meets U1's figure.
     Rollback: restore the old path, within 30 minutes.
  5. Owner: move room jacks to the core switch, one at a time.
     Check: host-session check that the jack's device has an address on
     its recorded segment.
     Rollback: move that jack back.
  6. Owner: connect each access point to its jack.
     Check: host-session check that it is adopted and broadcasting.
     Rollback: disconnect it.
  7. Owner: place the provider's router per the decision record.
     Check: host-session check that the television segment is up.
     Rollback: return it to its old position.
  8. Agent: update `runbooks/rebuild.md` and `config/home.yml`; commit.
- **Acceptance:** every step's check passed; the old equipment is kept
  untouched for F1.

### Task V3: Validate the cutover (validation, live-change)

- **Intro:** `Mode: live-change`. Verify the live network from each
  segment (§7.3).
- **Preconditions:** C1 is closed.
- **Procedure:**
  1. The live-window connectivity steps.
  2. Agent: wired speed test from the trusted segment.
  3. For each less-trusted segment in `decisions/<date>_segmentation.md`:
     Owner: move the workstation's wired connection into it.
     Check: run that segment's isolation probes, both directions, and
     compare each with its expected result; raw output in `evidence/V3/`.
     Rollback: move the wired connection back.
  4. Agent: from the guest wireless network, internet reaches out and
     nothing internal answers.
- **Acceptance:** the speed meets U1's figure; every probe matches its
  expected result (for example "isolation: 24 of 24 as expected"); guest
  is internet-only.

### Task V4: Validate television function after the cutover (validation, live-change)

- **Intro:** `Mode: live-change`. An attestation-only gate (§7.3).
- **Preconditions:** C1 is closed; the owner comments exactly "Owner
  attests: after the cutover, every set shows live channels, guide, on
  demand and the recorder working, beyond the baseline's ordinary
  faults".
- **Procedure:** Agent: confirm the comment exists.
- **Acceptance:** the attestation comment exists.

### Task V5: Validate the stability period (validation, live-change)

- **Intro:** `Mode: live-change`. Stability is measured, not judged (§7.3).
- **Preconditions:** V3 and V4 are closed; at least seven days have passed
  since C1 closed.
- **Procedure:** Agent: host-session read of the router's and the
  controller's uptime, WAN event log and reboot history over the period;
  raw output in `evidence/V5/`.
- **Acceptance:** no unplanned reboot of either and no WAN loss longer
  than 5 minutes in the period.

### Task A1: Secondary-area switch swap (deployment, live-change)

- **Intro:** `Mode: live-change`. Replace the secondary area's switch and
  mount its access point.
- **Preconditions:** V5 is closed; the secondary area's switch and access
  point are delivered (owner attests in a comment).
- **Procedure:**
  1. The live-window connectivity steps.
  2. Agent: write `procedures/A1-offline.md`.
  3. Owner: replace the old switch with the new one on the existing uplink.
     Check: host-session check that it is adopted and each recorded wired
     device has an address on its segment.
     Rollback: put the old switch back.
  4. Owner: mount and connect the access point.
     Check: host-session check that it is adopted and broadcasting.
     Rollback: disconnect it.
  5. Agent: update the runbook and `config/home.yml`; commit.
- **Acceptance:** every check passed.

### Task V6: Validate Wi-Fi coverage in each room (validation, live-change)

- **Intro:** `Mode: live-change`. An attestation-only gate (§7.3).
- **Preconditions:** A1 is closed; the owner comments exactly "Owner
  attests: Wi-Fi works in every room listed in survey/on-site-survey.md".
- **Procedure:** Agent: confirm the comment exists.
- **Acceptance:** the attestation comment exists.

### Task F1: Prove the rebuild fallback (deployment, live-change)

- **Intro:** `Mode: live-change`. The rebuild's precondition (§7.3): a
  fallback to a working network, proven by switching it in.
- **Preconditions:** A1 and V6 are closed; the legacy equipment is still
  in place.
- **Procedure:**
  1. The live-window connectivity steps.
  2. Agent: write `procedures/F1-offline.md`, which is also the rebuild's
     fallback procedure.
  3. Owner: switch in the provider's equipment as a temporary gateway,
     with the hardware address the lease is bound to.
     Check: an internet address is obtained with no provider contact; a
     wired speed test passes.
     Rollback: switch the new router back in.
  4. Owner: switch the new router back in.
     Check: V3's speed test passes again.
     Rollback: none.
- **Acceptance:** both switches passed within 30 minutes each.

### Task W1: Reproducibility rebuild (deployment, live-change)

- **Intro:** `Mode: live-change`. The one exception to one change at a
  time (§7.3): reset every device and rebuild from `runbooks/rebuild.md`
  alone. Allowed artifacts: installer and firmware images, and the
  runbook's own files. No configuration export or controller backup of
  any device.
- **Preconditions:** F1 is closed; a planned date, recorded in a comment
  with a four-hour time limit.
- **Procedure:**
  1. The live-window connectivity steps.
  2. Owner: factory-reset the router, the switches, the access points and
     the controller.
     Check: Owner attests: "all devices reset".
     Rollback: F1's fallback procedure.
  3. Owner: rebuild each device by `runbooks/rebuild.md`, step by step.
     The agent records each gap (a step needed but not written) in
     `evidence/W1/gaps.md`.
     Check: each runbook step's own check.
     Rollback: at the time limit, F1's fallback procedure; the task stays
     open and resumes on another date.
  4. Agent: commit the gaps list.
- **Acceptance:** the rebuild finished within the time limit.

### Task V7: Validate the rebuild (validation, live-change)

- **Intro:** `Mode: live-change`. The rebuild proves the documentation
  complete (§4, §7.3).
- **Preconditions:** W1 is closed.
- **Procedure:**
  1. Agent: rerun V3's procedure and V5's record read (from W1 on).
  2. Agent: `evidence/W1/gaps.md` lists no gap.
- **Acceptance:** V3's acceptance holds again and there were no gaps. A
  gap is a FAILURE: its fix is a runbook update and a new rebuild task.

### Task X1: Decommission and as-built documentation (deployment, live-change)

- **Intro:** `Mode: live-change`. Retire the legacy equipment, finish the
  documentation and remove any read-write agent account.
- **Preconditions:** V7 is closed.
- **Procedure:**
  1. Owner: power off and factory-reset each legacy device.
     Check: Owner attests: "legacy equipment reset".
     Rollback: none.
  2. Owner: delete every account `decisions/<date>_agent-accounts.md`
     records as read-write.
     Check: host-session login with each deleted account is refused.
     Rollback: none.
  3. Agent: update `config/home.yml` to as-built (models, serials,
     firmware, port maps, segments, addressing); commit.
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
with `epic-retrospective`.
