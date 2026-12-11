# ci-gate-cost: cut CI/CD gate cost — implementation plan

- **Epic:** vergil-project/.github#2143
- **Planning issue:** vergil-project/.github#2142 (review history is in its
  comments)
- **Status:** superseded by vergil-project/.github#1492

**Shelved before implementation.** None of these tasks was filed; see the
spec's note. Tasks 2 and 3 are tracked as
vergil-project/vergil-tooling#5854 and
vergil-project/vergil-tooling#5855.

> **For agentic workers:** each code task is one PR, run with
> `issue-implement`; each deployment task is run with `issue-deploy`, each
> validation task with `issue-validate`. Steps use checkbox (`- [ ]`)
> syntax for tracking.

**Goal:** the fleet's CI runs as one reusable workflow with a few merged
jobs, no CI evidence system exists anywhere, the quick wins of phase 1 are
in, and each phase's effect is measured against a fresh baseline.

**Architecture:** phase 1 (Tasks 2–6) lands the quick wins, measured before
(M0) and after (M1). Phase 2 follows the spec's release order (§7.2):
vergil-actions release A (Task 11) adds `ci-gates.yml` beside the old
workflows and drops `cd-release`'s evidence steps; the vergil-tooling
release (Task 16) removes the evidence system and switches the required
checks, keyed on the layout each repo's `ci.yml` uses; every caller then
moves to the new layout (Tasks 17a–18h) and the rulesets converge
(Task 19), while the dormant mq-rest-admin-project callers are pinned to
release A (Tasks 18i–18n); vergil-actions release B (Task 22) removes the old workflows and
the evidence actions and turns on the release back-merge skip. M2 measures
phase 2, and Task 25 decides phase 3.

**Tech Stack:** GitHub Actions reusable workflows and composite actions,
with framework-free Bash harnesses run with `yq` (vergil-actions); Python 3
and pytest (vergil-tooling); the Actions REST API through `vrg-gh`.

**Spec:** [`spec.md`](spec.md) in this directory. Section references (§7.2)
are to it.

## Global Constraints

- **The callers** are every repo whose `ci.yml` calls a `vergil-actions`
  CI workflow at `@v2.1`. Today that is 30 repos:
  - `vergil-project` (16): `.github`, `docs`, `packages`, `vergil-actions`
    (by local path, `./.github/workflows/…`), `vergil-claude-plugin`,
    `vergil-containers`, `vergil-fixture-python-app`,
    `vergil-fixture-python-lib`, `vergil-fixture-rust-app`,
    `vergil-fixture-rust-lib`, `vergil-fixture-ts-app`,
    `vergil-fixture-ts-lib`, `vergil-python`, `vergil-services`,
    `vergil-tooling`, `vergil-vm`;
  - `mnemosys-project` (3): `.github`, `docs`, `melete`;
  - `logical-minds-foundry` (5): `.github`, `docs`,
    `mq-gateway-replay-lab`, `mq-resiliency-lab-for-linux`,
    `mq-resiliency-observability`;
  - `mq-rest-admin-project` (6): `.github`, `mq-rest-admin-common`,
    `mq-rest-admin-dev-environment`, `mq-rest-admin-go`,
    `mq-rest-admin-python`, `mq-rest-admin-rust`.

  Repos pinned to `@v2.0` (`diogenes-project/diogenes`,
  `vergils-nemesis/.github`) are out of scope: the `v2.0` tag does not
  move. Tasks 19 and 20 re-list each org with `vrg-gh repo list <org>
  --no-archived --json name` when they run and add any caller created
  since.
- **The mq-rest-admin-project callers do not move.** Its six repos are
  dormant (no change since 2026-07-02), have no `ops.yml` that runs
  `ops-github-config.yml`, and three of them carry inline integration-test
  jobs that the rendered `ci.yml` does not have. They stay on the old
  workflows, pinned to release A's exact `v2.1.x` tag (Tasks 18i–18n), so
  release B's removal leaves their CI working. Their migration is left to
  whoever revives them. Tasks 19 and 20 skip this org when they re-list.
- **No managed-file sync exists.** `vrg-github-repo-config update` rewrites
  only the `@vX.Y` pins. Callers move by one PR each (Tasks 17a–18h), from
  the output of the `vrg-ci-workflow render` command that Task 14 adds.
- **Release order** (§7.2): Task 11 (vergil-actions A) → Task 16
  (vergil-tooling) → Tasks 17a–18h and 19 (the callers and the rulesets) →
  Task 22 (vergil-actions B). The `Blocked by` column enforces it. From
  Task 11 until Task 22 closes, no other release of any fleet repo runs,
  except a release whose purpose is to fix a problem that blocks the work
  of Tasks 11 through 22; such a fix is filed as a task under the epic.
