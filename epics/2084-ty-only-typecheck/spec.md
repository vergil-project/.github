# Drop mypy and make ty the sole Python type checker — design

- **Epic:** vergil-project/.github#2084
- **Planning issue:** vergil-project/.github#2071 (review history is in its comments)
- **Status:** draft

## 1. Intent

Remove mypy from Vergil entirely and make ty the fleet's only Python type
checker. ty has reached a production 1.0 release, and its authors recommend
it as the way forward. Vergil runs both checkers today, but mypy was kept
only until ty could replace it, as the Phase 5 cutover of the tooling repo's
`ty-migration-plan.md` foresaw.

The cutover must not weaken the gate. Today every Python repo in the fleet
runs mypy with `strict = true`, which rejects unannotated functions. ty, run
on its defaults, does not enforce that annotations are present, and ruff's
annotation rules are not enabled in the fleet's own repos. Dropping mypy as
things stand would loosen the Python gate without anyone deciding to.

The aim is not to make ty behave like mypy. It is to move from mypy at its
strictest to ty at its strictest: raise the bar as high as ty supports, have
the gate enforce it, and close a gap with ruff where ruff already covers it.
The strictness moves from a setting each repo chooses in its own
`pyproject.toml` into the gate itself.

## 2. Goals, non-goals, anti-goals

### Goals

- `vrg-validate`'s Python gate runs no mypy, and ty is its only type checker.
- ty runs at its strictest: every ty rule that is reasonable to enforce is
  raised to an error, and every warning is an error.
- ruff's annotation-presence rules require every function in `src/` and
  `tests/` to be annotated, the gap ty does not cover.
- The gate turns these rules on itself, the same for every Python repo, and
  requires a minimum ty version.
- Every Python repo in scope (§3.1) is brought onto the new gate clean, with
  no mypy left in it.
- No live code, configuration, template, hook or human-facing doc in scope
  names mypy as a tool Vergil uses.

### Non-goals

- Making ty behave like mypy. A strict-mypy check that neither ty nor ruff
  supports is an accepted gap, not something this epic builds; the plan
  records each one (§7).
- Banning explicit `Any` (ruff's ANN401). Strict mypy allows it, and removing
  it is a large rewrite; it is captured separately as
  vergil-project/.github#2088.
- Preventing a repo from lowering the rules through its own configuration or
  suppression comments (§5.5).
- Moving Python's dependency management into the gate: each repo keeps
  managing its ty version in its own `pyproject.toml`.
- Rewriting history: release notes, changelogs, past epics' specs, plans and
  retrospectives, and completed plans that mention mypy stay as they are.
- Moving Python to centrally shipped tool configuration files, as Rust and
  TypeScript use (see §4, option C).
- Repos outside the scope of §3.1.

### Anti-goals

- A gate that passes a function strict mypy would have rejected for a
  missing or incomplete annotation (mypy's `disallow_untyped_defs` and
  `disallow_incomplete_defs`). Strict mypy's other annotation checks, such
  as a variable it cannot infer (`var-annotated`) or a generic without type
  parameters (`disallow_any_generics`), are enforced where the minimum ty
  version has a rule for them, and are otherwise accepted gaps in the
  mapping of §7.
- Violations that the stricter rules expose deferred to follow-up issues in a
  required repo. They are fixed inside this epic (§5.4).
- A release in which vergil-actions requires a report that the
  vergil-tooling release in use does not write.

## 3. Context

```mermaid
flowchart LR
  T["vergil-tooling<br/>vrg-validate Python gate"] -->|writes reports| R["vergil-actions<br/>reports.sh evidence"]
  P["vergil-claude-plugin<br/>host-container-tools hook"] -.->|lists tools| T
  F["Python repos in scope<br/>fixtures, melete, LMF labs"] -->|validated by| T
  D["Site and standards docs<br/>tooling, actions, plugin, containers"] -.->|describe| T
```

### 3.1 The Python repos in scope

The gate runs the tools locked in each repo's own environment, and a repo's
`vergil = "v2.1"` pin in `vergil.toml` floats to every new v2.1 release, so
every Python repo on it takes the stricter gate with the next tooling
release. Each repo's ty lock on `origin/develop` at planning time (the
ordinary dependency updates keep moving it):

