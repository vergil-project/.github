# Local Forgejo on a portable services host

- **Epic:** vergil-project/.github#1996
- **Planning issue:** vergil-project/.github#1995 (review history is in its comments)
- **Rebase task:** vergil-project/.github#2048 (review history is in its comments)
- **Status:** approved
- **Repos:** a new `vergil-project/vergil-services` (the services host); `vergil-project/vergil-tooling`
  and `vergil-project/vergil-vm` (the agent VMs' access to the forge, §3.3); the epic, spec, plan,
  roadmap and retrospective in `vergil-project/.github`

## 1. Summary

Stand up a self-hosted Forgejo instance on the MacBook Pro now, rather than waiting for the
Mac Studio (HenoclesOne) expected around February 2027, and use it as the engine for learning
how to build and run the local forge. The epic has two stages:

1. **Stand up the services host and the forge.** A Lima VM, `services`, is the home
   enterprise's consolidated services host; it travels between the two Macs. Its first service
   is Forgejo v17 with Postgres, in containers, reached as `forge.home.arpa`, with one Forgejo
   runner, a small account model and a one-command rebuild. By the end, repositories, pushes,
   pull requests and merges work by hand and through the API, from the Mac and from the agent
   VMs, and one workflow runs on the runner.
2. **Draft the architecture roadmap.** A closing brainstorm, informed by what the forge
   taught, drafts the roadmap for leaving GitHub and files several planning issues, each
   carried on by its own `epic-create`.

This is step one of a migration meant to take a few months.

## 2. Why

### 2.1 Why Forgejo

- **GitHub is no longer strategic.** It is unstable, and it is becoming more closed and
  proprietary. Heavy AI-driven use, this fleet's included, adds to its load; the fleet stops
  adding to that problem by leaving. The planning issue was opened during a GitHub outage that
  had lasted three hours.
- **Gitea faces the same commercial, closed-source future.** Forgejo is fully open and
  community-run, and the project agrees with the reasons it forked. Supporting Forgejo, and
  possibly contributing to it, is a goal in itself.
- **The general rule:** avoid dependencies on anything that is not completely open.

### 2.2 Why now, on the MacBook Pro

Waiting for the Mac Studio delays the learning that the rest of the migration depends on. The
services host built here is reproducible and keeps its data separate from the machine that
runs it, so it moves to the Mac Studio, HenoclesOne, intact when that arrives.

### 2.3 Why the roadmap belongs in this epic

The move changes the fleet's security model completely. A forge that the owner runs, behind a
local boundary that no outsider can reach, removes much of what makes the current tooling
heavy: the retry and resilience layers that keep Vergil working through GitHub's instability,
and the trust machinery (trusted authors, untrusted-comment handling) that exists because
outsiders can see and write to GitHub. The fleet wants to rebuild its tooling on that
assumption and throw a great deal of code away. That redesign is the most important outcome of
the migration, and the roadmap is where it starts. It is drafted after the forge runs, so it
rests on experience rather than guesses.

## 3. Goals, non-goals and anti-goals

### 3.1 The founding assumption: one human and AI

The forge serves one human working with AI agents. It is a personal development assistant that
lets one person, working alone, do far more than one person could: closer to Tony Stark and
Jarvis than to a team's shared service. It is not infrastructure for several people, each with
their own agents, to share and collaborate on. Everything in this epic, and in the roadmap after
it, is designed on that assumption.

**Approval happens before the code exists, not after it is submitted.** The review model built
into Forgejo, Gitea and GitHub assumes another party, a second human, reviews and approves the
code and holds the author accountable. That does not scale down to one human: there is no one
else to approve, and the human does not approve the agents' code line by line. Instead,
approval is a joint human-AI process before and during the work:

- the human approves the design (the epic's brainstorm, spec and plan);
- layered AI agents review the work against rules, heuristics and principles, settle the simple
  judgment calls themselves, and bring only the serious ones to the human;
- the work passes local validation before it is submitted.

Once that is done, the agent pushes the branch and submits the pull request with auto-merge on.
The forge's CI is a **backstop**: it re-runs what the agent ran before submitting, and perhaps
more. When it is green, the pull request merges, with **no human approval**. This is how the
fleet works on GitHub today, it works well, and the forge must support it. There is no plan to
add human approval of pull requests.

**What the local boundary changes, and what it does not.** Much of today's defense in depth
exists because the work happens on a public service that outsiders can see and write to; that
is where the fleet intends to lower its guard and simplify. The authentication of human
judgments stays: at points in the workflow an agent must act on a human's ruling, and the
system must be able to verify that the human, not an agent, gave it, so that the agents cannot
cheat. The trusted-author idea keeps that role, whatever form it takes on the forge.

**Where this is heading: end-to-end autonomy.** The goal is a workflow in which the human and
the agents spend hours or days on a solid, well-reasoned design with `epic-create`, and then
`epic-implement` delivers the whole epic unattended. It contacts the human only for a dispute
the agents could not settle among themselves, one that needs a ruling, or to say the epic is
done. The experiment behind the whole fleet is whether one person working this way can turn out
quality, sustainable software at a pace no person could reach alone.

The last bottleneck is releases. Today only the human runs them, and the human also coordinates
them by hand: when several epics each want a release of the same repos (the tooling, the plugin
and the actions most often), the human decides which waits for which. That is a **tooling
limit, not a policy or permissions one**, and it is being removed. The release lock
(vergil-project/.github#1664) and epic ownership of repos (vergil-project/.github#1818) move
release timing and coordination into the tooling, and agent-run releases follow, with the
auditing they need and a coordination layer above the epics. So **the rule that only the human
may update `main` is today's state, not a design principle.** This epic does not build agent
releases, but nothing it builds may make granting them hard.

**The same architecture, revalidated.** The default is that the fleet's GitHub architecture
carries over to the forge: the model works, and the aim is to keep it while simplifying it. The
organization and repository structure is central to it. Repositories are grouped and managed at
the organization level, as on GitHub, and personal repositories may still sit under `pmoore`'s
own account. What carries over is the model, not GitHub's implementation of it: each part is
revalidated against how Forgejo does the same thing, and where a part exists because of a
GitHub-specific limit or shape, and Forgejo allows a better way, the better way wins.

### 3.2 Goals

- The `services` host running on the MacBook Pro, with Forgejo v17 as its first service,
  reachable as `forge.home.arpa` from the Mac and its agent VMs, and from nowhere else (§5.1).
- The account model and production merge model of §5.3 in place, proven on the
  playground repository: the agent's pull request into `develop` merges by auto-merge once its
  checks are green, with no approval, and only the release role (today, only `pmoore`) can
  update `main`.
- Repositories, pushes, pull requests and merges working by hand and through the API, from the
  Mac and from an agent VM. `pmoore` creates repositories (§5.3); from the agent VM,
  `agent-user` clones, pushes, opens pull requests and merges in repositories that already
  exist, with no new token needed when a repository is added.
- One Forgejo runner running one workflow on a repository, its jobs isolated from the services
  as §5.1 requires, proven by the check there.
- Tear-down and rebuild of the VM from nothing with one command, reliably, keeping the data
  disk and everything on it (§5.6).
- Automated, verified snapshots of the data disk on the Mac, with retention, a checksum
  verification and an automated restore test, and a restore proven by restoring (§5.6); the
  v17 → v18 upgrade done with them, or moved to a follow-on item under §5.6's slip rule.
- The data disk excluded from Time Machine, and kept excluded (§5.6).
- The host-session way of working (§6) documented, from what this epic learns, as a guide
  in vergil-tooling's site docs.
- The architecture roadmap and the planning issues it calls for.

### 3.3 Non-goals

- **Vergil stays on GitHub.** No Vergil repository moves to the forge in this epic, and no
  repository makes the forge its canonical home. Whether and when Vergil's own repos move is a
  roadmap question.
- **No pipeline porting.** The runner exists to learn what Forgejo Actions costs, not to port
  Vergil's CI.
- **No full lockdown.** TLS, the DNS and CA services, the network between the two Macs,
  off-box backup and the full identity and token design are later security waves, named in
  the roadmap.
- **No further services.** The host is built to take more services (§5.1), but Forgejo is the
  only one this epic runs.
- **No tooling redesign.** The tooling's redesign is the roadmap's output, built by later epics.
  This epic makes two narrow, named changes to the tooling:
  - `vrg-vm` and the `vergil-vm` agent template give each agent VM of an identity with a
    forge account what reaching the forge needs, and keep it across a rebuild: attachment to
    the shared VM network, resolution of `forge.home.arpa`, its own identity's forge token
    (§5.3), never another identity's, and authentication of the forge client `fj` from that
    token (§5.5), on the Lima agent VMs only. An identity with no forge account gets none of
    these, and `vrg-vm` says so in one line. The `fj` binary is installed in every Lima
    agent VM by the template, and holds no credential without a forge account. The same
    change guards the Mac's forge port for every identity, forge account or not (§5.1):
    every Lima agent VM's template places an ignore-all rule for every automatic port forward
    after the repository's explicit `port_forwards`, which Lima matches first (`RESOLUTION` in
    the decision record), so an agent VM forwards only what its repository lists and never the
    forge's port; `vrg-vm` refuses a repository's port forward on that port, and every Lima VM
    on the Mac is rebuilt once,
    or kept stopped until it is, when the change is released.
  - The hook guard decides whether raw `git` is refused from the repository the command acts
    on, not from where the session's shell stands (§5.5), so a session started in a Vergil
    repository can work in a forge checkout while every Vergil-managed repository stays
    protected as today.
- **No path in from the internet, for the foreseeable future.** No service is reachable from
  outside the owner's own machines, and no hole is punched into the home network to reach
  HenoclesOne while travelling: the services host travels instead (§5.1).
- **No publishing.** Sharing code means publishing a copy of it to an outside forge (GitHub,
  Codeberg or a public Forgejo instance). That is far in the future, and not part of this
  epic or its roadmap's first steps.

### 3.4 Anti-goals

- **No reviewer-approval model.** Never make a second party's approval of a pull request a
  condition of merging (§3.1). The forge's review features may carry the agents' review
  comments, but approval is not a gate.
- **No human-only release baked in.** Never tie the right to release or update `main` to the
  human's account by name, in configuration or in code. It belongs to a role whose membership
  can change (§5.3), so that granting it to an agent is a membership change, not a redesign.
- **No GitHub compatibility layer.** Never build a layer that presents Forgejo to the tooling
  as if it were GitHub, now or if Vergil moves later. This retires the `ForgejoForge` adapter
  phase of the June 2026 forge designs.
- **Forgejo-native first.** Use Forgejo's own mechanisms. A compatibility feature (Gitea- or
  GitHub-compatible behaviour) is acceptable only as a temporary bridge, never as the
  foundation.
- **Nothing carried forward unexamined.** The model carries over (§3.1), but no GitHub-specific
  mechanism is copied without checking it against Forgejo. Where doing something properly from
  scratch is straightforward, do not copy what Vergil did on GitHub.
- **The security bar does not drop.** Security is layered on in waves, but each wave is
  designed fresh, in the direction Forgejo itself is heading (§5.2), not as a copy of the
  GitHub model.

The long-term goal, a few months out: GitHub appears in the fleet's design only as historical
reference.

## 4. Approaches considered

| Approach | Trade-offs | Outcome |
|---|---|---|
| **A. Dedicated Lima VM**, Forgejo and Postgres as containers, data on a dedicated data disk | Same tooling as the agent VMs (Lima, Ubuntu, `nerdctl`); reproducible from one definition; disposable; runs identically on the Mac Studio. Costs one more VM's resources and VM-to-VM networking. | **Chosen** |
| B. Native on macOS (Homebrew Forgejo and Postgres under `launchd`) | Lightest and fastest, but hard to rebuild cleanly, not a platform Forgejo targets first, and CI jobs still need a container runtime, so a VM appears anyway. | Rejected |
| C. Containers directly on macOS (Docker Desktop, Colima, Apple's `container`) | Each hides a VM underneath: A's costs with less control, on a runtime the fleet does not use. | Rejected |

The intended use also had three options: a throwaway learning lab, the durable home started
early, or both. The choice is **both**: a reproducible host that is the learning ground now and
becomes the durable home later.

The VM's scope had two options: a forge-specific VM, with any later services decided by the
roadmap, or a **general services host** with Forgejo as its first service. The choice is the
services host. The forge is not the only service the home enterprise needs (DNS and a CA are
next), and a forge-specific VM and repository would likely be renamed and restructured within
months.

Where the durable data lives had two options. The first design put it in a host directory on
the Mac, mounted into the VM. The spike's first host round showed that this mount cannot
meet the design: on a Lima `vz` VM, the virtiofs host mount does not hold a file's owner,
group or mode inside the VM (`chown` succeeds and changes nothing), so no per-path ownership
can be set or relied on, and the Mac's APFS volume is case-insensitive where the forge
expects Linux file names. The choice is a **dedicated Lima data disk**: a raw disk image the
Mac stores, attached to the VM as a second disk and formatted ext4 inside it, so owners,
modes and case-sensitive names hold as they do on any Linux host (human ruling on
vergil-project/vergil-services#1, 2026-12-04).

## 5. Design

The exact configuration for the bootstrap is in the decision record,
`docs/decisions/0001-bootstrap-spike.md` in `vergil-project/vergil-services`. Where this spec
and that record name the same value, the record governs; each section below names the part of
the record that applies to it, rather than copying the value.

### 5.1 The services host

```text
macOS host (the MacBook Pro now; HenoclesOne at home later)
│
├─ Lima disk: services-data  (a sparse raw image; ext4 inside the VM; excluded from
│    Time Machine)  all durable state and the instance secrets, per service
│    forgejo/   (repositories, app.ini, attachments, secrets/)
│    postgres/
│
├─ ~/dev/services-snapshots/  verified snapshots of the data disk; owner-only
│
├─ Lima VM: services (disposable, rebuildable, travels between the Macs)
│    ├─ mounts nothing of the Mac; attaches services-data
│    └─ containers
│         ├─ forgejo          (v17)       reached as forge.home.arpa
│         ├─ postgres         (Forgejo's database)
│         ├─ forgejo runner
│         └─ (later: dns, ca, …)
│
└─ agent VMs (vrg-vm)  ──shared VM network, HTTP for now──▶  forge.home.arpa
```

- **One consolidated services host.** The `services` VM is the home enterprise's single
  services host. Forgejo and its Postgres are its first service; the next ones (a DNS server, a
  certificate authority) are the roadmap's, and it is built so that adding one is adding a
  service, not redesigning the host. The observability stack may get its own VM, as the
  watcher outside what it observes; the roadmap decides.
- **Lima**, matching the agent VMs (Ubuntu 24.04, arm64, `nerdctl`), with 2 CPUs, 4 GiB of
  memory and a 20 GiB boot disk (the record's `FOOTPRINT` section).
- **The VM is disposable; the data disk holds the state.** The VM's own disk holds nothing
  that must survive: everything on it is rebuilt from its definition or injected when it
  starts. All durable state, Forgejo's and Postgres's data and the instance secrets (§5.6),
  lives on one dedicated Lima data disk, `services-data` by default (its name is a
  configuration value). It is a raw disk image that Lima stores on the Mac, attached to the
  `services` VM as a second disk and formatted ext4 inside it, one directory per service.
  Deleting the VM leaves the disk in place, so erasing the VM loses nothing, and a rebuild
  recreates the VM and re-attaches the disk as it is.
- **The data disk is the services' alone.** Only the `services` VM attaches it, and Lima
  attaches a disk to one VM at a time. ext4 inside the VM enforces each path's owner, group
  and mode (Postgres's uid, Forgejo's `git` user, owner-only secret files) and keeps names
  case-sensitive, as the forge expects. No agent VM can reach it: it is not in any directory
  the agent VMs mount, and the `services` VM mounts nothing of the Mac at all. While the VM is
  stopped, the image is one quiet file, which is what snapshots and moves copy.
- **The disk is sized generously and grows.** The image is sparse, so a generous initial size
  (a configuration value, 256 GiB by default) costs only the space the data uses. ext4 can
  grow but not shrink, so growing is a documented, deliberate step: the disk is resized while
  the VM is stopped, and the file system is grown inside the VM on the next start.
- **Runner jobs are isolated from the services, in the same VM.** The runner lives on the
  services host, with no VM of its own. Its jobs run in containers on a container runtime of
  their own, separate from the one that runs Forgejo and Postgres. A job never receives a
  container runtime's control socket, never runs privileged, mounts nothing from the host or
  from any service's data, and reaches the forge only as a client, by `forge.home.arpa`. A
  check proves it: a test workflow cannot reach the services' containers, data or
  administration. The containers share the VM's kernel; that residual risk is accepted for a
  single-owner host behind the local boundary.
- **Postgres, not SQLite.** The human is one operator, but many agents write at once (pushes,
  pull requests, labels, statuses), and SQLite serializes writers. This follows the June 2026
  host design's reasoning.
- **It is built to travel; the move itself comes later.** At home the services host is to
  run on HenoclesOne, using that machine's resources; when the owner travels, it moves to the
  MacBook Pro, accepting less performance, and moves back on return. It is never tied to one
  Mac: everything built here moves unchanged (§6), and a verified snapshot (§5.6) is a quiet,
  self-contained copy of the data disk, which is what a move carries. The move itself is a
  follow-on item, gated on HenoclesOne's arrival and proven there with two real Macs: the
  command that carries the disk between the Macs as planned downtime, a fence that stops the
  forge from running on two Macs at once, and a way back from a move that fails. In this epic
  the services host runs only on the MacBook Pro.

**Networking: built now so that it never needs redesigning.** This epic does not design the
network between the two Macs, but it follows the rules that keep that design open:

- **Clients reach a service by its name, never by an IP address or a forwarded host port.**
  Names live under `home.arpa.`, which RFC 8375 reserves for home networks
  ([RFC 8375](https://www.rfc-editor.org/rfc/rfc8375)), so they cannot collide with a real
  domain; the owner's own domain is kept for anything published outside. Forgejo is
  `forge.home.arpa`. A client uses the service's name, never the VM's, so a service can move
  between VMs or Macs without any client changing. In this epic the name resolves by a simple
  local mechanism; later the DNS service resolves it.
- **The human reaches the forge from the Mac over the Mac's own loopback.** On the Mac,
  `forge.home.arpa` resolves to the loopback address, and a Lima port forward carries it to
  Forgejo's HTTP port in the `services` VM. So the human's sessions and credentials never
  cross the shared VM network the agent VMs are on, while the Mac still uses the service's
  name. This is the one forwarded port in the design, for the Mac alone; every other client
  uses the shared VM network. It holds until TLS is in place. Only the services VM may ever
  hold the Mac's forge port: no agent VM, of any identity, is forwarded on it, even while
  the services VM is stopped, and the CLI checks that the listener on it is the services
  VM's own (§3.3).
- **One origin for the forge, on every path.** Forgejo serves on one unprivileged port, a
  configuration value (3300 by default, a port no repository in the fleet already forwards,
  which the builder confirms), and every path to it uses
  that port: the Mac's loopback forward, the shared VM network, Forgejo's `ROOT_URL` and the
  agent's credential helper. So the forge has one origin, `http://forge.home.arpa:3300/` by
  default, whichever side a client is on, and no path needs a privileged port or root on
  the Mac. A check proves that a clone URL Forgejo returns works from the Mac and from an
  agent VM.
- **The agent VMs and the services host share a VM network,** rather than reaching each other
  through ports forwarded by the Mac. Lima supports VM-to-VM networks: `user-v2` connects the
  VMs of one host by name, and managed networks give VMs addresses the host can reach, with a
  bridged mode for reaching other machines
  ([Lima networking](https://lima-vm.io/docs/config/network/)). The builder chose `user-v2`
  (the record's `NETWORK_MODE` section), which needs no root-installed helper. The services
  template pins the VM's MAC address, so its shared-network address (`SERVICES_ADDRESS`,
  192.168.104.1 by default) does not depend on Lima's derivation or on which Mac runs it. The
  value is chosen in the build (plan Task 2) and shown at its template check and at the VM's
  first start (plan D1). The mode must have a path to services on another Mac; whether `user-v2` gives one is not shown, since it
  is local to one Mac, and that question moves to the follow-on move
  (vergil-project/.github#2060). That path is a design constraint only; nothing in this epic
  is configured to use it. Only the VMs of an identity with a forge account (today only
  `user`) join the shared network. VMs of that one identity reaching each other is accepted,
  as they already share an identity. The runner's jobs reach nothing on the shared network but
  the forge's front door, and a check proves a
  job cannot reach an agent VM.
- **Reachable only from the owner's own machines.** No service joins the physical network the
  Mac is on: no bridged mode in this epic. Every service listens only on the shared VM network
  (and the Mac itself), Forgejo's open registration is off, and a check proves the forge cannot
  be reached from the physical network.
- **Nothing on the forge is visible without signing in.** The agent VM template limits what an
  agent VM can reach at Lima's gateway to DNS, DHCP, Lima's own SSH and the port forwards the
  VM declares. Forgejo's sign-in requirement stays as defence in depth: it requires sign-in for
  all viewing, forces every repository private, present and future, and keeps the organization
  private. A check proves that an unauthenticated request, from a VM of an identity with no
  forge account and from a runner job, reads no user, organization or repository content. A
  setting v17 lacks is reported to the human, not worked around.
- **Only a service's front door is on the shared VM network.** Of the forge, only Forgejo's
  HTTP endpoint is reachable there; Postgres stays on a container network internal to the
  services VM. A check run from an agent VM proves it cannot reach Postgres, the services VM's
  SSH, the runner or the data disk. The same holds at the Mac's gateway, where the agent VM
  template allows only DNS, DHCP, Lima's own SSH and the port forwards a VM declares, and the
  runner's jobs reach nothing: the services VM forwards only Forgejo's port to the Mac, with
  Lima's automatic port forwarding turned off, and a check from an agent VM and from a job
  proves nothing else of the services VM answers there beyond what Lima's own management needs,
  which accepts only the Mac's Lima key.
- **Plain HTTP, for the bootstrap only.** The forge is reachable only from the owner's own
  machines, and the human's sessions reach it over the Mac's loopback, never across the
  shared VM network (above). The data is treated as golden from the first day (§5.6), so
  this reason does not rest on the data being throwaway. Because clients use names, adding
  TLS later changes the transport and nothing else: the
  certificate is issued for the name every client already uses.
- **Prior art:** the MQ resiliency lab (`logical-minds-foundry/mq-resiliency-lab-for-linux`)
  separates network planes, generates DNS from one topology file, and runs TLS everywhere from
  a CA whose keys never leave the controller. Its ideas carry over, scaled down; its code does
  not (it uses libvirt on Linux, and its enterprise-scale topology had to be consolidated to
  fit).

### 5.2 Forgejo version and direction

**Decision: Forgejo v17, on the stable track** (17 → 18 → 19 LTS), not v15 LTS.

Data (from Forgejo's own pages, read 2026-12-02):

- The [release schedule](https://forgejo.org/docs/latest/admin/release-schedule/): v15.0 LTS,
  released 2026-04-16, supported to 2027-07-15; v17.0, released 2026-10-15, supported to
  2027-01-28; v18.0 due 2027-01-14; v19.0, the next LTS, due 2027-04-15. Stable releases ship
  quarterly.
- [v15.0](https://forgejo.org/2026-04-release-v15-0) added access tokens restricted to a list of
  repositories, OpenID Connect ID tokens for Actions workflows, and single-job runners.
- [Authorized Integrations](https://forgejo.org/docs/latest/user/api/authorized-integrations/)
  let the API accept short-lived JWTs from a trusted issuer, with "no static long-lived
  credentials", and Forgejo's docs say they "are preferred over using Access Tokens whenever
  possible". Their docs page exists for v16 and v17 and not for v15.

Judgment: Forgejo is moving away from long-lived static tokens, toward narrowly scoped tokens
and short-lived, signed credentials from a trusted issuer. The identity design should follow
that direction, and v15 lacks its preferred mechanism. Quarterly upgrades are also the
rehearsal this reproducible host needs. The cost: v17's support ends 2027-01-28, so the v18
upgrade falls inside this epic, and each stable release can carry breaking changes.

### 5.3 Accounts

| Account | Kind | Role |
|---|---|---|
| `pmoore` | human | The owner's everyday account, matching the macOS login. An ordinary user, not a site admin. Owns the work; rulings and merge-review exemptions; today, the only member of the release role. |
| `forge-admin` | human | Web-UI administration of the instance. Setup does not use it: each setup run makes a throwaway site administrator, which it deletes before it exits. |
| `agent-user` | agent | The development agent, the identity doing the work today. Writes code and workflows, opens its own pull requests into `develop` and turns their auto-merge on. Uses a token with the narrowest scopes that work, whose reach is bounded by the account's organization membership. |
| `agent-<role>` | agent | Reserved for future agent roles (for example `agent-audit`), each with its own rights. |

**Rights mirror production Vergil on GitHub** (the identity and permission guides in
`vergil-tooling/docs/site/docs/guides/`), because that model works:

- `agent-user` holds the rights `-vergil-user` holds today: write code and workflows, create and
  comment on issues, push feature branches, open its own pull requests into `develop` and turn
  their auto-merge on, read CI status. Today it cannot update `main`, and it has no admin rights.
- `pmoore` holds what the human holds today: rulings, releases and promotion to `main`, and
  owner rights on the repositories, but not site administration (that is `forge-admin`).
- **Branch protection mirrors the GitHub rulesets:** `develop` and `main` change only through a
  pull request whose required checks pass, with **no approving review required**; a pull
  request into `develop` merges by auto-merge when its checks are green; only the **release
  role** may update `main`.
- **The release role is a membership, not a name.** Repositories live in an organization (its
  name a configuration value, `pmoore` its owner), and the right to update `main` is granted to
  a team of that organization, the release role, never to `pmoore` by name. Today `pmoore` is
  its only member, so no agent can release. Granting agent-run releases (§3.1) is then adding
  an `agent-<role>` account to the team. The builder confirms that Forgejo's branch protection
  can name a team for this; a gap is reported to the human, not worked around.
- **Only the release role updates `main`, whatever other rights an account holds.** The gate
  holds for every account outside the team, the organization's owner and the site
  administrator included, and for the token Forgejo Actions gives each job. The builder
  confirms how Forgejo's owner and administrator rights interact with branch protection; a
  gap is reported to the human, not worked around.
- **A job runs with the access Forgejo gives its token, and the gate holds against it.** v17
  cannot lower the Actions job token's permissions, so that limit is accepted: on `push` runs
  the token can write to its own repository, and on `pull_request` runs it can only read. V2
  and every upgrade re-check that a job cannot push to `main`, merge into it or create a tag,
  and stop if any of them succeeds.
- **Only the release role pushes tags.** Every tag of a protected repository can be created,
  moved or deleted only by the release team, as production's tag protection allows only the
  release path; `agent-user` and jobs are refused, and a check proves it.
- Where Forgejo can express a right more finely than GitHub could, the builder records it; the
  full identity design, including how rights move toward agent-run releases, is a roadmap item
  (§5.7).
- **The naming rule:** human-operated accounts have plain names, free to be the owner's own;
  every agent account is `agent-<role>`. No agent account name carries the system's name or the
  owner's name, so a later rename of the system or a change of owner touches none of them.
  Names are configuration values; these are the defaults.
- **The human/agent line is the one that stays.** Behind the local boundary there are no
  outsiders, but the separation between the human and the agents is what lets the forge enforce
  the gates it holds today (releases, `main`) and lets the system verify that a ruling came from
  the human (§3.1). A gate is on what a role may do, never an approval of the agents' pull
  requests, and which gates stay with the human shrinks as autonomy grows. Some rights are
  expected to stay human for good: creating repositories, and the other architectural decisions
  that expand the fleet, belong to the human, so `agent-user` does not create repositories
  or organizations, and setup enforces both on the server. Setup proves the limits by a read-back
  of `max_repo_creation`, `allow_create_organization` and `is_admin`; `POST /user/repos` and
  `POST /orgs/home/repos` are named scope refusals (403, because the agent token lacks those
  scopes), `POST /orgs` is the creation-permission refusal, and V1 proves the server's
  enforcement with a short-lived write-scoped probe token.
- **No long-lived admin token.** The setup scripts create accounts and tokens with Forgejo's
  server-side admin command, which needs no account. Where a setup change needs the API, setup
  uses a throwaway site administrator, made with `forgejo admin user create --admin` for that
  run and deleted with `forgejo admin user delete` before it exits, which also removes its
  token. No admin token is stored, and no setup run uses `forge-admin`'s token.
- **Each agent identity's forge token is handled as its GitHub App key is today.** On GitHub an
  agent's only stored secret is its App's private key, which `vrg-vm` injects only into that
  identity's VMs, and which mints a short-lived token per operation. Forgejo has no Apps: the
  agent is an account, and its credential is a static access token that is itself used. This
  epic keeps that token on the same rails. It is delivered only to the VMs of its own identity
  (`agent-user`'s only to the `user` identity's), on the Lima agent VMs only, when a VM is
  provisioned and again at each session launch, so a rotated token reaches running VMs;
  stored on the Mac beside the identity's existing credentials, mode `0600`, outside
  every projects mount and off the data disk; given the narrowest scopes v17 offers,
  so it covers every repository the human adds to the organization with the least permissions
  that work. Forgejo's token scopes are by kind of access, not by organization, so the token's
  reach is bounded by `agent-user`'s membership: it belongs only to the organization's teams
  and owns no repositories. v17 gives access tokens no expiry, so the token has none, and its
  control is rotation: a documented rotation command (`rotate-agent-token`) and a revoke-only
  command, both using the server-side admin command. The gap from today's short-lived
  credentials is accepted for the bootstrap; Forgejo's Authorized Integrations (§5.2) are the
  roadmap's way to close it.
- Forgejo usernames start with a letter or digit, use letters, digits, `-` and `_`, and have no
  repeated or trailing special character
  ([validation code](https://codeberg.org/forgejo/forgejo/src/branch/forgejo/modules/validation/helpers.go)).
  The chosen names pass; the builder checks them against Forgejo's reserved names.

### 5.4 The `vergil-services` repository

A new repository, `vergil-project/vergil-services`, managed by Vergil on GitHub for now, holds
the services host: the VM definition, each service's container stack and configuration
(Forgejo first), and a small lifecycle CLI (bootstrap, up, down, status, backup, verify,
restore, restore-test, upgrade, rebuild, and the backup schedule's install). Its layout keeps each service separate, so a later service is added beside
Forgejo, not woven into it. Moving it onto the forge is a follow-on item, under §5.7's gate
before real data, like every other Vergil repository (§3.3). It is an
ordinary repository of setup code, not an adapter.

### 5.5 What runs on it

- One playground repository in the organization of §5.3, plus whatever the owner chooses to
  try.
- One Forgejo runner and one small workflow on the playground repository.
- No repository makes the forge its canonical home in this epic.
- **The agent's forge client.** On the forge, the agent uses raw `git` and `forgejo-cli`
  (`fj`), Forgejo's own command-line client, in forge repositories that carry no
  `vergil.toml`. The hook guard refuses raw `git` to protect Vergil-managed repositories,
  and it decides from the repository a `git` command plainly targets: the path a
  `git -C <path>` names, or a single leading `cd <path> &&`, and otherwise the session
  shell's working directory, as today. Raw `git` is allowed when that target has no
  `vergil.toml` in its ancestry, and refused otherwise. The guard is accident protection,
  not a security boundary: it catches an agent that types raw `git` out of habit, for
  example after losing its steering in a compaction, and it matches shell text, which no
  pattern matcher can make complete against an agent set on getting around it. Unusual
  forms (an environment prefix, `command git`, command substitution) stay accepted gaps.
  What keeps the Vergil-managed repositories safe is the steering and `vrg-git` for the
  agent's intent, and the server-side gates for its limits: branch protection, required
  checks, the merge model and token scope. So a session started in a Vergil repository, the coordinator's or
  a task run's included, works in a forge checkout outside every Vergil-managed tree, while
  every Vergil-managed repository stays protected. Forge checkouts live in `~/forge-work/`
  on the agent VM's own disk. That directory only holds checkouts: no session is started
  and no work is done there, and each `git` command names the checkout it acts on. Raw `gh`
  stays refused as today. A git credential helper scoped to the forge's one origin (§5.1)
  supplies the token. `fj` is pinned to v0.7.0 by a trust-on-first-use SHA-256, the one the
  record's `FORGE_CAPABILITIES` section gives, because upstream publishes no checksum. No change
  is made to `vrg-git`, `vrg-gh`
  or any other `vrg-*` tool beyond the two named in §3.3. Gitea's `tea` is not
  used: the forge is Forgejo-native, with no Gitea compatibility to keep. A feature `fj` lacks is
  reported to the human, and is a chance to contribute it upstream.

### 5.6 Rebuild, snapshot and upgrade

- **Rebuild the VM from nothing** with one command is the primary property: the VM will be torn
  down and recreated many times before it is used for real. A rebuild never touches the data
  disk; it recreates the VM and re-attaches the disk as it is.
- **No tool erases the data.** Starting the data over is needed only while the design is being
  worked out, and once the forge is in use its data is the enterprise's golden data, never wiped.
  So erasing it stays a deliberate manual step (deleting the data disk by hand with Lima's own
  command), and the CLI has no reset, erase or disk-delete command. The VM definition never
  lets Lima format the disk; the CLI's first bootstrap formats a disk only when it carries no
  file system at all, and refuses otherwise. Its `restore` writes a snapshot only into a new
  data disk that does not yet exist, never over an existing one, so it never erases data
  either.
- **Instance secrets live with the data, on the data disk.** The secrets in `app.ini` (such as
  `SECRET_KEY` and `INTERNAL_TOKEN`), the database password and the runner secret are
  generated once, inside the VM, when the data is first created, and kept on the data disk,
  readable only by the service that needs each. A rebuild never regenerates them, so the data
  it re-attaches stays readable, and everything that must move between the Macs travels as
  one unit.
- **The runner keeps its identity across a rebuild.** It is registered from a fixed secret,
  generated once and kept with the instance secrets, and injected when the VM starts, using
  Forgejo's server-side runner registration, so a rebuild reuses the same runner rather than
  registering a new one. The builder confirms v17 supports this; if it does not, the gap is
  reported to the human, not worked around.

**Backups are a requirement of this epic, not a later item.** The data disk is the
enterprise's golden data, so it is backed up automatically, and every backup is verified and
its restore tested:

- **Consistency.** A snapshot is a copy of the whole data disk, taken with the stack stopped
  cleanly and the VM stopped, so the image is quiet and the copy is exact: the files, their
  owners and modes, and the instance secrets, as one unit. A copy of a live image is never a
  snapshot. A logical dump taken from a running stack is not this epic's backup; it is the
  roadmap's, with off-box backup.
- **Sparse-safe copy.** The image is sparse, and a snapshot must occupy about the space the
  data uses, never the disk's full size. The copy method is a plain `cp`, an independent sparse
  copy, as the spike measured (the record's `SNAPSHOT_COPY` section). An APFS clone is not used,
  because it shares every block with the live image, so the snapshot would not stand as a
  backup in its own right. A copy that fills out to full size is a failure, not a slow success:
  every backup checks the size bound in that section and discards a snapshot that exceeds it.
  The follow-on move (§5.1) carries a snapshot to the other Mac by the same method.
- **Verification.** Each snapshot records the SHA-256 of the image it was copied from,
  taken while the VM is stopped, with the Forgejo version and the time, in a manifest. A
  backup keeps its snapshot only when the copy's checksum matches it, so a fault in the copy
  itself is caught. A verify step recomputes it; a restore and the
  restore test refuse a snapshot whose checksum does not match.
- **The restore test.** An automated test restores a snapshot into a throwaway VM with no
  shared network and no port forwarded to the Mac, so it can never answer as
  `forge.home.arpa`, whether or not the live VM is running. The test confirms the throwaway VM
  has no host port forward before it starts the stack there, checks from inside that VM that
  Forgejo answers and that Postgres opens its database, and then deletes the throwaway VM and
  its copy of the disk. It never touches
  the live VM or the live disk. Its throwaway names carry a reserved prefix and a suffix
  unique to the run, and its delete refuses any name without the prefix, the live
  disk, or a disk that run did not create, so the one place the CLI deletes a disk is
  fenced. A snapshot that passes is recorded as restore-tested.
- **One lifecycle at a time.** Every command that starts, stops or changes the VM, the
  data disk or the forge's accounts, rights and tokens, and the scheduled job, takes one
  host-wide lifecycle lock, so a backup never stops the VM under a setup run. A scheduled run that
  finds it held skips, logs the skip and shows it in `status`. After its copy, a backup
  confirms the VM stayed stopped throughout, and discards the snapshot if it did not.
- **Schedule.** A per-user launchd job on the Mac, installed by the CLI with no root, runs a
  backup and its verification daily at a configured time, and the restore test weekly. A run
  stops the VM only for the copy, and starts it again if it was running. A run missed while
  the Mac slept runs at the next wake. Every run's outcome is logged, and the CLI's `status`
  shows the newest snapshot's age, whether it verified and when a restore test last passed,
  and warns when the newest verified snapshot is older than two days.
- **Retention.** The newest seven verified snapshots are kept, together with the newest one
  that passed a restore test and the one taken before each upgrade, until the next upgrade
  succeeds. After a new snapshot verifies, the backup deletes the snapshots outside that set,
  and only snapshots it made itself. Each snapshot holds the instance secrets, which is why
  the set is bounded. The bound covers the copies on the Mac only: Time Machine keeps its
  own history of the snapshot directory. So the Time Machine destination must be encrypted,
  and rotating the instance secrets is the control for older copies. Where macOS lets the
  CLI read a destination's encryption without root, `status` and `backup` warn about an
  unencrypted one; otherwise the human's attestation at deployment is the control.
- **Location.** Snapshots live on the Mac in a snapshot directory, `~/dev/services-snapshots/`
  by default (a configuration value), readable only by the owner and outside every directory
  the agent VMs mount. Time Machine backs the snapshot directory up: snapshots are quiet,
  static files.
- **Time Machine excludes the data disk.** A live image changing under Time Machine would be
  backed up inconsistently and in full. The exclusion is set on the disk's directory when the
  disk is created, without root, as an exclusion that follows the item; the CLI checks it at
  every `up`, `backup` and `status`, and `up` refuses to start the VM while the disk is not
  excluded, naming the command that fixes it. `status` also warns if the snapshot directory
  is excluded.
- **Restore** is from a verified snapshot only, into a new data disk, with the VM stopped. It
  imports the snapshot with `limactl disk import` and then sets the Time Machine exclusion on
  the new disk's directory, as the record's `SNAPSHOT_COPY` and `DATA_DISK` sections give.
  Which disk is live is state the CLI owns, not configuration the owner edits: `restore`
  makes the restored disk the live one and re-attaches it, as one command, and the CLI
  refuses to start a VM running on any disk but the live one. The earlier disk stays until
  the owner deletes it by hand.
- **Upgrades go through the CLI's `upgrade` command.** Every image is pinned to an exact
  version and its content digest, so a rebuild pulls the same image, even if the version tag
  is rebuilt upstream; staying current within a major version (17.0.2 to
  17.0.3, say) is a change to the pin followed by `upgrade`, which takes a snapshot first, stops
  the services cleanly, starts them on the new pins and checks that the running version and
  image digest match the pin. Every upgrade also re-runs the check that a job cannot push to
  `main`, merge into it or create a tag, and stops if any of them succeeds (§5.3). Patch
  releases carry the security fixes, so they are applied as they ship. Detecting a new point
  release automatically is a roadmap item.
- **The v17 → v18 upgrade**, once v18 ships (due 2027-01-14) and before v17's support ends
  (2027-01-28), with a snapshot taken first. Like the snapshot, it rehearses the move between
  the Macs. It is a task of its own, gated on v18's release, and nothing else in the epic waits
  for it: the roadmap stage runs without it. If v18 has not shipped by 2027-01-21, or ships
  with a change that blocks the upgrade, the instance stays on v17's latest point release and
  the upgrade leaves this epic as a follow-on item, so the epic does not wait on Forgejo's
  schedule. From v17's end of support (2027-01-28) until the upgrade is done, the forge runs
  a release that no longer gets security fixes, so it holds nothing but the playground
  repository.
- **Every restart is a planned one.** The services host runs in the owner's login session,
  so a macOS restart that does not first stop the services is, for Postgres and Forgejo, a
  crash. macOS gives processes only a timed window before it kills them, never one that
  waits for a service to finish, so a clean shutdown cannot be left to the operating system.
  The Mac therefore does not install macOS updates unattended (security responses stay
  automatic), and the owner stops the services with the CLI before any restart and starts
  them again after logging back in. A restart the owner does not choose (a power loss, a
  panic) is still possible: the verified backups and the restore test are its defense, and
  the residual risk is accepted while the forge holds only the playground. That risk includes
  a power loss that loses committed transactions, because a flush may not reach stable storage
  on the Mac (the record's `DATA_DISK` section). The first restart trial on the Mac, which
  checks the services' address after it, runs at a planned restart in the plan's D1 or V3 step.
- **A crash does not leave the host stuck.** When a restart interrupts a CLI command, the
  next command finds the lifecycle lock left from an earlier boot, takes it over, and logs
  that it did; a lock from the current boot whose holder is gone still refuses.
- Off-box backup is a roadmap item.

### 5.7 The roadmap

The closing stage is a brainstorm that drafts the architecture roadmap, published in this
epic's directory, and files several planning issues, each to be planned with `epic-create`.

**It covers:**

- What the local trust boundary lets the tooling simplify or delete: the GitHub retry and
  resilience layers, the trusted-author and untrusted-content machinery, and the security
  scans that can move from every pull request to the point where code is published.
- The security waves: TLS, the identity and token design (built on Forgejo's direction, §5.2),
  and off-box backup.
- The home enterprise's services (§5.1): the DNS server and the CA on the services host,
  whether the observability stack (the June 2026 observability design) gets its own VM, and the
  network between the two Macs, so that agent VMs on the MacBook Pro reach services on
  HenoclesOne securely at home, and the services host moves to the MacBook Pro for travel. The
  MQ resiliency lab is its prior art.
- Which defense-in-depth layers the local boundary lets the fleet drop, and how the
  authentication of human rulings (§3.1) works on the forge.
- Agent-run releases and the coordination of releases across epics (§3.1): what the forge's
  identities, rights and auditing need so that agents can release, building on the release lock
  and repo ownership work on GitHub.
- The identity for mechanized, non-AI jobs, today each org's automation App, and whether
  Forgejo's own Actions token or another account takes that role.
- How the tooling becomes Forgejo-native, with no compatibility layer.
- How the services host learns of new releases of its pinned images, the job Dependabot does on
  GitHub, so that patch releases are applied as they ship (§5.6).
- The agent's client tooling and its guards. `vrg-git` and `vrg-gh` are tightly coupled to
  GitHub, have grown large, and date from the fleet's earliest use of AI, so some of what they
  do may be legacy. Each wrapper and each guard is re-evaluated from first principles: whether it
  adds convenience or prevents something, and, since every guard is one layer of a defense in
  depth, which other layers (the forge's server-side gates, token scope, the local boundary)
  already catch what it guards against. The outcome decides whether `vrg-git` stays, whether
  `vrg-gh` is replaced by an `fj` wrapper or by nothing, and how forge repositories are guarded
  once they carry a `vergil.toml`.
- How Vergil and HenoclesOne relate, and whether and when Vergil's own repositories move.
- **The services host's hosting model, and the gate before real data.** Moving the forge
  locally moves the responsibility for the data from a cloud service to the owner. So no
  repository makes the forge its canonical home until two things are true. First, the owner
  has decided how the services host is run: on which machine and under which login,
  whether it is brought up by hand or comes up on its own, how every restart the owner
  chooses stops the services cleanly first, and what protects the data against one the
  owner does not choose. Whether a consumer macOS host should carry the services at all is
  part of that question, not settled here. Second, a full disaster-recovery drill has
  passed: the data deliberately damaged, then recovered end to end from the backups, as a
  follow-on epic. After that, restoring is exercised on a schedule, mechanized as far as
  possible, so the recovery path is known to work, not assumed to.

**Its inputs:** the Henocles idea (vergil-project/.github#1964), the Forgejo migration notes
(vergil-project/.github#1492, including gate placement by lifecycle stage), the Mac Studio
item (vergil-project/.github#1968), the June 2026 forge designs in `vergil-tooling/docs/specs/`
(the forge abstraction strategy, the local host, observability), the MQ resiliency lab's
network, DNS and TLS design, and what this epic learned.

**It absorbs the Henocles architecture and roadmap item** (vergil-project/.github#1967), which
closes pointing to this epic, so the fleet has one roadmap.

**The naming model**, as context (still settling): **Vergil** keeps its name, as the agent and
the concept. **HenoclesOne** (N=1) is the ship that Vergil and the owner fly together: the
factory that carries out what Vergil does, and the name of the Mac Studio it runs on.
**Henocles** is the Greek name it is founded on. The `services` VM is not tied to HenoclesOne:
it travels.

## 6. Constraints

- Runs on the MacBook Pro alongside the agent VMs, within its memory and CPU.
- Everything built must move between the MacBook Pro and HenoclesOne, in both directions,
  unchanged.
- Nothing built here may make the later steps of §5.7 hard: the services host must take more
  services, the network must extend to two Macs, and TLS must drop in.
- Agent sessions run as the user agent; anything needing a human identity is a human-run step.
  A human-run step may run in a **host session**: a second Claude Code session on the Mac,
  outside the sandbox, with the human's rights, that the human starts from the task's host
  prompt. Its limits: it runs only the commands and touches only the resources the prompt
  lists; the human approves anything else that changes state; it makes no code changes (no
  commits, pushes, PRs, repository file edits or issue edits), which stay the coordinator's
  alone; it stops when anything is unexpected; and it never posts a secret. Issue comments are
  allowed, and they are how it reports: it prints one result block, which the human posts as
  their own comment. That comment attests that the
  human ran the session and reviewed its block; the block's content is the session's
  observation, not the human's. A step the prompt marks as the human's own (for example,
  one from another device) is never run by a host session. This is how the human's
  judgments stay verifiable as the human's (§3.1).
- Vergil's GitHub-based work continues undisturbed throughout, apart from the one-time
  rebuild of the Lima agent VMs that the forge port's guard needs (§3.3).
- The services host reads the projects directory only from the top-level `projects_dir` of
  `~/.config/vergil/identities.toml`, which epic vergil-project/.github#1976 introduces, and
  accepts no per-identity fallback: with no top-level value it refuses to run. That migration
  is done on the Mac before the services host is first deployed.

## 7. Left to the builder

The Task 1 spike has settled the items below. Its answers are in the decision record,
`docs/decisions/0001-bootstrap-spike.md` in `vergil-project/vergil-services`, which governs
where it and this section differ. The items are kept as written, unchanged.

- **Container runtime for the runner.** Forgejo's runner expects a Docker-compatible API, and
  the VMs use `nerdctl`. Settle this first, as a spike: it is the main technical risk. The
  spike also confirms that the runner's configuration can meet each of §5.1's isolation rules;
  a gap is reported to the human, not worked around.
- **The shared VM network:** which Lima mode connects the agent VMs and the services host,
  within §5.1's rules, and whether it needs a root-installed helper on the Mac (a human-run
  step if so).
- **How `forge.home.arpa` resolves in this epic,** on the Mac and in every agent VM, before a
  DNS service exists.
- **The data disk's mechanics,** settled in the early spike: how Lima creates, attaches and
  mounts it (with Lima never formatting it), its mount point and options in the VM, the owner,
  group and mode of every path on it, that a non-owner uid cannot read or write what it should
  not, Postgres's `fsync` behaviour on it (with a clean restart after a forced stop), that a
  deleted and recreated VM re-attaches it intact, how the Time Machine exclusion is set and
  checked, and how the disk grows. A gap is reported to the human, not worked around.
- **The snapshot copy method,** within §5.6's sparse-safe rule, measured in the spike for the
  space a snapshot takes and the time the VM is stopped.
- How `app.ini` is set: a template, the admin command, or both, within §5.6's rule that its
  instance secrets are generated once and kept with the data.
- The playground workflow's content.
- The CLI's language and shape, within the fleet's conventions.
- How Forgejo expresses the production merge model: its branch protection (required checks, a
  list of who may push or merge to `main`) and its "merge when checks succeed" auto-merge. The
  builder confirms both exist in v17 as needed; a gap is reported to the human, not worked around.

## 8. Risks

| Risk | Mitigation |
|---|---|
| The runner cannot use the VM's container runtime | An early spike; fall back to a Docker-compatible runtime inside the services VM, under the same isolation rules (§5.1) |
| The data disk is lost, corrupted or wrongly formatted | Daily verified snapshots on the Mac, a weekly automated restore test, Time Machine over the snapshots; Lima never formats the disk and bootstrap formats only a disk with no file system |
| Time Machine backs up the live image | The exclusion is set at disk creation and checked at every `up`, `backup` and `status`; `up` refuses while it is missing |
| A snapshot fills out to the disk's full size | The spike measures the copy method; a full-size copy is a failure; snapshots are bounded by retention |
| The data disk fills | A generous sparse size, its use shown by `status`, and a documented grow step |
| Postgres on the data disk misbehaves (`fsync`) | The spike's `pg_test_fsync` run and forced-stop restart; a failure is reported to the human |
| A v18 breaking change | A verified snapshot first, and a restore test; read the release notes; on a slip, the forge holds only the playground once v17's support ends |
| A macOS restart stops Postgres and Forgejo uncleanly | No unattended macOS updates; the owner stops the services before every planned restart (§5.6); backups and the restore test for the rest; accepted while the forge holds only the playground, and a gate before real data (§5.7) |
| A flush does not reach stable storage on the Mac, so a power loss loses committed transactions | Accepted as part of the unplanned-restart risk above (the record's `DATA_DISK` section); planned stops are safe |
| The laptop runs short of resources | Size the services VM small; stop it when not in use |
| A networking choice that works on one Mac blocks the two-Mac design | §5.1's rules: names, not addresses; a VM network with a path to another Mac |
| The roadmap drifts into building | The roadmap stage files planning issues only; building is later epics |
