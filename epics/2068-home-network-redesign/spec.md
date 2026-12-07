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
  in which the network is one data source (§7.6).
- Any change to the fleet's code repositories, other than the skill-text
  clarification in §7.4.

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
  verified, and has a rollback path to the previous working state.
- **The television service.** The household keeps a television service
  whose set-top boxes depend on the internet provider's own router for
  guide and on-demand data, so the design must keep that working.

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
| Addresses, topology, inventory, configuration, runbooks, decisions, progress notes | The local repo | Private (workstation only) |

- **The `.github` repo stands in for the work.** No code repo is involved,
  so every task of the rollout is filed in `vergil-project/.github`.
- **Issues cite local files by path.** A task may name the local repo's
  files it reads or updates by their paths. Paths are not sensitive: they
  resolve only on the workstation.
- **No security advisories.** `vrg-security-record` is not used, and no
  advisory tracks any issue of this epic.
- **The local repo's layout grows as the work needs it.** No structure is
  imposed up front.

### 7.2 Commits to the local repo

The agent commits progress, decision changes and documentation updates to
the local repo directly, as ordinary local commits, with no branch
protection, pull request or Vergil tooling involved. A task's procedure
says which local files it updates. A decision changed during the rollout
is recorded in the local repo as a new dated decision record, and the
public plan is corrected only where the change alters a task or a gate.

### 7.3 Task model

- **A deployment task for each phase** of the rollout (on-site survey,
  bench build, internet service upgrade, core cutover, secondary-area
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
- **The plan fixes the exact list.** The phases and gates above are the
  starting shape; the plan gives the final tasks, their preconditions,
  procedures and acceptance, in general terms, citing local files for the
  detail.

### 7.4 Skill-text clarification

The `issue-deploy` and `issue-validate` skills (in
`vergil-project/vergil-claude-plugin`) say that an operational task makes
no commits. That rule keeps code changes in `issue-implement`, where they
get a branch, review and a pull request. It is clarified to say that it
forbids commits through the Vergil tooling to a tracked repository, and
that ad hoc commits to an untracked local repository (progress notes,
documentation and decision records) are allowed where the task's
procedure calls for them. This is one ordinary task, closed by a pull
request in `vergil-claude-plugin`, filed under this epic.

### 7.5 Bookends

- **Documentation task** (`vergil-project/.github#2069`): publishes this
  spec and the plan.
- **Documentation review**, filed in `vergil-project/.github`: checks that
  the local repo describes the network as built (inventory, configuration
  and the rebuild runbook), and that the §7.4 clarification has landed.
  The public site documentation has nothing to change.
- **Retrospective**, filed in `vergil-project/.github`: the terminal task.

### 7.6 Follow-on

The operations and observability work is a known next epic. The plan
includes a task that captures it as a planning issue, carrying the
requirements the local repo already records, so it is ready to plan once
this rollout is stable.

### 7.7 Reset points

Nearly every task of this epic is a human stop: a delivery, a physical
installation or a live check. The plan names its reset points phase by
phase.

## 8. For the review

These are open, not settled. The review rounds of this spec, the plan and
their alignment may change any part of the network design where there is
a justified reason; these items are where review is expected to start:

- The phase order, the gates and the rollback of each live change.
- Where configuration backups that contain secrets are kept. The local
  plan leaves this open, and the local repo is not an acceptable home for
  unprotected secrets.
- Keeping the internet provider's router on the network for the
  television service, and how that fits the single-control-plane
  principle.
- The household impact of the wipe-and-rebuild phase, and the fallback
  while it runs.
- Running the cutover months with no monitoring at all, given that
  observability is the next epic.
- The architecture and the hardware selections themselves.
