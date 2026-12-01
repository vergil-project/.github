# index-build-resilience: the package index build and package signing without per-run Ubuntu mirrors — implementation plan

- **Epic:** vergil-project/.github#1934
- **Planning issue:** vergil-project/.github#1933 (review history is in its
  comments)
- **Status:** approved

> **For agentic workers:** each implementation task is one PR, run with
> `issue-implement`; operational tasks are run with `issue-deploy` or
> `issue-validate`. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** a slow or failing Ubuntu mirror can no longer fail a release.
`build-index` and `package-sign` run in the Vergil base image, which carries
every tool they call, and a CI guard keeps a bare-runner apt call from coming
back without the fail-fast options.

**Architecture:** vergil-containers adds `createrepo-c` to the base image,
and base's build-time invariants prove every tool the two jobs call runs.
Once a vergil-containers release has published `prod-base` with it,
vergil-actions moves `build-index` (`publish-index.yml`) and `package-sign`
(`cd-release.yml`) into `<prefix>-base:latest` and deletes their apt steps.
A new `scripts/bin/check-bare-apt` check, run by `validate-custom`, then
holds the rule. A vergil-actions release switches every caller at once. Two
proofs follow, before any other product release: a manual publish-index
dispatch, and a release of vergil-project/packages, the smallest product
that runs `package-sign`.

**Tech Stack:** Dockerfile fragments and bash build checks with pytest
(vergil-containers), GitHub Actions YAML and bash checks tested with bash
test scripts and yq v4 (vergil-actions), MkDocs site docs.

**Spec:** [`spec.md`](spec.md) in this directory. Section references (§6.5)
are to it.

## Global Constraints

- **The image reference**, in both jobs, exactly:
  `ghcr.io/vergil-project/${{ inputs.container-prefix || 'prod' }}-base:latest`
  (§6.1, §6.3). It follows the moving tag; a digest pin is made only if
  Task 4's step 4 finds a path that can write `prod-base` or `dev-base`
  without equally writing the matching `prod-` or `dev-` images (§7).
- **The tools** the image must carry and run, and base's invariants check:
  `createrepo_c`, `rpm`, `rpmkeys`, `rpmsign`, `dpkg-deb`, `gpg`, `gh`
  (goal 1). `dpkg-dev` is not installed.
- **No apt in either containerised job**, and no fallback install of any
  kind (§5). A missing tool fails the job.
- **The fail-fast options**, all five, on every `apt-get` call the guard
  holds (§6.5): `Acquire::Retries=<n>`, `Acquire::Retries::Delay=false`,
  `Acquire::http::Timeout=<n>`, `Acquire::https::Timeout=<n>`,
  `DPkg::Lock::Timeout=<n>`, each `<n>` a positive integer. The values
  `cd-release.yml` uses today (3, false, 20, 20, 60) are the reference.
- **The release's hold rule is unchanged** (§4): a `package-index` miss
  still holds `release-records`, `rearm`, `unlock` and `close-tracking`.
  No task touches vergil-tooling's `lib/release/handoff.py`.
