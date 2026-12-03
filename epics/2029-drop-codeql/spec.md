# Drop CodeQL support from the fleet — design

- **Epic:** vergil-project/.github#2029
- **Planning issue:** vergil-project/.github#2028 (review history is in its comments)
- **Status:** approved

## 1. Intent

Remove CodeQL analysis from the fleet entirely: the CodeQL action in
`vergil-actions`, the `codeql` job of the reusable `ci-security.yml` workflow
and its evidence-gate branch, the required CodeQL checks in the rulesets that
`vrg-github-repo-config` manages, the `run-codeql: false` lines that
`vrg-github-repo-init` writes and that seven repos carry, and the tooling,
tests and documentation that assume CodeQL. Semgrep and Trivy stay.

## 2. Why

The fleet is moving its development to a self-hosted Forgejo forge, with
GitHub kept only as a published mirror. The CodeQL CLI licence allows
automated CI analysis only for open-source code hosted and maintained on
GitHub.com
(<https://github.com/github/codeql-cli-binaries/blob/main/LICENSE.md>), so
CodeQL cannot follow the code to Forgejo. Removing it now drops the CI cost
and load of a tool with no future in the fleet, ahead of the migration.

## 3. Current state

- **Who runs it.** `ci-security.yml` runs a `codeql` job when `run-security`
  and `run-codeql` are both true; `run-codeql` defaults to true. Repos whose
  primary language is in `CODEQL_LANGUAGES` (`python`, `go`, `rust`, `cpp`,
  `typescript`, in vergil-tooling's `lib/github_config.py`) run it:
  vergil-tooling and the six language fixtures. Every other repo passes
  `run-codeql: false`: docs, packages, vergil-python, vergil-claude-plugin,
  vergil-containers, .github and vergil-vm.
- **What the rulesets require.** For a repo in `CODEQL_LANGUAGES`, the
  CI-gates ruleset requires `security / codeql` and the GitHub Advanced
  Security `CodeQL` check run.
- **Where the code is.**
  - vergil-actions: `actions/ci/security/codeql/` (the action,
    `resolve-language.sh` and its test), the `codeql` job and the evidence
    gate's CodeQL branch in `.github/workflows/ci-security.yml`, the CodeQL
    cases in `actions/ci/evidence/tests/security-gate.test.sh` and
    `security-tools.test.sh`, and the matching steps and comments in
    `.github/workflows/smoke-setup-vergil.yml`.
  - vergil-tooling: `CODEQL_LANGUAGES` and the required checks in
    `lib/github_config.py`, the `CodeQL` entry of the check-name map in
    `lib/github.py`, the `run-codeql: false` line `render_ci_workflow` writes
    in `lib/repo_init.py`, comments in `lib/cd_runs.py` and
    `lib/ci_evidence.py`, and their tests.
- **How callers pin.** Every caller uses
  `vergil-project/vergil-actions/.github/workflows/ci-security.yml@v2.1`, so
  a removed input breaks every caller that passes it on the next v2 release.
- **How ci.yml is maintained.** `ci.yml` is rendered by
  `vrg-github-repo-init` when a repo is created; `vrg-github-repo-config
  update` does not sync it. A change to the render reaches existing repos
  only by hand.

## 4. Goals

- No repo runs CodeQL, and no ruleset requires a CodeQL check.
- The CodeQL action, job, evidence branch and tests are gone from
  vergil-actions.
- vergil-tooling no longer knows about CodeQL: no `CODEQL_LANGUAGES`, no
  CodeQL required checks, no `run-codeql` in rendered `ci.yml`.
- No repo's `ci.yml` passes `run-codeql`.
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
- The `run-codeql` input itself is not deleted (section 6.2); deleting it
  waits for the next major version of vergil-actions.

## 6. Design

### 6.1 Order of removal

The removal runs in three steps, each released before the next starts:

1. **Rulesets first.** vergil-tooling stops requiring `security / codeql`
   and the `CodeQL` check, and drops `CodeQL` from the check-name map. The
   human releases vergil-tooling and runs `vrg-github-repo-config update
   --repo <owner>/<repo>` for every repo in the fleet. Until this is done,
   removing the job would leave every PR in a CodeQL repo waiting on a
   required check that never reports.
2. **Then the job.** vergil-actions removes the CodeQL action, the `codeql`
   job, the evidence gate's CodeQL branch and their tests. The human
   releases vergil-actions and moves the `v2.1` tag.
3. **Then the caller lines.** vergil-tooling's `render_ci_workflow` stops
   writing `run-codeql: false` and `CODEQL_LANGUAGES` is deleted, and each
   of the seven repos that pass the line has it removed. This must follow
   step 2: with the old `ci-security.yml`, a repo that drops the line runs
   CodeQL by default and fails on a language CodeQL does not support.

### 6.2 The `run-codeql` input

`run-codeql` stays an input of `ci-security.yml` that is accepted and has no
effect, as `run-standards` was before it. Its description says it is
deprecated and ignored. Removing it outright would break every caller pinned
to `@v2.1` that still passes it.

### 6.3 The evidence gate

With no `codeql` job, the security evidence job needs only `trivy` and
`semgrep`, and the tools it records are always Trivy and Semgrep. The
conditional that chose the tool list on `needs.codeql.result` goes, and so
do the tests that check it. `security-gate.test.sh` keeps its checks of the
gate against the remaining scanners, or is removed if it tests nothing but
the CodeQL branch.

### 6.4 Applying the rulesets across the fleet

The ruleset change is applied to every repo in the fleet, not only the seven
that ran CodeQL, so that every repo's configuration matches the released
tooling. The human runs the `update` commands from one pasted block; it
needs an identity with admin rights on the repos. Acceptance is that
`vrg-github-repo-config audit` reports no CodeQL check in any ruleset.

### 6.5 Fixture runs

The change touches a shared CI workflow, and all six fixtures ran CodeQL.
One fixture run per language (`python-lib`, `rust-lib`, `ts-lib`) checks
that the released vergil-actions runs clean on a repo that used to run
CodeQL. The change does not depend on whether a repo is a library or an
application, so one shape per language is enough.

### 6.6 Documentation

The documentation review is filed in vergil-actions, where most of the
current CodeQL documentation is (its site docs and README). It spawns doc
tasks in vergil-tooling and the other repos whose site docs mention CodeQL
(vergil-claude-plugin, vergil-containers, vergil-vm and the rust fixtures).

## 7. Approaches considered

- **Three steps with the input kept and ignored (chosen).** It never blocks
  a PR and never breaks a caller, and the fleet already uses the pattern.
  It costs two vergil-tooling changes in sequence and an input that does
  nothing until the next major version.
- **A breaking vergil-actions v3.** Delete the input and move every caller
  to `@v3`. Cleaner at the end, but it touches every repo's pins for one
  line and ties the removal to an unrelated major release.
- **Switch it off now, delete it later.** Quick, but it leaves dead code
  behind, against the aim of removing CodeQL entirely.

## 8. Left to the builder

- How each test file is trimmed, provided the remaining gate behaviour
  stays tested.
- The wording of the deprecated input's description.
- The exact `update` command list, taken from the fleet's repo list when the
  deployment task is filed.
