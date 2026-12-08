# Drop mypy and make ty the sole Python type checker — design

- **Epic:** vergil-project/.github#2084
- **Planning issue:** vergil-project/.github#2071 (review history is in its comments)
- **Status:** draft

## 1. Intent

Remove mypy from Vergil entirely and make ty the fleet's only Python type
checker. ty has reached a production 1.0 release (the fleet locks 1.3.0), and
its authors recommend it as the way forward. Vergil runs both checkers today,
but mypy was kept only until ty could replace it, as the Phase 5 cutover of
the tooling repo's `ty-migration-plan.md` foresaw.

The cutover must not weaken the gate. Today every Python repo in the fleet
runs mypy with `strict = true`, which rejects unannotated functions and
implicit `Any`. ty, run on its defaults, does not enforce that annotations
are present, and ruff's annotation rules are not enabled. Dropping mypy as
things stand would loosen the Python gate without anyone deciding to. So the
epic keeps today's strictness, and moves where it lives: from a setting each
repo chooses in its own `pyproject.toml` into the gate itself.

## 2. Goals, non-goals, anti-goals

### Goals

- `vrg-validate`'s Python gate runs no mypy, and ty is its only type checker.
- The Python gate is at least as strict as strict mypy is today:
  every function in `src/` annotated, and every ty warning an error.
- The strictness is enforced by the gate, the same for every Python repo, and
  no repo can weaken it by editing its own configuration.
- No live code, configuration, template, hook or human-facing doc in the fleet
  names mypy as a tool Vergil uses.

### Non-goals

- Rewriting history: release notes, changelogs, past epics' specs, plans and
  retrospectives, and completed plans that mention mypy stay as they are.
- Changing the typing-style rules of the Python standard beyond annotation
  presence and warning strictness.
- Moving Python to centrally shipped tool configuration files, as Rust and
  TypeScript use (see §4, option C).

### Anti-goals

- A gate that passes code strict mypy would have rejected for a missing
  annotation.
- Violations that the stricter rules expose deferred to follow-up issues.
  They are fixed inside this epic (§5.4).
- A release in which vergil-actions still requires the mypy report while
  vergil-tooling no longer writes it.

## 3. Context

```mermaid
flowchart LR
  T["vergil-tooling<br/>vrg-validate Python gate"] -->|writes reports| R["vergil-actions<br/>reports.sh evidence"]
  P["vergil-claude-plugin<br/>host-container-tools hook"] -.->|lists tools| T
  F["Python fixtures<br/>python-app, python-lib"] -->|validated by| T
  D["Site and standards docs<br/>tooling, actions, plugin, containers"] -.->|describe| T
```

Where mypy lives today (historical documents excluded):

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
- **vergil-claude-plugin.** `hooks/scripts/lib/host-container-tools.sh` lists
  mypy among the tools that must run in the container; `docs/site/docs/hooks/index.md`
  and `docs/repository-standards.md` name it.
- **vergil-containers.** `docs/repository-standards.md` and its site copy
  name it.
- **Python fixtures** (`vergil-fixture-python-app`, `vergil-fixture-python-lib`).
  Each has mypy in its dev dependency group, a `[tool.mypy]` block with
  `strict = true`, `.mypy_cache/` in its `.gitignore`, mypy in its lockfile,
  and mypy named in its site index.

Python has no central configuration today: each repo's `pyproject.toml`
carries its own ruff and mypy settings, while Rust and TypeScript use config
files that Vergil ships and passes to the tools.

## 4. Approaches

Where should the strictness that replaces strict mypy live?

- **A. In the gate (chosen).** `vrg-validate` passes the strict options
  itself: ty runs with warnings as errors, and ruff's annotation rules run
  over `src/`. Every Python repo gets the same bar and none can lower it. The
  rule set lives in tooling code.
