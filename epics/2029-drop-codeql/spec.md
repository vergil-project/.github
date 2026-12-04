# Drop CodeQL support from the fleet — design

- **Epic:** vergil-project/.github#2029
- **Planning issue:** vergil-project/.github#2028 (review history is in its comments)
- **Status:** approved

## 1. Intent

Remove CodeQL analysis from the fleet entirely: the CodeQL action in
`vergil-actions`, the `codeql` job of the reusable `ci-security.yml` workflow,
its evidence-gate branch and its `run-codeql` input, the required CodeQL
checks in the rulesets that `vrg-github-repo-config` manages, the
`run-codeql: false` lines that `vrg-github-repo-init` writes and that the
fleet's repos carry, and the tooling, tests and documentation that assume
CodeQL. Semgrep and Trivy stay.

## 2. Why

The fleet is moving its development to a self-hosted Forgejo forge, with
GitHub kept only as a published mirror. The CodeQL CLI licence allows
automated CI analysis only for open-source code hosted and maintained on
GitHub.com
(<https://github.com/github/codeql-cli-binaries/blob/main/LICENSE.md>), so
CodeQL cannot follow the code to Forgejo. Removing it now drops the CI cost
and load of a tool with no future in the fleet, ahead of the migration.

## 3. Current state

- **The fleet.** For this epic the fleet is every repo in three orgs:
  `vergil-project`, `mnemosys-project` and `logical-minds-foundry`.
- **Who runs it.** `ci-security.yml` runs a `codeql` job when `run-security`
  and `run-codeql` are both true; `run-codeql` defaults to true. A repo runs
  it unless its `ci.yml` passes `run-codeql: false`. In the fleet, these
  repos pass it:
  - in `vergil-project`: docs, packages, vergil-python,
    vergil-claude-plugin, vergil-containers, .github, vergil-vm,
    vergil-services, and vergil-actions itself, which calls
    `ci-security.yml` by local path;
  - `logical-minds-foundry/.github`, `logical-minds-foundry/docs`,
    `mnemosys-project/.github` and `mnemosys-project/docs`.

  Every other fleet repo runs CodeQL, among them vergil-tooling, the six
  language fixtures, `mnemosys-project/melete` and the three
  `logical-minds-foundry` labs.
- **What the rulesets require.** For a repo whose primary language is in
  `CODEQL_LANGUAGES` (`python`, `go`, `rust`, `cpp`, `typescript`, in
  vergil-tooling's `lib/github_config.py`), the CI-gates ruleset requires
  `security / codeql` and the GitHub Advanced Security `CodeQL` check run.
- **Where the code is.**
  - vergil-actions: `actions/ci/security/codeql/` (the action,
    `resolve-language.sh` and its test), the `codeql` job, the
    `run-codeql` input and the evidence gate's CodeQL branch in
    `.github/workflows/ci-security.yml`, the `run-codeql: false` line in its
    own `.github/workflows/ci.yml`, the CodeQL cases in
    `actions/ci/evidence/tests/security-gate.test.sh` and
    `security-tools.test.sh`, the matching steps and comments in
    `.github/workflows/smoke-setup-vergil.yml`, and the action's doc pages
    and nav entries in `docs/site/` (`mkdocs.yml`, `actions/index.md`,
    `index.md`, `actions/ci-security-codeql.md`).
  - vergil-tooling, in `lib/github_config.py`: `CODEQL_LANGUAGES` and the
    required checks; `_reusable_pr_contexts`, `_PRODUCIBLE_GATE_CATALOG`
    and `_EVIDENCE_GATE_LITERALS`, which list `security / codeql` and
    `CodeQL` as checks CI can produce. Elsewhere: the `CodeQL` entry of the
    check-name map in `lib/github.py`, the `run-codeql: false` line
    `render_ci_workflow` writes in `lib/repo_init.py`, comments in
    `lib/cd_runs.py` and `lib/ci_evidence.py`, the `vrg-sarif-evaluate`
    command (whose only caller is the CodeQL action), and their tests and
    reference docs.
- **How callers pin.** Every caller outside vergil-actions uses
  `vergil-project/vergil-actions/.github/workflows/ci-security.yml@v2.1`, so
  a removed input breaks every caller that still passes it on the next v2
  release. No fleet repo calls `actions/ci/security/codeql` directly.
- **How ci.yml is maintained.** `ci.yml` is rendered by
  `vrg-github-repo-init` when a repo is created; `vrg-github-repo-config
  update` does not sync it. A change to the render reaches existing repos
  only by hand.

## 4. Goals

- No fleet repo runs CodeQL, and no fleet ruleset requires a CodeQL check.
- The CodeQL action, job, `run-codeql` input, evidence branch and tests are
  gone from vergil-actions.
- vergil-tooling no longer knows about CodeQL: no `CODEQL_LANGUAGES`, no
  CodeQL required or producible checks, no `run-codeql` in rendered
  `ci.yml`, and no `vrg-sarif-evaluate`.
- No fleet repo's `ci.yml` passes `run-codeql`.
- The current human-facing docs no longer describe CodeQL as part of the
  fleet's security tooling.

## 5. Non-goals

- `github/codeql-action/upload-sarif`, which Semgrep, Trivy and the
  container publish workflow use to upload results to GitHub code scanning,
  stays. It uploads results and runs no CodeQL analysis. How results are
  reported once the fleet is on Forgejo belongs to the Forgejo migration.
- The required GHAS `Trivy` check and GitHub code scanning stay.
- Existing CodeQL code-scanning alerts are left as they are; they stop
  updating.
- History is not edited: release notes, changelogs, earlier specs, plans,
  epics and retrospectives keep their CodeQL references.
- Repos outside the fleet are not changed. A repo in `diogenes-project`,
  `mq-rest-admin-project` or elsewhere that calls `ci-security.yml@v2.1`
  may break: its ruleset can still require a CodeQL check that no longer
  reports, and a caller that passes `run-codeql` fails once the input is
  deleted. That is accepted; such a repo is fixed if and when it is revived.
- `run-standards`, the other vestigial input of `ci-security.yml`, is not
  touched.

## 6. Design

### 6.1 Order of removal

The removal runs in four steps, each released before the next starts:

1. **Rulesets first.** vergil-tooling stops requiring `security / codeql`
   and the `CodeQL` check, and drops `CodeQL` from the check-name map. The
   human releases vergil-tooling, and every fleet repo's rulesets are
   updated from it (section 6.4). Until this is done,
   removing the job would leave every PR in a CodeQL repo waiting on a
   required check that never reports. The producible-check structures stay
   for now: removing them here would mark live rulesets as unsatisfiable
   while CodeQL still runs.
2. **Then the job and the action.** vergil-actions removes the CodeQL
   action, the `codeql` job, the evidence gate's CodeQL branch, their tests
   and smoke steps, the action's doc pages and nav entries, and the
   `run-codeql: false` line in its own `ci.yml`. `run-codeql` stays as an
   input with no effect (section 6.2). The human releases vergil-actions and
   moves the `v2.1` tag.
3. **Then the caller lines and the rest of the tooling.** vergil-tooling's
   `render_ci_workflow` stops writing `run-codeql: false`, and
   `CODEQL_LANGUAGES`, `_reusable_pr_contexts`' and
   `_PRODUCIBLE_GATE_CATALOG`'s CodeQL entries, `_EVIDENCE_GATE_LITERALS`'
   `CodeQL` entry and `vrg-sarif-evaluate` (its entry point, tests and
   reference docs) are deleted. Each of the twelve other fleet repos that pass
   the line has it removed. This must follow step 2: with the old
   `ci-security.yml`, a repo that drops the line runs CodeQL by default and
   fails on a language CodeQL does not support.
4. **Then the input.** Once every line is gone, vergil-actions deletes the
   `run-codeql` input from `ci-security.yml`, and the human releases
   vergil-actions and moves `v2.1`.

### 6.2 Compatibility under `v2.1`

The fleet is changed in step, so compatibility is kept only for as long as
the fleet needs it:

- **The action is removed outright.** `actions/ci/security/codeql` is
  deleted in step 2 under `v2.1`, as a deliberate break. No fleet repo calls
  it directly. The step 2 release notes say it is removed and why.
- **The input is kept only between steps 2 and 4.** From step 2 it is
  accepted and has no effect, and its description says it is deprecated, so
  fleet callers that still pass it keep working until step 3 removes their
  lines. Step 4 deletes it.

### 6.3 The evidence gate

With no `codeql` job, the security evidence job needs only `trivy` and
`semgrep`, and the tools it records are always Trivy and Semgrep. The
conditional that chose the tool list on `needs.codeql.result` goes, and so
do the tests that check it. `security-gate.test.sh` keeps its checks of the
gate against the remaining scanners, or is removed if it tests nothing but
the CodeQL branch.

### 6.4 Applying the rulesets across the fleet

The ruleset change is applied to every repo in the fleet, not only those
that ran CodeQL, so that every repo's configuration matches the released
tooling. Every fleet repo's daily `ops.yml` runs `vrg-github-repo-config
update` through the shared `ops-github-config.yml` with the newest
released vergil-tooling, so the release converges the rulesets overnight.
The deployment task then audits every fleet repo, and the human runs
`vrg-github-repo-config update --repo <owner>/<repo>` (it needs an
identity with admin rights) only for the repos the audit still flags,
from one pasted block. Acceptance is that
`vrg-github-repo-config audit` reports no CodeQL check in any fleet
ruleset.

### 6.5 Fixture runs

The change touches a shared CI workflow, and all six fixtures ran CodeQL.
One fixture run per language (`python-lib`, `rust-lib`, `ts-lib`) checks
that the released vergil-actions runs clean on a repo that used to run
CodeQL. The change does not depend on whether a repo is a library or an
application, so one shape per language is enough.

### 6.6 Documentation

Current CodeQL documentation lives only in vergil-actions (its README and
site docs) and vergil-tooling (its site docs, among them
`ci-architecture.md`, `ci-evidence-convention.md`, `validation-matrix.md`,
`reference/dev/release.md` and `standards/development/rust/overview.md`).
Of the other repos, one current page describes CodeQL:
`mnemosys-project/melete`'s `docs/repository-standards.md`, whose CI gates
section lists `security / codeql` and `CodeQL` among the required checks
and counts them. It is corrected once step 1 is applied. The rest mention
CodeQL only in history and in the `ci.yml` line step 3 removes. The
documentation review is filed in vergil-actions and spawns one doc task in
vergil-tooling.

### 6.7 Tasks in other orgs

The line removals in the `.github` and `docs` repos of
`logical-minds-foundry` and `mnemosys-project`, and the melete docs fix,
are tasks in other orgs, filed under each org's proxy epic. The ruleset
updates for those orgs' repos are covered by the step 1 deployment, which
is filed in `vergil-project`.

## 7. Approaches considered

- **Remove in step, keeping the input only until the callers are clean
  (chosen).** It never blocks a fleet PR and never breaks a fleet caller,
  and it ends with nothing of CodeQL left. It costs a third vergil-actions
  change and several releases in sequence.
- **A breaking vergil-actions v3.** Delete the input and move every caller
  to `@v3`. Cleaner at once, but it touches every repo's pins for one line
  and ties the removal to an unrelated major release.
- **Switch it off now, delete it later.** Quick, but it leaves dead code
  behind, against the aim of removing CodeQL entirely.

## 8. Left to the builder

- How each test file is trimmed, provided the remaining gate behaviour
  stays tested.
- The wording of the deprecated input's description and of the release
  notes.
- The exact `update` command list: the repos the audit still flags, from
  the three orgs' repo lists taken when the deployment task runs.