- `build-index` keeps installing vergil-tooling from git
  (`install-source: git`), never from the index (vergil-actions #1144).
- Each job keeps its environment: `build-index` `index-signing`,
  `package-sign` `package-signing`.
- Each repo's change lands through its own same-repo PR.

## Review Focus

1. **A step that still assumes the bare runner.** Inside the container the
   job runs as root with no `sudo`, `RUNNER_TEMP` is `/__w/_temp`, and the
   workspace is a bind mount. Expected: every remaining step of both jobs
   (checkout, `setup/vergil`, the download and upload actions,
   `attest-build-provenance`, the gpg and rpmsign script) works unchanged.
   Tasks 5 and 6 each grep their job for `sudo`, and Tasks 9 and 11 prove
   the rest on real runs.
2. **A tool that installs but does not run** (a missing shared library, an
   `rpmsign` split into another package). Expected: the base image build
   fails, naming the tool (Task 2's invariant check runs each one).
3. **An `apt-get` the guard misreads.** The text `apt-get` in a comment or
   in an `echo` string is not a call; an option set spread over backslash
   continuation lines is one call; `sudo apt-get`, `env X=1 apt-get` and
   `foo && apt-get` are calls. Expected: the guard follows those readings
   (Task 7's cases `comment_passes`, `echo_text_passes`,
   `continuation_options_pass`, `after_andand_fails`).
4. **A stale allow-list entry.** An allow-listed generated-script path that
   was renamed or deleted. Expected: the guard fails, naming the entry, so
   the allow-list cannot hide a new path (Task 7 `stale_allow_entry_fails`).
   The same holds for a renamed release job: the guard fails rather than
   stop guarding it (Task 7 `release_job_renamed_fails`).

---

## Delivery table

Every task is filed under the epic, vergil-project/.github#1934, in the
repo its PR lands in (or its operational task runs against). The ID is the
`Plan task:` key `file-tasks` writes.

| ID | Repo | Kind | Delivers | Blocked by | Group |
| --- | --- | --- | --- | --- | --- |
| 1 | .github | task (#1935) | Spec and plan, this PR | — | - |
| 2 | vergil-containers | task | `createrepo-c` in the base image; base's invariants run every release tool; image docs | — | - |
| 3 | vergil-containers | deployment | vergil-containers release attested: it carries Task 2 | 2 | - |
| 4 | vergil-containers | validation | The published `dev-base` and `prod-base` images carry and run the tools | 3 | - |
| 5 | vergil-actions | task | `build-index` runs in `<prefix>-base`, with a `container-prefix` input and no apt step | 4 | - |
| 6 | vergil-actions | task | `package-sign` runs in `<prefix>-base`, with no apt step | 4 | - |
| 7 | vergil-actions | task | `scripts/bin/check-bare-apt`, its tests, wired into `validate-custom` | 5, 6 | - |
| 8 | vergil-actions | deployment | vergil-actions release attested: `v2.1` carries Tasks 5–7 | 5, 6, 7 | - |
| 9 | packages | validation | A dispatched publish-index runs `build-index` in the container and succeeds | 8 | - |
| 10 | packages | task | The README says where the index is built and the packages signed: the change the proof release carries | 8 | - |
| 11 | packages | validation | A vergil-project/packages release runs `package-sign` in the container and succeeds | 9, 10 | - |
| doc-review | vergil-actions | bookend | Documentation review: index-build-resilience | 8 | - |
| 12 | vergil-tooling | validation | The next vergil-tooling release runs both jobs in the container | 11 | - |
| retrospective | .github | bookend | Retrospective: index-build-resilience | all | - |

- **No groups.** Each vergil-actions change is its own reviewable PR, and
  the order the table gives (Task 7 after 5 and 6, since the guard fails
  while either job still runs apt) is enough.
- **The image comes first** (§6.2). Tasks 5 and 6 are blocked by Task 4,
  so neither job can reach a vergil-actions release before `prod-base`
  carries the tools.
- **No fixture run** (§6.6). No fixture builds packages: none of the six
  fixtures' `vergil.toml` has a `[package]` section, so `cd-release`'s
  `package-matrix` disables `package-sign` for every fixture, and no
  fixture calls `publish-index`. The fixture-run rule therefore seeds none.
  Task 11 proves `package-sign` with a release of vergil-project/packages
  (the noarch keyring), the smallest product that runs it: its release
  lock holds only the packages repo's submits, not vergil-tooling's. The
  packages repo changes rarely, so Task 10 gives that release the change
  §6.6 names for it to carry, the README update.
- **Fresh `dev-` images.** No later step runs against `dev-` images: Tasks
  5 and 6's own CI does not run either job, and every caller uses `prod`.
  Task 4 still checks `dev-base`, as §6.2 asks.
- **Workflow-file pushes.** Tasks 5 and 6 change files under
  `.github/workflows/`. If GitHub refuses the agent's push for them,
  `issue-implement`'s handoff to the human applies.
- **Filing.** Tasks 2–12 and the two bookends are filed at `file-tasks`,
  each in its repo, linked under #1934, with the `Blocked-by:` refs above.
  Task 1 is #1935. Every repo is in `vergil-project`, so no proxy epic.
- **Advisories.** Before `Tasks filed: yes`, every advisory that tracks the
  planning issue is retargeted from it to the task that fixes it, chosen
  from the advisory itself, never from this plan. Every candidate task is
  in `vergil-project`, so none moves.

## Reset points

- **After Task 2 merges:** the human releases vergil-containers with
  `vrg-release` (Task 3's precondition). Its CD on `main` publishes the
  `prod-` images.
- **From the first merge of Task 5 or 6 until Task 7 merges:** the human
  holds vergil-actions releases, as part of coordinating releases across
  the active epics, so no release carries only part of the switch.
- **After Tasks 5, 6 and 7 merge:** the human releases vergil-actions with
  `vrg-release`, moving the `v2.1` tag (Task 8's precondition). **The
  freeze starts at this release** (§6.6): no release of vergil-tooling,
  vergil-python or vergil-project/packages until Task 11 closes, except
  Task 11's own proof release.
- **Right after that release (Task 9):** the human dispatches
  publish-index in vergil-project/packages and posts the run, since
  `vrg-gh` refuses `workflow run` to the agent.
- **Once Tasks 9 and 10 close (Task 11):** the human cuts a
  vergil-project/packages release with `vrg-release`, carrying Task 10,
  and posts its version. The freeze lifts when
  Task 11 closes.
- **If Task 9 or Task 11 fails:** the human cuts a vergil-actions revert
  release at once, restoring the bare-runner jobs with the fail-fast apt
  step (§6.6). The revert removes each job's `container:` and restores its
  install step with all five fail-fast options, modelled on
  `cd-release.yml`'s current `apt_opts` array (the old `publish-index.yml`
  step had none), so it passes the guard's rule 3. The failed task stays open, the freeze lifts with the
  revert, and the forward fix is a follow-up task under this epic. If
  Task 11's packages release is the one that failed, the human then
  resumes it with `vrg-release --resume`, so it completes on the
  bare-runner jobs and frees the packages repo's release lock.
- **Task 12** waits for the human's next vergil-tooling release, cut
  whenever it is due.

---

### Task 2: createrepo-c in the base image (vergil-containers)

Spec §3 goal 1, §5, §6.1.

**Files:**

- Create: `docker/common/createrepo-c.dockerfile`
- Modify: `docker/base/Dockerfile.template` (the include, right after
  `# @include common/rpm.dockerfile`)
- Modify: `docker/base/checks-invariants.sh` (a new check, and its line in
  the header's list)
- Modify: `docker/versions/test_includes.py`
- Modify: `docs/site/docs/images/index.md` (the tool table)
- Modify: `docs/site/docs/architecture/index.md` (the common-fragment list)

**Interfaces:**

- Produces: every image built on base carries `createrepo_c`, and base's
  invariants fail the build unless each of the seven tools runs. Tasks 5
  and 6 rely on `prod-base:latest` carrying them.

- [ ] **Step 1: Write the failing test** in `docker/versions/test_includes.py`:

  ```python
  CREATEREPO_C = "docker/common/createrepo-c.dockerfile"

  def test_createrepo_c_scoped_to_base():
      dm = includes.dependency_map(ROOT)
      assert {k for k in dm if CREATEREPO_C in includes.fragments_of(
          ROOT / "docker" / k / includes.TEMPLATE)} == {"base"}
      assert {k for k, v in dm.items() if CREATEREPO_C in v} == {"base"} | _on_base()
  ```

- [ ] **Step 2:** run it with
  `vrg-container-run -- pytest docker/versions/test_includes.py -k createrepo`;
  expected FAIL (the fragment is not included).
- [ ] **Step 3: Create the fragment.** Header comment in the manner of
  `rpm.dockerfile`: what it is for (the package index's dnf metadata,
  `build-index` in vergil-actions' `publish-index.yml`, epic
  vergil-project/.github#1934), unpinned by design like `rpm` and `pandoc`.
  One `RUN`: `apt-get update`, `apt-get install -y
  --no-install-recommends createrepo-c`, remove the lists, then
  `createrepo_c --version`. The apt mirror list base inherits from
  `pkg-ubuntu` applies, so it needs no options of its own.
- [ ] **Step 4: Include it** in `docker/base/Dockerfile.template` on the line
  after `# @include common/rpm.dockerfile`.
- [ ] **Step 5: Add the invariant** to `checks-invariants.sh`: a function
  `release_tools_run`, registered with `check "release tools run"
  release_tools_run`, that runs each of `createrepo_c --version`,
  `rpm --version`, `rpmkeys --version`, `rpmsign --version`,
  `dpkg-deb --version`, `gpg --version` and `gh --version` with output to
  `/dev/null`, and for each that fails calls `say "<tool> does not run"`
  and returns 1 after trying all seven. If `rpmsign --version` is not
  supported by the image's rpm, use `rpmsign --help` and say so in a
  comment. Add `release tools run` to the header's list of checks, citing
  epic vergil-project/.github#1934.
- [ ] **Step 6: Document it** in `docs/site/docs/images/index.md`: a table row
  after `rpm`, `createrepo-c | Build dnf repository metadata (createrepo_c)`.
  In `docs/site/docs/architecture/index.md`, a bullet after
  `rpm.dockerfile`'s, in its style: **`createrepo-c.dockerfile`**, the
  distro's `createrepo_c`, for the package index's dnf metadata.
- [ ] **Step 7:** run the test again; expected PASS. Run
  `vrg-container-run -- vrg-validate`; expected green.
- [ ] **Step 8: Commit** with `vrg-commit --type feat --scope base`. The PR's
  image build in CI is the proof that the new invariant passes; its log
  shows `checks-invariants: ok   release tools run`.

### Task 3: vergil-containers release attested (deployment)

Blocked by Task 2.

- **Intro:** marks Task 2 released. The vergil-containers release's CD on
  `main` publishes the `prod-` images, `prod-base` among them. Task 4
  checks what it published.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-containers#<Task 2>` exits 0. On exit 4 (no
  record), the precondition is attested instead by a comment on this task:
  `Release attested: vergil-containers v<X.Y.Z> carries
  vergil-project/vergil-containers#<Task 2's PR>.`
- **Procedure:** the release-record check. Then, in the vergil-containers
  main clone, `vrg-git fetch origin --tags` and `vrg-git merge-base
  --is-ancestor <Task 2's merge commit> v<X.Y.Z>`.
- **Acceptance:** the record check passes, or the attestation is present,
  and the ancestry check exits 0. The result names the release version.

### Task 4: The published base images carry the tools (validation)

Blocked by Task 3.

- **Intro:** confirms that both base images the jobs can use (`prod-base`,
  the default, and `dev-base`, under `container-prefix: dev`) were
  published from a commit containing Task 2, and that their builds ran the
  `release tools run` invariant. The host has no docker, so the proof is
  the publishing runs, whose build fails if any tool does not run.
- **Preconditions:** Task 3 is closed, naming the release version.
- **Procedure:**
  1. `vrg-gh run list --repo vergil-project/vergil-containers --branch
     develop --workflow <the CD workflow> --json
     databaseId,headSha,conclusion,createdAt` (the workflow file is read
     from `.github/workflows/` at `origin/develop`). Take the **earliest**
     successful run whose `headSha` contains Task 2's merge commit
     (`vrg-git merge-base --is-ancestor`) and that built base: the run that
     built the new layer, not one that reused it from the registry cache.
  2. In that run (`vrg-gh run view <id> --repo
     vergil-project/vergil-containers --log`), the line
     `checks-invariants: ok   release tools run` appears in **both** base
     build jobs (amd64 and arm64), and the job that promotes the `dev-base`
     tag (the `publish` job for base, since the build jobs push by digest
     only) concluded `success`. If either build job logs the checks step
     as `CACHED` instead, stop for the human: the task does not pass on a
     cached step.
  3. The same checks on the CD run on `main` for the release tag Task 3
     names, for `prod-base`.
  4. **The trust constraint (§7).** The identities and paths that can
     write `prod-base` must be no wider than those that can write the
     `prod-<suffix>` image cd-release's `release` job runs in. In
     vergil-containers at that release tag, list every workflow and job
     that can write `prod-base`: each that holds `packages: write`, or
     calls `cd-docker-publish.yml` (scheduled, manual and cleanup jobs
     included, wherever they publish, retag, untag or delete). For each,
     confirm that it can equally write the `prod-<suffix>` images, under
     the same repository `GITHUB_TOKEN` and the same grant. Make the same
     comparison for `dev-base` against the `dev-<suffix>` images, since
     both jobs run in `dev-base` under `container-prefix: dev`. If any of
     them can write a base image and not the matching images, the task fails and stops
     for the human: the design then needs a digest pin and a per-release
     bump task, which is a plan change. Tasks 5 and 6 both wait on this
     task, so neither job reaches a release before the check.
- **Acceptance:** both runs succeeded, all four base build jobs carry the
  invariant line, both tag-promoting jobs succeeded, and step 4 found no
  path that can write `prod-base` or `dev-base` without equally writing the
  matching `prod-<suffix>` or `dev-<suffix>` images. The result names the
  two run URLs and every workflow and job step 4 listed, each with the
  grant it holds.

### Task 5: `build-index` in the container (vergil-actions)

Spec §6.3.

**Files:**

- Modify: `.github/workflows/publish-index.yml`
- Modify: `docs/site/docs/workflows/index.md` (the "Container image prefix"
  section's `publish-index` sentence)
- Modify: `docs/site/docs/workflows/publish-index.md` (its opening
  section's inputs and runner sentences)
- Modify: `.github/workflows/README.md`, only if its `publish-index.yml`
  row mentions the bare runner

**Interfaces:**

- Produces: `publish-index.yml` gains `on.workflow_call.inputs.container-prefix`
  (`type: string`, `required: false`, `default: prod`, a description in
  the manner of `cd-release.yml`'s), the shape the repo's convention in
  `.github/workflows/README.md` gives and
  `actions/shared/setup/primary-suffix/tests/container-prefix.test.sh`
  enforces. Callers that pass nothing get `prod`. The packages repo's
  caller is not changed.

- [ ] **Step 1 (red): Add `container:`** to `build-index`, the exact
  reference in Global Constraints, after `runs-on`. Run
  `bash actions/shared/setup/primary-suffix/tests/container-prefix.test.sh`;
  expected FAIL, since the workflow uses `inputs.container-prefix` without
  declaring it.
- [ ] **Step 2 (green): Add the input** under `on.workflow_call`, `inputs:`
  above `secrets:`. Run the test again; expected PASS.
- [ ] **Step 3: Delete "Install index tools"** and its comment.
- [ ] **Step 4: Correct the comments.** The header's `build-index` bullet
  says it runs in the base image, which carries its tools (epic
  vergil-project/.github#1934). The `report` job's comment ("It runs on
  the bare runner like the jobs it reports") now says it runs on the bare
  runner, since it needs none of the image's tools. Every other comment of
  the job stays as it is.
- [ ] **Step 5: Check for runner-only assumptions.** `grep -n sudo` over the
  `build-index` job returns nothing. Read the
  `./actions/shared/setup/vergil` action and the `live-check` action the
  job uses for `sudo` or runner-only paths. If either has one, stop for
  the human: §8 leaves the adjustment to the builder, but a change to a
  shared action widens this task.
- [ ] **Step 6: Correct the site docs.** Replace "(`publish-index` runs on
  the bare runner and has no such input.)" with a sentence saying
  `publish-index` takes the input for its `build-index` job. In
  `docs/site/docs/workflows/publish-index.md`, replace "The workflow takes
  no inputs." with a sentence documenting `container-prefix` (default
  `prod`), and replace the sentence saying it "runs directly on
  `ubuntu-24.04` rather than in a vergil container image" with one saying
  `build-index` runs in `<prefix>-base`, which carries its tools, so the
  job installs nothing.
- [ ] **Step 7:** `vrg-container-run -- vrg-validate` green (actionlint, the
  secret-environment check and the reporting-jobs layout test included);
  commit with `vrg-commit --type fix --scope publish-index`.

### Task 6: `package-sign` in the container (vergil-actions)

Spec §6.4.

**Files:**

- Modify: `.github/workflows/cd-release.yml` (the `package-sign` job only)
- Modify: `docs/site/docs/actions/package-setup.md` (the "Job timeouts and
  the runner host" section)

**Interfaces:**

- Consumes: the existing `inputs.container-prefix` of `cd-release.yml`.
  Update its description so it also names `package-sign`'s base image.

- [ ] **Step 1 (red):** confirm the change is still to make:
  `yq '.jobs."package-sign".container' .github/workflows/cd-release.yml`
  prints `null`, and the job has an "Install rpm signing tools" step.
- [ ] **Step 2: Add `container:`** to `package-sign`, the exact reference in
  Global Constraints, after `runs-on`.
- [ ] **Step 3: Delete "Install rpm signing tools"** and its six-line
  comment block about the hosted image's sources. Run the step 1 query
  again (green): it prints the image reference, and the step is gone.
- [ ] **Step 4: Correct the comments.** "Check every package's runtime"
  says `dpkg-deb` and `rpm` come from the base image, not "on the runner"
  and "installed above". Update the `container-prefix` input's
  description.
- [ ] **Step 5: Check for runner-only assumptions.** `grep -n sudo` over the
  job returns nothing. `GNUPGHOME`, the passphrase file and the rpm
  database stay under `RUNNER_TEMP`, which the container maps to
  `/__w/_temp`. That path is short, so gpg-agent's socket path stays well
  within its limit. No other change.
- [ ] **Step 6: Correct the site docs.** In
  `docs/site/docs/actions/package-setup.md`, rewrite the "Job timeouts and
  the runner host" section's opening paragraph: `package-sign` runs in
  `<prefix>-base`, which carries `rpm` and `gnupg`, and installs nothing,
  so the apt options it lists no longer apply to it. Keep the paragraph
  listing every package job's `timeout-minutes`, and retitle the section
  if "the runner host" no longer fits it.
- [ ] **Step 7:** `vrg-container-run -- vrg-validate` green; commit with
  `vrg-commit --type fix --scope cd-release`.

### Task 7: The apt guard (vergil-actions)

Spec §3 goal 3, §6.5.

**Files:**

- Create: `scripts/bin/check-bare-apt` (mode 100755)
- Create: `scripts/tests/bare-apt.test.sh` (mode 100755)
- Modify: `scripts/bin/validate-custom` (one call, and its header comment)
- Modify: `docs/site/docs/development/validation.md` (a paragraph for the
  sixth check)

**Interfaces:**

- Produces: `check-bare-apt [--allow-list-file <path>] <repo-root>` (the
  option for its tests only): exit 0 with a one-line summary
  (`Bare apt check: <n> files OK, <k> allow-listed`), or exit 1 with one
  `ERROR: <path>:<line>: <reason>` line per violation on stderr. It needs
  yq v4 (mikefarah), as `check-secret-environments` does.

**What it reads** (tracked files only, from `git ls-files`):

- `run:` blocks of every job in `.github/workflows/*.yml` and `*.yaml`,
  noting whether the job declares `container:` and the job's id;
- `run:` steps of every `actions/**/action.yml` and `action.yaml`;
- every shell script under `actions/` (`*.sh`, or a file whose first line
  is a `sh` or `bash` shebang);
- in every case, skipping any path with a `tests/` directory component.

**What a call is:** after joining backslash-continued lines and dropping
comments (from an unquoted `#` at a word start), an `apt-get` or `apt` word
in command position: at the start of a command, optionally after `sudo`
(and its flags), `env` and `NAME=value` words, where a command starts at
the line start or after `&&`, `||`, `;`, `|`, `(`, `then`, `do` or
`else`. A word inside a quoted string is not a call.

**The rules,** each a distinct error reason:

1. `apt-get` in job `build-index` of `publish-index.yml` or job
   `package-sign` of `cd-release.yml`, while that job declares
   `container:`: `apt in a containerised release job`. Without
   `container:` (a revert release restoring the bare-runner job), the
   call falls under rule 3 instead. Rule 1 also follows every local action
   a containerised release job calls (`uses: ./actions/...`), through
   nested local `uses:` and into every shell script in those actions'
   directories (each action's own directory, `tests/` excluded): an
   `apt-get` anywhere there, or an allow-listed path reached that way,
   fails with the same reason, naming the job and the path. Third-party
   actions are out of its reach; the header comment says so.
2. Plain `apt` anywhere in scope: `plain apt; use apt-get`.
3. An `apt-get` call missing a fail-fast option, unless it is in a
   workflow job that declares `container:`: `apt-get without <option>`,
   naming the first missing option. Options count when they are literal on
   the call, or when the call expands a variable or array (`"$opts"`,
   `"${opts[@]}"`) whose assignment in the same `run:` block or script
   carries all five. The options are those in Global Constraints.
4. An `ALLOWED_GENERATED_APT` entry (`"<path>|<reason>"`, the
   `CI_ONLY_ACTION_SUITES` shape) that names no tracked file:
   `stale allow-list entry`.
5. A release job named in rule 1 that is missing from its workflow, while
   that workflow file is tracked: `release job not found`, naming the
   workflow and the job. Rule 1's two jobs are kept in one list,
   `RELEASE_JOBS` (`"<workflow>|<job>"`, in the allow-list's shape), so a
   renamed job fails the check instead of falling out of rule 1's reach.

The allow-list starts with one entry:
`actions/shared/setup/system-packages/install.sh|runs the apt script
vrg-container-system-packages --install-script prints, which has no literal
call to check`. An allow-listed file is skipped by rules 2 and 3 only.

- [ ] **Step 1: Write the failing tests** in `scripts/tests/bare-apt.test.sh`,
  in the shape of `secret-environments.test.sh` (a scratch git repo per
  case, the check run on it, the exit status and the named path and reason
  asserted). Cases:
  - `bare_apt_get_fails`: a bare-runner job running
    `sudo apt-get install -y x` with no options; exit 1, reason
    `apt-get without Acquire::Retries`.
  - `all_options_literal_pass`: the same call with all five options; exit 0.
  - `array_with_all_options_passes`: `cd-release.yml`'s current `apt_opts`
    array and its two calls, verbatim; exit 0.
  - `array_missing_option_fails`: that array without
    `DPkg::Lock::Timeout`; exit 1, naming it.
  - `variable_defined_elsewhere_fails`: a call expanding a variable that no
    assignment in its block defines; exit 1.
  - `container_job_passes`: a bare `apt-get` in a job with `container:`;
    exit 0.
  - `composite_action_fails`: a bare `apt-get` in an `action.yml` `run:`
    step; exit 1.
  - `action_script_fails`: a bare `apt-get` in `actions/x/run.sh`; exit 1.
  - `tests_dir_skipped`: a bare `apt-get` in `actions/x/tests/x.test.sh`;
    exit 0.
  - `plain_apt_fails`: `apt install x` in a script; exit 1, reason
    `plain apt; use apt-get`.
  - `release_job_any_apt_fails`: an `apt-get` with all five options in a
    job named `build-index` of `publish-index.yml` that declares
    `container:`; exit 1, reason `apt in a containerised release job`.
  - `release_job_local_action_apt_fails`: a containerised `build-index`
    that `uses: ./actions/x`, whose `action.yml` `run:` step has an
    `apt-get` with all five options; exit 1, naming the job and
    `actions/x/action.yml`.
  - `release_job_nested_action_script_fails`: `./actions/x` uses
    `./actions/y`, which runs `actions/y/run.sh` holding an `apt-get`;
    exit 1, naming the script.
  - `release_job_allow_listed_action_fails`: a containerised
    `package-sign` that `uses:` the allow-listed action's directory;
    exit 1.
  - `reverted_release_job_passes`: the same job with no `container:` and
    an `apt-get` carrying all five options; exit 0. The same job and call
    without `DPkg::Lock::Timeout`; exit 1, naming it.
  - `comment_passes`, `echo_text_passes`: `# apt-get update` and
    `echo "run apt-get later"`; exit 0.
  - `continuation_options_pass`: the five options on continuation lines;
    exit 0.
  - `after_andand_fails`: `true && apt-get update`; exit 1.
  - `allow_listed_passes`: a bare `apt-get` in an allow-listed path; exit 0.
  - `stale_allow_entry_fails`: an allow-list naming a missing path; exit 1.
    The test points the check at an alternative allow-list with a
    test-only argument, `--allow-list-file <path>` (one entry per line),
    which only `bare-apt.test.sh` passes. The check reads no environment
    variable for its lists, and `validate-custom` calls it without the
    argument, so a normal run always uses the allow-list in the check
    (§6.5).
  - `env_does_not_replace_allow_list`: a stale entry passed through the
    environment instead of the argument is ignored; exit 0 on a repo whose
    built-in allow-list is current.
  - `release_job_renamed_fails`: a tracked `publish-index.yml` whose
    containerised job is named `index` instead of `build-index`, with an
    `apt-get` carrying all five options; exit 1, reason
    `release job not found`, naming `publish-index.yml` and `build-index`.
- [ ] **Step 2:** run `bash scripts/tests/bare-apt.test.sh`; expected FAIL
  (the check does not exist).
- [ ] **Step 3: Write `check-bare-apt`** as above, in bash with yq, its header
  comment giving the rules and citing epic vergil-project/.github#1934.
- [ ] **Step 4:** run the tests; expected PASS. Run the check on the repo
  itself: `scripts/bin/check-bare-apt .`; expected exit 0 (Tasks 5 and 6
  removed the only literal calls).
- [ ] **Step 5: Wire it in** `validate-custom`, after the nightly harness
  check, so it is the sixth check: `echo "Running: bare apt check"` and
  `"$ROOT/scripts/bin/check-bare-apt" "$ROOT" || status=1`. Add it to the
  header comment. In `docs/site/docs/development/validation.md`, add a
  paragraph after the fifth check's, in its style: "The sixth check,
  `scripts/bin/check-bare-apt`, …", giving its five rules and the
  allow-list. The test suite runs through the existing
  `scripts/tests/*.test.sh` loop.
- [ ] **Step 6:** `vrg-container-run -- vrg-validate` green (it runs the
  check, its tests and the test-script mode check); commit with
  `vrg-commit --type ci --scope validate`.

### Task 8: vergil-actions release attested (deployment)

Blocked by Tasks 5, 6 and 7.

- **Intro:** confirms the rolling `v2.1` tag carries Tasks 5–7. Callers pin
  `v2.1`, so this release switches every caller to both containerised
  jobs. It starts the freeze (Reset points).
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-actions#<T>` exits 0 for each of Tasks 5, 6 and 7.
  On exit 4 (no record), the precondition is attested instead by a comment
  on this task: `Release attested: vergil-actions v2.1.<Z> carries
  vergil-project/vergil-actions#<PR>, #<PR> and #<PR>.`
- **Procedure:**
  1. The release-record checks.
  2. In the vergil-actions main clone: `vrg-git fetch origin --tags`, then
     `vrg-git merge-base --is-ancestor <merge commit> v2.1` for each of
     the three tasks' merge commits.
- **Acceptance:** every record check passes, or the attestation is present,
  and every ancestry check exits 0. The result names the release version
  and says the freeze is in force until Task 11 closes.

### Task 9: `build-index` proven in the container (validation)

Blocked by Task 8.

- **Intro:** the first run of the containerised `build-index`, dispatched
  by hand right after the vergil-actions release, so that no product
  release is its first run (§6.6).
- **Preconditions:**
  - Task 8 is closed.
  - **Human-attested: the dispatch.** `vrg-gh` refuses `workflow run` to
    the agent, so the human runs, in their own terminal:

    ```bash
    gh workflow run publish-index.yml --repo vergil-project/packages --ref develop
    ```

    and posts the run on this task: `Dispatched:
    https://github.com/vergil-project/packages/actions/runs/<id>`.
- **Procedure:**
  1. Wait for the run to finish: `vrg-gh run view <id> --repo
     vergil-project/packages --json status,conclusion,jobs`.
  2. The `build-index` and `deploy` jobs concluded `success`.
  3. `build-index`'s log (`vrg-gh run view <id> --repo
     vergil-project/packages --log`) shows its "Initialize containers"
     step pulling `ghcr.io/vergil-project/prod-base:latest`, and no
     "Install index tools" step.
- **Acceptance:** steps 2 and 3 hold. The result names the run. On a
  failure, the task stays open, and the result says that the immediate
  response is a vergil-actions revert release (Reset points), naming the
  failing step.

### Task 10: The packages README names where the jobs run (packages)

Spec §6.3, §6.4, §6.6. Blocked by Task 8, so it merges only once callers run the
containerised jobs, and the release that carries it is Task 11's proof.

**Files:**

- Modify: `README.md` ("How the index is published" and "Signing")

- [ ] **Step 1:** In "How the index is published", add after the sentence
  ending "deploys to GitHub Pages": the index is built in the Vergil base
  container image (`prod-base`), which carries `createrepo_c`, `rpm`,
  `dpkg-deb` and `gpg`, so a rebuild installs nothing from Ubuntu's
  mirrors at run time (epic vergil-project/.github#1934).
- [ ] **Step 2:** In "Signing", the **Package signing** bullet says the
  package-sign job runs in the same base image.
- [ ] **Step 3:** `vrg-container-run -- vrg-validate` green; commit with
  `vrg-commit --type docs --scope readme`.

### Task 11: `package-sign` proven in the container (validation)

Blocked by Tasks 9 and 10.

- **Intro:** the first real run of the containerised `package-sign`,
  through a release of vergil-project/packages, whose lock holds only the
  packages repo (§6.6; the delivery table explains why no fixture run). The
  release also triggers a publish-index run, a second proof of
  `build-index`.
- **Preconditions:**
  - Tasks 9 and 10 are closed.
  - `vrg-release-record check vergil-project/packages#<Task 10>` exits 0:
    the human has cut the packages release that carries Task 10, the proof
    release. On exit 4 (no record), the precondition is attested instead
    by a comment on this task: `Release attested: packages v<X.Y.Z>
    carries vergil-project/packages#<Task 10's PR>.`
- **Procedure:**
  1. Find the packages repo's CD run on `main` for the release:
     `vrg-gh run list --repo vergil-project/packages --workflow cd.yml
     --branch main --json databaseId,headSha,conclusion`, the run whose
     head is the release's merge commit.
  2. Its `package-sign` job concluded `success`, and its log shows
     "Initialize containers" with `prod-base:latest` and no "Install rpm
     signing tools" step.
  3. The publish-index run that release triggered (run-name
     `Publish package index (vergil-project/packages)`, after the CD run)
     concluded `success`, with the same container evidence for
     `build-index`.
  4. The release finished: `vrg-release` reported every stage done, and
     the packages repo's release lock is free (the human's `vrg-release`
     output or a later agent submit in that repo shows it).
- **Acceptance:** steps 1–4 hold. The result names the release and both
  runs, and says the freeze is lifted. On a failure, as Task 9, and once
  the revert release is out and the human has resumed the packages release
  (Reset points), the result records that the packages repo's release lock
  is free.

### Task 12: The next vergil-tooling release (validation)

Blocked by Task 11.

- **Intro:** the final check that a real product release, the one that hit
  the outage, runs both jobs in the container (§3 goal 4, §6.6).
- **Preconditions:** Task 11 is closed. **Human-attested:** the human
  posts the version of the first vergil-tooling release cut after it:
  `Release: vergil-tooling v<X.Y.Z>.`
- **Procedure:** the checks of Task 11 steps 1–3 on vergil-tooling's CD
  run on `main` for that release, and on the publish-index run it
  triggered (run-name naming `vergil-project/vergil-tooling`).
- **Acceptance:** both jobs ran in the container and concluded `success`.
  The result names the release and both runs.

### Bookends

- **Documentation review** (vergil-actions, `Plan task: doc-review`),
  blocked by Task 8. Confirm that:
  - vergil-actions' site docs and workflow README describe both jobs as
    running in `<prefix>-base`, and `publish-index`'s `container-prefix`
    input;
  - vergil-actions' docs name the bare-apt check, if its validation checks
    are documented;
  - vergil-containers' image docs list `createrepo-c`;
  - vergil-tooling's site docs on the package index and on releases
    (`docs/site/docs/reference/package-config.md` and the release guide)
    say nothing of a bare-runner apt install.

  Spawn a per-repo doc task for any repo that still needs a change.
- **Retrospective** (.github, `Plan task: retrospective`), blocked by
  every other task.

## Evolution during execution

These entries were written at the retrospective (2026-12-01), from the
rulings recorded on the epic issue, vergil-project/.github#1934, at the
times given. They were not appended when each change was ruled.

- **2026-11-30 — the vergil-actions release hold stays; no release
  group.** Tasks 5, 6 and 7 met every release-group rule, but the plan
  gave them no group and asked for a release hold instead. They were
  already in flight as separate runs when this was noticed, so the hold
  stayed for this epic. The planning gap was filed as
  vergil-project/vergil-claude-plugin#1612.
- **2026-11-30 — two tasks added after Task 11's proof release failed.**
  The packages 1.1.4 release failed in `package-sign`: Ubuntu's rpm macros
  set `%__gpg` to `/usr/bin/gpg2`, which the base image does not ship, and
  Task 2's invariant ran only `rpmsign --version`. The human ruled a
  forward fix over the revert release in Reset points, and added
  vergil-project/vergil-actions#1498 (`package-sign` points `__gpg` at the
  `gpg` on `PATH`) and vergil-project/vergil-containers#1078 (the
  invariant signs and verifies a throwaway rpm). Task 11 stayed open, and
  the freeze held, until a vergil-actions release carried #1498 and the
  human resumed packages 1.1.4.
