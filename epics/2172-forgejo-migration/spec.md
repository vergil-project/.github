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
Forgejo v17.0.2 and Forgejo Runner v13.3.0 docs and source. The cutover runs on
Forgejo v18 (§7.4), so each fact is checked again against v18 before the trial
migration.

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

- There are **no sub-issues** in v17.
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

- **The gate before real data** (#1996 §5.7): no repo makes the forge its
  canonical home until the owner has decided the services host's hosting
  model and a full disaster-recovery drill has passed.
- **The backup** (#1996 §5.6): a cold snapshot of the whole data disk, with
  backup, verify, restore and restore-test already built in vergil-services.
- **The v17 → v18 upgrade** (#1996 §5.6), a task of its own, snapshot first.
- **The network:** the forge has no route out, and Forgejo's front door is the
  only way in.
- **Branch and tag protection,** applied to each repo by a vergil-services
  script, with a check that a job cannot push to `main` or create a tag.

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
   and PR numbers.
2. Every sub-issue link and every ordering relationship, whether a
   `Blocked-by:` line or a native blocked-by link, that exists on GitHub on
   the cutover day exists on Forgejo after it, open and closed issues alike,
   checked against a captured record (§7.2 says how each one maps).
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
- **Moving the other orgs.** Each is its own epic (moved, or deleted).
- **Docs publishing.** Publishing the docs sites from the forge, internally
  and later to the public, is a separate epic. Until it lands, the GitHub
  Pages sites stay as they were on the cutover day.
- **The package index and the container registry.** Moving the apt/dnf
  package index off GitHub Pages and images off GHCR are a separate epic.
- **Removing the GitHub code path.** It stays until the last org has moved,
  then goes in its own epic.
- **An agent release identity.** Releases stay with the human.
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
- **Accepting what happens to work.** Each piece is made Forgejo-native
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
      fj["Forgejo 18<br/>vergil-project org"]
      runner["forgejo-runner<br/>Node label image"]
    end
    subgraph VMS["vergil-vm identity VMs"]
      agent["agent and user sessions"]
      release["human release path"]
    end
    backup["snapshot backup<br/>(DR drill before cutover)"]
  end
  subgraph TOOL["vergil-tooling and plugin"]
    core["core: validate, containers,<br/>toolchains, VMs, worktrees"]
    forge["forge layer: issues, PRs,<br/>CI, release"]
    cut["cutover tools: capture,<br/>replay, verify"]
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
- A sub-issue whose parent is neither an epic nor an archive is not replayed.
  Capture reports each one, and the human decides it; the decision is
  recorded in the link graph file.

The GitHub-only structures collapse:

- A **continuation epic's** tasks become tasks of its chain's head epic, and
  the continuation itself is closed as not planned on Forgejo.
- A **cross-org link** (the proxy epic #1443, or any link to an issue in an
  org that has not moved) cannot be replayed. Replay reports each one instead
  of guessing, and the human decides it, most often by finishing or dropping
  the work before the cutover. The decision is recorded in the link graph
  file.

### 7.3 The cutover tools

Checked into vergil-tooling, where they can use the existing GitHub client,
and removed with the GitHub path. Each takes an org as input, so the same
tools serve every later org.

- **Capture** reads the whole sub-issue graph of an org on GitHub (every
  epic, open and closed, continuation chains included), every `Blocked-by:`
  line and every native blocked-by link, and writes it to a file committed in
  git, with each edge's source. The file is also the permanent record of the
  relationships. Capture refuses to run while any task's membership comes
  only from a `Parent:` line in its body, with no native sub-issue link. Capture also lists every item the migration imports that
  holds authored text (issue and PR bodies, comments, reviews and review
  comments, and release notes) written by anyone other than the fleet's
  accounts (below), and every link that comes from such content.
- **Replay** reads that file and writes each link onto the matching Forgejo
  issue as §7.2 says. It is safe to run again: a link already there is left
  alone. It never replays a link from outside content that the human has not
  decided.
- **Verify** compares the links on Forgejo with the file as §7.2 maps it:
  continuation tasks under their head epic, and every link that could not be
  placed carrying a decision recorded in the file. It also checks that each
  edge reads on Forgejo as the kind §7.2 gives it, membership or ordering. It
  reports every difference, and any unplaceable link without a recorded
  decision is a difference. It also lists every such item the migration
  account holds whose original author is not one of the fleet's accounts;
  each one is a difference unless the human has decided it.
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

- **Forgejo v18:** the forge is upgraded to v18 before the trial migration,
  and the §3 facts are checked against it. If v18 slips, the cutover waits; it
  does not run on v17.
- **Forge settings:** the `vergil-project` org and its repos public inside
  the sealed instance (`REQUIRE_SIGNIN_VIEW` stays on), which reverses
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
  locked once the last repo has migrated.
- **The migration's outbound access:** the exact GitHub destinations the
  migration needs, opened for the migration only and closed once the last
  repo has migrated. The trial migration confirms the list.
- **The migration's GitHub credential:** each org's migration uses a token of
  its own, made for it: fine-grained, limited to that org, read-only and
  short-lived, revoked once that org's last repo has migrated. The trial
  checks whether Forgejo keeps the token after a migration; if it does, it is
  cleared before the first snapshot that follows. These steps are part of
  the repeatable procedure, run again for each org.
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
  with the repo. Its presence also turns off Forgejo's fallback to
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
- **The hosting-model decision,** recorded as #1996 §5.7 asks, including the
  move of the forge between Macs once it holds real data.
- **The disaster-recovery drill:** data deliberately damaged, then recovered
  end to end through #1996's snapshot and restore path, as #1996 §5.7
  defines it, with `restore` run from the Mac's clone of vergil-services and
  the forge stopped (§7.7).
- **The trial migration.** Migrate the repos into a throwaway org on the same
  Forgejo with the migration account, apply branch and tag protection, run
  replay, verify and fold advisories on the copy, and use the issue client, `vrg-git` and the
  PR create against it.

**The readiness gate** passes when the forge runs v18, the hosting-model
decision is recorded, the disaster-recovery drill has passed, and the trial
migration shows: verify reports no difference; the fleet's accounts are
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
   before Capture starts. Every issue and PR on GitHub is locked to new
   comments, so nothing is written there after Capture reads it. Last,
   `vrg-epic-audit --close` runs across the org, so every body-only `Parent:`
   link is made native.
2. **Capture** the final link graph and commit it.
3. **Migrate** every `vergil-project` repo with the built-in migration, run by
   the migration account.
4. **Protect:** apply #1996's branch and tag protection to every migrated
   repo, and rerun its check on each.
5. **Replay** the links and **verify** them against the file. A difference
   stops the day until it is resolved. A repo that has to be migrated again
   is deleted on the forge and taken through steps 3 to 5 alone. Only once
   verify is clean are the migration's outbound access closed, its GitHub
   credential revoked and the migration account locked.
6. **Fold advisories** onto the issues they track, then close each advisory
   on GitHub.
7. **GitHub:** issues turned off on every repo. The fleet's GitHub Apps are
   uninstalled from the `vergil-project` org, and the rulesets are replaced
   with one under which only the human may push, with force-pushes and tag
   deletion blocked, so the human release path can push to GitHub (§7.7).

From step 4, #1996's protection is on for `develop` and `main`, and the
human/agent account split stays on throughout. The required check is the
placeholder until the real CI replaces it (§7.6).

**Abort.** Until step 6, GitHub is still the source of truth, and the human
may abandon the day: step 1 is undone on GitHub (Actions back on, issues and
PRs unlocked), the org is deleted on the forge, and a new day is set once
the cause is fixed.

### 7.6 Fix forward, on Forgejo

In order, each piece rebuilt Forgejo-native:

1. **Issues:** the issue client from prep, now the working path for the
   fleet's work.
2. **Git auth** and `vrg-git` against the forge, hardened from the prep path.
3. **A minimal CI:** a `pull_request` workflow running `vrg-validate` in the
   Vergil image, which replaces the placeholder check as the required check.
   Until then, agents open PRs and the human merges each one by hand.
4. **PR submission** with auto-merge (`merge_when_checks_succeed`), turned on
   only once the real CI is the required check, never on the placeholder.
5. **The human release path:** tags and releases on the forge, run by the
   human, ending with a push of the released state to GitHub.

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

### 7.9 Done

The epic is done when every `vergil-project` repo runs the full loop on
Forgejo, and the cutover tools are ready to run for the next org.

**This criterion is deliberately loose.** What breaks after the cutover, and
in what order it has to be fixed, cannot be known in advance, so fix-forward
is reactive: each step's scope, the release path's included, is settled when
it is reached, not in this spec. While the tooling is being bootstrapped,
work may be done by hand, the tooling's own gates relaxed, and issue work,
this epic's own close included, done by hand or by hand-written scripts. The
server-side protection, the human/agent account split, and auto-merge only on
the real CI (§7.5, §7.6) stay on throughout.

## 8. Left to the builder

- The format of the link graph file and where in vergil-tooling the cutover
  tools and the issue client live.
- The migration account's name, and the throwaway org's name and how it is
  cleaned up after the trial.
- How the Node image is pinned.
- The order of fixes within each fix-forward step, and which dropped pieces
  turn out to be needed.