| Repo | Scope | ty locked |
| --- | --- | --- |
| vergil-project/vergil-tooling | required | 1.3.0 |
| vergil-project/vergil-fixture-python-app | required | 1.1.0 |
| vergil-project/vergil-fixture-python-lib | required | 1.3.0 |
| mnemosys-project/melete | required | 0.0.69 |
| logical-minds-foundry/mq-gateway-replay-lab | required | 0.0.57 |
| logical-minds-foundry/mq-resiliency-lab-for-linux | required | 0.0.44 |
| logical-minds-foundry/mq-resiliency-observability | required | 0.0.59 |
| mq-rest-admin-project/mq-rest-admin-python | best effort | 0.0.19 |

- **Required:** every Python repo in vergil-project, mnemosys-project and
  logical-minds-foundry. The plan confirms the list against each org, in case
  a repo was missed here.
- **Best effort:** mq-rest-admin-python. Its project is stale. The epic tries
  to bring it onto the new gate; if that runs into trouble, the remaining
  work is left as a task under that repo's ad-hoc epic, and the epic does not
  wait for it.
- **Out of scope:** diogenes-project/diogenes, which is inactive and still on
  Vergil v2.0; it gets an ad-hoc task for if and when it is revived. Every
  repo under `wphillipmoore/` is out of scope.

### 3.2 Where mypy lives in Vergil

Historical documents excluded:

- **vergil-tooling.** `lib/languages.py` runs
  `mypy src/ --junit-xml quality-mypy.xml` and `ty check src tests` in the
  Python TYPECHECK gate, names the `MYPY_REPORT` (`quality-mypy.xml`) in the
  report-file contract and in `TOOL_EVIDENCE`, and a comment in
  `bin/vrg_validate.py` names mypy. Its own `pyproject.toml` has mypy in the
  dev dependency group and a `[tool.mypy]` block. The managed Python
  `.gitignore` fragment (`data/gitignore/python`) ignores `.mypy_cache/` and
  `quality-mypy.xml`. Tests and test fixtures assert the mypy command and
  report. The site docs that name it include the Python standards
  (`overview.md`, `type-hints.md`, `ty-migration-plan.md`), `tool-ownership.md`,
  `cli-tools-overview.md`, `ci-evidence-convention.md` and the C++ toolchain
  page.
- **vergil-actions.** `actions/ci/evidence/reports/reports.sh` lists
  `quality-mypy.xml` and `quality-ty.log` as the `python/typecheck` reports
  and `mypy`, `ty` as its tools, with tests in `tests/reports.test.sh`. It
  **fails when a listed report is missing** from a successful gate. The site
  docs `workflows/ci-quality.md` and `actions/ci-evidence-reports.md` name
  mypy.
- **vergil-claude-plugin.** `docs/repository-standards.md` names it as a
  tool. `hooks/scripts/lib/host-container-tools.sh` lists mypy among the
  tools that must run in the container, and `docs/site/docs/hooks/index.md`
  describes an earlier, removed hook that ran it; neither says Vergil runs
  mypy (§5.3).
- **vergil-containers.** `docs/repository-standards.md` and its site copy
  name it.
- **Every Python repo of §3.1** has mypy in its dev dependency group, a
  `[tool.mypy]` block and mypy in its lockfile, and `.mypy_cache/` and
  `quality-mypy.xml` in the managed fence of its `.gitignore`, rendered from
  the tooling fragment above; the fixtures also name mypy in their site
  index.
