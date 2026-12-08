# Home network redesign and rollout — design

- **Epic:** vergil-project/.github#2068
- **Planning issue:** vergil-project/.github#2067 (review history is in its comments)
- **Status:** draft

## 1. Intent

Redesign and roll out the home network that Vergil's workstations and
development fleet run on. The work is planned and driven through the
fleet's epic cycle (`epic-create`, `epic-implement`, `epic-retrospective`),
so that a few months of mostly hands-on work are critically reviewed,
planned, gated and tracked in the same way as the fleet's code work.

The network design already exists in a private, local-only repository on
the workstation (below, **the local repo**). It is this epic's starting
point, not a fixed boundary: the design may change wherever the review of
this spec finds a justified reason.

## 2. Why

The design was first drawn up in January 2026 and given a quick sanity
check in December 2026, just before the hardware was ordered. Neither pass
had the skeptical back-and-forth (spec pushback, plan pushback and
alignment) that has made the fleet's other specs and plans stronger. This
epic applies that process to the design and its execution plan before the
physical work starts, and then tracks the execution itself.

## 3. Current state

- **The local repo.** It is at
  `/Users/pmoore/dev/projects/wphillipmoore/home-network` on the
  workstation, with no remote.
- **The design.** The local repo holds the architecture decisions, the
  hardware selections, an ordering and implementation plan in phases, a
  device inventory, a topology diagram, a draft network segmentation plan
  and the requirements of a later operations and observability plan.
- **The architecture.** One authoritative router and firewall, running an
  open-source firewall distribution on a fanless commodity x86 machine, is
  the only control plane: it alone routes, filters and serves addressing
  and name resolution. Managed switches only switch. Wired access points
  only provide Wi-Fi, under a single vendor controller. The network is
  segmented into purpose-specific segments. Existing in-wall cabling
  serves every location that matters, so no new cable runs are planned.
- **The hardware.** Every new device has been ordered. Delivery dates,
  not calendar dates, pace the work; the router is expected late in
  December 2026.
- **The plan's phases.** Ordering (nearly done), an on-site survey, a
  bench build of the new equipment off the live network, an upgrade of
  the internet service, the core cutover, the secondary-area switch swap,
  a full wipe-and-rebuild from the written documentation to prove it
  reproduces, and decommissioning the legacy equipment.

## 4. Goals, non-goals and anti-goals

### Goals

- A critically reviewed spec and plan for the redesign, published here in
  general terms.
- Every phase of the rollout tracked as an issue, with its gates explicit,
  so progress and blockers are visible and a session can resume at any
  point.
- A network whose configuration is documented well enough to rebuild from
  the documentation alone, proven by doing it.
- The private detail of the network kept off GitHub.

### Non-goals

- The observability and operations platform for the network, the
  workstations and the development fleet. That is a later, separate epic,
  in which the network is one data source (§7.7).
- Any change to the fleet's code repositories, other than the fleet skill
  changes in §7.4.

### Anti-goals

- Publishing addresses, topology, device inventory, credentials or
  configuration of the network in any public artifact.
- Tracking the same work twice, once in issues and again in the local
  repo's checklists, so that the two drift.
- Treating the existing design as settled because it was written down.

## 5. Constraints

- **Public text stays general.** The spec, the plan and every issue
  describe steps, roles and gates ("build the router on the bench"), never
  device models, addresses, layout or configuration. This epic is run as a
  security run for that reason. The level of generality in this spec is
  the level for every public artifact of the epic.
- **The local repo is the private store, and stays local.** It has no
  remote and is never pushed. Its only backup is the workstation's Time
  Machine backup, which is accepted as sufficient.
- **The work is mostly physical.** A person installs and configures the
  equipment. The agent guides each step, records progress and keeps the
  documentation current.
