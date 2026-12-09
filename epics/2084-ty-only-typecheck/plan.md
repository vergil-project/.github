# Drop mypy and make ty the sole Python type checker — implementation plan

- **Epic:** vergil-project/.github#2084
- **Planning issue:** vergil-project/.github#2071 (review history is in its
  comments)
- **Status:** draft

> **For agentic workers:** each code task is one PR, run with
> `issue-implement`; each deployment task is run with `issue-deploy`.
> Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `vrg-validate`'s Python gate runs ty alone, at its strictest, with
ruff's annotation-presence rules over `src/` and `tests/`; every Python repo
in scope passes it, and nothing live in scope names mypy as a Vergil tool.

**Architecture:** every Python repo is prepared first with fixes that pass
both today's gate and the new one, including what the strict ty command
already reports (Tasks 2, 7–13). vergil-actions stops listing the mypy
report and is released (Tasks 3–4). Once all of that has closed, the human
attests the quiet period (Task quiet-period). Only then does vergil-tooling
change the gate, fixing what is left of its own violations in the same PR
(Task 5), and the human releases vergil-tooling straight after (Task 14).
Its docs (Task 6) follow Task 5 and need not be in that release. The gate
change is never on vergil-tooling's
`develop` before releasing it is safe, so any release that carries it,
routine or not, needs no hold. Every repo is then swept against the
released gate, removing mypy from it (Tasks 15–21). The plugin and
containers mentions are removed alongside (Tasks 22–23).

**Tech stack:** Python 3.15, ty, ruff, uv and pytest (vergil-tooling and the
Python repos); bash and its test harness (vergil-actions); MkDocs site docs.

**Spec:** [`spec.md`](spec.md) in this directory. Section references (§5.1)
are to it.

## Global Constraints

- **Minimum ty version** (§5.1): `1.3.0`, the latest ty release at planning
  time and the version vergil-tooling already locks.
