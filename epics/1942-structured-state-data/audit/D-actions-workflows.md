# Audit D: vergil-actions and every repo's workflows

Scope: `vergil-actions/actions/{ci,cd,ops,shared,package,publish,local}`,
`vergil-actions/scripts/`, `vergil-actions/.github/workflows/*.yml`, and every
`.github/workflows/*.yml` under `/Users/pmoore/dev/projects/vergil-project/`.
This was a read-only audit. Nothing was edited.

## Coverage note

- The workflows in `.github` (ci, ops, epic-rollup, epic-sweep), `docs`, `packages`,
  `vergil-claude-plugin`, `vergil-python`, `vergil-tooling`, `vergil-vm` and all six
  `vergil-fixture-*` repos are thin callers of the vergil-actions reusable
  workflows. None of them has a `run:` step. Their only expressions are
  `github.ref == 'refs/heads/main'`, `!github.event.created` and `!cancelled()`.
  They parse no text and have no findings.
- No repo has a `.github/actions/` directory.
- The findings are in `vergil-actions` (reusable workflows, composite actions
  and scripts) and in `vergil-containers` (its own workflows).

## Priority key

- **P1**: control flow (a gate, release, tag, ops-issue filing or job result)
  depends on text that Vergil produces.
- **P2**: Vergil-produced text used for reporting or evidence, or a
  Vergil-produced contract duplicated as text.
- **P3**: third-party text, or low impact.

---

## Findings: text Vergil produces

### D1 (P1): inactive-workflow check scrapes the text report of `vrg-github-repo-config audit`

- **Parser:** `vergil-actions/.github/workflows/ops-github-config.yml:427-461`
  (job `inactive-workflows`, step `check`).
  - `grep -q -E '^    inactive_workflows: not checked'` checks whether the
    workflow listing was read.
  - `grep -E "^    inactive_workflows\..+: expected='active', actual='disabled_inactivity'$"`
    finds the disabled workflows.
  - `sed -E "s/^    inactive_workflows\.(.+): expected=.../\1/"` extracts each path.
- **Producer:** the `vrg-github-repo-config` tool in vergil-tooling.
  - `src/vergil_tooling/bin/vrg_github_repo_config.py:724` writes
    `f"    {item.field}: expected={item.expected!r}, actual={item.actual!r}"`.
  - `:782` and `:786` write the `not checked` lines.
  - `parse_args` (`:500-526`) has no `--json` or `--format` option.
- **Carrier:** the tool's stdout, saved to a temp file. Its exit code is 0 for
  clean, 1 for findings, and anything else is an error.
- **Mechanism:** bash grep and sed, anchored to a 4-space indent and to Python
  `repr()` quoting.
- **Producer of the text:** Vergil.
- **Decisions that depend on it:** the step writes `outputs.result` as
  `failure` or `success`. `report-inactive-workflows` passes that result to
  `actions/ops/report`, which opens or comments on a public ops issue in the
  operations queue.
- **Failure modes:**
  - **Silent false negative.** Any change to the indent, the separator, the
    field name or the repr quoting makes the findings grep match nothing. If
    other drift exists, the tool exits 1 and the step reports
    `result=success`, so the disabled workflow is never reported. The step
    only catches the inconsistency when the tool exits 0 and a finding still
    matches, which is the opposite case.
  - `repr()` changes its quote style when a value contains `'`. That is
    harmless for these two values today, but the parser depends on
    Python-specific formatting.
  - A workflow path containing `': expected='` would mis-split.
- **JSON alternative:** none on this tool. Its sibling job
  `org-inactive-workflows` (`ops-github-config.yml:628-649`) checks the same
  condition straight from the GitHub API JSON:
  `gh api ... --jq '.workflows[] | select(.state == "disabled_inactivity") | .path'`.
- **Suggested direction:** add
  `vrg-github-repo-config audit --format json`, a versioned document with
  `drift[]` entries of `{field, expected, actual}` and `not_checked[]` entries,
  and use `jq` to select `field | startswith("inactive_workflows.")`.
  Alternatively, call the same API the org job uses.

### D2 (P1, low blast radius): branch-sweep reporting re-parses `vrg-branch-sweep` text, including a self-reconciliation on the summary line