- **`# type: ignore[...]` comments** written for mypy, which ty also honours
  by default, ignoring the mypy error code. In `src/` and `tests/` on
  `origin/develop` at planning time: 19 in vergil-tooling, 5 in
  mq-resiliency-lab-for-linux, 1 each in melete and mq-gateway-replay-lab,
  and 23 in mq-rest-admin-python. Outside those paths, where the gate never
  looks, mq-resiliency-lab-for-linux has 2 in its separate
  `components/mq-resiliency-clients` uv project, and mq-rest-admin-python
  has 10 under `docs/archive/`.

Python has no central configuration today: each repo's `pyproject.toml`
carries its own ruff and mypy settings, while Rust and TypeScript use config
files that Vergil ships and passes to the tools.

## 4. Approaches

Where should the strictness that replaces strict mypy live?

- **A. In the gate (chosen).** `vrg-validate` passes the strict options
  itself: ty at its strictest, and ruff's annotation-presence rules over
  `src/` and `tests/`. Every Python repo gets the same bar by default. The rule set lives
  in tooling code.
- **B. In each repo's `pyproject.toml`, as today.** Add the rules to each
  repo's ruff and ty configuration, and write the required settings into the
  Python standard. Smallest change, but the bar is a convention: a repo that
  never adds the rules still passes.
- **C. Centrally shipped Python config files**, as for Rust and TypeScript.
  Dropped: ruff's `--config` replaces a repo's own configuration rather than
  extending it, which would discard each repo's per-file ignores and calls
  for a broader redesign of Python configuration.

The human chose A, because it makes the strictness a property of the gate
rather than a convention.

## 5. Design

### 5.1 The Python gate

- **TYPECHECK** runs one command, `ty check` over `src` and `tests`, at ty's
  strictest: warnings are errors (ty's `--error-on-warning` or its
  equivalent), and every ty rule that is off or below warning by default and
  reasonable to enforce is raised to an error by the gate (ty's
  `--error <rule>` or its equivalent). The plan lists the rules, from the
  documentation of the minimum ty version, and names any it leaves off with
  the reason. The gate also tells ty not to honour `# type: ignore` comments,
  so only ty's own `ty: ignore[<rule>]` suppresses a diagnostic. mypy's
  command is removed.
- **The raised rules track the minimum version.** Every rule the gate raises
  exists in the minimum ty version: raising a rule that is newer than the
  minimum raises the minimum with it. The minimum version's rule names are
  kept in vergil-tooling as a checked-in snapshot, regenerated whenever the
  minimum moves, and a tooling test checks every raised rule name against
  that snapshot, never against the ty installed in tooling's own
  environment, which the ordinary dependency updates move past the
  minimum. A rule that a newer ty
  renames or removes is handled when tooling adopts that ty, and the plan
  says how.
- **Accepted outcomes of a newer ty.** Because each repo moves its own ty
  forward, two outcomes are accepted gate behaviour: a repo whose ty is
  newer than any vergil-tooling release has seen, and which renames or
  removes a raised rule, fails its gate until a tooling release handles the
  change; and a newer ty that adds rules at `warn` by default fails the
  gate on them, since warnings are errors, until they are fixed. The second
  is intended strictness.
- **Minimum ty version.** The gate requires the repo's ty to be at or above a
  minimum version, set in tooling code at the 1.x release this epic is
  verified against, and fails with a message naming both versions when it is
  older. The TYPECHECK transcript already runs `ty --version`. The repos keep
  managing ty in their own `pyproject.toml`, and the ordinary dependency
  updates keep moving it forward; a repo may pin a version, at or above the
  minimum, when a newer ty cannot be adopted yet.
- **LINT** adds ruff's annotation-presence rules over everything it lints,
  `src/` and `tests/` alike: ANN001, ANN002, ANN003, ANN201, ANN202, ANN204,
  ANN205 and ANN206 (and ANN401 is not among them). This goes beyond strict
  mypy, which checked only `src/`; annotating the tests is mechanical work.
  The gate extends the selection of the existing ruff run with these rules
  and exempts nothing, so no repo's own test selection is overridden, and
  the lint evidence stays the one `quality-ruff.json`.

### 5.2 The evidence contract

