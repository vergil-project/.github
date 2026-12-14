# Move vergil-project to Forgejo — design

- **Epic:** vergil-project/.github#2172
- **Planning issue:** vergil-project/.github#2171 (review history is in its comments)
- **Status:** draft

## 1. Intent

Move every `vergil-project` repo off GitHub and onto the local Forgejo that
epic vergil-project/.github#1996 built, in a single cutover day, and from then
on run Vergil for this org on Forgejo only. After the cutover, repair what
breaks in place, natively on Forgejo, until every repo runs the full loop
there: issue → PR → CI → auto-merge → a release the human runs. Each repo's
docs site is then published from the forge to an internal git-pages server.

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
Forgejo v17.0.2 and Forgejo Runner v13.3.0 docs and source.

### 3.1 The migration

- Forgejo's built-in GitHub migration imports issues (open and closed),
  comments, labels, milestones, PRs with their reviews, releases and
  reactions, and **keeps issue and PR numbers**. Git history comes over whole.
- It does **not** import timeline events, edit history, **sub-issue links** or
  GitHub's issue dependencies.
- A migration always creates a new repo. It needs outbound access to
  `api.github.com`.

### 3.2 Issues on Forgejo

- There are **no sub-issues** in v17.
- **Issue dependencies** exist ("depends on" / "blocks"), across repos and
  orgs, with no count limit, and they are enforced: **an issue with open
  blockers cannot be closed** (the API returns 412).
- Exclusive scoped labels give server-enforced single-value state.
- Close keywords work across repos, and a PR merged into any base branch,
  `develop` included, closes the issues it references (code; observed
  behaviour unconfirmed).

### 3.3 Actions and publishing

- Cross-repo reusable workflows and actions need a public owner and repo. Our
  instance today has `FORCE_PRIVATE` and a private org.
- Node-based actions need Node in the job image; `debian:bookworm` has none.
- There is no Pages feature in v17, and none on Forgejo's roadmap. The
  community's answer is **git-pages**, a separate static-site server for any
  forge, which Codeberg's Pages service moved to in December 2025. It takes a
  site as a branch to clone or as an uploaded archive, checks the uploader's
  push rights against the forge's API, and refuses anything no rule allows.
  Forgejo 18.0 adds a git-pages webhook for public repos; on any version an
  Actions job can upload a site directly.
- The fleet's docs sites are built by MkDocs in CI; GitHub Pages only serves
  the built HTML. Forgejo renders a repo's markdown in its browser, as GitHub
  does.

### 3.4 The size of the tracking data

At the time of planning: 390 open issues and more than a thousand closed
issues in `vergil-project`; 179 epics, 32 of them open; and one open proxy
epic, vergil-project/.github#1443, whose primary epic is in another org.

### 3.5 The code

The forge-independent core (validation, containers, toolchains, VMs,
worktrees) is reused as is. The forge layer, everything that talks to GitHub,
is rebuilt for Forgejo, keeping only what is worth keeping. `lib/github.py` is
one choke point but no abstraction: its interface is GitHub-shaped, so a
Forgejo client cannot sit behind it.

## 4. Goals

1. One cutover day moves every `vergil-project` repo to Forgejo, keeping issue
   and PR numbers.
2. Every sub-issue link and every `Blocked-by:` relationship that exists on
   GitHub on the cutover day exists on Forgejo after it, open and closed
   issues alike, checked against a captured record.
3. Issue management works on Forgejo on the first day after the cutover.
4. Every `vergil-project` repo then runs the full loop on Forgejo: issue → PR
   → CI → auto-merge → a release the human runs.
5. The disaster-recovery drill has passed: the forge can be rebuilt from a
   backup.
6. The cutover tools are checked in and can be run again for the next org.
7. Every `vergil-project` docs site is published from Forgejo to git-pages on
   the services VM, readable by the owner and the agents.

## 5. Non-goals

- **The rest of the tracking model:** queues, progress-comment markers,
  rulings, the trust layer and the epic skills' redesign. A separate epic.
  This epic settles only how parent/child and blocked-by look on Forgejo.
- **Moving the other orgs.** Each is its own epic (moved, or deleted).
- **Public publishing, the package index and the container registry.**
  Publishing docs to the public (through GitHub Pages, §7.7), moving the
  apt/dnf package index off GitHub Pages, and moving images off GHCR are a
  separate epic.
- **Removing the GitHub code path.** It stays until the last org has moved,
  then goes in its own epic.
- **An agent release identity.** Releases stay with the human.
- **Polish on the cutover tools.** They are dependable at their one job, with
  no user documentation, and are removed with the GitHub path.

