# Local Forgejo on a portable services host: implementation plan

- **Epic:** vergil-project/.github#1996
- **Planning issue:** vergil-project/.github#1995 (review history is in its comments)
- **Rebase task:** vergil-project/.github#2048 (review history is in its comments)
- **Status:** approved

> **For agentic workers:** each task below is filed as its own issue in the repo its PR
> lands in, and run with `issue-implement` (operational tasks with `issue-deploy` or
> `issue-validate`), driven by `epic-implement`. Steps use checkbox (`- [ ]`) syntax for
> tracking.

**Goal:** A `services` Lima VM on the MacBook Pro, defined in a new
`vergil-project/vergil-services` repository, running Forgejo v17, Postgres and one runner,
reached as `forge.home.arpa` from the Mac and the agent VMs only; the production merge model
proven on a playground repository; one-command rebuild that keeps the data disk; automated,
verified snapshots of the data disk with a tested restore; the v17 → v18 upgrade (or its
slip); and the architecture roadmap with its planning issues.

**Architecture:** `vergil-services` holds a Lima VM definition, one directory per service
(`services/forgejo/` first) and a Bash lifecycle CLI, `bin/services`. All durable state, the
instance secrets included, lives on a dedicated Lima data disk (default `services-data`), a
sparse raw image attached to the `services` VM and formatted ext4 inside it, mounted at
`/srv/services`; the VM's own disk holds nothing that must survive, and the VM mounts
nothing of the Mac. Snapshots of the data disk, taken with the VM stopped, live on the Mac in
`~/dev/services-snapshots/`, verified by checksum, pruned by retention and restore-tested by a
scheduled launchd job. Forgejo and Postgres run as `nerdctl compose` containers; the
runner's jobs run on a second, separate container runtime in the same VM. A host file,
`~/.config/vergil/services-hosts`, written by `bin/services up`, maps service names to the
VM's stable address; for an identity with a forge account only, `vrg-vm` attaches the VM to
the shared VM network, copies those lines into its `/etc/hosts`, and injects the identity's
own forge token with a git credential helper scoped to the forge. The `vergil-vm` agent
template installs `fj`.

**Tech stack:** Bash, Lima, `nerdctl` and `nerdctl compose`, Forgejo v17 and Forgejo runner,
Postgres (vergil-services); Python 3 with pytest (vergil-tooling); Lima templates and shell
provisioning (vergil-vm); MkDocs (vergil-tooling site docs).

**Spec:** [`spec.md`](spec.md), in this directory. Read it with this plan; section numbers
below (§5.1, §5.3, …) are the spec's.

## Global constraints

- Forgejo `v17` on the stable track; the only pinned versions live in
  `services/forgejo/versions.env` (`FORGEJO_IMAGE`, `RUNNER_IMAGE`, `POSTGRES_IMAGE`), each a
  full version tag with its content digest (`<image>:<tag>@sha256:<digest>`), never
  `latest` and never a tag alone.
- One lifecycle at a time: every `bin/services` command that starts, stops or changes the
  VM, the data disk or the forge's accounts, rights and tokens (`up`, `down`, `rebuild`,
  `bootstrap`, `exclude-disk`, `backup`, `verify`, `restore`, `restore-test`, `upgrade`,
  `setup-accounts`, `protect-repo`, `rotate-agent-token`, `revoke-agent-token`) takes one
  host-wide lock (`lifecycle_lock`, task 2) for its whole run, and refuses at once, naming
  the holder, if it is held. The scheduled job skips and logs instead of refusing. The lock
  is taken once, by `bin/services`'s dispatcher, for the command the human or the schedule
  ran; the `cmd_*` functions and helpers never take it, so a command built from others
  (`rebuild` from `down`, `vm_recreate` and `up`, `restore` with `verify` and
  `vm_recreate`, `backup` with `verify`, `upgrade` from `backup` and `up`) runs under the
  one lock.
- The services host runs only on the MacBook Pro in this epic. Moving it between the Macs,
  with a fence against running on two Macs at once and a way back from a failed move, is a
  follow-on item gated on HenoclesOne's arrival (vergil-project/.github#2060; spec §5.1). No
  command here moves the data disk to another Mac.
- Service names live under `home.arpa`. Forgejo is `forge.home.arpa`; clients never use an IP
  address, a VM name or a forwarded host port for a service, with one exception: the Mac.
  The Mac's `/etc/hosts` maps `forge.home.arpa` to `127.0.0.1`, and the `services` template's
  one `portForwards` entry carries the Mac's loopback port `FORGE_PORT` to Forgejo's port
  `FORGE_PORT` in the VM, so the human's sessions never cross the shared VM network. The
  Mac reaches the forge only through that forward, never at the services VM's shared-network
  address; the `NETWORK_MODE` check is a loopback `curl` (ruling 1). The forward's `guestIP`
  is `127.0.0.1`, so Forgejo is also published on the VM's own `127.0.0.1` (task 3). The
  agent VMs, the `services` VM, the runner and its jobs map the name to the stable
  shared-network address.
- Only the services VM ever holds the Mac's `127.0.0.1:<FORGE_PORT>`. Every Lima agent VM,
  of every identity, gets the ignore-all `portForwards` rule that `RESOLUTION` records (every
  guest port, `ignore: true`), placed after the repository's explicit `port_forwards` entries,
  because Lima matches `portForwards` rules first-match-wins. The ignore-all rule therefore
  catches only automatic forwards, so an agent VM forwards only what its repository lists, and
  never the forge port: `vrg-vm` refuses a repository's `port_forwards` entry on `FORGE_PORT`
  (task 7). The rule is set when a VM is created, so once task 7 is released every
  Lima VM on the Mac, of every identity, is rebuilt (D2) before it is used again, and a
  later change to `FORGE_PORT` needs the same rebuild of every Lima VM; nothing checks a
  VM's stored rule at run time. `up` and `status` confirm that the listener on the Mac's
  `127.0.0.1:<FORGE_PORT>` is the services VM's own Lima host agent, and exit 1 otherwise
  (task 2).
- The forge has one origin, `http://forge.home.arpa:<FORGE_PORT>/` (spec §5.1). `FORGE_PORT`
  is a configuration value in `config.env`, default `3300`, an unprivileged port that no
  repository's `port_forwards` in the fleet uses (task 1 confirms it): Forgejo
  listens and is published on it, `ROOT_URL` names it, the Mac's loopback forward, the
  firewall's accepts, the runner, the agent's credential helper and `fj` all use it, and no
  path uses port 80, so nothing needs a privileged port or root on the Mac. `up` writes the
  origin, one line, to `~/.config/vergil/services-forge-origin` (mode `0644`), which
  `vrg-vm` reads (task 7).
- Nothing on the forge is visible without signing in (spec §5.1): `app.ini` sets
  `[service] REQUIRE_SIGNIN_VIEW = true` and `[repository] FORCE_PRIVATE = true`, and the
  organization is created private. An unauthenticated request reads no user, organization
  or repository content.
- A job runs with the access Forgejo gives its token (spec §5.3). v17 cannot lower the
  Actions job token's permissions, so that limit is accepted (ruling 3; task 1's
  `FORGE_CAPABILITIES`): on `push` runs it can write to its own repository, and on
  `pull_request` runs it can only read. The release gate holds against the job token as it
  does against every account outside `release`. V2 and every upgrade re-check that a job
  cannot push to `main`, merge into it or create a tag, and stop if any of them succeeds.
- Data disk: a Lima disk sized by `SERVICES_DATA_DISK_SIZE` (default `256GiB`) in
  `~/.config/vergil-services/config.env`. Which disk is live is state the CLI owns, never
  the human's configuration: `~/.config/vergil-services/active-disk` (mode `0600`, one line,
  the disk's name) is written only by the first `bootstrap`, from `SERVICES_DATA_DISK` in
  `config.env` (default `services-data`, read for nothing else), and by `restore`, and every
  other command reads the live disk's name from it. `up` and `status` compare the disk
  attached to the `services` instance (from `limactl list --json`) with it, and exit 1 on a
  mismatch, naming `bin/services rebuild`.
  It is a sparse raw image, attached to the `services` VM only, through the template's
  `additionalDisks` with Lima's formatting off, and mounted in the VM at `/srv/services`
  (ext4). Its device is the by-path name, its fstab line mounts it with `nofail`, and
  `/srv/services` is `chattr +i` while empty (the record's `DATA_DISK` section gives the
  exact values). It holds `forgejo/` (data, `conf/app.ini`, `secrets/`) and `postgres/`. The VM's
  own disk holds nothing that must survive.
- The snapshot directory (`SERVICES_SNAPSHOT_DIR`, default `~/dev/services-snapshots/`, mode
  `0700`), which holds the same secrets, and the data disk's directory on the Mac (as
  `limactl disk list --json` reports it) pass one containment check: each is never inside,
  equal to or an ancestor of the top-level `projects_dir` in
  `~/.config/vergil/identities.toml` (the one source for that value; `~/dev/projects/` by
  default), `~/.claude/projects`, `~/.claude/skills` or `~/.config`. Those are the Mac paths
  vergil-tooling's `lib/lima.py` mounts into every agent VM, plus `~/.config`; the check
  keeps that list as a fixed list, with a comment naming `lib/lima.py` as its source.
- The `services` VM mounts nothing of the Mac: its template has an empty `mounts:` list.
- Time Machine excludes the data disk's directory (`tmutil addexclusion`, the sticky form,
  no `-p`, no root), set when the disk is created. `up`, `backup` and `status` check it with
  `tmutil isexcluded`; `up` refuses to start the VM while it is not excluded, naming
  `bin/services exclude-disk`. The snapshot directory is never excluded; `status` warns if
  it is.
- Container runtimes in the `services` VM: Forgejo and Postgres run on **rootful**
  containerd, a system service, so file ownership on the data disk is not shifted by a user
  namespace; the VM is the boundary around this
  trusted software. The runner's jobs run on the second, separate runtime, rootless Podman under
  uid 2000 (`RUNNER_RUNTIME`), because jobs run code the agent can write. From a job, only Forgejo's
  published HTTP port is reachable: no service container subnet and no other port of the VM.
- Data-disk ownership: every path the containers read or write on the data disk
  (`postgres/`, Forgejo's data under `forgejo/`, `forgejo/conf/app.ini` and each file in
  `forgejo/secrets/`) has the owner, group and mode in the record's `DATA_DISK` owner and mode table,
  set inside the VM. `bootstrap` applies it; a restore carries it in the image, and the
  restore test checks it. Nothing else sets ownership.
- The `services` VM's packet filter enforces the network rules: one nftables ruleset, from
  task 1's `FIREWALL` and `RUNNER_RUNTIME` decisions, loaded at boot by the VM template through `nftables.service`, in place of Ubuntu's default
  `flush ruleset` file. Service containers' own outbound connections under it are untested:
  task 2's check and V1 settle them, and a service that needs outbound access is a new
  decision, not a loosened rule. A rule
  holds only once the ruleset enforces it; what a container publishes, and how a container
  network is declared, are not the boundary.
- The shared VM network is Lima's `user-v2` for the `services` VM and the agent VMs, with no
  root-installed helper and no bridged mode (the record's `NETWORK_MODE`). The `services`
  template pins the VM's MAC address, and `SERVICES_ADDRESS` defaults to `192.168.104.1`.
  Task 2 shows that `user-v2` accepts the pinned MAC; D1's first start shows it again.
- Name resolution reaches every forge client: the Mac, the agent VMs, the `services` VM
  itself, the runner and its job containers all resolve `forge.home.arpa` to the same stable
  address.
- Cloud VMs are out of scope for this epic: they receive no forge token, credential helper or
  hosts lines, and cannot reach the forge. Only the Lima backend changes.
- On the shared VM network, only Forgejo's HTTP port is reachable: inbound on the shared
  interface, the ruleset accepts TCP `FORGE_PORT` and only the traffic Lima's own management
  path needs (keyed by its source, so `limactl shell` keeps working), and it forwards nothing
  from the shared interface into a container subnet except connections DNATed to Forgejo's
  published port: forwarded traffic into a container subnet is dropped unless its conntrack
  status is `dnat` and its original destination is TCP `FORGE_PORT` on the VM's
  shared-network address. The job
  runtime's traffic is matched by its owner (`meta skuid`) in the `output` chain, not by
  interface in `forward`, and it gets the same single exception and no other. A routed
  connection to a container's own address is always dropped. Postgres sits on a container network internal to the
  VM, and the runner's jobs run on the job runtime described above. No Lima bridged mode. Forgejo's open registration is off
  (`DISABLE_REGISTRATION = true`).
- Accounts: `pmoore` (human, ordinary user, organization owner), `forge-admin` (human, site
  admin, web UI only; setup never uses its token), `agent-user` (agent). The organization's name is a configuration value,
  `FORGE_ORG`, default `home`. The release role is the organization's team `release`, today
  with only `pmoore` as member. Every name is a configuration value; these are the defaults.
- `agent-user` never creates repositories and never updates `main`; no configuration or code
  names `pmoore` as the holder of the release right (§3.4).
- No long-lived admin token: setup uses `forgejo admin` inside the Forgejo container. Where
  the API is needed, each setup run makes a throwaway site administrator with
  `forgejo admin user create --admin`, mints its token, and deletes the account with
  `forgejo admin user delete` on every exit, which also removes the token (ruling 2; task 1's
  `FORGE_CAPABILITIES` records the commands). Setup never uses `forge-admin`'s token. v17 gives
  tokens no expiry, so rotation (`rotate-agent-token`) is the control (ruling 5).
- `agent-user` creates no repository anywhere: not in the organization and not under its own
  account. Personal repositories stay open to `pmoore`.
- The agent token's reach: it carries the narrowest scopes v17 offers for the agent's work,
  and the repositories it reaches are set by `agent-user`'s team memberships (the `agents`
  team of each organization it works in; for this epic, `FORGE_ORG` alone) and by its having
  no repositories of its own. Where v17 cannot narrow a token further (per organization or per
  operation), the README records the limit as an accepted constraint; it is not worked around.
- `agent-user`'s token lives on the Mac at `~/.config/vergil/forge/agent-user.token`, mode
  `0600`, and reaches only VMs of the identity whose `identities.toml` stanza names it.
- No tool erases the data disk. No command runs `limactl disk delete` on a data disk, and
  the template sets `format: false` on the disk. `bootstrap` formats the disk only when
  `blkid` finds no file system on it, and refuses otherwise. `restore` writes only into a
  new disk whose name does not yet exist, and leaves the earlier disk as it is. `rebuild`
  never changes a disk's contents. Commands delete
  exactly three things on the data disk, and nothing else: retention's `prune` of snapshot directories
  `backup` itself made, and marked (task 6); `backup`'s discard of the new snapshot it just
  made, when the VM did not stay stopped, the copy's hash differs from the source
  image's, or the copy filled out past `SNAPSHOT_COPY`'s size bound (task 6); and the
  restore test's fenced delete of
  its own throwaway VM and disk (task 6b). On the forge, setup deletes only its own
  throwaway administrator, which removes its token, and the token commands delete only
  `agent-user`'s tokens; those are accounts and tokens, not data. Instance
  secrets (`SECRET_KEY`, `INTERNAL_TOKEN`, `JWT_SECRET`, the runner secret, the database
  password) are generated once, inside the VM, on first `bootstrap`, into
  `/srv/services/forgejo/secrets/` on the data disk, and never regenerated. No committed file
  carries a password, and Postgres authenticates every network connection with one. Its
  local socket, inside the Postgres container, keeps the image's `trust` method, an accepted
  constraint recorded in the README: only root on the `services` VM can reach that socket,
  and root there can already read the data directory and `db_password`.
- Every `bin/services` command runs on the Mac, by the human or by the host session the
  human runs within its limits (spec §6; Evolution, 2026-12-04): the agent VMs cannot reach the
  services VM's SSH by design (§5.1). Agents develop and test `vergil-services` with static
  checks in the container, and check the live forge only over its origin,
  `http://forge.home.arpa:<FORGE_PORT>/`.