- **A temporary gap in the gates is accepted** (§5). From the Task 16
  release until a repo's sync merges, its CI-gates rulesets require only
  the GHAS `Trivy` check (Task 14's `legacy` layout).
- **Names fixed by this plan** (§8 leaves them to the builder; the plan
  fixes them because tasks in three repos share them):
  - the reusable workflow: `vergil-actions/.github/workflows/ci-gates.yml`;
  - the caller job id in every `ci.yml`: `ci`;
  - the job display names, so the check contexts are `ci / resolve`,
    `ci / checks / <version>`, `ci / checks`, `ci / semgrep`, `ci / trivy`,
    `ci / test / <version>`, `ci / test`, `ci / docs`,
    `ci / package-matrix`, `ci / package / build / <id>`,
    `ci / package / install-test / <id>`, `ci / package`, plus the SARIF
    checks `Trivy` and `Semgrep OSS`;
  - vergil-containers' image build aggregate: job display name `images`,
    so its context is `images / images`.
- **The required checks** of the new layout (§7.2's table), each under the
  same condition as today: `ci / checks` (always), `ci / semgrep`
  (always), `ci / trivy` (always), GHAS `Trivy` (always), `ci / docs`
  (the repo publishes docs), `ci / test` (the language has unit tests),
  `test / integration / <v>` (integration tests are enabled; unchanged),
  `ci / package` (the repo packages), `images / images` (`[ci].images`).
- **Gate cardinality** stays as `actions/ci/matrix/resolve.sh` defines it
  today: lint, audit and build run on the `once` versions (the primary
  version only for C++ and TypeScript, every version otherwise);
  typecheck on `once` for TypeScript and every version otherwise; test on
  every version; common, custom, design-guard and version-bump on the
  primary version only.
- **Workflow-file pushes.** A task whose PR GitHub refuses to push because
  it edits a workflow file is handed to the human as `issue-implement`
  says.
- **History is never edited:** `releases/`, `CHANGELOG.md`, `docs/specs/`,
  `docs/plans/`, closed epics' documents, recorded test fixtures.

## Review Focus

1. **A failing gate hidden by the merged job.** In a `checks` leg, a
   failing early gate must not stop later gates, and the leg must still
   fail. Pinned in Task 7 (`checks-legs.test.sh`, the `result` step
   cases).
2. **A required check that passes on a failed, cancelled or wrongly
   skipped upstream job.** Pinned in Task 7 (`aggregate.test.sh`, every
   upstream result).
3. **A repo whose ruleset requires checks its `ci.yml` cannot produce,**
   so every PR waits for ever: ahead of the sync, or after it. Pinned in
   Task 14 (`ci_layout` and the producibility test over every rendered
   variant) and checked fleet-wide in Task 19.
4. **The back-merge skip passing a change that was never tested.** Pinned
   in Task 15 (an extra file, a different version, a non-bump edit to a
   version file, no passed attempt, an API failure).
5. **CD publishing a site the nav check never saw.** Pinned in Task 5
   (build mode never pushes; the push step follows the nav check).

---

## Delivery

Every task is filed under the epic, vergil-project/.github#2143, in the
repo its PR lands in. Tasks 18a–18n are in other orgs: each is filed under
that org's proxy of the epic (mnemosys-project: 18a–18c;
logical-minds-foundry: 18d–18h; mq-rest-admin-project: 18i–18n, the
pins), and its
`Blocked-by:` refs are full refs. The plan task ID is the `Plan task:` key
that `file-tasks` writes.

| Task | Repo | Kind | What | Group | Blocked by |
|---|---|---|---|---|---|
| 1 | `vergil-project/.github` | task | Spec and plan (vergil-project/.github#2144) | - | - |
| M0 | `vergil-project/.github` | validation | Measure the baseline | - | - |
| 2 | `vergil-project/vergil-tooling` | task | No backoff sleeps in tests | - | M0 |
| 3 | `vergil-project/vergil-tooling` | task | A per-test durations budget | - | 2 |
| 4 | `vergil-project/vergil-actions` | task | Shallower checkouts | - | M0 |
| 5 | `vergil-project/vergil-actions` | task | CD docs: build once, check, then publish; report without a container | - | 4 |
| 6 | `vergil-project/vergil-actions` | deployment | Release vergil-actions (phase 1) | - | 4, 5 |
| M1 | `vergil-project/.github` | validation | Measure phase 1 | - | 3, 6 |
| 7 | `vergil-project/vergil-actions` | task | `ci-gates.yml`: resolve, checks, semgrep, trivy, the aggregate action | - | 6 |
| 8 | `vergil-project/vergil-actions` | task | `ci-gates.yml`: test, docs, packaging | - | 7 |
| 9 | `vergil-project/vergil-actions` | task | Remove `cd-release`'s evidence steps | - | 6 |
| 10 | `vergil-project/vergil-actions` | task | `cd-release`: one resolve job | - | 9 |
| 11 | `vergil-project/vergil-actions` | deployment | Release vergil-actions A | - | M1, 7, 8, 9, 10 |
| 12 | `vergil-project/vergil-tooling` | task | Move `select_passed_attempt` to its own module | - | - |
| 13 | `vergil-project/vergil-tooling` | task | Remove the CI evidence system | - | 11, 12 |
| 14 | `vergil-project/vergil-tooling` | task | Required checks by layout, the `ci-gates` template, `vrg-ci-workflow render` | - | 11, 13 |
| 15 | `vergil-project/vergil-tooling` | task | `vrg-ci-backmerge-skip` | - | 12 |
| 16 | `vergil-project/vergil-tooling` | deployment | Release vergil-tooling | - | 13, 14, 15 |
| 17a | `vergil-project/vergil-tooling` | task | Move `ci.yml` to `ci-gates` | - | 16 |
| 17b | `vergil-project/vergil-actions` | task | Move `ci.yml` to `ci-gates` (local path) | - | 16 |
| 17c | `vergil-project/vergil-containers` | task | Move `ci.yml` to `ci-gates`; the `images` aggregate replaces `evidence` | - | 16 |
| 17d | `vergil-project/.github` | task | Move `ci.yml` to `ci-gates` | - | 16 |
| 17e | `vergil-project/docs` | task | Move `ci.yml` to `ci-gates` | - | 16 |
| 17f | `vergil-project/packages` | task | Move `ci.yml` to `ci-gates` | - | 16 |
| 17g | `vergil-project/vergil-python` | task | Move `ci.yml` to `ci-gates` | - | 16 |
| 17h | `vergil-project/vergil-services` | task | Move `ci.yml` to `ci-gates` | - | 16 |
| 17i | `vergil-project/vergil-vm` | task | Move `ci.yml` to `ci-gates` | - | 16 |
| 17j | `vergil-project/vergil-claude-plugin` | task | Move `ci.yml` to `ci-gates` | - | 16 |
| 17k | `vergil-project/vergil-fixture-python-app` | task | Move `ci.yml` to `ci-gates` | - | 16 |
| 17l | `vergil-project/vergil-fixture-python-lib` | task | Move `ci.yml` to `ci-gates` | - | 16 |
| 17m | `vergil-project/vergil-fixture-rust-app` | task | Move `ci.yml` to `ci-gates` | - | 16 |
| 17n | `vergil-project/vergil-fixture-rust-lib` | task | Move `ci.yml` to `ci-gates` | - | 16 |
| 17o | `vergil-project/vergil-fixture-ts-app` | task | Move `ci.yml` to `ci-gates` | - | 16 |
| 17p | `vergil-project/vergil-fixture-ts-lib` | task | Move `ci.yml` to `ci-gates` | - | 16 |
| 18a | `mnemosys-project/.github` | task (proxy) | Move `ci.yml` to `ci-gates` | - | 16 |
| 18b | `mnemosys-project/docs` | task (proxy) | Move `ci.yml` to `ci-gates` | - | 16 |
| 18c | `mnemosys-project/melete` | task (proxy) | Move `ci.yml` to `ci-gates` | - | 16 |
| 18d | `logical-minds-foundry/.github` | task (proxy) | Move `ci.yml` to `ci-gates` | - | 16 |
| 18e | `logical-minds-foundry/docs` | task (proxy) | Move `ci.yml` to `ci-gates` | - | 16 |
| 18f | `logical-minds-foundry/mq-gateway-replay-lab` | task (proxy) | Move `ci.yml` to `ci-gates` | - | 16 |
| 18g | `logical-minds-foundry/mq-resiliency-lab-for-linux` | task (proxy) | Move `ci.yml` to `ci-gates` | - | 16 |
| 18h | `logical-minds-foundry/mq-resiliency-observability` | task (proxy) | Move `ci.yml` to `ci-gates` | - | 16 |
| 18i | `mq-rest-admin-project/.github` | task (proxy) | Pin `ci.yml` to release A's exact tag | - | 11 |
| 18j | `mq-rest-admin-project/mq-rest-admin-common` | task (proxy) | Pin `ci.yml` to release A's exact tag | - | 11 |
| 18k | `mq-rest-admin-project/mq-rest-admin-dev-environment` | task (proxy) | Pin `ci.yml` to release A's exact tag | - | 11 |
| 18l | `mq-rest-admin-project/mq-rest-admin-go` | task (proxy) | Pin `ci.yml` to release A's exact tag | - | 11 |
| 18m | `mq-rest-admin-project/mq-rest-admin-python` | task (proxy) | Pin `ci.yml` to release A's exact tag | - | 11 |
| 18n | `mq-rest-admin-project/mq-rest-admin-rust` | task (proxy) | Pin `ci.yml` to release A's exact tag | - | 11 |
| 19 | `vergil-project/vergil-tooling` | deployment | Converge every caller's rulesets to the new checks | - | 17a, 17b, 17c, 17d, 17e, 17f, 17g, 17h, 17i, 17j, 17k, 17l, 17m, 17n, 17o, 17p, 18a, 18b, 18c, 18d, 18e, 18f, 18g, 18h |
| 20 | `vergil-project/vergil-actions` | task | Remove the old CI workflows and the evidence actions | - | 19, 18i, 18j, 18k, 18l, 18m, 18n |
| 21 | `vergil-project/vergil-actions` | task | `resolve` decides the release back-merge skip | - | 16 |
| 22 | `vergil-project/vergil-actions` | deployment | Release vergil-actions B | - | 20, 21 |
| 23 | `vergil-project/vergil-tooling` | task | Retire the legacy layout in the rulesets | - | 22 |
| 24a | `vergil-project/vergil-fixture-python-lib` | fixture run | Change, release and validate `python-lib` against release B and the Task 16 tooling | - | 22 |
| 24b | `vergil-project/vergil-fixture-rust-lib` | fixture run | Change, release and validate `rust-lib` against release B and the Task 16 tooling | - | 22 |
| 24c | `vergil-project/vergil-fixture-ts-lib` | fixture run | Change, release and validate `ts-lib` against release B and the Task 16 tooling | - | 22 |
| M2 | `vergil-project/.github` | validation | Measure phase 2 | - | 19, 22, 24a, 24b, 24c |
| 25 | `vergil-project/.github` | validation | Decide phase 3: open its planning issue or record why not | - | M2 |
| doc-review | `vergil-project/vergil-tooling` | task | Documentation review: ci-gate-cost | - | 23, 24a, 24b, 24c, M2 |
| retrospective | `vergil-project/.github` | retrospective | Retrospective: ci-gate-cost | - | doc-review, 25 |

<!-- vrg-diagram:task-graph -->
```mermaid
flowchart TD
    n1["1<br/>vergil-project/.github"]
    nM0["M0<br/>vergil-project/.github"]
    n2["2<br/>vergil-project/vergil-tooling"]
    n3["3<br/>vergil-project/vergil-tooling"]
    n4["4<br/>vergil-project/vergil-actions"]
    n5["5<br/>vergil-project/vergil-actions"]
    n6["6<br/>vergil-project/vergil-actions"]
    nM1["M1<br/>vergil-project/.github"]
    n7["7<br/>vergil-project/vergil-actions"]
    n8["8<br/>vergil-project/vergil-actions"]
    n9["9<br/>vergil-project/vergil-actions"]
    n10["10<br/>vergil-project/vergil-actions"]
    n11["11<br/>vergil-project/vergil-actions"]
    n12["12<br/>vergil-project/vergil-tooling"]
    n13["13<br/>vergil-project/vergil-tooling"]
    n14["14<br/>vergil-project/vergil-tooling"]
    n15["15<br/>vergil-project/vergil-tooling"]
    n16["16<br/>vergil-project/vergil-tooling"]
    n17a["17a<br/>vergil-project/vergil-tooling"]
    n17b["17b<br/>vergil-project/vergil-actions"]
    n17c["17c<br/>vergil-project/vergil-containers"]
    n17d["17d<br/>vergil-project/.github"]
    n17e["17e<br/>vergil-project/docs"]
    n17f["17f<br/>vergil-project/packages"]
    n17g["17g<br/>vergil-project/vergil-python"]
    n17h["17h<br/>vergil-project/vergil-services"]
    n17i["17i<br/>vergil-project/vergil-vm"]
    n17j["17j<br/>vergil-project/vergil-claude-plugin"]
    n17k["17k<br/>vergil-project/vergil-fixture-python-app"]
    n17l["17l<br/>vergil-project/vergil-fixture-python-lib"]
    n17m["17m<br/>vergil-project/vergil-fixture-rust-app"]
    n17n["17n<br/>vergil-project/vergil-fixture-rust-lib"]
    n17o["17o<br/>vergil-project/vergil-fixture-ts-app"]
    n17p["17p<br/>vergil-project/vergil-fixture-ts-lib"]
    n18a["18a<br/>mnemosys-project/.github"]
    n18b["18b<br/>mnemosys-project/docs"]
    n18c["18c<br/>mnemosys-project/melete"]
    n18d["18d<br/>logical-minds-foundry/.github"]
    n18e["18e<br/>logical-minds-foundry/docs"]
    n18f["18f<br/>logical-minds-foundry/mq-gateway-replay-lab"]
    n18g["18g<br/>logical-minds-foundry/mq-resiliency-lab-for-linux"]
    n18h["18h<br/>logical-minds-foundry/mq-resiliency-observability"]
    n18i["18i<br/>mq-rest-admin-project/.github"]
    n18j["18j<br/>mq-rest-admin-project/mq-rest-admin-common"]
    n18k["18k<br/>mq-rest-admin-project/mq-rest-admin-dev-environment"]
    n18l["18l<br/>mq-rest-admin-project/mq-rest-admin-go"]
    n18m["18m<br/>mq-rest-admin-project/mq-rest-admin-python"]
    n18n["18n<br/>mq-rest-admin-project/mq-rest-admin-rust"]
    n19["19<br/>vergil-project/vergil-tooling"]
    n20["20<br/>vergil-project/vergil-actions"]
    n21["21<br/>vergil-project/vergil-actions"]
    n22["22<br/>vergil-project/vergil-actions"]
    n23["23<br/>vergil-project/vergil-tooling"]
    n24a["24a<br/>vergil-project/vergil-fixture-python-lib"]
    n24b["24b<br/>vergil-project/vergil-fixture-rust-lib"]
    n24c["24c<br/>vergil-project/vergil-fixture-ts-lib"]
    nM2["M2<br/>vergil-project/.github"]
    n25["25<br/>vergil-project/.github"]
    ndoc_review["doc-review<br/>vergil-project/vergil-tooling"]
    nretrospective["retrospective<br/>vergil-project/.github"]
    nM0 --> n2
    n2 --> n3
    nM0 --> n4
    n4 --> n5
    n4 --> n6
    n5 --> n6
    n3 --> nM1
    n6 --> nM1
    n6 --> n7
    n7 --> n8
    n6 --> n9
    n9 --> n10
    nM1 --> n11
    n7 --> n11
    n8 --> n11
    n9 --> n11
    n10 --> n11
    n11 --> n13
    n12 --> n13
    n11 --> n14
    n13 --> n14
    n12 --> n15
    n13 --> n16
    n14 --> n16
    n15 --> n16
    n16 --> n17a
    n16 --> n17b
    n16 --> n17c
    n16 --> n17d
    n16 --> n17e
    n16 --> n17f
    n16 --> n17g
    n16 --> n17h
    n16 --> n17i
    n16 --> n17j
    n16 --> n17k
    n16 --> n17l
    n16 --> n17m
    n16 --> n17n
    n16 --> n17o
    n16 --> n17p
    n16 --> n18a
    n16 --> n18b
    n16 --> n18c
    n16 --> n18d
    n16 --> n18e
    n16 --> n18f
    n16 --> n18g
    n16 --> n18h
    n11 --> n18i
    n11 --> n18j
    n11 --> n18k
    n11 --> n18l
    n11 --> n18m
    n11 --> n18n
    n17a --> n19
    n17b --> n19
    n17c --> n19
    n17d --> n19
    n17e --> n19
    n17f --> n19
    n17g --> n19
    n17h --> n19
    n17i --> n19
    n17j --> n19
    n17k --> n19
    n17l --> n19
    n17m --> n19
    n17n --> n19
    n17o --> n19
    n17p --> n19
    n18a --> n19
    n18b --> n19
    n18c --> n19
    n18d --> n19
    n18e --> n19
    n18f --> n19
    n18g --> n19
    n18h --> n19
    n19 --> n20
    n18i --> n20
    n18j --> n20
    n18k --> n20
    n18l --> n20
    n18m --> n20
    n18n --> n20
    n16 --> n21
    n20 --> n22
    n21 --> n22
    n22 --> n23
    n22 --> n24a
    n22 --> n24b
    n22 --> n24c
    n19 --> nM2
    n22 --> nM2
    n24a --> nM2
    n24b --> nM2
    n24c --> nM2
    nM2 --> n25
    n23 --> ndoc_review
    n24a --> ndoc_review
    n24b --> ndoc_review
    n24c --> ndoc_review
    nM2 --> ndoc_review
    ndoc_review --> nretrospective
    n25 --> nretrospective
```
<!-- /vrg-diagram:task-graph -->

- **No release groups.** Every code task can be released on its own: the
  new workflow has no callers until Tasks 17a–18h, and the cross-repo
  order is carried by the deployment tasks, as the spec's release order
  needs. Tasks 13 and 14 both change `github_config.py`, so Task 14 waits
  for Task 13 to merge; either is releasable alone.
- **No coordinated release task.** The releases are ordered, not
  simultaneous; each deployment task is the gate for the next step.
- **Proxy tasks.** `file-tasks` creates each org's proxy with
  `vrg-epic-create --proxy-for vergil-project/.github#2143 --repo
  <org>/.github`, files that org's tasks under it, and writes Task 19's
  `Blocked-by:` refs to them as full refs.
- **Task 25 is the planned follow-on** (§7.4): phase 3 is known to depend on
  the M2 measurement.

## Reset points

1. **After Tasks 4 and 5 merge (Task 6).** The human releases vergil-actions
   with `vrg-release`, which moves `v2.1`.
2. **After Tasks 7–10 merge and M1 closes (Task 11).** The human releases
   vergil-actions (release A). From here until Task 22 closes, no other
   fleet release runs, except a fix for a problem that blocks Tasks 11–22
   (Global Constraints).
3. **After Tasks 13–15 merge (Task 16).** The human releases
   vergil-tooling. That night's `ops.yml` runs drop every unsynced caller's
   CI-gates rulesets to the GHAS `Trivy` check.
4. **Task 19.** The human runs `vrg-github-repo-config update` for each
   repo the audit still flags (it needs an admin identity).
5. **After Tasks 20 and 21 merge (Task 22).** The human releases
   vergil-actions (release B).
6. **After Task 23 merges.** The human releases vergil-tooling, so the
   legacy layout's retirement reaches every caller's nightly `ops.yml`
   before the documentation review starts.
7. **During each fixture run (Tasks 24a–24c).** Each run's release task is the
   human's release of the fixture.
8. **Task 25.** The human decides whether phase 3 is worth an epic.

---

## Measurement (M0, M1, M2)

Validation tasks in `.github`, run by the agent. Each posts its tables as a
comment on the epic, vergil-project/.github#2143, whose first line is
`Measurement: baseline`, `Measurement: phase 1` or `Measurement: phase 2`,
and its validation result links that comment.

- **Intro:** §7.3. The same profiling each time, so the phases compare.
- **Preconditions:**
  - M0: no phase 1 PR (Tasks 2, 4) has merged; at least 30 completed CI runs
    on vergil-tooling created after 2026-12-09T23:59:59Z.
  - M1: Tasks 3 and 6 closed; at least 30 completed vergil-tooling CI runs
    created after the Task 6 release.
  - M2: Tasks 19, 22 and 24a–24c closed; at least 30 completed vergil-tooling CI
    runs created after the Task 22 release, all on the `ci-gates` layout.
- **Procedure:** for vergil-tooling, and for each of
  `vergil-fixture-python-lib`, `vergil-fixture-rust-lib` and
  `vergil-fixture-ts-lib` (every run in the window, however few), over
  the window from the precondition to the task's start:
  1. List the runs: `vrg-gh run list --repo <repo> --workflow CI --limit
     200 --json databaseId,headBranch,event,status,conclusion,createdAt`,
     and the same for `--workflow CD`, keeping completed runs in the
     window.
  2. For each run, read `vrg-gh api repos/<repo>/actions/runs/<id>`
     (`run_started_at`, `updated_at`) and `vrg-gh api --paginate
     repos/<repo>/actions/runs/<id>/jobs` (each job's and step's
     `started_at`, `completed_at`, `name`).
  3. Compute per run: wall-clock (`updated_at − run_started_at`); runner
     time (the sum of job durations); and the buckets: the gate steps
     (the steps that run `vrg-validate`, `vrg-design-guard`,
     `vrg-version`, the scanners, the tests, the docs build), image
     pull (`Initialize containers`), checkout (`Run actions/checkout…`),
     other steps, and idle (job time minus its steps' time).
  4. Report the medians of wall-clock and runner time, the bucket table
     (minutes and percent), the per-job table (job time and its gate
     steps' time), and CI runner time by PR type (`headBranch`:
     `release/post-*`, `release/*`, dependency branches, the rest).
     M1 and M2 add a column comparing with M0; M2 also states the median
     CI wall-clock against the 3 min aim (§4).
- **Acceptance:** the comment is on the epic with every table filled, the
  run counts and windows stated, and any fixture with no run in the window
  named as such.

---

### Task 2: No backoff sleeps in tests (vergil-tooling)

§7.1. Every backoff sleep goes through one function, and the test suite
stubs that function.

**Files:**

- Modify: `src/vergil_tooling/lib/retry.py` (`call_with_retry` line 372 and
  `retry_known_resource`'s default `sleep` call `pause`, not
  `time.sleep`)
- Modify: `src/vergil_tooling/lib/git.py` (`_retry_network`),
  `src/vergil_tooling/bin/vrg_git.py` (`_run_network_with_retry`),
  `src/vergil_tooling/lib/github.py` (the retry loops near lines 468–498
  and 1080–1088): each backoff `time.sleep(delay)` becomes
  `retry.pause(delay)`
- Modify: `tests/vergil_tooling/conftest.py`
- Modify: the tests that patch `vergil_tooling.lib.git.time.sleep` and the
  like (`test_git.py`, `test_vrg_git.py`, `test_github.py`), to read the
  recorded pauses instead
- Test: `tests/vergil_tooling/test_retry.py`

**Interfaces:**

- Produces: an autouse fixture `backoff_pauses(monkeypatch, request) ->
  list[float]` in `tests/vergil_tooling/conftest.py`, which replaces
  `vergil_tooling.lib.retry.pause` with a recorder appending each `secs`,
  unless the test carries the marker `real_backoff` (registered in
  `pyproject.toml`).

- [ ] **Step 1: Write the failing tests** in `test_retry.py`:
  - `test_call_with_retry_does_not_sleep_in_tests`: a function failing
    retryably 4 times then succeeding; `call_with_retry` returns its value
    in under 1 s (`time.monotonic`), `len(backoff_pauses) == 4`, and
    `1.0 <= backoff_pauses[0] <= 3.0` (`compute_delay(0)` bounds).
  - `test_pause_sleeps` (`@pytest.mark.real_backoff`): with
    `retry.time.sleep` patched to a recorder, `retry.pause(1.5)` records
    `[1.5]`.
  - `test_git_network_retry_uses_pause`: `git._retry_network` on a
    retryable failure records its pauses in `backoff_pauses`.
- [ ] **Step 2: Run them to see them fail.**
  `vrg-container-run -- pytest tests/vergil_tooling/test_retry.py -q`
- [ ] **Step 3: Route every backoff sleep through `retry.pause`** in the
  files above, add the fixture and the marker, and move the tests that
  patched `time.sleep` to `backoff_pauses`.
- [ ] **Step 4: Check that nothing still sleeps for backoff.**
  `vrg-git grep -n 'time.sleep' -- src/vergil_tooling` lists only
  `retry.pause` itself and sleeps that are not retry backoff (polling with
  an injected `sleep`, `pr_create`'s own); name each in the PR notes.
- [ ] **Step 5: Check the slow tests.**
  `vrg-container-run -- pytest -n 4 --durations=20 -q` shows none of
  `test_vrg_pr_workflow.py::test_batch_gates_fetch_failure_exits_1`,
  `test_batch_mechanics.py::test_batch_gates_read_failure_exits_1`,
  `test_mechanized_pr.py::test_push_failure_raises_naming_step` and
  `test_rulings_draft_ref.py::test_push_draft_failure_is_a_ruling_error`
  over 2 s. Record the 20 slowest in the PR notes.
- [ ] **Step 6: Run the gate** (`vrg-container-run -- vrg-validate`) and
  **commit** with `vrg-commit --type test --scope retry`.

### Task 3: A per-test durations budget (vergil-tooling)

§7.1. vergil-tooling's own pytest configuration only.

**Files:**

- Create or modify: `tests/conftest.py` (the root of `testpaths`)
- Modify: `pyproject.toml` (`[tool.pytest.ini_options]`: the
  `duration_budget_secs` value, the `duration_budget` marker)
- Test: `tests/vergil_tooling/test_duration_budget.py`

**Interfaces:**

- Produces: the ini option `duration_budget_secs` (float), registered by
  `pytest_addoption` with `parser.addini`; the marker
  `duration_budget(secs)` raising one test's budget; a
  `pytest_runtest_makereport` hookwrapper that turns a passed `call` phase
  longer than the budget into a failure with the message `test took
  <d>s, over the <budget>s per-test budget`.

- [ ] **Step 1: Write the failing tests** with `pytester`
  (`pytest_plugins = ["pytester"]`), each copying the root conftest into
  the inner run and setting `duration_budget_secs = 0.2` in its ini:
  - `test_slow_test_fails`: a test sleeping 0.5 s fails, and the output
    contains `over the 0.2s per-test budget`.
  - `test_fast_test_passes`: a test sleeping 0.05 s passes.
  - `test_marker_raises_budget`: the 0.5 s test with
    `@pytest.mark.duration_budget(1)` passes.
  - `test_failing_test_keeps_its_own_failure`: a slow test that fails an
    assertion reports the assertion, not the budget.
- [ ] **Step 2: Run them to see them fail.**
- [ ] **Step 3: Implement the hook** and set the budget. The value is the
  builder's call (§8): take it from `vrg-container-run -- pytest --cov
  -n 4 --durations=30` run three times, at least twice the slowest test,
  and give the runs and the value in the PR notes. A test that needs more
  gets the marker, with a comment saying why.
- [ ] **Step 4: Run the gate** and **commit** with `vrg-commit --type test
  --scope pytest`.

### Task 4: Shallower checkouts (vergil-actions)

§7.1. Each job's checkout fetches only what it reads.

**Files:**

- Modify: `.github/workflows/ci-version-bump.yml` (`version-bump`, line
  92): `fetch-depth: 1`, then `git fetch --no-tags --depth=1 origin
  main:refs/remotes/origin/main` before `vrg-version show --ref
  origin/main`.
- Modify: `.github/workflows/ci-quality.yml` (`design-guard`, line 246):
  `fetch-depth: 0` with `filter: blob:none` (the merge base needs the
  commits).
- Modify: `.github/workflows/ci-docs.yml` (`build`, line 72),
  `.github/workflows/cd-docs.yml` (`deploy`, line 113),
  `.github/workflows/cd-release.yml` (`release`, line 468) and this repo's
  `.github/workflows/cd.yml` (`release`, line 49): `fetch-depth: 0`,
  `filter: blob:none`, `fetch-tags: true`.
- Create: `actions/ci/tests/workflow-checkouts.test.sh`; add it to the
  `fixtures` job of `.github/workflows/smoke-setup-vergil.yml`.
- Leave: `ops-agent-audit.yml` (out of scope; its test asserts depth 0).

- [ ] **Step 1: Measure first** (§7.1: each saving is measured before it
  is switched). In a scratch directory, time three runs each of a full
  clone and a blobless clone (`--filter=blob:none`) of vergil-tooling,
  and of a depth-1 clone plus a depth-1 fetch of `main`. Then run
  `vrg-docs-stage` and `vrg-design-guard --base origin/develop` in the
  blobless clone and time them against the full clone, since a blobless
  clone fetches blobs on demand. Record the table in the PR notes. Switch
  a job only where its whole checkout-plus-work time drops; keep
  `fetch-depth: 0` for any job where it does not, and say why.
- [ ] **Step 2: Write the failing test:**
  `workflow-checkouts.test.sh` asserts, with `yq`, each job above has the
  checkout options listed (and no `fetch-depth: 0` without `filter:
  blob:none` in those jobs).
- [ ] **Step 3: Run it to see it fail;** make the changes; run it to pass.
- [ ] **Step 4:** the PR's own CI (vergil-actions calls its workflows by
  local path) runs docs, design-guard and version-bump with the new
  checkouts: check each passes and record its checkout step time.
- [ ] **Step 5: Run the gate** and **commit** with `vrg-commit --type perf
  --scope checkout`.

### Task 5: CD docs: build once, check, then publish; report without a container (vergil-actions)

§7.1. The site is built once, the nav check reads that build, and nothing
is pushed until it passes.

**Files:**

- Modify: `actions/cd/docs/deploy/action.yml` and `deploy.sh`: a `mode`
  input, `build` or `push`.
  - `build`, versioned: `mike deploy -F <cfg> [--update-aliases] <version>
    [latest]` without `--push`, then the `set-default` logic as today,
    without `--push`; both commit only to the local `gh-pages` branch.
    It outputs `site-dir`: a `git worktree` of local `gh-pages` at
    `$RUNNER_TEMP/gh-pages`, joined with `<version>`.
  - `build`, `versioning-scheme=none`: `mkdocs build -f <cfg> -d
    $RUNNER_TEMP/site`, then `ghp-import -n -m <msg> $RUNNER_TEMP/site`
    without `-p`; `site-dir` is `$RUNNER_TEMP/site`.
  - The build is strict, as today's nav-check build is: pass a temporary
    config that has `INHERIT: <cfg>` and `strict: true`.
  - `push`: `git push origin gh-pages`, nothing else.
- Modify: `.github/workflows/cd-docs.yml`: delete "Build docs for the
  navigation check" (line 166); the steps are deploy `mode: build`,
  `vrg-docs-nav-check --site-dir <site-dir>`, deploy `mode: push`. Its
  `report` job (line 237), and `cd-docs-refresh.yml`'s `report` job (line
  102), lose `container:` and install vergil-tooling with
  `actions/shared/setup/vergil` if `actions/ops/report` needs it.
- Modify: `actions/ops/report/tests/reporting-jobs.test.sh` for the new
  report-job layout.
- Test: `actions/cd/docs/deploy/tests/deploy.test.sh` (create or extend;
  run it from `smoke-cd-docs.yml`).

- [ ] **Step 1: Write the failing tests** (`mike`, `mkdocs`, `ghp-import`
  and `git` stubbed on `PATH`, each logging its argv):
  - `build` mode, versioned and `none`: no logged command contains
    `--push`, `-p` or `git push`, and `site-dir` exists.
  - `push` mode: the only command is `git push origin gh-pages`.
  - the build passes a config with `strict: true`.
  - `yq` on `cd-docs.yml`: the nav-check step comes after the build step
    and before the push step, and there is no other `mkdocs build`.
  - the `report` jobs have no `container:`.
- [ ] **Step 2: Run them to see them fail;** make the changes; run them to
  pass.
- [ ] **Step 3: Run the gate** and **commit** with `vrg-commit --type perf
  --scope cd-docs`.

### Task 6: Release vergil-actions, phase 1 (deployment)

- **Intro:** the phase 1 workflow changes reach the callers only when
  `v2.1` moves. M1 measures them.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-actions#<Task 4>` and `…#<Task 5>` exit 0.
- **Procedure:** the release-record checks alone.
- **Acceptance:** both pass; the result records the release version.

### Task 7: `ci-gates.yml`: resolve, checks, semgrep, trivy (vergil-actions)

§7.2, the new layout. Built beside the old workflows, which stay.

**Files:**

- Create: `.github/workflows/ci-gates.yml`
- Create: `actions/ci/gates/aggregate/action.yml` and `aggregate.sh`
- Create: `actions/ci/gates/tests/aggregate.test.sh`,
  `actions/ci/gates/tests/ci-gates.test.sh`,
  `actions/ci/gates/tests/checks-legs.test.sh`; add them to the
  `fixtures` job of `smoke-setup-vergil.yml`
- Create: `.github/workflows/smoke-ci-gates.yml` (on `pull_request` for
  `actions/**` and `.github/workflows/**`, and `workflow_dispatch`): calls
  `./.github/workflows/ci-gates.yml` with `language: shell`, so a PR runs
  the new workflow before any caller uses it
- Create: `docs/site/docs/workflows/ci-gates.md`,
  `docs/site/docs/actions/ci-gates-aggregate.md`; add both to
  `docs/site/mkdocs.yml`

**Interfaces:**

- Produces, `ci-gates.yml` `workflow_call`:
  - inputs: `language` (string, required), `container-prefix` (string,
    default `""`), `run-security` (boolean, default `true`), `docs`
    (boolean, default `false`), `mkdocs-config` (string, default
    `docs/site/mkdocs.yml`), `package` (boolean, default `false`),
    `package-tier` (string, default `auto`), `version-bump` (boolean,
    default `false`);
  - secrets: `CONAN_AUDIT_PROVIDER_TOKEN_CONANCENTER` (optional), as
    `ci-audit.yml` declares it;
  - jobs and display names: `resolve` (`resolve`), `checks` (`checks /
    ${{ matrix.version }}`), `checks-result` (`checks`), `semgrep`
    (`semgrep`), `trivy` (`trivy`).
- Produces, `resolve` outputs: `legs` (JSON list of `{version, image,
  primary, once, typecheck}`; `once` and `typecheck` say whether those
  gates run on the leg, from `resolve.sh`'s `once`/`all`), `primary-image`,
  `build-enabled`, `has-audit`, `tooling-version`, `skip` (always
  `false` until Task 21), `skip-reason`.
- Produces, `actions/ci/gates/aggregate` inputs: `results` (`${{
  toJSON(needs) }}`), `skip` (string `true`/`false`), `skippable` (a
  space-separated list of job ids that may be skipped for a stated reason);
  it exits 0 only if every job in `results` succeeded, or was skipped and
  is in `skippable` or `skip` is `true`, and names each offending job and
  its result otherwise.

- [ ] **Step 1: Write the failing tests:**
  - `aggregate.test.sh`: success/success → 0; any `failure` or
    `cancelled` → 1, naming the job; `skipped` → 1 unless the job is in
    `skippable` or `skip=true`; `resolve` not `success` → 1 whatever
    `skip` says.
  - `ci-gates.test.sh` (`yq`): the inputs and job names above; `trivy` has
    no `container:`; `semgrep` runs on `primary-image`, uploads SARIF with
    category `semgrep`, `trivy` with `trivy-fs`; `checks-result` and
    `semgrep` have `if: always()` and run the aggregate action first; the
    file names no `ci-evidence` and no `actions/ci/evidence`; the
    primary leg's checkout uses `filter: blob:none` and `fetch-depth: 0`,
    other legs `fetch-depth: 1`, and every leg checks out the merge ref
    (the `pull_request` default), with no `ref:` to the head.
  - `checks-legs.test.sh` (`yq`): the steps `common`, `custom`,
    `design-guard`, `version-bump`, `lint`, `typecheck`, `build`, `audit`
    exist with those `id`s; each `if` starts with `!cancelled()`; the
    first four also need `matrix.leg.primary` (and `version-bump` the
    input); `lint`, `build` and `audit` need `matrix.leg.once`
    (`build` also `build-enabled`, `audit` also `has-audit`);
    `typecheck` needs `matrix.leg.typecheck`; the last step, `result`, has
    `if: ${{ !cancelled() }}` and fails when any of those step outcomes is
    `failure`, listing them. Run `result`'s script on a fixture of
    outcomes: one failure among successes → exit 1 naming it; all
    `success`/`skipped` → 0.
- [ ] **Step 2: Run them to see them fail.**
- [ ] **Step 3: Write `resolve`** from today's `matrix`, `setup` and
  `container-prefix` jobs (`shared/setup/vergil`,
  `shared/setup/container-prefix`, `shared/setup/primary-suffix`,
  `ci/matrix`), as one job on the bare runner.
- [ ] **Step 4: Write `checks`** from the step bodies of
  `ci-quality.yml`'s and `ci-audit.yml`'s jobs and `ci-version-bump.yml`'s
  `version-bump` (each gate one step, its `vrg-validate --check <gate>`,
  `vrg-design-guard --base origin/$BASE_REF` or `vrg-version` command, with
  no evidence step), then `result`. Fetch `origin/<base>` for design-guard
  and `origin/main` (depth 1) for version-bump on the primary leg.
- [ ] **Step 5: Write `checks-result`, `semgrep` and `trivy`** from
  `ci-security.yml`'s jobs, without the evidence uploads.
- [ ] **Step 6: Run the tests** (PASS), then check that the PR's
  `smoke-ci-gates` run passes, with each gate's own log and job summary.
- [ ] **Step 7: Write the docs pages**, run the gate and **commit** with
  `vrg-commit --type feat --scope ci-gates`.

### Task 8: `ci-gates.yml`: test, docs, packaging (vergil-actions)

**Files:**

- Modify: `.github/workflows/ci-gates.yml`,
  `actions/ci/gates/tests/ci-gates.test.sh`,
  `.github/workflows/smoke-ci-gates.yml`,
  `docs/site/docs/workflows/ci-gates.md`

**Interfaces:**

- Consumes: Task 7's `resolve` outputs and aggregate action.
- Produces: jobs `test` (`test / ${{ matrix.version }}`), `test-result`
  (`test`), `docs` (`docs`, `if: inputs.docs`), `package-matrix`
  (`package-matrix`), `package-build` (`package / build / ${{ matrix.id
  }}`), `package-install-test` (`package / install-test / ${{ matrix.id
  }}`), `package-result` (`package`, `if: inputs.package && always()`).

- [ ] **Step 1: Write the failing tests** in `ci-gates.test.sh`: the jobs
  and names above; `test` runs over every version (`resolve`'s `legs`);
  `docs` runs on `primary-image` with the Task 4 checkout and runs
  `mkdocs build --strict` then `vrg-docs-nav-check`; `test-result`,
  `docs` and `package-result` use the aggregate action with `if:
  always()`; `package-result`'s `skippable` names the build and
  install-test jobs only for an empty package matrix; no evidence upload
  anywhere.
- [ ] **Step 2: Run them to see them fail;** write the jobs from
  `ci-test.yml`'s `unit`, `ci-docs.yml`'s `build` and `ci-package.yml`'s
  jobs, without their evidence steps; run them to pass.
- [ ] **Step 3:** add a `smoke-ci-gates.yml` call with `docs: true`, and
  check the PR's run passes.
- [ ] **Step 4: Run the gate** and **commit** with `vrg-commit --type feat
  --scope ci-gates`.

### Task 9: Remove `cd-release`'s evidence steps (vergil-actions)

§7.2 release step 1. Release A must carry this before the Task 16 tooling
release removes `vrg-ci-evidence`, which these steps call.

**Files:**

- Modify: `.github/workflows/cd-release.yml`: delete the steps "Check the
  release's CI evidence" (`evidence_check`, lines 498–555), "Resolve SBOM
  path for evidence" (`evidence_sbom`, line 608) unless another step reads
  its output, the CI evidence gate (641), its enforce step (663), the
  attach step (766) and its enforce step (784); drop `actions: read` from
  the `release` job's permissions (459–463) if nothing else needs it;
  keep the `evidence-enforce` input, described as deprecated with no
  effect (Task 20 deletes it).
- Delete: `actions/cd/release/ci-evidence-gate/`,
  `actions/cd/release/ci-evidence-attach/`,
  `actions/cd/release/tests/rerun-evidence.test.sh` and its step in
  `smoke-cd-release.yml`; the pages
  `docs/site/docs/actions/cd-release-ci-evidence-{gate,attach}.md` and
  their nav entries.
- Create: `actions/cd/release/tests/no-evidence.test.sh` (run from
  `smoke-cd-release.yml`).

- [ ] **Step 1: Write the failing test:** with `yq`, no step of
  `cd-release.yml` uses an action path containing `ci-evidence` or runs
  `vrg-ci-evidence`, and the `evidence-enforce` input exists with a
  description starting `Deprecated`.
- [ ] **Step 2: Run it to see it fail;** make the changes; run it to pass.
- [ ] **Step 3:** `vrg-git grep -n -i 'evidence' -- .github/workflows/cd-release.yml`
  prints only the deprecated input.
- [ ] **Step 4: Run the gate** and **commit** with `vrg-commit --type feat
  --scope cd-release`.

### Task 10: `cd-release`: one resolve job (vergil-actions)

§7.2: CD gets the same treatment where it has the same pattern. In
`cd-release.yml`, `setup` (line 121) and `package-matrix` (line 160) become
one `resolve` job; every `needs.setup.*` and `needs.package-matrix.*`
reference reads `needs.resolve.*`. `cd-docs.yml` and
`cd-docs-refresh.yml` keep their one `container-prefix` job each: a
container image must be known before its job starts.

- [ ] **Step 1: Write the failing test** in a new
  `actions/cd/release/tests/resolve.test.sh` (`yq`): a `resolve`
  job exists with the union of both jobs' outputs; no `setup` or
  `package-matrix` job; no `needs.setup` or `needs.package-matrix`
  reference.
- [ ] **Step 2: Run it to see it fail;** merge the jobs; run it to pass.
- [ ] **Step 3:** `smoke-cd-release.yml` passes on the PR.
- [ ] **Step 4: Run the gate** and **commit** with `vrg-commit --type perf
  --scope cd-release`.

### Task 11: Release vergil-actions A (deployment)

- **Intro:** §7.2 release step 1: `ci-gates.yml` beside the old workflows,
  and `cd-release` without its evidence steps. The vergil-tooling work
  (Tasks 13, 14) waits for it.
- **Preconditions:** M1 closed; `vrg-release-record check
  vergil-project/vergil-actions#<T>` exits 0 for Tasks 7, 8, 9 and 10.
- **Procedure:** the release-record checks; then confirm the release's
  `cd-release.yml` at the `v2.1` tag uses no evidence action
  (`vrg-git show v2.1:.github/workflows/cd-release.yml | grep -c
  ci-evidence` prints `0`; today's file prints `4`, from the
  `ci-evidence-gate` and `ci-evidence-attach` action paths).
- **Acceptance:** all pass; the result records the release version.

### Task 12: Move `select_passed_attempt` to its own module (vergil-tooling)

§7.2. The one part of the evidence library the release needs.

**Files:**

- Create: `src/vergil_tooling/lib/ci_attempts.py`
- Modify: `src/vergil_tooling/lib/ci_evidence.py` (imports the moved names
  from `ci_attempts` until Task 13 deletes it)
- Modify: `src/vergil_tooling/lib/release/confirm.py` (`_check_release_ci`,
  line 708, uses `ci_attempts`)
- Test: `tests/vergil_tooling/test_ci_attempts.py` (the
  `select_passed_attempt` tests moved from `test_ci_evidence_harvest.py`)

**Interfaces:**

- Produces, in `vergil_tooling.lib.ci_attempts`: `PassedAttempt` (the
  dataclass as today: `run_id, attempt, latest_attempt, url,
  check_suite_id, next_started_at`, property `is_latest`),
  `NoQualifyingRunError`, `select_passed_attempt(repo: str, head_sha: str,
  *, workflow: str = "CI") -> PassedAttempt`, and its private helpers
  (`_is_qualifying_run`, `_is_own_run`, `_passed_earlier_attempt`,
  `_run_attempt_number`, `_check_suite_id`). Nothing in it imports
  `github_config` or `ci_evidence`.

- [ ] **Step 1:** move the tests into `test_ci_attempts.py`, importing from
  `ci_attempts`; run them to see them fail.
- [ ] **Step 2:** move the code; `_check_release_ci` and its
  `NoQualifyingRunError` handling use `ci_attempts`.
- [ ] **Step 3:** run `test_ci_attempts.py`, `test_release_confirm.py`
  (including `test_confirm_main_records_failed_release_run`) and
  `test_ci_evidence*.py`: all pass, behaviour unchanged.
- [ ] **Step 4: Run the gate** and **commit** with `vrg-commit --type
  refactor --scope release`.

### Task 13: Remove the CI evidence system (vergil-tooling)

§7.2. Blocked by release A, since the released `cd-release` must no longer
call `vrg-ci-evidence`.

**Files:**

- Delete: `src/vergil_tooling/bin/vrg_ci_evidence.py`,
  `src/vergil_tooling/lib/ci_evidence.py`, the `vrg-ci-evidence` entry in
  `pyproject.toml`, `tests/vergil_tooling/test_ci_evidence.py`,
  `test_ci_evidence_harvest.py`, `test_vrg_ci_evidence.py`, the
  `vrg-ci-evidence` case in `test_help_coverage.py`.
- Modify: `src/vergil_tooling/lib/docs.py` (delete `evidence_link_line`,
  `has_evidence_asset` and the `evidence_asset_name` import) and
  `src/vergil_tooling/bin/vrg_docs_stage.py` (delete
  `_evidence_asset_tags`, `_evidence_resolver` and their wiring): release
  pages no longer link a CI-evidence bundle. Update `test_docs.py`,
  `test_vrg_docs_stage.py`, `test_package_index_published.py`.
- Modify: `src/vergil_tooling/lib/github_config.py`: delete `EvidenceGate`,
  `_EVIDENCE_GATE_LITERALS`, `_EVIDENCE_GATE_PREFIXES`,
  `_EVIDENCE_GATE_ORDER`, `classify_evidence_gate`,
  `required_evidence_gates`, `_MATRIXED_EVIDENCE_GATES`. Rewrite
  `_is_stale_ci_context` on a local tuple of the matrixed caller-job
  prefixes (`audit`, `quality`, `test`), behaviour unchanged.
- Modify: `src/vergil_tooling/lib/repo_init.py` (`render_cd_workflow`:
  drop the `actions: read` permission and its evidence-harvest comment,
  line 717) and this repo's `.github/workflows/cd.yml` (line 9).
- Delete: `docs/site/docs/guides/ci-evidence-convention.md` and its nav
  entry (`docs/site/mkdocs.yml:194`); fix every link to it so the strict
  build passes; regenerate `reference/cli-tools-overview.md` and
  `reference/index.md` if the repo generates them, else delete the
  `vrg-ci-evidence` section and row. Rewriting the other guides' prose is
  the documentation review's.
- Test: `tests/vergil_tooling/test_github_stale_checks.py`,
  `test_github_config_lib.py`, `test_github_required_checks.py`.

- [ ] **Step 1: Write the failing tests:**
  `test_no_evidence_entry_point` (`vrg-ci-evidence` is not in
  `pyproject.toml`'s scripts) and `test_github_config_has_no_evidence_api`
  (`classify_evidence_gate` and `required_evidence_gates` are not
  attributes of `github_config`). Run them to see them fail.
- [ ] **Step 2: Delete and rewrite** as above; update the tests that used
  the deleted names. `test_github_stale_checks.py` passes unchanged.
- [ ] **Step 3: Completeness check:** `vrg-git grep -n -i -E
  'ci[-_ ]evidence' -- src tests docs/site ':!tests/vergil_tooling/fixtures'`
  prints only prose in guides other than the deleted one; list them in the
  PR notes for the documentation review.
- [ ] **Step 4: Run the gate** and **commit** with `vrg-commit --type feat
  --scope ci-evidence`.

### Task 14: Required checks by layout, the `ci-gates` template, `vrg-ci-workflow render` (vergil-tooling)

§7.2's required-checks table, and the substitute for the missing sync.

**Files:**

- Modify: `src/vergil_tooling/lib/github_config.py`
- Modify: `src/vergil_tooling/lib/repo_init.py` (`render_ci_workflow`)
- Create: `src/vergil_tooling/bin/vrg_ci_workflow.py`; entry point
  `vrg-ci-workflow` in `pyproject.toml`
- Test: `tests/vergil_tooling/test_github_config_lib.py`,
  `test_repo_init.py`, `test_vrg_ci_workflow.py`, `test_help_coverage.py`

**Interfaces:**

- Consumes: Task 7's and Task 8's job display names and inputs.
- Produces, in `github_config`:
  - `CiLayout = Literal["gates", "legacy"]`;
  - `ci_layout(ci_yaml: str | None) -> CiLayout`: `"gates"` when
    `ci_yaml` is `None` (a repo being created) or when any job's `uses:`
    is `vergil-project/vergil-actions/.github/workflows/ci-gates.yml@…` or
    `./.github/workflows/ci-gates.yml`; `"legacy"` otherwise. It parses
    with `_ci_caller_jobs`.
  - `_ci_gate_checks(..., layout: CiLayout)`: for `"gates"`, the contexts
    in Global Constraints under their conditions; for `"legacy"`, only
    the GHAS `Trivy` check. `desired_ci_gates_rulesets` and
    `compute_desired_state` pass the layout of the committed `ci.yml` on
    `develop` (`_fetch_ci_workflow` at `_DEFAULT_BRANCH`, as
    `_apply_repo` reads it today) for both the `develop` and the `main`
    ruleset: a PR into `main` runs its head branch's `ci.yml`, which is
    cut from `develop`.
  - `_reusable_pr_contexts("ci-gates.yml", job)`: exact `{job}/resolve`,
    `checks`, `semgrep`, `trivy`, `test`, `docs`, `package-matrix`,
    `package`, plus `Trivy` and `Semgrep OSS`; prefixes `checks /`,
    `test /`, `package / build /`, `package / install-test /`.
  - `_PRODUCIBLE_GATE_CATALOG` adds `ci / checks`, `ci / semgrep`,
    `ci / trivy`, `ci / docs`, `ci / test`, `ci / package`,
    `images / images`.
- Produces: `render_ci_workflow(ctx)` emits one job, `ci`, `uses:
  vergil-project/vergil-actions/.github/workflows/ci-gates.yml@<series>`,
  permissions `contents: read`, `security-events: write`, `actions: read`
  and `pull-requests: read` (the last two for Task 21's `resolve`:
  GitHub rejects a reusable workflow at parse time when a job asks for
  more than its caller grants), `with:`
  `language` and `run-security: ${{ inputs.run-security }}`, plus `docs:
  true` when the repo publishes docs, `package: true` when it packages,
  `version-bump: true` when `release_model != "none"`; the audit secret
  passed as today's `audit` job passes it.
- Produces: `vrg-ci-workflow render [--repo-root PATH]` prints
  `render_ci_workflow`'s output for the repo's `vergil.toml` (the same
  context building as repo-init's adoption path), exit 0; exit 1 with a
  message for a missing or invalid `vergil.toml`.
- `UPLOADED_CHECK_JOBS` is unchanged: the producer jobs are still named
  `semgrep` and `trivy`.

- [ ] **Step 1: Write the failing tests:**
  - `test_ci_layout_detects_released_caller`,
    `test_ci_layout_detects_local_caller`, `test_ci_layout_none_is_gates`,
    `test_ci_layout_old_workflows_are_legacy`.
  - `test_gates_required_checks`, parametrized over every
    `primary-language` value (and none) × docs × package × release model
    × images: the exact required set.
  - `test_legacy_requires_only_ghas_trivy`.
  - `test_rendered_ci_is_producible`: over the same parameters, the
    rendered `ci.yml` makes `unproducible_ci_yaml_contexts` empty for
    the `"gates"` required set.
  - `test_render_ci_workflow_gates_layout`: one job `ci`, the `uses:` and
    `with:` keys above.
  - `test_render_ci_workflow_grants_gates_permissions`: the rendered `ci`
    job grants exactly the four permissions above.
  - `test_ci_layout_keys_main_on_develop`: with a `gates` `ci.yml` on
    `develop` and a `legacy` one on `main`, both rulesets get the
    `"gates"` required set.
  - `test_vrg_ci_workflow_render` (a `tmp_path` repo with a
    `vergil.toml`) and its missing-toml exit 1.
- [ ] **Step 2: Run them to see them fail;** make the changes; update the
  tests that expected the old required checks; run them to pass.
- [ ] **Step 3:** add `vrg-ci-workflow` to the CLI reference pages as the
  repo does for a new command.
- [ ] **Step 4: Run the gate** and **commit** with `vrg-commit --type feat
  --scope github-config`.

### Task 15: `vrg-ci-backmerge-skip` (vergil-tooling)

§7.2: skip the gates on a `release/post-*` PR whose tree is a tested tree
plus exactly the next-version bump.

**Files:**

- Create: `src/vergil_tooling/lib/backmerge_skip.py`,
  `src/vergil_tooling/bin/vrg_ci_backmerge_skip.py`; entry point in
  `pyproject.toml`
- Modify: the module whose function the release bump uses to write the
  version files (in `src/vergil_tooling/lib/version.py` or
  `lib/release/`), only to expose that function if it is private
- Test: `tests/vergil_tooling/test_backmerge_skip.py`

**Interfaces:**

- Consumes: `ci_attempts.select_passed_attempt` and `NoQualifyingRunError`
  (Task 12).
- Produces: `SkipDecision(skip: bool, reason: str)` (frozen dataclass) and
  `decide_skip(repo: str, head_ref: str, head_sha: str) -> SkipDecision`:
  1. `head_ref` not matching `^release/post-` → `skip=False`.
  2. The tested commit is the head of the PR most recently merged into
     `main` (`gh pr list --base main --state merged --limit 1 --json
     headRefOid`). `select_passed_attempt(repo, <that sha>)` raising
     `NoQualifyingRunError` → `skip=False`.
  3. The diff between the tested commit and `head_sha` touches only the
     version files, and applying the release bump function to the tested
     commit's version files with the head's version gives the head's
     files byte for byte → `skip=True`; anything else → `skip=False`. Each
     reason names the check that decided it.
  Any read failure raises; it never becomes `skip=False` or `True`.
- Produces: `vrg-ci-backmerge-skip --repo O/R --head-ref REF --head-sha SHA`
  prints `{"skip": true|false, "reason": "..."}` and exits 0; exits 1 with
  the error on any failure.

- [ ] **Step 1: Write the failing tests** (git and GitHub reads faked):
  `test_not_a_backmerge`, `test_exact_bump_skips`,
  `test_extra_file_runs`, `test_different_version_runs`,
  `test_version_file_other_edit_runs` (the right version plus another
  line), `test_no_passed_attempt_runs`, `test_read_failure_raises`, and
  the CLI's exit 1 on that failure.
- [ ] **Step 2: Run them to see them fail;** implement; run them to pass.
- [ ] **Step 3: Run the gate** and **commit** with `vrg-commit --type feat
  --scope ci`.

### Task 16: Release vergil-tooling (deployment)

- **Intro:** §7.2 release step 2. Once released, each caller's nightly
  `ops.yml` (`vrg-github-repo-config update`, newest 2.1.x tooling)
  converges its CI-gates rulesets: the GHAS `Trivy` check alone for a
  `legacy` `ci.yml`.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-tooling#<T>` exits 0 for Tasks 13, 14 and 15.
- **Procedure:** the release-record checks alone (the release installs
  vergil-tooling on the host and every running VM).
- **Acceptance:** all pass; the result records the release version.

### Tasks 17a–18h: Move a caller's `ci.yml` to `ci-gates`

One task per caller (the delivery table), all alike.

- [ ] **Step 1:** in the task's worktree, run `vrg-container-run --
  vrg-ci-workflow render > <scratch>/ci.yml` and replace
  `.github/workflows/ci.yml` with it, then carry over what the render
  does not know, as the repo's note below says. Change no other workflow.
- [ ] **Step 2:** `vrg-git grep -n -E
  'ci-(quality|security|audit|test|docs|package|version-bump)\.yml' --
  .github` prints nothing.
- [ ] **Step 3:** `vrg-container-run -- vrg-validate` passes.
- [ ] **Step 4:** commit with `vrg-commit --type ci --scope ci`. The PR's
  own CI is the check: it posts `ci / checks` and the other new checks, and
  each passes. The PR merges with the old checks no longer required (the
  ruleset is `legacy` until this merges).

Per-repo notes:

- **Every repo:** where the current `ci.yml` passes a `language:` its
  `vergil.toml` does not declare (vergil-containers, vergil-actions and
  vergil-vm: `shell`; vergil-claude-plugin: `claude-plugin`), keep that
  value. Drop the legacy inputs (`run-release`, `run-standards`,
  `container-suffix`). Keep a header comment the file has.
- **17b vergil-actions:** `uses: ./.github/workflows/ci-gates.yml`, no pin.
- **17c vergil-containers:** keep the `hadolint` and `images` jobs. In
  `.github/workflows/ci-images.yml`, replace the `evidence` job (lines
  168–257) with a job `images` (display name `images`), `needs: [select,
  build]`, `if: always()`, running
  `vergil-project/vergil-actions/actions/ci/gates/aggregate@v2.1` with
  `skippable: build` when `needs.select.outputs.has != 'true'`. No
  `emit` step remains. Its `vergil.toml` keeps `[ci].images = true`.
- **17d vergil-project/.github, 18c melete:** keep the job permissions the
  old jobs added (`issues: read`; `actions: read`) on the `ci` job.
- **18c melete:** the old `ci-security.yml@v2.1.3` pin goes with the job.
- **18a–18h:** proxy tasks; App secrets are not involved.

### Tasks 18i–18n: Pin a dormant mq-rest-admin-project caller

One proxy task per repo (the delivery table), all alike, each blocked by
Task 11.

- [ ] **Step 1:** in `.github/workflows/`, replace every `@v2.1` pin of a
  `vergil-project/vergil-actions` workflow or action with release A's
  exact tag (`v2.1.<z>`, from Task 11's result). Change nothing else: the
  inline jobs stay as they are.
- [ ] **Step 2:** `vrg-git grep -nE '@v2\.1([^.0-9]|$)' -- .github`
  prints nothing.
- [ ] **Step 3:** commit with `vrg-commit --type ci --scope ci`. The PR's
  own CI posts today's checks, which its unchanged rulesets require.

### Task 19: Converge every caller's rulesets (deployment)

Filed in vergil-tooling.

- **Intro:** a caller's CI-gates rulesets require the new checks only once
  its `ci.yml` is on `ci-gates` and `vrg-github-repo-config update` has
  run with the Task 16 tooling.
- **Preconditions:** Tasks 17a–18h closed; Task 16 closed.
- **Procedure:**
  1. Re-list each org (Global Constraints) but mq-rest-admin-project and
     add any caller missed; stop for the human if one is not on
     `ci-gates` yet.
  2. For each caller, wait for an `ops.yml` run created after its sync
     merged (`vrg-gh run list --repo <o>/<r> --workflow ops.yml --limit 1
     --json createdAt,status,conclusion`); a repo with none by the next
     day goes on the human-run list.
  3. For each caller, `vrg-github-repo-config audit --repo <o>/<r>`; a
     repo whose output names a CI-gates required check goes on the
     human-run list.
  4. Once the human has run the human-run block, audit those repos again.
- **Human-run steps:** for each repo on the list only,
  `vrg-github-repo-config update --repo <o>/<r>`, by an identity with
  admin rights, as one filled-in block.
- **Acceptance:** for every caller, the audit reports no CI-gates drift,
  so its rulesets require exactly the new checks. Other drift is listed as
  follow-ups and does not fail the task.

### Task 20: Remove the old CI workflows and the evidence actions (vergil-actions)

§7.2 release step 4.

**Files:**

- Delete: `.github/workflows/ci-quality.yml`, `ci-security.yml`,
  `ci-audit.yml`, `ci-test.yml`, `ci-docs.yml`, `ci-package.yml`,
  `ci-version-bump.yml`; `actions/ci/evidence/`; their smoke steps in
  `smoke-setup-vergil.yml`; their docs pages and nav entries
  (`workflows/ci-*.md` but `ci-gates.md`, `actions/ci-evidence-*.md`,
  `ci-gates/required-checks.md` rewritten for the new checks).
- Modify: `cd-release.yml` (delete `evidence-enforce`),
  `actions/shared/setup/vergil/action.yml` (the comment at line 94),
  `actions/shared/setup/vergil/tests/trusted-authors-env.test.sh` (lines
  51, 205, 218), `actions/shared/docs/stage/action.yml` (line 31),
  `CLAUDE.md` (lines 24–25), `README.md`, `.github/workflows/README.md`.
- Keep: any action the new workflows use (`actions/ci/matrix`, the setup
  actions, the security actions).

- [ ] **Step 1: Check that no caller uses the old workflows.** For each
  caller (re-listed, mq-rest-admin-project skipped), in its main clone:
  `vrg-git fetch origin`, then
  `vrg-git show origin/develop:.github/workflows/ci.yml | grep -cE
  'ci-(quality|security|audit|test|docs|package|version-bump)\.yml'`
  prints `0`; for each mq-rest-admin-project repo, the same `ci.yml`
  pins every `vergil-actions` reference to an exact `v2.1.<z>` tag (Tasks
  18i–18n); and no fleet repo passes `evidence-enforce` to `cd-release`.
  A missing clone, a failed read or a hit stops the task for the human.
- [ ] **Step 2: Write the failing test** in `ci-gates.test.sh`: none of the
  deleted files exists, and `vrg-git grep -l -i 'ci-evidence'` over
  `actions .github` finds nothing.
- [ ] **Step 3: Delete and update;** run the test (PASS).
- [ ] **Step 4: Completeness check:** `vrg-git grep -n -i 'evidence' --
  . ':!CHANGELOG.md' ':!releases' ':!docs/specs' ':!docs/plans'` prints
  nothing about CI evidence; list anything else it prints in the PR notes.
- [ ] **Step 5: Run the gate** and **commit** with `vrg-commit --type feat
  --scope ci`.

### Task 21: `resolve` decides the release back-merge skip (vergil-actions)

**Files:** `.github/workflows/ci-gates.yml`,
`actions/ci/gates/tests/ci-gates.test.sh`,
`docs/site/docs/workflows/ci-gates.md`.

**Interfaces:** Consumes `vrg-ci-backmerge-skip` (Task 15, released in
Task 16). `resolve` gains `permissions` `pull-requests: read` and `actions:
read`, and sets `skip`/`skip-reason` from the command's JSON when
`github.head_ref` starts with `release/post-`, writing the reason to the
job summary; a non-zero exit fails `resolve`.

- [ ] **Step 1: Write the failing tests:** every job other than `resolve`,
  `trivy` and the aggregate jobs has `needs.resolve.outputs.skip !=
  'true'` in its `if`; `semgrep` and `docs` pass on `skip=true` through the
  aggregate action; `trivy` has no skip condition, so the GHAS `Trivy`
  check is always produced; and no job in `ci-gates.yml` asks for a
  permission beyond the four that Task 14's rendered `ci` job grants.
- [ ] **Step 2: Run them to see them fail;** make the change; run them to
  pass.
- [ ] **Step 3: Run the gate** and **commit** with `vrg-commit --type feat
  --scope ci-gates`.

### Task 22: Release vergil-actions B (deployment)

- **Intro:** §7.2 release step 4, with the back-merge skip.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-actions#<T>` exits 0 for Tasks 20 and 21.
- **Procedure:** the release-record checks alone.
- **Acceptance:** both pass; the result records the release version. The
  next `release/post-*` PR in the fleet is the live check: its `resolve`
  summary states the skip decision.

### Task 23: Retire the legacy layout in the rulesets (vergil-tooling)

Once release B is out, a `legacy` `ci.yml` cannot run, so the GHAS-only
fallback would hide a broken repo.

- [ ] **Step 1: Write the failing tests:** for a `legacy` `ci.yml`,
  `vrg-github-repo-config audit` reports a drift line naming the file and
  `vrg-ci-workflow render`, and `update` exits non-zero with the same
  message and changes nothing; `_reusable_pr_contexts` and
  `_PRODUCIBLE_GATE_CATALOG` have no entry for the deleted workflows.
- [ ] **Step 2: Run them to see them fail;** make the change; run them to
  pass.
- [ ] **Step 3: Run the gate** and **commit** with `vrg-commit --type feat
  --scope github-config`.

### Tasks 24a–24c: Fixture runs

Filed in `file-tasks` once Task 22 exists:

```bash
fixture-run vergil-project/.github#2143 python-lib,rust-lib,ts-lib \
  --validates "vergil-actions v2.1 with ci-gates only and no CI evidence (the Task 22 release), with vergil-tooling from Task 16" \
  --after vergil-project/vergil-actions#<Task 22>
```

Each run's three tasks carry `Plan task: 24a python-lib`, `Plan task: 24b
rust-lib` or `Plan task: 24c ts-lib`. Acceptance, in each run's
validation: the fixture's PR posts the new checks and merges on them, and
its release runs `cd-release` to completion with no evidence step.

### Task 25: Decide phase 3 (validation)

Filed in `.github`.

- **Intro:** §7.4. Phase 3 is built only if M2 says it is worth it.
- **Preconditions:** M2 closed, its comment on the epic. The human's
  decision, attested as a comment on this task: `Phase 3: open` or
  `Phase 3: not worth doing — <reason>`.
- **Procedure:** for `open`, file the planning issue: `vrg-issue-create
  --epic planning --repo vergil-project/.github --title "Reused CI image
  keyed by lockfiles" --body-file <tmp>`, the body citing §7.4 of this
  spec and the M2 comment. For `not worth doing`, nothing is filed.
- **Acceptance:** the result records the planning issue's ref, or the
  human's reason.

### Documentation review and retrospective

- **Documentation review** (`Plan task: doc-review`, vergil-tooling, title
  `Documentation review: ci-gate-cost`), blocked by Tasks 23, 24a–24c and M2,
  and started once Task 23 is released (reset point 6).
  In vergil-tooling's site docs, rewrite the guides that describe the old
  layout or CI evidence (`guides/ci-architecture.md`,
  `guides/validation-matrix.md`, `guides/releasing.md`,
  `guides/permission-model.md`, `guides/consuming-repo-setup.md`,
  `reference/config-audit.md`, `reference/dev/release.md`,
  `reference/package-config.md`, `standards/development/rust/overview.md`)
  in this task's own PR. Check vergil-actions' site and every caller's
  docs with `vrg-git grep -n -i -E 'ci-evidence|ci-(quality|audit|test)\.yml'`;
  spawn a same-repo doc task for each hit, under the org's proxy for a
  repo in another org.
- **Retrospective** (`Plan task: retrospective`, `.github`, `--kind
  retrospective`, title `Retrospective: ci-gate-cost`), blocked by the
  documentation review and Task 25. Authored with `epic-retrospective`; it
  records the three measurements; its merge closes the epic.