## 6. Anti-goals

- **Losing a link.** A cutover after which any epic shows fewer tasks, or any
  task fewer blockers, than it had on GitHub is a failure, even if every repo
  moved.
- **A day one where no one can work with issues.**
- **Porting GitHub workarounds.** Rebuilding continuation epics, proxy epics,
  the trust layer or the retry machinery on Forgejo because they existed on
  GitHub.
- **Accepting what happens to work.** Each piece is made Forgejo-native
  rather than left running on a compatibility shim.

## 7. Design

```mermaid
flowchart LR
  subgraph GH["GitHub (frozen after the cutover)"]
    ghrepos["vergil-project repos<br/>issues, PRs, releases"]
    ghpages["Pages: docs sites,<br/>package index (frozen)"]
  end
  subgraph MAC["Owner's Mac"]
    subgraph SVC["vergil-services VM"]
      fj["Forgejo 17<br/>vergil-project org"]
      runner["forgejo-runner<br/>Node label image"]
      pages["git-pages<br/>internal docs sites"]
    end
    subgraph VMS["vergil-vm identity VMs"]
      agent["agent and user sessions"]
    end
    backup["backup and restore<br/>(DR drill)"]
  end
  subgraph TOOL["vergil-tooling and plugin"]
    core["core: validate, containers,<br/>toolchains, VMs, worktrees"]
    forge["forge layer: issues, PRs,<br/>CI, release"]
    cut["cutover tools: capture,<br/>replay, verify"]
  end
  ghrepos -- "built-in migration<br/>keeps numbers" --> fj
  cut -- "link graph file" --> fj
  fj -. "push mirrors" .-> ghrepos
  fj --> runner
  runner -- "MkDocs build,<br/>site upload" --> pages
  agent --> fj
  agent -. "reads docs" .-> pages
  core --> agent
  forge -. "rebuilt Forgejo-native" .-> fj
  fj -. "dump" .-> backup
```

### 7.1 Approaches considered

**How the move happens.**

- **A one-day cutover, then fix forward (chosen).** Freeze, migrate every repo
  at once, then repair in place. The tooling never has to be built to speak
  both forges for `vergil-project`.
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

- **A readiness gate (chosen).** The day is set once a trial migration passes
  (§7.4).
- *A fixed date.* Rejected: it risks a day one where no one can work with
  issues.

### 7.2 Links on Forgejo

GitHub's two relationships become Forgejo issue dependencies:

- **Parent/child:** the epic *depends on* each of its tasks. Forgejo then
  refuses to close an epic while any task is open, which is the existing
  rollup rule enforced by the server.
- **Ordering:** a task that is blocked by another *depends on* it, standing for
  a `Blocked-by:` line.
- The two are told apart by the `epic` label on the dependent issue: a
  dependency of an epic is membership, a dependency of anything else is
  ordering.

The GitHub-only structures collapse:

- A **continuation epic's** tasks become tasks of its chain's head epic, and
  the continuation itself is closed as not planned on Forgejo.
- A **cross-org link** (the proxy epic #1443, or any link to an issue in an
  org that has not moved) cannot be replayed. Replay reports each one instead
  of guessing, and the human decides it: most often by finishing or dropping
  the work before the cutover.

### 7.3 The cutover tools

Checked into vergil-tooling, where they can use the existing GitHub client,
and removed with the GitHub path. Each takes an org as input, so the same
tools serve every later org.

- **Capture** reads the whole sub-issue graph of an org on GitHub (every
  epic, open and closed, continuation chains included) and every
  `Blocked-by:` line, and writes it to a file committed in git. The file is
  also the permanent record of the relationships.
- **Replay** reads that file and writes each link onto the matching Forgejo
  issue as §7.2 says. It is safe to run again: a link already there is left
  alone.
- **Verify** compares the links on Forgejo with the file and reports every
  difference, and every link replay could not place.

### 7.4 Prep, on GitHub

Normal work continues on GitHub while prep runs.

- **Forge settings:** the `vergil-project` org and its repos public inside
  the sealed instance (`REQUIRE_SIGNIN_VIEW` stays on), which reverses
  epic #1996 §5.1's `FORCE_PRIVATE` and private org; the runner label mapped
  to a pinned Node image; and outbound access to `api.github.com` for the
  migration. V1's unauthenticated-read check is rerun.
- **The cutover tools** (§7.3).
- **A minimal Forgejo issue client** in vergil-tooling, built on Forgejo's API
  rather than shaped like `gh`: read, file, comment, label, close, and add or
  remove dependencies.