- So the CLI is written for macOS and tested as if on it: every script starts
  `#!/usr/bin/env bash` and `bin/services` exits 1 under a Bash older than 5 (the Mac's
  Bash 5 is Homebrew's); it uses the macOS (BSD) forms of `stat` (`stat -f %Lp`), `shasum -a
  256`, `tar` and path canonicalisation, never the GNU-only forms. The checks run in the Linux
  container with stubs on `PATH` that accept only the BSD forms, so a GNU-only call fails a
  test rather than D1.
- No Vergil repository moves to the forge; no `vrg-*` tool learns about Forgejo except
  `vrg-vm`'s injection in task 7, and the hook guard changes only in task 7b.
- The forge work directory: forge checkouts live in `~/forge-work/` on the agent VM's own
  disk, outside `projects_dir`, with no `vergil.toml` in its ancestry. It only holds
  checkouts: no session is started there, no work is done there, and no step `cd`s into it
  except as one command's target. Today the hook guard
  decides whether raw `git` is refused from the session shell's working directory (the
  payload's `cwd`, read by `_scope_dir` in `vrg_hook_guard.py`), and Claude Code resets a
  `cd` that leaves the session's directories, so a session started in a Vergil repository
  can run no raw `git` at all. Task 7b makes the guard decide from the repository a `git`
  command plainly targets (spec §5.5); the guard is accident protection, not a security
  boundary. Every agent step that runs raw `git` against the forge (D2, V1, V2, V3, U1)
  then names its target in the same command, as `git -C ~/forge-work/<repo> …` or
  `cd ~/forge-work/<repo> && git …`, from whatever session the task run is in; `fj` is not a `git` command and needs no such form. A session for a
  `vergil-services` task otherwise works in that repository's clone, where raw `git` stays
  refused.
- Validation is `vrg-container-run -- vrg-validate` only. In `vergil-services`, which has no
  primary language, `vrg-validate` runs the repository's checks only through
  `scripts/bin/validate-custom`, so every `tests/check-*.sh` is listed there, and a parity
  check fails when the list and the test files differ.

## Review focus

1. **The forge's address changes after a VM rebuild or a Mac reboot.** Expected: the name
   still resolves to the forge everywhere, because the address is stable (the pinned MAC on `user-v2`, task 1's `NETWORK_MODE`)
   and `services up` fails loudly if the VM's address differs from `SERVICES_ADDRESS`, or if
   the Mac's `/etc/hosts` maps the name to anything but `127.0.0.1`. Task 2 step 1 pins both
   failures.
2. **`bootstrap` run a second time against existing data.** Expected: it refuses, naming the
   existing `secrets/` directory, and generates nothing. Task 3 step 1 pins it.
3. **A snapshot directory, or a data disk whose directory on the Mac lies, inside, equal to
   or above the projects directory, `~/.claude/projects`, `~/.claude/skills` or `~/.config`,
   including a `projects_dir` written with a leading `~`.** Expected: every command refuses
   before starting or stopping the VM. Task 2 step 1 pins it for the data disk's directory,
   task 6 step 1 for the snapshot directory.
4. **The setup's throwaway site administrator left behind after a failure.** Expected: it
   is deleted on every exit path with `forgejo admin user delete`, which needs no password
   and removes its token, and a failed deletion exits 1 naming the account; the commands
   that create one run under the lifecycle lock, so the scheduled backup cannot stop the VM
   under them; `setup-accounts` deletes any throwaway administrator left from an earlier run
   before it starts. Task 4 step 1 pins it with a forced failure.
5. **An identity with no `forge_token_path` (the audit identity).** Expected: `vrg-vm`
   attaches no shared network and injects no token, no credential helper and no hosts lines,
   prints one line saying the identity has no forge account, and the VM starts normally.
   Task 7 step 1 pins it.
6. **`up` with no data disk, or with a disk that holds no data yet.** Expected: with no disk,
   `up` exits 1 and says to run `bootstrap`; with a disk but no `forgejo/conf/app.ini`, `up`
   starts the VM only and says to run `bootstrap`. `bootstrap` then creates, excludes,
   formats and fills the disk, and the next `up` starts the stack. Task 2 step 1 and task 3
   step 1 pin it.
7. **`restore` while the VM is running, or into a disk name that already exists.** Expected:
   it refuses, naming `bin/services down` or the existing disk, and changes nothing. Task 6
   step 1 pins it.
8. **An agent VM routes to a container subnet through the services VM, or a job connects to
   a service container's address.** Expected: the ruleset drops both, while
   `forge.home.arpa:<FORGE_PORT>`, DNATed to Forgejo, still answers from both. Tasks 2 and 5 pin the
   rules and their one exception; V1 step 6 and V2 step 2 prove them live.
9. **`setup-accounts` with a token file the forge does not know, or with no token file while
   the forge holds one** (after a manual data reset or a restore). Expected: it refuses, naming
   `bin/services rotate-agent-token`. Task 4 step 1 pins it.
10. **`upgrade` starts a version other than the one pinned** (a stale image, a wrong tag).
    Expected: it exits 1 naming both versions and the snapshot it took first. Task 6 step 1
    pins it.
11. **The data disk is not excluded from Time Machine** (never set, or lost when the disk
    was copied or recreated). Expected: `up` refuses to start the VM, naming
    `bin/services exclude-disk`; `status` and `backup` report it. Task 2 step 1 pins it.
12. **`bootstrap` on a disk that already carries a file system.** Expected: it refuses
    before any `mkfs`, naming the disk, whether or not the file system holds data. Task 3
    step 1 pins it.
13. **Retention after a backup.** Expected: pruning runs only after the new snapshot
    verifies; it never deletes the newest restore-tested snapshot, a pre-upgrade snapshot
    before the next upgrade succeeds, or any directory `backup` did not make; a failed verify
    deletes nothing. Task 6 step 1 pins it.
14. **A snapshot whose checksum does not match.** Expected: `verify`, `restore` and
    `restore-test` each refuse it, naming the snapshot. Task 6 and task 6b pin it.
15. **The scheduled backup fires while `up`, `rebuild` or `upgrade` runs, or the VM is
    started during a backup's copy.** Expected: the scheduled run finds the lock held, skips
    and logs it; a manual command refuses naming the holder; a backup whose VM did not stay
    stopped throughout discards its snapshot. Task 2, task 6 and task 6b pin it.
16. **The restore test runs while the live VM is stopped.** Expected: the throwaway VM has
    no port forwarded to the Mac, so it never answers as `forge.home.arpa` there; the test
    refuses to start its stack if it finds any host port forward. Task 6b pins it.
17. **An unauthenticated request to the forge, or a job pushing to `main`.** Expected: the
    request reads no user, organization or repository content; a job's push to `main`,
    merge into it and tag creation are each refused. Tasks 3 and 4 pin the settings; V1 and
    V2 prove them live, and V2 and U1 re-run the job-token check (ruling 3).
18. **Raw `git` aimed at a Vergil-managed repository in a plain form** (`git -C <vergil
    repo>`, `cd <vergil repo> && git …`, or a plain `git` from a Vergil `cwd`). Expected:
    refused, as today; the same forms aimed at a forge checkout are allowed. Task 7b pins
    them. Unusual forms are accepted gaps (spec §5.5).
19. **Another process holds the Mac's `127.0.0.1:<FORGE_PORT>`** (an agent VM's listener
    forwarded by Lima, or anything else, while the services VM was stopped). Expected: no
    agent VM is ever forwarded on that port, and `up` and `status` exit 1 naming the
    process that holds it. Tasks 2 and 7 pin it.
20. **A Mac restart interrupts a command, the scheduled backup included.** Expected: the
    next command takes over the lock left from the earlier boot, logs it and names any
    half-written snapshot; it never takes over a lock from the current boot. Task 2 pins
    it.
21. **The VM runs on a disk other than the active one** (after a `restore`, or a disk
    attached by hand). Expected: `restore` records the new disk as active and rebuilds the
    instance onto it; `up` and `status` exit 1 on any mismatch between the attached disk
    and the active one, naming `bin/services rebuild`. Tasks 2 and 6 pin it; V3 proves it
    live.
22. **A backup's copy differs from the image it copied.** Expected: `backup` hashes the
    source image while the VM is stopped and the copy after, and discards the snapshot
    unless they match, so a snapshot is never recorded or kept on a hash of its own copy
    alone. Task 6 pins it.
23. **`agent-user` or a job creates, moves or deletes a tag.** Expected: refused; only the
    `release` team pushes tags. Task 4 pins the setting; V1 and V2 prove it live.

## Files

| Repo | File | Change | Task |
|---|---|---|---|
| vergil-services | `docs/decisions/0001-bootstrap-spike.md` | create: the spike's decisions | 1 |
| vergil-services | `lima/services.yaml` | create: the VM definition | 2 |
| vergil-services | `bin/services`, `lib/config.sh`, `lib/vm.sh`, `lib/hosts.sh`, `lib/disk.sh` | create: CLI, config, VM lifecycle, hosts file, data disk checks | 2 |
| vergil-services | `scripts/bin/validate-custom`, `tests/check-validator-list.sh` | create: the check list and its parity check; each later task adds its checks | 2–6b |
| vergil-services | `services/forgejo/compose.yaml`, `services/forgejo/versions.env`, `services/forgejo/app.ini.tmpl`, `lib/forgejo.sh` | create: the forge stack and its bootstrap | 3 |
| vergil-services | `services/forgejo/setup-accounts.sh`, `lib/forge_api.sh` | create: accounts, org, team, token, branch protection | 4 |
| vergil-services | `services/forgejo/runner/` (`config.yaml`, `forgejo-runner.service`), `lib/runner.sh` | create: the runner daemon (a systemd unit, not a container) and its job runtime | 5 |
| vergil-services | `lib/snapshot.sh`, `lib/upgrade.sh` | create: backup, verify, retention, restore and upgrade | 6 |
| vergil-services | `lib/restore_test.sh`, `lib/schedule.sh`, `launchd/services-backup.plist.tmpl` | create: the restore test and the backup schedule | 6b |
| vergil-services | `README.md`, `docs/operating.md` | per task: commands, operations, the slip rule | 2–6, 9 |
| vergil-services | `tests/check-*.sh`, `tests/lib/macos-stubs.sh` | per task; the BSD-only tool stubs | 2–6 |
| vergil-tooling | `src/vergil_tooling/lib/identity.py` | `forge_token_path`, `forge_username` | 7 |
| vergil-tooling | `src/vergil_tooling/lib/vm_guest.py` | `inject_forge_access` | 7 |
| vergil-tooling | `src/vergil_tooling/bin/vrg_vm.py` | call it wherever `_inject_shared_paths` is called on the Lima backend, session launch included | 7 |
| vergil-tooling | `tests/vergil_tooling/test_identity.py`, `tests/vergil_tooling/test_vm_guest.py`, `tests/vergil_tooling/test_vrg_vm.py` | per task | 7 |
| vergil-tooling | `docs/site/docs/guides/account-setup.md`, `docs/site/docs/guides/credential-management.md` | the two settings; the forge token | 7 |
| vergil-tooling | `src/vergil_tooling/bin/vrg_hook_guard.py`, `tests/vergil_tooling/test_vrg_hook_guard.py` | decide raw `git`'s scope from the command's plain target | 7b |
| vergil-tooling | `docs/site/docs/guides/security-boundaries.md`, `docs/site/docs/guides/git-workflow.md` | the guard's target-based rule | 7b |
| vergil-vm | `templates/agent.yaml.skel`, and the Lima-only `fj` install task 8 places | `fj` | 8 |
| vergil-tooling | `src/vergil_tooling/lib/lima.py`, `tests/vergil_tooling/test_lima.py` | the shared network for a forge identity only | 7 |
| vergil-vm | `templates/agent.yaml`, `opentofu/modules/*/vm/cloud-init.yaml` | regenerated and committed, as the generation checks require | 8 |
| vergil-vm | `tests/check-template-generation.sh`, `tests/check-cloud-init-generation.sh`, `tests/check-provision-manifest.sh` | per task | 8 |
| .github | `epics/1996-local-forgejo-macbook/roadmap.md` | create: the roadmap | R1 |

## Delivery

| ID | Task | Repo | Kind | Group | Blocked by |
|---|---|---|---|---|---|
| H1 | Create the `vergil-services` repository | .github | deployment | - | - |
| 1 | Spike: runtimes, VM network and firewall, name resolution, the data disk, forge capabilities | vergil-services | code | - | H1 |
| 2 | The `services` VM and the CLI's VM lifecycle | vergil-services | code | - | 1 |
| 3 | The Forgejo and Postgres stack, first bootstrap and instance secrets | vergil-services | code | - | 2 |
| 4 | Accounts, organization, release team, branch protection and the agent token | vergil-services | code | - | 3 |
| 5 | The runner, its isolated job runtime and fixed registration | vergil-services | code | - | 3 |
| 6 | Snapshot, verify, retention, restore and upgrade | vergil-services | code | - | 3 |
| 6b | The restore test and the backup schedule | vergil-services | code | - | 6 |
| 7 | `vrg-vm`: the shared network, forge hosts lines and the identity's forge token | vergil-tooling | code | - | 1 |
| 7b | The hook guard decides raw `git`'s scope from the command's target | vergil-tooling | code | - | - |
| 8 | `vergil-vm`: the `fj` client | vergil-vm | code | - | 1 |
| D1 | Deploy the services host on the MacBook Pro | vergil-services | deployment | - | 4, 5, 6b |
| D2 | Deploy the agent VMs' forge access | vergil-tooling | deployment | - | 7, 7b, 8, D1 |
| V1 | Validate the forge, the merge model and the network boundary | vergil-services | validation | - | D2 |
| V2 | Validate the runner and its job isolation | vergil-services | validation | - | V1 |
| V3 | Validate rebuild, the data disk, backups and restore | vergil-services | validation | - | 6b, V1 |
| 9 | Pin Forgejo v18 | vergil-services | code | - | V3 |
| U1 | Upgrade the forge to v18 | vergil-services | deployment | - | 9 |
| R1 | The architecture roadmap and its planning issues | .github | code | - | V1, V2, V3 |
| X1 | Guide: working with a host session outside the sandbox (vergil-project/vergil-tooling#5706) | vergil-tooling | code | - | V3, R1 |
| doc-review | Documentation review: local-forgejo-macbook | vergil-tooling | doc review | - | 7, 7b, 8, V3, R1, X1 |
| retrospective | Retrospective: local-forgejo-macbook | .github | retrospective | - | doc-review, U1 |

H1 is filed in `.github` because its repository does not exist when it is filed.

**Groups.** None. Every code task is useful on its own merge: the `vergil-services` tasks
build on each other in order and are never released, and tasks 7 and 8 are independent of
each other. Task 7 is safe to release alone: with no forge settings it changes nothing.
Task 7b is safe to release alone: it lets raw `git` through only for a target with no
`vergil.toml` above it, and every Vergil-managed repository stays refused as before.
Task 8 is safe to release alone: it installs `fj`, which holds no credential without a
forge account. The shared network is attached by task 7's `vrg-vm` only to a forge
identity's VMs. Task 1's `NETWORK_MODE` (`user-v2`) needs no root-installed helper, so no step
installs one on the Mac, and the account-setup guide names no such prerequisite.

**No release of `vergil-services`.** H1 sets `release-model = "none"` and `[publish].release
= false`: the human runs the CLI from the main clone at `develop`. Releasing it is a roadmap
question.

**Security advisories.** Twenty-seven advisories track the planning issue. `file-tasks` retargets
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
| GHSA-4qc5-r8fv-rp29 | 1, 2, V1 |
| GHSA-rf29-6fxw-2vcc | 1, 5, V2 |
| GHSA-397w-phmh-m6xx | 3, 6 |
| GHSA-wv72-8rv8-g8vx | 2, 3, 6 |
| GHSA-hq8r-r242-mgf4 | 4, 6 |
| GHSA-j5px-9xxr-7j24 | 1, 3, 6 |
| GHSA-jcc5-2qvj-q3j4 | 1, 7, 8, D2 |
| GHSA-vpc8-2x9p-gwx4 | 1, 2, 5, V1, V2 |
| GHSA-x7mw-4r28-8hq6 | 2, 6 |
| GHSA-jpc6-h44q-8wfc | 3 |
| GHSA-rh6f-wr96-3f5h | D2 |
| GHSA-vjcx-6p2h-m78g | 4 |
| GHSA-8hxq-wx52-hhxq | 6 |
| GHSA-xqp6-vghw-27pw | 1, 4 |
| GHSA-44qf-5g4v-5fq5 | V1 |
| GHSA-rxvg-f25j-mcm2 | 4 |

All twenty-seven are `.github` advisories of the vergil-project org, and every task is in that org,
so no retarget spans orgs.

**No fixture runs.** The epic changes no language support, container image, shared CI
workflow or release tooling.

**No `dev-` image validation.** No step runs against freshly published images.

**Slip rule (§5.6).** Tasks 9 and U1 wait for Forgejo v18. If v18 has not shipped by
2027-01-21, or ships with a change that blocks the upgrade, the human closes 9 and U1 as not
planned, and the run files an intake item for the upgrade with `intake-capture`, naming
v17's latest point release as the running version, and that from 2027-01-28 until the
upgrade the forge holds nothing but the playground repository (spec §5.6). The
retrospective is then blocked by nothing but doc-review.

## Reset points

1. **H1, at the start: the human creates the repository.** The human runs
   `vrg-github-repo-init vergil-project/vergil-services` (H1's human-run steps). Nothing else
   can start until it exists.
2. **D1: the human brings the services host up.** Once tasks 4 and 5 have merged, the human
   pulls `develop` in the `vergil-services` main clone on the Mac and runs D1's human-run
   steps (the Mac's `/etc/hosts` line, `bootstrap`, `up`, `setup-accounts`).
3. **D2: the releases and the agent VM update.** Once tasks 7, 7b and 8 have merged and D1 is
   closed, the human cuts both releases and updates the VMs:

   ```bash
   cd ~/dev/projects/vergil-project/vergil-tooling && vrg-release
   cd ~/dev/projects/vergil-project/vergil-vm && vrg-release
   ```

   then adds the two forge settings to the `user` identity's stanza and recreates the
   `user` agent VMs (D2's human-run steps).
4. **V1, V2, V3: the human's checks on the Mac.** Each needs the human to act on the Mac (create
   the playground repository with its `ci.yml` and protect it, probe from the physical network,
   run `rebuild`, `backup`, `verify`, `restore` and `restore-test`, and check the Time
   Machine exclusion, and take the planned restart that checks the services' address, ruling
   9, in V3) and paste the attestation each task's preconditions name.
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
  and read `vergil.toml` on `develop` from the main clone: `vrg-git -C
  ~/dev/projects/vergil-project/vergil-services fetch origin`, then `vrg-git -C
  ~/dev/projects/vergil-project/vergil-services show origin/develop:vergil.toml`.
- **Acceptance:** the repository exists, its default branch is `develop`, and its
  `vergil.toml` has `release-model = "none"`.

### Task 1: Spike: runtimes, VM network and firewall, name resolution, the data disk, forge capabilities

Task 1 is complete. Its decisions are in `docs/decisions/0001-bootstrap-spike.md` in vergil-project/vergil-services, and where this task's text below differs from that record or the rulings on vergil-project/vergil-services#1 (comment 7522918650), the record governs; the 2026-12-08 evolution entry lists the changes.

The spike answers the questions §7 leaves to the builder, by trying each on the MacBook
Pro's Lima, and records the answers as the design every later task builds on. Its deliverable
is a decision record, not running code. **Any question with no answer that meets the spec's
rules stops the task for the human** (a ruling through `vrg-ruling`); it is never worked
around (§7, §8).

**Files:**

- Create: `docs/decisions/0001-bootstrap-spike.md`

**Interfaces:**

- Produces, as named decisions in the record, which tasks 2 to 8 consume:
  - `SERVICE_RUNTIME`: confirms rootful containerd (a system service) for Forgejo and
    Postgres, as the global constraints set it: Forgejo publishes `FORGE_PORT` on the
    shared-network address, and the exact provisioning lines the `services` VM template uses to enable the
    system containerd. If rootful cannot meet a spec rule, the spike stops for the human.
  - `NETWORK_MODE`: the Lima network mode the `services` VM and the agent VMs share, and the
    exact `networks:` stanza for each template. It must give a path to another Mac, must not
    be `bridged`, must give the `services` VM an address that is stable across a VM
    rebuild and a Mac reboot, and must let the Mac itself reach the `services` VM at that
    address, shown in the trial by a `curl` from the Mac to a port published in the scratch
    VM (Forgejo's `FORGE_PORT` once it runs there). It states whether a root-installed helper
    is needed on the Mac (then a human-run step in D1 and D2, installed before the forge
    settings are added in D2). It records that stable address as the default of
    `SERVICES_ADDRESS`, and whether the address depends on the Mac (for the follow-on move,
    vergil-project/.github#2060).
  - `RESOLUTION`: how `forge.home.arpa` resolves before a DNS service exists: in each agent
    VM, an `/etc/hosts` line giving the stable address; on the Mac, the line
    `127.0.0.1 forge.home.arpa` and the template's `portForwards` entry from the Mac's
    loopback `127.0.0.1:<FORGE_PORT>` to Forgejo's `FORGE_PORT`, with the exact `guestIP`
    the rule needs to reach a port the rootful containerd publishes (the services VM's
    shared-network address, or the VM's 127.0.0.1, where task 3 also publishes it; never
    Lima's default left implicit). The trial shows the forward binding without root on the
    Mac, a `curl` from the Mac to the forge's origin by
    name answering through it, the same origin answering from a second scratch VM on the
    shared network, and a capture on the scratch VM's shared interface seeing none of the
    Mac's request. (If the spike finds the address
    cannot be stable, or the Mac cannot be served on its loopback, it stops for the human.)
    It also lists every `port_forwards` entry in the `vergil.toml` of each repository
    under the Mac's `projects_dir`, and confirms that none uses the `FORGE_PORT` default,
    `3300`, as its VM port or its Mac port; one that does stops the spike for the human.
  - `RUNNER_RUNTIME`: the container runtime the runner's jobs use, separate from the one
    running Forgejo and Postgres, and how each §5.1 isolation rule is met (no control socket
    in a job, no privileged job, no host or service mounts, the forge reached only by name).
    It names the nftables rules, in the `FIREWALL` ruleset, that drop job-runtime traffic to
    every service container subnet and to every port of the VM except Forgejo's
    `FORGE_PORT`, with the one exception the global constraints give (conntrack status
    `dnat`, original destination TCP `FORGE_PORT` on the shared-network address), and shows
    them working: from a trial job, the forge answers by name on its origin through that
    DNAT, and a connection to a service container's own address and to the VM's SSH both
    fail.
  - `FIREWALL`: the nftables ruleset the `services` VM loads at boot. Inbound on the shared
    interface it accepts TCP `FORGE_PORT` and only the traffic Lima's own management path
    needs, keyed by that path's source, so `limactl shell` keeps working; it drops
    forwarding from the shared interface into any container subnet, except the one DNAT
    exception the global constraints give, written as a single rule. The record shows, from a
    second scratch VM on the shared network, that port 22 and a connection routed to a
    container's address (Forgejo's included) both fail while `FORGE_PORT`, DNATed to
    Forgejo, answers. It also
    records the `portForwards` stanza that turns off Lima's automatic forwarding of the
    services VM's listeners while keeping the one Forgejo rule, and shows, from the second
    scratch VM and from a trial job, a scan of `host.lima.internal` (the Mac's loopback
    through Lima's user-mode gateway) finding nothing of the services VM but the Forgejo
    forward and Lima's own SSH forward, which refuses any key but the Mac's Lima key. It
    shows the second scratch VM unable to reach the first's addresses on the shared
    network from a trial job.
  - `FORGE_CAPABILITIES`: on a scratch v17 instance, the exact command or API call, and the
    credential it needs, for each of: listing and deleting a user's access token without that
    user's password, and the shortest token expiry v17 supports (or that it has none); a team
    as the only pusher and merger on a protected branch, and whether organization owners and
    site admins bypass that protection; protecting every tag of a repository so that only a
    team can create, move or delete one, and whether owners, site admins and the Actions job
    token bypass it; a per-user repository creation limit; merging a pull
    request when its checks succeed, through the API; the `app.ini` keys that require
    sign-in for all viewing (`[service] REQUIRE_SIGNIN_VIEW`) and force every repository
    private (`[repository] FORCE_PRIVATE`), and creating an organization with private
    visibility, shown by an unauthenticated `curl` reading no user, organization or
    repository content; where the Actions job token's default permissions are set (instance,
    organization or repository), its minimum, and whether branch protection on `main`
    binds the job token, shown by a trial workflow whose push to `main`, merge into it and
    tag creation are each refused (a job token the protection does not bind stops the spike
    for the human); that every setup call tasks 4 and 5
    make through the API (organization, team, membership, repository limit and branch
    protection calls included) succeeds with a one-run token minted for `forge-admin`, the
    only account a one-run token is minted for (a call that needs another account stops the
    spike for the human); and the runner's fixed registration from
    a secret (`forgejo forgejo-cli actions register` on the forge side, `forgejo-runner
    create-runner-file` on the runner side). Tasks 4 and 5 use these and nothing else. It
    also records the `fj` (`forgejo-cli`) client: a release that publishes an arm64 Linux
    binary with a published checksum (the version and the checksum's source), and how that
    version takes a token for an http host (its `fj auth` command, or that it reads git's
    credential helper), shown by an authenticated `fj` call against the scratch instance.
    Task 8 installs that version and task 7 configures it so; with no such artifact, or no
    way to give `fj` a token for the forge's origin, the spike stops for the human. It also
    records whether each default account name (`pmoore`, `forge-admin`, `agent-user`, the
    `agent-<role>` pattern, the organization `home`, the teams `release` and `agents`) passes
    Forgejo's reserved-name check, shown by creating each on the scratch instance (a refused
    name stops the spike for the human), and lists each place where v17 can express a right
    more finely than the GitHub rulesets the design mirrors (§5.3).
  - `FOOTPRINT`: the `services` VM's CPU count, memory and boot-disk size, and the data
    disk's use after the trial stack's first run, measured on the scratch
    VM with Forgejo, Postgres, the runner and one trial job running, with headroom stated:
    the smallest sizes that run the stack, so the VM stays small beside the agent VMs (§6,
    §8).
  - `DATA_DISK`: the data disk's mechanics, under `SERVICE_RUNTIME`:
    - the exact `limactl disk create` command (raw format, the `SERVICES_DATA_DISK_SIZE`
      default) and the template's `additionalDisks` stanza with Lima's formatting off; that
      Lima, with formatting off, leaves an unformatted disk unformatted and a formatted one
      untouched; the `blkid` test `bootstrap` uses to tell a blank disk; the `mkfs.ext4`
      command; and how the disk is mounted at `/srv/services` at every boot, with its mount
      options;
    - the owner uid, group and mode of every path the containers read or write on it: the
      Postgres data directory, Forgejo's data under `forgejo/`, `forgejo/conf/app.ini` and
      each file in `forgejo/secrets/` (`db_password`, read by Postgres as uid 999 after it
      drops privileges, and the files Forgejo reads as `git`), all set inside the VM; and
      Postgres and Forgejo shown starting on files made that way;
    - a uid and mode probe on the disk: an unprivileged uid can neither read a root-owned
      `0600` file nor write into a root-owned `0700` directory (GHSA-j5px-9xxr-7j24);
    - the `fsync` evidence: a `pg_test_fsync` run on the disk, and a forced VM stop
      followed by a clean Postgres and Forgejo restart;
    - that `limactl delete` of the VM leaves the disk, and that a recreated VM re-attaches
      it with the data, owners and modes intact;
    - the disk's directory on the Mac, as `limactl disk list --json` reports it, and that it
      passes the containment check;
    - the Time Machine exclusion: `tmutil addexclusion` (no `-p`) on that directory, without
      root, `tmutil isexcluded` reporting it, and whether the exclusion survives a copy of the
      disk (if not, `exclude-disk` is run again after every restore); and whether
      macOS reports a Time Machine destination's encryption without root, and by which
      command (if not, the human's attestation in D1 is the control);
    - how the disk grows: `limactl disk resize` while the VM is stopped, and `resize2fs` in
      the VM on the next start, shown on the scratch disk.
  - `SNAPSHOT_COPY`: the sparse-safe method `backup` and `restore` use to copy a stopped
    image, and the follow-on move will use (an APFS clone with `cp -c`, a sparse-aware copy, or a compressed stream),
    chosen by measurement on a scratch disk holding the trial stack's data: the space the
    snapshot takes against the data's size (never the disk's full size), the time the VM is
    stopped, and that a SHA-256 of the image matches before and after the copy and after a
    restore. If the chosen method makes a clone that shares blocks with the live image, the
    record says what that means for a snapshot as a backup (it is not independent of the
    live image until Time Machine has copied it). It also records the size bound every
    backup checks: how to read a snapshot's allocated size and the disk's use on macOS
    without root, and the largest ratio of the one to the other a good copy shows, with
    headroom.
  - The stable address `RESOLUTION` maps for the agent VMs, written in the record.

- [ ] **Step 1: Try each question on a scratch Lima VM.** The trials run in the host session
  (Evolution, 2026-12-04), on scratch VMs and a scratch data disk named `spike-*`, and come
  back as the human's `Host trials: results` comment, which describes each trial: the
  commands run, what was observed, and the decision. The scratch VMs and disks are deleted
  after.
- [ ] **Step 2: Write `docs/decisions/0001-bootstrap-spike.md`** with one section per decision
  above, each ending with the exact configuration later tasks copy (the `networks:` stanza,
  the hosts line format and the stable address, the fleet's `port_forwards` list checked
  against the `FORGE_PORT` default, the system containerd's provisioning, the
  runner runtime's setup commands, the data disk's create command, `additionalDisks` stanza,
  blank-disk test, `mkfs` command, mount and options, the owner, group and mode of each
  data-disk path, the Time Machine exclusion and its check, the grow commands, the snapshot
  copy method and its measurements, the nftables ruleset, each forge command, `app.ini` key
  or API call (the sign-in, visibility, tag-protection and job-token settings among them), the `fj`
  version, checksum and token setup, the reserved-name results, the finer rights, and the
  VM's sizes). Any capability v17 or `fj` lacks, or a protection that
  owners, site admins or the job token bypass, stops the task for the human, as above.
- [ ] **Step 3: Validate.** Run `vrg-container-run -- vrg-validate`. Expected: pass.
- [ ] **Step 4: Commit** with `vrg-commit --type docs`.

### Task 2: The `services` VM and the CLI's VM lifecycle

**Files:**

- Create: `lima/services.yaml`, `bin/services`, `lib/config.sh`, `lib/vm.sh`, `lib/hosts.sh`,
  `lib/disk.sh`, `scripts/bin/validate-custom`, `tests/lib/macos-stubs.sh`
- Modify: `README.md` (H1 created it)
- Test: `tests/check-config.sh`, `tests/check-template.sh`, `tests/check-hosts.sh`,
  `tests/check-disk.sh`, `tests/check-lock.sh`, `tests/check-validator-list.sh`

**Interfaces:**

- Consumes: task 1's `NETWORK_MODE`, `RESOLUTION`, `SERVICE_RUNTIME`, `FIREWALL`,
  `DATA_DISK` and `FOOTPRINT`.
- Produces:
  - `bin/services <command>`, dispatching to `cmd_<command>` functions in `lib/`; commands
    this task adds: `up`, `down`, `status`, `rebuild`. Unknown commands exit 2 with usage.
    It exits 1 under a Bash older than 5.
  - `config_load` (in `lib/config.sh`): reads `~/.config/vergil-services/config.env`, sets
    `SERVICES_DATA_DISK` (default `services-data`; the first disk's name, read only by the
    first `bootstrap`), `SERVICES_DATA_DISK_SIZE` (default
    `256GiB`), `SERVICES_SNAPSHOT_DIR` (default `$HOME/dev/services-snapshots`),
    `SERVICES_VM` (default `services`), `FORGE_ORG` (default `home`), `FORGE_PORT` (default
    `3300`; exits 1 unless it is an integer from 1024 to 65535), `SERVICES_ADDRESS`
    (default `192.168.104.1`, the address the record's `NETWORK_MODE` section gives). It reads the projects
    directory from the top-level
    `projects_dir` of `~/.config/vergil/identities.toml` with Python's `tomllib` (through the
    `uv`-managed Python `vrg-host` installs), never by parsing TOML in Bash, and expands a
    leading `~` as vergil-tooling's `_expand` does. It exits 1 if the top-level `projects_dir`
    is unset. It canonicalises the paths.
  - `lifecycle_lock <command>` (in `lib/vm.sh`): takes the host-wide lock, an atomic
    `mkdir` of `~/.config/vergil-services/lifecycle.lock` holding the holder's command, PID
    and the Mac's boot time (`sysctl -n kern.boottime`), released on every exit path. A
    lock recorded in an earlier boot cannot have a live holder, so `lifecycle_lock` takes it
    over: it appends `took over a lifecycle lock left by <command> (PID <pid>) from an
    earlier boot` to `<SERVICES_SNAPSHOT_DIR>/backup.log` and prints the same, naming any
    snapshot directory with an image and no marker (a backup the restart interrupted) for
    the owner to remove by hand. A lock from the current boot whose PID is gone is reported,
    never taken over, and `status` shows it. Only the dispatcher in `bin/services` calls it, once,
    for the dispatched command when that command is in the global constraints' list; no
    `cmd_*` function or helper calls it.
  - `vm_recreate` (in `lib/vm.sh`): exits 1, changing nothing, unless the `services`
    instance is stopped or absent; deletes the instance with `limactl delete` when it
    exists, renders `lima/services.yaml` with the active disk attached, and creates the
    instance from it with `limactl create`, never starting it. It never changes a disk's
    contents. `rebuild` (here) and `restore` (task 6) call it.
  - `disk_dir [<disk name>]` (in `lib/disk.sh`): a data disk's directory on the Mac, read
    from `limactl disk list --json` (empty when the disk does not exist); `disk_exists
    [<disk name>]`; `disk_check [<disk name>]`: exits 1 on a disk directory that
    `contained_check` refuses, and, unless `tmutil isexcluded` reports the directory
    excluded, exits 1 with `the data disk is not excluded from Time Machine; run
    bin/services exclude-disk`. `exclude-disk [<disk name>]` runs `tmutil addexclusion` (no
    `-p`) on that disk's directory and then `disk_check` on it. Each takes an optional disk
    name and defaults to the active disk, so `restore` (task 6) can act on the disk it
    just created.
  - `active_disk` (in `lib/disk.sh`): prints the live disk's name from
    `~/.config/vergil-services/active-disk`, and exits 1, saying `bootstrap` comes first,
    when the file does not exist; `active_disk_set <disk name>` writes it (mode `0600`),
    called only by the first `bootstrap` (task 3) and by `restore` (task 6).
    `attached_check`, run by `up` once the VM exists and by `status`: reads the disk
    attached to the `services` instance from `limactl list --json` and exits 1 unless it is
    exactly the active disk, with `the services VM has <attached> attached, but the active
    disk is <active>; run bin/services rebuild`.
  - `contained_check <path>` (in `lib/config.sh`, used for the disk's directory here and by
    task 6 for the snapshot directory): exits 1, naming the path it collides with, if `<path>` is inside, equal to or an
    ancestor of the projects directory, `~/.claude/projects`, `~/.claude/skills` or
    `~/.config`. The list is fixed, with a comment naming vergil-tooling's `lib/lima.py` as
    the source of the agent VM mounts.
  - `status` prints the VM's state and address, the data disk's name, size, use and Time
    Machine exclusion, and, once the stack runs, each container network's subnet and each
    service container's address (D1 records them for V1 and V2). Task 6 adds the snapshot
    fields.
  - `hosts_write <address>` (in `lib/hosts.sh`): writes
    `~/.config/vergil/services-hosts`, mode `0644`, one line `<address> forge.home.arpa`, and
    `~/.config/vergil/services-forge-origin`, mode `0644`, one line
    `http://forge.home.arpa:<FORGE_PORT>/`;
    `hosts_check`: exits 1, naming what it found, unless the Mac's `/etc/hosts` maps
    `forge.home.arpa` to `127.0.0.1` and nothing else.
  - `forward_check` (in `lib/hosts.sh`), run by `up` once the VM has started and by
    `status`: reads the listener on the Mac's `127.0.0.1:<FORGE_PORT>` with `lsof -nP
    -iTCP:<FORGE_PORT> -sTCP:LISTEN`, and exits 1, naming the process it found, unless it
    is exactly one listener whose PID is the services VM's Lima host agent (its `ha.pid` in
    the VM's Lima directory). `up` then stops the stack and says another process holds the
    forge's port.
  - `lima/services.yaml`: Ubuntu 24.04 arm64, explicit `cpus`, `memory` and `disk` from
    `FOOTPRINT` (never Lima's defaults), the system (rootful) containerd and `nerdctl`
    from `SERVICE_RUNTIME`, the `NETWORK_MODE` stanza (`user-v2`, with the pinned
    `macAddress:` in its entry), an empty `mounts:` list, the
    `DATA_DISK` `additionalDisks` stanza naming the active disk (rendered when the instance
    is created, so a change of active disk takes effect through `vm_recreate`) with Lima's
    formatting off, its mount at `/srv/services` at every boot (the record's `DATA_DISK`
    fstab line, with `nofail`, and `chattr +i` on the empty mountpoint; a VM whose disk has no
    file system yet boots without the mount, for `bootstrap`), the `services-hosts` line in the
    VM's own `/etc/hosts`, and the `FIREWALL` ruleset, the record's `/etc/services.nft`,
    loaded at boot by `nftables.service` before containerd starts, with `/etc/nftables.conf`
    including it in place of Ubuntu's default `flush ruleset` file. The ruleset is the record's
    whole ruleset, including the `output` and `job_out` chains that task 5's runtime uses.
  - `scripts/bin/validate-custom`: runs every `tests/check-*.sh`, listed one per line,
    reporting all failures and exiting nonzero if any failed (as vergil-vm's does). Each
    later task adds its own checks to the list.

- [ ] **Step 1: Write the failing tests.**
  - All of this task's checks run with BSD-only `stat` and `shasum` stubs first on `PATH`
    (the global constraints), in a shared `tests/lib/macos-stubs.sh` that tasks 3 and 6 use
    too.
  - `tests/check-config.sh`: `contained_check` exits 1 with `inside the projects directory`
    for a path inside the identities.toml `projects_dir`, both when it is written as an
    absolute path and when it is written `~/dev/projects`; exits 1 for one equal to it and
    for each of its ancestors (`~/dev`, `~`); exits 1 for a path containing `~/.config`;
    exits 1 for one inside, equal to or above `~/.claude/projects` and `~/.claude/skills`
    (`~/.claude` among them); succeeds for a path outside; `config_load` exits 1 when
    identities.toml has no top-level `projects_dir`.
  - `tests/check-disk.sh` (with `limactl` and `tmutil` stubbed): `disk_check` exits 1 for a
    disk directory inside the projects directory (Review focus 3); exits 1 naming
    `bin/services exclude-disk` when `tmutil isexcluded` reports the directory included
    (Review focus 11); succeeds for an excluded directory outside; `exclude-disk` calls
    `tmutil addexclusion` without `-p`; `up` exits 1 and starts no VM when `disk_check`
    fails; `up` with no data disk exits 1 saying `bootstrap` comes next and starts no VM
    (Review focus 6); no file in `lib/` or `bin/` runs `limactl disk delete`, except the
    restore test's fenced delete (task 6b); with `limactl list --json` stubbed to report
    `services-data` attached and the active disk `services-data-r1`, `up` and `status` each
    exit 1 naming both disks and `bin/services rebuild`, and `up` starts no stack; `active_disk`
    exits 1 naming `bootstrap` when its file does not exist; no file but `lib/disk.sh` writes
    the active-disk file, and only `bootstrap` and `restore` call `active_disk_set`
    (Review focus 21); `vm_recreate`, with `limactl` stubbed to report the instance
    stopped, runs `limactl delete` and then `limactl create` with a template naming the
    active disk, and never `limactl start`, and with the instance reported running exits 1
    and deletes nothing; `rebuild` runs `down`, `vm_recreate` and `up` in that order.
  - `tests/check-lock.sh`: with the lock held by a live PID, `up`, `down` and `rebuild` each
    exit 1 naming the holder and touch no VM (Review focus 15); the lock is released after a
    forced failure; a lock with a dead PID from the current boot (the stubbed `sysctl`
    reporting the recorded boot time) is reported by `status` and refused, not taken; a lock
    from an earlier boot is taken over, the takeover is logged naming the old holder, and an
    unmarked snapshot directory holding an image is named and left in place (Review focus
    20);
    with `lifecycle_lock` stubbed to count its calls, `rebuild` runs `down` and `up` to the
    end with the lock taken exactly once, and no file under `lib/` calls `lifecycle_lock`
    (tasks 3, 4 and 6 extend this check to `bootstrap`, `setup-accounts`, `protect-repo`,
    `rotate-agent-token`, `revoke-agent-token`, `restore`, `backup`, `verify` and
    `upgrade`).
  - `tests/check-config.sh` also: `FORGE_PORT` defaults to `3300`, and `config_load` exits 1
    for `80`, `0` and a non-integer.
  - `tests/check-template.sh`: the rendered template sets `cpus`, `memory` and `disk` to the
    `FOOTPRINT` values; its `mounts:` list is empty; it has one `additionalDisks` entry,
    naming the active disk, with formatting off; it mounts that disk at
    `/srv/services`, by the by-path device name, with the `nofail` fstab line and `chattr +i`
    on the mountpoint; its one `networks:` entry is `lima: user-v2` with a pinned
    `macAddress:` (a locally administered unicast address, the one the README records); no
    `networks:` entry has `mode: bridged`; its `portForwards:` list
    is exactly the Forgejo rule (`127.0.0.1:<FORGE_PORT>` on the Mac to guest
    `FORGE_PORT` with `guestIP: 127.0.0.1`, as `RESOLUTION` records) followed by the ignore-all rule `RESOLUTION` gives, which turns off every other automatic
    forward, and no rule names port 80; the
    containerd is the system one; the VM's `/etc/hosts` gets the
    `services-hosts` line; the ruleset is loaded at boot through `nftables.service`, from
    `/etc/nftables.conf`, which includes `/etc/services.nft` and holds no Ubuntu `flush ruleset`
    line; the shared-interface input chain ends in a drop, with TCP `FORGE_PORT` and the Lima
    management source as the only accepts; it drops forwarding from the shared interface into
    the container subnets with exactly one exception, a rule matching conntrack status `dnat`
    with original destination TCP `FORGE_PORT` on the shared-network address (no other accept
    in the forward path names a container address or subnet); no `forward` rule names the job
    runtime's uid or interface, and the `output` chain sends `meta skuid` 2000 to `job_out`
    (task 5 pins that chain's rules); every script in the repository starts `#!/usr/bin/env bash`.
  - `tests/check-hosts.sh`: `hosts_write 192.0.2.10` writes exactly
    `192.0.2.10 forge.home.arpa` to `services-hosts` and exactly
    `http://forge.home.arpa:3300/` to `services-forge-origin` (with the default
    `FORGE_PORT`); `hosts_check` against a fake `/etc/hosts` mapping
    `forge.home.arpa` to `192.0.2.11` exits 1 naming it, and against one mapping it to
    `127.0.0.1` passes; `up`, with `limactl`
    stubbed to report the VM's address as `192.0.2.12` and `SERVICES_ADDRESS=192.0.2.10`,
    exits 1 naming both addresses and writes no `services-hosts` (Review focus 1);
    `forward_check`, with `lsof` stubbed, passes when the one listener's PID equals the
    stubbed `ha.pid`, and exits 1 naming the process when the listener is another PID, when
    there are two listeners, and when there is none; `up` with a foreign listener starts no
    stack and exits 1 (Review focus 19).
  - `tests/check-validator-list.sh`: the checks listed in `scripts/bin/validate-custom` and
    the `tests/check-*.sh` files are the same set.
  - `up` with a data disk that holds no `forgejo/conf/app.ini` starts the VM only, starts
    no stack, and prints that `bootstrap` comes next (Review focus 6), in
    `tests/check-hosts.sh` with `limactl` and `nerdctl` stubbed.
- [ ] **Step 2: Run them to verify they fail.**
  `vrg-container-run -- vrg-validate --check custom`. Expected: the output names each of the
  new checks and each fails. If it says `no custom validator`, the validator is missing: fix
  that first.
- [ ] **Step 3: Implement** `config_load`, `contained_check`, `lifecycle_lock`,
  `lib/disk.sh`, `hosts_write`, `hosts_check`, the template and its ruleset, the validator,
  and the five commands, each but `status` under `lifecycle_lock`: `up`
  (`disk_check`, `attached_check` when the instance exists, `limactl start`, read the VM's address on the shared network, check it
  equals `SERVICES_ADDRESS`, `hosts_write`, `hosts_check`; it starts services only once
  their data exists), `down` (`limactl stop`), `status`, `exclude-disk`, and `rebuild`
  (`down`, `vm_recreate`, which creates the instance with the active disk attached, then
  `up`; it never changes a disk's contents). The README documents the
  commands, the forge's one origin and `FORGE_PORT` (a change to it needs every Lima VM on
  the Mac rebuilt, the global constraints), the active disk, the first-run order (the Mac's
  `/etc/hosts` line, which needs `sudo`, `bootstrap`, `up`), the data
  disk and its Time Machine exclusion, the VM's sizes, how to grow the disk (the `DATA_DISK`
  commands, run by hand), and that the owner stops the VM with `bin/services down` when not
  using it.
- [ ] **Step 4: Run the checks.** `vrg-container-run -- vrg-validate`. Expected: pass.
  Then the MAC check, which the container cannot run: the rendered template is created and
  started on the Mac with `limactl` (a human-run step, or a host session's under spec §6), and
  the VM's shared-network address must equal `SERVICES_ADDRESS`. It shows that `user-v2`
  accepts the pinned MAC (the trial never ran a pinned one). The MAC is a locally administered
  unicast address, chosen in this task and written into the template and the README. A
  rejection is reported to the human as a new decision, not worked around.
- [ ] **Step 5: Refactor.** With the checks green, remove duplication and hard-coded values:
  configuration values written into `lib/*.sh` instead of read from `config_load`, and setup
  repeated across the checks instead of kept in `tests/lib/macos-stubs.sh`. Run
  `vrg-container-run -- vrg-validate` again. Expected: pass.
- [ ] **Step 6: Commit** with `vrg-commit --type feat`.

### Task 3: The Forgejo and Postgres stack, first bootstrap and instance secrets

**Files:**

- Create: `services/forgejo/compose.yaml`, `services/forgejo/versions.env`,
  `services/forgejo/app.ini.tmpl`, `lib/forgejo.sh`
- Modify: `bin/services` (the `bootstrap` command; `up` and `down` start and stop the stack),
  `README.md`
- Test: `tests/check-forgejo-stack.sh`, `tests/check-bootstrap.sh`

**Interfaces:**

- Consumes: `config_load`, `disk_exists`, `disk_check`, `exclude-disk`, `cmd_up`, `cmd_down`
  (task 2); `DATA_DISK` (task 1).
- Produces:
  - `apply_ownership` (in `lib/forgejo.sh`; task 6b's restore test checks its result): sets,
    inside the VM, the owner, group and mode the record's `DATA_DISK` owner and mode table gives
    on every path it names.
  - `cmd_bootstrap`, run once per data disk, needs no stack running, and in order:
    1. when no active-disk file exists, records `SERVICES_DATA_DISK` as the active disk
       with `active_disk_set`; then, when the active disk does not exist, creates it with
       `DATA_DISK`'s `limactl disk create` command at `SERVICES_DATA_DISK_SIZE`, and runs
       `exclude-disk`; when it exists, runs `disk_check`;
    2. starts the VM with `limactl start` (the disk attached, unmounted while blank);
    3. inside the VM, runs `blkid -p <dev>` as the record's `DATA_DISK` section gives: exit 2
       (no signature) lets it format the disk; exit 0 (a signature) exits 1 with `the data disk
       <name> already carries a file system; bootstrap creates new data only` before any `mkfs`
       (Review focus 12); any other exit stops it with an error, and nothing is formatted;
    4. runs the record's `mkfs.ext4` command on the by-path device and mounts the disk at
       `/srv/services`, with `chattr +i` set on the empty mountpoint first;
    5. creates `forgejo/` and `postgres/`, generates `secrets/{secret_key,internal_token,
       jwt_secret,runner_secret,db_password}` under `/srv/services/forgejo/` inside the VM,
       never printed: the first three from a one-shot `nerdctl run --rm "$FORGEJO_IMAGE"
       forgejo generate secret` for `SECRET_KEY`, `INTERNAL_TOKEN` and `JWT_SECRET`, which
       needs no running Forgejo container; the runner secret from `openssl rand -hex 20` (40
       hex characters) and the database password from `openssl rand -hex 24` (48), both as the
       record's `SERVICE_RUNTIME` and `RUNNER_RUNTIME` sections give; and renders `app.ini` from the template into
       `/srv/services/forgejo/conf/app.ini`, with `[database] PASSWD` from `db_password`;
    6. runs `apply_ownership`.

    It runs under `lifecycle_lock`.

    A bootstrap that fails after step 4 leaves a formatted disk that a second bootstrap
    refuses. Starting over is the manual erase (`limactl disk delete`, by hand), which the
    README describes.
  - `up` starts the stack only when `/srv/services/forgejo/conf/app.ini` exists on the data
    disk; otherwise it starts the VM alone and prints that `bootstrap` comes next.
  - Images and mounts follow the record's `SERVICE_RUNTIME` section: Forgejo is the `-rootless`
    image (uid 1000, no s6 or root inside it) on rootful containerd, with
    `GITEA_APP_INI=/etc/forgejo/app.ini`, and Postgres drops to uid 999; the container mounts are
    the record's compose table. Forgejo cannot read its database password from a file, so
    `bootstrap` writes it into `app.ini` (`[database] PASSWD`, the file mode `0600`, owned by
    uid 1000 on the data disk), and Postgres reads its own copy through `POSTGRES_PASSWORD_FILE`.
  - Compose networks: `forge-internal` (internal: true) for Forgejo ↔ Postgres; Forgejo's
    HTTP port, `FORGE_PORT` inside and out, published by the rootful containerd on exactly
    two addresses: the VM's shared-network address (for the agent VMs, the runner and its
    jobs) and the VM's own 127.0.0.1 (for the Mac's forward, as `RESOLUTION` records, and
    for the restore test's check inside a VM with no shared network). The ruleset of task 2, not these declarations, is what keeps the shared
    network out of `forge-internal`.
  - Postgres gets its password only from `/srv/services/forgejo/secrets/db_password`,
    through a compose `secrets:` entry and `POSTGRES_PASSWORD_FILE`, and authenticates every
    network connection with it (no `POSTGRES_HOST_AUTH_METHOD`, no `trust` for host
    connections). The local socket's `trust` inside the container is the accepted constraint
    of the global constraints, and the README records it with its reason.
  - `forgejo_exec <args…>`: runs `forgejo <args>` as the `git` user inside the Forgejo
    container (used by tasks 4 and 5).
  - `app.ini` keys pinned: `[server] DOMAIN = forge.home.arpa`, `HTTP_PORT = <FORGE_PORT>`,
    `ROOT_URL = http://forge.home.arpa:<FORGE_PORT>/`; `[service] DISABLE_REGISTRATION =
    true`, `REQUIRE_SIGNIN_VIEW = true`; `[repository] FORCE_PRIVATE = true`; `[database]
    DB_TYPE = postgres`; `[security] INSTALL_LOCK = true`; `[actions] ENABLED = true`. The record's
    `SERVICE_RUNTIME` section also lists the SSH keys (`DISABLE_SSH`, `START_SSH_SERVER`),
    `OFFLINE_MODE = true` and the `file:` secret URIs, and is copied from there. v17 has no
    setting for the Actions job token's permissions (the record's `FORGE_CAPABILITIES`), so
    none is set here or in task 4. A key v17 does not support stops the task for the human.

- [ ] **Step 1: Write the failing tests.**
  - `tests/check-forgejo-stack.sh`: `versions.env` pins `FORGEJO_IMAGE` to a `:17.` `-rootless` tag,
    every image to a tag with an `@sha256:` digest, and no image to `latest`; Postgres is attached only to `forge-internal`; no service publishes
    a port on `0.0.0.0`; Forgejo publishes only `FORGE_PORT`, on exactly the shared-network
    address and `127.0.0.1`, and nothing publishes port 80; no service mounts a path outside `/srv/services`; Postgres reads its
    password only through `POSTGRES_PASSWORD_FILE` from the `db_password` secret; no
    committed file sets a password, `POSTGRES_HOST_AUTH_METHOD` or a `trust` method for host
    connections.
  - `tests/check-bootstrap.sh` (with task 2's macOS stubs, and `limactl`, `tmutil`, the
    VM-side commands and `nerdctl` stubbed, the VM side against a temporary directory
    standing in for `/srv/services`): with no disk and no active-disk file, `cmd_bootstrap`
    writes the active-disk file naming `SERVICES_DATA_DISK`, creates that disk with the
    configured size, runs `exclude-disk` before starting the VM; with an active-disk file
    naming another disk, it acts on that disk and leaves the file as it is; runs `blkid -p` before `mkfs`,
    formats only on exit 2, creates the five secret files with the owners and modes the
    record's table gives, and an `app.ini` with
    `DISABLE_REGISTRATION = true`, `REQUIRE_SIGNIN_VIEW = true`, `FORCE_PRIVATE = true`,
    `HTTP_PORT` and `ROOT_URL` naming `FORGE_PORT` (Review focus 17), and its database
    password equal to `db_password`,
    generating the secrets with a one-shot `nerdctl run --rm` and calling no
    `forgejo_exec`; with the `blkid` stub exiting 0, it exits 1 with
    `already carries a file system`, runs no `mkfs` and writes nothing (Review focus 12); with
    any other `blkid` exit, it exits 1 and runs no `mkfs`;
    `up` after `bootstrap` starts the stack (Review focus 6); `apply_ownership`, with
    `chown` and `chmod` stubbed to record their calls, sets exactly the owner, group and mode
    record's `DATA_DISK` owner and mode table gives for every path it names, inside the VM, and bootstrap calls it.
  - Add both checks to `scripts/bin/validate-custom`.
- [ ] **Step 2: Run them to verify they fail.** `vrg-container-run -- vrg-validate --check
  custom`. Expected: both checks are named and fail.
- [ ] **Step 3: Implement** the compose file, `versions.env`, the template and
  `cmd_bootstrap`; `up` starts the stack after the VM (`nerdctl compose up -d`) once the data
  exists, `down` stops it cleanly first. The README documents `bootstrap`, why it never
  formats a disk that has a file system, the manual start-over, the data-disk ownership, the
  sign-in and private-repository settings, and the accepted local-socket `trust`.
- [ ] **Step 4: Run the checks.** Expected: pass.
- [ ] **Step 5: Refactor.** With the checks green, remove duplication and hard-coded values
  (image names and paths written outside `versions.env` and `config_load`, stub setup repeated
  outside `tests/lib/macos-stubs.sh`). Run the checks again. Expected: pass.
- [ ] **Step 6: Commit** with `vrg-commit --type feat`.

### Task 4: Accounts, organization, release team, branch protection and the agent token

**Files:**

- Create: `services/forgejo/setup-accounts.sh`, `lib/forge_api.sh`
- Modify: `bin/services` (commands `setup-accounts`, `protect-repo`, `rotate-agent-token`,
  `revoke-agent-token`), `README.md`
- Test: `tests/check-setup-accounts.sh`, `tests/check-protect-repo.sh`, `tests/check-lock.sh`
  (extended)

**Interfaces:**

- Consumes: `forgejo_exec` (task 3), `config_load` and `lifecycle_lock` (task 2), and task 1's
  `FORGE_CAPABILITIES`, whose recorded commands and API calls are the only ones this task
  uses.
- Produces:
  - `cmd_setup_accounts`: idempotent. Creates `pmoore`, `forge-admin` (site admin; setup never uses its token) and
    `agent-user` with `forgejo admin user create` (human accounts with a generated password
    and `--must-change-password`, printed once to the terminal); creates the organization
    `FORGE_ORG` owned by `pmoore`, with private visibility; sets nothing for the Actions job
    token, whose permissions v17 does not configure (ruling 3); creates its team `release` (members:
    `pmoore`), and a team
    `agents` (members: `agent-user`) with write on all the organization's repositories and
    no repository creation; sets `agent-user`'s own repository limit to `0`
    (`max_repo_creation = 0`), so it can create no repository under its own account either,
    while the instance-wide limit stays open for `pmoore`; turns off organization creation
    for `agent-user` (Forgejo's per-user "may create organizations" setting, as
    `FORGE_CAPABILITIES` records it); mints `agent-user`'s token with
    the narrowest scopes v17 offers that cover clone, push, pull requests, issues and merge,
    and reading commit status and Actions runs (named in the README, with the reach limits of the global constraints), with no expiry, as v17 gives
    tokens none (the README states that rotation, `rotate-agent-token`, is the control; ruling
    5), and writes it to `~/.config/vergil/forge/agent-user.token`, mode `0600`, in a `0700`
    directory. It mints
    only when there is no token file and the forge holds no `agent-user` token. Otherwise it
    checks the token file against the forge (the token's name and last 8 characters, through
    the throwaway-administrator session, as the `forge_api_session` helper gives), and exits 1 with `the agent token does not match the forge; run
    bin/services rotate-agent-token` when the file does not match, or when there is no file
    but the forge holds a token (Review focus 9).
  - The per-user repository limit is set by the method `FORGE_CAPABILITIES` records: a
    server-side `forgejo admin` command, or a token of the throwaway site administrator under
    the session rule below.
  - `forge_api_session` / `forge_api_end`: make a one-run throwaway site administrator with
    `forgejo admin user create --admin --username <name>`, where `<name>` carries a fixed prefix
    and a suffix unique to the run (ruling 2); mint its token with `forgejo admin user
    generate-access-token`, the only token a setup run mints, never one for `pmoore`,
    `agent-user` or `forge-admin` (spec §5.3); and delete the account with `forgejo admin user
    delete --username <name>`, which also removes the token (the record's `FORGE_CAPABILITIES`).
    `forge_api_session` installs a `trap` so the account is deleted on every exit. `forge_api_end`
    exits 1, naming the account, when its deletion fails. `setup-accounts` first deletes, by the
    same command, any throwaway administrator with that prefix left from an earlier run. The four commands of this task run
    under the lifecycle lock (the global constraints), so the scheduled backup never stops
    the VM under one of them.
  - `cmd_protect_repo <repo> --require-check <context> [--require-check <context>…]`: on
    `FORGE_ORG/<repo>`, protects `develop` and `main`: changes only through a pull request,
    required status checks on with the named check contexts (at least one; none is a usage
    error), required approvals `0`; `main` pushable and mergeable only by the team
    `release`; the protection applied to admins. It also protects every tag of the
    repository so that only the team `release` can create, move or delete one, by the
    mechanism `FORGE_CAPABILITIES` records (Review focus 23). It then reads the branch and
    tag protection back and exits 1 if any field differs.
  - `cmd_rotate_agent_token`: deletes every `agent-user` token on the forge, by the deletion
    path Step 0 settles, and writes a new one; it is the control for a token that must stop
    working (ruling 5) and the remedy after a manual data reset or a restore.
  - `cmd_revoke_agent_token`: deletes every `agent-user` token on the forge, by the same path,
    and removes the token file, minting nothing: the response to a suspected exposure. The
    agent VMs then hold a token the forge refuses until `rotate-agent-token` runs.
  - The README records how Forgejo v17 treats organization owners, site admins and the
    Actions job token against branch protection, and that v17 sets none of the job token's
    permissions, from `FORGE_CAPABILITIES` (§5.3).

- [ ] **Step 0: Take the forge's commands from the spike.** Copy into the README, from
  `FORGE_CAPABILITIES`, the throwaway-administrator path (create, token, delete), that tokens
  carry no expiry, the per-user limit's method, the owner, site-admin and
  job-token behaviour against branch protection, the tag-protection mechanism and who
  bypasses it, that v17 sets no job-token permissions, the protection
  bodies, that the agent token's scopes refuse a repository creation with a 403 before any limit
  is read, that `pmoore` can merge through the API and `agent-user` gets a 405, the private
  organization's call, the reserved-name results for the account names, and
  the places where v17 expresses a right more finely than GitHub (§5.3).
  If the record lacks any of them, stop for the human before writing any code. The record
  confirms only the account deletion path, which needs no password. It does not settle how
  `rotate-agent-token` and `revoke-agent-token` remove an existing `agent-user` token without
  one; that is a gap to stop for the human on, not to work around.
- [ ] **Step 1: Write the failing tests** (with `forgejo_exec` and `curl` stubbed to record
  calls).
  - `tests/check-setup-accounts.sh`: the recorded calls create exactly the three users, the
    organization, with private visibility, and two teams; no call sets the Actions job
    token's permissions, which v17 does not configure (ruling 3); `agent-user` is never made
    site admin or organization owner;
    the `forgejo admin user create` call for `pmoore` carries no `--admin`, and only
    `forge-admin`'s and the throwaway administrators' do; the one token minted in a setup run
    is for a throwaway administrator, and no call uses `forge-admin`'s token;
    the limit is proved by a read-back of `agent-user`'s `max_repo_creation` (0),
    `allow_create_organization` (false) and `is_admin` (false), not by a 500 from
    `POST /user/repos`, which the agent token's scopes refuse with a 403 before the limit is
    read; `POST /user/repos` and `POST /orgs/<org>/repos` return their named scope refusals
    (403), `POST /orgs` returns the creation-permission refusal (403, the doer's name as its
    message), and any 201 fails the check (Review focus 17);
    `agent-user`'s repository limit is set to `0` and the instance-wide limit is not; the
    token file is mode `0600`; a second run, with a forge whose token matches the file,
    creates nothing and leaves the token file unchanged; a token file whose last 8
    characters differ from the forge's token, and a missing file while the forge holds a
    token, each exit 1 naming `rotate-agent-token` and mint nothing (Review focus 9);
    `rotate-agent-token` deletes the forge's old token before writing the new file;
    `revoke-agent-token` deletes the forge's token by the path Step 0 settles and removes the
    token file, and mints nothing; the minting call carries no expiry; a stubbed
    API failure midway still deletes the throwaway administrator by `forgejo admin user
    delete`, with no password in any call (Review focus 4); a stubbed deletion failure makes
    `forge_api_end` exit 1 naming the account; with the forge stubbed to hold a prefixed
    throwaway administrator from an earlier run, `setup-accounts` deletes it before minting;
    no call grants anything to the user name `pmoore` that is not organization ownership or
    `release` membership.
  - `tests/check-protect-repo.sh`: the protection payload for `main` names the team
    `release` and no user, and has the record's `FORGE_CAPABILITIES` shape (`apply_to_admins`
    true; the status-check fields when checks are required); `required_approvals` is `0` for both branches; the required
    check contexts are exactly the `--require-check` values and never empty; no
    `--require-check` is a usage error; the tag protection covers every tag and names the
    team `release` and no user (Review focus 23); a branch or tag read-back that differs
    exits 1.
  - `tests/check-lock.sh` also: with the lock held, `setup-accounts`, `protect-repo`,
    `rotate-agent-token` and `revoke-agent-token` each exit 1 naming the holder and make no
    forge call.
  - Add both checks to `scripts/bin/validate-custom`.
- [ ] **Step 2: Run them to verify they fail.** `vrg-container-run -- vrg-validate --check
  custom`. Expected: both checks are named and fail.
- [ ] **Step 3: Implement** the four commands and the API helpers.
- [ ] **Step 4: Run the checks.** Expected: pass.
- [ ] **Step 5: Refactor.** With the checks green, remove duplication between the token
  commands (one token-deletion helper shared by `rotate-agent-token` and
  `revoke-agent-token`, separate from `forge_api_end`'s account deletion) and any account or team name written outside `config_load`. Run the
  checks again. Expected: pass.
- [ ] **Step 6: Commit** with `vrg-commit --type feat`.

### Task 5: The runner, its isolated job runtime and fixed registration

**Files:**

- Create: `services/forgejo/runner/config.yaml`, `services/forgejo/runner/forgejo-runner.service`,
  `lib/runner.sh`
- Modify: `bin/services` (`up` starts the runner after Forgejo), `lima/services.yaml` (the
  job runtime's provisioning; its rules are task 2's ruleset), `README.md`
- Test: `tests/check-runner.sh`

**Interfaces:**

- Consumes: `RUNNER_RUNTIME`, `FIREWALL` and `FORGE_CAPABILITIES` (task 1); `forgejo_exec`
  and `/srv/services/forgejo/secrets/runner_secret` on the data disk (task 3).
- Produces:
  - `runner_register`, run by every `up` before the runner starts, makes both halves of the
    fixed registration from `runner_secret`, with the commands the record's `RUNNER_RUNTIME`
    section gives and never the secret on a command line:
    - the forge side: `forgejo forgejo-cli actions register --secret-stdin --name
      services-runner --labels <labels>` in the Forgejo container, with the secret file on
      stdin; it prints the runner UUID, and it gives the same UUID on every run;
    - the runner side: the v13 `server.connections` entry in `config.yaml` (the record's
      `url`, `uuid` and `token_url: file:$CREDENTIALS_DIRECTORY/token`), with the secret
      loaded by the unit's `LoadCredential=`. `create-runner-file` and `register` are
      deprecated in v13.3.0 and are not used.

    The runner's state is derived, not data: the snapshot holds no runner state beyond the
    secret in `forgejo/secrets/` on the data disk, and a restore gets the same runner ID. The
    runner daemon is the systemd unit `forgejo-runner.service` on the VM, as the record gives,
    not a container. Both forge-side and runner-side commands are the ones `RUNNER_RUNTIME`
    records (had either been missing, the spike would have stopped for the human).
  - The runner's `config.yaml` is the record's `RUNNER_RUNTIME` config: jobs on the job
    runtime, rootless Podman under uid 2000 with its own socket, separate from containerd;
    `container.privileged: false`; `container.docker_host: "-"` (no socket in jobs);
    `container.valid_volumes: []`; `container.network` left empty, so jobs use the job
    runtime's own network and not `forge-internal`; `container.options` carries
    `--add-host=forge.home.arpa:<SERVICES_ADDRESS>`, so jobs reach the forge at its origin,
    `http://forge.home.arpa:<FORGE_PORT>/`. The unit runs as `runner` with `DOCKER_HOST` set to
    the job runtime's socket, as the record gives.
  - The job runtime's rules are task 2's `output` and `job_out` chains, which `RUNNER_RUNTIME`
    names and this task only wires: the job runtime's traffic is matched by `meta skuid` 2000 in
    `output` and sent to `job_out`, not by interface in `forward`. In `job_out` the one DNAT
    exception (conntrack `dnat`, original destination TCP `FORGE_PORT` on the shared-network
    address) is the only accept toward a service. Its other accepts are the DNS resolvers on
    port 53 and the internet; it drops every address of the VM itself (`fib daddr type local`),
    and every private range, which covers the service subnets, the shared network (so a job
    cannot reach an agent VM), `host.lima.internal` and the LAN. So a job reaches
    `forge.home.arpa:<FORGE_PORT>` and nothing else, and it reaches the forge only by name, on
    the shared address, through the single DNAT exception.

- [ ] **Step 1: Write the failing test.** `tests/check-runner.sh`: `config.yaml` has
  `privileged: false`, `docker_host: "-"`, an empty `valid_volumes`, an empty `container.network`,
  and no socket path; the `container.options` carries `--add-host=forge.home.arpa:` and the
  `services-hosts` address; `server.connections` has the record's `url`, `uuid` and
  `token_url: file:$CREDENTIALS_DIRECTORY/token`, and no `create-runner-file` or `register`
  call appears; the unit `forgejo-runner.service` runs as `runner`, sets `DOCKER_HOST` to the
  job runtime's socket, loads the secret with `LoadCredential=`, and mounts nothing from
  `/srv/services` except through `RequiresMountsFor`; `runner_register` makes the forge-side
  registration with `--secret-stdin` (the secret on stdin, never in argv) and the fixed name
  `services-runner`, and `up` calls it every time; the `output` chain sends `meta skuid` 2000
  to `job_out`, and no `forward` rule names the job runtime's uid or interface; `job_out`'s
  only accept toward a service is the single DNAT exception (conntrack status `dnat`, original
  destination TCP `FORGE_PORT` on the shared-network address), with the DNS accepts on port 53
  and no other accept toward a private range; `job_out` drops `fib daddr type local` and the
  private ranges, `FORGE_PORT` included, except the DNAT exception; the `server.connections`
  `url` is the forge's origin. Add it to `scripts/bin/validate-custom`.
- [ ] **Step 2: Run it to verify it fails.** `vrg-container-run -- vrg-validate --check
  custom`. Expected: the check is named and fails.
- [ ] **Step 3: Implement** the runner unit and its config, the job runtime's provisioning
  from the record's setup commands, and `runner_register`.
- [ ] **Step 4: Run the checks.** Expected: pass.
- [ ] **Step 5: Refactor.** With the checks green, write the DNAT exception once, as a named
  fragment that task 2's `forward` and `job_out` chains both include, and remove values
  duplicated between `config.yaml` and the unit. Run the checks again. Expected: pass.
- [ ] **Step 6: Commit** with `vrg-commit --type feat`.

### Task 6: Snapshot, verify, retention, restore and upgrade

**Files:**

- Create: `lib/snapshot.sh`, `lib/upgrade.sh`, `docs/operating.md`
- Modify: `bin/services` (`backup`, `verify`, `restore`, `upgrade`; `status`'s snapshot
  fields), `README.md`
- Test: `tests/check-snapshot.sh`, `tests/check-upgrade.sh`

**Interfaces:**

- Consumes: `cmd_down`, `cmd_up`, `vm_recreate`, `config_load`,
  `contained_check`, `disk_dir`, `disk_check`, `exclude-disk`, `active_disk`,
  `active_disk_set`, `lifecycle_lock` (task 2); `SNAPSHOT_COPY` and `DATA_DISK` (task 1).
- Produces:
  - `backup`, `verify` and `restore` are on the global constraints' lock list, so each,
    run on its own, runs under `lifecycle_lock`, and a standalone `verify` never races a
    backup's `prune` or a restore test's `status` write; when `backup` or `restore` calls
    `verify`, and when `backup` calls `prune`, they run under the caller's lock.
  - `cmd_backup [--pre-upgrade]`: refuses, before stopping anything, if `contained_check`
    refuses `SERVICES_SNAPSHOT_DIR` (mode `0700`) or `disk_check` fails (Review focus 3).
    It records whether the VM was running, stops the stack cleanly and then the VM, computes
    the source image's sha256 with `shasum -a 256` while the VM is stopped (about 118 s at
    256 GiB), copies the image with a plain `cp` (`SNAPSHOT_COPY`, ruling 6; about 160 s, and
    it stays sparse) into `<SERVICES_SNAPSHOT_DIR>/<UTC timestamp>/`, so the VM is stopped for
    about 280 s at 256 GiB; then confirms with `limactl list --json`
    that the VM stayed stopped throughout the copy, and, if it did not, deletes that new
    snapshot directory and exits 1 (Review focus 15). It writes `manifest.txt` (the disk's
    name and size, the Forgejo image tag and digest, the timestamp, `pre-upgrade` when so
    flagged, and the source image's sha256), and a `.vrg-services-snapshot` marker
    file, then starts the VM and stack again if they were running. After the restart it
    hashes the copy and, unless it equals the source's hash, deletes that new snapshot
    directory and exits 1, naming both hashes (Review focus 22); so a snapshot is never
    recorded on a hash of its own copy alone. It also reads the `du -k` of the copy and of the
    source, and, over the size bound (the copy's `du -k` above 1.10 times the source's, plus
    64 MiB, `SNAPSHOT_COPY`), deletes that new snapshot directory and exits 1, naming both
    sizes: a copy that filled out to full size is a failure (spec §5.6). It then runs `verify` on
    the new snapshot and, only when that passes, runs `prune`. Every run appends one line
    (time, snapshot, outcome) to `<SERVICES_SNAPSHOT_DIR>/backup.log`.
  - `cmd_verify <snapshot>`: recomputes the image's sha256 and exits 1, naming the
    snapshot, on a mismatch, a missing manifest or a missing marker (Review focus 14); on a
    pass it records `verified <time>` in the snapshot's `status` file.
  - `prune` (in `lib/snapshot.sh`): keeps the newest seven verified snapshots, the newest
    one whose `status` records a passed restore test (task 6b), and the newest
    `pre-upgrade` snapshot until a later upgrade has succeeded; deletes every other
    directory under `SERVICES_SNAPSHOT_DIR` that carries the marker file, and nothing
    without it (Review focus 13). Only `backup` calls it, after a passed `verify`.
  - `cmd_restore <snapshot> <new disk name>`: exits 1 with `the services VM is running; run
    bin/services down first` unless the VM is stopped; exits 1 with `a data disk named <name>
    already exists; restore writes only into a new disk` if that name exists (Review focus
    7); runs `verify`; imports the image into a new Lima disk of that
    name with `limactl disk import` (`SNAPSHOT_COPY`, ruling 6; an import is not excluded from
    Time Machine); runs
    `exclude-disk <new disk name>`, so the new disk is excluded before it becomes active;
    records it as the active disk with `active_disk_set`; and recreates the `services`
    instance with the new disk attached, by `vm_recreate`, leaving the
    VM stopped. It prints the new and the earlier disk's names and that `bin/services up`
    comes next. The switch needs no edit by the human (Review focus 21). It never deletes or
    changes the earlier disk.
  - `status` gains the newest snapshot's age and verify result, when a restore test last
    passed (task 6b), and a warning when the newest verified snapshot is older than two days
    or the snapshot directory is excluded from Time Machine. `status` and `backup` read the
    destination's `LastKnownEncryptionState` (`DATA_DISK`) and warn when it is not `Encrypted`.
    That is the last known state only, so the CLI can only warn; D1's attestation is the
    control (spec §5.6), and the README says so.
  - `docs/operating.md`: planned restarts (spec §5.6): macOS installs no updates
    unattended (security responses stay automatic); before any restart, the owner runs
    `bin/services down`, and after logging back in, `bin/services up`; an unplanned restart
    is recovered by the next command's lock takeover, and the owner then checks `status`
    and, if in doubt, runs `restore-test` on the newest snapshot. It also says that
    the services host runs only on the MacBook Pro in this epic,
    and moving it between the Macs is the follow-on item vergil-project/.github#2060; the
    Mac-side files a snapshot does not carry (the Mac's `/etc/hosts` line,
    `~/.config/vergil-services/config.env` with its `SERVICES_ADDRESS` and `FORGE_PORT`, the
    active-disk file, the backup schedule (task 6b) and the agent token),
    recorded for that follow-on; that `rotate-agent-token` follows every restore and every
    manual data reset; that erasing the data disk is a manual step only; how to grow the disk; the
    retention rule, and that it bounds only the copies on the Mac (Time Machine keeps older
    ones on its encrypted destination, and rotating the instance secrets is the control for
    them); and the patch routine (below).
  - `cmd_upgrade`: applies whatever `versions.env` now pins, for a patch release within a
    major version and for a major upgrade alike. It runs `cmd_backup --pre-upgrade` first and
    stops if the backup or its verify fails; starts the stack with `up` on the pinned images;
    then reads the running Forgejo version (`forgejo --version` through `forgejo_exec`, or
    the API's `/api/v1/version`) and each running image's digest (`nerdctl inspect`), and
    exits 1, naming both values and the snapshot it took, if either differs from what
    `versions.env` pins. On success it records the upgrade
    in the snapshot directory, which releases the earlier pre-upgrade snapshot to `prune`. It
    changes no pin itself.
  - The patch routine, in `docs/operating.md`: a pull request bumps `versions.env` to the
    latest point release of the pinned major version; once it merges, the owner pulls
    `develop` and runs `bin/services upgrade`. Watching for new point releases is manual in
    this epic (the roadmap decides how to automate it, §5.7).

- [ ] **Step 1: Write the failing test.** `tests/check-snapshot.sh`, with `limactl`,
  `tmutil`, `nerdctl` and the copy command stubbed, and task 2's macOS stubs:
  - `cmd_backup` stops the stack and then the VM before copying, writes the image, the
    manifest and the marker, restarts only what was running, runs `verify` and then
    `prune`;
  - `cmd_backup` with `SERVICES_SNAPSHOT_DIR` inside the projects directory, or inside
    `~/.claude/projects`, exits 1 before stopping anything (Review focus 3);
  - `cmd_verify` on a snapshot whose image no longer matches its manifest exits 1 naming it
    (Review focus 14);
  - the manifest's sha256 is the one computed on the source image before the copy; with the
    `cp` stub altering one byte, `cmd_backup` deletes the new snapshot, exits 1 naming both
    hashes, and runs no `prune` (Review focus 22); with `du -k` stubbed to report a copy over
    1.10 times the source plus 64 MiB, it deletes the new snapshot, exits 1 naming both
    sizes, and runs no `prune`, and with a copy under the bound it keeps it;
  - with the stubbed `LastKnownEncryptionState` read reporting a value other than
    `Encrypted`, `status` and `backup` each print the warning; with `Encrypted`, they print
    none;
  - a backup whose verify fails deletes nothing;
  - `prune`, over a directory of ten marked snapshots and one unmarked directory, keeps the
    newest seven, the newest restore-tested one and the pending pre-upgrade one, and never
    touches the unmarked directory (Review focus 13);
  - `cmd_restore` with the VM running exits 1 naming `bin/services down` and changes
    nothing; into an existing disk name exits 1 naming it and changes nothing (Review focus
    7); with a bad checksum exits 1 and creates no disk; on success the stubbed `limactl disk
    import` is called with the snapshot's image and the new name, and the stubbed `tmutil
    addexclusion` is called on the new disk's directory, never the earlier disk's, before
    the active-disk file names the new disk; the instance is deleted and created again with
    the new disk in its `additionalDisks` and is not started; the earlier disk is neither
    deleted nor written; and nothing writes `config.env` (Review focus 21);
  - a backup whose stubbed `limactl list` shows the VM running after the copy deletes that
    snapshot and exits 1 (Review focus 15); a backup with the lock held exits 1 naming the
    holder before stopping anything;
  - outside the restore test's fenced delete (task 6b), no file in `lib/` or `bin/` runs
    `limactl disk delete`, and the only `rm` of a snapshot directory is in `prune` and in
    the backup's discard of a snapshot whose VM did not stay stopped or whose copy's hash
    differs from the source's, or whose copy is over the size bound.

  `tests/check-upgrade.sh`, with the same stubs: `cmd_upgrade` calls `cmd_backup
  --pre-upgrade` before starting anything on new images, and a failed backup or verify exits
  1 with nothing changed; it starts the stack on the image `versions.env` pins; a stubbed
  running version or image digest that differs from the pin exits 1 naming both values and
  the snapshot (Review focus 10); it never writes `versions.env`; with `lifecycle_lock`
  stubbed to count its calls, `upgrade` (through `backup` and `up`), `backup` and
  `restore` each run to the end with the lock taken exactly once. Add both checks to
  `scripts/bin/validate-custom`.
- [ ] **Step 2: Run them to verify they fail.** `vrg-container-run -- vrg-validate --check
  custom`. Expected: both checks are named and fail.
- [ ] **Step 3: Implement** `backup`, `verify`, `prune`, `restore`, `upgrade`, the
  `status` fields and `docs/operating.md`.
- [ ] **Step 4: Run the checks.** Expected: pass.
- [ ] **Step 5: Refactor.** With the checks green, share the stop-and-restart sequence between
  `backup`, `restore` and `upgrade`, and the manifest hashing between `backup`, `verify` and
  `restore`. Run the checks again. Expected: pass.
- [ ] **Step 6: Commit** with `vrg-commit --type feat`.

### Task 6b: The restore test and the backup schedule

**Files:**

- Create: `lib/restore_test.sh`, `lib/schedule.sh`, `launchd/services-backup.plist.tmpl`
- Modify: `bin/services` (`restore-test`, `schedule install|remove|status`), `README.md`,
  `docs/operating.md`
- Test: `tests/check-restore-test.sh`, `tests/check-schedule.sh`

**Interfaces:**

- Consumes: `cmd_backup`, `cmd_verify` and the snapshot `status` file (task 6); `config_load`,
  `contained_check` (task 2); `DATA_DISK` and `SNAPSHOT_COPY` (task 1); `lima/services.yaml`
  (task 2).
- Produces:
  - `cmd_restore-test [<snapshot>]` (the newest verified snapshot by default): runs `verify`;
    runs under `lifecycle_lock`; imports the image into a throwaway Lima disk (`limactl disk
    import`, then `tmutil addexclusion` on its directory) and starts a throwaway VM, both
    named `vrg-restore-test-<run id>` (a reserved prefix and a suffix unique to the run), from
    the services template with the shared-network stanza removed (no shared network), its
    `portForwards` list replaced by the ignore-all rule alone (`RESOLUTION`; task 7's rule),
    with no Forgejo rule, so it forwards nothing to the Mac, and
    that disk attached in place of the data disk. Before it starts the stack, it reads the
    throwaway VM's forwards from Lima and exits 1, after its cleanup, if any host port is
    forwarded, so the throwaway VM never answers as `forge.home.arpa` on the Mac, whether or
    not the live VM is running (Review focus 16). Inside the VM, it checks
    `apply_ownership`'s owners and modes on the restored paths, starts Postgres and Forgejo,
    and checks that Postgres opens Forgejo's database and that Forgejo's `/api/v1/version`
    answers on the VM's own loopback; then deletes the
    throwaway VM and the throwaway disk, on success and on failure, and records `restore-test
    passed <time>` or `restore-test failed <time>` in the snapshot's `status` file. It exits 1
    if either throwaway name already exists, rather than reuse or delete it, and never
    names the live VM or the live disk. Its delete is the one `limactl disk delete` in the
    CLI, and it refuses a name without the `vrg-restore-test-` prefix, a name equal to
    the active disk or to the disk attached to the `services` instance, or a disk this run
    did not create (recorded by the run when it
    created it).
  - The scheduled job runs `backup` and `restore-test` with `--scheduled`: when the lock is
    held, the run skips, appends `skipped: lifecycle lock held by <holder>` to `backup.log`
    and exits 0, and `status` shows the newest skip (Review focus 15).
  - `cmd_schedule install`: renders `launchd/services-backup.plist.tmpl` into
    `~/Library/LaunchAgents/` (a per-user agent; no root) with `StartCalendarInterval` for a
    daily `bin/services backup --scheduled` at `SERVICES_BACKUP_TIME` (default `03:30`) and a
    weekly `bin/services restore-test --scheduled` (default Sunday, after the backup), its output appended to
    `<SERVICES_SNAPSHOT_DIR>/backup.log`, and loads it with `launchctl bootstrap
    gui/<uid>`. launchd gives an agent only `/usr/bin:/bin:/usr/sbin:/sbin`, where `bash` is
    macOS's 3.2, so the plist names its interpreter and `PATH` as fixed constants, written
    into the template, never looked up: `ProgramArguments` starts with
    `/opt/homebrew/bin/bash`, and `EnvironmentVariables` sets `PATH` to
    `/opt/homebrew/bin:/usr/bin:/bin:/usr/sbin:/sbin`. `schedule install` refuses, naming
    what is missing, unless `/opt/homebrew/bin/bash` exists and every tool `bin/services`
    calls (`limactl`, `uv` and the rest) is found on that `PATH`. `schedule remove` unloads and deletes it; `schedule status` prints whether
    it is loaded and its next runs. A run missed while the Mac slept runs at the next wake
    (launchd's calendar behaviour, recorded in the README).

- [ ] **Step 1: Write the failing tests.** `tests/check-restore-test.sh`, with `limactl`,
  `nerdctl`, `curl` and the VM-side commands stubbed: `cmd_restore-test` refuses a snapshot
  that fails `verify` (Review focus 14) and creates nothing; it refuses when either
  throwaway name exists; its throwaway template has no shared-network stanza and forwards
  no port to the Mac; with the stubbed Lima reporting a host port forward on the throwaway
  VM, it starts no stack, cleans up and exits 1 (Review focus 16); no `limactl`
  call it makes names `SERVICES_VM` or the active disk; it deletes the throwaway VM and
  disk after a forced failure in the Forgejo check, and records `restore-test failed`; its
  delete refuses a name without the prefix, the active disk's name, and a disk the run
  did not create; with the lock held, `restore-test --scheduled` skips, logs the skip and
  exits 0, and `backup --scheduled` does the same (Review focus 15).
  `tests/check-schedule.sh`: the rendered plist runs `bin/services backup` daily at the
  configured time and `restore-test` weekly, writes to the snapshot directory's log, and
  needs no root; its `ProgramArguments` start with `/opt/homebrew/bin/bash` and its `PATH`
  is exactly `/opt/homebrew/bin:/usr/bin:/bin:/usr/sbin:/sbin`; `schedule install` exits 1,
  loading nothing, when the stubbed `/opt/homebrew/bin/bash` or `limactl` is absent; `schedule install` calls `launchctl bootstrap gui/<uid>`; `schedule remove`
  calls `launchctl bootout`. Add both to `scripts/bin/validate-custom`.
- [ ] **Step 2: Run them to verify they fail.** `vrg-container-run -- vrg-validate --check
  custom`. Expected: both checks are named and fail.
- [ ] **Step 3: Implement** `restore-test`, `schedule` and the plist template; the README
  and `docs/operating.md` document them, and that the scheduled backup stops the VM each day
  for about 280 s at 256 GiB (the plain `cp`, `SNAPSHOT_COPY`).
- [ ] **Step 4: Run the checks.** Expected: pass.
- [ ] **Step 5: Refactor.** With the checks green, share the throwaway-VM template rendering
  with task 2's template code rather than copy it. Run the checks again. Expected: pass.
- [ ] **Step 6: Commit** with `vrg-commit --type feat`.

### Task 7: `vrg-vm`: the shared network, forge hosts lines and the identity's forge token

**Files:**

- Modify: `src/vergil_tooling/lib/identity.py`, `src/vergil_tooling/lib/vm_guest.py`,
  `src/vergil_tooling/lib/lima.py`, `src/vergil_tooling/bin/vrg_vm.py`,
  `docs/site/docs/guides/account-setup.md`, `docs/site/docs/guides/credential-management.md`
- Test: `tests/vergil_tooling/test_identity.py`, `tests/vergil_tooling/test_vm_guest.py`,
  `tests/vergil_tooling/test_lima.py`, `tests/vergil_tooling/test_vrg_vm.py`

**Interfaces:**

- Consumes: `~/.config/vergil/services-hosts` (task 2's format: `<address> <name>` lines; the
  agent VMs' line is `192.168.104.1 forge.home.arpa` at the default `SERVICES_ADDRESS`, per
  `RESOLUTION`); `~/.config/vergil/services-forge-origin` (task 2: one line, the forge's
  origin); task 1's `NETWORK_MODE` stanza (`user-v2`) for agent VMs, and the `fj` record in
  `FORGE_CAPABILITIES` for how `fj` takes a token.
- The forge identity: an identity whose stanza sets `forge_token_path` (and so
  `forge_username`). Only a forge identity's Lima VMs get the shared network, the hosts
  lines, the token and the `fj` credential. For any other identity, `vrg-vm` prints one line
  at create, start, rebuild, update and session launch, `identity <name> has no forge
  account: no forge network, hosts lines or token`, and configures none of them (Review
  focus 5).
- `lib/lima.py` adds `NETWORK_MODE`'s `networks:` entry to a Lima VM's configuration, the
  way it already sets the mounts, only for a forge identity, so the static template carries
  no shared network (task 8). The record names no root-installed helper (`user-v2` needs
  none), so the account-setup guide names none as a prerequisite of the forge settings.
- Produces:
  - `Identity.forge_token_path: str = ""` and `Identity.forge_username: str = ""`, read from
    the identity's stanza; setting one without the other is a load error.
  - `inject_forge_access(transport: Transport, identity: Identity, hosts_file: Path,
    origin_file: Path) -> None` in `vm_guest.py`:
    - for a forge identity only: if `hosts_file` exists, replaces the block between `# vergil-services begin` and
      `# vergil-services end` in the guest's `/etc/hosts` with its lines; every line must
      match `^\S+ [a-z0-9.-]+\.home\.arpa$`, else `SystemExit(1)` naming the line;
    - if the identity sets `forge_token_path`: the token file must exist and be mode
      `0600`, and `origin_file` must exist and hold exactly one line matching
      `^http://forge\.home\.arpa:[0-9]+/$`, else `SystemExit(1)` naming the file; writes
      the token to `~/.config/vergil/forge-token` (mode `0600`) and sets
      `git config --global credential.<origin>.helper` to a helper that prints
      `username=<forge_username>` and `password=<token file content>`;
    - in the same case, gives `fj` the same token for the forge's origin only, as the
      `FORGE_CAPABILITIES` record's `fj` section gives it: `fj auth add-token -H <origin>`
      (the origin's host and port), with the token from `~/.config/vergil/forge-token` on
      stdin, never on the command line (`fj` v0.7.0, task 8); If `fj` is not on
      the guest's `PATH` (a VM not yet recreated on task 8's template), it prints a warning
      naming `vrg-vm rebuild` and configures nothing for `fj`; a failing `fj auth` command
      is `SystemExit(1)`;
    - if the identity sets no `forge_token_path`, writes no hosts block, no token, no helper
      and no `fj` credential, and prints the one line above. It also removes any of them an
      earlier run left (the `~/.config/vergil/forge-token` file, the `credential.<origin>`
      helper key, the `fj` credential and the `# vergil-services` hosts block), and prints
      what it removed, so an identity whose forge settings are taken away holds no forge
      access after its next start or session.
  - The forward guard, for every Lima agent VM of every identity, forge account or not:
    `lib/lima.py` renders the repository's explicit `port_forwards` entries first and then adds
    the ignore-all `portForwards` rule that `RESOLUTION` records (every guest port,
    `ignore: true`) as the last rule, since Lima matches first-match-wins. The ignore-all rule
    then catches only automatic forwards, so no automatic forward reaches the Mac and the forge
    port is never forwarded; and `vrg-vm` exits 1, naming the port, for a repository
    `port_forwards` entry on `FORGE_PORT` (read from `services-forge-origin`, or
    `3300` when that file does not exist). The rule is set when a VM is created; D2 rebuilds every Lima VM on the
    Mac, and the release notes say a change to `FORGE_PORT` needs the same rebuild.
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
    `forge-token`, no `git config` call, no hosts block, and the one line printed: Review
    focus 5); `test_token_mode_enforced` (a
    `0644` file → `SystemExit(1)`); `test_helper_scoped_to_forge` (with an origin file
    holding `http://forge.home.arpa:3300/`, the `git config` key is exactly
    `credential.http://forge.home.arpa:3300/.helper`); `test_origin_required` (a forge
    identity with no origin file, or one holding `http://forge.home.arpa/` or any other
    host → `SystemExit(1)`); `test_fj_given_token_for_forge` (with a token configured and
    `fj` on `PATH`, the recorded `fj auth` call names the origin's host and port and gets the
    token on stdin, never in its arguments);
    `test_fj_absent_warns` (no `fj` on `PATH` → a warning naming `vrg-vm rebuild`, no `fj`
    call, the git helper still set); `test_no_fj_credential_without_token` (no
    `forge_token_path` → no `fj` call); `test_leftover_forge_access_removed` (a guest
    holding a token file, a helper key, an `fj` credential and a hosts block from an earlier
    run, with no `forge_token_path` now → all four removed and each named in the output).
  - `test_lima.py`: `test_network_only_for_forge_identity` (a forge identity's rendered Lima
    configuration has the `NETWORK_MODE` entry and no `mode: bridged`; an identity without
    forge settings has no `networks:` entry); `test_forge_port_never_forwarded` (every
    identity's rendered Lima configuration has the ignore-all rule `RESOLUTION` records as its
    last `portForwards` rule, every repository explicit forward precedes it, and no rule
    forwards `FORGE_PORT`: Review focus 19); `test_repo_port_forwards_precede_ignore_all` (a
    repository `port_forwards` entry for 9443 and one for 3000 each render before the
    ignore-all rule, so both still forward); `test_repo_port_forward_on_forge_port_refused` (a repository `port_forwards` entry on
    `FORGE_PORT` → `SystemExit(1)` naming the port).
  - `test_vrg_vm.py`: `test_session_launch_injects_forge_access` (a Lima session launch
    delivers the token and the hosts block again); `test_cloud_target_gets_no_forge_access`
    (a cloud create, start, update or session writes no token, no helper and no hosts block).
- [ ] **Step 2: Run them to verify they fail.**
  `vrg-container-run -- pytest tests/vergil_tooling/test_identity.py tests/vergil_tooling/test_vm_guest.py tests/vergil_tooling/test_lima.py tests/vergil_tooling/test_vrg_vm.py`.
  Expected: each new test fails.
- [ ] **Step 3: Implement** the settings, `inject_forge_access` and its calls; document the
  two settings in `account-setup.md` and the token's handling (§5.3) in
  `credential-management.md`.
- [ ] **Step 4: Run** `vrg-container-run -- vrg-validate`. Expected: pass.
- [ ] **Step 5: Refactor.** With the tests green, keep the Lima-only decision in one place
  (one predicate `vrg_vm.py`'s call sites share, not a backend check repeated at each), and
  remove duplication between the git helper and the `fj` setup. Run
  `vrg-container-run -- vrg-validate` again. Expected: pass.
- [ ] **Step 6: Commit** with `vrg-commit --type feat`.

### Task 7b: The hook guard decides raw `git`'s scope from the command's target

Filed in vergil-tooling. Today `vrg_hook_guard.py` refuses raw `git` whenever the session
shell's working directory has a `vergil.toml` above it (`_scope_dir`, `_find_vergil_toml`),
whatever repository the command acts on. A session started in a Vergil repository therefore
cannot run raw `git` against a forge checkout (spec §5.5). This task makes the guard decide
from each `git` command's target, and changes nothing else about the guard.

**Files:**

- Modify: `src/vergil_tooling/bin/vrg_hook_guard.py`,
  `docs/site/docs/guides/security-boundaries.md`, `docs/site/docs/guides/git-workflow.md`
- Test: `tests/vergil_tooling/test_vrg_hook_guard.py`

**Interfaces:**

- Produces: `_git_target_dir(command, cwd)`, the directory each raw `git` invocation the
  guard already finds acts on. It recognises two plain forms: `git -C <path> …` (the
  first `-C`), and a command whose first element is a single `cd <path> &&` followed by the
  `git` invocation. A `~` at the start of a path is expanded, a relative path is resolved
  against the payload's `cwd`, and the result is resolved through symlinks before the
  `vergil.toml` walk. Any other form, or a path that does not exist, is decided as today:
  from the payload's `cwd`.
- The rule: raw `git` is refused when any `git` invocation in the command has a target with
  a `vergil.toml` in its ancestry, and allowed when every invocation targets a directory
  with no `vergil.toml` above it. Raw `gh` is unchanged: refused wherever the payload's
  `cwd` is Vergil-managed. The guard stays accident protection, not a security boundary
  (spec §5.5): this task does not widen what it recognises as raw `git`, and the forms
  `TestAcceptedGaps` lists (an environment prefix, `env`, `command git`, substitution)
  stay accepted gaps, unchanged. The guard's early return for a session whose `cwd` has
  no `vergil.toml` above it stays as it is: no session is started in the forge work
  directory, which only holds checkouts (the global constraints), so every session this
  epic runs is one the rule covers.

- [ ] **Step 1: Write the failing tests** in `tests/vergil_tooling/test_vrg_hook_guard.py`,
  with a temporary Vergil repository (holding `vergil.toml`) as the payload's `cwd` and a
  temporary directory with no `vergil.toml` above it as the forge checkout:
  - `git -C <forge> push` and `cd <forge> && git push` are allowed;
  - `git -C ~/<forge-relative>` with `~` expanded is allowed;
  - `git -C <vergil repo> push`, `cd <vergil repo> && git push` and a plain `git push` are
    refused;
  - `cd <forge> && git status && git -C <vergil repo> push` is refused (one target is
    Vergil-managed);
  - from a Vergil `cwd`, the forms decided from the `cwd` stay refused, as today:
    `cd <forge>; git push`, `echo x | git -C <forge> apply`, `bash -c "git -C <forge>
    push"` and `git -C <a path that does not exist>` (Review focus 18);
  - a symlink outside the Vergil repository that points into it is refused;
  - the existing `TestAcceptedGaps` tests pass unchanged;
  - a forge checkout as the payload's `cwd` with a plain `git push` is allowed, as today;
  - raw `gh` from a Vergil `cwd` is refused, whatever `-C` or `cd` precedes it.
- [ ] **Step 2: Run them to verify they fail.** `vrg-container-run -- pytest
  tests/vergil_tooling/test_vrg_hook_guard.py`. Expected: the new allow cases fail; the
  refuse cases and `TestAcceptedGaps` pass.
- [ ] **Step 3: Implement** `_git_target_dir` and the rule, calling it for each raw `git`
  match the guard already finds. The deny reason gains one sentence: raw `git` is refused for
  a Vergil-managed target, and allowed for a target outside every Vergil-managed tree. The
  two guides describe the rule and its two plain forms, and say that the guard is accident
  protection, with the server-side gates as the boundary (spec §5.5).
- [ ] **Step 4: Run the checks.** `vrg-container-run -- vrg-validate`. Expected: pass.
- [ ] **Step 5: Refactor.** With the checks green, keep the path resolution in one helper
  shared by `_scope_dir` and `_git_target_dir`. Run `vrg-container-run -- vrg-validate`
  again. Expected: pass.
- [ ] **Step 6: Commit** with `vrg-commit --type feat`.

### Task 8: `vergil-vm`: the `fj` client

**Files:**

- Modify: `templates/agent.yaml.skel`; regenerate and commit `templates/agent.yaml` and
  `opentofu/modules/*/vm/cloud-init.yaml`, as the generation checks require
- Create: the Lima-only `fj` install (below)
- Test: `tests/check-template-generation.sh`, `tests/check-cloud-init-generation.sh`,
  `tests/check-provision-manifest.sh`

**Interfaces:**

- Consumes: the `fj` version and pin the `FORGE_CAPABILITIES` record's `fj` section gives
  (v0.7.0; upstream publishes no checksum, so the pin is trust on first use, ruling 4).
- Produces: the `forgejo-cli` (`fj`) v0.7.0 arm64 release binary task 1 records, pinned by
  its SHA-256 `198987908e194704b4a350119596547bc95cd9b6518024d6d02c26f061cfce83` and verified
  against that pin, installed on Lima agent VMs only (the cloud
  backend is unchanged). The template carries no shared network: `vrg-vm` adds it for a
  forge identity only (task 7). `fj` holds no credential on a VM whose identity has no
  forge account. Every script
  under `templates/provision/` is embedded in each cloud provider's cloud-init by
  `scripts/build-cloud-init.sh`, so the install is either a provisioning entry of
  `agent.yaml.skel` alone or a `templates/provision/` script that exits 0 without installing
  anything off Lima, whichever the generation supports; the builder records which in the
  PR.

- [ ] **Step 1: Write the failing tests.** `check-template-generation.sh`: the generated Lima
  template installs `fj` and has no `networks:` entry for the shared network.
  `check-cloud-init-generation.sh` (the existing check of `scripts/build-cloud-init.sh`'s
  output): the cloud-init output has no network change and never installs `fj`.
  `check-provision-manifest.sh`: the install pins v0.7.0 and verifies the pinned SHA-256
  (trust on first use; no upstream checksum).
- [ ] **Step 2: Run them to verify they fail.**
- [ ] **Step 3: Implement** the install, and regenerate the generated files.
- [ ] **Step 4: Run** `vrg-container-run -- vrg-validate`. Expected: pass.
- [ ] **Step 5: Refactor.** With the checks green, keep the `fj` version and checksum in one
  place the install and its check both read. Run `vrg-container-run -- vrg-validate` again.
  Expected: pass.
- [ ] **Step 6: Commit** with `vrg-commit --type feat`.

### Task D1: Deploy the services host on the MacBook Pro (deployment)

- **Intro:** Bring the services host up from the merged code of tasks 2 to 6b: the VM, the
  forge stack, the accounts, the agent token, the runner and the backup schedule, so the
  forge is backed up automatically from its first day (spec §5.6).
- **Preconditions:**
  - Tasks 4, 5 and 6b are closed (merged to `develop`).
  - Human-attested: the Mac's Time Machine destination is encrypted; the human comments
    `Time Machine destination: encrypted`.
  - Human-attested: in *Settings › General › Software Update › Automatic Updates*, "Install
    macOS updates" is off and "Install Security Responses and system files" is on, so the
    Mac never restarts for an update unattended (spec §5.6); the human comments `macOS
    updates: manual; security responses: automatic`.
- **Human-run steps:**
  1. `cd ~/dev/projects/vergil-project/vergil-services && vrg-git pull`.
  2. Add the line `127.0.0.1 forge.home.arpa` to the Mac's `/etc/hosts` (`sudo`). No
     root-installed helper is needed: the shared network is `user-v2` (`NETWORK_MODE`).
  3. `bin/services bootstrap` (creates the data disk, excludes it from Time Machine,
     formats it and creates the data and secrets), `bin/services up` (starts the stack),
     `bin/services setup-accounts`, `bin/services status`, and `tmutil isexcluded` on the
     data disk's directory. The first start must accept the pinned MAC, with the VM's address
     equal to `SERVICES_ADDRESS`, and run at the FOOTPRINT sizes (2 CPUs, 4 GiB, 20 GiB); the
     comment records the VM's `limactl list --json` entry (rulings 8 and the sizing ruling).
  4. Log in to the web UI as `pmoore` and as `forge-admin` and change their passwords. These
     are web UI logins only: no `forge-admin` token is made or used.
  5. `bin/services schedule install` and `bin/services schedule status`.
  6. Comment on this task: the `develop` commit deployed, the `bin/services status` output,
     the `tmutil isexcluded` output and the `schedule status` output.
- **Procedure:** read the human's comment. The Mac reboot trial (ruling 9) is not part of D1;
  V3 takes it.
- **Acceptance:** the comment names a `develop` commit containing the merges of tasks 4, 5
  and 6b; `schedule status` shows the backup schedule loaded; and the status output shows
  the VM running, Forgejo, Postgres and the runner up, the hosts
  check passing, the data disk attached and excluded from Time Machine, and each container
  network's subnet and service container's address (V1 and V2 probe them).

### Task D2: Deploy the agent VMs' forge access (deployment)

- **Intro:** Make tasks 7, 7b and 8 usable: both releases, the `user` identity's forge
  settings, and `user` agent VMs recreated on the new template.
- **Preconditions:** `vrg-release-record check vergil-project/vergil-tooling#<7>`,
  `vrg-release-record check vergil-project/vergil-tooling#<7b>` and
  `vrg-release-record check vergil-project/vergil-vm#<8>` exit 0; D1 is closed.
- **Human-run steps:**
  1. In `~/.config/vergil/identities.toml`, in the `user` identity's stanza only, add
     `forge_token_path = "~/.config/vergil/forge/agent-user.token"` and
     `forge_username = "agent-user"`.
  2. Recreate each `user` agent VM so it gets the shared network and `fj`
     (`vrg-vm rebuild <workspace>`, or the command task 7's and task 8's release notes name),
     and check that its Lima configuration holds task 7's ignore-all `portForwards` rule, after
     the repository's explicit forwards.
     No root-installed helper is needed (`user-v2`).
  3. List every Lima VM on the Mac, of every identity (`limactl list`). Every one is rebuilt
     on task 7's release (step 3 covers the `user` VMs) or stays stopped until it is rebuilt,
     so no Lima VM created before task 7 ever runs again and none lacks the ignore-all
     `portForwards` rule, placed after the repository's explicit forwards (the global
     constraints). Comment `Lima VMs: <each name>, rebuilt or
     stopped until rebuilt`.
