# Bootstrap the Henocles infrastructure — design

- **Epic:** vergil-project/.github#1965
- **Planning issue:** vergil-project/.github#1964 (review history is in its comments)
- **Status:** draft, in design review

## 1. Intent

Give Henocles, Vergil's successor, a home on GitHub that Vergil manages
exactly as it manages `vergil-project`, so that the design of Henocles can
begin. Along the way, turn the rarely performed job of adding an org to Vergil
into a written procedure.

This epic is the first of a series. It creates the `henocles` org with the two
repos every Vergil org needs, and its closing tasks start the next two epics:
the Henocles architecture and roadmap (vergil-project/.github#1967) and the Mac
Studio integration (vergil-project/.github#1968).

## 2. Why

Henocles is built from scratch rather than ported from Vergil (the planning
issue holds the reasoning). Vergil builds it. The owner's plan for the build
has three phases:

1. **On GitHub, under Vergil.** The Henocles source starts in GitHub repos,
   managed with Vergil's tooling, epics and PRs, exactly as Vergil is today.
   Early on, the work is mostly design and architecture.
2. **Forgejo, built locally.** Henocles's local Forgejo is developed on the
   MacBook Pro without waiting for the Mac Studio (expected around February
   2027). The Mac Studio then becomes the normal home of the compute-heavy
   services.
3. **The cutover.** Once Henocles can manage code on Forgejo, Vergil's
   functionality is rebuilt there, and the Henocles source moves from GitHub
   into Forgejo. A public copy stays on GitHub for sharing.

Phase 1 needs an org to work in, and nothing more: that is this epic. Phases 2
and 3 are designed by #1967.

The last org was added to Vergil months ago, and its record
(`vergil-tooling/docs/plans/completed/2026-05-11-org-governance-setup.md`) is
mostly superseded: it predates the GitHub App identities and the trusted
authors configuration. The current steps are spread over three site guides
(`account-setup`, `identity-architecture` and `consuming-repo-setup`), and no
page says, in order, how to add an org. Doing it once more without writing it
down would leave the next org as hard as this one.

## 3. Goals

1. **The `henocles` org exists and is a Vergil org.** The owner's existing
   user and audit Apps are installed on it, its `henocles-automation` App
   exists with the full permission set the vergil-actions configuration
   reference gives for an org automation App
   (<https://vergil-project.github.io/vergil-actions/latest/configuration/>,
   which `identity-architecture` defers to), checked against the live
   `vergil-project-automation` App's permissions, the trusted-authors
   configuration carries an
   `[orgs.henocles]` stanza, `vrg-trusted-authors publish` (no `--org`) has
   republished every Vergil org's copy, `vrg-vm update --all` has delivered
   the new configuration to the VMs, and `vrg-trusted-authors check` is clean
   for every org. The org's settings match `vergil-project`'s.

   Every org's copy changes because each lists every org's automation App.
   That grants no trust: an org's App is trusted only for content in its own
   org's repos. The list is there for reading, so that a job in one org can
   judge content another org's App wrote, such as `vergil-project`'s epic
   jobs reading this epic's `henocles` proxy. A VM without the new
   configuration refuses `henocles` as not a Vergil org.
2. **`henocles/.github` exists and is onboarded.** It carries the
   documentation profile of `consuming-repo-setup`, CI, a `CLAUDE.md`, and an
   org profile README that explains the name: Ἑνοκλῆς, "glory of the One", a
   play on N=1, drawn from `name-research.md` in this epic's directory. It is
   the org's epic home, with its intake, planning, deferred and ad-hoc queue
   epics, so the Henocles epics that follow home there. It carries the
   org-level workflows every active Vergil org's `.github` has: the daily epic
   sweep, which alone closes proxy epics, and the agent-merge audit job in
   `ops.yml` (section 6.3).
3. **`henocles/docs` exists and is onboarded** as an unpublished markdown
   repo (section 6.4), with a first page: the naming convention (section 6.2).
4. **A guide, "Adding an org to Vergil"**, is in vergil-tooling's site docs,
   written from this run. It gives the whole procedure in order, linking to
   the existing guides for the detail of each step, and marks which steps are
   human-run. It supersedes the 2026-05-11 org-governance design and plan
   (`docs/specs/2026-05-11-org-governance-design.md` and
   `docs/plans/completed/2026-05-11-org-governance-setup.md`), and both are
   marked superseded by it.
5. **The next two epics are started.** Two follow-on tasks run `epic-create`
   on the architecture and roadmap item (#1967, refiled into the `henocles`
   planning queue) and on the Mac Studio item (#1968), each in its home
   (section 6.6).

## 4. Non-goals

- **No Henocles code**, and no architecture: that is #1967.
- **No Forgejo**, local or otherwise: #1967.
- **No Mac Studio setup**, and no two-machine workflow: #1968.
- **No other repos.** `tooling`, `actions`, `containers`, `vm`, `packages` and
  the rest are created by the first epic that puts something in them. Adding
  a repo is routine; an empty one is upkeep with nothing in it.
- **No private repos.** Vergil supports only public repos
  (vergil-project/.github#1476). Private by default arrives with Forgejo.
- **No domains**, and no package-registry names. GitHub is Henocles's only
  public presence; the owner sees no benefit in domains, only cost and
  upkeep.
- **No `vrg-org-init` tool.** Adding an org is rare, and much of it (creating
  the org and an App, org settings) needs the web UI. A guide is worth more
  here than a script.

## 5. Anti-goals

- **An org that only looks set up.** A repo can exist with CI green and still
  fail the first time Vergil's tooling works in it: a missing trusted-authors
  stanza, an App not installed, a ruleset that refuses the agent, App keys
  missing from a repo's `automation` environment. Acceptance therefore needs
  both of these:
  - an ordinary task in a `henocles` repo going the whole Vergil route:
    issue, branch, PR, merge review, `vrg-submit-pr`, merge;
  - a PR in `henocles/.github` that changes an epic's design file passing
    the design guard (section 6.3);
  - the unattended jobs working, which a feature branch never exercises,
    since the `automation` environment withholds the App keys from it: a
    green scheduled `ops` run in each new repo, an epic roll-up close in
    `henocles/.github`, and clean runs of
    `vrg-trusted-authors app-secrets --org henocles` and
    `vrg-trusted-authors check --org henocles`.
- **A guide written after the fact.** The guide is written during the run,
  from what was done, so that the run checks it. A guide reconstructed from
  memory afterwards repeats the 2026-05-11 plan's fate.

## 6. Approach

The org is added by hand, following the existing guides, and the guide is
written as the steps are done. The approaches considered:

- **By hand from the scattered guides, no new guide.** Fastest, but the next
  org is as hard as this one. Rejected.
- **By hand, writing the guide as it goes.** Chosen: adding an org is rare
  work, so a checked written procedure is worth more than a tool.
- **A `vrg-org-init` tool.** Rejected as overkill for work done about twice a
  year, most of it through the web UI.

### 6.1 The org and its identities

Creating the org, registering the `henocles-automation` App, installing Apps
and changing org settings need the owner's identity: they are human-run
steps, and the plan marks them so. The org's settings are copied from
`vergil-project`'s current settings, read and recorded as part of the run
(base permissions, member privileges, Actions policy, and whatever else the
daily GitHub config audit checks), so the guide can list them.

The agent works in the org through the owner's existing `-vergil` Apps; no new
agent identity is created. The automation App follows the existing
`<org>-automation` convention. Its permissions come from the vergil-actions
configuration reference, not from `identity-architecture`, which names only
the few that matter to vergil-tooling. The run compares what it registers with
the live `vergil-project-automation` App; where the two disagree with the
reference, the documentation review corrects the reference.

### 6.2 The naming convention

Repos in `henocles` take short names: `henocles/.github`, `henocles/docs`,
later `henocles/tooling`, `henocles/actions` and so on. The `vergil-` prefix
and the `-project` org suffix existed only because the plain names were taken;
`henocles` is free, and only the owner clones these repos. Vergil clones to
`~/dev/projects/<owner>/<repo>`, so a short name stays unambiguous on disk.

Anything published to a shared namespace (crates, binaries, container images)
carries the `henocles-` prefix, because a registry has no org to scope it. A
package name is never derived from a repo name.

`actions` is the right name for the future workflow repo: Forgejo calls its CI
"Forgejo Actions". Its workflows are not designed to be compatible with GitHub
Actions, so they will need porting
(<https://forgejo.org/docs/latest/user/actions/overview/>); that is #1967's
concern.

### 6.3 `henocles/.github`

Created and onboarded as `consuming-repo-setup` describes for an org `.github`
repo (`vrg-github-repo-init`, the documentation profile, CI, `CLAUDE.md`, the
Claude Code settings and hook guard). Its queue epics are created as the other
Vergil orgs' were. Its profile README is short: what Henocles is, the name and
its meaning, and a pointer to #1964 for the reasoning.

The repo generator does not produce two workflows that every active Vergil
org's `.github` carries by hand: `epic-sweep.yml`, the daily sweep that closes
proxy epics (`vrg-epic-audit --close`), and the `agent-audit` job in
`ops.yml`. Without the sweep, this epic's `henocles` proxy and every later one
never close; without the audit, agent merges in `henocles` go unaudited. Both
are added, modelled on `mnemosys-project/.github`. They call reusable
workflows in `vergil-project/vergil-actions`, another org, where
`secrets: inherit` passes nothing, so the App keys (`APP_CLIENT_ID`,
`APP_PRIVATE_KEY`) are passed by name, as mnemosys does. The guide gives this
as a step of its own.

A third hand-made change is needed in `ci.yml`. The shared quality workflow
runs a design-guard job in every org `.github` repo that has an `epics/`
tree, and that job reads issues with the caller's token. The generator gives
the `quality` job no `permissions:` block, so it is given
`permissions: contents: read, issues: read`, as `vergil-project/.github`'s
`ci.yml` has. Without it, every PR in `henocles/.github` that changes an
epic's spec or plan fails the guard, starting soon after #1967's docs PR
creates the `epics/` tree. The guide gives this as a step too, and acceptance
includes a PR in `henocles/.github` that changes a design file and passes the
design guard.

### 6.4 `henocles/docs`

Created and onboarded the same way, with the documentation profile and
`[publish].docs = false`: plain markdown, with no MkDocs site, `cd.yml` or
GitHub Pages. Unlike the other orgs' `docs` repos, which publish a site, it
will hold mostly design and architecture documents at first, and a site
would be GitHub-specific upkeep for a stack that moves to Forgejo. Switching
publishing on later is a profile change. Its first page is the naming
convention.

### 6.5 Cross-org tasks

This epic homes in `vergil-project/.github`. Its tasks whose PRs land in a
`henocles` repo are filed under a proxy epic in `henocles/.github`, as Vergil
requires for work in another org. That proxy can exist only once
`henocles/.github` does, so creating `henocles/.github` is itself a task that
lands no PR in a repo that does not yet exist: the plan works out the order.

### 6.6 The follow-on tasks

Two tasks, one for #1967 and one for #1968, each run `epic-create` on its
planning item. They are closed when that run's `docs-pr` stage hands off.
`epic-create` works only on a planning issue in the target org's own
planning queue, and creates the epic in that org's `.github`, so each item's
home is fixed here:

- **The architecture and roadmap (#1967) homes in `henocles/.github`.**
  Henocles's founding design belongs in its own org. Once `henocles/.github`
  and its planning queue exist, the item is refiled there as a new planning
  issue carrying #1967's body and its owner's notes, and #1967 is closed
  with a pointer to it. The follow-on task is filed in `henocles/.github`,
  where its docs PR lands, under the proxy epic (section 6.5). Its run
  therefore cannot start until `henocles/.github` exists, so creating the org
  and that repo comes first in this epic.
- **The Mac Studio integration (#1968) stays in `vergil-project/.github`.**
  It concerns the owner's Vergil working environment. Its follow-on task is
  filed in `vergil-project/.github` and may run at any time.

### 6.7 The superseded June specs

The June 2026 forge specs in vergil-tooling
(`2026-06-08-forge-abstraction-strategy-design.md`,
`2026-06-13-vergil-forge-local-host-design.md` and
`2026-06-14-vergil-forge-observability-design.md`) assumed that Vergil would
be ported to Forgejo. The Henocles approach supersedes them. The documentation
review marks them superseded, pointing to #1964 and this epic; #1967 decides
what, if anything, it keeps from them.

## 7. Constraints

- **Public repos only** (#1476).
- **Owner-only steps are human-run**: creating the org, the automation App,
  App installs, org settings, setting the automation App's keys
  (`APP_CLIENT_ID`, `APP_PRIVATE_KEY`) in each new repo's `automation`
  environment (no existing guide gives this step, and
  `vrg-trusted-authors app-secrets` only checks it; the new guide gives it),
  and publishing org variables where the user
  agent lacks the permission (`vrg-trusted-authors publish` and `check` need
  the Variables permission the user mode does not hold).
- **Placement law**: each task is filed in the repo where its PR lands; the
  guide's PR lands in vergil-tooling.
- **Cross-org work goes through a proxy epic** (section 6.5).

## 8. Left to the builder

- The exact list of org settings to copy, read from `vergil-project`.
- The names and creation of `henocles/.github`'s queue epics, following how
  the other Vergil orgs' were made.
- The order of the proxy epic around the creation of `henocles/.github`.
- Which task carries the anti-goal's full-route check; the first ordinary
  task in a `henocles` repo may serve.
- The guide's place in the site's navigation.