- **ty gate command** (§5.1), exactly, in this order:
  `ty check --error-on-warning --config analysis.respect-type-ignore-comments=false`
  followed by one `--error <rule>` per raised rule (the [rule
  decisions](#ty-rule-decisions), in the order listed there, each under the
  name the installed ty knows: see [Renamed or removed
  rules](#renamed-or-removed-rules)), then `src tests`.
- **ruff annotation rules** (§5.1): both `ruff check` runs of LINT gain
  `--extend-select ANN001,ANN002,ANN003,ANN201,ANN202,ANN204,ANN205,ANN206`.
  ANN401 is never added. `ruff format --check` is unchanged. Nothing is
  exempted on the command line.
- **Evidence** (§5.2): the TYPECHECK evidence is `quality-ty.log` from `ty`
  alone. No report is added.
- **Preparation passes both gates** (§6): a preparation task lowers no rule
  and adds no suppression, and its PR passes today's released gate. It also
  runs the strict ty command (below) through `vrg-container-run`, once its
  ty is at the minimum, and fixes in the code every diagnostic whose fix
  passes today's gate.
- **The gate merges only when it can ship** (§6): Task 5 is blocked by the
  quiet-period task, so the strict gate is never on vergil-tooling's
  `develop` before the preparation is done and the quiet period has begun.
  No release hold is needed: whichever vergil-tooling release first carries
  it is safe to cut.
- **Fixed, not suppressed** (§5.4): a suppression is used only for a genuine
  false positive, on the one line, as `ty: ignore[<rule>]` with its reason
  (or `noqa: <code>` with its reason for ruff).
- **No mypy before the release is out** (§6): a repo other than
  vergil-tooling removes mypy only in its sweep task (Tasks 15–21).
- **Historical documents stay** (§2): release notes, changelogs, past
  epics' specs, plans and retrospectives, and completed plans are not
  edited.
- **Repos in scope** (§3.1), confirmed against each org at planning time
  (vergil-containers and vergil-python are tagged Python but carry no
  `pyproject.toml`, so the Python gate never runs on them):
  - required: vergil-project/vergil-tooling,
    vergil-project/vergil-fixture-python-app,
    vergil-project/vergil-fixture-python-lib, mnemosys-project/melete,
    logical-minds-foundry/mq-gateway-replay-lab,
    logical-minds-foundry/mq-resiliency-lab-for-linux,
    logical-minds-foundry/mq-resiliency-observability;
  - best effort: mq-rest-admin-project/mq-rest-admin-python.

## The size of the work

The annotation violations, counted with ruff 0.17.6 and the eight rules
above on each repo's `develop` at planning time. Every one is in `tests/`;
`src/` is already clean under strict mypy.

| Repo | Missing annotations | `# type: ignore` comments | ty locked |
| --- | --- | --- | --- |
| vergil-tooling | 405 | 19 | 1.3.0 |
| vergil-fixture-python-app | 0 | 0 | 1.1.0 |
| vergil-fixture-python-lib | 0 | 0 | 1.3.0 |
| melete | 58 | 1 | 0.0.69 |
| mq-gateway-replay-lab | 14 | 1 | 0.0.57 |
| mq-resiliency-lab-for-linux | 4027 | 5 | 0.0.44 |
| mq-resiliency-observability | 199 | 0 | 0.0.59 |
| mq-rest-admin-python | 0 (selects `ALL`) | 23 | 0.0.19 |

The `# type: ignore` counts cover `src/` and `tests/`, the paths the gate
checks. The comments outside them are out of scope (§5.3): the 2 in
mq-resiliency-lab-for-linux's separate uv project
`components/mq-resiliency-clients` (`src/mqrc/bench_client.py`), which the
root `pyproject.toml` excludes, and the 10 under mq-rest-admin-python's
`docs/archive/`. No task touches them.

The diagnostics that ty 1.3.0 and the raised rules add are not counted
here. Each preparation task counts them first, by running the ty gate
command of Global Constraints through `vrg-container-run` once its ty is at
1.3.0; the command runs today, before the gate exists. The splits above
(11a–11e) are sized on the annotation counts alone, so a task whose count
adds more than one reviewable PR of work proposes a split through
`issue-implement`, never a deferral.

## ty rule decisions

The ty 1.3.0 rules reference
(<https://docs.astral.sh/ty/reference/rules/>) gives each rule a default
level. `--error-on-warning` makes every `warn` rule fail the gate,
including `deprecated`, `redundant-cast`, `unused-ignore-comment`,
`unused-type-ignore-comment`, `possibly-missing-submodule`,
`redundant-condition` and `unused-awaitable`. Every `error` rule stays an
error. The gate raises these `ignore`-by-default rules with `--error`:

| Rule | Why |
| --- | --- |
| `blanket-ignore-comment` | A suppression must name its rule (§5.1). |
| `disjoint-cast` | A cast between unrelated types is a bug. |
| `division-by-zero` | A literal division by zero is a bug. |
| `dynamic-function-decorator-return` | The closest equivalent of `disallow_untyped_decorators`. |
| `invalid-legacy-positional-parameter` | Correctness. |
| `mismatched-enum-name` | Correctness; cheap. |
| `mismatched-namedtuple-name` | Correctness; cheap. |
| `mismatched-sentinel-name` | Correctness; cheap. |
| `missing-type-argument` | Replaces `disallow_any_generics`. |
| `possibly-missing-attribute` | Strictness mypy has on unions. |
| `possibly-missing-import` | As above. |
| `possibly-unresolved-reference` | As above. |
| `unsound-return` | Replaces `warn_return_any`. |
| `unsound-yield` | The same check for generators. |
| `unsupported-dynamic-base` | A class ty cannot resolve hides errors. |

Left off, each for a reason:

| Rule | Reason |
| --- | --- |
| `missing-override-decorator` | A typing-style rewrite (`@override` on every override) that strict mypy does not make; like ANN401, it is not a strictness the cutover must keep. |
| `redundant-condition-strict` | ty documents it as giving more false positives than `redundant-condition`, which the gate already enforces. |
| `truthiness-test-of-none-union` | It bans the `if value:` idiom on `str \| None`, a style rule rather than a type error, and strict mypy has no counterpart. |
| `unsound-assignment` | It rejects assigning a gradual `Any` to a declared variable, which is the explicit-`Any` question deferred to vergil-project/.github#2088. |
| `missing-direct-dependency` | In preview in 1.3.0, and dependency hygiene, not type checking. |

### Strict mypy, mapped

| Strict mypy check | Replacement in the gate |
| --- | --- |
| `disallow_untyped_defs`, `disallow_incomplete_defs` | ruff ANN001–003, ANN201–206 |
| `check_untyped_defs` | ty checks unannotated bodies by default; with the ANN rules, no function is unannotated anyway |
| `disallow_any_generics` | `missing-type-argument` |
| `warn_return_any` | `unsound-return` |
| `warn_redundant_casts` | `redundant-cast` (warn, so an error) |
| `warn_unused_ignores` | `unused-ignore-comment` (warn, so an error) |
| `disallow_untyped_decorators` | `dynamic-function-decorator-return`, the closest; Task 5 confirms its behaviour, and if it does not flag an untyped decorator, the gap is recorded |
| `disallow_untyped_calls` | Partly: the ANN rules leave no unannotated function in the repo. Calls into untyped third-party code are an accepted gap. |
| `disallow_subclassing_any` | Accepted gap: no ty 1.3.0 rule |
| `no_implicit_reexport` | Accepted gap: no ty 1.3.0 rule |
| `strict_equality` | Accepted gap: no ty 1.3.0 rule |
| `extra_checks` | Accepted gap: no ty 1.3.0 rule |
| `warn_unused_configs` | Accepted gap, unless Task 5 finds that ty already rejects an unknown key in `[tool.ty]` |
| `var-annotated` (not a flag, an error code) | Accepted gap: ty infers instead of requiring an annotation |
| `warn_unreachable` (beyond strict; mq-rest-admin-python only) | Accepted gap, unless Task 5 finds a ty 1.3.0 rule that reports unreachable code |

Task 6 writes the accepted gaps into `type-hints.md`.

### Renamed or removed rules

When a ty release renames or removes a raised rule, the old name is an
unknown rule to that ty, which reports it as a warning, so with
`--error-on-warning` it fails the gate. Repos take a newer ty at their own
pace, through their own dependency updates, so no single moment moves the
whole fleet. The gate therefore passes each raised rule under the name the
installed ty knows:

- `TY_RULE_RENAMES` lists each rename as `(version, old name, new name)`:
  from that ty version on, the gate passes the new name in place of the
  old. A rule a ty version removes is listed with no new name, and the gate
  drops it from that version on. The list is empty at 1.3.0.
- The gate already parses `ty --version` before running ty, and builds the
  `--error` list from the parsed version.
- Adding a rename does not move `TY_MINIMUM_VERSION`; repos below the
  renaming version keep passing under the old name. The PR that adds a
  rename also adds the snapshot for the renaming version, and the snapshot
  test checks each new name against it.
- An `ignore`-by-default rule a newer ty only adds is raised only by
  raising the minimum, which is a planned cutover like this epic's.

**Accepted risk** (§5.1). A repo that takes a ty newer than any version
vergil-tooling has seen, one that renames a raised rule, fails the gate
until a vergil-tooling release adds the rename. The window lasts from that
ty release until the tooling release, and affects only repos that have
updated ty in it. Renames within ty 1.x are expected to be rare.

**Accepted, not a risk to mitigate** (§5.1). `--error-on-warning` also fails on a
`warn` rule that a newer ty adds. A repo's dependency update that takes such
a ty fails its gate until the new warnings are fixed, in the same PR, before
the update merges. That is the strictness the gate intends; Task 6 documents
it.

## Review Focus

1. **A repo whose ty is below the minimum, or whose `ty --version` output
   is not the expected shape**: the gate fails before running ty, naming
   the found and minimum versions, or the unparsed text. It never crashes,
   and it never passes. Task 5 pins both.
2. **A `# type: ignore` left after the release**: it no longer suppresses
   anything, and `unused-type-ignore-comment` may report it, so it fails
   the gate. The sweeps remove or convert every one. Task 5 pins that an
   error under a `# type: ignore` still fails.
3. **A repo whose own ruff configuration selects `ALL`, or ignores `ANN`**:
   `--extend-select` must not narrow a broader selection. ruff applies the
   command line's selection after the configuration's, so a global
   `[tool.ruff.lint] ignore` of an ANN code is overridden by the gate;
   only `per-file-ignores` and `noqa` comments still win (§5.5). Task 5
   pins all three cases and confirms them under the oldest locked ruff
   (0.15.4), and Task 6 documents which suppressions work.
4. **A raised rule name that the repo's ty does not know**: the snapshot
   test in Task 5 keeps the list inside the minimum version, and the rename
   map passes each rule under the installed ty's name.
5. **Evidence from a gate that wrote no `quality-mypy.xml`**: vergil-actions
   must stage `python/typecheck` from `quality-ty.log` alone, and pass.
   Task 3 pins it.

---

## Delivery

Every task is filed under the epic, vergil-project/.github#2084, in the
repo its PR lands in. A task in another org goes under that org's proxy of
the epic: mnemosys-project (Tasks 9, 17), logical-minds-foundry (Tasks 10,
11a–11e, 12, 18–20) and mq-rest-admin-project (Tasks 13, 21). Its
`Blocked-by:` refs and the refs naming it are full refs. The plan task ID
is the `Plan task:` key that `file-tasks` writes.

| Task | Repo | Kind | What | Group | Blocked by |
|---|---|---|---|---|---|
| 1 | `vergil-project/.github` | task | Spec and plan (vergil-project/.github#2085) | - | - |
| 2 | `vergil-project/vergil-tooling` | task | Prepare: annotate tests, fix the strict ty diagnostics, remove `# type: ignore` where straightforward | - | - |
| 3 | `vergil-project/vergil-actions` | task | Drop the mypy report and tool from the `python/typecheck` evidence | - | - |
| 4 | `vergil-project/vergil-actions` | deployment | Release vergil-actions | - | 3 |
| 5 | `vergil-project/vergil-tooling` | task | The strict ty gate, with tooling's own fixes and mypy removed | - | quiet-period |
| 6 | `vergil-project/vergil-tooling` | task | Site and standards docs for the ty-only gate | - | 5 |
| 7 | `vergil-project/vergil-fixture-python-app` | task | Prepare: ty at 1.3.0 | - | - |
| 8 | `vergil-project/vergil-fixture-python-lib` | task | Prepare: ty at 1.3.0 | - | - |
| 9 | `mnemosys-project/melete` | task | Prepare: annotations, ty at 1.3.0, `# type: ignore` | - | - |
| 10 | `logical-minds-foundry/mq-gateway-replay-lab` | task | Prepare: annotations, ty at 1.3.0, `# type: ignore` | - | - |
| 11a | `logical-minds-foundry/mq-resiliency-lab-for-linux` | task | Prepare: annotate `tests/conftest.py`, `tests/fixtures/` and `tests/test_a*` to `tests/test_cli_bootstrap.py` | - | - |
| 11b | `logical-minds-foundry/mq-resiliency-lab-for-linux` | task | Prepare: annotate `tests/test_cli_box.py` to `tests/test_cli_status.py` | - | - |
| 11c | `logical-minds-foundry/mq-resiliency-lab-for-linux` | task | Prepare: annotate every test file after `tests/test_cli_status.py` up to `tests/test_m*` | - | - |
| 11d | `logical-minds-foundry/mq-resiliency-lab-for-linux` | task | Prepare: annotate `tests/test_n*` onward | - | - |
| 11e | `logical-minds-foundry/mq-resiliency-lab-for-linux` | task | Prepare: ty at 1.3.0, `# type: ignore`, the repo-wide annotation check | - | 11a, 11b, 11c, 11d |
| 12 | `logical-minds-foundry/mq-resiliency-observability` | task | Prepare: annotations, ty at 1.3.0 | - | - |
| 13 | `mq-rest-admin-project/mq-rest-admin-python` | task | Prepare (best effort): ty at 1.3.0, `# type: ignore` | - | - |
| quiet-period | `vergil-project/vergil-tooling` | validation | Quiet period before the strict gate merges, attested by the human | - | 2, 4, 7, 8, 9, 10, 11a, 11b, 11c, 11d, 11e, 12, 13 |
| 14 | `vergil-project/vergil-tooling` | deployment | Release vergil-tooling | - | 5 |
| 15 | `vergil-project/vergil-fixture-python-app` | task | Sweep: pass the released gate, remove mypy | - | 14 |
| 16 | `vergil-project/vergil-fixture-python-lib` | task | Sweep: pass the released gate, remove mypy | - | 14 |
| 17 | `mnemosys-project/melete` | task | Sweep: pass the released gate, remove mypy | - | 14 |
| 18 | `logical-minds-foundry/mq-gateway-replay-lab` | task | Sweep: pass the released gate, remove mypy | - | 14 |
| 19 | `logical-minds-foundry/mq-resiliency-lab-for-linux` | task | Sweep: pass the released gate, remove mypy | - | 14 |
| 20 | `logical-minds-foundry/mq-resiliency-observability` | task | Sweep: pass the released gate, remove mypy | - | 14 |
| 21 | `mq-rest-admin-project/mq-rest-admin-python` | task | Sweep (best effort): pass the released gate, remove mypy | - | 14 |
| 22 | `vergil-project/vergil-claude-plugin` | task | Drop mypy from the plugin's repository standards | - | - |
| 23 | `vergil-project/vergil-containers` | task | Drop mypy from the repository standards | - | - |
| doc-review | `vergil-project/vergil-tooling` | task | Documentation review: ty-only-typecheck | - | 6, 15, 16, 17, 18, 19, 20, 21, 22, 23 |
| retrospective | `vergil-project/.github` | retrospective | Retrospective: ty-only-typecheck | - | doc-review |

```mermaid
flowchart LR
  T2[2 tooling prep] --> Q
  T3[3 actions contract] --> T4[4 release actions] --> Q
  P[7-13 repo prep] --> Q[quiet-period attestation] --> T5[5 strict gate] --> T6[6 tooling docs]
  T5 --> T14[14 release tooling]
  T14 --> S[15-21 sweeps]
  S --> DR[doc-review]
  T6 --> DR
  T22[22 plugin standards] --> DR
  T23[23 containers docs] --> DR
  DR --> R[retrospective]
```

- **No coordinated release task, and no groups** (§5.2). vergil-tooling
  dogfoods its own unreleased code under the *released* vergil-actions
  (`ci-quality.yml@v2.1`). Task 5's PR stops writing `quality-mypy.xml`, so
  its own CI passes only once a vergil-actions release that no longer lists
  that report is out. Task 4 (release actions) therefore comes before
  Task 5, through the quiet-period task, and the attestation (§6) is a
  validation task of its own, `quiet-period`, which the human closes before
  Task 5 starts, and which Task 14 checks was closed first. In the window
  between Tasks 4 and 14, the fleet's gate still writes `quality-mypy.xml`
  but the evidence no longer lists it, which the anti-goal allows.
- **The strict gate merges only once it can be released.** There is no
  mechanism that holds vergil-tooling releases, and vergil-tooling releases
  often, so a gate merged early would ship with the next routine release.
  Task 5 therefore waits for every preparation task and the quiet period,
  and Task 14 follows it directly. Nothing is gained by merging the gate
  earlier. The cost is that the quiet period covers Tasks 5 and 6, so
  Task 2 lands as much of tooling's fixing as passes today's gate, leaving
  Task 5 the gate change and what only the new gate allows.
- **Preparation tasks are standalone, except Task 11e.** Each passes
  today's gate on its own, so none waits on another. The four
  lab-for-linux annotation sub-tasks (11a–11d) touch disjoint files. They
  split about 4,000 mechanical annotations into PRs of about 1,000 each.
  Task 11e waits for all four: it raises ty and runs the strict ty command
  over the whole repo, and ty reports most of what it finds in `tests/`
  only once the parameters there are annotated, so its count, which sizes
  the sweep (Task 19), is accurate only after them, and its fixes do not
  touch files the annotation PRs are changing.
- **Best effort (Tasks 13 and 21).** If either runs into trouble, the task
  files the remaining work as a task under mq-rest-admin-python's ad-hoc
  epic (`vrg-issue-create --epic adhoc --repo
  mq-rest-admin-project/mq-rest-admin-python`), records its ref, and closes.
  The quiet-period task and the doc review wait only for the task to close,
  not for the remaining work.
- **No fixture run.** The two Python fixtures are swept directly (Tasks
  15–16), against the released gate, and that sweep is the check a fixture
  run's validation would make.
- **No follow-on brainstorm task.** The follow-ons are already captured:
  banning explicit `Any` (vergil-project/.github#2088), and the planned
  exception-management work (§5.5).

### Filing outside this epic

- **diogenes** (§3.1): `file-tasks` files one task under
  diogenes-project/diogenes's ad-hoc epic, `vrg-issue-create --epic adhoc
  --repo diogenes-project/diogenes`, titled `Move to the ty-only Python
  gate when diogenes is revived`. Its body says that the repo is still on
  Vergil v2.0, and that before it takes v2.1 it needs the work of Tasks 9 and
  17 (annotations, ty at the minimum, `# type: ignore` converted, mypy
  removed). It carries no `Plan task:` key; its ref is recorded in the
  `file-tasks` progress comment.

## Reset points

1. **After Task 3 merges (Task 4).** The human releases vergil-actions with
   `vrg-release`.
2. **The quiet-period task.** Once Tasks 2, 4 and 7–13 have closed, the
   human attests the quiet period on the quiet-period task, which closes.
   Only then do Tasks 5 and 6 start.
3. **Task 14.** Once Task 5 has merged, the human releases vergil-tooling
   with `vrg-release`, straight away, without waiting for Task 6.
4. **Tasks 13 and 21, on trouble.** The human confirms that the remaining
   mq-rest-admin-python work moves to its ad-hoc epic.

---

### Task 2: Prepare vergil-tooling (vergil-tooling)

**Files:**

- Modify: `tests/**/*.py` (the 405 missing annotations)
- Modify: the `src/` and `tests/` files carrying `# type: ignore`

The ANN run and the strict ty command are this task's failing checks: RED
is their recorded counts, GREEN is both reporting nothing that today's gate
lets the task fix. No refactor step is required: the annotations are
mechanical, and shared type aliases across them would only widen the diff.

- [ ] **Step 1 (RED):** Run the eight ANN rules over the repo, through
  `vrg-container-run`, and confirm the count is about 405, all of them in
  `tests/`. Record the count in the PR body.
- [ ] **Step 2 (GREEN):** Annotate every reported function. Fixtures and helpers
  get real types, never `Any`, wherever the type is known. ruff's unsafe
  fixes may add `-> None`; check each one.
- [ ] **Step 3:** For each `# type: ignore`, try to fix the code so mypy
  no longer needs it, and remove the comment. Leave in place any whose fix
  is not straightforward: Task 5 converts it.
- [ ] **Step 4: The strict ty diagnostics.** RED: run the ty gate command
  of Global Constraints, for ty 1.3.0, through `vrg-container-run`, and
  record its count. GREEN: fix in the code every diagnostic whose fix
  passes today's gate. Record in the PR body the count of what is left for
  Task 5 (diagnostics under a `# type: ignore`
  that Step 3 left, and any whose fix today's gate rejects). If the fixes are
  more than one reviewable PR, propose a split.
- [ ] **Step 5:** `vrg-container-run -- vrg-validate` passes (today's gate,
  strict mypy included), and the ANN run reports nothing.
- [ ] **Step 6:** Commit with `vrg-commit`.

### Task 3: Drop the mypy report from the evidence contract (vergil-actions)

**Files:**

- Modify: `actions/ci/evidence/reports/reports.sh` (the header table at line
  16, `python/typecheck` reports at line 260, tools at line 356)
- Modify: `actions/ci/evidence/reports/tests/reports.test.sh`
- Modify: `docs/site/docs/workflows/ci-quality.md`,
  `docs/site/docs/actions/ci-evidence-reports.md`

- [ ] **Step 1: Write the failing tests.** In `reports.test.sh`:
  `case_tools python typecheck '[{"name":"ty"}]'`; a staging case,
  `python-typecheck-stages-ty-only`, whose workspace holds
  `quality-ruff.json quality-ty.log` and no `quality-mypy.xml`, and which
  stages `quality-ty-1.0.log` and passes. Update every other case that lists
  `quality-mypy.xml` or `mypy`. Keep a case where a stray
  `quality-mypy.xml` in the workspace is not staged for `python/typecheck`.
- [ ] **Step 2:** Run the suite; the new cases fail.
- [ ] **Step 3:** `python/typecheck` lists `quality-ty.log` alone, its
  tools `[{"name":"ty"}]`, and the header row reads
  `python  typecheck  quality-ty.log*  ty`.
- [ ] **Step 4:** The suite passes; the two site pages name ty alone for
  Python typecheck.
- [ ] **Step 5: Refactor.** Fold the `reports.test.sh` cases that now
  differ only in the mypy file they once listed, and remove any fixture no
  case uses. The suite still passes.
- [ ] **Step 6:** `vrg-container-run -- vrg-validate` passes; commit.

### Task 4: Release vergil-actions (deployment)

- **Intro:** Task 5's PR stops writing `quality-mypy.xml`, and
  vergil-tooling's own CI runs the released vergil-actions, so the actions
  release that stops requiring it must be out before Task 5 can pass CI.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-actions#<Task 3>` exits 0.
- **Procedure:** nothing is left over after the release. The task is the
  release's gate.
  1. Confirm the `v2.1` tag's `actions/ci/evidence/reports/reports.sh`
     carries no `mypy`:
     `vrg-git -C <vergil-actions main clone> fetch --tags origin` and
     `vrg-git -C <clone> grep -c mypy v2.1 -- actions/ci/evidence/reports/reports.sh`.
- **Acceptance:** the grep finds no match (exit 1); the result records the
  release version.

### Task 5: The strict ty gate (vergil-tooling)

**Files:**

- Modify: `src/vergil_tooling/lib/languages.py` (`MYPY_REPORT`,
  `PYTHON_REPORT_FILES`, `_TRANSCRIPTS`, `TOOL_EVIDENCE`, the Python
  `_REGISTRY` LINT and TYPECHECK entries, the comments naming
  `MYPY_REPORT`)
- Create: `src/vergil_tooling/lib/ty_gate.py`
- Create: `src/vergil_tooling/data/ty/rules-1.3.0.txt`
- Create: `src/vergil_tooling/lib/ty_rule_snapshot.py`,
  `tests/vergil_tooling/test_ty_rule_snapshot.py`
- Create: `scripts/ty_rule_snapshot.py`, a thin wrapper
- Modify: `src/vergil_tooling/bin/vrg_validate.py` (`_command_stage`,
  `_run_gate_command`, `_run_transcribed`, the gate stage that passes
  `run_cmd`, the comment at line 228)
- Modify: `src/vergil_tooling/data/gitignore/python`,
  `tests/vergil_tooling/test_gitignore.py`
- Modify: `tests/vergil_tooling/test_languages.py`,
  `test_report_emission.py`, `test_vrg_validate.py`,
  `tests/vergil_tooling/fixtures/update_deps/vrg-validate-typecheck-failure.*`
- Create: `tests/vergil_tooling/test_ty_gate.py`
- Modify: `pyproject.toml` (mypy out of `dev`, `[tool.mypy]` removed),
  `uv.lock`
- Modify: whatever the new gate reports in `src/` and `tests/`

**Interfaces:**

- Produces, in `lib/ty_gate.py`:
  - `TY_MINIMUM_VERSION: tuple[int, int, int] = (1, 3, 0)`
  - `TY_RAISED_RULES: tuple[str, ...]`, the fifteen rules of the [rule
    decisions](#ty-rule-decisions), in that order, under their 1.3.0 names
  - `TY_RULE_RENAMES: tuple[tuple[tuple[int, int, int], str, str | None], ...]`,
    the [rename map](#renamed-or-removed-rules), `(version, old, new)`, new
    `None` for a removed rule; empty at 1.3.0
  - `ANN_RULES: tuple[str, ...]`, the eight ruff codes
  - `ty_check_argv(version: tuple[int, int, int]) -> list[str]`, the exact
    command of Global Constraints for the installed ty `version`, each
    raised rule renamed or dropped by every `TY_RULE_RENAMES` entry at or
    below `version`
  - `parse_ty_version(text: str) -> tuple[int, int, int]`, raising
    `TyVersionError` on any text that does not match
    `^ty (\d+)\.(\d+)\.(\d+)(?:[ +].*)?$` on its first line
  - `class TyVersionError(ValueError)`
- `Transcript` gains two fields:
  - `min_version: tuple[int, int, int] | None = None`;
  - `build_cmd: Callable[[tuple[int, int, int]], list[str]] | None = None`,
    which rebuilds the command from the version the probe parsed.

  The Python TYPECHECK transcript sets `min_version` to
  `TY_MINIMUM_VERSION` and `build_cmd` to `ty_check_argv`. Every other
  transcript leaves both `None`, and runs as today. The Python TYPECHECK
  entry of `_REGISTRY` holds `ty_check_argv(TY_MINIMUM_VERSION)`.
- The probe moves ahead of the console line. Today `_command_stage` prints
  `Running (<label>):` before it calls `run_cmd`, and the version probe runs
  later, inside `_run_transcribed`, so the line could not name a rebuilt
  command. In `vrg_validate.py`:
  - `PreparedCommand`, a frozen dataclass of `cmd: list[str]` and `probes`,
    each version command with its output and whether it ran.
  - `_prepare_transcribed(cmd, transcript) -> PreparedCommand | int` runs
    each of the transcript's version commands once (`_probe_version`).
    Where the transcript has `min_version` or `build_cmd`, it parses the
    first one's output, checks the minimum and builds the command, and on a
    failed probe, an unparsed version or a version below the minimum it
    prints the error and returns 1. Otherwise it returns the
    `PreparedCommand`.
  - `_command_stage` gains an optional `prepare: Callable[[list[str]],
    PreparedCommand | int] | None = None`, called for each command before
    its `Running (<label>):` line. A returned int is that command's result,
    and the command does not run. Otherwise the line prints
    `PreparedCommand.cmd`, and `run_cmd` receives the `PreparedCommand`.
    Without `prepare`, the stage runs as today.
  - The Python gate stage passes a `prepare` that finds the command's
    transcript with `command_transcript` and calls `_prepare_transcribed`,
    or wraps the command unchanged when it has none. `_run_gate_command`
    and `_run_transcribed` take the `PreparedCommand`, and
    `_run_transcribed` writes its recorded probes to the transcript in
    place of probing again. A failed probe on a transcript with no
    `min_version` still fails the command after it runs, as today.
  - Both functions read only the transcript's fields, never its tool
    name.

- [ ] **Step 1: The snapshot generator, test first.** The logic lives in
  `lib/ty_rule_snapshot.py`, under the gate's lint, type check and tests;
  `scripts/ty_rule_snapshot.py <ty-version> <ruff-commit>` only parses its
  arguments, fetches `ty.schema.json` from the astral-sh/ruff commit that
  the ty release's `ruff` submodule pins, and calls it.
  - **RED:** in `test_ty_rule_snapshot.py`, with sample schema text: the
    output is the property names of `definitions.Rules.properties`, without
    `all`, sorted, one per line, under a header comment naming the ty
    version, the commit and the source URL; and the parse raises on a
    missing `definitions.Rules`, on an empty rule list, and on text that is
    not JSON. Run them; they fail.
  - **GREEN:** implement the parse and the writer, which writes
    `src/vergil_tooling/data/ty/rules-<version>.txt`. The wrapper fails
    loudly, with a non-zero exit, on a schema it cannot fetch. The tests
    pass.
  - Generate `rules-1.3.0.txt` with the wrapper.
- [ ] **Step 2: Write the failing tests** in `test_ty_gate.py`:
  - `test_raised_rules_exist_in_minimum_snapshot`: every
    `TY_RAISED_RULES` name is a line of the snapshot whose file name carries
    `TY_MINIMUM_VERSION`, and a snapshot for exactly that version exists.
  - `test_renames_exist_in_their_snapshot`: for each `TY_RULE_RENAMES`
    entry, a snapshot for its version exists, its new name (if any) is a
    line of it and its old name is not.
  - `test_ty_check_argv_exact`: `ty_check_argv((1, 3, 0))` equals the
    Global Constraints command, `src tests` last.
  - `test_ty_check_argv_applies_renames`: with `TY_RULE_RENAMES`
    monkeypatched to one rename and one removal at `(1, 4, 0)`,
    `ty_check_argv((1, 3, 0))` passes the old names, and
    `ty_check_argv((1, 4, 0))` passes the new name and drops the removed
    rule.
  - `test_parse_ty_version`: `"ty 1.3.0 (abc123 2026-11-30)"` gives
    `(1, 3, 0)`, and so does `"ty 1.3.0"`. `""`, `"ty"`, `"ruff 1.3.0"`
    and `"ty 1.3"` each raise `TyVersionError`.
  - In `test_vrg_validate.py`: with ty reporting `ty 1.2.9`, the
    TYPECHECK command returns 1 without running `ty check`, and prints
    `error: ty 1.2.9 is older than the minimum 1.3.0 the gate requires`. With
    `ty 1.3.0` it runs the command. With unparseable output it returns 1 and
    prints the text it could not parse. With a rename in effect for the
    installed version, the `Running (typecheck):` line and the
    transcript's `$ …` line both name the rebuilt command, and
    `ty --version` runs once. A transcript with no `build_cmd` runs its
    registry command unchanged, and a stage with no `prepare` prints and
    runs its commands as today.
  - In `test_languages.py`: Python TYPECHECK is the `ty_check_argv`
    command alone.
    Both LINT `ruff check` commands carry `--extend-select` with
    `",".join(ANN_RULES)`. `MYPY_REPORT` is gone from `PYTHON_REPORT_FILES`,
    and TYPECHECK in `TOOL_EVIDENCE` is `{"ty": (TY_REPORT,)}`.
  - `test_type_ignore_does_not_suppress` (runs ty when it is installed, as
    `test_report_emission.py` does): a file with `x: int = "a"  # type:
    ignore` fails under `ty_check_argv(TY_MINIMUM_VERSION)`.
  - `test_extend_select_keeps_select_all`: under a `pyproject.toml` with
    `select = ["ALL"]`, the gate's ruff command still reports an ERA001
    violation, so `--extend-select` narrowed nothing.
  - `test_extend_select_overrides_global_ignore`: under
    `[tool.ruff.lint] ignore = ["ANN"]`, the gate's ruff command still
    reports an unannotated function.
  - `test_per_file_ignore_still_wins`: under a `per-file-ignores` entry
    of `ANN` for the file, the gate's ruff command reports nothing for it.
  - `test_gitignore.py`: the frozen python patterns lose `.mypy_cache/`
    and `quality-mypy.xml`.
- [ ] **Step 3:** Run them; they fail.
- [ ] **Step 4: Implement.** `languages.py` uses `ty_gate`, and the
  gitignore fragment drops both mypy lines. `_prepare_transcribed` checks
  `min_version` against the parsed output of the transcript's first version
  command, before the console line and before the command runs. Where the
  transcript has a `build_cmd`, it builds `build_cmd(<parsed version>)` in
  place of the registry command, and the stage prints that command, so the
  console and the transcript agree. `_run_transcribed` writes the probe
  output to the transcript as today, from the `PreparedCommand`. The parse
  pins `LC_ALL=C` on the probe. Update the
  remaining mypy tests and the `update_deps` fixture transcript to the ty
  command.
- [ ] **Step 5:** The tests pass.
- [ ] **Step 5a: Refactor.** Leave one probe path: `_run_transcribed`
  takes its probes only from the `PreparedCommand`, with no probing of its
  own left beside `_prepare_transcribed`. The `Transcript` fields and the
  `ty_gate` constants each have a single source, with no copy of the rule
  list, the ANN codes or the minimum version elsewhere. The tests still
  pass.
- [ ] **Step 6: Fix tooling under its new gate.** Remove mypy from
  `pyproject.toml` and `uv.lock` (`uv lock`). Run
  `vrg-container-run -- vrg-validate`, and fix every diagnostic in the code.
  Task 2 has already fixed what passes today's gate, so what is left is
  mostly what only the new gate allows. Convert each remaining
  `# type: ignore` to `ty: ignore[<rule>]` with its reason, or remove it.
  If the fixes are more than one reviewable PR, propose a split, in one
  direction only: vergil-tooling's CI validates its own PR head, so the
  gate change and every fix it needs land together. A split peels off fix
  PRs that pass today's gate and land first, inside the quiet period; the
  gate PR itself is never split.
- [ ] **Step 7: Confirm the mapping.** Check that
  `dynamic-function-decorator-return` flags an untyped decorator on a typed
  function, whether ty 1.3.0 rejects an unknown `[tool.ty]` key, and
  whether any ty 1.3.0 rule reports unreachable code (`warn_unreachable`).
  Record the three answers in the PR body for Task 6.
- [ ] **Step 7a: Confirm the ruff selection under the oldest locked ruff.**
  The three selection tests of Step 2 run tooling's own ruff. Run the same
  three cases under ruff 0.15.4, the oldest ruff a repo of §3.1 locks
  (mq-rest-admin-python), through `vrg-container-run`, and record the
  results in the PR body. If any case behaves differently, record the
  oldest ruff version under which all three hold as the minimum ruff, and
  each sweep (Tasks 15–21) raises its repo's ruff to it.
- [ ] **Step 8:** `vrg-container-run -- vrg-validate` passes, and writes no
  `quality-mypy.xml`. Commit.

### Task 6: Site and standards docs (vergil-tooling)

**Files:** under `docs/site/docs/`: `standards/development/python/type-hints.md`,
`overview.md`, `ty-migration-plan.md`;
`standards/development/tool-ownership.md`;
`reference/cli-tools-overview.md`; `guides/ci-evidence-convention.md`;
`standards/development/cpp/toolchain-and-warnings.md`.

- [ ] **Step 1:** `type-hints.md` states what the gate enforces: ty at its
  strictest with the fifteen raised rules and the warnings-as-errors switch,
  annotations required in `src/` and `tests/` (the eight ANN codes),
  `ty: ignore[<rule>]` as the only suppression comment ty honours, the
  minimum ty version 1.3.0, how a renamed rule is handled, that a ty
  upgrade can add warnings which must be fixed before that update merges,
  which ruff suppressions still work against the ANN rules
  (`per-file-ignores` and `noqa`, not a global `ignore`), which ty
  configuration still weakens the gate (a `[tool.ty.rules]` entry that
  sets a `warn` rule to `ignore`, `[[tool.ty.overrides]]`, and a `src`
  exclude), and the accepted gaps of [Strict mypy, mapped](#strict-mypy-mapped),
  as Task 5's PR settled them. The ruff and ty suppressions it lists are
  exceptions, left to the planned exception-management work (§5.5).
- [ ] **Step 2:** `ty-migration-plan.md` is marked complete, with a closing
  note that Phase 5 shipped in epic vergil-project/.github#2084. The other
  pages drop mypy as a Vergil tool. The C++ page keeps mypy only if it is a
  comparison, not a claim that Vergil runs it.
- [ ] **Step 3:** `vrg-container-run -- vrg-validate` passes; commit.

### Tasks 7–13: Prepare each Python repo

One task per row of the Delivery table, each in its own repo. Each passes
today's gate, and lowers no rule. As in Task 2, the ANN run and the strict
ty command are the failing checks: RED is their recorded counts (Steps 3
and 5 record them before fixing), GREEN is the fixes. No refactor step is
required, for the same reason.

- [ ] **Step 1:** Raise ty to `>=1.3.0` in the dev group (unless the repo
  pins: then pin `1.3.0`), and `uv lock`. Not in Tasks 11a–11d. Where the
  lock is already at 1.3.0 or above (vergil-fixture-python-lib, and
  vergil-fixture-python-app once its dependency update takes it), the step
  only adds the `>=1.3.0` floor; Step 2 still runs.
- [ ] **Step 2:** Run `vrg-container-run -- vrg-validate`, and fix every
  diagnostic the new ty reports, in the code.
- [ ] **Step 3:** Run the eight ANN rules over the files the task names
  (Tasks 9, 10, 11a–11d and 12), record the count in the PR body, and
  annotate every function they report. Task 11e runs them over the whole
  of `src/` and `tests/`, which covers the modules of `tests/` that no
  annotation task names (`tests/__init__.py`, `tests/boxfleet.py`,
  `tests/fakes.py` and `tests/rhel_iso_tree.py`) and anything that landed
  while 11a–11d were open.
- [ ] **Step 4:** Remove each `# type: ignore` whose fix is straightforward
  (Tasks 9, 10, 11e and 13). Leave the rest for the sweep.
- [ ] **Step 5: The strict ty diagnostics** (not in Tasks 11a–11d, whose
  ty is not yet at the minimum; Task 11e, which follows them, runs it for
  the whole repo). Run
  the ty gate command of Global Constraints, for ty 1.3.0, through
  `vrg-container-run`, and record its count. Fix in the code every diagnostic whose fix passes
  today's gate. Record in the PR body the count of what is left for the
  sweep (diagnostics under a `# type: ignore` that Step 4 left, and any
  whose fix today's gate rejects). If the fixes are more than one
  reviewable PR, propose a split.
- [ ] **Step 6:** `vrg-container-run -- vrg-validate` passes, and the ANN
  run over the task's files reports nothing. Commit.

Task 13 is best effort (see Delivery).

### Task quiet-period: Quiet period before the strict gate merges (validation)

Filed with `--kind validation` in vergil-project/vergil-tooling, and run
with `issue-validate`. It has no PR; the human's attestation closes it. It
blocks Task 5, and its close time is what Task 14 checks the release
against.

- **Intro:** the strict gate turns on in every repo on `v2.1` with the
  first vergil-tooling release that carries it, and vergil-tooling releases
  often. So the gate merges only once releasing it is safe: after every
  repo's preparation, and once the quiet period has begun. The quiet period
  keeps new violations from landing between the attestation and the
  release (§6). A violation that lands in a repo after its preparation
  merged and before the attestation is not stopped by it: Task 5 fixes it
  in vergil-tooling, and the repo's sweep (Tasks 15–21) everywhere else.
- **Preconditions:**
  - Tasks 2, 4 and 7–13 are closed
    (`vrg-gh issue view <ref> --json state`).
  - Human-attested, as a comment on this task: no agent is developing in
    any repo of §3.1, vergil-tooling included, and the other active epics
    are paused there. The one exception is this epic's Tasks 5 and 6 in
    vergil-tooling, and any fix PR split off Task 5. The pause ends, in
    each repo, when its sweep (Tasks 15–21) merges; in vergil-tooling,
    which has no sweep, when Task 14 records the release.
- **Procedure:** confirm each precondition; nothing else runs.
- **Acceptance:** every precondition holds; the result names the
  attestation comment.

### Task 14: Release vergil-tooling (deployment)

- **Intro:** the release turns on the strict gate in every repo on `v2.1`
  at once. The human cuts it as soon as Task 5 has merged; a routine
  release that happens to carry it first is equally safe, and this task
  then records that one. The sweeps need only the gate, so Task 6's docs
  need not be in this release: they ship with whichever release follows
  their merge, before the documentation review.
- **Preconditions:**
  - `vrg-release-record check vergil-project/vergil-tooling#<Task 5>` exits
    0.
  - The quiet-period task is closed as completed, and its `closedAt`
    (`vrg-gh issue view <ref> --json state,stateReason,closedAt`) is
    earlier than the release's publication time
    (`vrg-gh release view <tag> --repo vergil-project/vergil-tooling
    --json publishedAt`). A release published first is an unmet
    precondition, reported to the human.
- **Procedure:** the release installs the host and VM tooling. Confirm
  each precondition; nothing runs in any repo. Whether the released gate is
  in place is checked by each sweep's first step (Tasks 15–21), in its own
  worktree.
- **Acceptance:** every precondition holds. The result records the release
  version, and names vergil-tooling's own managed-files sync PR that drops
  `.mypy_cache/` and `quality-mypy.xml` from its `.gitignore` fence: merged,
  or open, by its ref. Tooling has no sweep, so this task tracks its fence.

### Tasks 15–21: Sweep each Python repo

One task per repo. Each is the repo's first PR after the release, and the
other epics paused there wait for it.

- [ ] **Step 1 (RED):** In the task's worktree on a fresh `develop`, run
  `vrg-container-run -- vrg-validate`, confirm from `quality-ty.log` that
  it is the released gate, and record what it reports in the PR body. The
  later steps are GREEN; no refactor step is required.
- [ ] **Step 2:** Convert each remaining `# type: ignore` to
  `ty: ignore[<rule>]` with its reason, or fix the code and remove it. If
  Task 5 Step 7a recorded a minimum ruff, raise the repo's ruff to it, and
  `uv lock`.
- [ ] **Step 3:** Fix every other diagnostic in the code. If the fixes are
  more than one reviewable PR, propose a split.
- [ ] **Step 4:** Remove mypy from the dev group and the `[tool.mypy]`
  block, and `uv lock`. Leave the `.gitignore` fence alone: the nightly
  `vrg-github-repo-config update` sync PR changes it. The live docs already
  known to name mypy as a Vergil tool are changed in the same PR:
  - Tasks 15–16 (the fixtures): `docs/site/docs/index.md`.
  - Task 17 (melete): `docs/repository-standards.md`, and the comment on
    the dev dependency group in `pyproject.toml` that says the typecheck
    stage runs both ty and mypy.
  - Task 21 (mq-rest-admin-python): `CLAUDE.md`,
    `docs/site/docs/development/quality-gates.md`,
    `docs/site/docs/development/developer-setup.md`,
    `docs/site/docs/development/contributing.md`,
    `docs/site/docs/ai-engineering.md` and
    `docs/standards-compliance-gates.md`. If Task 21's work moves to the
    ad-hoc epic, these files move with it.
- [ ] **Task 19 only (mq-resiliency-lab-for-linux):**
  `tests/test_python_pin.py::test_ruff_and_mypy_target_the_floor` reads
  `[tool.mypy] python_version`, which Step 4 removes. Keep the floor
  guard: rename the test for ruff and ty, and assert instead that no
  `[tool.ty.environment] python-version` is set, or that it equals the
  floor, so ty's target stays the `requires-python` floor. Write the new
  assertion first, and show it fails against a `pyproject.toml` whose
  `[tool.ty.environment] python-version` is set off the floor, before the
  mypy assertion is removed.
- [ ] **Step 5:** `vrg-container-run -- vrg-validate` passes; commit.
- **Acceptance**, on top of the merged PR: the repo's managed-files sync
  PR, with the fence without the mypy lines, has merged, or the task names
  the open sync PR in its closing comment.

Task 21 is best effort (see Delivery).

### Task 22: The plugin (vergil-claude-plugin)

**Files:** `docs/repository-standards.md` (line 112).

Two mentions stay, on purpose:

- `hooks/scripts/lib/host-container-tools.sh` keeps `mypy`. The list names
  tools that must run in the container, which the host/container-split
  hook warns about when run bare on the host. It is not a list of tools
  Vergil runs (it already keeps `black` and `isort`), and repos that still
  carry mypy keep the warning.
- `docs/site/docs/hooks/index.md` lines 688 and 696 describe an earlier,
  removed hook that ran mypy. They are a historical description and are
  not edited; the documentation review treats them as historical.

- [ ] **Step 1:** The standards example reads `(no ruff, ty, pytest,
  etc.)`.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` passes; commit. The
  change ships with the plugin's next ordinary release; nothing waits on
  it.

### Task 23: The containers docs (vergil-containers)

**Files:** `docs/repository-standards.md` (line 82),
`docs/site/docs/operations/repository-standards.md` (line 91).

- [ ] **Step 1:** Both read `(no ruff, ty, pytest, etc.)`.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` passes; commit.

### Documentation review and retrospective

- **Documentation review** (`Plan task: doc-review`, vergil-tooling, title
  `Documentation review: ty-only-typecheck`), blocked by Tasks 6 and 15–23.
  Search every in-scope repo's live docs, and the comments in its live
  configuration files (`pyproject.toml` and the like), for `mypy`
  (historical documents excluded, §2), and check `type-hints.md` against
  the gate as released. Fix
  the tooling docs in this task's own PR. For any other repo that drifted,
  spawn a same-repo doc task under the epic, or under its org's proxy.
- **Retrospective** (`Plan task: retrospective`, `.github`, `--kind
  retrospective`, title `Retrospective: ty-only-typecheck`), blocked by the
  documentation review. Authored with `epic-retrospective`; its merge
  closes the epic.

## Evolution during execution

**2026-12-08: mq-rest-admin-project leaves the epic.** The org has been
inactive for months, so the epic keeps to vergil-project, mnemosys-project
and logical-minds-foundry. Tasks 13 and 21
(mq-rest-admin-project/mq-rest-admin-python#538 and #539) close as moved,
and one task carries their work under the repo's ad-hoc epic:
mq-rest-admin-project/mq-rest-admin-python#540. That task is blocked by the
vergil-tooling release and also needs the repo's CLAUDE.md template sync
first, since the task-dispatch hook refused Task 13 for missing template
markers. Authority: the human's ruling N0.1 on the epic,
<https://github.com/vergil-project/.github/issues/2084#issuecomment-7531003930>
(plan reset point 4).

**2026-12-08: three filelock bump tasks added.** filelock 4.2.4 in `uv.lock`
failed the audit stage on develop in the three logical-minds-foundry repos,
blocking Tasks 10, 11a-11d and 12. One lock-only task per repo was added
under logical-minds-foundry/.github#443:
logical-minds-foundry/mq-gateway-replay-lab#361,
logical-minds-foundry/mq-resiliency-lab-for-linux#1778 and
logical-minds-foundry/mq-resiliency-observability#107. Each repo's
preparation tasks ran only after its bump merged. Authority: the human's
ruling N0.2 on the epic, the same comment as above
(<https://github.com/vergil-project/.github/issues/2084#issuecomment-7531003930>).

**2026-12-08: the ty gate command runs through uv in the container.** `ty` is
not on the container PATH, so the plan's command runs as
`vrg-container-run -- uv run ty check ...` with the same arguments.
Authority: the human's ruling N0.2 on vergil-project/vergil-fixture-python-app#115.
The wording fix itself is a documentation-review item on
vergil-project/vergil-tooling#5814.

**2026-12-09: the up-front quiet period becomes two short windows.**
vergil-tooling cannot be paused for long while other epics fix bugs there,
and the preparation left almost nothing for the sweeps. The new windows are
a vergil-tooling freeze from the human's confirmation on Task 5 until Task 14
records the release, and, in each other in-scope repo, a pause from the
release until its sweep merges. The quiet-period task closed on the human's
scope change, and Task 5 started before the freeze. Its run stops before
merge review until the human confirms the freeze, then rebases and fixes
what landed meanwhile. Authority: the human's Scope change comments on
vergil-project/vergil-tooling#5812 and vergil-project/vergil-tooling#5809.