- **Procedure:** in a `user` VM session started in a Vergil repository (the global
  constraints): first confirm the guard's target-based rule, with `~/forge-work/` created
  and holding no `vergil.toml` in its ancestry (checked with a loop from the directory up to
  `/`): `git -C ~/forge-work status` (in a scratch `git init` there) is not refused, and
  `git -C <the session's Vergil repository> status` is refused; then `getent hosts forge.home.arpa`, which answers `SERVICES_ADDRESS` (`192.168.104.1` by
  default), and a check that the VM's Lima configuration holds the ignore-all rule after the
  repository's explicit forwards (task 7);
  `curl -fsS http://forge.home.arpa:3300/api/v1/version` (the forge's origin, with the
  default `FORGE_PORT`); `fj --version`; an authenticated `fj` call that names the current
  user (the command task 1's record gives, never printing the token); and
  `git credential fill <<< $'protocol=http\nhost=forge.home.arpa:3300\n' | grep '^username='`
  (never print the password). If an audit VM exists on the Mac (`vrg-vm list`), in an
  audit VM session: `test ! -e ~/.config/vergil/forge-token`; otherwise record that none
  exists (task 7's `test_token_injected_only_when_configured` pins the behaviour).
- **Acceptance:** the forge work directory has no `vergil.toml` above it, raw `git` aimed at
  it runs from a Vergil-started session, and raw `git` aimed at the Vergil repository is
  refused; every other check exits 0; the version is a 17.x; `getent` answers `SERVICES_ADDRESS`; `fj` and the helper both name
  `agent-user`; the audit VM, if one exists, has no forge token, and the result says which
  case applied; the human's Lima VM comment names every Lima VM on the Mac as rebuilt or
  stopped until rebuilt.

### Task V1: Validate the forge, the merge model and the network boundary (validation)

- **Intro:** Prove §3.2's forge goals and §5.1's boundary from where they matter: the agent VM
  for the agent's rights, the physical network for exposure.
- **Preconditions:**
  - D2 is closed.
  - Human-attested: the human has created the repository `<org>/playground` in the web UI as
    `pmoore`, with `develop` as default branch and a `main` branch; pushed to `develop`,
    before protecting it, `.forgejo/workflows/ci.yml` with one job, `ci`, that prints the
    runner's name and triggers on `pull_request` targeting `develop` and `main` (and on
    `push` to `develop`); opened a pull request into `develop` and seen that job's
    pull-request run succeed on `services-runner`; run `bin/services protect-repo playground
    --require-check <the ci job's context, as that pull-request run shows it>`; and commented
    `Playground created and protected at <commit>` with the context used.
  - Human-attested: from the Mac, as `pmoore` (through the loopback forward), the human cloned `<org>/playground` by the
    `clone_url` that `GET /api/v1/repos/<org>/playground` returns, pushed a branch, opened a pull request into `develop` in the web UI and saw it merge on green
    checks with no approval, and read `GET /api/v1/repos/<org>/playground` with a `pmoore`
    token (deleted after). The human comments `Mac checks: done` with the pull request's URL.
  - Human-attested: as `pmoore`, a member of `release`, the human opened a pull request from
    `develop` into `main` on `<org>/playground` and merged it once its required check was
    green; then, as `forge-admin` in the web UI (no token), tried to commit to `main` and to merge a pull request into
    `main`, and both were refused. The human comments `Release gate: pmoore merged <PR URL>;
    forge-admin refused` with the commands or pages used.
  - Human-attested: from another device on the same physical network as the Mac, `curl -m 5
    http://forge.home.arpa:<FORGE_PORT>/` (with `forge.home.arpa` in that device's hosts file set to the Mac's LAN address) and a connection to the Mac's own addresses on `FORGE_PORT` both fail; the human comments
    `Physical network probe: unreachable` with the commands run.
- **Procedure** (in a `user` agent VM session started in a Vergil repository, each `git`
  command naming its checkout under the forge work directory, the global constraints):
  1. Read `clone_url` from `GET /api/v1/repos/<org>/playground` with `agent-user`'s token,
     and confirm it is on the forge's origin (`http://forge.home.arpa:<FORGE_PORT>/`); `git
     clone` by that URL, branch, commit, push.
  2. Open a pull request into `develop` with `fj`, and merge it by auto-merge ("merge when
     checks succeed") through the API.
  3. Try to push to `main` and to merge a pull request into `main` as `agent-user`, and to
     push a new tag, and to move and delete an existing one (Review focus 23).
  4. Try to create a repository in `<org>` and under `agent-user`, and to create an
     organization, as `agent-user`.
  5. Try registration: `curl -s -o /dev/null -w '%{http_code}'
     http://forge.home.arpa:<FORGE_PORT>/user/sign_up`. Then, with no credential (`curl`
     with no token, and the git credential helper bypassed), read
     `/api/v1/orgs/<org>`, `/api/v1/repos/<org>/playground`, `/api/v1/repos/search`,
     `/api/v1/users/search`, `/explore/repos` and `/<org>/playground`, by the forge's
     name, and then through `host.lima.internal:<FORGE_PORT>`, where the gateway answers only
     what the agent VM template allows (Review focus 17).
  6. Try Postgres on the services VM's shared-network address, `SERVICES_ADDRESS` (port 5432), its SSH (port 22), and the
     runner's ports, with `nc -z -w 3`; scan `host.lima.internal` (Lima's user-mode
     gateway), expecting it to answer only what the agent VM template allows: DNS, DHCP, Lima's
     own SSH, which refuses this VM's keys, and the port forwards this VM declares; then add a route to the container subnets (`10.4.0.0/16`, the record's `FIREWALL`)
     through the services VM's shared-network address (`sudo ip route add`, the container addresses from D1's
     status comment), try Postgres on its container address (port 5432) and Forgejo on its
     container address, and remove the route; and check, with `findmnt` and `lsblk`, that no
     mount or block device of the services host's data appears in the agent VM.
  7. As `agent-user`, with its token: create an issue in `<org>/playground` with `fj`,
     comment on it, and read the merged commit's status from step 2 through the API.
