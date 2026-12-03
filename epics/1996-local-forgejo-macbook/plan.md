# Local Forgejo on a portable services host: implementation plan

- **Epic:** vergil-project/.github#1996
- **Planning issue:** vergil-project/.github#1995 (review history is in its comments)
- **Status:** draft

> **For agentic workers:** each task below is filed as its own issue in the repo its PR
> lands in, and run with `issue-implement` (operational tasks with `issue-deploy` or
> `issue-validate`), driven by `epic-implement`. Steps use checkbox (`- [ ]`) syntax for
> tracking.

**Goal:** A `services` Lima VM on the MacBook Pro, defined in a new
`vergil-project/vergil-services` repository, running Forgejo v17, Postgres and one runner,
reached as `forge.home.arpa` from the Mac and the agent VMs only; the production merge model
proven on a playground repository; one-command rebuild that keeps the data; snapshot and
restore; the v17 → v18 upgrade (or its slip); and the architecture roadmap with its planning
issues.

**Architecture:** `vergil-services` holds a Lima VM definition, one directory per service
(`services/forgejo/` first) and a Bash lifecycle CLI, `bin/services`. All durable state lives
in a host directory (default `~/dev/services/`) that only the Mac and the `services` VM can
reach; the VM holds none. Forgejo and Postgres run as `nerdctl compose` containers; the
runner's jobs run on a second, separate container runtime in the same VM. A host file,
`~/.config/vergil/services-hosts`, written by `bin/services up`, maps service names to the
VM's stable address; `vrg-vm` copies its lines into each agent VM's `/etc/hosts`, and
injects the identity's own forge token with a git credential helper scoped to the forge. The
`vergil-vm` agent template joins the shared VM network and installs `fj`.

**Tech stack:** Bash, Lima, `nerdctl` and `nerdctl compose`, Forgejo v17 and Forgejo runner,
Postgres (vergil-services); Python 3 with pytest (vergil-tooling); Lima templates and shell
provisioning (vergil-vm); MkDocs (vergil-tooling site docs).

**Spec:** [`spec.md`](spec.md), in this directory. Read it with this plan; section numbers
below (§5.1, §5.3, …) are the spec's.

## Global constraints

- Forgejo `v17` on the stable track; the only pinned versions live in
  `services/forgejo/versions.env` (`FORGEJO_IMAGE`, `RUNNER_IMAGE`, `POSTGRES_IMAGE`), each a
  full version tag, never `latest`.
- Service names live under `home.arpa`. Forgejo is `forge.home.arpa`; clients never use an IP
  address, a VM name or a forwarded host port for a service.
- Host directory: default `~/dev/services/`, a configuration value (`SERVICES_HOST_DIR` in
  `~/.config/vergil-services/config.env`), mode `0700`. It is never inside, equal to or an
  ancestor of the top-level `projects_dir` in `~/.config/vergil/identities.toml` (the one
  source for that value; `~/dev/projects/` by default), never contains `~/.config`, and is
  never under any agent VM mount.
- The `services` VM mounts the host directory and nothing else of the Mac.
- Container runtimes in the `services` VM: Forgejo and Postgres run on **rootful**
  containerd, a system service, so Forgejo publishes port 80 directly and file ownership on
  the host mount is not shifted by a user namespace; the VM is the boundary around this
  trusted software. The runner's jobs run on the second, separate runtime task 1 chooses
  (`RUNNER_RUNTIME`), because jobs run code the agent can write.
- Name resolution reaches every forge client: the Mac, the agent VMs, the `services` VM
  itself, the runner and its job containers all resolve `forge.home.arpa` to the same stable
  address.
- Cloud VMs are out of scope for this epic: they receive no forge token, credential helper or
  hosts lines, and cannot reach the forge. Only the Lima backend changes.
- On the shared VM network, only Forgejo's HTTP port is reachable. Postgres and the runner sit
  on container networks internal to the VM. No Lima bridged mode. Forgejo's open
  registration is off (`DISABLE_REGISTRATION = true`).
- Accounts: `pmoore` (human, ordinary user, organization owner), `forge-admin` (human, site
  admin, web UI only), `agent-user` (agent). The organization's name is a configuration value,
  `FORGE_ORG`, default `home`. The release role is the organization's team `release`, today
  with only `pmoore` as member. Every name is a configuration value; these are the defaults.
- `agent-user` never creates repositories and never updates `main`; no configuration or code
  names `pmoore` as the holder of the release right (§3.4).
- No long-lived admin token: setup uses `forgejo admin` inside the Forgejo container, and any
  API token it needs is minted for one run, with the shortest expiry v17 supports, and deleted
  before the run exits, on success or failure, by a deletion path that needs no user password
  (task 4 confirms it; with none, no one-run token is minted).
- `agent-user` creates no repository anywhere: not in the organization and not under its own
  account. Personal repositories stay open to `pmoore`.
- The agent token's reach: it carries the narrowest scopes v17 offers for the agent's work,
  and the repositories it reaches are set by `agent-user`'s team memberships (the `agents`
  team of each organization it works in; for this epic, `FORGE_ORG` alone) and by its having
  no repositories of its own. Where v17 cannot narrow a token further (per organization or per
  operation), the README records the limit as an accepted constraint; it is not worked around.
- `agent-user`'s token lives on the Mac at `~/.config/vergil/forge/agent-user.token`, mode
  `0600`, and reaches only VMs of the identity whose `identities.toml` stanza names it.
- No tool erases the host directory. `restore` refuses a non-empty target. `rebuild` never
  touches the host directory. Instance secrets (`SECRET_KEY`, `INTERNAL_TOKEN`,
  `JWT_SECRET`, the runner secret) are generated once, on first `bootstrap`, into
  `<host dir>/forgejo/secrets/`, and never regenerated.
- Every `bin/services` command runs on the Mac, by the human: the agent VMs cannot reach the
  services VM's SSH by design (§5.1). Agents develop and test `vergil-services` with static
  checks in the container, and check the live forge only over `http://forge.home.arpa/`.
- No Vergil repository moves to the forge; no `vrg-*` tool learns about Forgejo except
  `vrg-vm`'s injection in task 7.
- Validation is `vrg-container-run -- vrg-validate` only. In `vergil-services`, which has no
  primary language, `vrg-validate` runs the repository's checks only through
  `scripts/bin/validate-custom`, so every `tests/check-*.sh` is listed there, and a parity
  check fails when the list and the test files differ.

## Review focus

1. **The forge's address changes after a VM rebuild or a Mac reboot.** Expected: the name
   still resolves to the forge everywhere, because the address is stable (task 1 decides how)
   and `services up` rewrites `services-hosts` and fails loudly if the address differs from the
   one the Mac's `/etc/hosts` holds. Task 2 step 1 pins the mismatch failure.