- **The household stays online.** Each change is made one at a time, is
  verified, and has a rollback path to the previous working state. Each
  task that changes the live network has a time limit on its window: at
  the limit the change stops and is backed out. Every
  operational rollback and recovery path brings the internet link back
  within a recovery target the plan sets, without contacting the provider (for
  example by reusing the hardware address the provider's lease is bound
  to), and is tested that way. The reproducibility rebuild is the one
  deliberate exception (§7.3). A change made on the provider's side (the
  internet service upgrade) is outside this rule, since only the provider
  can undo it: it is scheduled at a low-impact time, and the on-site
  equipment is left unchanged so it is not part of the problem. This rule
  covers recovery paths only: a
  design alternative (§7.5) is a different design, chosen by the owner.
- **The television service keeps full function.** The household keeps a
  television service whose set-top boxes take live channels from the
  provider's coax and depend on the provider's own router for their data
  path: guide, on demand, DVR features and commands. Every change keeps
  all of that working on every set (§7.5).
- **Secrets.** Configuration exports that contain credentials are kept on
  the workstation, whose Time Machine backup is a local drive the owner
  controls. That storage is accepted for secrets, and is the owner's
  responsibility, not this epic's.
- **The agent's access is least privilege where that is simple.** The
  router and the controller each have a dedicated account for the
  agent's checks. Where the device offers a simple read-only role that
  covers those checks, the account has it; where it does not, the account
  is read-write and is removed at the end of the epic, with its removal
  checked. Which applies to each device is decided during the bench build
  and recorded in a decision record in the local repo; the public plan
  states only this rule. The credentials are kept outside the local repo and the
  projects tree, and reach the agent's session only as the plan
  specifies.

## 6. Approaches

Three ways of modelling the hands-on work as issues were considered. An
ordinary task is closed by a pull request, and this work produces none, so
every approach uses the fleet's operational task kinds: **deployment**
(do something hands-on) and **validation** (check something live). Neither
needs a branch or a pull request.

1. **One deployment task per phase.** About seven tasks, each with its
   checks in its acceptance. Simplest, but a failed check is buried inside
   a task that also holds the work.
2. **A deployment task per phase and a validation task at each real
   gate.** About eleven tasks. A failed gate is an open task of its own,
   and the next phase is blocked by the validation, not by the work.
3. **One task per checklist item.** Thirty or more tasks mirroring the
   local plan's checkboxes, which tracks the same work twice (an
   anti-goal).

**Chosen: approach 2.** It makes every gate visible without duplicating
the local repo's step-by-step detail.

A second choice was where the private detail lives. Private draft security
advisories, through `vrg-security-record`, were considered and rejected
as more machinery than the work needs: the local repo already holds the
detail, is backed up, and can be cited by path from the issues.

## 7. Design

### 7.1 Where things live

| Material | Home | Visibility |
| --- | --- | --- |
| Spec, plan, retrospective | `epics/2068-home-network-redesign/` in `vergil-project/.github` | Public |
| Every task issue | `vergil-project/.github`, under this epic | Public |
| Addresses, topology, inventory, configuration, runbooks, procedures, decisions, evidence, working notes | The local repo | Private (workstation only) |

- **The `.github` repo stands in for the work.** No code repo is involved,
  so every task of the rollout is filed in `vergil-project/.github`.
- **The issues are the only progress record.** Once the plan's tasks are
  filed, the local plan's per-phase checklists become step-by-step
  procedure with no status. Progress is tracked only in the issues; the
  local repo holds procedures, evidence and decisions.
- **Issues cite local files by path.** A task may name the local repo's
  files it reads or updates by their paths. Paths are not sensitive: they
  resolve only on the workstation.
- **No security advisories.** `vrg-security-record` is not used, and no
  advisory tracks any issue of this epic.
- **The local repo's layout grows as the work needs it.** No structure is
  imposed up front.

### 7.2 Commits to the local repo

Working notes, decision changes, raw evidence and documentation updates are
committed to the local repo as ordinary local commits, with no branch,
pull request or review. A task's procedure says which local files it
writes. A decision changed during the rollout is recorded in the local
repo as a new dated decision record, and the public plan is corrected only
where the change alters a task or a gate.