- vergil-tooling drops `MYPY_REPORT` from `PYTHON_REPORT_FILES` and
  `TOOL_EVIDENCE`. The TYPECHECK evidence is `quality-ty.log` from `ty`.
- vergil-actions' `reports.sh` drops `quality-mypy.xml` and `mypy` from its
  `python/typecheck` entries, its header table and its tests.
- `reports.sh` fails on a listed report that is missing, so vergil-actions
  stops listing the mypy report before vergil-tooling stops writing it. No
  report is added.
- vergil-tooling's own CI runs its unreleased code under the *released*
  vergil-actions, so the gate change's own PR passes CI only once a
  vergil-actions release that no longer lists the mypy report is out. The
  vergil-actions release therefore comes before the gate change merges, not
  merely before the tooling release, and the two releases are ordered, not
  coordinated: the epic has no coordinated release task. Between the two
  releases the gate still writes `quality-mypy.xml` but the evidence no
  longer lists it, which the anti-goal allows (§2).

### 5.3 Everything else that names mypy

- vergil-tooling's own dev dependencies, `[tool.mypy]` and lockfile; the
  `vrg_validate.py` comment; and the tests and fixtures that assert the mypy
  command or report.
- The managed `.gitignore` fragment's `.mypy_cache/` and `quality-mypy.xml`
  lines, and `test_gitignore.py`'s frozen pattern set, change in the
  vergil-tooling release that stops writing `quality-mypy.xml`. Each repo's
  `.gitignore` then changes only through the managed-files sync, never by
  hand inside the fence.
- vergil-claude-plugin's repository standards. Two mentions stay, because
  neither says Vergil runs mypy: the host-container-tools list, which names
  tools that must run in the container rather than tools Vergil runs, and
  keeps warning in repos that still carry mypy; and the hooks page's
  description of an earlier, removed hook that ran mypy, which is history.
- Every Python repo of §3.1: dev dependencies, `[tool.mypy]` and lockfile,
  and the fixtures' site index; and its locked ty raised to the minimum
  version (§5.1) or later.
- Every `# type: ignore` comment in `src/` and `tests/` of a Python repo of
  §3.1. Each is first removed by fixing the code it suppresses, where that
  is straightforward; only where it is not, it is converted to
  `ty: ignore[<rule>]` with its reason (§5.4). Comments outside those
  paths (a separate uv project under `components/`, or `docs/archive/`)
  are out of scope: the gate never checks them, so they neither weaken nor
  break it.
- The live site and standards docs in vergil-tooling, vergil-actions,
  vergil-claude-plugin and vergil-containers. The Python `type-hints.md`
  standard states what the gate now enforces (ty at its strictest, with the
  rules it raises; annotations required in `src/` and `tests/`; only
  `ty: ignore` suppresses; the minimum ty version).
  `ty-migration-plan.md` is marked complete and closed out rather than kept
  as an open plan.

### 5.4 Fail forward

Turning on the stricter rules will expose violations that mypy did not
report, or that ty reported only as warnings or not at all. In every required
repo of §3.1, each one is fixed within this epic, and none is deferred. A
violation is fixed in the code, not suppressed; a suppression is used only for
a genuine false positive of the tool, on the one line, with its reason. In
the best-effort repo, work that runs into trouble moves to that repo's ad-hoc
epic (§3.1).

### 5.5 Suppressions are exceptions

The gate turns the rules on, but a repo can still lower them: ruff per-file
ignores or `noqa` comments, ty's `[tool.ty.rules]` and source exclusions, and
per-line suppressions. Each of these is an exception to the gate's rules.
Managing exceptions, with a human approving each new one, is planned separate
work, and this epic does not build a check for them. Until that work lands,
the risk that an agent lowers a rule through configuration is accepted, and
review is what catches it.

## 6. Constraints

- vergil-tooling is brought onto the stricter gate first: its own CI runs
  the new gate from the moment the gate change merges, so its violations
  are fixed in that change, before the release.
