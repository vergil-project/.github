# Package index build and package signing without per-run Ubuntu mirrors — design

- **Epic:** vergil-project/.github#1934
- **Planning issue:** vergil-project/.github#1933 (review history is in its comments)
- **Status:** approved

## 1. Intent

A slow or failing Ubuntu package mirror can no longer fail a release. The
two release-path jobs that apt-install tools on a bare GitHub runner on every
run stop doing so: the tools are baked into the Vergil base container image
once, at image build time, and both jobs run in that image.

## 2. Why

On 2026-11-30 Ubuntu's mirrors were degraded: `security.ubuntu.com` answered
in about 20 seconds and `archive.ubuntu.com` timed out. Both publish-index
runs for the vergil-tooling 2.1.362 release (vergil-project/packages runs
46422524507 and 46427573340) failed at `apt-get install`, exit 100, with
`Connection failed` and `503 Service Unavailable` on `libdrpm0`, `libzck1`
and `libcreaterepo-c0`. The release's `package-index` stage failed, so the
release could not finish and kept vergil-tooling's release lock, which blocks
every agent submit in that repo until the index publishes.

The release's behaviour was correct; its dependency was not. Every release
that publishes packages depends on Ubuntu's mirrors being up at that moment,
through two jobs in vergil-actions:

- `build-index` in the reusable `.github/workflows/publish-index.yml` (called
  by vergil-project/packages' "Publish package index") runs a bare
  `apt-get update` and `apt-get install -y createrepo-c rpm dpkg-dev gnupg`,
  with no retries, no timeouts and no fallback mirror.
- `package-sign` in `.github/workflows/cd-release.yml` runs "Install rpm
  signing tools", an `apt-get install` of `rpm` and `gnupg`. It carries the
  fail-fast options of vergil-actions issue #931 (three retries with no
  delay, 20-second timeouts, a 60-second dpkg lock wait), but it still needs
  a mirror to answer during the release.

Vergil's container images already solve this problem at build time.
vergil-containers' `docker/common/apt-mirror.dockerfile` gives every image
build a mirror list that fails over from Canonical's hosts to mirrors outside
`ubuntu.com` (mirrors.edge.kernel.org, mirrors.dotsrc.org), with the same
fail-fast apt configuration. An outage there fails an image build, which is
retried on its own schedule; it does not hold a release.

## 3. Goals

1. The base image carries every tool the two jobs call: `createrepo_c`,
   `rpm`, `rpmkeys`, `rpmsign`, `dpkg-deb`, `gpg` and `gh`. `prod-base` (and
   `dev-base`) already carry all but `createrepo_c`. `dpkg-dev`, which
   `build-index` installs today, is not added: the index build calls only
   `dpkg-deb`, which ships with `dpkg` (vergil-tooling
   `lib/package/index/apt.py`, `lib/package/index/collect.py`).
2. `build-index` and `package-sign` run in the Vergil base image, with no apt
   step left in either job.
3. No bare-runner `apt-get` can be added to vergil-actions' workflows or
   actions without the fail-fast options, and none can be added back to the
   two containerised jobs.
4. A real release proves it: a publish-index run and a `package-sign` run,
   both in the container, succeed.

## 4. Non-goals

- **The release's hold rule does not change.** A `package-index` miss keeps
  holding `release-records`, `rearm`, `unlock` and `close-tracking`
  (vergil-tooling `lib/release/handoff.py`, epic vergil-project/.github#1664
  §5.3), so the release lock stays held until `vrg-release --resume`
  delivers the index. Publishing the packages stays synchronous with the
  release: the human's direction is to make releases more tightly coupled
  to their deployment over time, not less, and an index allowed to drift
  behind a finished release would leave work that nothing tracks. The
  package publish is a required feature (it dogfoods the packaging
  mechanism), even while the fleet's own dependencies on the packages are
  weak.
- Other bare-runner apt steps outside the release path are not moved into
  containers; the guard (goal 3) only holds them to the fail-fast options.