2. **`bootstrap` run a second time against existing data.** Expected: it refuses, naming the
   existing `secrets/` directory, and generates nothing. Task 3 step 1 pins it.
3. **A host directory configured inside, equal to or above the projects directory, or
   holding `~/.config`.** Expected: every command refuses before starting the VM. Task 2
   step 1 pins it.
4. **The setup's temporary API token left behind after a failure.** Expected: the token is
   deleted on every exit path, by a path that needs no password. Task 4 step 1 pins it with
   a forced failure.
5. **An identity with no `forge_token_path` (the audit identity).** Expected: `vrg-vm` injects
   no token and no credential helper, writes the hosts lines only, and the VM starts normally.
   Task 7 step 1 pins it.
6. **`up` on an empty host directory.** Expected: `up` starts the VM only and says to run
   `bootstrap`; `bootstrap` then creates the data, and the next `up` starts the stack. Task 2
   step 1 and task 3 step 1 pin it.
7. **`restore` while the VM is running.** Expected: it refuses, naming `bin/services down`,
   and changes nothing. Task 6 step 1 pins it.

## Files

| Repo | File | Change | Task |
|---|---|---|---|
| vergil-services | `docs/decisions/0001-bootstrap-spike.md` | create: the spike's decisions | 1 |
| vergil-services | `lima/services.yaml` | create: the VM definition | 2 |
| vergil-services | `bin/services`, `lib/config.sh`, `lib/vm.sh`, `lib/hosts.sh` | create: CLI, config, VM lifecycle, hosts file | 2 |
| vergil-services | `scripts/bin/validate-custom`, `tests/check-validator-list.sh` | create: the check list and its parity check; each later task adds its checks | 2–6 |
| vergil-services | `services/forgejo/compose.yaml`, `services/forgejo/versions.env`, `services/forgejo/app.ini.tmpl`, `lib/forgejo.sh` | create: the forge stack and its bootstrap | 3 |
| vergil-services | `services/forgejo/setup-accounts.sh`, `lib/forge_api.sh` | create: accounts, org, team, token, branch protection | 4 |
| vergil-services | `services/forgejo/runner/` (`compose.yaml`, `config.yaml`), `lib/runner.sh` | create: the runner and its job runtime | 5 |
| vergil-services | `lib/snapshot.sh` | create: backup and restore | 6 |
| vergil-services | `README.md`, `docs/operating.md` | per task: commands, the move between Macs, the slip rule | 2–6, 9 |
| vergil-services | `tests/check-*.sh` | per task | 2–6 |
| vergil-tooling | `src/vergil_tooling/lib/identity.py` | `forge_token_path`, `forge_username` | 7 |
| vergil-tooling | `src/vergil_tooling/lib/vm_guest.py` | `inject_forge_access` | 7 |
| vergil-tooling | `src/vergil_tooling/bin/vrg_vm.py` | call it wherever `_inject_shared_paths` is called on the Lima backend, session launch included | 7 |
| vergil-tooling | `tests/vergil_tooling/test_identity.py`, `tests/vergil_tooling/test_vm_guest.py` | per task | 7 |
| vergil-tooling | `docs/site/docs/guides/account-setup.md`, `docs/site/docs/guides/credential-management.md` | the two settings; the forge token | 7 |
| vergil-vm | `templates/agent.yaml.skel`, `templates/provision/45-forge-client.sh` | the shared VM network; `fj` | 8 |
| vergil-vm | `tests/check-template-generation.sh`, `tests/check-provision-manifest.sh` | per task | 8 |
| .github | `epics/1996-local-forgejo-macbook/roadmap.md` | create: the roadmap | R1 |

## Delivery

| ID | Task | Repo | Kind | Group | Blocked by |
|---|---|---|---|---|---|
| H1 | Create the `vergil-services` repository | .github | deployment | - | - |
| 1 | Spike: runner runtime, VM network, name resolution, Postgres on the host mount | vergil-services | code | - | H1 |
| 2 | The `services` VM and the CLI's VM lifecycle | vergil-services | code | - | 1 |
| 3 | The Forgejo and Postgres stack, first bootstrap and instance secrets | vergil-services | code | - | 2 |
| 4 | Accounts, organization, release team, branch protection and the agent token | vergil-services | code | - | 3 |
| 5 | The runner, its isolated job runtime and fixed registration | vergil-services | code | - | 3 |
| 6 | Snapshot and restore | vergil-services | code | - | 3 |
| 7 | `vrg-vm`: forge hosts lines and the identity's forge token | vergil-tooling | code | - | 1 |
| 8 | `vergil-vm`: the shared VM network and the `fj` client | vergil-vm | code | - | 1 |
| D1 | Deploy the services host on the MacBook Pro | vergil-services | deployment | - | 4, 5 |
| D2 | Deploy the agent VMs' forge access | vergil-tooling | deployment | - | 7, 8, D1 |
| V1 | Validate the forge, the merge model and the network boundary | vergil-services | validation | - | D2 |
| V2 | Validate the runner and its job isolation | vergil-services | validation | - | V1 |
| V3 | Validate rebuild, snapshot and restore | vergil-services | validation | - | 6, V1 |
| 9 | Pin Forgejo v18 | vergil-services | code | - | V3 |
| U1 | Upgrade the forge to v18 | vergil-services | deployment | - | 9 |
| R1 | The architecture roadmap and its planning issues | .github | code | - | V1, V2, V3 |
| doc-review | Documentation review: local-forgejo-macbook | vergil-tooling | doc review | - | 7, 8, V3, R1 |
| retrospective | Retrospective: local-forgejo-macbook | .github | retrospective | - | doc-review, U1 |

H1 is filed in `.github` because its repository does not exist when it is filed.