- **Parser:** `vergil-actions/actions/ops/github-config/branch-sweep/sweep.sh`.
  - `:24` runs `vrg-branch-sweep --repo "$REPO" --apply 2>&1 | tee "$log"`,
    which mixes stderr into the parsed log.
  - `:41-55` uses awk to split columns: `$2 ~ /^#[0-9]+$/`, `$3` is the state,
    `$4` is the action, and the rest of the line is the reason.
  - `:71-75` uses awk and sed to pull `N deleted` and `E errors` out of the
    closing line.
  - `:76-81` and `:151-154` fail the step on a count mismatch.
- **Producer:** the `vrg-branch-sweep` tool.
  - `src/vergil_tooling/lib/branch_sweep.py:273` writes
    `f"{o.branch:<{width}}  {pr:<7} {state:<7} {o.action.value} ({o.reason})"`.
  - `:286-289` writes the summary line `"{repo}: N branches, D deleted, K kept, E errors"`.
  - `bin/vrg_branch_sweep.py:34-54` adds the header, the stderr lines and the
    exit code.
  - The tool has no `--json` option (`vrg_branch_sweep.py:77-86`).
- **Carrier:** stdout plus stderr in a temp log. The parsed result goes to
  `$GITHUB_STEP_SUMMARY` and to `::warning::` annotations.
- **Mechanism:** awk column splitting and sed capture groups.
- **Producer of the text:** Vergil.
- **Decisions that depend on it:**
  - A parse/summary mismatch turns the job red. `report-branch-sweep`
    (`ops-github-config.yml:464-500`) then files an ops issue.
  - Merged-PR leftovers raise a warning block and annotations that point an
    operator at missing after-merge processing.
- **Failure modes:**
  - Renaming an action (`deleted`) or a state (`MERGED`), or changing the
    column order, makes the step fail closed. The author designed it that way
    (`:11-13`), but it produces an ops issue for a cosmetic producer change.
  - A dry-run wording change (`would delete`) or a localized message breaks
    the summary sed.
  - Branch names are safe to split on whitespace (ref names cannot contain
    it), but reasons containing `#` are passed through unparsed.
- **JSON alternative:** none.
- **Suggested direction:** add `vrg-branch-sweep --json`, a versioned
  document with `outcomes[]` entries of `{branch, pr, state, action, reason}`
  and `counts`. The summary and reconciliation then become `jq` and need no
  reconciliation step.

### D3 (P1): release version and tag taken from `vrg-version show` stdout with no format check

- **Parsers and consumers:**
  - `vergil-actions/.github/workflows/cd.yml:58-60` (vergil-actions' own
    release) runs `version=$(vrg-version show)` and writes `version=` and
    `tag=v$version` to `$GITHUB_OUTPUT`. These feed the tag-exists check, the
    `freeze-internal-refs` action and `tag-and-release`.
  - `cd-release.yml:479-481` does the same for every fleet repo's release,
    feeding the tag check, the evidence gate, the registry publish and the
    tag push.
  - `cd-release.yml:186` passes the value to `vrg-package check-unpublished`.
  - `cd-release.yml:261` and `ci-package.yml:79` pass `--version "$(vrg-version show)"`.
  - `actions/ci/version-bump/version-divergence/action.yml:84-91` runs
    `eval "$HEAD_VERSION_CMD"` and `eval "$MAIN_VERSION_CMD" 2>/dev/null || main_version=""`.
    The commands are `vrg-version show` and `vrg-version show --ref origin/main`
    (`ci-version-bump.yml:126-127`), and this is the PR version-bump gate.
  - `cd-docs.yml:146` passes `version-command: vrg-version show --major-minor`,
    which `actions/cd/docs/deploy/action.yml:117-119` evals into the mike
    version.
  - `actions/cd/release/tag-and-release/action.yml:58-60` builds
    `tag=${TAG_PREFIX}${VERSION}` without validating it.
- **Producer:** the `vrg-version` tool, `bin/vrg_version.py:78-80`, which
  prints the bare version. Errors go to stderr (`:88`).
- **Carrier:** the tool's stdout, then step outputs.
- **Mechanism:** command substitution, with no regex check before the value
  is written to `$GITHUB_OUTPUT` or used as a tag.
