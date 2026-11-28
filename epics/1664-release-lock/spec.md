# release-lock: a release lock for `develop` — design

- **Epic:** vergil-project/.github#1664
- **Planning issue:** vergil-project/.github#1662 (review history is in its
  comments)
- **Status:** approved

## 1. Intent

Until epic vergil-project/.github#1384, only the human submitted and merged
PRs, and the human stopped merging while running a release. The human was,
in effect, the exclusive lock on `develop` for the length of a release. Now
agents submit and merge their own PRs into `develop` whenever their gates
pass, so `develop` moves while a release runs.

The problem is no longer hypothetical. During the 2.1.348 release of
vergil-tooling, the release's worktree was removed mid-run, after CD
succeeded, while another agent session was active in the same clone
(vergil-project/vergil-tooling#5187). Until a lock exists, the human must
wait by hand for agents' in-flight PRs to settle before every release.

This epic gives a release a quiescent `develop` without slowing the agents
more than it must: a PR already open when a release takes the lock keeps
running its CI, and only its **merge** into `develop` is held back while the
release runs. A new submit or push during a release fails fast by default,
and waits only when asked (§5.5).

> **Superseded (F17, 2026-11-28).** The original intent read: "agents keep
> submitting PRs and running CI at full speed throughout a release, and only
> the **merge** into `develop` is held back while a release runs." A push
> during a release wastes a CI run and, landing between the tag and the
> back-merge, fails `version-bump`. The reversal is recorded in the plan's
> evolution log, under "2026-11-27 to 2026-11-28".

## 2. Goals, non-goals and anti-goals

### 2.1 Goals

- One PR path: every PR the tooling opens into `develop` goes through one
  submit path, which always arms auto-merge. Submitting a PR asserts it is
  ready for `develop`; from there its merge is automatic, and no tool merges
  a PR into `develop` itself, except the path's own merge of a PR GitHub
  will not arm because it can already merge (§5.4).
- No PR merges into `develop` between a release's cut and its end, other
  than the lock holder's own back-merge and dependency-update PRs.
- A PR open when a release takes the lock keeps its CI running, and only
  its merge is held. While the lock is held, a new `vrg-submit-pr` (or
  `--push`) fails fast by default and waits only when asked (§5.5).
  *Superseded (F17, 2026-11-28):* the goal read "Agents never wait on a
  release except at the merge; CI runs on their PRs throughout." See the
  plan's evolution log, "2026-11-27 to 2026-11-28".
- Everything merged before a release starts is in that release.
- A crashed or broken release never leaves a lock held forever, and never
  strands PRs with auto-merge off.
- Nothing is overridden silently: every lock break is recorded.
- Cleanup never removes a running release's worktree.
- Recovery is mechanized in the tooling wherever a deterministic algorithm
  exists; skill prose is the fallback only where it cannot be mechanized.

### 2.2 Non-goals

- Coordinating releases across parallel epics (release blocks, PR sets): the
  follow-on planning issue vergil-project/.github#1663.
- A watcher that starts releases automatically once nothing blocks one. It
  is a long way off; this design only keeps the lock's state machine-readable
  so such a watcher can be added later.
- GitHub rulesets, branch protection changes or merge queues. The lock is
  enforced by the tooling.
- Letting `develop` move during a release. The existing code that pins a
  release to a commit (§3.4) is judged unlikely ever to be reliable on its
  own; the lock replaces that intent.
- Cross-repo scope: the lock is per repo.
- Making the agent gates or the provenance check a required CI check. The
  security architecture as a whole is to be re-evaluated with the planned
  move off public GitHub to a self-hosted forge; until then the daily audit
  is the check after submit.
- Agent-run releases. They are a later milestone; when they come,
  `--supersede` and `vrg-release-lock break` stay human-only administrative
  operations.

### 2.3 Anti-goals

- A skill carrying logic the tooling could carry deterministically.
- A lock that can strand PRs unarmed after a crash.
- A lock that silently disappears or is silently overridden.
- Agents blocking without saying what they are waiting on.

## 3. Current state

What the code does today, in vergil-tooling (`src/vergil_tooling/`):

### 3.1 `vrg-release`

- Human only, fail-closed against every agent identity and agent signal
  (`bin/vrg_release.py`).
- Stages in order (`lib/release/orchestrator.py`): audit, preflight,
  prepare, merge-release, confirm-main, back-merge-bump, teardown-worktree,
  confirm-develop, promote, cd-publish, package-index, finalize,
  update-deps, install, release-records, close-tracking, publish-status.
- Preflight creates `.worktrees/release-X.Y.Z` on `release/X.Y.Z` off
  `develop` and changes into it. Resume adopts the worktree.
- One release at a time is guarded by the open, GitHub-locked tracking issue
  (`_check_no_open_release`). The check is not atomic.
- The tracking issue's body carries the release state block
  (`lib/release/state.py`), a JSON document read and written only by
  `vrg-release`.

### 3.2 How PRs reach `develop` today

The tooling gets a PR merged in several different ways:

| Path | How it merges | Run by |
|---|---|---|
| `vrg-submit-pr` | `auto_merge.enable_auto_merge` through GraphQL `enablePullRequestAutoMerge`; a PR that can already merge is merged directly | agents and the human |
| `mechanized_pr` (used by `vrg-github-repo-config` and `vrg-upstream-refresh`) | `enable_auto_merge` with squash, then `pr_merge.wait_until_merged` | automation |
| `vrg-update-deps` | `update_deps/pr.merge_pr`, which merges directly with `pr_merge.wait_and_merge`; no auto-merge | the human, at any time |
| the release's `update-deps` stage | the same `run_update` and `merge_pr` as `vrg-update-deps` | `vrg-release` only |
| the release's back-merge (`lib/release/bump.py`) | `release/merge.wait_and_merge`, a direct merge | `vrg-release` only |
| the release PR into `main` | `wait_and_merge` with `--admin`, pinned to the head | `vrg-release` only |

- `vrg-submit-pr` then runs one `vrg-finalize-pr`, which watches the PRs.
- `wait_and_merge` predates general auto-merge: the tool waits for green
  checks and merges the PR itself.

### 3.3 `vrg-finalize-pr`

- Its watch re-runs the provenance check and the agent gates on each new
  head of an open PR, and turns auto-merge off on a failure
  (`lib/finalize_watch.py`). These re-checks date from when the client
  merged the PR; GitHub now merges it, and the watch is not guaranteed to run
  at all, so they cannot be what decides a merge.
- A watch that finds a PR's auto-merge off, at the start or mid-watch, ends
  it at once as `failed: auto-merge off`, an exception handed to the human.
- After the watch, its cleanup stage removes every `.worktrees/` worktree
  whose PR is merged or closed, whose head matches the branch tip and which
  is clean. It does not check what the worktree is for, whether a process is
  using it, or whether a release is running.
- Only `develop`, `main`, `release` and `gh-pages` are protected; `release/*`
  is not. Once the release PR has merged, a release worktree meets every
  condition for removal. This is the likely cause of #5187.
- `vrg-release` holds the per-clone checkout lock only during its preflight
  sync and its update-deps stage, so the checkout lock does not protect it.

### 3.4 The commit pin

- Preflight records `cut`, the head of the new release worktree, and the
  release reports its contents pinned to it. Nothing stops `develop` from
  moving after the cut, and the back-merge lands on whatever `develop` has
  become.

### 3.5 Refs and locks

- The report-ready relay records live at `refs/vergil/pr-workflow/<branch>`,
  written by a force push of a one-file commit and read with a
  trusted-author check (`lib/pr_workflow/github_transport.py`).
- Nothing creates or compare-and-swaps a `refs/vergil/*` ref atomically
  today. A push with `--force-with-lease=<ref>:` (an empty expected value)
  is a true create-only push, and a lease naming the current value is a
  compare-and-swap.
- The agent identity cannot read repository variables, which rules out a
  repo variable as the lock's home.

## 4. Approaches

Four approaches were considered.

1. **Refuse while PRs are in flight.** The release exits while any PR into
   `develop` is armed. Simplest, but the human is back to waiting by hand
   for a quiet moment, which agents running continuously may never give.
   Rejected.
2. **Lock, then wait for armed PRs to drain.** The release takes the lock so
   no new PR is armed, then waits for the armed ones to merge. Rejected:
   GitHub's auto-merge stays armed after its CI fails, so a fix pushed to an
   armed PR during the release merges after the drain, and a failed armed PR
   that nobody fixes never drains.
3. **Merge at green, never arm.** The tooling never turns on auto-merge; it
   waits for green CI, checks the lock and merges. The lock check sits
   exactly at the merge, but a PR whose agent session dies never merges.
   Rejected.
4. **Lock, disarm the in-flight PRs, re-arm at the end.** The release takes
   the lock and turns off auto-merge on every PR into `develop`, so in-flight
   PRs stop at their CI gates; at the end it re-arms them. Every merged PR is
   in the release, nothing merges during it, and GitHub's auto-merge keeps
   its resilience to a dead session the rest of the time. Chosen (the
   human's design). It needs no record of which PRs were disarmed, because
   of the invariant in §5.1.

## 5. Design

The epic is built in two phases, after one standalone fix:

0. **Cleanup safety first** (§5.8), for the incident in #5187: protect every
   `release/*` worktree while an open release tracking issue exists, and log
   every removal. It needs neither phase, and phase 2 adds the lock to its
  key, which stays (§5.8).
1. **Rationalize the PR path** (§5.4): every tool that gets a PR into
   `develop` converges on the one PR path, which is made stable before
   anything is built on it. `vrg-finalize-pr` is reduced to its primary job:
   it watches and reports each PR's outcome, syncs the local `develop` and
   cleans up. It never turns auto-merge off, and its provenance and gate
   re-checks move into the one PR path, which judges every head the tooling
   pushes before it is pushed (§5.4). Those two are the only things the
   reduction removes: every other stage it runs today (closing referenced
   issues, the CD check and the security-advisory sync among them) stays.
2. **The release lock** (the rest of this section), built on that path.

The phases stay in one epic. Phase 1 has its own exit criteria, stated in
the plan, and every phase 2 task is blocked by the phase 1 tasks that meet
them.

### 5.1 The invariant

**An open, non-draft PR into `develop` that the one PR path accepts (a
same-repo PR whose branch has a trusted author, below) always has
auto-merge on, except while a release lock holds it.**

Once the PR workflow declares a PR ready, the PR's CI gates are the only
thing that decides whether it merges. Quiescing `develop` for a release is
the only reason auto-merge is ever off: only the release lock's disarm sweep
turns it off, and no other code does.

The tooling's own judgment of a PR (the provenance check and the agent
gates) runs in the one PR path, at the PR's current head, every time it
arms, a re-arm sweep's included; a PR it refuses stays unarmed and is
reported. The path arms only a same-repo PR whose branch has a trusted
author (the watch's existing `confirmed_head` rule) and which passes the
provenance check. Any other PR into `develop` is reported and never armed,
by any path.

The agent gates apply only to an **agent-involved** PR, by the rule the
watch and the audit already use (`finalize_watch.agent_involvement`); a
back-merge, dependency-update, mechanized or human PR that no agent took
part in is armed on the provenance check alone. Turning auto-merge on or
off is not involvement: the actor of an `auto_merge_enabled` or
`auto_merge_disabled` event is not counted, so a re-arm by the user agent
does not make a PR agent-involved. Nor is the path's own direct merge of a
PR at clean status (§5.4), the same decision as an arm: the actor of its
`merged` event and of the `closed` event GitHub records with it is not
counted either. The audit (§5.9) computes involvement the same way.

Because the path mechanizes every arm, who calls it does not matter: any
trusted identity with write access (the human, the user agent or the
automation App) may turn auto-merge on through the path for any PR the path
accepts, whoever authored it. The provenance check is relaxed for exactly
that case, on a same-repo PR whose branch has a trusted author: an
auto-merge enable through the one PR path, and the path's own direct merge
of a PR that can already merge (clean status, §5.4), with the `closed`
event GitHub records with that merge. The direct merge is the same
decision as an arm, carried out at once. The check stops treating either,
by the user agent on a PR it did not author, as a violation. Everything else it checks
stays as it is: an enable on a fork or outsider PR, and every other
forbidden action, remain violations. The audit's provenance and actor
checks (§5.9) apply the same rule.

An enable made outside the path cannot be told apart from one made through
it after the fact: GitHub records who turned auto-merge on, not which code
did. So for the user agent the control is prevention, not detection:
`vrg-gh` denies `gh api` and a raw `gh pr merge` to the user identity, and
the agent reaches auto-merge only through the path. It also refuses the
agent a `gh pr update-branch` on a PR into `develop`: every new head of
such a PR is made through the path (§5.4), never server-side on an agent's
request. For the human and the
automation App, an enable outside the path is accepted residual risk
(§5.10). Once a PR is armed, the merge is GitHub's. A check that must stop a merge after the PR is armed is a
required CI check in the ruleset, or it is not a merge gate at all: the
client cannot gate a merge it does not make. The daily agent audit is the
backstop after the merge. In the normal workflow every PR is
opened either by `vrg-submit-pr` (agents) or by the mechanized automation
in the tooling; a PR opened by a human by hand is an out-of-band
break-glass exception. A PR opened with auto-merge off and left that way is
not a valid state.

Because of the invariant, every re-arm sweep offers **every** open,
non-draft PR into `develop` with auto-merge off to the one PR path, with no
record of which PRs a release disarmed; the path arms those it accepts and
reports the rest. Drafts cannot be auto-merged and are not used in this
workflow: sweeps skip them, and the audit (§5.9) flags them as invalid.

### 5.2 The lock ref

- One ref per repo, `refs/vergil/release-lock`, on the repo's origin. All
  lock metadata lives in refs, never in issues or repo variables.
- It points at a one-file commit, built the way the relay records are, whose
  file is a JSON document carrying at least: the holder (the identity and
  host running the release), the version, the release worktree's path
  (empty until preflight creates it), the tracking issue ref (empty
  until `prepare` creates the issue; `prepare` writes it into the lock
  immediately after creating the issue, before anything else), the current
  stage, the health (`running`, or `broken` with the stage it broke at;
  a release ends by deleting the lock, so there is no "done" value), the
  start time and a heartbeat time.
- **Taking it** is a create-only push (`--force-with-lease=<ref>:`). A failed
  push means another holder has it: read it.
- **Updating it** (stage, health, heartbeat) is a compare-and-swap push
  against the value the holder last wrote, so a holder whose lock was broken
  or reclaimed finds out at its next update and stops (§5.6).
- **Reading it** takes the lock as written, with no trusted-author check
  (§5.10). A lock that cannot be read or parsed is treated as held and
  reported, never as absent.
- The release writes the health as it goes: `running` while stages run,
  `broken` with the stage at the first recorded failure (a deferred
  failure included, when it is recorded, not when the pipeline stops),
  `running` again on `--resume`, and refreshes the heartbeat every few
  minutes while it runs.
- The heartbeat is written independently of stage progress (a background
  writer), so it stays fresh through every blocking wait, an unbounded one
  such as package-index following included. All of the holder's writes to
  the lock (stage, health, tracking issue, heartbeat) go through one owner
  that serialises them; a compare-and-swap that fails against the holder's
  own last write is retried, never treated as a break or a reclaim.
- **The lock history** is a second ref, `refs/vergil/release-lock-history`:
  one commit per break, reclaim or supersede takeover, each carrying the old
  lock's contents,
  who acted, when and the reason. A reclaim is recorded as soon as its
  delete wins, before its re-arm sweep, and a second commit after the sweep
  lists the PRs it armed, as a record only; when the sweep fails, that
  commit lists the PRs armed before the failure and names it. It is
  appended by compare-and-swap, and
  is the record of every override whether or not the old lock named a
  tracking issue.

### 5.3 Releasing

`vrg-release` gains two steps around its existing stages:

1. **Pre-check, lock and quiesce** (before the cut):
   1. Sync the local `develop` to `origin/develop` under the checkout lock,
      as preflight does today, and run the preflight gates that judge it as
      pre-checks: the pending-deps gate (which judges the open
      dependency-update PRs) and the develop CD gate (which judges the head,
      and may wait on an in-progress CD run). A refusal here exits with nothing
      locked and nothing disarmed. Record the head the gates judged.
   2. Take the lock. If a lock is held and is not stale (§5.6), refuse,
      naming the holder. The lock takes over the atomic mutual exclusion
      that the non-atomic one-release-at-a-time check
      (`_check_no_open_release`) could not give; that check stays, with its
      supersede exemption, as the second guard for a release that has
      passed `unlock` but whose tracking issue is still open. If the lock
      is stale, reclaim it (§5.6).
   3. Wait for every arming ref (§5.4) to clear, deleting any that has
      expired.
   4. Turn off auto-merge on every open PR into `develop`. From here on
      `develop` cannot move.
   5. Sync `develop` again. Always run the pending-deps gate again: it
      judges the set of open dependency-update PRs, not the head, and that
      set can change between the pre-check and the disarm; after the
      disarm it can no longer change. If the head is the one the gates
      judged, cut the release from it with no other gate run again. If it
      moved (a PR merged between the gates and the disarm), run the
      head-judging gates again against the new head, which can no longer
      move, and cut from it if they pass. Either way the gates have judged exactly what is cut.
      Everything merged before the disarm is in the release; everything
      still in flight stays at its CI gates, CI still running.

   Every exit after the lock is taken and before the tracking issue exists,
   a refusal or a failure, runs the full unlock path: delete the lock
   (compare-and-swap against the value this run wrote), then, if the disarm
   has started, the re-arm sweep. A PR is never left disarmed with no lock
   held.
2. **Unlock**, as two tracked stages placed after `release-records` and
   before `close-tracking`, so the release's tracking issue stays open until
   both have succeeded:
   1. `unlock`: delete the lock ref (compare-and-swap against its last
      value).
   2. `rearm`: run the re-arm sweep: turn on auto-merge, through the arming
      path (§5.4), on every open, non-draft PR into `develop` with it off.
      It is idempotent: a re-run offers only the PRs still unarmed.

   Both stages join the stages that any earlier failure holds back
   (`_NEEDS_ALL` in `lib/release/handoff.py`, beside `release-records` and
   `close-tracking`). A failure in any stage, a deferred one included, so
   leaves the lock held until `--resume` finishes the release.

   The stages from `unlock` on do not depend on the lock. A release that
   breaks at `rearm`, or later, stays visible through its open tracking
   issue, and `--resume` finishes it without looking for a lock. No new
   release can take the lock in the meantime: preflight refuses while a
   release tracking issue is open.

The lock is held for the whole release up to `unlock`, deliberately. A release that breaks
at any stage, a stage after publication included, leaves `develop` frozen
until it is finished with `--resume` (or the human breaks the lock). A
broken release is a stop-the-line event: the workflow stops, the release is
fixed and finished, and the failure is analysed so the tooling can be made
to avoid it or recover from it. Unlocking earlier would let `develop` move
under stages that still work against it, and is not done until those
failure modes are well understood.

The release's own back-merge and dependency-update PRs into `develop` are
the only PRs that merge while the lock is held: they are the holder's, and
the release arms them through the one PR path with the holder's pass
(§5.4). On `--resume` at a stage before `unlock`, the release adopts the
lock it holds rather than taking a new one; a resume at `unlock` or later
takes and adopts no lock. It is the holder when the lock names its identity and its
tracking issue; the host is recorded for information only, so a resume on
another machine adopts the lock too. A resume refuses to adopt a lock that
is `running` with a fresh heartbeat (younger than the staleness
threshold), naming its host and heartbeat age: the first run may still be
alive, and two live runs of one release must never both go on. The human
waits for the heartbeat to go stale or breaks the lock (§5.6).

A `--resume` at a stage before `unlock` that finds no lock (it was broken
or reclaimed) re-takes it by a create-only push and records the re-take in
the lock history (§5.2). The break or reclaim that removed the lock ended
with a re-arm sweep, so the re-take then runs the quiesce of steps 1.3 and
1.4 above (wait for every arming ref to clear, then disarm every open PR
into `develop`) before its stage runs. Every path that takes a lock, other
than supersede's compare-and-swap takeover, runs that quiesce. If the
resume is at a stage before `merge-release`, it runs the stray-merge check
(§5.4) only after the disarm: if `develop` has moved past `cut`, it
abandons the release as that check does, ending with the full unlock path,
and tells the human to run a fresh release. A resume that finds the lock
held by another release refuses, naming it.

On `--supersede X.Y.Z`, the new release takes over the superseded release's
lock instead of taking a new one: a compare-and-swap against the lock's
current value, so `develop` stays locked throughout and no re-arm sweep
runs in between. The takeover clears the lock's tracking issue ref, and the
new release writes its own tracking issue into the lock before the
superseded release's tracking issue is closed, so the lock never names a
closed issue while the new release runs. The takeover is recorded in the
lock history (§5.2) and on both tracking issues. It goes ahead only when the superseded release's lock
shows health `broken` or a heartbeat older than the staleness threshold; a
release that is `running` with a fresh heartbeat is refused, naming it. If
the superseded release holds no lock (it was broken or reclaimed), the new
release takes a fresh lock by a create-only push instead, and runs the
quiesce of §5.3 before its cut.

The lock and the quiesce run before `_release_contents` records `cut`, so
the commit pin of §3.4 becomes harmless: `develop` cannot move between the
cut and the end of the release.

### 5.4 The one PR path and its arming gate

**One path.** Every PR into `develop` that the tooling opens or arms goes
through one submit path: a shared library function, with `vrg-submit-pr` as
its command line. That covers agents' PRs, a fix pushed by pr-watch,
`vrg-finalize-pr`, `vrg-pr-await` (whose contract changes: today it never
turns auto-merge on or off, and it gains the watch's own re-arm through the
path, §5.5), the mechanized automation (`vrg-github-repo-config`,
`vrg-upstream-refresh`), `vrg-update-deps` run on its own, the release's
`update-deps` stage, the release's back-merge, and the re-arm sweeps.
`mechanized_pr` and the update-deps merge converge on it rather than
keeping paths of their own.

- The path always arms auto-merge, and nothing else merges a PR into
  `develop`: no code outside it calls `enablePullRequestAutoMerge`,
  `gh pr merge` or a wait-and-merge against `develop`. A new tool that opens
  PRs into `develop` uses the path.
- Every push the tooling makes to the branch of an open PR into `develop`
  (a pr-watch fix, say) also goes through the path. The path runs the
  provenance check and the agent gates against the new head **before** it
  pushes, and never pushes a head that fails them. Auto-merge stays on
  throughout, so the push needs no exception to the invariant. This keeps
  epic vergil-project/.github#1384's requirement that a head pushed after
  submit is judged before it can merge; the judgment moves from the watch to
  the path. It is enforced, not left to the caller:
  - The path has a push mode for the branch of an open PR (for example
    `vrg-submit-pr --push`), with `--force-with-lease` for a rebased head.
  - `vrg-git` refuses a plain push to the branch of an open PR into
    `develop`, naming that command, the way it refuses a push to a frozen
    branch today.
  - The pr-watch skill pushes its fixes with that command. Moving it is
    one of phase 1's exit criteria.

  A push made outside the tooling is out of band, and the daily audit
  (§5.9) flags it.
- The one exception is GitHub's own: it refuses to turn auto-merge on for a
  PR that can already merge (clean status). The path, and only the path,
  then merges that PR directly, at the head it would have armed and with the
  method it worked out, as `lib/auto_merge.py` does today. A re-arm sweep
  takes the same branch, so a PR held green through a release merges at the
  unlock.
- The path works out the merge method itself every time it arms, from the
  PR itself and never from who is calling: a merge commit for a same-repo
  `release/post-*` head from a trusted author (a release's back-merge) and
  for a PR from a trusted author carrying the dependency-update label;
  rebase for a batch PR (one commit per issue), from its trusted linkage as
  submit does today; and squash otherwise. It refuses to arm a PR whose
  method it cannot work out, saying why. So every re-arm (the sweeps, a
  reclaim, a break, the watch's own re-arm) arms with the right method and
  needs no record of the one a disarm discarded; a back-merge left by a
  broken release keeps its merge commit, and with it the ancestry between
  `main` and `develop`.
- `wait_and_merge` is retired for `develop`. A caller that must block until
  its PR lands (the release, a scheduled job) waits until the PR is merged,
  and never merges it.
- The release PR into `main` is the one direct merge left in the tooling. It
  needs the ruleset bypass (`--admin`, pinned to the head), which auto-merge
  cannot use, and `main` is outside the lock.

**The holder's pass.** The path takes the lock value its caller holds. The
running `vrg-release` passes the value it wrote, and the path checks it
against the lock ref; a matching caller arms through the lock without the
handshake below. Only the release's back-merge and its `update-deps` stage
use it. Because the lock admits one release at a time, there is at most
one of each. Without a matching value a call is an ordinary one:
`vrg-update-deps` run on its own while a release holds the lock is held like
any other PR (§5.5), and the unlock sweep arms it.

**The arming gate.** Inside the path, the arming gate closes the race
between checking the lock and arming with a two-sided handshake:

- **The arming side** writes a short-lived **arming ref** for the PR,
  `refs/vergil/release-lock-arming/<pr>`, by a create-only push, *then*
  reads the lock.
  - Lock free: arm (or merge, for a PR that can already merge), then delete
    the arming ref.
  - Lock held by another holder: delete the arming ref and leave the PR
    unarmed, reporting `held for release <version>`.
  - The create-only push fails: another caller is arming the same PR (the
    unlock sweep and the PR's own watch, say). The caller does not arm while
    that ref stands. It polls the PR's auto-merge state and the ref, and an
    armed or merged PR is success. If the ref goes, the caller writes its own
    and continues the handshake. If the ref's value stays unchanged, by the
    caller's own sighting, for the full arming expiry while the PR stays open
    and unarmed, the ref is stale (left by a crashed caller, or by an arm call
    stopped at its bound). The caller then reads the lock. If it is held, the
    caller leaves the ref for the release to expire and reports the PR held.
    If it is free, it replaces the ref by compare-and-swap against the value it
    saw and continues the handshake as if it had created it. A PR still
    unarmed when the bounded wait ends is an error.
- **The release** writes the lock, *then* lists the arming refs, and waits
  until each is gone before it disarms (§5.3).

Each side writes before it reads, so at least one sees the other. A PR is
therefore either armed before the release's disarm sweep (and disarmed by
it, or merged first, which puts it in the release) or never armed while the
lock is held. A read-after-arm recheck alone would not be enough: arming a
PR that is already green merges it at once.

An arming ref expires a few minutes after the release first sees it, so a
crashed arming side never blocks a release; outside a release, the PR's next
arm expires it under the same rule (above), so a leftover ref never blocks
later arms of the same PR. Expiry is measured from the
release's own first sighting of the ref's current value, never from a time
the ref carries: any change to the value (a renewal) restarts the clock, and
the release treats as expired only a value it has seen unchanged for the
full expiry. The
release waits on every arming ref, whoever wrote it, with no trusted-author
check (§5.10). The release's total wait on arming refs is bounded; past the
bound it fails, naming the refs. Expiry must not reopen the race:

- The arming side renews its ref by compare-and-swap immediately before the
  arm call, and aborts, leaving the PR unarmed, if the ref is gone. The arm
  call, retries included, is bounded well below the expiry; past the bound
  the arming side stops and reports, and does not retry the arm.
- The release deletes an expired arming ref only by compare-and-swap against
  the value it read, and after deleting any, runs the disarm sweep again
  before the cut. After that sweep it lists the arming refs and every open
  PR's auto-merge state once more before the cut, and disarms any PR it
  finds armed. With the arm call bounded below the expiry, this closes the
  race whenever the delete lands, before or after the arming side's
  renewal.
- The arming side replaces a stale ref only after reading the lock as free,
  and only by compare-and-swap against the value it saw unchanged for the
  full expiry. That value's arm call has then ended, or its renewal fails. A
  release that takes the lock in between sees the replacement as a new value
  and measures it afresh.
- A PR into `develop` that merged after the cut, other than the holder's
  own, is checked for at two points:
  - **Immediately before `merge-release`**, while nothing is published yet.
    A stray merge there is a hard error: the release reports it, naming the
    PR, and abandons the release. Nothing is tagged or published yet, so
    the abandon step undoes everything `prepare` made: it closes the
    release PR into `main`, removes the `release/X.Y.Z` branch and the
    release worktree, and closes the tracking issue, recorded as abandoned
    with the stray PR named. Only then does it run the full unlock path
    (delete the lock, then the re-arm sweep) and exit. With no release
    tracking issue left open, a fresh `vrg-release` runs normally and cuts
    again, with the PR included.
  - **Again before `unlock`.** A stray merge found then is reported, naming
    the PR, and recorded on the tracking issue, and the release continues:
    the published release is correct for what it cut, the PR goes into the
    next release, and the back-merge carries `develop` forward as usual.

### 5.5 Agents while a release holds the lock

- While a release holds the lock, `vrg-submit-pr` (and `--push`) fails fast
  by default: it pushes nothing, opens no PR and exits 7, naming the
  release (its holder, version, stage and health). With `--wait-for-release`
  it waits for the lock to clear, within `VRG_FINALIZE_DEADLINE`, then goes
  on as it would with no lock; a wait that outlasts the deadline exits 6.
  `epic-implement`'s ad-hoc mode passes the waiting flag; the development
  path takes the fail-fast default and decides per task.
  *Superseded (F17, 2026-11-28):* the bullet read "`vrg-submit-pr` runs its
  gates, pushes and opens the PR as today. If the lock is held, the one PR
  path leaves the PR unarmed, and submit reports `held for release
  <version>; the release re-arms it`, and goes on to its finalize watch. CI
  runs on the PR throughout." A push during a release wastes a CI run and,
  landing between the tag and the back-merge, fails `version-bump`. See the
  plan's evolution log, "2026-11-27 to 2026-11-28".
- A PR already open when a release takes the lock is left unarmed by the
  one PR path, and its CI keeps running. Its merge watch reports it held
  (below).
- A scheduled job that opens a PR through the one PR path (the mechanized
  automation) treats `held for release` as a successful outcome and leaves
  the PR to the unlock sweep, rather than failing or replacing it.
- The merge watch (`vrg-finalize-pr` and `vrg-pr-await`) does the waiting.
  It checks for a held lock before it judges auto-merge off, so a PR a
  release holds is reported as held, never as `failed: auto-merge off`.
  It waits while a release holds the lock, because the agent's work is
  blocked on the merge anyway, and it always reports what it is
  waiting on: the release, its version, its stage and its health.
  - While the release's health is `running` and its heartbeat is fresh, it
    polls at the normal pace.
  - While the health is `broken`, or the heartbeat is stale (a release
    killed too hard to record `broken`), it reports the broken release and
    switches to a slower watch of the lock, reclaiming the lock if it is
    stale (§5.6). A broken release is the human's outage to fix; the agents
    do not need restarting.
  - Once the lock is released (or reclaimed), the PR is re-armed by the
    release's sweep. If the watch finds its PR open, unarmed and no lock
    held, it re-arms the PR itself through the one PR path.
- The watch runs as a background command and keeps its existing deadline
  (`VRG_FINALIZE_DEADLINE`) while a lock holds the PR. A PR still held by a
  release when the deadline passes ends with a distinct `held by release`
  outcome and exit code, apart from an ordinary timeout. The only skill rule
  is that the agent re-runs the watch on that exit; everything else is in
  the tooling.

### 5.6 Stale locks, reclaiming and the escape hatch

- **Stale.** A lock whose health is `running` with a fresh heartbeat is
  never stale: its holder is alive, whatever state its tracking issue is
  in. Otherwise, a
  lock whose tracking issue is closed is stale. The check is cheap: one read
  of the issue's state, made only when a lock is found held and not live.
  A lock that names no tracking issue (a release that died before
  `prepare`, too hard to delete its lock) is stale once its heartbeat is
  older than the staleness threshold.
- **Reclaim.** Any trusted identity (the human, the user agent or the
  automation App) that finds a stale lock may reclaim it: a
  compare-and-swap delete against the stale value, then the re-arm sweep. A
  new release that finds a stale lock reclaims it before taking its own.
  The merge watch (§5.5) reclaims a stale lock it finds, so whenever an
  agent is waiting on a merge, recovery takes at most one poll of its slow
  watch. Only one reclaim wins, since the delete is a compare-and-swap; the
  others then find no lock. A lock whose health is `broken` with an open
  tracking issue is not stale, so no watch reclaims it: it stays the
  human's stop-the-line event.
  Every reclaim is recorded in the lock history (§5.2), and as a comment on
  the stale lock's tracking issue when it names one.
- **`vrg-release-lock status`** prints the lock (holder, version, tracking
  issue, stage, health, heartbeat, and whether it is stale) as text, or as
  JSON with `--json`. Any identity may run it. It is the machine-readable
  state a future auto-releaser reads.
- **`vrg-repo-status`** shows the same lock state, in addition to
  everything it shows today: whether a lock is held, and if so its holder,
  version, tracking issue, stage, health, heartbeat age and whether it is
  stale, and the PRs it holds unarmed. A release, a reclaim or a break can
  be watched there as it happens.
- **`vrg-release-lock break --reason "<why>"`** is the human's escape hatch:
  human only, refused under every agent identity and agent signal, as
  `vrg-release` is. It records the reason and the old lock's contents in the
  lock history (§5.2), and as a comment on the tracking issue when the lock
  names one, then runs the unlock path (delete the lock, re-arm sweep).
- A holder whose lock was broken or reclaimed, at any stage before
  `unlock`, finds out at its next compare-and-swap update and stops with a
  clear error; it never re-takes the lock silently. The human finishes it
  with `--resume`, which re-takes the lock, records that and runs the
  quiesce before going on (§5.3), or replaces it
  with `--supersede` (§5.3).
- A stale lock that names no tracking issue is checked, before it is
  reclaimed, for an open release tracking issue of the lock's version. If
  one exists, it is treated as the lock's tracking issue, so the lock is
  not stale while that issue is open: the release died after `prepare`,
  and is the human's to finish with `--resume`, like any broken release.
- There is no "forced release". Because the release disarms in-flight PRs
  instead of waiting for them, it has nothing to force past.

### 5.7 Recovery in layers

The invariant is restored deterministically by the tooling first, with
prose and audit behind it:

1. The release's unlock, or a reclaim, re-arms every PR.
2. The agent's merge watch re-arms its own PR when it finds it unarmed with
   no lock held.
3. The skill re-runs the watch on its `held by release` exit; this is the
   only part that is prose.
4. The daily audit (§5.9) is the backstop: it flags a PR left unarmed for
   the human, and never arms one itself.

### 5.8 Cleanup safety

- Cleanup that judges what is removable (`vrg-finalize-pr`'s cleanup and
  any sweep of worktrees) skips the worktree the lock names (§5.2), and
  skips any `release/*` worktree while any lock is held, while the lock
  cannot be read, or while an open release tracking issue exists.
- The release's own removals are sanctioned and are not blocked: its
  `teardown-worktree` stage, supersede's removal of the superseded
  release's worktree and branch, and the abandon step of a stray merge
  (§5.4). Each is logged.
- Every worktree removal is logged, naming the worktree, the branch and the
  reason it was judged removable.
- The standalone fix (§5) keys the protection on an open release tracking
  issue alone, before the lock exists: cleanup that judges what is
  removable removes no `release/*` worktree while one is open, and the
  release's own removals stay sanctioned. Phase 2 adds the lock to that key
  and keeps the tracking-issue key, so a broken release's worktree stays
  protected after a `break` deletes its lock, until its tracking issue
  closes.
- When the release, at a stage before `teardown-worktree`, finds its
  worktree gone, it fails with a clear "release worktree vanished" error
  naming the path, rather than the obscure error a later `git fetch` gives
  today. From `teardown-worktree` on, the worktree is gone by design.

### 5.9 The backstop audit

The daily agent audit stays report-only: it never arms a PR, files no issue
and never prevents a merge. It flags any open PR into `develop` that the
one PR path accepts with auto-merge off while no lock is held (a breach of
the invariant, left for the human), open draft PRs into `develop`, any
lock that is stale, and a lock that cannot be read or parsed, which it
reports with its read error as a finding of its own and never deletes. Open PRs into `develop` that the path does not accept
(fork or outsider PRs) are reported on a line of their own, never as a
breach.

Its provenance and actor checks (`lib/agent_audit.py`) follow the relaxed
rule of §5.1: an auto-merge enable on `develop` by any trusted identity, on
a same-repo PR whose branch has a trusted author, is expected, whoever
authored the PR, and so is that identity's direct merge of such a PR at
clean status, with its merge-close event. Any other enable or merge stays a
finding, as today. It judges agent involvement by the rule of §5.1, with
arming events left out, so it gates the landed head of exactly the PRs the
path gated.

### 5.10 Threat model

The lock is a coordination mechanism among trusted writers, not a security
boundary.

- Writing any `refs/vergil/*` ref needs write access to the repo. The only
  identities that hold it are the human, the human's agent user account,
  each org's automation App and the GitHub bots configured on the repo.
  Outsiders, fork PRs included, cannot write these refs.
- So the lock, its history and the arming refs are read as written, with no
  trusted-author check. A ref records no pusher, and a commit's author is
  whatever its writer set, so such a check would add no protection and
  would wrongly refuse the App's refs.
- The lock's robustness checks guard against bugs and crashes, not against
  a hostile writer: a lock that cannot be read is held, an arming ref
  expires from the release's own first sighting, and every wait is bounded.
- **Accepted residual risk:** code that runs with repo write access, such as
  a third-party action in a workflow granted `contents: write`, could write
  these refs. The same code can already push branches, so the lock adds
  little to that exposure. Narrowing which workflow jobs hold write access
  is follow-up work, outside this epic.
- **Accepted residual risk:** a trusted identity holding write access that
  turns auto-merge on outside the one PR path skips the path's checks, and
  the audit cannot tell such an enable from one through the path (§5.1).
  For the user agent this is prevented by `vrg-gh`; for the human and the
  automation App it is accepted, as for any write they can make.

## 6. Constraints

- Git and GitHub access goes through the tooling's sanctioned paths; the
  lock and arming refs use the same transport as the relay records.
- `vrg-release` and `vrg-release-lock break` stay human only. The agent
  identity may read the lock, arm any PR the one PR path accepts (§5.1) and
  reclaim a stale lock; it never takes or breaks a lock.
- Only the tooling writes the lock, its history and the arming refs:
  `vrg-git` refuses a manual push to any of them, a delete included.
- No silent failures: a lock that cannot be read is held, not absent; a
  failed disarm or re-arm stops the step with an error, never a skip.
- The per-repo scope must not preclude the cross-epic layer of #1663.

## 7. Left to the builder

- Poll intervals for the normal and the broken-release watch, the heartbeat
  interval and its staleness threshold, and the arming-ref expiry.
- Exit codes, including the watch's `held by release` code.
- How the lock JSON and the release state block share or mirror fields.
- The shape of the shared submit function and how each existing tool is
  moved onto it (§5.4).
