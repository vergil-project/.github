# Cut CI/CD gate cost — design

- **Epic:** vergil-project/.github#2143
- **Planning issue:** vergil-project/.github#2142 (review history is in its comments)
- **Status:** approved

## 1. Intent

Cut the wall-clock time and runner time of the fleet's CI/CD gates without
lowering their coverage or security bars. The work is a refactor of the shared
CI/CD layout in `vergil-actions` on GitHub Actions, and of the parts of
`vergil-tooling` that generate the callers and the rulesets. Its shape should
move to Forgejo Actions later as an incremental change, not a rebuild.

## 2. Why

The human's biggest source of waiting today is the gates: CI on every PR, CD
on every push to `develop`, and releases. Work towards the Forgejo move is
itself gated by them. Every repo in the fleet calls the same reusable
workflows, so a fix made once applies to all of them.

The planning issue's measurements on `vergil-tooling` (200 CI runs and 100 CD
runs, 2026-11-28 to 2026-12-09) show where the time goes:

- CI takes a median 6.0 min wall-clock and about 22 runner-minutes across
  about 28 jobs per PR. Only 30% of that runner time is the checks
  themselves.
- Image pulls, paid again by each of about 11 container jobs (about 25 s
  each), are 25%. Other setup, evidence and glue steps are 24%. Full-history
  checkouts in docs, design-guard and version-bump are 15%.
- The unit-test job is the critical path, at about 5 of the 6 minutes. About
  13 failure-path tests sleep through the real retry backoff of
  `lib/retry.py` for 21–40 s each.
- Release back-merge PRs (`release/post-*`) are about 11% of all CI runner
  time, and rerun gates on content already tested apart from the version
  bump.
- CD's docs job builds the site a second time, only for its nav check.

These figures are the motivating snapshot. On 2026-12-09 mypy left the Python
typecheck gate and `vergil-tooling` moved to `dev` images, so every comparison
uses a fresh baseline taken before phase 1 lands (section 7.3).

`vergil-tooling` is the most complex caller, so it was the one profiled. The
same overheads apply to every caller in proportion to the jobs it runs.

## 3. Context

```mermaid
flowchart LR
  subgraph callers["Caller repos (16): thin ci.yml / cd.yml"]
    VT["vergil-tooling"]
    FX["6 fixtures"]
    OT[".github, docs, plugin, containers, vm,<br/>python, packages, services, actions"]
  end

  subgraph actions["vergil-actions: reusable workflows"]
    Q["ci-quality"]
    T["ci-test"]
    A["ci-audit"]
    S["ci-security"]
    D["ci-docs"]
    V["ci-version-bump"]
    P["ci-package"]
    CD["cd-release, cd-docs"]
  end

  subgraph tooling["vergil-tooling"]
    GEN["vrg-github-repo-init:<br/>ci.yml template"]
    RS["vrg-github-repo-config:<br/>required checks"]
    TS["test suite<br/>(retry backoff sleeps)"]
  end

  subgraph images["vergil-containers: images on GHCR"]
    BASE["base"]
    LANG["python, rust, ts-node, ...<br/>(FROM base)"]
    PKG["pkg-ubuntu, pkg-rhel"]
  end

  RUN["Runner: GitHub-hosted today,<br/>Forgejo self-hosted later.<br/>Each job: fresh VM, image pull, checkout"]

  VT & FX & OT --> actions
  GEN -. generates .-> callers
  RS -. requires checks of .-> actions
  Q & T & A & V --> LANG
  S & D --> BASE
  P --> PKG
  CD --> BASE & LANG & PKG
  BASE --> LANG
  actions --> RUN
  TS -. critical path .-> T
```

Three repos change: `vergil-actions` (the reusable workflows and composite
actions), `vergil-tooling` (the `ci.yml` template, the ruleset's required
checks, the release evidence harvester, the CI-gate producibility
cross-check, and the test suite), and the callers, which pick up the change through
the managed-file sync. `vergil-containers` keeps its images as they are.

## 4. Goals, non-goals and anti-goals

**Goals.**

- Lower CI and CD wall-clock time and runner time across the whole fleet.
- About 3 min median CI wall-clock on `vergil-tooling`, from 6.0 min. This is
  an aim, not a hard requirement.
- Measure the effect after each phase, on `vergil-tooling` and a sample of
  the fixtures.

**Non-goals.**