- The other Python repos are prepared before the release and finished after
  it. Because the `v2.1` pin floats, the vergil-tooling release that turns
  on the stricter gate reaches every repo at once and can turn a repo's
  `develop` red. That is accepted, but most of each repo's work passes
  today's gate as well as the new one, so it lands first and the window
  after the release stays small:
  - **Preparation.** Before the release, each Python repo of §3.1 lands the
    fixes that pass both gates: annotations on its functions in `src/` and
    `tests/`, its locked ty raised to the minimum version (§5.1) with the
    diagnostics that exposes fixed, each `# type: ignore` removed by
    fixing the code it suppresses, where that is straightforward, and every
    diagnostic the stricter gate's ty command already reports whose fix
    also passes today's gate. That command runs today, before the gate
    exists. The preparation only adds strictness: it lowers no rule and
    adds no suppression.
  - **Quiet period.** Once every repo's preparation has merged and the
    vergil-actions release is out (§5.2), the human attests that no agent
    is doing development in any Python repo of §3.1, vergil-tooling
    included, and coordinates it across the other active epics, so no new
    violation lands between the attestation and the release. A violation
    that lands in a repo after its own preparation merged and before the
    attestation is not stopped by the quiet period: in vergil-tooling the
    gate change fixes it, and in every other repo its sweep does. The
    exceptions are this epic's own work in vergil-tooling that the release
    needs: the gate change, any fix PR split off it that passes today's
    gate, and the gate's docs. The attestation is recorded on a validation
    task of its own, which the gate change waits for. The pause ends in
    each repo when its sweep merges, and in vergil-tooling, which has no
    sweep, when the release is recorded.
  - **The gate merges only once it can ship.** There is no way to hold
    vergil-tooling's releases, and any release cut after the gate change
    merges carries it. So the gate change merges only after the quiet
    period has begun, and the release follows it directly.
  - **Sweep.** Immediately after the release, every Python repo of §3.1 has
    its `develop` validated against the released gate, and each one that
    fails gets its fix PR within this epic. What is left is the work only
    the new gate allows: converting the remaining `# type: ignore` comments
    to `ty: ignore[<rule>]` (mypy still needs them until the release), and
    fixing whatever the stricter gate reports that the preparation could
    not fix under today's gate.
  - **Other epics pause.** Another epic whose work in such a repo hits the
    new gate before the sweep has fixed that repo waits for the fix.
- A repo removes mypy from its own dependencies and configuration only once
  the tooling release that stops running mypy is out, since the gate before
  it still runs mypy from the repo's environment.
- No silent loosening at any step: the gate moves from strict mypy plus ty to
  strict ty plus the annotation rules in one release, never through a state
  with neither.
- Python repos outside §3.1 that use Vergil get the stricter gate when they
  take the vergil-tooling release; that is accepted.

## 7. Left to the plan

- The exact ty and ruff command-line options, checked against the minimum ty
  version and the locked ruff versions (§5.1), including the option that
  stops ty honouring `# type: ignore`.
- How a raised rule that a newer ty renames or removes is handled (§5.1).
- How the minimum version's rule-name snapshot is generated, and how the
  test checks the raised rules against it (§5.1).
- The ty rules the gate raises to errors, and any it leaves off with the
  reason.
- A mapping of each check strict mypy enables (for example
  `disallow_untyped_defs`, `disallow_any_generics`, `warn_unused_ignores`,
  `disallow_untyped_calls`), and each further check a repo of §3.1 enables
  beyond strict, to the ty or ruff rule the gate enforces in its place, or
  to an accepted gap where neither tool supports it.
- The minimum ty version.
- Each repo's preparation before the release, the quiet period's
  precondition and the post-release sweep: how each repo's `develop` is
  validated against the released gate, and its fix
  tasks (§6).
- How the work splits into tasks and PRs, the proxy epics for the tasks in
  other orgs, and the order of the two releases and the quiet-period task
  (§5.2, §6).
- The size of the fail-forward fixes in each repo, found by running the
  stricter checks.