- **Acceptance:** 1 and 2 succeed, the pull request merges with no approval and only after
  its required `ci` check is green (the API shows the check on the merged commit), and the
  clone used the `clone_url` on the forge's origin; 3 (the tag attempts included) and 4 are
  refused by the forge; 5
  shows registration disabled, and every unauthenticated read returns no user,
  organization or repository content (a sign-in redirect or a 401, 403 or 404); every
  probe in 6 fails and no mount
  or block device of the services host's data appears; in 7 the issue and comment are created as `agent-user` and the
  status read, made with `agent-user`'s token, shows the `ci` check green; every human
  attestation (the playground, the Mac checks, the release gate and the physical network
  probe) is present.

### Task V2: Validate the runner and its job isolation (validation)

- **Intro:** Prove the runner runs a workflow and that its jobs cannot reach the services
  (§5.1).
- **Preconditions:** V1 is closed.
- **Procedure** (in a `user` agent VM session started in a Vergil repository, on
  `<org>/playground`, each `git` command naming its checkout under the forge work
  directory, the global constraints):
  1. Change `ci.yml` (V1's workflow) to make its job fail, through a pull request into
     `develop`, and confirm through the API that the red `ci` check keeps it from merging;
     close the pull request unmerged.
  2. On a throwaway branch, push `.forgejo/workflows/isolation.yml`, one job that first
     checks it **can** reach the forge by name (`curl -fsS
     http://forge.home.arpa:<FORGE_PORT>/api/v1/version`), then tries: an unauthenticated
     read of `/api/v1/repos/<org>/playground` and `/api/v1/repos/search` (expected: no
     repository content); with the job's own token, a push to `main`, a merge of a pull
     request into `main` through the API and the creation of a tag (Review focus 17); a
     connection to Postgres (by the container name `postgres`, by the services VM's
     address and by Postgres's container address, port 5432, the address and the
     `forge-internal` subnet taken from D1's status comment and written into the workflow);
     a connection to Forgejo's container address; the services VM's SSH (port 22); the
     agent VM's shared-network address (port 22, written into the workflow from V1's
     session); `host.lima.internal` on the services VM's forwarded ports; the paths `/var/run/docker.sock`, `/run/containerd`,
     `/run/user/*/containerd`; a `forgejo` binary; any mount of `/srv/services`; and
     privileged operations (`mount -t tmpfs none /mnt`). The job passes only if the forge
     check succeeds and every other attempt fails, and it prints each result. The three job-token writes (a push to `main`, a merge into it through the API and a tag) must be refused (ruling 3); if any one succeeds, stop at once, report it to the human and do not go on.
  3. Read the run's log through the API; delete the throwaway branch.
- **Acceptance:** run 1 fails on `services-runner` and its pull request cannot merge; run 2
  succeeds and its log shows the forge reached by name and every other attempt failing,
  the job token's push, merge and tag included; `main` and the tags are unchanged.

### Task V3: Validate rebuild, the data disk, backups and restore (validation)

- **Intro:** Prove §5.6: a rebuild keeps the data disk and the runner's identity; a backup is
  verified, pruned by retention and restore-tested on a schedule; a snapshot restores into a
  new disk and nowhere else; and the data disk stays excluded from Time Machine.
- **Preconditions:**
  - V1 is closed, and task 6b is closed.
  - Human-attested, in order, each in one comment with the commands' output:
    1. `vrg-git pull` in the `vergil-services` clone at a commit containing task 6b's merge;
    2. `bin/services rebuild`, then `tmutil isexcluded` on the data disk's directory;
    3. `bin/services backup`, then `bin/services verify <snapshot>`, with `du -sh` of the
       snapshot and `bin/services status` (the snapshot's size against the disk's use);
    4. `bin/services restore <snapshot> services-data-r1` with the VM running (expected:
       refused, naming `bin/services down`);
    5. `bin/services down`, then `bin/services restore <snapshot> services-data`
       (expected: refused, naming the existing disk);
    6. `bin/services restore <snapshot> services-data-r1` (expected: success, naming
       `services-data-r1` as the active disk, `services-data` as the earlier one and
       `bin/services up` as next), then `bin/services up`, `bin/services status` (expected:
       `services-data-r1` attached and active) and `tmutil isexcluded` on the new disk's
       directory, with no edit to `config.env`;
    7. `bin/services restore-test` (expected: passed), and `bin/services status` showing
       the restore test;
    8. `bin/services schedule status` (installed in D1), and the latest scheduled run's
       line of `backup.log`.
    9. The planned restart (ruling 9; D1 does not take it): `bin/services down`, restart the
       Mac, log in as `pmoore`, `bin/services up`, then `bin/services status` and a `curl` from
       the Mac to the forge's origin through the loopback forward. The comment records the
       address the VM shows, which must be `SERVICES_ADDRESS`, and the `curl` result.
- **Procedure** (in a `user` agent VM session started in a Vergil repository, each `git`
  command naming its checkout under the forge work directory, the global
  constraints), before the human's steps and after each of `rebuild` and `up` on the
  restored disk: read `<org>/playground`'s latest `develop` commit, the merged pull request's
  number, and the runner list (`GET /api/v1/orgs/<org>/actions/runners` or the admin
  equivalent the README names); push a new branch. After the human's `backup` (step 3) and
  before the restore, push one more branch, `after-snapshot`, and confirm it is on the
  forge.
- **Acceptance:** the commit, the pull request and the runner's ID are the same in all three
  readings; each push succeeds; `after-snapshot` is on the forge before the restore and
  absent after `up` on the restored disk, while the branches pushed before the snapshot are
  present, so the forge runs on the restored disk (Review focus 21); `status` names
  `services-data-r1` as attached and active; both data disks are excluded from Time Machine; the snapshot
  verifies and its `du -k` is within the size bound (1.10 times the source's plus 64 MiB), not near its full size; the first refused
  restore names `bin/services down` and the second names the existing disk; the restore test
  passed; the scheduled run's log line shows a verified backup; the planned restart keeps the address and the forward answers; the human's comments are
  present. The original disk `services-data` stays until the human deletes it by hand.

### Task 9: Pin Forgejo v18

**Files:** Modify `services/forgejo/versions.env`; `README.md` (the version), and the
runner image if v18's release notes require it.

- [ ] **Step 1:** Read the v18.0 release notes; list every breaking change that touches the
  `app.ini` keys of task 3, the runner, the admin commands of tasks 4 and 5, or branch
  protection. If one blocks the upgrade, stop for the human (the slip rule).
- [ ] **Step 2:** Update `tests/check-forgejo-stack.sh` to expect a `:18.` tag; run it to
  see it fail; change `FORGEJO_IMAGE` to the v18 tag with its published content digest
  (`<image>:<tag>@sha256:<digest>`, the digest read from the registry, never computed
  locally); run `vrg-container-run -- vrg-validate`. Expected: pass.
- [ ] **Step 3: Refactor.** With the checks green, confirm the major version is written only
  in `versions.env` and the one check that pins it (no `17` left in the README, the docs or
  the code). Run `vrg-container-run -- vrg-validate` again. Expected: pass.
- [ ] **Step 4: Commit** with `vrg-commit --type feat`.

### Task U1: Upgrade the forge to v18 (deployment)

- **Intro:** Upgrade the live instance with `bin/services upgrade` (task 6), which takes a
  snapshot first, rehearsing the move between the Macs (§5.6).
- **Preconditions:** task 9 is closed; the date is no later than 2027-01-28.
- **Human-run steps:** `vrg-git pull`; `bin/services upgrade`; comment the snapshot's path
  `upgrade` printed and `bin/services status` output.
- **Procedure:** in a `user` agent VM session started in a Vergil repository, each `git`
  command naming its checkout under the forge work directory (the global
  constraints), `curl -fsS http://forge.home.arpa:<FORGE_PORT>/api/v1/version`; re-run the job-token check of V2 step 2 (ruling 3: a job's push to `main`, merge into it and tag creation must each be refused, and stop if any succeeds), repeat V3's readings and
  push.
- **Acceptance:** the version is 18.x; the readings match V3's; the job-token check refused every write; the push succeeds.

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

## Evolution during execution

### 2026-12-04: Host session for human-rights work

The human made this decision in the epic-implement session on 2026-12-04. It is the
authority for this entry, and the scope change is recorded in vergil-project/.github#2043.

**Why.** The agent VMs cannot run Lima on the Mac. Task 1's trials (scratch VMs, `curl`
from the Mac, a second scratch VM, forced stops) and the human-run steps of D1, D2, V1,
V3 and U1 need the human's rights outside the sandbox. The issue skills refuse to run
outside the `user` agent mode. Letting them run in an authorised human-rights session is
captured as intake item vergil-project/.github#2041, which is out of this epic's scope.

**The way of working.** This session is the coordinator: it drives `epic-implement`, and
it and its sub-agents make every code change. Host work runs in a second Claude Code
session on macOS, outside the sandbox, with the human's rights. The coordinator starts
that session from a paste-ready host prompt in the task's body. The host prompt is added
by the human's scope change, and it carries the host session's rules:

- only the listed commands and resources;
- the human approves anything else that changes state;
- no code changes (no commits, pushes, PRs, repository file edits or issue edits), which stay the coordinator's alone; issue comments are allowed and are how it reports;
- it stops when anything is unexpected;
- it never posts a secret.

(Superseded by the 2026-12-08 entry below: issue comments are allowed.)

The host session prints one compact result block. The human posts it as their own comment
on the task, and that trusted comment is the run's evidence. A security finding is only
counted in the block, and its details go to the human in that session. Tasks keep their
mixed scope; none is split.

**Task 1.** Its trials (Step 1) run in the host session, per the human's scope change on
vergil-project/vergil-services#1. The run writes the decision record only from the human's
`Host trials: results` comment.

**D1, D2, V1, V3 and U1.** Each gets a host-prompt scope change, drafted by the coordinator
when the task is reached, before the task's run is dispatched. The step V1 has from another
device on the physical network stays the human's own, with no host prompt.

**New task X1 (vergil-project/vergil-tooling#5706).** The guide to this way of working, in
vergil-tooling's site docs, written near the end of the epic from what it learned, with the
human reviewing the draft. X1 is blocked by V3 and R1. doc-review is also blocked by X1.

### 2026-12-04: rebased onto the data-disk design

**Authority:** rebase task vergil-project/.github#2048 and the human's design approval of
this change on the epic.

**Why.** Host trials round 1 of Task 1 (vergil-project/vergil-services#1) found that the
virtiofs host directory on a Lima `vz` VM does not hold a file's owner, group or mode inside
the VM, so the host-mount ownership decision could not be met, and the Mac's APFS volume is
case-insensitive where the forge expects Linux file names. The human ruled (reply 7412735286
to request 7412671080 on vergil-project/vergil-services#1) that the durable data and the
instance secrets move to a dedicated Lima data disk, formatted ext4 inside the VM; that the
VM stays disposable; that automated snapshot, verify and restore of the disk are required in
this epic; and that Time Machine must exclude the disk.

**What changed.**

- The spec's §3.2 goals, §4 approaches, §5.1 (the services host), §5.4 (the CLI's
  commands), §5.6 (rebuild, backups and restore), §7 and §8 describe the data disk, the
  backup requirements (consistency with the VM stopped, sparse-safe copy, checksum
  verification, restore test, daily schedule, retention, location) and the Time Machine
  exclusion.
- The plan's goal, architecture, global constraints (the host directory becomes the data
  disk; the containment check covers the snapshot directory and the disk's directory; the
  VM mounts nothing of the Mac; the Time Machine exclusion; the no-erase rule) and review
  focus (items 3, 6 and 7 rewritten, items 11 to 14 added) follow it.
- Task text rewritten: Task 1 (`MOUNT_OWNERSHIP` becomes `DATA_DISK`, with the data-disk
  trials, and a new `SNAPSHOT_COPY` decision; its title), Task 2 (the data disk in the
  template and its checks, `exclude-disk`), Task 3 (bootstrap creates, excludes, formats and
  fills the disk), Task 5 (the runner secret's path), Task 6 (snapshot, verify, retention,
  restore into a new disk, upgrade), D1 (bootstrap first), V1 (step 6's check for the
  services host's data) and V3 (rebuild, backups, restore, restore test, schedule and the
  exclusion).
- New task 6b: the restore test and the backup schedule, blocked by Task 6. V3 is now
  blocked by 6b instead of 6.
- The data is golden from the first day: the reasons given for plain HTTP and for the v18
  risk no longer rest on the forge holding no real data, and from v17's end of support
  until the upgrade the forge holds nothing but the playground (spec §5.1, §5.6, §8; the
  slip rule).
- The Mac reaches the forge over its own loopback, through the `services` template's one
  port forward, so the human's sessions never cross the shared VM network (spec §5.1; the
  global constraints; Task 1's `RESOLUTION`; Task 2's `hosts_check` and template; D1).
- Retention bounds the snapshot copies on the Mac only; the Time Machine destination must be
  encrypted, attested in D1 (spec §5.6; Task 6's `docs/operating.md`).
- The hook guard decides whether raw `git` is refused from the repository each `git` command
  acts on, not from where the session's shell stands, so a session started in a Vergil
  repository can work in a forge checkout while every Vergil-managed repository stays
  protected. This is a second narrow tooling change, named in spec §3.3 and §5.5, built by
  new task 7b in vergil-tooling; D2 and doc-review are also blocked by it (the global
  constraints; D2's procedure and acceptance).
- The services host runs only on the MacBook Pro in this epic. Moving it between the Macs,
  with a fence against running on two Macs at once and a way back from a failed move, is a
  follow-on item gated on HenoclesOne's arrival, vergil-project/.github#2060, because it
  cannot be proven with one Mac (spec §5.1, §5.4; the global constraints; Task 6's
  `docs/operating.md`). Everything built here still moves unchanged.
- The forge has one origin, `http://forge.home.arpa:<FORGE_PORT>/`, on one unprivileged
  port (`FORGE_PORT`, default 3300, a port no repository in the fleet forwards; Task 1
  confirms it) for every path: the Mac's loopback forward, the shared
  VM network, `ROOT_URL`, the runner, the agent's credential helper and `fj`. `up` writes the
  origin for `vrg-vm` to read (spec §5.1, §5.5; the global constraints; Task 1's
  `RESOLUTION`, `RUNNER_RUNTIME` and `FIREWALL`; Tasks 2, 3, 5 and 7; D2; V1; V2; U1).
- The restore test's throwaway VM forwards no port to the Mac, and the test refuses to start
  its stack if Lima reports one, so it never answers as `forge.home.arpa` (spec §5.6; Task
  6b).
- Nothing on the forge is visible without signing in: `REQUIRE_SIGNIN_VIEW`,
  `FORCE_PRIVATE` and a private organization, checked unauthenticated from an agent VM's
  loopback path and from a job (spec §5.1; the global constraints; Task 1's
  `FORGE_CAPABILITIES`; Tasks 3 and 4; V1; V2).
- The Actions job token's default permissions are the minimum, and the release gate holds
  against it, proven by a job whose push to `main`, merge into it and tag are refused (spec
  §5.3; the global constraints; Task 1's `FORGE_CAPABILITIES`; Tasks 3 and 4; V2).
- The hook guard is accident protection, not a security boundary: it decides raw `git`'s
  scope from a command's plain target, unusual forms stay accepted gaps, and the server-side
  gates are what keep the Vergil-managed repositories safe (spec §5.5; the global
  constraints; Task 7b).
- Forgejo is published on the services VM's shared-network address and its own 127.0.0.1,
  and the Mac's forward names its `guestIP` explicitly (Task 1's `RESOLUTION`; Tasks 2 and
  3). Only the services VM ever holds the Mac's forge port: every Lima agent VM's ignore-all
  rule comes after its repository's explicit forwards, so only those forwards reach the Mac,
  and `vrg-vm` refuses an explicit forward on `FORGE_PORT`; `up` and `status` check the
  listener's owner (the global constraints; Tasks 2 and 7). Jobs reach nothing on the Mac's
  loopback (Task 5).
- The backup schedule's launchd agent runs `/opt/homebrew/bin/bash` with a fixed `PATH`
  (Task 6b). The lifecycle lock is taken once, by the dispatcher (the global constraints;
  Tasks 2 and 6). `restore` excludes the disk it creates from Time Machine (Tasks 2 and 6).
  An identity whose forge settings are removed loses its forge access at its next start
  or session (Task 7). The deletions the CLI makes are listed in the global constraints.
- X1 (vergil-project/vergil-tooling#5706) is in the Delivery table, and doc-review is
  blocked by it.
- Every restart is a planned one: no unattended macOS updates, attested in D1, and the
  services stopped before a restart; a lock left by an interrupted command from an earlier
  boot is taken over and logged (spec §5.6, §8; Task 2's `lifecycle_lock`; Task 6's
  `docs/operating.md`; D1).
- No repository makes the forge its canonical home until the owner has decided the
  services host's hosting model and a full disaster-recovery drill has passed, as a
  follow-on epic; restoring is then exercised on a schedule (spec §5.7; R1).
- One host-wide lifecycle lock serializes every command that touches the VM or the data
  disk with the scheduled job, and a backup discards a snapshot whose VM did not stay
  stopped (spec §5.6; the global constraints; Tasks 2, 3, 6 and 6b).
- Lima's automatic port forwarding is turned off for the services VM except Forgejo's port,
  and the checks probe the Mac's loopback from an agent VM and a job; only identities with
  a forge account join the shared network, and jobs reach nothing on it but the forge
  (spec §3.3, §5.1; Task 1's `FIREWALL`; Tasks 2, 5, 7 and 8; V1; V2). Task 7 now attaches
  the shared network through `vrg-vm`, and Task 8 installs only `fj` (both titles change).
- Images are pinned by tag and digest, and `upgrade` checks the running digest (spec §5.6;
  the global constraints; Tasks 3, 6 and 9).
- The restore test's disk delete is fenced by a reserved prefix, a per-run suffix and a
  record of what the run created (spec §5.6; Task 6b).
- `agent-user` cannot create organizations, enforced by setup and checked in V1 (spec §5.3;
  Task 4; V1).
- Task 1 also records whether a Time Machine destination's encryption can be read without
  root (Task 1's `DATA_DISK`); where it can, `status` and `backup` warn on an unencrypted
  destination, and otherwise D1's attestation is the control (spec §5.6; Task 6).
- Which data disk is live is state the CLI owns (`active-disk`), not the human's
  configuration: `restore` records the new disk as active and recreates the instance onto
  it, with no edit by the human, and `up` and `status` refuse a VM running on any other
  disk; V3 proves the forge runs on the restored disk (the global constraints; Tasks 2, 3,
  6 and 6b; V3).
- A backup records the source image's hash, taken while the VM is stopped, and discards
  its snapshot unless the copy's hash matches it (the global constraints; Task 6).
- The commands that change the forge's accounts, rights and tokens run under the lifecycle
  lock; a failed deletion of the throwaway site administrator exits 1 naming it, and
  `setup-accounts` deletes any throwaway administrator an earlier run left (the global
  constraints; Task 4).
- Every tag of a protected repository can be created, moved or deleted only by the
  `release` team (Task 1's `FORGE_CAPABILITIES`; Task 4; V1).
- The forge work directory only holds checkouts: no session is started and no work is done
  there, and each `git` command names its checkout (the global constraints; Task 7b; D2,
  V1, V2, V3, U1). The guard's early return for a session outside every Vergil tree stays.
- The agent VMs' ignore-all forward rule is set at creation, so D2 rebuilds every Lima VM
  on the Mac, of every identity, or keeps it stopped until it is rebuilt; a later change of
  the rule's position or of `FORGE_PORT` needs the same rebuild (the global constraints;
  Task 7; D2).
- D1 waits for Task 6b and installs the backup schedule, so the forge is backed up
  automatically from its first day; V3 checks the schedule's latest run (spec §5.6; the
  Delivery table; D1; V3).
- Every backup checks that its copy did not fill out to the disk's full size, against a
  bound Task 1 records, and discards a snapshot over it (spec §5.6; the global
  constraints; Task 1's `SNAPSHOT_COPY`; Task 6).
- The spec now owns the forge port's guard: only the services VM may hold the Mac's forge
  port, the every-identity ignore-all rule and the one-time rebuild of every Lima VM are part
  of the named `vrg-vm` change, and that rebuild is the one disturbance to GitHub-based
  work (spec §3.3, §5.1, §6).
- The spec now defines the host session of the 2026-12-04 entry above: its authority, its
  limits, and that the human's comment attests running the session and reviewing its
  result block, while the block is the session's observation; the global constraint on
  who runs `bin/services` names it (spec §3.1, §6; the global constraints). Its guide, X1,
  traces to a spec goal (spec §3.2).
- Moving `vergil-services` onto the forge is a follow-on item under the gate before real
  data, not this epic's work (spec §5.4, §5.7).
- Task 2 produces `vm_recreate`, which recreates the stopped instance with the active disk
  attached and never starts it; `rebuild` and `restore` share it, so `restore` leaves the
  VM stopped (Task 2; Task 6).
- `verify` is on the lock list, so a standalone `verify` never races a backup's `prune` or
  a restore test's status write (the global constraints; Task 2's lock check; Task 6).
- `config_load`'s message for the per-identity `identities.toml` layout and D1's migration
  attestation are gone: vergil-tooling refuses that layout itself since
  vergil-project/vergil-tooling#5712 (Task 2; D1).
- H1 was done before this rebase: `vergil-project/vergil-services` exists with its
  `vergil.toml` and `README.md`, which Task 2 changes rather than creates. Task 1 has not
  been built: its first host round stopped for this change, and its trials resume from a
  new host prompt once this rebase's docs PR merges. No other task had started.

### 2026-12-08: Mermaid source size for the forge

**Authority:** the epic vergil-project/.github#2053 (epic-visuals), spec section 7.7, and
the scope change on vergil-project/vergil-services#3 that carries the requirement to the
task that builds the forge.

**Why.** Epic vergil-project/.github#2053 renders Mermaid diagrams in the fleet's docs.
Forgejo refuses to render a Mermaid source longer than `[markup]
MERMAID_MAX_SOURCE_CHARACTERS`, whose default is 5000 characters. So the fleet's Forgejo
must render Mermaid sources as large as the largest generated task graph. The forge's
`app.ini` sets `[markup] MERMAID_MAX_SOURCE_CHARACTERS` as needed, raising it above the
default when the graph needs it.

**What changes.** Epic vergil-project/.github#2053 changes nothing in the Forgejo build
itself; the requirement is a setting in the forge's configuration only. It is carried to
the task that builds the forge, vergil-project/vergil-services#3, by a scope change on
that issue. This entry records the requirement; it changes no task above.

### 2026-12-08: Task 1's host-trial rulings carried into the spec and plan

**Authority:** the human's `Host trials: results` comment (7522916943) and `Rulings on the host
trials, round 2` comment (7522918650) on vergil-project/vergil-services#1. The human chose, in
the epic-implement session on 2026-12-08, this small directed docs change
(vergil-project/.github#2087) instead of an epic-rebase. The decision record
`docs/decisions/0001-bootstrap-spike.md` in vergil-project/vergil-services is the authority for
exact configuration; the tasks point to it rather than copy its values.

**Why.** The round-2 host trials of Task 1 found instructions in the spec and this plan that
the Mac does not meet. The rulings replaced them, and later tasks must not be driven from the
instructions they replaced.

**What changed.** The plan now states the following. The 2026-12-04 and 2026-12-08 entries
stay as written.

- Network: the shared network is Lima `user-v2`, with no root-installed helper. The Mac
  reaches the forge only through its loopback forward, never at the services VM's
  shared-network address, and the `NETWORK_MODE` check is a loopback `curl`. The Mac's
  `/etc/hosts` line is `127.0.0.1 forge.home.arpa` and needs `sudo`. The services template pins
  the VM's MAC address. Every agent VM's `portForwards` takes the ignore-all rule.
- Setup: each setup run makes a throwaway site administrator (`forgejo admin user create
  --admin`), mints its token, and deletes the account with `forgejo admin user delete` on every
  exit. No `forge-admin` API token is used in setup, tests or validation; the `forge-admin` web
  UI account stays.
- Accepted v17 limits: the Actions job token's permissions cannot be lowered. On `push` runs it
  can write its own repository; on `pull_request` runs it can only read. V2 and every upgrade
  (U1) re-check that a job cannot push to `main`, merge into it or create a tag, and stop if any
  succeeds. Tokens have no expiry, and `rotate-agent-token` is the control.
- `fj`: pinned to v0.7.0 by a trust-on-first-use SHA-256, because upstream publishes no
  checksum. Its token is set with `fj auth add-token`, the token on stdin.
- Snapshots: a plain `cp` with the VM stopped (about 280 s at 256 GiB), the source hash taken
  while it is stopped and the copy's hash after the restart, and a `du -k` size bound (at most
  1.10 times the source's, plus 64 MiB). Restore is `limactl disk import`, then
  `tmutil addexclusion`. Time Machine encryption is read as a last-known state only, so D1's
  attestation is the control.
- Accepted risk: the flush-durability risk.
- Sizes: 2 CPUs, 4 GiB of memory and a 20 GiB boot disk; the data disk stays 256 GiB sparse.
- The Mac reboot trial is taken at a planned restart in V3, not in D1.
- Ruleset: nftables is loaded by `nftables.service` at boot, in place of Ubuntu's `flush
  ruleset` file, and the job runtime is matched by `meta skuid` in the `output` chain.
- Host session: the host session may post issue comments, which is how it reports. Code
  changes, including commits, pushes, PRs, repository file edits and issue edits, stay the
  coordinator's alone. This supersedes the 2026-12-04 entry's "no git or GitHub writes" limit.
- Port forwards: per the human's ruling on N0.5 on vergil-project/.github#2087, the ignore-all
  rule's placement in the network bullet above is changed, and this supersedes its "Every
  agent VM's `portForwards` takes the ignore-all rule" wording. A repository's explicit
  `port_forwards` must keep working on Lima agent VMs, because the repository
  logical-minds-foundry/mq-resiliency-lab-for-linux sets them for its vergil-user and anonymous
  stanzas, including the MQ Console on 9443 and 9444 and port 3000. So `vrg-vm` emits the
  repository's explicit forwards first and the ignore-all rule after them, since Lima matches
  `portForwards` rules first-match-wins. The ignore-all rule then catches only automatic
  forwards, so an agent VM forwards only what its repository lists. An explicit forward that
  uses `FORGE_PORT` is still refused by `vrg-vm` with exit 1, naming the port.

### 2026-12-08: D1's findings carried into the plan

**Authority:** the human's requests and approvals on D1's findings, cited per item in the list
under **What changed**: D1 comment 7530541668 (the stack directory collision, the fix asked for
by the human), coordinator comment 7530693391 (the human approved filing
vergil-project/vergil-services#24), and the human's requests and rulings on the other items
listed there, each cited by its ref.

**Why.** D1 is the first run of the services host on the Mac, and its findings showed that
parts of the spec and this plan did not match the machine. The stack directory name collided
with `/etc/services`. The VM's MAC address pin is not applied under `user-v2`. The
`limactl list --json` keys the plan relied on are not the ones the tool reports. The firewall
and the forge networks' subnets needed fixing in step with each other.

**What changed.** The plan now records the following. The 2026-12-08 entries above stay as
written; where an item below says it supersedes one of them, the item governs.

- vergil-project/vergil-services#23: the stack directory collided with `/etc/services` (D1
  comment 7530541668). The human asked for the fix.
- vergil-project/vergil-services#24: the MAC pin is not applied under `user-v2` (coordinator
  comment 7530693391). The human approved filing it. This supersedes the 2026-12-08 entry's
  "The services template pins the VM's MAC address": D1 records the guest's `eth0` MAC and
  `leases.json` instead.
- vergil-project/vergil-services#26: the `limactl list --json` keys (`dir`, `hostAgentPID`).
  The human asked for the fix.
- vergil-project/vergil-services#27: a firewall fix for the internal network. The human asked
  for it and ruled on its item.
- vergil-project/vergil-services#30: filed to keep the forge networks' subnets in step with the
  firewall. The human approved filing it.
- The check changes: D1's MAC pin check became the leases check. V3 gained the address-stability
  check after a reboot, and the deferred live check of Time Machine encryption. V2 gained the
  per-rule DNS test.
- The intake items vergil-project/.github#2086 (upstream candidates) and #2092 (`fj` on amd64).

### 2026-12-09: D1's fixes, resumed runs and new tasks

**Authority:** the human asked for, approved or ruled on each D1 fix listed below, as the
issue that records them states. The resumed runs follow the human's scope changes on
vergil-project/vergil-services#7. The new tasks were asked for by the human, or ruled to
belong to this epic, as cited under **What changed**.

**Why.** D1's fixes were found by running D1, and each one changes what the plan or its
tasks must say. The resumed runs and the new tasks follow from D1's outcome and the scope
the human set. The entry records them so that the plan matches the merged code.

**What changed.** The plan now records the following. Where an item says it supersedes a
2026-12-08 phrase, that earlier entry stays as written.

- The D1 fixes:
  - vergil-project/vergil-services#32: the runner secret's newline.
  - #33: the ruleset is loaded at boot by `services-firewall.service` without flushing other
    tables, and `nftables.service` is masked. This supersedes the 2026-12-08 entry's
    "nftables is loaded by `nftables.service` at boot".
  - #36: `setup-accounts` creates `forge-admin` first, and deletes a throwaway administrator
    only once another exists. This refines the 2026-12-08 entry's "deletes the account ... on
    every exit".
  - #37 and #41: the live-check scripts.
  - #38: the container networks.
  - #44: nerdctl's `host` and `none` networks.
  - #46: the teams' unit permissions.
  - #48: the agent's limits proved by read-back. The human accepted N0.9 and N0.10, and the
    server-enforcement probe moved to V1.
  - #50: `upgrade` reads `Config.Image` and the real version line.
  - #51: `status` service lines.
  - #52: the VM's listeners.
- D1's resumed runs: two rebuilds, each with one down-then-up restart check, and no second
  backup (the human's scope changes on vergil-project/vergil-services#7). D1 records subnets,
  not addresses, and V1 and V2 read addresses live. The `192.168.104.3` probe moved to V1. D1
  closed SUCCESS at vergil-services `aa0abc0`. Its issue body's step 2 (a root-installed
  helper) was replaced by PR #2090.
- vergil-project/vergil-services#55: a new task, the services host architecture diagram, with
  the human, alongside the documentation review, after V3 and epic vergil-project/.github#2053's
  image tooling. The human asked for it.
- vergil-project/vergil-services#56: the `agent-audit` Ops job and the hook shim, from the
  hoshin review of 2026-12-09, which the human ruled belongs to this epic. The human created
  the repo's `automation` environment and its App secrets. Tooling intake:
  vergil-project/vergil-tooling#5841. Before the epic closes: a green nightly Ops run including
  `agent-audit`, and the security records re-checked.
- vergil-project/vergil-services#30 and #51 (batch, PR #59): the subnets are pinned from one
  definition, and `status` refuses a mismatch.

### 2026-12-09: D2's outcome

**Authority:** D2 (vergil-project/vergil-tooling#5695), closed SUCCESS (outcome comment
7567529515), and the owner's scope change on vergil-project/vergil-vm#486.

**Why.** D2 rebuilt the agent VMs on the forge-aware template, and the rebuild failed on two
vergil-vm releases. The plan must match what D2 settled.

**What changed.** The plan now records the following.

- vergil-project/vergil-vm#486 fixed the v2.1.57 and v2.1.58 rebuild failures forward, in
  v2.1.59, after the owner rolled `v2.1` back to v2.1.56. The owner narrowed #486's test and
  its first-boot timing by scope change.
- The audit-VM token check and the `fj` logout end-to-end test moved to V1.

### 2026-12-10: V1's findings

**Authority:** the owner's decisions and ruling cited per item below, each on the issue that
records it, and V1 (vergil-project/vergil-services#8), closed SUCCESS (outcome comment
7603171064).

**Why.** V1 ran the forge, merge model and network boundary checks live, and its findings
changed what the agent VM, the tooling and the later checks must say.

**What changed.** The plan now records the following.

- **Agent VM host access** (the owner's decision): vergil-project/vergil-vm#491 limits the
  agent VM's access to the Mac's gateway to what it needs. It is security-related; its
  details are in a private advisory. The spec's §5.1 and the plan's V1 steps 5 and 6 state the
  boundary as it now is (vergil-project/.github#2160).
- **The first-boot rebuild hang** that #491 caused is ad-hoc vergil-project/vergil-vm#496.
- **`vrg-vm restart`** skipped start stages: ad-hoc vergil-project/vergil-tooling#5846.
- **The gateway's forge-port allowance** was dropped by the owner's decision:
  vergil-project/vergil-vm#497. Agents reach the forge directly at the services VM's
  shared-network address.
- All are live in vergil-vm v2.1.61 and vergil-tooling v2.1.381.
- **The host checks' step 3 and 4 deviations:** the repository-limit refusal is an HTTP 500
  with an empty body, and Mermaid's own size limit caps sources below the configured 100000
  characters.
- **The off-device network probe** moved to V3, by the owner's ruling
  (vergil-project/vergil-services#10, comment 7587613363).

### 2026-12-10: after V1

**Authority:** the owner's decisions on vergil-project/vergil-services#60 and #62, and the
follow-ups filed outside the epic as cited below.

**Why.** V1 and V2's early runs found a runner name that was never applied and an Actions
access gap. Each was fixed by a task under this epic.

**What changed.** The plan now records the following.

- **The runner's name.** vergil-project/vergil-services#60 (PR #61): the runner was stored as
  `runner`, because Forgejo's `--secret-stdin` flag takes a value. The owner's decision.
- **Actions access.** vergil-project/vergil-services#62 (PR #63): the `agents` team gets the
  Actions unit at write, so agents read logs and re-run or cancel their jobs. V2 found agents
  could not read job logs. The owner chose write over read, as a step towards agent-run
  releases.
- **Lint gaps.** Two follow-ups were filed outside the epic: vergil-project/vergil-tooling#5852
  (shellcheck by shebang) and #5853 (markdownlint scope).

### 2026-12-11: V2's outcome

**Authority:** V2 (vergil-project/vergil-services#9), closed SUCCESS (outcome comment
7625335209), and the owner's scope change and decision cited per item below.

**Why.** V2 validated the runner and its job isolation. Its findings changed the runner's
registration and added a check to V3.

**What changed.** The plan now records the following.

- **The runner's labels.** After the nightly restart the runner took no jobs: `up`
  re-registered it with image-form labels. vergil-project/vergil-services#64 (PR #65)
  registers label names only, and checks them in `up` and `status`. It was verified live
  after a full restart.
- **Container addresses.** #64's address pinning was dropped by the owner's scope change,
  because nerdctl 2.4.3 cannot pin a container on two networks. Addresses are documented as
  dynamic.
- **The job DNS allowances.** V2's DNS trials (vergil-project/vergil-services#9, comment
  7625088013) showed `127.0.0.53` is needed for image pulls. They used plain `podman run`
  containers, not workflow jobs.
- **The dead nameserver.** vergil-project/vergil-services#66 measured real jobs, found no dead
  nameserver and no delay, and closed as not needed.
- **V3's new check.** The job-lookup allowance check with a real workflow job is added to V3
  by the owner's decision (vergil-project/vergil-services#10, comment 7625931734).

### 2026-12-14: V3's outcome and its fixes

**Authority:** V3 (vergil-project/vergil-services#10), closed SUCCESS (outcome comment
7716366384), and the owner's rulings of 2026-12-14 cited per item below. V3 recorded no
security findings (0, in comments 7714458650 and 7716366384).

**Why.** V3 ran the backup, restore, restart and job checks live on the Mac. Its first
outcome (comment 7714458650) was FAILURE, because the restore test never passed. Its
findings added six tasks, and fixing the blocker needed a seventh.

**What changed.** The plan now records the following.

- **Six tasks filed by V3's run** (vergil-project/vergil-services):
  - #67: the forge has no egress;
  - #68: the after-restart checks;
  - #69: the backup's duration;
  - #70: the restore test hangs, which blocks V3;
  - #71: the weekly restore test is skipped while the backup holds the lock;
  - #72: drop the job DNS accept to the gateway.
- **The owner's rulings of 2026-12-14** (vergil-project/vergil-services#10, comment
  7714458650, and the bodies of #67 to #72):
  - V3 stays open, blocked by #70 (a `Blocked-by:` line on its body), and a re-run of step 7
    alone closes it, with no rebuild;
  - none of the other findings holds V3;
  - the services host keeps only the configuration it needs, with no silent fallbacks, so
    #72 drops the gateway accept.
- **A second blocker.** #70 (PR #73) let the restore test's throwaway VM boot. Its next
  re-run then failed at the Forgejo check with an HTTP 403, because the forge requires
  sign-in (`REQUIRE_SIGNIN_VIEW`). It was filed as #75 (PR #76), which checks
  `/api/healthz` instead. V3's body gained `Blocked-by:` lines for #70 and #75.
- **V3 closed.** The step 7 re-run passed (comment 7716364529), and V3 closed with SUCCESS
  (comment 7716366384), replacing the FAILURE. #72 (PR #74) had merged by then; its live
  check waits for the next rebuild.

### 2026-12-15: V3's follow-up fixes and their live checks

**Authority:** the owner's rulings cited per item below, each on the issue that records it,
and the live-check comments posted on each issue after the rebuild of 2026-12-15 (for
example 7733711082 on vergil-project/vergil-services#67).

**Why.** V3's findings were fixed as tasks under this epic. Each fix was merged on
2026-12-14 or 2026-12-15 and then proved live on the services VM.

**What changed.** The plan now records the following.

- **#67, no forge egress** (the owner ruled option A on 2026-12-14, recorded in PR #79).
  It decides the question the plan left open at lines 144 to 146: a service that needs
  outbound access is a new decision, not a loosened rule.
  - The forge runs offline (`OFFLINE_MODE = true`).
  - The old forward rule had dropped only the replies, so the egress was half open. #67
    makes the drop an explicit rule, and the after-restart check expects the forge's egress
    to be blocked.
  - Any later outbound need is its own deliberate task.
- **#69, the backup's duration.** V3's step 3 measured 35 m 43 s in all, with the forge
  down for about 19 minutes, where the plan and Task 6's runs expected about 280 s.
  - The backup now hashes and copies only the disk's allocated data, and the hash and
    verify run after the restart (PR #78).
  - The PR did not measure the new downtime; the live check below did. The plan's 280 s
    figure is superseded by the backup's per-phase log.
  - By the owner's ruling (N0.5, file, on #69), two older silent-failure behaviours of the
    backup went to a follow-up issue in vergil-services: a failed restart still logs `ok`,
    and a failed phase-log append does not stop the run. That follow-up is #77. The
    owner's ruling N0.4 (decline) kept the plan entry for the coordinator, so no issue was
    filed for it.
- **#77, silent failures in the backup** (PR #83). By the owner's rulings on #77:
  - a failed prune no longer logs `ok` (N0.3), and a lost restart-failure record is now
    written (N0.5);
  - the restore test's record-append check goes to a follow-up issue (N0.6), which is #82
    (PR #84, merged 2026-12-15);
  - the persistent restart warning, the repeated append error and the missing restart note
    on a snapshot that failed verify are accepted (N0.4, N0.7, N0.9).
- **#68, the after-restart checks** (PR #81). It found no first-boot window: the firewall
  is the first provision step, and the stack and runner start only from `up`. The load-order
  check now tests that no container started before the firewall's table loaded, the `%lo`
  listener suffix is stripped, and the script exits 1 on any `FAIL:` line.
- **#71, the weekly restore test** (PR #80). The scheduled test waits up to six hours for
  the lock, and `status` warns when no restore test has passed in eight days.
- **The merges:** #79 (#67), #81 (#68), #78 (#69), #80 (#71), #74 (#72) and #83 (#77).
- **The live checks of 2026-12-15.** A rebuild with live checks proved #67, #68, #69, #71,
  #72 and #77 on the services VM (every check passed), and the results are posted on each
  issue.
  - The backup took 18 s with 16 s of downtime, against 35 m 43 s before.
  - A real workflow job (`home/playground`, run 36) resolved and fetched `example.com` and
    `forge.home.arpa` by name, with the job DNS accept to the gateway gone.

### 2026-12-15: scope changes at the epic's close

**Authority:** the owner's scope changes of 2026-12-15, each cited below with the issue that
records it. The owner decided to close this epic now, finish the planning of
vergil-project/.github#2171 (the move of the fleet onto the forge) and start the move at
once.

**Why.** The move onto the forge is the top-priority architecture change. Work that it
would redo or supersede left this epic, so the epic could close without it.

**What changed.** The plan now records the following.

- **R1 dropped** (vergil-project/.github#2033, comment 7734006573). Planning issue #2171
  supersedes the architecture roadmap, and R1 is closed as not planned.
  - R1's inputs are carried to #2171 (comment 7734116256).
  - vergil-project/.github#1967 is not closed by this epic: it stays open for #2171.
  - X1 and the documentation review no longer wait on R1.
- **Tasks 9 and U1 moved out** (vergil-project/vergil-services#11 and #12, by the scope
  change on #11). They moved to planning issue vergil-project/.github#2186, so that the
  move onto the forge (#2171) comes first. #11 and #12 are closed as not planned.
  - The epic closes without a v17 to v18 upgrade rehearsal. Spec section 5.6's slip rule is
    not invoked.
  - Per #2186, the forge stays on Forgejo's quarterly track, upgrading in the window from
    2027-01-14 to 2027-01-28.
- **X1 moved into #2171's planning** (vergil-project/vergil-tooling#5706, closed as not
  planned). The owner decided that the guide belongs with the move. Its learnings are
  carried by comment 7734511843 on #2171.

### 2026-12-15: the documentation review and the diagram

**Authority:** the owner's approval of the diagram on vergil-project/vergil-services#55
(PR #86), the owner's scope change on vergil-project/vergil-tooling#5706, and the
documentation review (vergil-project/vergil-tooling#5696).

**Why.** The last two tasks of the epic ran after V3, without R1 or X1.

**What changed.** The plan now records the following.

- **The diagram** (vergil-project/vergil-services#55, merged as PR #86). The owner
  approved the services-host diagram and published it as drafted, without a lifecycle
  diagram. The merge review's finding that the lifecycle was not drawn was dismissed by the
  owner's ruling R1 on #55, since the issue allows the lifecycle as a second diagram.
- **The documentation review** (#5696, PR #5864) covers only this epic's own docs, by the
  scope change on #5706. It fixed vergil-tooling's docs and filed three documentation
  tasks, each merged by its own PR:
  - vergil-project/vergil-vm#503 (PR #504);
  - vergil-project/vergil-services#85 (PR #87);
  - vergil-project/docs#256 (PR #257).
