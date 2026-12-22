# Move vergil-project to Forgejo — design

- **Epic:** vergil-project/.github#2172
- **Planning issue:** vergil-project/.github#2171 (review history is in its comments)
- **Status:** draft

## 1. Intent

Move every `vergil-project` repo off GitHub and onto the local Forgejo that
epic vergil-project/.github#1996 built, in a single cutover, and from then
on run Vergil for this org on Forgejo only. After the cutover, repair what
breaks in place, natively on Forgejo, until every repo runs the full loop
there: issue → PR → CI → auto-merge → a release the human runs.

Issues drive all the fleet's work, so issue management is the first thing that
has to work on Forgejo, and the links between issues (an epic's tasks, and the
order between tasks) have to survive the move intact.

## 2. Why

- **Independence from GitHub.** The owner wants the fleet off the cloud forge,
  and once the forge is up this is the main priority for the following month
  or so.
- **A much simpler product.** A large part of the tooling exists only because
  of GitHub: its public repos, its instability, its limits and its
  GitHub-only features. Much of it is dropped rather than ported.
- **This is the first of several moves.** `vergil-project` goes first. The
  other orgs follow, each moved or deleted, in their own epics, using the
  same cutover tools.

## 3. Findings this design rests on

The planning issue's comments hold the full research and the inventory; this
section keeps only what the design depends on. The Forgejo facts come from
Forgejo v17.0.2 and Forgejo Runner v13.3.0 docs and source. The whole move
runs on Forgejo v17, the version the forge runs today.

### 3.1 The migration

- Forgejo's built-in GitHub migration imports issues (open and closed),
  comments, labels, milestones, PRs with their reviews, releases and
  reactions, and **keeps issue and PR numbers**. Git history comes over whole.
- It does **not** import timeline events, edit history, **sub-issue links**,
  GitHub's issue dependencies, or **branch and tag protection**.
- An author it cannot match to a local account is recorded as the account that
  runs the migration, with the GitHub name kept as the original author.
  Matching needs the local account to be linked to its GitHub identity; how
  the fleet's accounts (§7.3) come out is proven in the trial migration.
- A migration always creates a new repo. It needs outbound access to GitHub:
  its API, git over HTTPS and the hosts that serve release assets.

### 3.2 Issues on Forgejo

- Forgejo has **no sub-issues**.
- **Issue dependencies** exist ("depends on" / "blocks"), across repos and
  orgs, with no count limit, and they are enforced: **an issue with open
  blockers cannot be closed** (the API returns 412).
- Exclusive scoped labels give server-enforced single-value state.
- Close keywords work across repos, and a PR merged into any base branch,
  `develop` included, closes the issues it references (code; observed
  behaviour unconfirmed, so the Actions spike proves it, §7.4).

### 3.3 Actions

- Cross-repo reusable workflows and actions need a public owner and repo. Our
  instance today has `FORCE_PRIVATE` and a private org.
- Node-based actions need Node in the job image; `debian:bookworm` has none.
- With no required check, auto-merge merges a PR as soon as it is opened.

### 3.4 What epic #1996 already settles

This epic inherits these and changes none of them:

- **The backup** (#1996 §5.6): a cold snapshot of the whole data disk, with
  backup, verify, restore and restore-test already built in vergil-services.
- **The network:** the forge has no route out, and Forgejo's front door is the
  only way in. The runner's jobs keep their route out (`job_out`), for images
  and actions; closing it is later work (§5).
- **Branch and tag protection,** applied to each repo by a vergil-services
  script, with a check that a job cannot push to `main` or create a tag.

Two things #1996 set are not inherited, by the owner's decision:

- **The gate before real data** (#1996 §5.7, a hosting-model decision and a
  passed disaster-recovery drill before any repo makes the forge its home).
  The move goes ahead without either. Its safety net is the snapshot backup,
  run by hand around the cutover (§7.4), and the abort path (§7.5). GitHub,
  the forge the fleet leaves, never had a recovery drill either.
- **The v17 → v18 upgrade.** It is separate work, the planning item "Upgrade
  the local forge to Forgejo v18 between 2027-01-14 and 2027-01-28"
  (vergil-project/.github#2186). v18 ships on 2027-01-14 and v17's support
  ends on 2027-01-28; this move is planned to take days, and is done long
  before then.

### 3.5 The size of the tracking data

At the time of planning: 390 open issues and more than a thousand closed
issues in `vergil-project`; 179 epics, 32 of them open; and one open proxy
epic, vergil-project/.github#1443, whose primary epic is in another org.
Ordering is recorded two ways: `Blocked-by:` lines in issue bodies, and
GitHub's native blocked-by relationships, which vergil-tooling also reads as
blockers.

### 3.6 The code

The forge-independent core (validation, containers, toolchains, VMs,
worktrees) is reused as is. The forge layer, everything that talks to GitHub,
is rebuilt for Forgejo, keeping only what is worth keeping. `lib/github.py` is
one choke point but no abstraction: its interface is GitHub-shaped, so a
Forgejo client cannot sit behind it.

## 4. Goals

1. One cutover, under a single freeze, moves every `vergil-project` repo to
   Forgejo, keeping issue
   and PR numbers. The plan names those repos: 16 of them, which are every repo
   in the org, by the owner's statement. The set is fixed and is not checked
   against the org.
2. Every sub-issue link and every ordering relationship, whether a
   `Blocked-by:` line or a native blocked-by link, that exists on GitHub on
   the cutover day exists on Forgejo after it, open and closed issues alike,
   checked against a captured record (§7.2 says how each one maps, and which
   cross-org links are not replayed).
3. Issue management works on Forgejo on the first day after the cutover, and
   an agent can push a branch and open a PR there.
4. No content written by anyone outside the fleet's accounts reaches Forgejo
   unaccounted for.
5. Every `vergil-project` repo then runs the full loop on Forgejo: issue → PR
   → CI → auto-merge → a release the human runs.
6. The cutover tools are checked in and can be run again for the next org.

## 5. Non-goals

- **The rest of the tracking model:** queues, progress-comment markers,
  rulings, the trust layer and the epic skills' redesign. A separate epic.
  This epic settles only how parent/child and blocked-by look on Forgejo.
  Section 7.11 narrows this for four audit gaps.
- **Moving the other orgs.** Each is its own epic (moved, or deleted).
- **Docs publishing.** Publishing the docs sites from the forge, internally
  and later to the public, is a separate epic. Until it lands, the GitHub
  Pages sites stay as they were on the cutover day.
- **The package index and the container registry.** Moving the apt/dnf
  package index off GitHub Pages and images off GHCR are a separate epic.
- **Removing the GitHub code path.** It stays until the last org has moved,
  then goes in its own epic.
- **Agents running releases.** An agent release identity, and agents
  updating `main` under controlled tooling, come after the move. Releases stay
  with the human.
- **The rest of the roadmap beyond the move:** the services host growing
  beyond Forgejo and Postgres, and an observability layer for the tooling.
  Later epics.
- **The v18 upgrade** (§3.4).
- **Closing the jobs' route out** (§3.4): serving actions and images from the
  forge so the runner's jobs need no route out is later work, tracked by
  intake vergil-project/.github#2193.
- **Building the host-session way of working into the plugin.** This epic
  follows those rules by prompt (§7.9); putting them into the plugin is
  separate work.
- **Polish on the cutover tools.** They are dependable at their one job, with
  no user documentation, and are removed with the GitHub path.

## 6. Anti-goals

- **Losing a link.** A cutover after which any task has lost its epic, or any
  task a blocker, against the captured graph as §7.2 maps it, is a failure,
  even if every repo moved.
- **A day one where no one can work with issues, or land a change.**
- **Porting GitHub workarounds.** Rebuilding continuation epics, proxy epics,
  the trust layer or the retry machinery on Forgejo because they existed on
  GitHub.
- **Leaving things on a compatibility shim.** Each piece is made Forgejo-native
  rather than left running on a compatibility shim.

## 7. Design

```mermaid
flowchart LR
  subgraph GH["GitHub (frozen after the cutover)"]
    ghrepos["vergil-project repos<br/>Actions and issues off"]
    ghpages["Pages: docs sites,<br/>package index (frozen)"]
  end
  subgraph MAC["Owner's Mac"]
    subgraph SVC["vergil-services VM"]
      fj["Forgejo 17<br/>vergil-project org"]
      runner["forgejo-runner<br/>Node label image"]
    end
    subgraph VMS["vergil-vm identity VMs"]
      agent["agent and user sessions"]
      release["human release path"]
    end
    backup["snapshot backup<br/>(run by hand around the cutover)"]
  end
  subgraph TOOL["vergil-tooling and plugin"]
    core["core: validate, containers,<br/>toolchains, VMs, worktrees"]
    forge["forge layer: issues, PRs,<br/>CI, release"]
    cut["cutover tools: capture, replay,<br/>verify, fold advisories"]
  end
  ghrepos -- "built-in migration<br/>keeps numbers" --> fj
  cut -- "link graph file" --> fj
  fj --> runner
  agent --> fj
  release --> fj
  release -. "push at each release" .-> ghrepos
  core --> agent
  forge -. "rebuilt Forgejo-native" .-> fj
  fj -. "snapshot" .-> backup
```

### 7.1 Approaches considered

**How the move happens.**

- **A single cutover, then fix forward (chosen).** Freeze, migrate every repo
  at once, then repair in place. The GitHub path is not extended: prep adds
  only the Forgejo pieces that day one needs (§7.4), and nothing has to work
  on both forges for long.
- *A gradual move, repo by repo.* Rejected: every repo in between needs
  tooling that works on both forges, and cross-repo work spans the two.

**How work tracking crosses the cutover.**

- **The middle path (chosen).** Before the cutover, settle only how
  parent/child and blocked-by are represented on Forgejo, and build a tool
  that captures the GitHub link graph and one that replays it. The rest of the
  tracking model is a later epic.
- *The whole tracking model first.* Rejected: the largest redesign would gate
  the cutover, and it would be designed before any real use of Forgejo's
  issues.
- *Cut over on a stopgap and rebuild links later.* Rejected: the links of live
  epics would be lost on the day.
- *Keep planning on GitHub until the tracking model lands.* Rejected: it fights
  the freeze, with GitHub Actions off.

**How the day is chosen.**

- **A readiness gate (chosen).** The day is set once the gate passes (§7.4).
- *A fixed date.* Rejected: it risks a day one where no one can work with
  issues.

### 7.2 Links on Forgejo

GitHub's two relationships become Forgejo issue dependencies:

- **Parent/child:** the epic *depends on* each of its tasks. Forgejo then
  refuses to close an epic while any task is open, which is the existing
  rollup rule enforced by the server.
- **Ordering:** a task that is blocked by another *depends on* it, standing for
  a `Blocked-by:` line or a native blocked-by link.
- The two are told apart by the kind of the dependent issue: a dependency of
  an issue labelled `epic` or `archive` (an epic, or a queue's archive) is
  membership, and a dependency of anything else is ordering.

Ordering is enforced by the server: an issue with an open blocker cannot be
closed. That is intended. A refused close leaves the issue open and on the
list, where it is closed by hand until fix-forward adapts the tooling to
Forgejo's close rules.

The GitHub-only structures collapse:

- A **continuation epic's** tasks become tasks of its chain's head epic, and
  the continuation itself is closed as not planned on Forgejo.
- A **cross-org link** (the proxy epic #1443, or any link to an issue in an
  org that has not moved) cannot be replayed. One on a closed issue is not
  replayed: the issue's text still records it. One on an open issue is
  settled before the freeze by the data cleanup (§7.4).

### 7.3 The cutover tools

Checked into vergil-tooling, where they can use the existing GitHub client,
and removed with the GitHub path. Each takes an org as input, so the same
tools serve every later org.

- **Capture** reads the whole sub-issue graph of an org on GitHub (every
  epic, open and closed, continuation chains included), every `Blocked-by:`
  line and every native blocked-by link, and writes it to a file committed in
  git, with each edge's source. The file is also the permanent record of the
  relationships. Capture handles only the shapes §7.2 maps, and refuses to
  run if it finds any other: a membership held only by a `Parent:` line in a
  body, a blocked-by edge on an epic or archive, a sub-issue under a parent
  that is neither, or a cross-org link on an open issue. The data cleanup
  (§7.4) leaves none. Capture also lists every item the migration imports that
  holds authored text (issue and PR bodies, comments, reviews and review
  comments, and release notes) written by anyone other than the fleet's
  accounts (below), and every link that comes from such content.
- **Replay** reads that file and writes each link onto the matching Forgejo
  issue as §7.2 says. It is safe to run again: a link already there is left
  alone. It never replays a link from outside content that the human has not
  decided.
- **Verify** compares the links on Forgejo with the file as §7.2 maps it:
  continuation tasks under their head epic, and no cross-org link on a closed
  issue. It also checks that each edge reads on Forgejo as the kind §7.2
  gives it, membership or ordering, and reports every difference. It also
  lists every such item the migration
  account holds whose original author is not one of the fleet's accounts;
  each one is a difference unless the human has decided it. This forge-side
  check covers issue and PR bodies and comments, the kinds whose original
  author the API reports. Reviews, review comments and release notes are
  covered by Capture instead: it lists outside items of every kind on the
  frozen org, after the prep cleanup, and the migration copies the org as
  Capture read it.
- **Fold advisories** reads every GitHub security advisory of the org and
  writes its details onto each Forgejo issue it tracks, which it labels
  `security`. The details it reads are held outside git and deleted once
  written; they never reach the link graph file or any GitHub issue. It is
  safe to run again: an issue that already carries an advisory's details is
  left alone.

**The fleet's accounts,** for Capture and Verify, are the human,
`wphillipmoore`; the agent, `wphillipmoore-vergil-user[bot]`; and the bots
`vergil-project-automation[bot]`, `dependabot[bot]` and
`github-actions[bot]`. Anything else, the dormant audit App included, is
outside content. The tools read the list from configuration, never from
names written into the code; this spec fixes its value for this org.

**Security records on Forgejo.** The sealed forge keeps its issues private, so
GitHub's security advisories are retired there. A security finding is an
ordinary issue labelled `security`, with its details in the issue, and paad's
security findings go to such issues. `vrg-security-record` is not rebuilt on
the Forgejo side.

### 7.4 Prep, on GitHub

Normal work continues on GitHub while prep runs. Prep may build
Forgejo-native capability into the tooling ahead of the migration wherever it
makes day one work.

- **Forge settings:** every org on the forge and its repos public inside
  the sealed instance, the `vergil-project` org, the trial's org and the
  existing `home` scratch org included, so no cross-repo workflow meets a
  private case (`REQUIRE_SIGNIN_VIEW` stays on), which reverses
  epic #1996 §5.1's `FORCE_PRIVATE` and private org. Only the fleet's accounts
  exist on the forge, so this exposes nothing beyond them. The runner label is
  mapped to a pinned Node image. V1's unauthenticated-read check is rerun.
- **Any number of orgs:** vergil-services' account setup and its protection
  command take the org as an input, so one forge serves every org the fleet
  moves. Setup creates the `vergil-project` org and the trial's throwaway
  org, each with its release and agents teams and the agent account in its
  agents team, and checks each org against the rule above (public inside the
  sealed instance), in place of #1996's private-org check.
- **A migration account:** an admin account used only to run the migrations,
  so content that does not map to a fleet account is easy to find. It is
  locked once that org's verify is clean (§7.5).
- **The migration's outbound access:** a broad outbound window from the
  forge, opened for the migration only and closed once the last repo has
  migrated, with no hand-tuned list of destinations. It is a runtime change,
  gone on any restart of the VM. The trial migration logs the destinations
  the migration actually reaches; the cutover's window may be narrowed to
  those where that is simple to express, and otherwise is the same. Forgejo's
  `[migrations] ALLOWED_DOMAINS` limits what the migrator itself fetches.
- **The migration's GitHub credential:** each org's migration uses a token of
  its own, made for it: fine-grained, limited to that org, read-only and
  short-lived, revoked once that org's verify is clean (§7.5). The trial
  checks whether Forgejo keeps the token after a migration; if it does, it is
  cleared before the next snapshot, which is always a hand-run one (below).
  These steps are part of the repeatable procedure, run again for each org.
- **The services schedule suspended:** the scheduled backup and restore test
  assume a forge in steady state, so `bin/services schedule remove` runs
  before the trial migration and again before the cutover, and the schedule
  is installed again in between, once the trial ends. While it is off,
  backups are run by hand: before the trial, before the cutover's Migrate
  step, and once the cutover's verify is clean. The backup taken once verify
  is clean, the first to hold the migrated fleet, is restore-tested by hand,
  and the test must pass before the cutover is done; the schedule is then
  installed again.
- **Data cleanup, from measured data:** before the freeze, prep finds every
  link or state in the org's issues, open and closed, that the cutover tools
  would otherwise have to handle as a special case, and settles it on GitHub
  from what is actually there. The hierarchy is kept: an old parent issue
  that has sub-issues but no `epic` label gets the label, and a membership
  held only by a `Parent:` line in a body is made native. A cross-org link
  on an open issue is settled by the human (the work finished or dropped, or
  the link removed). Each other case found is fixed, or removed on the
  human's decision. With the freeze held, the data does not change after the
  cleanup, so Capture and Replay handle only the standard shapes.
- **The cutover tools** (§7.3).
- **A minimal Forgejo issue client** in vergil-tooling, built on Forgejo's API
  rather than shaped like `gh`: read, file, comment, label, close, and add or
  remove dependencies. It shows each item's original author.
- **Landing a change on day one:** `vrg-git` works against a Forgejo remote,
  and a minimal PR create, with no auto-merge, opens a PR on the forge.
- **A placeholder check:** every repo gets a Forgejo workflow, in
  `.forgejo/workflows/` (which GitHub ignores), that runs on each pull request
  and only succeeds. It reports the check that #1996's protection requires,
  so that protection applies as built from the first day, and it migrates
  with the repo. While it is the required check, only the human may merge
  into `develop` and `main` (the protection's merge whitelist), and the
  protection's check reads that back. Its presence also turns off Forgejo's fallback to
  `.github/workflows/`, so the GitHub workflows migrate untouched and never
  run on the forge; the trial proves that none is run or queued there.
- **The hook guard chooses the forge by where a repo lives,** and a hand-run
  path installs tooling, plugin and VM fixes from the forge, so a broken
  release path never strands the fixes.
- **The Actions spike** on the playground repo answers the open questions in
  the research (cross-repo workflows on a public org, action resolution, the
  Node image, artifacts, statuses), proves that a PR merged into a
  non-default branch with a close keyword closes an issue in another repo,
  and decides whether a shared-workflow repo exists and what it is called.
- **Outside content decided:** the human decides each item Capture lists as
  written by an outside author, most often by deleting it on GitHub before
  the freeze.
- **The trial migration.** Migrate the repos into a throwaway org on the same
  Forgejo with the migration account, apply branch and tag protection, run
  replay, verify and fold advisories on the copy, and use the issue client, `vrg-git` and the
  PR create against it.

**The readiness gate** passes when the trial migration shows: verify reports no difference; the fleet's accounts are
attributed cleanly, or every unmapped item carries its original author;
protection is in place and its check passes on every repo, and the placeholder
check reports on a PR in each; and the client can
read, file and link issues, and an agent can push a branch and open a PR. Once
it passes, the human sets the day. The trial also measures how long the
migration of every repo takes, and the cutover is planned on that time: it
lasts as long as the migration takes, more than one day if need be, with the
freeze held throughout.

### 7.5 Cutover day

1. **Freeze:** no open branches or PRs, in-flight work wrapped up. Open issues
   stay open; they migrate. Actions are turned off on every GitHub repo by
   its repo setting, with the workflow files left in place, and
   no workflow run is queued or in progress and no automation PR is open
   before Capture starts. GitHub's org-wide interaction limit is set to
   collaborators only, so nothing is written there by anyone else after
   Capture reads it.
2. **Capture** the final link graph and commit it.
3. **Migrate** every `vergil-project` repo with the built-in migration, run by
   the migration account, after a backup run by hand.
4. **Protect:** apply #1996's branch and tag protection to every migrated
   repo, and rerun its check on each.
5. **Replay** the links and **verify** them against the file. A difference
   stops the day until it is resolved. A repo that has to be migrated again
   is deleted on the forge and taken through steps 3 and 4 alone; Replay and
   Verify then run across the whole org. The migration's outbound access
   closes once the migration ends, and opens again only to migrate a repo
   again. Only once verify is clean are its GitHub credential revoked and the
   migration account locked; then a backup is run by hand and restore-tested,
   and the services schedule is installed again.
6. **Fold advisories** onto the issues they track, then close each advisory
   on GitHub.
7. **GitHub:** issues turned off on every repo. The fleet's GitHub Apps are
   uninstalled from the `vergil-project` org, and the rulesets are replaced
   with one under which only the human may push, with force-pushes and tag
   deletion blocked, so the human release path can push to GitHub (§7.7).

From step 4, #1996's protection is on for `develop` and `main`, and the
human/agent account split stays on throughout. The required check is the
placeholder until the real CI replaces it (§7.6), and only the human merges.

**Abort.** Until step 6, GitHub is still the source of truth, and the human
may abandon the day: step 1 is undone on GitHub (Actions back on, the
interaction limit lifted), the org is deleted on the forge, and a new day is
set once the cause is fixed.

### 7.6 Fix forward, on Forgejo

In order, each piece rebuilt Forgejo-native:

1. **Issues:** the issue client from prep, now the working path for the
   fleet's work.
2. **Git auth** and `vrg-git` against the forge, hardened from the prep path.
3. **A minimal CI:** a `pull_request` workflow running `vrg-validate` in the
   Vergil image, which replaces the placeholder check as the required check.
   Agents open PRs and the human merges each one, the only account allowed
   to merge.
4. **PR submission with auto-merge through a merge identity:** a separate
   account, the only one allowed to merge, that merges a PR only when each of
   its required statuses was created by Forgejo's Actions user. Until it
   exists, auto-merge stays off and the human merges. It is a late goal of
   the epic, which the human may defer at its end. If Forgejo adds a
   server-side way to require a check's source (tracked upstream in
   forgejo/forgejo#14277 and #14924), the identity's check moves into branch
   protection.
5. **The human release path:** tags and releases on the forge, run by the
   human, ending with a push of the released state to GitHub.

**Controls are a layer beneath the tooling.** The tooling and skills make the
right path the easy one for agents, which are assumed to act in good faith;
the server-side controls are defence in depth beneath them, not a defence
against a misbehaving agent. Agents keep the right to change workflows, as
they need it to maintain the code base.

**Keep, redesign or drop defaults to drop.** The Forgejo path rebuilds only
what the loop above needs. The inventory's large-simplification categories
(the trust layer, retry machinery, GitHub-limit workarounds, GitHub-only
features, repo governance) are left off the Forgejo side unless a fix-forward
task shows a need, and that call is made in the task.

### 7.7 GitHub after the cutover

**GitHub gets released work only.** Code reaches GitHub through the human
release path, as a push at each release; a push between releases is possible
by hand but not planned. GitHub holds no copy anyone depends on: the backups
(§3.4) are the fleet's safety net.

**The recovery source for the forge's own code** is the Mac's clone of
vergil-services, kept after the cutover (never deleted) and kept current from
the forge. If the forge is down, a fix made in that clone is carried into the
forge's copy once the forge is back.

**Stale, by choice.** With GitHub Actions off, the GitHub Pages docs sites and
the apt/dnf package index stay as they were on the cutover day, until their
own epics. No one outside reads them until the owner says so.

**Later, the public face.** Once the move is stable, GitHub is where the
owner publishes what is chosen to be public.

### 7.8 GitHub during the transition

The other orgs stay on GitHub with today's tooling, frozen, until their own
moves. New work happens only on Forgejo. The GitHub code path stays in the
tooling until the last org has moved.

### 7.9 How the work is run

The human drives two long-running sessions, the coordinator and the host
session, and each runs its own sub-agents. The work is mostly one thread at a
time, and each session is compacted or restarted now and then. The prompts
for both point to the host-session way of working, whose rules and learnings
are recorded in the planning issue's comments; this epic follows them by
prompt and builds nothing for them (§5). A host agent session is the owner's
rare exception, for work that must run on the Mac; every merge and release
step is addressed to the owner.

### 7.10 Done

The epic is done when every `vergil-project` repo runs the full loop on
Forgejo, and the cutover tools are ready to run for the next org.

**This criterion is deliberately loose.** What breaks after the cutover, and
in what order it has to be fixed, cannot be known in advance, so fix-forward
is reactive: each step's scope, the release path's included, is settled when
it is reached, not in this spec. While the tooling is being bootstrapped,
work may be done by hand, the tooling's own gates relaxed, and issue work,
this epic's own close included, done by hand or by hand-written scripts. The
server-side protection, the human/agent account split, and merging by the
human alone until the merge identity exists (§7.5, §7.6) stay on throughout.

### 7.11 Decisions on four gaps the forge-readiness audit found

*Amendment of 2026-12-21, after publication (vergil-project/.github#2221).* The
audit (vergil-tooling `docs/specs/forge-readiness-audit.md`, vergil-tooling#5926)
traced the task lifecycle in a clone whose `origin` is a forge and held four gaps,
G3, G4, G5 and G13, for a design ruling. The audit's findings are data; the options,
recommendations and orders below are judgment.

**What narrows the options.** After step 7 of §7.5, GitHub issues are off on every
repo and GitHub holds released code only (§7.7). Issues, epics, queues and PRs of
this org therefore cannot stay on GitHub, so "stays on GitHub" is listed below for
completeness and rejected for G3, G4 and G5. It is a live option only for G13.

**Scope.** This narrows the §5 non-goal "the rest of the tracking model". The redesign
of queues, rulings, the trust layer and the epic skills is still a separate epic. What
is decided here is the least that lets the existing tools run on a forge repo: a forge
branch in each tool, chosen by `forge_access.forge_remote` as `vrg-git` and the hook
guard already do, with the GitHub path left as it is (§7.8). §7.6's default of dropping
the trust layer is reversed for reads only, for the reason under G3.

**Common order.** None of the four is needed before C1: the cutover tools read GitHub
and the forge directly, and C1 is run by the owner and the cutover agent by hand
(§7.10). All four land in fix-forward: G3, G4 and G13 with F1, then G5 with F2. G5's
merge-review gate reads rulings from the task issue, so G5 follows G3. The `Ghost`
marker under G3 is small enough to go into R2's release if R2 has not been cut;
otherwise it is F1's first task.

#### G3, the trust layer

- **Options.** (a) Forge-native: one trusted reader for forge issues, comment streams,
  rulings and merge-review records. (b) Stays on GitHub: rejected, the content lives
  on the forge. (c) Forge-native with raw reads and no trust layer, §7.6's default:
  rejected, because agents act on issue text, `vrg-forge-issue read` prints every
  comment raw (`bin/vrg_forge_issue.py:_read`), and the guard's remedy text points
  agents at `vrg-issue-read`, which reads GitHub GraphQL only (`lib/trust.py:_graphql`).
- **Recommendation: (a), kept minimal.** `lib/trust.py` gets a forge branch behind
  `read_comment_stream` and the body read, which `lib/rulings/comments.py:read_stream`
  and `lib/rulings/post.py` already sit on. It is built on
  `lib/forgejo/issues.py:get_issue` and `list_comments`, and judged by the existing
  `role_of`. Rulings, merge-review, non-review items and design approval then work
  unchanged. One reader means one rule, and no tool reads forge text unjudged.
- **The forge trust rule.** An author is judged by login alone. A login in the human or
  agent list of `TrustedAuthors` is trusted in that role. Any other login, and `Ghost`
  (poster -1, which is how migrated items without a mapped author read), is untrusted,
  with the same `UNTRUSTED` and `DELETED` outcomes as today. The lists are the GitHub
  ones, because after the rename (vergil-project/vergil-services#125) and the author
  remap (plan evolution of 2026-12-20) the forge logins equal the GitHub logins, so
  migrated content by the two mapped accounts is trusted and the rest is not. There is
  no automation role on the forge until F4 needs one. The account-type check in
  `role_of` (`wanted`) is skipped for a forge identity, since the forge reports no
  account type (vergil-project/vergil-tooling#5925).
- **Risks.**
  1. The forge keeps no edit history, so an untrusted edit of a trusted author's text
     cannot be seen, where GitHub's `userContentEdits` shows it
     (`lib/trust.py:_edits_selection`). The control is beneath the tooling: only the
     closed set of forge accounts can write (§7.6, controls).
  2. With no type check, trust rests on a login being unspoofable, which holds only
     while the owner makes the accounts and self-registration stays off. A read-back in
     T1 or D1 should confirm that.
  3. The issue-comments endpoint ignores `page` and `limit` (T1), so the reader reads
     the comment list once and fails closed when its count differs from the issue's
     comment count, never judging a partial stream.
  4. An issue opened by an unmapped author is untrusted and `issue-implement` refuses
     it (exit 3), which is intended.
  5. `vrg-forge-issue read` also marks `Ghost` and `migrator` posters as unknown
     authorship, in text and as a `migrated` flag in `--json`, and its docstring is
     corrected (audit C4).
- **Relay refs.** `GitHubTransport.read` checks a commit's author through GitHub
  (`lib/pr_workflow/github_transport.py`, `lib/trust.py:require_trusted_commit`). The
  relay exists for cloud sessions, which this epic does not move, so on a forge origin
  the relay read refuses, failing closed. A forge relay is a later decision.
- **C1 impact.** None before C1; first in F1.

#### G4, epics and queues

- **Options.** (a) Forge-native, minimal: the tools the loop uses, on the forge's
  issues. (b) Stays on GitHub: rejected, issues are off there. (c) Forge-native and
  complete, every epic and queue tool: rejected as the redesign §5 excludes.
- **Recommendation: (a).** Membership already is a forge dependency (§7.2;
  `bin/vrg_forge_issue.py:_create --epic`; `lib/forgejo/issues.py:dependencies` and
  `blocks`), so the epic tools get a forge reader over those two calls, and no more
  than `epic-implement` and the epic skills need:
  1. `lib/forgejo/issues.py` and `vrg-forge-issue` gain list and search, body edit,
     reopen and label ensure (`add_labels` needs the label to exist).
  2. `issue_body`, and so `vrg-checkpoint` (`bin/vrg_checkpoint.py:77-128`), get a
     forge branch over the body edit, ending the silent edit of a GitHub copy.
  3. `vrg-epic-audit --epic` (`bin/vrg_epic_audit.py:63-67`, the only enumerator of an
     epic's children, which `epic-implement` needs) and the epic-parent lookup get a
     forge path over `dependencies` and `blocks`.
- **Dropped, not rebuilt.** The epic rollup and the daily sweep are GitHub Actions
  workflows (`epic-rollup.yml`, `epic-sweep.yml`) and go off with Actions. Forgejo's
  refusal to close an epic with an open task (§7.2) is the rollup rule on the server;
  an epic is closed by hand or by `epic-retrospective`. The intake, planning and
  deferred queue epics are ordinary epics on the forge and need no more than the three
  items above; a queue view is added only if a fix-forward task shows a need (§7.6).
- **C1 impact.** None before C1: Replay creates the dependencies (§7.2). Items 1 and 2
  are F1, and item 3, which V2 needs (§7.10), is F1 too.

#### G5, the PR flow

- **Options.** (a) Forge-native, with the human merging (§7.6). (b) Stays on GitHub:
  rejected, a GitHub PR would need the code on GitHub (§7.7). (c) Forge-native with the
  GitHub flow's auto-merge and required checks: rejected as a start, since those are F3
  and F4, which come later, and the tools must work before them.
- **Recommendation: (a).** The forge flow is: push; open the PR through the pre-PR
  gates; the human merges; the agent notices the merge and settles. Concretely:
  1. `lib/forgejo/pulls.py` gains `get_pull` (state, merged, head SHA), which it lacks
     (it has only `create_pull` and `open_pulls`), and `vrg-forge-pr` a `status` and an
     `await` that wait for the human's merge.
  2. The branch-to-PR lookup (`lib/worktrees.py` `branch_prs`, `open_pr_for_branch`,
     `closed_pr_for_branch`) takes a forge branch over those readers. This also fixes
     `lib/pr_path.py:_here` for `vrg-reword`'s push, and the per-worktree state in
     `vrg-repo-status`.
  3. `vrg-pr-workflow report-ready` and `batch-start` (`bin/vrg_pr_workflow.py`
     `_clone_repo`), `vrg-submit-pr` (`bin/vrg_submit_pr.py:_lock_gate`),
     `vrg-finalize-pr` and `vrg-pr-await` get a forge branch. Submit runs the same
     merge-review, provenance and linkage gates, opens the PR with `create_pull`, and
     turns on no auto-merge. Finalize waits on `get_pull` for the human's merge, then
     cleans up and syncs `develop`. `ReleaseGuard` and the release lock are skipped on
     a forge, since releases are the human's (§7.7). F4's merge identity later plugs
     into the submit step as what merges.
- **Until then,** day one's by-hand path stands: `vrg-forge-pr create` and the human's
  merge (§7.5 step 8).
- **The release lock's side.** Amendment of 2026-12-22 (vergil-project/.github#2224).
  The release lock and its history and arming refs live on GitHub for as long as
  releases do (§7.7), and move only when releases move, in a later epic. So the forge
  submit path's skip of `ReleaseGuard` and the release lock stands; the lock is not
  rebuilt on the forge. The code locks on GitHub only through a hardcoded URL
  (vergil-tooling#5988), which is the finding. The owner's ruling of 2026-12-22 is the
  decision.
- **C1 impact.** None before C1. It lands in F2, whose end condition ("agent sessions
  push and open PRs in every repo with no manual step") is this.

#### G13, security records and release groups

- **Options.** (a) Forge-native: a finding is an ordinary issue labelled `security`,
  with its details in the issue, as §7.3 already decides; `vrg-security-record` is not
  rebuilt. (b) A GitHub advisory plus a forge issue: possible, but it needs a GitHub
  issue or a live GitHub dependency this epic removes.
- **Recommendation: (a), which §7.3 already settles.** What is left is to stop the
  tools acting on GitHub by accident. `vrg-security-record create` and `sync`
  (`bin/vrg_security_record.py:_create_issue`, `lib/security_records.py`) refuse in a
  forge clone, naming the `security`-labelled issue as the path. F1's plugin task
  already updates `paad-policy.md`. Coordinated release groups
  (`lib/release_groups/record.py`, `write.py`) are declared GitHub-only, and
  `vrg-release-group` refuses in a forge clone: a coordinated release spans orgs that
  have not moved (§7.8), and releases are the human's (§7.7).
- **C1 impact.** None before C1. The refusals are in F1, so no finding is recorded on
  GitHub after step 7.
- **Risk.** A forge issue is private to the sealed forge (§7.3) but readable by every
  forge account, and the details sit in the issue. This is §7.3's accepted trade, not
  new here.

## 8. Left to the builder

- The format of the link graph file and where in vergil-tooling the cutover
  tools and the issue client live.
- The migration account's name, and the throwaway org's name and how it is
  cleaned up after the trial.
- How the Node image is pinned.
- The order of fixes within each fix-forward step, and which dropped pieces
  turn out to be needed.