- Porting the CI/CD layout to Forgejo.
- Changing the packaging images or the packaging jobs, beyond running them in
  parallel with the gates. Packaging stays: the capability is still wanted.
- Cutting gates. Semgrep stays, and so do the per-PR package install-tests.

**Anti-goals** (failures even if the gates get faster).

- Losing a gate's own report or its evidence.
- Any drop in coverage or in the security bar.
- A core design that depends on a mechanism only GitHub has, which would
  turn the Forgejo move into a rebuild.

## 5. Constraints

- The required status checks are set by `vrg-github-repo-config`: mostly
  per-workflow evidence totals, plus some per-gate checks and the GHAS `Trivy`
  check (section 7.2 lists them all). Changing them is a change to the
  tooling's ruleset, released together with the `vergil-actions` release that
  emits the new names.
- Two more tooling consumers read the current layout. The release gate,
  `vrg-ci-evidence harvest`, works per gate: it finds each gate's
  `<gate> / evidence` job and downloads its `ci-evidence-<gate>` artifact. The
  CI-gate producibility cross-check (`_reusable_pr_contexts`) lists the
  contexts each reusable workflow emits.
- Each caller's `ci.yml` is a thin caller generated by `vrg-github-repo-init`
  and kept in step by the managed-file sync. Callers move to a new layout by
  a template change and a sync, not by hand.
- Callers pin the reusable workflows by release line (`@v2.1`), so a change to
  the job layout reaches them only through a `vergil-actions` release.
- The CI evidence design (`vergil-actions#836` and its successors) stays: each
  gate writes its own report, and the evidence is assembled from them.
- The repos are public. A fork's PR has no token that can write to the
  registry.
- `vergil-tooling` currently runs on `dev` container images, temporarily
  (`vergil-project/.github#2098`).

## 6. Approaches

Three approaches were weighed. Each carried the same quick wins (section 7.1).

| Approach | Trade-off |
|---|---|
| **A. A per-run CI image.** The first job builds the language image plus `vergil-tooling` plus the project's dependencies, keyed by a hash so most runs reuse it, and every gate job runs in it. | Removes the repeated installs and keeps every job and check as it is, but each job still pulls an image. Needs registry write access, a fork fallback and image cleanup. |
| **B. Fewer, merged jobs.** The quick gates become separate steps of one `checks` job; `test` and `docs` stay separate. | Cuts about 11 pulls and installs to about 3–4, needs no new infrastructure and matches how `vrg-validate` runs locally, but changes the required check names fleet-wide and shows a failure as a failed step rather than a red check per gate. |
| **C. Both: B first, then A's image under B's jobs.** | The fewest pulls and close to no setup per job, so wall-clock becomes mostly the test job. Carries both sets of costs, phased so the larger and simpler win lands first and is measured. |

**Chosen: C**, delivered as B, then a measurement, then A. Forgejo ships a
container registry, and a self-hosted runner that keeps images cached makes
the reused image nearly free there (a judgment, to be checked during the
Forgejo work).

## 7. Design

### 7.1 Phase 1: quick wins

Independent changes, each its own task.

- **No backoff sleeps in tests.** The test suite stops sleeping through the
  real retry backoff of `lib/retry.py`, for example by making the sleep
  injectable and stubbing it in tests. Tests of the backoff itself still
  check the delays it would use.
- **A per-test durations budget.** `vergil-tooling`'s own pytest
  configuration fails a test that runs past a budget, so slow tests cannot
  creep back in. A fleet-wide budget in the shared test gate is out of scope.
- **Shallower checkouts.** Version-bump needs only `origin/main` and the head;
  design-guard needs the merge base; docs staging reads tags and history; the
  CD docs deploy and the release need what they read. Each moves from
  `fetch-depth: 0` to a blobless clone (`filter: blob:none`) or a targeted
  fetch. The saving of each is measured before it is switched, since the
  `.git` of `vergil-tooling` is 766 MB.
- **CD duplicates.** CD runs its nav check on the site it deploys instead of
  building the site a second time for the check, and runs `docs / report`
  without a container.