- **Producer of the text:** Vergil.
- **Decisions that depend on it:** tag creation, the GitHub Release,
  registry publish, internal-ref freezing, the docs version, and the
  version-bump merge gate.
- **Failure modes:**
  - Stray stdout from the tool (a deprecation notice, a banner, a second line)
    becomes part of the tag. A multi-line value also injects extra
    `key=value` lines into `$GITHUB_OUTPUT`.
  - An empty string creates the tag `v`.
  - In version-divergence, `2>/dev/null || main_version=""` swallows a failed
    read of main's version, which the engineering principles forbid. The
    comparison then runs as if main had no version.
  - Contrast: `vergil-containers/.github/workflows/cd-docker-publish.yml:189-195`
    validates `VERSION` against `^[0-9]+\.[0-9]+\.[0-9]+$` and fails loudly.
- **JSON alternative:** none on `vrg-version`. The fleet already has the
  pattern `vrg-package matrix --github-output` (`cd-release.yml:194`,
  `ci-package.yml:242`), where the tool writes its own validated outputs.
- **Suggested direction:**
  - Give `vrg-version show` a `--json` option (`{version, major_minor, scheme}`)
    or a `--github-output` option.
  - Meanwhile, validate in each consumer with a strict regex, the way
    cd-docker-publish does.
  - Remove the `2>/dev/null ||` fallback.

### D4 (P2): release back-merge detected by matching the head commit message