- **The committing route.** The agent commits with raw `git`, run in the
  local repo, by the mechanism epic
  [vergil-project/.github#1996](https://github.com/vergil-project/.github/issues/1996)
  delivers for running raw `git` in a directory outside every
  Vergil-managed tree: its hook guard task, which decides raw `git`'s
  scope from the command's target. The first task that commits to the
  local repo is blocked by that task and by the §7.4 commit-scope task.
  Its preconditions are that a `vergil-tooling` release containing the
  hook guard task and a `vergil-claude-plugin` release containing the
  §7.4 task are both installed, each checked with
  `vrg-release-record check` on its task, and that the session has loaded
  the plugin release, checked with `vrg-plugin-loaded --task`. A merge
  alone changes neither the agent's guard nor its skills, and the two
  repositories release on their own cadences. If epic 1996 changes that
  mechanism, this epic follows it.
- **Until then.** The agent writes files in the local repo but makes no
  commit. Each task's result lists the files it wrote, and the owner
  commits them from a session outside the agent sandbox.

### 7.3 Task model

- **A deployment task for each phase** of the rollout (on-site survey,
  bench build, internet service upgrade, television live test (§7.5),
  core cutover, secondary-area
  switch swap, reproducibility rebuild, decommission and as-built
  documentation). The remaining ordering-phase items fold into the survey
  task.
- **A validation task at each real gate.** At least: the bench build
  passing its burn-in and configuration checks; the core cutover's
  verification; a stability period after the cutover before the next
  swap; and the rebuild proving the documentation complete.
- **Delivery gates are preconditions.** A task that waits on a delivery
  names it in its preconditions. `Blocked-by:` lines chain the tasks in
  phase order, with each phase after a gate blocked by that gate's
  validation task.
- **Each task carries its rollback.** A deployment task that changes the
  live network states its rollback path in its procedure.
- **Live work runs in the live-change mode.** Every deployment or
  validation task that changes the live network, or needs the owner to
  act during it, runs in the operational live-change mode that §7.4 adds
  to the fleet's skills. Inside its procedure, each physical action
  (installing a device, re-patching a jack, mounting an access point,
  moving the workstation's wired connection) is an ordered step the owner
  does and attests, followed by its check and its own rollback, so a live
  change is still made and verified one action at a time. The task runs
  with the owner present, never as an unattended dispatch. The first task
  that runs in the mode is blocked by the §7.4 live-change task, and its
  preconditions are that a `vergil-claude-plugin` release containing it is
  installed, checked with `vrg-release-record check`, and loaded, checked
  with `vrg-plugin-loaded --task`.
- **Preconditions are what must be true before a task starts,** such as
  a delivery. The one exception is the attestation-only gates below. A
  task's checks are the ones the agent can run from the workstation:
  reaching a device, its adoption status, a speed test, an isolation
  probe, a log query.
- **The agent stays online through every live window.** During each task
  that changes the live network, the workstation reaches the internet over
  a separate uplink (a phone hotspot over Wi-Fi), so the agent's session
  keeps its model and GitHub access and guides each step and rollback
  live. The workstation's wired connection joins the network under test
  and never carries the primary (unscoped) default route; the procedure
  checks that before its first step.
- **The wired connection is the vantage point.** A check that must run
  from a given segment runs with the workstation's wired connection moved
  into that segment. A check that still cannot run from inside the agent's
  VM (for example one that needs the local link itself) runs from a host
  session, and the plan names each one.
- **Segment isolation is checked from each segment.** The isolation gate
  runs its probes from inside every less-trusted segment, toward the
  trusted and management segments, and in the reverse direction too. It
  cannot pass on checks from the workstation's usual segment alone. Each
  probe's expected result, blocked or allowed, comes from the segmentation
  decision record in the local repo, and every path into the management
  segment from a less-trusted segment is expected to be blocked.
- **An offline procedure is the backstop.** Each task that changes the
  live network also has an offline procedure in the local repo, which the
  owner can run step by step, its rollback included, without the agent if
  the uplink fails. The agent's checks then run once it is back.
- **Gates that rest on attestation alone are named.** Where no check the
  agent can run exists, the gate passes on the owner's attestation, and
  the plan names each such gate. At least: full television function on
  every set (§7.5), and Wi-Fi coverage in each room. Each is a validation
  task whose acceptance is a human-attested precondition in a set form
  (for example "Owner attests: every set shows live channels, guide, on
  demand and DVR"). This is the one exception to the precondition rule
  above.
- **Evidence is published in general terms.** Each task's acceptance
  names its evidence in general terms ("isolation check passed: 12 of 12
  probes blocked"). Raw output (addresses, segment layout, device
  identities) is written only to the local repo and cited by path in the
  result comment.
- **A failed gate produces hands-on work, not a code fix.** The
  live-change mode (§7.4) handles a failure: the task is not retried
  without the owner's ruling, and its fix is a new operational task, never
  a task closed by a pull request and never the failed task reopened.
  Every fix task the epic files, whether by hand or by the lifecycle, is
  titled and written in the same general terms as the evidence. Raw
  failure detail is written to the local repo and cited by path.
- **Stability is measured, not judged.** The stability gate after the
  cutover is met from what the router and the controller already record
  over the period: their uptime, the WAN event log and the reboot history.
  If those records cannot cover the period, the plan adds the router's own
  logging as a task before the cutover.
- **The rebuild uses only the written documentation.** The
  reproducibility rebuild restores no full configuration export. Any saved
  artifact it may use (for example a documented controller backup) is
  named in the plan, so the gate proves what §4 says it proves.
- **The rebuild is the one exception to one change at a time.** It resets
  every device together. Its preconditions are a tested fallback path to
  a working network (the provider's equipment as a temporary gateway, the
  legacy equipment kept until the rebuild passes), proven by switching it
  in and getting an internet address without the provider's help, and a
  planned date. It
  has a time limit, after which the fallback is switched in and the
  rebuild resumes on another date.
- **The plan fixes the exact list.** The phases and gates above are the
  starting shape; the plan gives the final tasks, their preconditions,
  procedures and acceptance, in general terms, citing local files for the
  detail.

### 7.4 Fleet skill changes

Two changes to the operational skills in
`vergil-project/vergil-claude-plugin` (`issue-deploy`, `issue-validate`
and the shared operational task lifecycle reference), the planning and
dispatch support the second needs in the same plugin (`epic-create`'s
operational task reference, `epic-implement` and `issue-implement`'s
side-paths reference), and the tooling support the second needs in
`vergil-project/vergil-tooling`. The skill changes are ordinary tasks of
this epic, three tasks shipped as one batch pull request in
`vergil-claude-plugin`. The tooling change is a standalone task in
`vergil-tooling`, released before this epic's tasks are filed, since their
bodies use it. All are general: operational tasks cover any operational change
to an environment, and the fleet will run more hands-on work of this kind,
such as setting up new workstations and rebooting servers, so none is
written for this epic alone.

- **Commit scope.** The skills say that an operational task makes no
  commits. That rule keeps code changes in `issue-implement`, where they
  get a branch, review and a pull request. It is clarified to say that it
  forbids commits through the Vergil tooling to a tracked repository, and
  that ad hoc commits (working notes, documentation, decision records and
  raw evidence) are allowed only to a local repository with no
  `vergil.toml` in its ancestry and no remote, named in the task's
  procedure, by the route §7.2 names. The clarification is made wherever
  the rule is stated.
- **A live-change mode.** Today's operational skills assume work that is
  safe to re-run and whose failures are fixed in code: they run the agent's
  steps before the human-run steps, define a human-run step as a command,
  retry a failed deploy, and file a failure's fix as an implementation
  task. A task that changes a live environment through the owner's hands
  needs a mode of its own, which a task opts into and which
  `issue-deploy` and `issue-validate` both support:
  - its procedure is a list of ordered steps, each either an agent step or
    an owner action that may have no command, and each owner action is
    followed by its check and its own rollback;
  - it runs with the owner present, step by step, and is never completed
    by an unattended dispatch;
  - a failed task is not retried without the owner's ruling;
  - its fix is a new operational task, written in the same general terms
    as the evidence, never an implementation task and never the failed
    task reopened.
- **Planning and dispatching live-change tasks.** `epic-create`'s
  operational task reference says when a plan marks a task live-change and
  how its body is written; `epic-implement` never dispatches a marked task
  to an unattended runner, and lists it as a stop for the owner instead;
  and `issue-implement`'s side-paths reference lists the mode's marker,
  step form and sections among the operational task body's parts.
- **Backout and time limit as task sections.** A live-change task's
  whole-task backout and its time limit are proper sections of an
  operational task's body, which `vrg-issue-create` accepts and checks like
  its other sections, so the live-change mode has a defined body shape
  rather than a convention inside the procedure.

### 7.5 The television service

- **The design: the provider's router behind the new router.** The
  provider's router sits on its own segment behind the new router, with
  its own Wi-Fi and addressing for the home network turned off, serving
  only the set-top boxes' data path. The new router stays the only way in
  and out, so it measures how much of the internet link the television
  system's data uses. Live channels arrive on the coax and never cross
  any router.
- **Two forms of it, and the survey chooses.** In one, the provider's
  router still addresses the set-top boxes and routes for them, so the
  new router sees the television system as one device. In the other, it
  only bridges the coax to the wired network, and the new router
  addresses each box on the television segment itself. They differ in
  the segment's addressing, its firewall rules, how much of the
  television traffic is visible and what the live test checks. The
  on-site survey chooses between them, and the choice is part of the
  decision record below.
- **A live test decides it.** The live test is its own task, between the
  on-site survey and the cutover. On a chosen date, the bench-built
  router is put in front of the provider's router for one evening, and
  then backed out to the previous working state. Its acceptance is full
  function on every set: live channels, guide, on demand and DVR. The
  guide's ordinary instability under the current setup is recorded before
  the test, so the test can tell it apart from a failure the new setup
  causes.
- **The design alternatives, in order.** If the design cannot be made to
  work, the owner chooses one of these, and the decision record names
  each §5 constraint the choice relaxes:
  1. the provider's router as a peer of the new router, both fed from the
     provider's terminal, which needs the provider to hand out a second
     address and gives no visibility into the television traffic;
  2. a standalone coax network adapter in place of the provider's router,
     which reports say can cost remote DVR, box updates and activation;
  3. changing provider, which research shows likely forces the
     provider's own gateway in front of, or beside, the new router.
- **The decision is recorded.** The on-site survey and the live test feed
  a dated decision record in the local repo, and the cutover task is
  blocked on it. The research behind the alternatives, the provider
  comparison included, is kept in the local repo.

### 7.6 Bookends

- **Documentation task** (`vergil-project/.github#2069`): publishes this
  spec and the plan.
- **Documentation review**, filed in `vergil-project/.github`: checks that
  the local repo describes the network as built (inventory, configuration
  and the rebuild runbook), and that both §7.4 changes have landed. The
  live-change mode is a new way of running operational tasks, so the
  review spawns a doc task in `vergil-claude-plugin` wherever that
  repository's documentation of operational tasks does not yet describe
  it.
- **Retrospective**, filed in `vergil-project/.github`: the terminal task.

### 7.7 Follow-on

The operations and observability work is a known next epic. It is not a
task of this epic: the owner captures it with `intake-capture` whenever
they choose, carrying the requirements the local repo already records,
and the retrospective records it. Its design can start once the router
runs on the bench, as those requirements say; this epic does not wait for
it.

### 7.8 Reset points

Nearly every task of this epic is a human stop: a delivery, a physical
installation or a live check. The plan names its reset points phase by
phase.

## 8. Open questions

Any part of the network design may still change where there is a
justified reason. These are open:

- The phase order, the gates and the rollback of each live change.
- The architecture and the hardware selections themselves.