- The index build's own logic (`vrg-package index`) does not change.

## 5. Anti-goals

- **A fallback apt install inside a containerised job.** Installing the tools
  "just in case" at run time would bring back the exact dependency this epic
  removes. A job whose image lacks a tool fails, loudly, and the image is
  fixed.
- **A silent tool gap in the image.** The image build must prove the tools
  run, not only that a package was installed.

## 6. Approach

Three options were considered:

1. **Bake createrepo-c into the base image and run both jobs in
   `prod-base`.** The pattern most ops workflows already use
   (`ghcr.io/vergil-project/${{ inputs.container-prefix || 'prod' }}-base:latest`).
   It adds a few megabytes to every image that extends base. **Chosen.**
2. **Bake it into `pkg-ubuntu`, the packaging toolchain image.** `base` is
   built from `pkg-ubuntu` (vergil-containers
   `docker/versions/manifest.yml`), so the tool would reach `base` too, but
   it would also reach every packaging build cell's image, which never calls
   it. Adding it to `base` puts it only where the two jobs run.
3. **Keep the bare runner and only harden the apt step** (the fail-fast
   options and the fallback mirror list). Cheapest, but the release still
   depends on a mirror answering at release time, which is what this epic
   exists to remove.

The human chose option 1.

### 6.1 vergil-containers: createrepo-c in the base image

A new fragment, `docker/common/createrepo-c.dockerfile` (or the builder's
equivalent), included by `docker/base/Dockerfile.template`, installs
`createrepo-c` from the distribution's archive, unpinned like `rpm` and
`pandoc`. Its build-time smoke check, in the manner of
`common/rpm.dockerfile`, runs each tool the two jobs call:
`createrepo_c --version`, `rpmsign --version` (or its equivalent proof that
`rpmsign` runs), `rpmkeys`, `dpkg-deb` and `gpg`. The build fails if any is
missing.

`dpkg-dev` is not installed (goal 1). The image docs
(`docs/site/docs/images/index.md`) list the new tool.

### 6.2 vergil-containers release

The change reaches `prod-base:latest` only through a vergil-containers
release, which is human-gated. Until it does, the vergil-actions changes
must not merge in a form that runs on `prod-` images. The plan orders the
work so the vergil-actions jobs switch only after a validation confirms the
published `dev-` and `prod-` base images carry the tools.

### 6.3 vergil-actions: `build-index` in the container

`build-index` gains `container:
ghcr.io/vergil-project/${{ inputs.container-prefix || 'prod' }}-base:latest`
(adding the `container-prefix` input if the workflow lacks it, as its
siblings carry it), and loses "Install index tools". The header comment and
the step comments describing the bare runner are corrected. Everything else
the job does (the git install of vergil-tooling, the signing environment,
the manifest, the Pages artifact) is unchanged in intent; the builder
confirms each still works in a container.

### 6.4 vergil-actions: `package-sign` in the container

`package-sign` gains the same `container:` and loses "Install rpm signing
tools". Its comment on where `dpkg-deb` and `rpm` come from is corrected.
The builder confirms that the `package-signing` environment's secrets,
`id-token: write` and `actions/attest-build-provenance` behave the same in a
container, and that the job's use of `RUNNER_TEMP` holds there.

### 6.5 vergil-actions: the apt guard

A CI check in vergil-actions covers the code that runs: workflow `run:`
blocks under `.github/workflows/`, composite-action `run:` steps under
`actions/`, and the scripts those steps execute. Test harnesses (each
`tests/` directory) are excluded by that rule, since their `apt-get` text is
mock or assertion data, not a call. The check fails when:

- an `apt-get` call lacks the fail-fast options (`Acquire::Retries`,
  `Acquire::Retries::Delay=false`, the http and https timeouts and the dpkg
  lock timeout), unless it is in a workflow job that declares a
  `container:`. Every call in a composite action or its scripts is held to
  the rule, since a composite action cannot know whether its caller runs on
  a bare runner. Options passed through a shell variable or array (as
  `cd-release.yml`'s `apt_opts`) count as present only when that variable's
  definition, in the same step or script, carries every fail-fast option;
- any code it covers calls plain `apt` (whose command line is not stable for
  scripts) rather than `apt-get`; or
- `build-index` or `package-sign` runs `apt-get` while it declares
  `container:`, in its own steps or in any local action it calls (nested
  local actions and their scripts included). A bare-runner job, such as a
  revert release restores (§6.6), is held to the fail-fast options instead.

Apt reached only through a script generated or downloaded at run time (such
as `actions/shared/setup/system-packages/install.sh`, which runs the script
`vrg-container-system-packages --install-script` prints) has no literal
call to check. Each such path is listed in an explicit allow-list in the
check, with the reason, so a new one is a visible decision rather than a
silent gap. An allow-list entry that names no tracked file fails the check,
and so does a release job the check names that is missing from its
workflow, so a rename cannot take a path or a job out of its reach. Only
the check's own tests may substitute another allow-list; a normal run
always uses the one in the check.

Its mechanism (a test script in the style of the repo's existing workflow
layout tests, or an extension of an existing one) is the builder's call. It
is tested with input that breaks each rule, and with input that must pass: a
variable defined with every option, an allow-listed path and a test harness
under `tests/`.

### 6.6 Release and validation

A vergil-actions release (human-gated) delivers the two jobs to the callers
through their `vX.Y` pins. Both jobs are then proven before any product
release depends on them, since a failure inside a real release holds its
lock, the outage this epic removes:

- **`package-sign`:** a release of vergil-project/packages, blocked by the
  vergil-actions release. Its cd-release run signs a real `.rpm` (the
  noarch keyring package) in the containerised `package-sign`. No fixture
  repo builds packages (none has a `[package]` section), so the fixture-run
  rule's runs would never reach the job. The release carries an update to
  the packages README saying where the index is built and the packages are
  signed.
- **`build-index`:** a manual `workflow_dispatch` of vergil-project/packages'
  "Publish package index", run right after the vergil-actions release, whose
  `build-index` runs in the container and succeeds.

Callers pin the moving `vX.Y` tag, so the vergil-actions release switches
every caller to both containerised jobs at once. No product that publishes
packages is released between that release and both proofs passing, apart
from the vergil-project/packages release that is the `package-sign` proof;
the next such release is blocked by both proofs. If either proof fails, the immediate
response is a vergil-actions revert release that restores the bare-runner
jobs with the fail-fast apt step, so releases are not frozen while a forward
fix is built.
A final validation then checks that release (a vergil-tooling release
exercises both jobs): its `package-sign` job and the publish-index run it
triggers both ran in the container and succeeded.

## 7. Constraints

- `prod-base:latest` is a moving tag, as every ops workflow already uses it.
  The jobs follow that convention rather than pinning a digest. Both jobs
  hold the package-signing secrets, so they now trust whatever the
  vergil-containers publish path puts at `prod-base:latest`. That is the
  same trust cd-release's `release` job already places in its moving-tag
  prod image while holding the automation App's key. The builder confirms
  that the identities able to write `prod-base` are no wider than those able
  to write that image, and likewise for `dev-base` against the `dev-` images
  the `release` job runs in under `container-prefix: dev`, since both jobs
  take their image prefix from the caller. If either is wider, the jobs pin
  a digest instead and the plan adds the bump to each vergil-containers
  release.
- A job declares one environment; `build-index` (`index-signing`) and
  `package-sign` (`package-signing`) keep theirs.
- `build-index` must keep installing vergil-tooling from git, never from the
  index it rebuilds (vergil-actions issue #1144).
- Each repo's change lands through its own same-repo PR; the containers
  release precedes the vergil-actions switch to `prod-` images.

## 8. Left to the builder

- Whether the environment-gated secrets, OIDC and attestation steps need any
  adjustment in a container; the validation (§6.6) proves the result.
- The fragment's exact placement in the base template.
- The guard's mechanism (§6.5).