- **Parsers:**
  - `vergil-actions/.github/workflows/cd-docs.yml:168-172` (the `report` job's `if:`).
  - `vergil-containers/.github/workflows/cd.yml:91-95` (`report-image-publish`'s `if:`).
  - Both use
    `startsWith(github.event.head_commit.message, 'Merge pull request #') && contains(..., format(' from {0}/release/', github.repository_owner))`.
- **Producer:** GitHub's merge-commit message. Its format is fixed only by the
  canonical repo setting that Vergil enforces:
  `vergil-tooling/src/vergil_tooling/lib/github_config.py:209-210` sets
  `merge_commit_title="MERGE_MESSAGE"` and `merge_commit_message="PR_TITLE"`.
  The `release/*` branch name is Vergil's release convention.
- **Carrier:** the push event's `head_commit.message`.
- **Mechanism:** `startsWith` and `contains` in a workflow `if:`.
- **Producer of the text:** shared. GitHub writes the subject; Vergil controls
  the template setting, the branch naming and the PR title that becomes the
  message body.
- **Decisions that depend on it:** whether a develop push files or skips an
  ops-queue report (`docs-deploy-develop`, image publish).
- **Failure modes:**
  - Settings drift, or a squash or rebase merge of the release PR, means the
    back-merge is not recognised. Its CD failures are then double-reported:
    once to the ops queue, once by the release records.
  - `contains` scans the whole message, PR-title body included. A non-release
    PR whose title contains `from <owner>/release/` would suppress reporting.
  - The same subject regex appears in vergil-tooling at `lib/linkage.py:142`,
    a second consumer of the same implicit contract.
- **JSON alternative:** `GET /repos/{r}/commits/{sha}/pulls` returns the PR
  with `head.ref` as JSON. linkage.py already falls back to it.
- **Suggested direction:** add a small resolve step (a `vrg` helper with
  `--json`) that classifies the push as a release back-merge from the
  associated PR's `head.ref` and `base.ref`, and gate on that step's output.

### D5 (P2): CI evidence asset names hardcoded in the workflow, read via a jq-to-lines-to-grep hybrid

- **Parser:** `vergil-actions/.github/workflows/cd-release.yml:531-537`
  - `assets="$(gh release view "$TAG" --json assets --jq '.assets[].name')"`
  - then `grep -qxF -- "$asset"` for `"${TAG}-ci-evidence.tar.gz"` and
    `"${TAG}-ci-evidence-manifest.json"`.
  - `:625-630` does the same for the SBOM name.
- **Producer:** the asset names come from vergil-tooling's
  `evidence_asset_name` and `evidence_manifest_name`, which the comment at
  `cd-release.yml:507-508` names. They are written by
  `vrg-ci-evidence assemble` and uploaded by
  `actions/cd/release/ci-evidence-attach/action.yml:126-131`.
- **Carrier:** the GitHub Release asset list (third-party JSON), compared
  against Vergil's naming contract, which is duplicated as a string literal.
- **Mechanism:** jq output flattened to newline text, then `grep -x`.
- **Producer of the text:** Vergil names the assets; GitHub lists them.
- **Decisions that depend on it:** whether a re-run of a release re-gates,
  re-attests and re-attaches evidence (`evidence_check.outputs.needed`).
- **Failure modes:** a rename in vergil-tooling silently desynchronises the
  check. Every re-run would then think evidence is missing and re-attach it,
  or, with a partial match, think it is present. The newline flattening is
  safe because asset names cannot contain newlines.
- **JSON alternative:** the `gh` JSON is already in hand. Only the names are
  duplicated.
- **Suggested direction:** add `vrg-ci-evidence status --tag T --json`
  (expected vs present assets), or have the tool print its asset names as
  JSON. Keep the membership test in `jq` (`any(.assets[]; .name == $n)`).

### D6 (P2): `vergil.toml` re-parsed by ad-hoc inline Python in several actions, bypassing `vrg-ci-resolve --format json`

- **Parsers:**
  - `vergil-actions/.github/workflows/ci-version-bump.yml:105-116` reads
    `project.release-model`. If it is `none`, `releases=false`; any other
    value, a typo included, gives `releases=true`.
  - `ci-docs.yml:81-90` reads `project.primary-language` to choose the
    mkdocs command.
  - `actions/cd/docs/deploy/action.yml:81-90` reads `primary-language` and
    `versioning-scheme`. `scheme == 'none'` skips mike.
  - `actions/shared/setup/vergil/read-pin.sh` reads `[dependencies].vergil`.
    It is strict and fails loudly.
  - `actions/package/setup/detect.sh:97-99` reads the ref.
- **Producer:** the repo's `vergil.toml`, a Vergil-defined schema. The
  canonical reader is the `vrg-ci-resolve` tool. Its JSON is consumed
  correctly in `actions/shared/setup/vergil/derive.sh:77-137`, with type
  checks such as `has("build-enabled")` and an error on an unexpected value.
- **Carrier:** a repo file, parsed with `tomllib`. The parsing is structured;
  the problem is that the schema logic is duplicated.
- **Producer of the text:** Vergil (its config schema).
- **Decisions that depend on it:** whether the version-bump gate runs, and the
  docs build and deploy mode.
- **Failure modes:**
  - Schema evolution in vergil-tooling (renamed keys, defaults, validation)
    is not seen by these readers. An unrecognised `release-model` silently
    enables the gate. A missing key prints an empty string, which reads as
    "not python" or "versioned".
  - The defaults diverge from the resolver's.
- **JSON alternative:** `vrg-ci-resolve --format json` exists and is already
  in use (derive.sh).
- **Suggested direction:** extend the resolver output (release-model,
  versioning-scheme, the docs runner) and route these readers through the
  `shared/setup/vergil` outputs.

### D7 (P2): quality evidence for common and custom checks is a raw text transcript

- **Where:** `vergil-actions/.github/workflows/ci-quality.yml:136-141` and
  `:198-203` run `vrg-validate --check common|custom 2>&1 | tee ci-reports/quality-{common,custom}.log`.
  The logs are uploaded and emitted as the `ci-evidence-quality` payload
  (`:587-594`).
- **Producer:** the `vrg-validate` tool's human-readable output.
- **Carrier:** an artifact, then the release evidence bundle.
- **Mechanism:** the logs are not parsed in this scope. The comment at
  `:127-135` says the harvester accepts the transcript as proof that the gate
  ran.
- **Producer of the text:** Vergil.
- **Decisions that depend on it:** whether the evidence payload is
  non-empty, which the release-time harvest (`vrg-ci-evidence harvest`)
  enforces.
- **Failure modes:** nothing can audit which checks ran or passed from a
  transcript. Any later consumer that wants that must scrape it.
- **JSON alternative:** a structured `vrg-validate` run record already exists.
  `actions/ci/evidence/reports/reports.sh:415-475` reads `.head`,
  `.exit_code` and `.stages[].status` and `.skip` from `VALIDATE_RECORD` with
  `jq`.
- **Suggested direction:** emit that JSON record for the common and custom
  stages as the evidence payload. Keep the log as an attachment only.

### D8 (P2, well-guarded): the live-check manifest passes a custom line format between jobs

- **Producer:** `vergil-actions/actions/publish/index/live-check/live-check.sh:62-87`
  (`cmd_manifest` prints `<sha256> <path>` lines and refuses paths that
  contain spaces). `action.yml:57-75` writes it as a multi-line step output
  with a random heredoc delimiter, which becomes
  `publish-index.yml:67` `index-manifest`.
- **Parser:** `live-check.sh:128-140`, a strict
  `^([0-9a-f]{64})\ ([^[:space:]]+)$` match that refuses `..` paths, via
  `action.yml:78-94` and `publish-index.yml:148`.
- **Carrier:** a job output.
- **Mechanism:** a bash regex.
- **Producer of the text:** Vergil.
- **Decisions that depend on it:** whether the deployed package index is
  verified live. The publish-index job passes or fails on it, and the result
  is reported to the ops queue.
- **Failure modes:** low. The format is strict on both sides and kept in one
  file. It has no version field.
- **JSON alternative:** none.
- **Suggested direction:** optional. Use a JSON array of `{sha256, path}`
  with a `schema` field if the manifest ever grows more fields.

---

## Findings: low impact (P3)

### D9 (P3): ops-report `results` is a comma list built from workflow expressions

- **Where:** `vergil-actions/actions/ops/report/action.yml:25-30` and `:140`.
  It is consumed by the `vrg-ops-report` tool.
- **Callers:** for example `ops-epic-rollup.yml:200`
  (`'skipped' || needs.X.result` joined by `,`).
- The tokens come from a closed vocabulary (success, failure, cancelled,
  skipped), so the risk is low.
- A JSON array input (`toJSON(needs)`) would let the tool see job names too.

### D10 (P3): `vrg-whoami --mode` is matched exactly in about 30 places

- **Examples:** `ops-epic-rollup.yml:70-74`, `ops-github-config.yml:395-400`
  and `ops-epic-sweep.yml:95-100`.
- `bin/vrg_whoami.py:78-81` documents `--mode` as a machine-readable single
  token, and the match fails closed (`!= automation` exits 1). Acceptable.
- Noted only because the identical snippet is copied about 30 times. A
  shared action, or `vrg-whoami --require automation`, would remove the
  duplication.

### D11 (P3): the package tier is chosen from the `release/*` branch-name convention

- **Where:** `vergil-actions/.github/workflows/ci-package.yml:214-218`.
  `BASE_REF == main && HEAD_REF == release/* && HEAD_REPO == REPOSITORY`
  selects `tier=full`.
- The inputs are structured event fields, but the signal is a naming
  convention. Renaming release branches would silently drop release PRs to
  the reduced tier.

### D12 (P3): `check-test-suites-run` awk-parses workflow YAML as text

- **Where:** `vergil-actions/scripts/bin/check-test-suites-run:52-80` splits
  each line into words and takes the word after `bash`/`sh` or any word that
  starts with `./`. Line 91 sed-strips comments from `validate-custom`.
- This is a validation gate over Vergil's own sources.
- Its siblings `check-nightly-harnesses:55-101` and
  `check-secret-environments:131-191` use `yq` on the same files, so the
  structured option already exists. Block scalars, YAML anchors and quoting
  can mislead the awk version.

### D13 (P3): a vergil-containers pin script's stdout goes into `$GITHUB_OUTPUT` without validation

- **Where:** `vergil-containers/.github/workflows/ci-images.yml:115` and
  `:126`, and `cd-docker-publish.yml:545`, run
  `image="$(python3 docker/pins/workflow_images.py trivy-image)"` and
  `printf 'image=%s\n'`.
- A multi-line or empty value would corrupt outputs. Elsewhere in the same
  workflows, digests and SHAs are regex-checked before use
  (`cd-docker-publish.yml:324` and `:439`).

### D14 (P3): first-release detection greps `git ls-remote` for Vergil's tag scheme

- **Where:** `vergil-actions/actions/ci/version-bump/version-divergence/action.yml:52-65`
  runs `grep -qE 'refs/tags/v[0-9]+\.[0-9]+\.[0-9]+'`. The tail is
  unanchored, so `v1.2.3-rc1` or `v1.2.3foo` also count as a release.
- The tag names are Vergil's (`tag-and-release`); the listing is git's.
  Anchor it with `$` and use `--refs`, which is already passed.

---

## Third-party text (brief)

| Where | Text parsed | Machine-readable mode? |
|---|---|---|
| `cd-release.yml:368` | `gpg --list-secret-keys --with-colons` via awk | Already the machine format. Good. |
| `cd-release.yml:531`, `:625`; `ops-github-config.yml:629`, `:648`; `cd-docs.yml:127`, `ops-github-config.yml:192` | `gh ... --json/--jq` | Uses JSON. Good. The `@tsv` and newline flattening is safe for these fields. |
| `actions/package/setup/detect.sh:107-111`, `:146-151`; `shared/setup/vergil/install-tooling.sh:195-225`; `vergil-containers cd-docker-publish.yml:198-205` | `git ls-remote` via awk/sed, with SHA regex validation | git has no JSON mode. Exact `$2 ==` matching and SHA checks are good. |
| `shared/setup/vergil/install-tooling.sh:286` | `python --version` regex | Could use `python -c 'import sys; print(sys.version_info)'`. Strict regex, low risk. |
| `ci/toolchain/assert/assert.sh:67-80`, `:126-140` | Line 1/line 2 of Vergil's own inline `python -c` and `node -p` scripts | Vergil writes the script, so the format is effectively its own. Regex-validated. Could print JSON. Low risk. |
| `actions/package/setup/check-toolchain.sh:66`, `:89` | `<tool> --version` text | No uniform JSON. Regex-validated. |
| `publish/index/live-check/live-check.sh:58`, `:96` | `sha256sum` output; `curl --dump-header` via awk | No alternative. Handled carefully (last header block, case-insensitive). |
| `cd/docs/deploy/deploy.sh:72-79` | `mike list --json` | Uses JSON. The comment at `:12-18` records that an earlier text-parse guard looked for a `[default]` marker that mike never prints, and so never matched. This is a past instance of the failure mode this audit targets. |
| `vergil-containers package-cache-warm.yml:117-122` | The cache key scheme of `ghcr-cleanup-action` | Duplicated, with a loud failure if it drifts (`:179-183`). |
| `shared/security/trivy/scan.sh` | trivy JSON converted to SARIF | Structured. Good. |

## Good patterns already in place (context)

- **`vrg-epic-parent --json`, then `jq` with a type check:**
  `ops-epic-rollup.yml:87-91`. The `jq` raises an error when `.epic` is
  missing or of the wrong type. This is the model the other findings should
  follow.
- **`vrg-ci-resolve --format json`:** `shared/setup/vergil/derive.sh:77-137`,
  with validated `build-enabled`.
- **`vrg-package matrix --github-output`:** `ci-package.yml:242`,
  `cd-release.yml:194`. The tool writes its own outputs, and they are consumed
  with `fromJSON` (`ci-package.yml:55`, `:151`; `ci-test.yml:67`;
  `ci-quality.yml:220`, `:297`, `:380`).
- **The `vrg-validate` run record and skip records:**
  `ci/evidence/reports/reports.sh:415-475`, `:519-523`, `:630-635`, read
  with `jq`.
- **Evidence tools lists:** `ci-quality.yml:579-582`,
  `ci-security.yml:198-202`, `ci/evidence/emit/action.yml:79-92`. All JSON.
- **Exit-code contracts:**
  - `vrg-ci-evidence harvest` and `assemble`
    (`cd/release/ci-evidence-gate/action.yml:76-98`,
    `ci-evidence-attach/action.yml:96-120`);
  - `vrg-dependabot-audit` and `vrg-trusted-authors check` (0/1/2);
  - `ci/evidence/assert/build-gate.sh` checks closed vocabularies.
- **File handoff as JSON:**
  - `vrg-trusted-authors check --values-out trusted-authors-values.json`
    (`ops-github-config.yml:265`);
  - the vergil-containers lifecycle `results.json`
    (`vergil-containers ops.yml:96-160`);
  - `selection.py`/`pr_jobs.py` JSON (`ci-images.yml:86-104`);
  - `vrg-upstream-refresh prepare` and `publish` through an artifact
    directory (`ops-upstream-refresh.yml:126-132`, `:179`, `:210`).

## Cross-cutting patterns

1. **Two vrg tools without JSON modes feed control flow (D1, D2).**
   `vrg-github-repo-config audit` and `vrg-branch-sweep` have their human
   reports scraped. In both, a producer-side wording change either silently
   flips a result (D1) or files a spurious ops issue (D2). Fix on the producer
   side in vergil-tooling: add a versioned `--json` (or `--format json`).
2. **Scalar stdout captured with no validation (D3, D13).** `$(vrg-version show)`
   flows straight into tags, releases and `$GITHUB_OUTPUT`. The fleet has
   strict counter-examples in vergil-containers. Two options: a
   `--github-output` or `--json` mode on the tool, or a shared "capture and
   validate" helper.
3. **Implicit contracts duplicated across the producer and consumer repos
   (D4, D5, D6, D11).** The merge-commit subject, evidence asset names,
   `vergil.toml` keys and the `release/*` naming are each re-encoded as string
   literals in workflows. They should be asked of the producing tool, which
   already exists in most cases (`vrg-ci-resolve`, `vrg-ci-evidence`).
4. **JSON without a schema version.** The JSON records Vergil does pass
   (skip records, evidence tool lists, resolver output) carry no `schema`
   or `version` field. Compatibility is keyed on the vergil-tooling release
   number instead (`reports.sh:283-296` `release_at_least`). A
   `schema_version` in each record would decouple consumers from release
   numbering.
5. **Hybrids.** In D5, JSON is flattened to lines and then grepped. In D2,
   stderr is merged into stdout before parsing. Both are fixable once the
   membership test or the parse stays in `jq`.
6. **Silent fallbacks next to parsing.**
   `version-divergence/action.yml:85` (`2>/dev/null || main_version=""`) and
   D1's "no match means success" are the two places where a parse or read
   failure turns into a green result.

---

## H: human-authored, parsed

### What was checked, and what was not found

I searched every `.github/workflows/*.yml` in every repo, plus the
vergil-actions actions and scripts, for these patterns:

- `issue_comment` or `pull_request_review` triggers;
- `github.event.{comment,issue,pull_request}.{body,title,labels}`;
- `workflow_dispatch` inputs;
- workflow_call string inputs.

None of them matched in a way that parses human free text:

- No workflow reads an issue or PR body, a comment, a title, a label or a
  review. Comment commands and checkbox parsing do not exist at the workflow
  layer.
- The only `workflow_dispatch` input is `dry_run` in
  `vergil-containers/.github/workflows/package-cleanup.yml:91-94`. It is
  `type: boolean`, so it is safe.
- `epic-rollup` fires on every issue close, but it decides only through
  `vrg-epic-parent --json` (`ops-epic-rollup.yml:87-91`), which reads the
  native sub-issue relation. Any parsing of labels or bodies happens inside
  vergil-tooling, which is out of this scope.

### Where human text is parsed

The human free text that is parsed lives in two places:

- **Caller YAML.** A maintainer hand-writes the `with:` values in a repo's
  thin `ci.yml`, `cd.yml` or `ops.yml`. They reach the reusable workflows as
  workflow_call `type: string` inputs.
- **`vergil.toml`.** See D6 above.

### Entries

#### H1 (P1): free-form shell strings are `eval`'d

- **Where:**
  - `actions/cd/release/registry-publish/publish.sh:39` runs
    `eval "${PUBLISH_CMD}"`. The command comes from the caller's
    `build-command`/`publish-command` via
    `registry-publish/action.yml:63-67` and `cd-release.yml:743-744`.
  - `actions/cd/docs/deploy/action.yml:118` runs
    `VERSION=$(eval "$VERSION_COMMAND")`.
  - `actions/ci/version-bump/version-divergence/action.yml:84-85` evals
    `head-version-command` and `main-version-command`.
- **What it gates:** registry publish, the docs version and alias, and the
  version-bump merge gate.
- **Notes:** no fleet caller sets `build-command`, `publish-command` or
  `release-artifacts` (grep over all callers). Only Vergil's own
  `cd-docs.yml:146` and `ci-version-bump.yml:126-127` pass `vrg-version`
  commands. The free-form surface is unused but still open.
- **Replacing tool:** move build, publish and version resolution into
  `vergil.toml` keys, resolved by `vrg-ci-resolve --format json` (or by
  `vrg-ecosystem-resolve`, which already names ecosystems). Then drop the
  shell-string inputs.

#### H2 (P1): `release-artifacts` and `sbom-output-file` use a `$VERSION` placeholder and word splitting

- **Where:**
  - `cd-release.yml:725-732` substitutes
    `${RELEASE_ARTIFACTS//\$VERSION/$VERSION}`.
  - `actions/cd/release/tag-and-release/action.yml:133-134` runs
    `release_args+=( $INPUT_RELEASE_ARTIFACTS )`, an unquoted split plus
    glob expansion.
  - `registry-publish/action.yml:73-78` and `cd-release.yml:617` substitute
    `$VERSION` into the SBOM path.
- **What it gates:** which files are attached to the GitHub Release, and
  whether the SBOM goes into the evidence bundle. A wrong path only warns
  (`cd-release.yml:630-632`).
- **Failure modes:**
  - A path with a space splits into two arguments.
  - A typo in the placeholder, such as `${VERSION}` or `$version`, is left
    literal.
  - A glob that matches nothing is passed through literally.
- **Replacing tool:** a `[release] artifacts = [...]` array in `vergil.toml`,
  with `{version}` templating validated by `vrg-ci-resolve` or
  `vrg-release-validate-inputs`, emitted as a JSON list.

#### H3 (P2): semgrep `extra-config` is split on whitespace

- **Where:** `actions/ci/security/semgrep/action.yml:44-46` runs
  `read -ra extra <<< "$EXTRA_CONFIG"`.
- **What it gates:** which Semgrep rulesets run, and therefore the security
  gate.
- **Failure mode:** a config path containing a space breaks.
- **Replacing tool:** a JSON array input, or a `[security] semgrep-configs`
  list in `vergil.toml` resolved by `vrg-ci-resolve`.

#### H4 (P2): `window-days` is a `type: string` numeric input

- **Where:** `ops-epic-sweep.yml:31-35` declares the input, and `:113-114`
  passes it to `vrg-epic-audit --window-days "$WINDOW_DAYS"`.
- **What it gates:** how far back the nightly sweep closes epics and tasks.
- **Notes:** the value is validated only by the tool's argparse. A
  `type: number` input would let GitHub reject a bad value at dispatch or
  call time.
- **Replacing tool:** none needed beyond the input type change.

#### H5 (P3): the hand-typed enumerated strings are already validated

- `language` is checked by `vrg-release-validate-inputs`
  (`validate-inputs/action.yml:23-44`) and by `contains(fromJSON(...))`
  (`cd-release.yml:736`).
- `package-tier` goes through a `case` with an error
  (`ci-package.yml:209-227`).
- `container-prefix` goes through a `case` with an error
  (`package/image-prefix/apply.sh:4-10`).
- `epic-repo` is a plain repo name.
- These validate closed vocabularies and fail loudly. Acceptable. Moving them
  into `vergil.toml` and `vrg-ci-resolve` (as D6 suggests) would make one
  tool own all of them.

#### H6 (P2, cross-reference to D6): `vergil.toml` is human-authored and read by ad-hoc inline parsers

- **Where:**
  - `ci-version-bump.yml:105-116`: an unknown `release-model` silently
    enables the gate.
  - `ci-docs.yml:81-90` and `cd/docs/deploy/action.yml:81-90`: a missing key
    reads as an empty string.
- **Replacing tool:** a `vrg-config` (or `vrg-ci-resolve`) schema-validated
  read with `--format json`, plus an authoring command such as
  `vrg-config set` or `init`, so humans write the structured form through a
  validator rather than by hand.
