# Cut CI/CD gate cost — design

- **Epic:** vergil-project/.github#2143
- **Planning issue:** vergil-project/.github#2142 (review history is in its comments)
- **Status:** superseded by vergil-project/.github#1492

> **Shelved before implementation.** This design was not built on GitHub
> Actions: the fleet is moving to Forgejo, and building the layout first on
> GitHub would mean doing the cutover twice. It is kept as input to the
> Forgejo Actions CI work (vergil-project/.github#1492). Its measured
> baseline and its layout rules are platform-neutral; its release order,
> ruleset mechanics and caller list are specific to GitHub and to the fleet
> as of 2026-12. The two platform-neutral test-suite changes are tracked as
> vergil-project/vergil-tooling#5854 and
> vergil-project/vergil-tooling#5855.

## 1. Intent

Cut the wall-clock time and runner time of the fleet's CI/CD gates without
lowering their coverage or security bars. The work is a refactor of the shared
CI/CD layout in `vergil-actions` on GitHub Actions, and of the parts of
`vergil-tooling` that generate the callers and the rulesets. It also removes
the CI evidence archival system, which costs jobs, artifacts and tooling on
every run and has no consumer. Its shape should move to Forgejo Actions later
as an incremental change, not a rebuild.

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

The CI evidence system (each gate uploads a `ci-evidence-<gate>` artifact, a
`<gate> / evidence` job asserts it, and the release harvests, attests and
attaches a bundle of them) was built for audits that nobody runs. It adds a
job and artifact steps to every gate workflow, a release-time gate, and a set
of name-keyed tables in the tooling that every change to the check names must
keep in step.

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
    EV["evidence actions<br/>(removed)"]
  end

  subgraph tooling["vergil-tooling"]
    GEN["vrg-github-repo-init:<br/>ci.yml template"]
    RS["vrg-github-repo-config:<br/>required checks"]
    TS["test suite<br/>(retry backoff sleeps)"]
    CE["vrg-ci-evidence and the<br/>evidence-gate tables (removed)"]
  end

  subgraph images["vergil-containers"]
    BASE["base"]
    LANG["python, rust, ts-node, ...<br/>(FROM base)"]
    PKG["pkg-ubuntu, pkg-rhel"]
    CI["ci-images.yml<br/>(evidence job removed)"]
  end

  RUN["Runner: GitHub-hosted today,<br/>Forgejo self-hosted later.<br/>Each job: fresh VM, image pull, checkout"]

  VT & FX & OT --> actions
  GEN -. generates .-> callers
  RS -. requires checks of .-> actions
  Q & T & A & V --> LANG
  S & D --> BASE
  P --> PKG
  CD --> BASE & LANG & PKG
  CD -. harvested .-> CE
  BASE --> LANG
  actions --> RUN
  TS -. critical path .-> T
```

Four repos change: `vergil-actions` (the reusable workflows and composite
actions, and the removal of the evidence actions and the release's evidence
steps), `vergil-tooling` (the `ci.yml` template, the ruleset's required
checks, the CI-gate producibility cross-check, the removal of
`vrg-ci-evidence` and the evidence-gate tables, and the test suite),
`vergil-containers` (its `ci-images.yml` loses its evidence job; its images
stay as they are), and the callers, which pick up the change through the
managed-file sync.

## 4. Goals, non-goals and anti-goals

**Goals.**

- Lower CI and CD wall-clock time and runner time across the whole fleet.
- About 3 min median CI wall-clock on `vergil-tooling`, from 6.0 min. This is
  an aim, not a hard requirement.
- Remove the CI evidence archival system, producers and consumers alike.
- Measure the effect after each phase, on `vergil-tooling` and a sample of
  the fixtures.

**Non-goals.**

- Porting the CI/CD layout to Forgejo.
- Changing the packaging images or the packaging jobs, beyond running them in
  parallel with the gates. Packaging stays: the capability is still wanted.
- Cutting gates. Semgrep stays, and so do the per-PR package install-tests.
- Holding full gate coverage during the rollout (section 5).

**Anti-goals** (failures even if the gates get faster).

- Losing a gate's own report: its log, its job summary or its SARIF upload.
- Any drop in coverage or in the security bar once the rollout is done.
- A core design that depends on a mechanism only GitHub has, which would
  turn the Forgejo move into a rebuild.

## 5. Constraints

- The required status checks are set by `vrg-github-repo-config`: mostly
  per-workflow evidence totals, plus some per-gate checks and the GHAS `Trivy`
  check (section 7.2 lists them all). Changing them is a change to the
  tooling's ruleset, released together with the `vergil-actions` release that
  emits the new names.
- The CI-gate producibility cross-check (`_reusable_pr_contexts`, with
  `_PRODUCIBLE_GATE_CATALOG`) lists the contexts each reusable workflow emits,
  and changes with the check names.
- Each caller's `ci.yml` is a thin caller generated by `vrg-github-repo-init`
  and kept in step by the managed-file sync. Callers move to a new layout by
  a template change and a sync, not by hand.
- Callers pin the reusable workflows by release line (`@v2.1`), so a change to
  the job layout reaches them only through a `vergil-actions` release.
- A temporary gap in the gates during the rollout is acceptable: a window in
  which a repo requires fewer checks than it runs, or merges with a check
  missing, while the ruleset and the workflows change in turn. The plan
  sequences the cut-over; no transition mechanism is built for it.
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

**Chosen: C**, delivered as B, then a measurement, then A as a follow-up
(section 7.4). Forgejo ships a container registry, and a self-hosted runner
that keeps images cached makes the reused image nearly free there (a
judgment, to be checked during the Forgejo work).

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
- **CD duplicates.** CD builds the docs site once, runs its nav check on that
  build, and publishes only if the check passes: the build and the push are
  separate steps, so nothing is published before the check. It also runs
  `docs / report` without a container.

### 7.2 Phase 2: fewer jobs, no evidence

**Removing the CI evidence system.** Every part of it goes:

- in `vergil-actions`, each gate workflow's `evidence` job and its
  `ci-evidence-<gate>` artifact uploads, the `actions/ci/evidence/` actions,
  and `cd-release`'s evidence gate and attach steps;
- in `vergil-containers`, the `evidence` job of `ci-images.yml`;
- in `vergil-tooling`, `vrg-ci-evidence`, its library, the evidence-gate
  tables in `github_config.py` (`classify_evidence_gate` and the tables it
  reads, `_EVIDENCE_GATE_ORDER`, `_MATRIXED_EVIDENCE_GATES`) and every caller
  of them, and the CI evidence convention guide and the docs that point to it.
  One part of the library is not about evidence and stays:
  `select_passed_attempt`, with what it needs, moves to a module of its own,
  and the release's `confirm-main` recovery check (`_check_release_ci`) keeps
  its behaviour of refusing to rerun a failed release run unless the release
  PR's head has a CI attempt that passed.

A release is then gated by the required checks on its release PR, as every
merge already is. Each gate keeps its own report: its log, its job summary
and, for the scanners, its SARIF upload.

**The new layout.** A new reusable CI layout in `vergil-actions` with these
jobs:

- **`resolve`.** Replaces the per-workflow `matrix`, `setup` and
  `container-prefix` jobs: it resolves the version matrix, the image and every
  output the other jobs need, once. It also decides the release back-merge
  skip (below).
- **`checks`.** A matrix over the repo's supported versions, one leg per
  version, each on that version's language image. Each leg runs the quick
  gates as separate steps, each producing its own report as today. The
  per-version gates (lint, typecheck, build and audit, as each language
  declares them) run on every leg. The repo-level gates (common, custom,
  design-guard and version-bump) and each language's run-once kinds (today
  C++ lint and audit, and TypeScript lint, audit and typecheck) run on the
  primary version's leg only. Which gate runs per version is as the current
  workflows define it. A single-version repo has one leg. Within a leg, every
  step runs whatever an earlier step did, each gate's result is recorded,
  and the leg fails at the end if any gate failed, so every gate reports on
  every run. A leg has one checkout, of the PR's merge ref, and every gate in
  it reads that, design-guard included. Design-guard reads the head today;
  on the merge ref it differs only when `develop` has changed the same epic's
  spec or plan since the PR branched, which the epic workflow does not do
  (one session makes an epic's design changes), and then it fails closed.
- **`security`.** Runs semgrep, on the language image (built from `base`, so
  the `base` image is no longer pulled for it). It installs its tooling as
  semgrep's job does today. In `vergil-tooling`, that install is the PR's
  own code, so the PR's version of the scan and SARIF-filter commands runs in
  the job that judges it; this is an accepted risk.
- **`trivy`.** Stays its own job on the bare runner, as today, with its
  SARIF upload.
- **`test`.** The unit tests, a matrix over the supported versions as today,
  still a job of its own because it is the critical path.
- **`docs`.** The docs build, on the language image.
- **Packaging** keeps its jobs and images, and runs in parallel with the
  gates.

**Stable required checks.** A required check never names a matrix leg or
any other job whose name or number varies by repo, by version or by PR.
Every matrixed or variable gate (`checks`, `test`, the packaging jobs and the
image build jobs of `ci-images.yml`) has a stable aggregate job, with no
artifact, that is the gate's required check. A required check never passes
because a job it depends on failed or was skipped: each required job,
aggregate or single (`security`, `docs`), runs whatever its upstream jobs
did, and fails unless each of them succeeded or was skipped for a stated
reason (no images selected, the release back-merge skip).

The required checks change as follows. Each check is required today only
where the condition holds; the new layout keeps the same conditions.

| Required today | Condition | In the new layout |
|---|---|---|
| `quality / evidence` | always | the `checks` aggregate |
| `audit / evidence` | the language has a dependency audit | the `checks` aggregate (the legs' audit step) |
| `version / version-bump` | the repo releases | the `checks` aggregate (the primary leg's version-bump step) |
| `security / semgrep` | always | the `security` job |
| `security / trivy` | always | the `trivy` job, unchanged |
| GHAS `Trivy` | always | kept, unchanged |
| `docs / docs` | the repo publishes docs | the `docs` job |
| `test / evidence` | the language has unit tests | the `test` aggregate |
| `test / integration / <v>` | integration tests are enabled | unchanged |
| `package / evidence` | the repo packages | the packaging aggregate |
| `images / evidence` | the repo builds PR images (`vergil-containers`) | the image build aggregate of `ci-images.yml` |

The new check names are the builder's call. The producibility cross-check
lists the contexts the new workflows emit.

**Skip release back-merge CI on a tested tree plus the version bump.** A
`release/post-*` PR whose head is a tree that has already passed CI plus
exactly the next-version bump (a diff that touches only the version files, in
the form the release tooling's bump writes) skips the gates. `resolve`
decides the skip, and every required check is still produced, the GHAS
`Trivy` check included. Any other difference runs the full CI. The check is
exact, so nothing untested passes.

**Releases.** The callers pin `@v2.1`, so the change ships in this order:

1. A `vergil-actions` release adds the new layout beside the old reusable
   workflows and removes `cd-release`'s evidence gate and attach steps. The
   old workflows and the `actions/ci/evidence/` actions stay, so every
   caller that has not synced keeps working.
2. A `vergil-tooling` release: the ruleset's required checks, the `ci.yml`
   template, the cross-check and the evidence removal.
3. Each repo's ruleset change and managed-file sync, in the order the plan
   gives.
4. Once every caller has synced, a `vergil-actions` release removes the old
   reusable workflows, their evidence jobs and `actions/ci/evidence/`,
   together with the `vergil-containers` change that removes the `evidence`
   job of `ci-images.yml`.

No other release runs while these releases are in progress. CD (`cd-docs`,
`cd-release`) gets the same treatment where it has the same pattern.

### 7.3 Measurement

Before phase 1 lands, take the baseline: the planning issue's profiling (CI
and CD wall-clock and runner time per run, by bucket) on runs after
2026-12-09, on `vergil-tooling` and on a sample of the fixtures. After phase
1 and again after phase 2, rerun the same profiling and compare it with that
baseline, so each phase's effect is known on its own. Record all three in
the epic. The result decides how much phase 3 is worth and where it should
focus.

### 7.4 Phase 3: the reused CI image (a follow-up)

Phase 3 is not built in this epic. Once the phase 2 measurement is recorded,
a follow-on task opens a phase 3 epic, or records that it is not worth doing.
This section is the direction that epic starts from:

- The image is the language image plus released `vergil-tooling` plus the
  project's third-party dependencies, tagged by a key that covers every
  input that affects its build. A project's own code is never in the image:
  every job installs the repo's own package from the PR checkout, so
  `vergil-tooling` tests its PR's code and still reuses the image.
- Only trusted content builds it: a push to `develop` or `main` builds and
  pushes the image for its key when none exists. A PR run never builds or
  pushes one, and needs no registry write access.
- `resolve` looks up the image for the run's key. When it exists, `checks`,
  `test` and `docs` run in it and skip installing the dependencies. When it
  does not (a PR that changes a lockfile, or a PR from a fork), the jobs
  install inside themselves, as today.
- Old tags are removed by a retention cleanup.

## 8. Left to the builder

- The order of the steps inside `checks`.
- The new reusable workflow's name and the new check names.
- The order of the repos in the ruleset change and the fleet sync (step 3 of
  the release order in section 7.2).
- The per-test durations budget's value.