- **B. In each repo's `pyproject.toml`, as today.** Add `ANN` to ruff's
  `select` and a `[tool.ty]` block in each repo, and write the required
  settings into the Python standard. Smallest change, but unenforced: a repo
  can drop the rules and still pass, the same gap `strict = true` has today.
- **C. Centrally shipped Python config files**, as for Rust and TypeScript.
  Dropped: ruff's `--config` replaces a repo's own configuration rather than
  extending it, which would discard each repo's per-file ignores and calls
  for a broader redesign of Python configuration.

The human chose A, because it makes the strictness a property of the gate
rather than a convention.

## 5. Design

### 5.1 The Python gate

- **TYPECHECK** runs one command, `ty check` over `src` and `tests` with
  warnings treated as errors (ty's `--error-on-warning` or its equivalent in
  the locked ty version). mypy's command is removed.
- **LINT** adds ruff's annotation rules (`ANN`) for `src/` only, matching
  mypy's current `src/` scope, so tests do not newly need annotations. The
  preferred form keeps a single ruff run, so the lint evidence stays the one
  `quality-ruff.json`: the gate extends the selection with `ANN` and exempts
  the tests from it through ruff's command-line options. If ruff's options
  cannot express that without overriding a repo's own per-file ignores, the
  gate runs a second ruff pass scoped to `src/` with only `ANN` selected, and
  that pass gets its own evidence file under the evidence contract
  (§5.2).
- Both options are applied by the gate, after the repo's own configuration,
  so a repo cannot switch them off.

### 5.2 The evidence contract

- vergil-tooling drops `MYPY_REPORT` from `PYTHON_REPORT_FILES` and
  `TOOL_EVIDENCE`. The TYPECHECK evidence is `quality-ty.log` from `ty`.
- vergil-actions' `reports.sh` drops `quality-mypy.xml` and `mypy` from its
  `python/typecheck` entries, its header table and its tests.
- If §5.1 needs a second ruff pass, its report file joins the `python/lint`
  entry on both sides, under the same contract.
- **Release order:** vergil-actions releases its contract change before
  vergil-tooling releases the gate change, because `reports.sh` fails on a
  listed report that is missing. The epic plans this as a coordinated
  release with that order.

### 5.3 Everything else that names mypy

- vergil-tooling's own dev dependencies, `[tool.mypy]` and lockfile; the
  managed `.gitignore` fragment's `.mypy_cache/` and `quality-mypy.xml`
  lines; the `vrg_validate.py` comment; and the tests and fixtures that
  assert the mypy command or report.
- vergil-claude-plugin's host-container-tools list.
- Both Python fixtures: dev dependencies, `[tool.mypy]`, `.gitignore`,
  lockfile and site index.
- The live site and standards docs in vergil-tooling, vergil-actions,
  vergil-claude-plugin and vergil-containers. The Python `type-hints.md`
  standard states what the gate now enforces (ty with warnings as errors,
  annotations required in `src/`). `ty-migration-plan.md` is marked complete
  and closed out rather than kept as an open plan.

### 5.4 Fail forward

Turning on the stricter rules will expose violations in vergil-tooling and
the fixtures that mypy did not report, or that ty reported only as warnings.
Each one is fixed within this epic, before the gate change merges in its
repo. None is deferred, suppressed or exempted to get the gate green.

## 6. Constraints

- The gate change and the fixes it needs land together in each repo, so no
  repo's `develop` is ever red under its own gate.
- No silent loosening at any step: a repo moves from strict mypy plus ty to
  the strict ty and `ANN` gate in one change, never through a state with
  neither.
- External Python repos that use Vergil get the stricter gate when they take
  the vergil-tooling release; that is the intended outcome.

## 7. Left to the plan

- The exact ty and ruff command-line options, checked against the locked
  versions (§5.1), and so whether lint needs a second pass.
- How the work splits into tasks and PRs, and the coordinated release task's
  shape.
- The size of the fail-forward fixes in each repo, found by running the
  stricter gate.