- **The hook guard chooses the forge by where a repo lives,** and a hand-run
  path installs tooling, plugin and VM fixes from the forge, so a broken
  release path never strands the fixes.
- **The Actions spike** on the playground repo answers the open questions in
  the research (cross-repo workflows on a public org, action resolution, the
  Node image, artifacts, statuses, and a site upload to git-pages) and decides whether a shared-workflow repo
  exists and what it is called.
- **The disaster-recovery drill's design:** what is backed up, where, and how
  a restore is proven.
- **git-pages deployed on the services VM** by vergil-services, ready to
  receive sites. Its upload rule lets only the forge's own Actions jobs
  publish a repo's site.
- **The trial migration**, which is the gate. Migrate the repos into a
  throwaway org on the same Forgejo, run replay and verify on the copy, and
  use the issue client against it. The gate passes when verify reports no
  difference and the client can read, file and link issues on the copy. Once
  it passes, the human sets the day.

### 7.5 Cutover day

1. **Freeze:** no open branches or PRs, in-flight work wrapped up. Open issues
   stay open; they migrate.
2. **Capture** the final link graph and commit it.
3. **Migrate** every `vergil-project` repo with the built-in migration.
4. **Replay** the links and **verify** them against the file. A difference
   stops the day until it is resolved.
5. **GitHub:** Actions turned off on every repo, and a Forgejo push mirror
   for each repo sends forge work back to GitHub as a stopgap safety net.

Branch protection on `main` and the human/agent account split stay on
throughout. Required checks and most security checks start off, and come back
as their tasks land.

### 7.6 Fix forward, on Forgejo

In order, each piece rebuilt Forgejo-native:

1. **Issues:** the issue client from prep, now the working path for the
   fleet's work.
2. **Git auth** and `vrg-git` against the forge.
3. **PR submission** with auto-merge (`merge_when_checks_succeed`).
4. **A minimal CI:** a `pull_request` workflow running `vrg-validate` in the
   Vergil image, with required checks turned back on.
5. **The human release path:** tags and releases on the forge, run by the
   human.
6. **Docs publishing:** each repo's docs workflow builds its MkDocs site and
   uploads it to git-pages from a Forgejo Actions job.

The **disaster-recovery drill** runs as early in this phase as it can, in
parallel with the rest. The GitHub safety net is a stopgap; leaving the cloud
means owning data integrity in full.

**Keep, redesign or drop defaults to drop.** The Forgejo path rebuilds only
what the loop above needs. The inventory's large-simplification categories
(the trust layer, retry machinery, GitHub-limit workarounds, GitHub-only
features, repo governance) are left off the Forgejo side unless a fix-forward
task shows a need, and that call is made in the task.

### 7.7 Publishing: local engine, public shop window

**Inside, the docs are for the owner and the agents.** The docs sites move to
git-pages on the services VM (§7.6), where each is current again once
fix-forward step 6 lands; until then the frozen GitHub Pages copies are the
readable docs, as they were on the cutover day. Nothing is exposed from the
owner's infrastructure to the internet.

**Outside, GitHub stays the public face, later.** The long-term model is that
everything is made locally, and GitHub receives finished work: code through
the push mirrors, and public docs served by GitHub Pages. GitHub Pages can
serve a site from a branch with no GitHub Actions, so a branch of built HTML
carried by a push mirror is one way to feed it from the same local build. The
public publishing epic designs that.

**In between, GitHub is stale, by choice.** With GitHub Actions off, the
GitHub Pages docs sites and the apt/dnf package index stay as they were on the
cutover day, and releases do not reach GitHub. No one outside reads them until
the owner says so, so the staleness is accepted for the months of the move.

### 7.8 GitHub during the transition

The other orgs stay on GitHub with today's tooling, frozen, until their own
moves. New work happens only on Forgejo. The GitHub code path stays in the
tooling until the last org has moved.

### 7.9 Done

The epic is done when every `vergil-project` repo runs the full loop on
Forgejo, its docs are published to git-pages, the disaster-recovery drill has
passed, and the cutover tools are ready to run for the next org.

## 8. Left to the builder

- The format of the link graph file and where in vergil-tooling the cutover
  tools and the issue client live.
- git-pages' hostnames, storage and TLS on the services VM, and how a
  versioned docs site's layout maps onto it.
- The throwaway org's name and how it is cleaned up after the trial.
- How the Node image is pinned, and the push mirrors' settings.
- The backup mechanism the drill uses (`forgejo dump`, database dumps, or
  both), within the drill's design task.
- The order of fixes within each fix-forward step, and which dropped pieces
  turn out to be needed.