- **Skip release back-merge CI on a tested tree plus the version bump.** A
  `release/post-*` PR whose head is a tree that has already passed CI plus
  exactly the next-version bump (a diff that touches only the version files,
  in the form the release tooling's bump writes) skips the gates. The skip
  path still produces every required check, the GHAS `Trivy` check included.
  Any other difference runs the full CI. The check is exact, so nothing
  untested passes.

### 7.2 Phase 2: fewer jobs

A new reusable CI layout in `vergil-actions` with these jobs:

- **`resolve`.** Replaces the per-workflow `matrix`, `setup` and
  `container-prefix` jobs: it resolves the version matrix, the image and every
  output the other jobs need, once.
- **`checks`.** Runs the quick gates as separate steps, each producing its own
  report as today: lint, typecheck, common, custom, build, audit,
  design-guard and version-bump. It runs on the language image. Every step
  runs whatever an earlier step did, each gate's result is recorded, and the
  job fails at the end if any gate failed, so every gate reports on every
  run.
- **`security`.** Runs semgrep, on the language image (built from `base`, so
  the `base` image is no longer pulled for it). It runs no repository code,
  so nothing from the PR runs in the same job as the scanner.
- **`trivy`.** Stays its own job on the bare runner, as today, with its
  SARIF upload.
- **`test`.** The unit tests, still a job of its own because it is the
  critical path.
- **`docs`.** The docs build, on the language image.
- **One evidence job,** which assembles the evidence from the jobs' reports.
  Reports produced within one job no longer need to be uploaded and
  downloaded to cross a job boundary.
- **Packaging** keeps its jobs and images, and runs in parallel with the
  gates.

A gate that must run on every language version (typecheck and unit tests in
some repos) keeps a matrix over versions; a run-once gate runs on the primary
version only. Which gates are which is the builder's call, from what the
current workflows do.

The required checks change as follows. Each check is required today only
where the condition holds; the new layout keeps the same conditions.

| Required today | Condition | In the new layout |
|---|---|---|
| `quality / evidence` | always | the evidence of `checks` |
| `audit / evidence` | the language has a dependency audit | the evidence of `checks` (its audit step) |
| `version / version-bump` | the repo releases | the evidence of `checks` (its version-bump step) |
| `security / semgrep` | always | the `security` job |
| `security / trivy` | always | the `trivy` job, unchanged |
| GHAS `Trivy` | always | kept, unchanged |
| `docs / docs` | the repo publishes docs | the `docs` job |
| `test / evidence` | the language has unit tests | the evidence of `test` |
| `test / integration / <v>` | integration tests are enabled | unchanged |
| `package / evidence` | the repo packages | unchanged |
| `images / evidence` | the repo builds PR images (`vergil-containers`) | unchanged |

The new check names are the builder's call. Two tooling consumers change
with them: `vrg-ci-evidence harvest` reads the evidence of the new layout,
and the producibility cross-check lists the contexts the new workflow emits.

The change ships as a `vergil-actions` release and a `vergil-tooling` release
(the ruleset's required checks, the `ci.yml` template, the harvester and the
cross-check), coordinated so no repo is left requiring checks that no longer
run, and then a fleet-wide managed-file sync. No other release runs while
these releases are in progress. CD (`cd-docs`, `cd-release`) gets the same
treatment where it has the same pattern.

### 7.3 Measurement

Before phase 1 lands, take the baseline: the planning issue's profiling (CI
and CD wall-clock and runner time per run, by bucket) on runs after
2026-12-09, on `vergil-tooling` and on a sample of the fixtures. After phase
2, rerun the same profiling and compare it with that baseline. Record both in
the epic. The result decides how much phase 3 is worth and where it should
focus.

### 7.4 Phase 3: the reused CI image

- The image is `language image + vergil-tooling + project dependencies`,
  tagged by a key that covers every input that affects its build.
- Only trusted content builds it: a push to `develop` or `main` builds and
  pushes the image for its key when none exists. A PR run never builds or
  pushes one, and needs no registry write access.
- `resolve` looks up the image for the run's key. When it exists, `checks`,
  `security`, `test` and `docs` run in it and skip installing
  `vergil-tooling` and the dependencies. When it does not (a PR that changes
  a lockfile, or a PR from a fork), the jobs install inside themselves, as
  today.
- Old tags are removed by a retention cleanup.

Then measure again, as in 7.3.

## 8. Left to the builder

- Which gates need every language version and which run once.
- The order of the steps inside `checks`.
- The new reusable workflow's name and the new check names.
- The registry namespace of the CI image, its key's format and its retention.
- The order of the coordinated releases and the fleet sync.
- The per-test durations budget's value.