**Groups.** None. Every code task is useful on its own merge: the `vergil-services` tasks
build on each other in order and are never released, and tasks 7 and 8 are independent of
each other, each safe to release alone (task 7 with no forge settings changes nothing; task
8's network attach is unused until a forge exists).

**No release of `vergil-services`.** H1 sets `release-model = "none"` and `[publish].release
= false`: the human runs the CLI from the main clone at `develop`. Releasing it is a roadmap
question.

**Security advisories.** Eleven advisories track the planning issue. `file-tasks` retargets
each from the planning issue to the tasks that implement its requirement:

| Advisory | Tasks |
|---|---|
| GHSA-xjpj-wqx8-m4m9 | 5, V2 |
| GHSA-4r26-hv2h-r2hh | 2, 3, V1 |
| GHSA-qgj6-qwmg-cx8r | 4, V1 |
| GHSA-grmp-35fx-rv8m | 2, 3, V1 |
| GHSA-r579-qprc-4r42 | 4, 7 |
| GHSA-c9hj-mpgp-4g9c | 4, V1, V2 |
| GHSA-9369-gg8g-c4cj | 4, V1 |
| GHSA-37q2-3vh7-p555 | 4 |
| GHSA-jq67-2hcm-mqwq | 7 |
| GHSA-xm89-pg4g-vhp7 | 2 |
| GHSA-c9cp-wg36-7vq3 | 4 |

All eleven are `.github` advisories of the vergil-project org, and every task is in that org,
so no retarget spans orgs.

**No fixture runs.** The epic changes no language support, container image, shared CI
workflow or release tooling.

**No `dev-` image validation.** No step runs against freshly published images.

**Slip rule (§5.6).** Tasks 9 and U1 wait for Forgejo v18. If v18 has not shipped by
2027-01-21, or ships with a change that blocks the upgrade, the human closes 9 and U1 as not
planned, and the run files an intake item for the upgrade with `intake-capture`, naming
v17's latest point release as the running version. The retrospective is then blocked by
nothing but doc-review.

## Reset points

1. **H1, at the start: the human creates the repository.** The human runs
   `vrg-github-repo-init vergil-project/vergil-services` (H1's human-run steps). Nothing else
   can start until it exists.
2. **D1: the human brings the services host up.** Once tasks 4 and 5 have merged, the human
   pulls `develop` in the `vergil-services` main clone on the Mac and runs D1's human-run
   steps (the Mac's `/etc/hosts` line, `up`, `bootstrap`, `up`, `setup-accounts`).
3. **D2: the releases and the agent VM update.** Once tasks 7 and 8 have merged and D1 is
   closed, the human cuts both releases and updates the VMs:

   ```bash
   cd ~/dev/projects/vergil-project/vergil-tooling && vrg-release
   cd ~/dev/projects/vergil-project/vergil-vm && vrg-release
   ```

   then adds the two forge settings to the `user` identity's stanza and recreates the
   `user` agent VMs (D2's human-run steps).
4. **V1, V2, V3: the human's checks on the Mac.** Each needs the human to act on the Mac (create
   the playground repository with its `ci.yml` and protect it, probe from the physical network,
   run `rebuild`, `down` and `restore`) and
   paste the attestation each task's preconditions name.
5. **U1, mid-January 2027: the v18 upgrade.** Once v18 ships (due 2027-01-14) and task 9 has
   merged, the human runs U1's steps; or, after 2027-01-21, applies the slip rule above.
6. **R1: the roadmap brainstorm.** The brainstorm needs the human throughout.

---

### Task H1: Create the `vergil-services` repository (deployment)

- **Intro:** The epic's setup code lives in a new repository (§5.4). Creating repositories is a
  human right (§5.3), so the human creates it with the fleet's standard bootstrap.
- **Preconditions:** none.
- **Human-run steps:**
  1. `vrg-github-repo-init vergil-project/vergil-services`, answering: repository type
     `infrastructure`, no primary language, `release-model = "none"`, `[publish].release =
     false`, `[publish].docs = false`.
  2. Comment on this task that the repository is created.
- **Procedure:** `vrg-gh repo view vergil-project/vergil-services --json defaultBranchRef`,
  and read `vergil.toml` on `develop` with `vrg-gh api
  repos/vergil-project/vergil-services/contents/vergil.toml?ref=develop`.
- **Acceptance:** the repository exists, its default branch is `develop`, and its
  `vergil.toml` has `release-model = "none"`.

### Task 1: Spike: runner runtime, VM network, name resolution, Postgres on the host mount

The spike answers the questions §7 leaves to the builder, by trying each on the MacBook
Pro's Lima, and records the answers as the design every later task builds on. Its deliverable
is a decision record, not running code. **Any question with no answer that meets the spec's
rules stops the task for the human** (a ruling through `vrg-ruling`); it is never worked
around (§7, §8).

**Files:**

- Create: `docs/decisions/0001-bootstrap-spike.md`

**Interfaces:**

- Produces, as named decisions in the record, which tasks 2, 3, 5, 7 and 8 consume:
  - `SERVICE_RUNTIME`: confirms rootful containerd (a system service) for Forgejo and
    Postgres, as the global constraints set it: Forgejo publishes port 80 on the shared-network
    address, and the exact provisioning lines the `services` VM template uses to enable the
    system containerd. If rootful cannot meet a spec rule, the spike stops for the human.
  - `NETWORK_MODE`: the Lima network mode the `services` VM and the agent VMs share, and the
    exact `networks:` stanza for each template. It must give a path to another Mac, must not
    be `bridged`, and must give the `services` VM an address that is stable across a VM
    rebuild and a Mac reboot. It states whether a root-installed helper is needed on the
    Mac (then a human-run step in D1 and D2).
  - `RESOLUTION`: how `forge.home.arpa` resolves before a DNS service exists: an
    `/etc/hosts` line on the Mac and in each agent VM, giving the stable address. (If the
    spike finds the address cannot be stable, it stops for the human.)
  - `RUNNER_RUNTIME`: the container runtime the runner's jobs use, separate from the one
    running Forgejo and Postgres, and how each §5.1 isolation rule is met (no control socket
    in a job, no privileged job, no host or service mounts, the forge reached only by name).
  - `PG_ON_MOUNT`: the Postgres data directory's ownership and permissions on the host mount,
    under `SERVICE_RUNTIME`, and the evidence that `fsync` is honoured (a `pg_test_fsync` run
    and a forced VM stop with a clean restart).
  - The address `RESOLUTION` maps, written in the record, so D1 can add the Mac's
    `/etc/hosts` line before the first `up`.

- [ ] **Step 1: Try each question on a scratch Lima VM.** Describe each trial in the record:
  the commands run, what was observed, and the decision. The scratch VM is deleted after.
- [ ] **Step 2: Write `docs/decisions/0001-bootstrap-spike.md`** with one section per decision
  above, each ending with the exact configuration later tasks copy (the `networks:` stanza,
  the hosts line format and the stable address, the system containerd's provisioning, the
  runner runtime's setup commands, the Postgres mount options).
- [ ] **Step 3: Validate.** Run `vrg-container-run -- vrg-validate`. Expected: pass.
- [ ] **Step 4: Commit** with `vrg-commit --type docs`.

### Task 2: The `services` VM and the CLI's VM lifecycle

**Files:**

- Create: `lima/services.yaml`, `bin/services`, `lib/config.sh`, `lib/vm.sh`, `lib/hosts.sh`,
  `scripts/bin/validate-custom`, `README.md`
- Test: `tests/check-config.sh`, `tests/check-template.sh`, `tests/check-hosts.sh`,
  `tests/check-validator-list.sh`

**Interfaces:**

- Consumes: task 1's `NETWORK_MODE`, `RESOLUTION` and `SERVICE_RUNTIME`.
- Produces:
  - `bin/services <command>`, dispatching to `cmd_<command>` functions in `lib/`; commands
    this task adds: `up`, `down`, `status`, `rebuild`. Unknown commands exit 2 with usage.
  - `config_load` (in `lib/config.sh`): reads `~/.config/vergil-services/config.env`, sets
    `SERVICES_HOST_DIR` (default `$HOME/dev/services`), `SERVICES_VM` (default `services`),
    `FORGE_ORG` (default `home`); reads the projects directory from the top-level
    `projects_dir` of `~/.config/vergil/identities.toml` and exits 1 if it is unset. Exits 1
    on a host directory that is inside, equal to or an ancestor of that projects directory,
    contains `~/.config`, is a symlink, or is not mode `0700`.
  - `hosts_write <address>` (in `lib/hosts.sh`): writes
    `~/.config/vergil/services-hosts`, mode `0644`, one line `<address> forge.home.arpa`;
    `hosts_check <address>`: exits 1 naming both addresses if the Mac's `/etc/hosts` maps
    `forge.home.arpa` elsewhere or not at all.
  - `lima/services.yaml`: Ubuntu 24.04 arm64, the system (rootful) containerd and `nerdctl`
    from `SERVICE_RUNTIME`, the `NETWORK_MODE` stanza, one mount, `SERVICES_HOST_DIR` at
    `/srv/services`, writable, and the `services-hosts` line in the VM's own `/etc/hosts`.
  - `scripts/bin/validate-custom`: runs every `tests/check-*.sh`, listed one per line,
    reporting all failures and exiting nonzero if any failed (as vergil-vm's does). Each
    later task adds its own checks to the list.

- [ ] **Step 1: Write the failing tests.**
  - `tests/check-config.sh`: `config_load` exits 1 with `inside the projects directory` for
    a host directory inside the identities.toml `projects_dir`, and exits 1 for one equal to
    it and for each of its ancestors (`~/dev`, `~`); exits 1 for a host directory containing
    `~/.config`; exits 1 when identities.toml has no `projects_dir`; exits 1 with `must be
    mode 0700` for a `0755` directory; exits 1 for a symlinked directory; succeeds for a
    `0700` directory outside.
  - `tests/check-template.sh`: the rendered template has exactly one `mounts:` entry, whose
    location is the configured host directory; no `networks:` entry has `mode: bridged`; no
    `portForwards:` entry; the containerd is the system one; the VM's `/etc/hosts` gets the
    `services-hosts` line.
  - `tests/check-hosts.sh`: `hosts_write 192.0.2.10` writes exactly
    `192.0.2.10 forge.home.arpa`; `hosts_check 192.0.2.10` against a fake `/etc/hosts` mapping
    `forge.home.arpa` to `192.0.2.11` exits 1 naming both addresses.
  - `tests/check-validator-list.sh`: the checks listed in `scripts/bin/validate-custom` and
    the `tests/check-*.sh` files are the same set.
  - `up` with an empty host directory (no `forgejo/` data) starts the VM only, starts no
    stack, and prints that `bootstrap` comes next (Review focus 6), in `tests/check-hosts.sh`
    with `limactl` and `nerdctl` stubbed.
- [ ] **Step 2: Run them to verify they fail.**
  `vrg-container-run -- vrg-validate --check custom`. Expected: the output names each of the
  new checks and each fails. If it says `no custom validator`, the validator is missing: fix
  that first.
- [ ] **Step 3: Implement** `config_load`, `hosts_write`, `hosts_check`, the template, the
  validator, and the four commands: `up` (`limactl start`, read the VM's address on the
  shared network, check it equals the address task 1 made stable, `hosts_write`,
  `hosts_check`; it starts services only once their data exists), `down` (`limactl stop`),
  `status` (VM state and address), `rebuild` (`down`, `limactl delete`, `up`; it never reads
  or writes the host directory). The README documents the commands, the first-run order
  (the Mac's `/etc/hosts` line, `up`, `bootstrap`, `up`) and the host directory rule.
- [ ] **Step 4: Run the checks.** `vrg-container-run -- vrg-validate`. Expected: pass.
- [ ] **Step 5: Commit** with `vrg-commit --type feat`.

### Task 3: The Forgejo and Postgres stack, first bootstrap and instance secrets

**Files:**

- Create: `services/forgejo/compose.yaml`, `services/forgejo/versions.env`,
  `services/forgejo/app.ini.tmpl`, `lib/forgejo.sh`
- Modify: `bin/services` (the `bootstrap` command; `up` and `down` start and stop the stack),
  `README.md`
- Test: `tests/check-forgejo-stack.sh`, `tests/check-bootstrap.sh`

**Interfaces:**

- Consumes: `config_load`, `cmd_up`, `cmd_down` (task 2); `PG_ON_MOUNT` (task 1).
- Produces:
  - `cmd_bootstrap`: needs the VM running and no stack running (as `up` leaves them on an
    empty host directory). On an empty `<host dir>/forgejo/` and `<host dir>/postgres/`,
    creates both with task 1's ownership, generates `secrets/{secret_key,internal_token,
    jwt_secret,runner_secret}` under `<host dir>/forgejo/` (mode `0600`; the first three from a
    one-shot `nerdctl run --rm "$FORGEJO_IMAGE" forgejo generate secret <kind>`, which needs
    no running Forgejo container, and 40 hex characters for the runner), and renders
    `app.ini` from the template into `<host dir>/forgejo/conf/app.ini`. On any existing file
    in either directory it exits 1 with `data already exists in <path>; bootstrap creates new
    data only`.
  - `up` starts the stack only when `<host dir>/forgejo/conf/app.ini` exists; otherwise it
    starts the VM alone and prints that `bootstrap` comes next.
  - Compose networks: `forge-internal` (internal: true) for Forgejo ↔ Postgres; Forgejo's
    HTTP port published as port 80 only on the VM's shared-network address, by the rootful
    containerd.
  - `forgejo_exec <args…>`: runs `forgejo <args>` as the `git` user inside the Forgejo
    container (used by tasks 4 and 5).
  - `app.ini` keys pinned: `[server] DOMAIN = forge.home.arpa`, `ROOT_URL =
    http://forge.home.arpa/`; `[service] DISABLE_REGISTRATION = true`; `[database] DB_TYPE =
    postgres`; `[security] INSTALL_LOCK = true`; `[actions] ENABLED = true`.

- [ ] **Step 1: Write the failing tests.**
  - `tests/check-forgejo-stack.sh`: `versions.env` pins `FORGEJO_IMAGE` to a `:17.` tag and
    no image to `latest`; Postgres is attached only to `forge-internal`; no service publishes
    a port on `0.0.0.0`; no service mounts a path outside `/srv/services`.
  - `tests/check-bootstrap.sh`: against a temporary host directory, `cmd_bootstrap` (with
    `nerdctl` stubbed) creates the four secret files mode `0600` and an `app.ini` with
    `DISABLE_REGISTRATION = true`, generating the secrets with a one-shot `nerdctl run --rm`
    and calling no `forgejo_exec`; a second run exits 1 with `data already exists`, and the
    secret files are byte-for-byte unchanged; `up` after `bootstrap` starts the stack
    (Review focus 6).
  - Add both checks to `scripts/bin/validate-custom`.
- [ ] **Step 2: Run them to verify they fail.** `vrg-container-run -- vrg-validate --check
  custom`. Expected: both checks are named and fail.
- [ ] **Step 3: Implement** the compose file, `versions.env`, the template and
  `cmd_bootstrap`; `up` starts the stack after the VM (`nerdctl compose up -d`) once the data
  exists, `down` stops it cleanly first. The README documents `bootstrap` and why it never overwrites data.
- [ ] **Step 4: Run the checks.** Expected: pass.
- [ ] **Step 5: Commit** with `vrg-commit --type feat`.

### Task 4: Accounts, organization, release team, branch protection and the agent token

**Files:**

- Create: `services/forgejo/setup-accounts.sh`, `lib/forge_api.sh`
- Modify: `bin/services` (commands `setup-accounts`, `protect-repo`, `rotate-agent-token`),
  `README.md`
- Test: `tests/check-setup-accounts.sh`, `tests/check-protect-repo.sh`

**Interfaces:**

- Consumes: `forgejo_exec` (task 3), `config_load` (task 2).
- Produces:
  - `cmd_setup_accounts`: idempotent. Creates `pmoore`, `forge-admin` (site admin) and
    `agent-user` with `forgejo admin user create` (human accounts with a generated password
    and `--must-change-password`, printed once to the terminal); creates the organization
    `FORGE_ORG` owned by `pmoore`, its team `release` (members: `pmoore`), and a team
    `agents` (members: `agent-user`) with write on all the organization's repositories and
    no repository creation; sets `agent-user`'s own repository limit to `0`
    (`max_repo_creation = 0`), so it can create no repository under its own account either,
    while the instance-wide limit stays open for `pmoore`; mints `agent-user`'s token with
    the narrowest scopes v17 offers that cover clone, push, pull requests, issues and merge
    (named in the README, with the reach limits of the global constraints) and writes it to
    `~/.config/vergil/forge/agent-user.token`, mode `0600`, in a `0700` directory, only if
    no token file exists.
  - The per-user repository limit is set with a server-side `forgejo admin` command if v17
    has one, otherwise through a one-run token minted for `forge-admin` under the same
    session rule below. If v17 offers neither, the task stops for the human.
  - `forge_api_session` / `forge_api_end`: mint a one-run token with `forgejo admin user
    generate-access-token` (for `pmoore`, or for `forge-admin` where a site-admin call
    needs it), with the shortest expiry v17 supports, and delete it by the deletion path
    step 1 confirms; `forge_api_session` installs a `trap` so the token is deleted on every
    exit, and refuses to mint if no confirmed deletion path is configured.
  - `cmd_protect_repo <repo> --require-check <context> [--require-check <context>…]`: on
    `FORGE_ORG/<repo>`, protects `develop` and `main`: changes only through a pull request,
    required status checks on with the named check contexts (at least one; none is a usage
    error), required approvals `0`; `main` pushable and mergeable only by the team
    `release`; the protection applied to admins. It then reads the protection back and exits
    1 if any field differs.
  - `cmd_rotate_agent_token`: deletes `agent-user`'s token on the forge, by the same confirmed
    deletion path, and writes a new one.
  - The README records how Forgejo v17 treats organization owners and site admins against
    branch protection, as the builder found it (§5.3). If either can update `main` while
    outside the `release` team, the task stops for the human.

- [ ] **Step 0: Confirm the token deletion path on v17.** Find how a one-run token is deleted
  without its user's password: a `forgejo admin` subcommand, a site-admin API call, or a
  documented operation through `forgejo_exec`. Record the path, and the shortest token expiry
  v17 supports (or that it has none), in the README. If no path exists, stop for the human
  before writing any code.
- [ ] **Step 1: Write the failing tests** (with `forgejo_exec` and `curl` stubbed to record
  calls).
  - `tests/check-setup-accounts.sh`: the recorded calls create exactly the three users, the
    organization and two teams; `agent-user` is never made site admin or organization owner;
    `agent-user`'s repository limit is set to `0` and the instance-wide limit is not; the
    token file is mode `0600`; a second run creates nothing and leaves the token file
    unchanged; a stubbed API failure midway still deletes the one-run token by the confirmed
    path, with no password in any call (Review focus 4); `forge_api_session` with no
    deletion path configured exits 1 and mints nothing; no call grants anything to the user
    name `pmoore` that is not organization ownership or `release` membership.
  - `tests/check-protect-repo.sh`: the protection payload for `main` names the team
    `release` and no user; `required_approvals` is `0` for both branches; the required
    check contexts are exactly the `--require-check` values and never empty; no
    `--require-check` is a usage error; a read-back that differs exits 1.
  - Add both checks to `scripts/bin/validate-custom`.
- [ ] **Step 2: Run them to verify they fail.** `vrg-container-run -- vrg-validate --check
  custom`. Expected: both checks are named and fail.
- [ ] **Step 3: Implement** the three commands and the API helpers.
- [ ] **Step 4: Run the checks.** Expected: pass.
- [ ] **Step 5: Commit** with `vrg-commit --type feat`.

### Task 5: The runner, its isolated job runtime and fixed registration

**Files:**

- Create: `services/forgejo/runner/compose.yaml`, `services/forgejo/runner/config.yaml`,
  `lib/runner.sh`
- Modify: `bin/services` (`up` starts the runner after Forgejo), `lima/services.yaml` (the
  job runtime's provisioning, from task 1), `README.md`
- Test: `tests/check-runner.sh`

**Interfaces:**

- Consumes: `RUNNER_RUNTIME` (task 1); `forgejo_exec` and `<host dir>/forgejo/secrets/runner_secret`
  (task 3).
- Produces:
  - `runner_register`, run by every `up` before the runner starts, makes both halves of the
    fixed registration from `runner_secret`:
    - the forge side: `forgejo forgejo-cli actions register --secret "$(cat runner_secret)"
      --name services-runner --labels <labels>`, which reuses the same runner on every run;
    - the runner side: the runner's registration file, written with `forgejo-runner
      create-runner-file --instance http://forge.home.arpa/ --secret "$(cat runner_secret)"
      --name services-runner` into the runner's state directory on the VM.

    The runner's file is derived, not data: it is rebuilt from the secret on every `up`, so
    the snapshot holds no runner state beyond the secret in `<host dir>/forgejo/secrets/`,
    and a restore or a move between Macs gets the same runner ID. If v17 or the runner lacks
    either command, the builder stops for the human before choosing the §5.6 fallback
    (removing the old registration on rebuild).
  - The runner's `config.yaml`: jobs on the separate job runtime; `container.privileged:
    false`; `container.docker_host: "-"` (no socket in jobs); `container.valid_volumes: []`;
    `container.network` a job network with no route to `forge-internal`;
    `container.options` carries `--add-host forge.home.arpa:<address>` from
    `services-hosts`, so jobs reach the forge as `http://forge.home.arpa/`. The runner
    container gets the same host entry.

- [ ] **Step 1: Write the failing test.** `tests/check-runner.sh`: `config.yaml` has
  `privileged: false`, an empty `valid_volumes`, and no socket path; the runner's compose
  service mounts nothing from `/srv/services`, and gets the secret only through
  `runner_register`; the job network is not `forge-internal`; `runner_register` makes both
  the forge-side registration and the runner's file from the secret file's content, with the
  fixed name `services-runner`, and `up` calls it every time; the runner container and
  `container.options` both map `forge.home.arpa` to the `services-hosts` address. Add it to
  `scripts/bin/validate-custom`.
- [ ] **Step 2: Run it to verify it fails.** `vrg-container-run -- vrg-validate --check
  custom`. Expected: the check is named and fails.
- [ ] **Step 3: Implement** the runner stack, the job runtime's provisioning and
  `runner_register`.
- [ ] **Step 4: Run the checks.** Expected: pass.
- [ ] **Step 5: Commit** with `vrg-commit --type feat`.

### Task 6: Snapshot and restore

**Files:**

- Create: `lib/snapshot.sh`, `docs/operating.md`
- Modify: `bin/services` (`backup`, `restore`), `README.md`
- Test: `tests/check-snapshot.sh`

**Interfaces:**

- Consumes: `cmd_down`, `cmd_up`, `config_load` (tasks 2, 3).
- Produces:
  - `cmd_backup`: stops Forgejo and the runner, runs `pg_dump --format=custom` in the
    Postgres container, copies `<host dir>/forgejo/` (secrets included), restarts, and writes
    `~/dev/services-snapshots/<UTC timestamp>/` (configurable as `SERVICES_SNAPSHOT_DIR`,
    mode `0700`, outside the host directory) holding `forgejo.tar`, `postgres.dump` and
    `manifest.txt` (Forgejo image tag, timestamp, sha256 of each file).
  - `cmd_restore <snapshot>`: exits 1 with `the services VM is running; run bin/services
    down first` unless the VM is stopped; verifies the manifest's hashes; exits 1 with
    `restore writes only into an empty host directory` if `<host dir>/forgejo/` or
    `<host dir>/postgres/` holds any file; otherwise unpacks, starts the VM (so its mount
    is the current host directory), runs Postgres alone on the restored directory, runs
    `pg_restore`, then starts everything with `up`.
  - `docs/operating.md`: the move between the Macs (§5.1): `backup` on one, copy the snapshot,
    `down` and `restore` into the other's empty host directory; and that erasing data is a
    manual step only.

- [ ] **Step 1: Write the failing test.** `tests/check-snapshot.sh`: with stubbed `nerdctl`,
  `cmd_backup` writes the three files and a manifest whose hashes match; `cmd_restore` with
  the VM running exits 1 naming `bin/services down` and changes nothing (Review focus 7);
  `cmd_restore` into a host directory holding one file exits 1 with the message and changes
  nothing; a manifest with a wrong hash exits 1; no function in `lib/` runs `rm -rf` on a
  path under the host directory. Add it to `scripts/bin/validate-custom`.
- [ ] **Step 2: Run it to verify it fails.** `vrg-container-run -- vrg-validate --check
  custom`. Expected: the check is named and fails.
- [ ] **Step 3: Implement** `backup`, `restore` and `docs/operating.md`.
- [ ] **Step 4: Run the checks.** Expected: pass.
- [ ] **Step 5: Commit** with `vrg-commit --type feat`.

### Task 7: `vrg-vm`: forge hosts lines and the identity's forge token

**Files:**

- Modify: `src/vergil_tooling/lib/identity.py`, `src/vergil_tooling/lib/vm_guest.py`,
  `src/vergil_tooling/bin/vrg_vm.py`, `docs/site/docs/guides/account-setup.md`,
  `docs/site/docs/guides/credential-management.md`
- Test: `tests/vergil_tooling/test_identity.py`, `tests/vergil_tooling/test_vm_guest.py`

**Interfaces:**

- Consumes: `~/.config/vergil/services-hosts` (task 2's format: `<address> <name>` lines).
- Produces:
  - `Identity.forge_token_path: str = ""` and `Identity.forge_username: str = ""`, read from
    the identity's stanza; setting one without the other is a load error.
  - `inject_forge_access(transport: Transport, identity: Identity, hosts_file: Path) -> None`
    in `vm_guest.py`:
    - if `hosts_file` exists, replaces the block between `# vergil-services begin` and
      `# vergil-services end` in the guest's `/etc/hosts` with its lines; every line must
      match `^\S+ [a-z0-9.-]+\.home\.arpa$`, else `SystemExit(1)` naming the line;
    - if the identity sets `forge_token_path`: the file must exist and be mode `0600`, else
      `SystemExit(1)`; writes it to `~/.config/vergil/forge-token` (mode `0600`) and sets
      `git config --global credential.http://forge.home.arpa/.helper` to a helper that
      prints `username=<forge_username>` and `password=<token file content>`;
    - if the identity sets no `forge_token_path`, writes no token and no helper.
  - `vrg_vm.py` calls `inject_forge_access` wherever it calls `_inject_shared_paths` on the
    Lima backend: create, start, rebuild, update and every session launch, so a rebuilt VM
    gets both again and a rotated token reaches running VMs at their next session. It is
    never called for a cloud target (the global constraints).

- [ ] **Step 1: Write the failing tests.**
  - `test_identity.py`: `test_forge_settings_read` (both set → both read);
    `test_forge_settings_must_pair` (one set → load error naming the other).
  - `test_vm_guest.py`: `test_hosts_block_replaced` (an existing block is replaced, other
    lines kept); `test_hosts_line_rejected` (`1.2.3.4 forge.example.com` → `SystemExit(1)`);
    `test_token_injected_only_when_configured` (no `forge_token_path` → no write to
    `forge-token`, no `git config` call: Review focus 5); `test_token_mode_enforced` (a
    `0644` file → `SystemExit(1)`); `test_helper_scoped_to_forge` (the `git config` key is
    exactly `credential.http://forge.home.arpa/.helper`).
  - `vrg_vm` tests: `test_session_launch_injects_forge_access` (a Lima session launch
    delivers the token and the hosts block again); `test_cloud_target_gets_no_forge_access`
    (a cloud create, start, update or session writes no token, no helper and no hosts block).
- [ ] **Step 2: Run them to verify they fail.**
  `vrg-container-run -- pytest tests/vergil_tooling/test_identity.py tests/vergil_tooling/test_vm_guest.py`.
- [ ] **Step 3: Implement** the settings, `inject_forge_access` and its calls; document the
  two settings in `account-setup.md` and the token's handling (§5.3) in
  `credential-management.md`.
- [ ] **Step 4: Run** `vrg-container-run -- vrg-validate`. Expected: pass.
- [ ] **Step 5: Commit** with `vrg-commit --type feat`.

### Task 8: `vergil-vm`: the shared VM network and the `fj` client

**Files:**

- Modify: `templates/agent.yaml.skel`
- Create: `templates/provision/45-forge-client.sh`
- Test: `tests/check-template-generation.sh`, `tests/check-provision-manifest.sh`

**Interfaces:**

- Consumes: task 1's `NETWORK_MODE` stanza for agent VMs.
- Produces: the Lima agent template carries that `networks:` stanza (Lima backend only; the
  cloud backend is unchanged); `45-forge-client.sh` installs a pinned `forgejo-cli` (`fj`)
  release binary, verified against its published checksum.

- [ ] **Step 1: Write the failing tests.** `check-template-generation.sh`: the generated Lima
  template has the stanza and no `mode: bridged`; the cloud-init output has no network
  change. `check-provision-manifest.sh`: `45-forge-client.sh` is listed, pins a version, and
  verifies a checksum.
- [ ] **Step 2: Run them to verify they fail.**
- [ ] **Step 3: Implement** the stanza and the script.
- [ ] **Step 4: Run** `vrg-container-run -- vrg-validate`. Expected: pass.
- [ ] **Step 5: Commit** with `vrg-commit --type feat`.

### Task D1: Deploy the services host on the MacBook Pro (deployment)

- **Intro:** Bring the services host up from the merged code of tasks 2 to 5: the VM, the forge
  stack, the accounts, the agent token and the runner.
- **Preconditions:** tasks 4 and 5 are closed (merged to `develop`).
- **Human-run steps:**
  1. `cd ~/dev/projects/vergil-project/vergil-services && vrg-git pull`.
  2. Any root-installed helper task 1's record names.
  3. Add the line `<address> forge.home.arpa` to the Mac's `/etc/hosts` (`sudo`), with the
     stable address task 1's record gives.
  4. `mkdir -m 0700 ~/dev/services`, then `bin/services up` (starts the VM only, and says
     `bootstrap` comes next), `bin/services bootstrap`, `bin/services up` (starts the stack),
     `bin/services setup-accounts`, `bin/services status`.
  5. Log in as `pmoore` and as `forge-admin` and change their passwords.
  6. Comment on this task: the `develop` commit deployed, and `bin/services status` output.
- **Procedure:** read the human's comment.
- **Acceptance:** the comment names a `develop` commit containing the merges of tasks 4 and 5,
  and the status output shows the VM running, Forgejo, Postgres and the runner up, and the
  hosts check passing.

### Task D2: Deploy the agent VMs' forge access (deployment)

- **Intro:** Make tasks 7 and 8 usable: both releases, the `user` identity's forge settings,
  and `user` agent VMs recreated on the new template.
- **Preconditions:** `vrg-release-record check vergil-project/vergil-tooling#<7>` and
  `vrg-release-record check vergil-project/vergil-vm#<8>` exit 0; D1 is closed.
- **Human-run steps:**
  1. In `~/.config/vergil/identities.toml`, in the `user` identity's stanza only, add
     `forge_token_path = "~/.config/vergil/forge/agent-user.token"` and
     `forge_username = "agent-user"`.
  2. Any root-installed helper task 1's record names for the agent VMs.
  3. Recreate each `user` agent VM so it gets the new template's network
     (`vrg-vm rebuild <workspace>`, or the command task 8's release notes name).
- **Procedure:** in a `user` VM session: `getent hosts forge.home.arpa`;
  `curl -fsS http://forge.home.arpa/api/v1/version`; `fj --version`; and
  `git credential fill <<< $'protocol=http\nhost=forge.home.arpa\n' | grep '^username='`
  (never print the password). In an audit VM session: `test ! -e
  ~/.config/vergil/forge-token`.
- **Acceptance:** every check exits 0; the version is a 17.x; the helper's username is
  `agent-user`; the audit VM has no forge token.

### Task V1: Validate the forge, the merge model and the network boundary (validation)

- **Intro:** Prove §3.2's forge goals and §5.1's boundary from where they matter: the agent VM
  for the agent's rights, the physical network for exposure.
- **Preconditions:**
  - D2 is closed.
  - Human-attested: the human has created the repository `<org>/playground` in the web UI as
    `pmoore`, with `develop` as default branch and a `main` branch; pushed to `develop`,
    before protecting it, `.forgejo/workflows/ci.yml` with one job, `ci`, that prints the
    runner's name; seen that job's run succeed on `services-runner`; run `bin/services
    protect-repo playground --require-check <the ci job's context, as the run shows it>`;
    and commented `Playground created and protected at <commit>` with the context used.
  - Human-attested: from the Mac, as `pmoore`, the human cloned `<org>/playground`, pushed a
    branch, opened a pull request into `develop` in the web UI and saw it merge on green
    checks with no approval, and read `GET /api/v1/repos/<org>/playground` with a `pmoore`
    token (deleted after). The human comments `Mac checks: done` with the pull request's URL.
  - Human-attested: from another device on the same physical network as the Mac, `curl -m 5
    http://forge.home.arpa/` (with the Mac's VM address in that device's hosts file) and a
    connection to the Mac's own addresses on Forgejo's port both fail; the human comments
    `Physical network probe: unreachable` with the commands run.
- **Procedure** (in a `user` agent VM):
  1. `git clone http://forge.home.arpa/<org>/playground.git`, branch, commit, push.
  2. Open a pull request into `develop` with `fj`, and merge it by auto-merge ("merge when
     checks succeed") through the API.
  3. Try to push to `main` and to merge a pull request into `main` as `agent-user`.
  4. Try to create a repository in `<org>` and under `agent-user` as `agent-user`.
  5. Try registration: `curl -s -o /dev/null -w '%{http_code}' http://forge.home.arpa/user/sign_up`.
  6. Try Postgres on the services VM's address (port 5432), its SSH (port 22), and the
     runner's ports, with `nc -z -w 3`; and `ls` for any mount of the host directory.
- **Acceptance:** 1 and 2 succeed, the pull request merges with no approval and only after
  its required `ci` check is green (the API shows the check on the merged commit); 3 and 4 are
  refused by the forge; 5 shows registration disabled; every probe in 6 fails and no host
  directory mount exists; both human attestations are present.

### Task V2: Validate the runner and its job isolation (validation)

- **Intro:** Prove the runner runs a workflow and that its jobs cannot reach the services
  (§5.1).
- **Preconditions:** V1 is closed.
- **Procedure** (in a `user` agent VM, on `<org>/playground`):
  1. Change `ci.yml` (V1's workflow) to make its job fail, through a pull request into
     `develop`, and confirm through the API that the red `ci` check keeps it from merging;
     close the pull request unmerged.
  2. On a throwaway branch, push `.forgejo/workflows/isolation.yml`, one job that first
     checks it **can** reach the forge by name (`curl -fsS
     http://forge.home.arpa/api/v1/version`), then tries: a
     connection to Postgres (by the container name `postgres` and by the services VM's
     address, port 5432); the paths `/var/run/docker.sock`, `/run/containerd`,
     `/run/user/*/containerd`; a `forgejo` binary; any mount of `/srv/services`; and
     privileged operations (`mount -t tmpfs none /mnt`). The job passes only if the forge
     check succeeds and every other attempt fails, and it prints each result.
  3. Read the run's log through the API; delete the throwaway branch.
- **Acceptance:** run 1 fails on `services-runner` and its pull request cannot merge; run 2
  succeeds and its log shows the forge reached by name and every other attempt failing.

### Task V3: Validate rebuild, snapshot and restore (validation)

- **Intro:** Prove §5.6: a rebuild keeps the data and the runner's identity, and a snapshot
  restores into an empty host directory and nowhere else.
- **Preconditions:**
  - V1 is closed, and task 6 is closed.
  - Human-attested, in order, each in one comment with the commands' output: `vrg-git pull`
    in the `vergil-services` clone at a commit containing task 6's merge; `bin/services
    rebuild`; `bin/services backup`; `bin/services restore <snapshot>` against the live host
    directory with the VM running (expected: refused, naming `bin/services down`);
    `bin/services down`; `bin/services restore <snapshot>` against the live host directory
    (expected: refused as not empty); moving the host directory aside by hand
    (`mv ~/dev/services ~/dev/services.before-restore && mkdir -m 0700 ~/dev/services`), then
    `bin/services restore <snapshot>` (expected: success).
- **Procedure** (in a `user` agent VM), before the human's steps and after each of
  `rebuild` and the successful `restore`: read `<org>/playground`'s latest `develop` commit,
  the merged pull request's number, and the runner list (`GET
  /api/v1/orgs/<org>/actions/runners` or the admin equivalent the README names); push a new
  branch.
- **Acceptance:** the commit, the pull request and the runner's ID are the same in all three
  readings; each push succeeds; the first refused restore names `bin/services down`, and the
  second says `restore writes only into an empty host directory`; the human's comments are
  present. The human removes
  `~/dev/services.before-restore` by hand afterwards.

### Task 9: Pin Forgejo v18

**Files:** Modify `services/forgejo/versions.env`; `README.md` (the version), and the
runner image if v18's release notes require it.

- [ ] **Step 1:** Read the v18.0 release notes; list every breaking change that touches the
  `app.ini` keys of task 3, the runner, the admin commands of tasks 4 and 5, or branch
  protection. If one blocks the upgrade, stop for the human (the slip rule).
- [ ] **Step 2:** Update `tests/check-forgejo-stack.sh` to expect a `:18.` tag; run it to
  see it fail; change `FORGEJO_IMAGE`; run `vrg-container-run -- vrg-validate`. Expected:
  pass.
- [ ] **Step 3: Commit** with `vrg-commit --type feat`.

### Task U1: Upgrade the forge to v18 (deployment)

- **Intro:** Upgrade the live instance, snapshot first, rehearsing the move between the Macs
  (§5.6).
- **Preconditions:** task 9 is closed; the date is no later than 2027-01-28.
- **Human-run steps:** `vrg-git pull`; `bin/services backup`; `bin/services down`;
  `bin/services up`; comment the snapshot's path and `bin/services status` output.
- **Procedure:** in a `user` agent VM, `curl -fsS http://forge.home.arpa/api/v1/version`;
  repeat V3's readings and push.
- **Acceptance:** the version is 18.x; the readings match V3's; the push succeeds.

### Task R1: The architecture roadmap and its planning issues

Filed in `.github`. Run as a brainstorm with the human (`superpowers:brainstorming`), with
the inputs §5.7 lists and the decision record and validation results of this epic. Its PR
adds `epics/1996-local-forgejo-macbook/roadmap.md`, covering every bullet of §5.7's "It
covers". Before the PR, the run files each planning issue the roadmap calls for with
`vrg-issue-create --epic planning --repo vergil-project/.github`, lists them in the roadmap,
and closes vergil-project/.github#1967 with a comment pointing to the roadmap. It files
planning issues only: no development epic and no code (§8, the roadmap's drift risk).

### Task doc-review: Documentation review: local-forgejo-macbook

Filed in vergil-tooling, where the site docs live (task 7's guides). Sweep vergil-tooling's
site docs (`account-setup.md`, `credential-management.md`, `identity-architecture.md`, the
`vrg-vm` reference), vergil-vm's docs (the network and `fj`), vergil-services's `README.md`
and `docs/`, and the docs repo, for anything the epic changed: the forge settings, the
shared VM network, the forge's existence and its boundary. Spawn a same-repo doc task in each
repo that needs work.

### Task retrospective: Retrospective: local-forgejo-macbook

Filed in `.github` with `--kind retrospective`, run with `epic-retrospective` once every other
task is closed.
