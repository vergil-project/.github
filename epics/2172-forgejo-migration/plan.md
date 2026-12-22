# Move vergil-project to Forgejo: implementation plan

- **Epic:** vergil-project/.github#2172
- **Planning issue:** vergil-project/.github#2171 (review history is in its comments)
- **Status:** draft

> **For agentic workers:** each task below is filed as its own issue in the repo its PR
> lands in, and run with `issue-implement` (operational tasks with `issue-deploy` or
> `issue-validate`), driven by `epic-implement` until the cutover. From the cutover on,
> the tasks are Forgejo issues and are run by hand or by hand-written scripts until the
> tooling works there (spec §7.10). Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Every `vergil-project` repo moved to the local Forgejo in one cutover, with
issue and PR numbers and every epic and ordering link intact, issue work and landing a
change possible on day one, and then the full loop (issue → PR → CI → merge → a release
the human runs) working on Forgejo for every repo.

**Architecture:** Prep runs on GitHub while normal work goes on. vergil-services learns
to serve several orgs, to protect a repo with only the human allowed to merge, to run
jobs on a Node image, and to run a migration (a migration account, a time-boxed outbound
window, the migration itself and the token clean-up). vergil-tooling gains a minimal
Forgejo client (`lib/forgejo/`, with the `vrg-forge-issue` and `vrg-forge-pr` commands),
`vrg-git` against a forge remote, a hook guard that picks the forge from a repo's
`origin`, a hand-run install path from the forge, and the cutover tools (`vrg-cutover
capture|replay|verify|fold-advisories`). Every repo gets a placeholder Forgejo check. A
data clean-up on GitHub and a full trial migration into a throwaway org pass the
readiness gate; the human then sets the day. After the cutover, fix-forward rebuilds CI,
merging and the release path Forgejo-native.

**Tech stack:** Bash, `nerdctl`, Forgejo v17 and its API, Forgejo runner v13
(vergil-services); Python 3 with pytest, the existing GitHub client (vergil-tooling);
Forgejo Actions YAML (every repo).

**Spec:** [`spec.md`](spec.md), in this directory. Read it with this plan; section
numbers below (§7.2, §7.4, …) are the spec's.

## Global Constraints

- **Forgejo v17**, the version the forge runs today (§3.4). Nothing here pins or needs
  v18.
- **Tests fail first.** In every code task, the new tests are run and seen failing, for
  the reason they test, before the implementation is written; an unexpected pass is
  investigated, not accepted. A refactor pass follows the implementation, before the
  task validates.
- **The org is an input, everywhere, with no default.** Every vergil-services command
  that touches an org and every `vrg-cutover` subcommand requires the org by flag, and
  exits naming the flag when it is missing; no org name is written into code.
  `FORGE_ORG` is removed from the config (task 1a).
- **Every org and every repo on the forge is public inside the sealed instance; none
  is private.** Sign-in is still required for every view. `home` stays as the public scratch org for
  ad-hoc repos Vergil does not manage; nothing managed lives there.
- **The repo set is a fixed list**, never discovered: the 16 `vergil-project` repos
  checked out under `~/dev/projects/vergil-project/`, the same 16 as the delivery
  table's 11a–11p: `.github`, `docs`, `packages`, `vergil-actions`,
  `vergil-claude-plugin`, `vergil-containers`, `vergil-fixture-python-app`,
  `vergil-fixture-python-lib`, `vergil-fixture-rust-app`, `vergil-fixture-rust-lib`,
  `vergil-fixture-ts-app`, `vergil-fixture-ts-lib`, `vergil-python`, `vergil-services`,
  `vergil-tooling` and `vergil-vm`. These 16 are every repo in the `vergil-project`
  org, by the owner's statement; the set is fixed and is not checked against the org.
  `migrate` takes it explicitly (task 2); nothing lists the org's repos from the API.
- **On the host, the forge credential is the human's own,** as `gh`'s login is on
  GitHub today: git uses the human's keychain credential helper for the forge origin,
  and the forge client reads the human's token from
  `~/.config/vergil/forge-human-token` (mode `0600`, made by the human; the tooling
  only reads it). Inside an agent VM, the agent's injected guest token is the only
  forge credential. Nothing outside a guest resolves an identity or reads any
  identity's `forge_token_path`: those files exist on the host only for `vrg-vm` to
  inject (tasks 4, 5 and 7).
- **One test for "am I in an agent VM".** "Guest" in this plan means one of the agent
  VMs `vrg-vm` builds; "host" means the Mac. Every choice of forge credential between
  the two calls one function, `forge_access.in_guest() -> bool` (task 4): true when
  `/etc/vergil/vm-spec.fingerprint` exists, the file `vrg-vm` stamps into every guest
  it builds (`vm_guest.py`, `vm_cloud.py`) and the Mac never has. No task writes a
  check of its own. In a guest, a missing guest token is an error naming its path;
  nothing in a guest ever falls back to the host's credential.
- **An agent run on the host is the human's proxy, by design.** It acts on the forge as
  the human, with the human's credential and the human's rights, as it does on GitHub
  today. Every merge and release step in this plan is addressed to the human (§7.9). Agent work runs in the agent VMs under the agent identity;
  running an agent on the host is the human's exception, made when the work needs the
  human's access or the Mac itself. The human/agent account split (§7.10) is the split
  between the VMs and the human, never between the human and a host-side agent.
- **Names this plan fixes** (§8 leaves them to the builder): the migration account is
  `migrator`; the trial's throwaway org on the forge is `vergil-project-trial`, its repos
  deleted and the org left empty at the end of the trial (T1 step 11); the cutover's working files live in
  `build/cutover/<org>/` in the `.github` main clone (ignored by git) until they are
  committed (C1).
- **The fleet's accounts** (§7.3) are read from a TOML file passed as `--accounts
  <file>`, never from code. For this org it is committed at
  `cutover/vergil-project/accounts.toml` in vergil-project/.github (task 8b) and holds
  exactly these accounts, each a bare login with its GitHub account type:
  `wphillipmoore` (`User`), and `wphillipmoore-vergil-user`,
  `vergil-project-automation`, `dependabot` and `github-actions` (each `Bot`). An entry
  carrying `app/` or `[bot]` is refused. Logins are matched as the trust layer
  (`lib/trust.py`) matches them: a leading `app/` and a trailing `[bot]` are stripped,
  the comparison ignores case, as GitHub does, and the author's account type must match
  the entry's. A name match with the wrong type, or with no type, is outside.
- **Links map as §7.2 says.** Membership: the epic (or archive) *depends on* each task.
  Ordering: the blocked task *depends on* its blocker. The kind is told by the
  dependent issue's labels: `epic` or `archive` means membership, anything else means
  ordering.
- **The placeholder check's names:** workflow file `.forgejo/workflows/ci.yml`, workflow
  `name: ci`, one job with id `validate`, `on: pull_request`. Its status context, as task
  3 records it, is the one `protect-repo` requires (expected `ci / validate
  (pull_request)`). Fix-forward's real CI (F3) keeps the same names, so protection never
  changes when it replaces the placeholder.
- **Only the human merges** into `develop` and `main` on the forge until the merge
  identity exists (F4): until then the protection's merge whitelist names the `release`
  team only, and `protect-repo`'s read-back fails if it names anyone else (§7.4, §7.5).
  F4 changes the expected whitelist and its read-back together.
- **The migration's GitHub token** is fine-grained, limited to the org, read-only,
  short-lived, made per org by the human and passed to `bin/services migrate` as a file
  (mode `0600`) outside every repo; it is revoked once the org's verify is clean (§7.4).
  No step prints it, logs it or writes it to the data disk outside Forgejo's own task
  table, which `migrate` clears (task 2).
- **Outside content is deleted, not kept.** An outside item is any authored text (an
  issue or PR body, a comment, a review, a review comment, a release note) whose author
  is not a fleet account. C0 removes each one on GitHub, by kind: an issue, a comment
  and a review comment are deleted; a review and a PR body, which GitHub does not
  delete, have their text edited to empty. An outside item whose text is empty (or
  whitespace only) holds no authored text, so Capture does not list it and Verify does
  not count it. Content worth keeping is re-posted by the human before the freeze, so
  its author is a fleet account. The
  fallback, for the few items the human decides to keep as they are, is a kept pair:
  `keep = [{ ref = "<repo>#<N>", author = "<login>" }, ...]` in `decisions.toml`, which
  accepts every outside item by that author on that issue or PR. Nothing is kept by
  GitHub item id, since the migration gives comments, reviews and release notes new ids.
  Verify checks authors on the forge only where the API gives the original author:
  issue and PR bodies and comments. Reviews, review comments and release notes are
  covered by Capture (§7.3): it lists outside items of every kind on the frozen org,
  after C0, and the migration copies the org as Capture read it.
- **`migrator`'s content is history of unknown authorship.** The migration posts content
  whose author has no forge account as the migrating account. Content attributed to
  `migrator` is migrated history of unknown authorship, never fleet-authored: `migrator`
  is never in the accounts file, and it is locked once the cutover's verify is clean.
- **Advisory details never reach git or a GitHub issue.** `fold-advisories` holds them
  in memory and in one mode-`0600` file under `vrg-state-dir`, deleted once written
  (§7.3).
- **No GitHub workarounds on the Forgejo side** (§6): no continuation epics, proxy
  epics, trust layer or retry machinery in `lib/forgejo/`.
- **vergil-services is not released.** The human runs its CLI from the main clone at
  `develop`, as in epic #1996.

## Review Focus

1. **An issue number that does not exist on Forgejo** (an issue deleted or transferred
   on GitHub, so a link names a number the migration did not create). Expected: Replay
   refuses before writing anything, naming every missing ref; Verify reports each as a
   difference. Task 9 pins it.
2. **Replay run a second time, or after it stopped partway.** Expected: links already on
   Forgejo are left alone, the missing ones are written, and the summary counts both.
   Task 9 pins it.
3. **A `Blocked-by:` line naming a pull request, or naming an issue in an org that has
   not moved.** Expected: Capture lists it as a non-standard shape (the PR case) or a
   cross-org link (the other), and refuses to write the graph while the PR case is on
   any issue or the cross-org link is on an open issue. Task 8 pins both.
4. **An author whose login differs from a fleet account only by case, or by GitHub's
   `app/` prefix or `[bot]` suffix.** Expected: none of these alone makes content
   outside; a different name, or the right name with the wrong account type, always
   does. Task 8 pins all three login forms and the type rule against the accounts file.
5. **A repo's `origin` on the forge while a `github` remote is also set** (the shape of
   every clone after the cutover). Expected: the hook guard and `vrg-git` go by `origin`
   alone. Task 6 and task 5 pin it.
6. **`fold-advisories` on an advisory that tracks no issue, or one in another org.**
   Expected: an open (draft) one is refused, named, nothing written for it, and the
   rest go on; its exit is 1 if any was refused. A closed one is listed apart, and a
   moved original (a `Moved to:` line) is skipped and listed apart, neither changing the
   exit. Task 10 pins all three.

---

## Files

| Repo | File | Change | Task |
|---|---|---|---|
| vergil-services | `services/forgejo/app.ini.tmpl` | `FORCE_PRIVATE = false`; `[migrations]` settings | 1a, 2 |
| vergil-services | `services/forgejo/setup-accounts.sh`, `lib/config.sh`, `bin/services` | `--org` required, `FORGE_ORG` removed; orgs and repos public inside the instance; trial org | 1a |
| vergil-services | `bin/services` (`protect-repo`) | `--org` required | 1a |
| vergil-services | `bin/services` (`protect-repo`), `lib/forge_api.sh` | merge whitelist; read-back | 1b |
| vergil-services | `services/forgejo/versions.env`, `lib/forgejo.sh`, `lib/runner.sh`, `services/forgejo/runner/config.yaml` | the job images pinned by digest, the Node label | 1c |
| vergil-services | `lib/migrate.sh`, `bin/services` | `migration-account`, `egress`, `migrate`, `migrate-token-check` | 2 |
| vergil-services | `docs/decisions/0002-actions-spike.md` | the spike's answers | 3 |
| vergil-services | `docs/decisions/0003-migration-credential.md` | where Forgejo keeps the migration credential | 2 |
| vergil-services | `docs/decisions/0004-migration-egress.md` | the migration's egress rule | 2 |
| vergil-services | `scripts/bin/validate-custom` | per task 2 | 2 |
| vergil-services | `README.md`, `docs/operating.md`, `tests/check-*.sh` | per task | 1a–2 |
| vergil-tooling | `src/vergil_tooling/lib/forgejo/{__init__,client,issues,pulls}.py` | the Forgejo client | 4, 5 |
| vergil-tooling | `src/vergil_tooling/lib/vm_guest.py` (`inject_forge_access`) | the forge origin file written into the guest | 4 |
| vergil-tooling | `src/vergil_tooling/lib/forge_access.py` | `in_guest()` | 4 |
| vergil-tooling | `src/vergil_tooling/bin/vrg_forge_issue.py`, `bin/vrg_forge_pr.py` | the two commands | 4, 5 |
| vergil-tooling | `src/vergil_tooling/bin/vrg_git.py`, `lib/git.py` | forge remote auth, host and guest | 5 |
| vergil-tooling | `src/vergil_tooling/bin/vrg_hook_guard.py` | forge chosen by `origin` | 6 |
| vergil-tooling | `src/vergil_tooling/bin/vrg_tooling_install.py`, `lib/tooling_install.py`, `lib/vm_packages.py`, `lib/claude_marketplace.py`, `lib/vm_guest.py`, `lib/lima.py`, `lib/vm_cloud.py`, `bin/vrg_vm.py`, `bin/vrg_host.py`, `docs/site/docs/getting-started.md` | `--from-forge`, host and agent VMs; VM templates from the forge; the plugin marketplace on the forge | 7 |
| vergil-tooling | `src/vergil_tooling/lib/cutover/{graph,accounts,capture}.py`, `bin/vrg_cutover.py` | Capture | 8 |
| vergil-tooling | `src/vergil_tooling/lib/cutover/{replay,verify}.py` | Replay, Verify | 9 |
| vergil-tooling | `src/vergil_tooling/lib/cutover/advisories.py` | Fold advisories | 10 |
| vergil-tooling | `tests/vergil_tooling/…` mirroring each module | per task | 4–10 |
| vergil-tooling | `pyproject.toml` | the three entry points | 4, 5, 8 |
| .github | `cutover/vergil-project/accounts.toml` | the fleet's accounts | 8 |
| every repo | `.forgejo/workflows/ci.yml` | the placeholder check | 11a–11p |

## Delivery

Every task is filed under the epic, vergil-project/.github#2172, in the repo its PR
lands in. The plan task ID is the `Plan task:` key `file-tasks` writes.

| Task | Repo | Kind | What | Group | Blocked by |
|---|---|---|---|---|---|
| 1a | `vergil-project/vergil-services` | task | Any number of orgs, public inside the sealed instance | - | - |
| 1b | `vergil-project/vergil-services` | task | `protect-repo` per org, with only the human allowed to merge | - | 1a |
| 1c | `vergil-project/vergil-services` | task | The runner's job images, pinned by digest, and the Node label | - | - |
| 2 | `vergil-project/vergil-services` | task | The migration commands: account, outbound window, migrate, token clean-up | - | 1a |
| D1 | `vergil-project/vergil-services` | deployment | Deploy the forge settings and orgs to the live forge | - | 1a, 1b, 1c, 2 |
| 3 | `vergil-project/vergil-services` | task | The Actions spike and its decision record | - | D1 |
| 4 | `vergil-project/vergil-tooling` | task | The Forgejo client and `vrg-forge-issue` | - | - |
| 5 | `vergil-project/vergil-tooling` | task | `vrg-git` against a forge remote, and `vrg-forge-pr create` | - | 4 |
| 6 | `vergil-project/vergil-tooling` | task | The hook guard picks the forge from a repo's `origin` | - | - |
| 7 | `vergil-project/vergil-tooling` | task | Install tooling and the plugin from the forge by hand | - | 4 |
| 8 | `vergil-project/vergil-tooling` | task | `vrg-cutover capture` and the link graph file | - | - |
| 8b | `vergil-project/.github` | task | The fleet's accounts file for vergil-project | - | - |
| R1 | `vergil-project/vergil-tooling` | deployment | Release vergil-tooling with Capture | - | 8 |
| C0 | `vergil-project/.github` | deployment | Data clean-up and outside content decided, on GitHub | - | R1, 8b |
| 9 | `vergil-project/vergil-tooling` | task | `vrg-cutover replay` and `verify` | - | 4, 8 |
| 10 | `vergil-project/vergil-tooling` | task | `vrg-cutover fold-advisories` | - | 4 |
| R2 | `vergil-project/vergil-tooling` | deployment | Release vergil-tooling with the forge client and the cutover tools | - | 5, 6, 7, 9, 10 |
| 11a | `vergil-project/.github` | task | Placeholder check: .github | - | 3 |
| 11b | `vergil-project/docs` | task | Placeholder check: docs | - | 3 |
| 11c | `vergil-project/packages` | task | Placeholder check: packages | - | 3 |
| 11d | `vergil-project/vergil-actions` | task | Placeholder check: vergil-actions | - | 3 |
| 11e | `vergil-project/vergil-claude-plugin` | task | Placeholder check: vergil-claude-plugin | - | 3 |
| 11f | `vergil-project/vergil-containers` | task | Placeholder check: vergil-containers | - | 3 |
| 11g | `vergil-project/vergil-fixture-python-app` | task | Placeholder check: vergil-fixture-python-app | - | 3 |
| 11h | `vergil-project/vergil-fixture-python-lib` | task | Placeholder check: vergil-fixture-python-lib | - | 3 |
| 11i | `vergil-project/vergil-fixture-rust-app` | task | Placeholder check: vergil-fixture-rust-app | - | 3 |
| 11j | `vergil-project/vergil-fixture-rust-lib` | task | Placeholder check: vergil-fixture-rust-lib | - | 3 |
| 11k | `vergil-project/vergil-fixture-ts-app` | task | Placeholder check: vergil-fixture-ts-app | - | 3 |
| 11l | `vergil-project/vergil-fixture-ts-lib` | task | Placeholder check: vergil-fixture-ts-lib | - | 3 |
| 11m | `vergil-project/vergil-python` | task | Placeholder check: vergil-python | - | 3 |
| 11n | `vergil-project/vergil-services` | task | Placeholder check: vergil-services | - | 3 |
| 11o | `vergil-project/vergil-tooling` | task | Placeholder check: vergil-tooling | - | 3 |
| 11p | `vergil-project/vergil-vm` | task | Placeholder check: vergil-vm | - | 3 |
| T1 | `vergil-project/vergil-services` | validation | The trial migration and the readiness gate | - | D1, R2, C0, 11a, 11b, 11c, 11d, 11e, 11f, 11g, 11h, 11i, 11j, 11k, 11l, 11m, 11n, 11o, 11p |
| C1 | `vergil-project/.github` | deployment | Cutover | - | T1 |
| V1 | `vergil-project/.github` | validation | Day one: issue work and landing a change on the forge | - | C1 |
| F1 | `vergil-project/vergil-tooling` | task | Fix forward: issues as the working path | - | V1 |
| F2 | `vergil-project/vergil-tooling` | task | Fix forward: git auth and `vrg-git` hardened | - | V1 |
| F3 | `vergil-project/vergil-tooling` | task | Fix forward: the minimal CI, replacing the placeholder | - | F2 |
| F4 | `vergil-project/vergil-services` | task | Fix forward: the merge identity and auto-merge | - | F3 |
| F5 | `vergil-project/vergil-tooling` | task | Fix forward: the human release path on the forge | - | F3 |
| V2 | `vergil-project/.github` | validation | Every repo runs the full loop on Forgejo | - | F1, F3, F4, F5 |
| doc-review | `vergil-project/vergil-tooling` | task | Documentation review: forgejo-migration | - | V2 |
| retrospective | `vergil-project/.github` | retrospective | Retrospective: forgejo-migration | - | doc-review |

<!-- vrg-diagram:task-graph -->
```mermaid
flowchart TD
    n1a["1a<br/>vergil-project/vergil-services"]
    n1b["1b<br/>vergil-project/vergil-services"]
    n1c["1c<br/>vergil-project/vergil-services"]
    n2["2<br/>vergil-project/vergil-services"]
    nD1["D1<br/>vergil-project/vergil-services"]
    n3["3<br/>vergil-project/vergil-services"]
    n4["4<br/>vergil-project/vergil-tooling"]
    n5["5<br/>vergil-project/vergil-tooling"]
    n6["6<br/>vergil-project/vergil-tooling"]
    n7["7<br/>vergil-project/vergil-tooling"]
    n8["8<br/>vergil-project/vergil-tooling"]
    n8b["8b<br/>vergil-project/.github"]
    nR1["R1<br/>vergil-project/vergil-tooling"]
    nC0["C0<br/>vergil-project/.github"]
    n9["9<br/>vergil-project/vergil-tooling"]
    n10["10<br/>vergil-project/vergil-tooling"]
    nR2["R2<br/>vergil-project/vergil-tooling"]
    n11a["11a<br/>vergil-project/.github"]
    n11b["11b<br/>vergil-project/docs"]
    n11c["11c<br/>vergil-project/packages"]
    n11d["11d<br/>vergil-project/vergil-actions"]
    n11e["11e<br/>vergil-project/vergil-claude-plugin"]
    n11f["11f<br/>vergil-project/vergil-containers"]
    n11g["11g<br/>vergil-project/vergil-fixture-python-app"]
    n11h["11h<br/>vergil-project/vergil-fixture-python-lib"]
    n11i["11i<br/>vergil-project/vergil-fixture-rust-app"]
    n11j["11j<br/>vergil-project/vergil-fixture-rust-lib"]
    n11k["11k<br/>vergil-project/vergil-fixture-ts-app"]
    n11l["11l<br/>vergil-project/vergil-fixture-ts-lib"]
    n11m["11m<br/>vergil-project/vergil-python"]
    n11n["11n<br/>vergil-project/vergil-services"]
    n11o["11o<br/>vergil-project/vergil-tooling"]
    n11p["11p<br/>vergil-project/vergil-vm"]
    nT1["T1<br/>vergil-project/vergil-services"]
    nC1["C1<br/>vergil-project/.github"]
    nV1["V1<br/>vergil-project/.github"]
    nF1["F1<br/>vergil-project/vergil-tooling"]
    nF2["F2<br/>vergil-project/vergil-tooling"]
    nF3["F3<br/>vergil-project/vergil-tooling"]
    nF4["F4<br/>vergil-project/vergil-services"]
    nF5["F5<br/>vergil-project/vergil-tooling"]
    nV2["V2<br/>vergil-project/.github"]
    ndoc_review["doc-review<br/>vergil-project/vergil-tooling"]
    nretrospective["retrospective<br/>vergil-project/.github"]
    n1a --> n1b
    n1a --> n2
    n1a --> nD1
    n1b --> nD1
    n1c --> nD1
    n2 --> nD1
    nD1 --> n3
    n4 --> n5
    n4 --> n7
    n8 --> nR1
    nR1 --> nC0
    n8b --> nC0
    n4 --> n9
    n8 --> n9
    n4 --> n10
    n5 --> nR2
    n6 --> nR2
    n7 --> nR2
    n9 --> nR2
    n10 --> nR2
    n3 --> n11a
    n3 --> n11b
    n3 --> n11c
    n3 --> n11d
    n3 --> n11e
    n3 --> n11f
    n3 --> n11g
    n3 --> n11h
    n3 --> n11i
    n3 --> n11j
    n3 --> n11k
    n3 --> n11l
    n3 --> n11m
    n3 --> n11n
    n3 --> n11o
    n3 --> n11p
    nD1 --> nT1
    nR2 --> nT1
    nC0 --> nT1
    n11a --> nT1
    n11b --> nT1
    n11c --> nT1
    n11d --> nT1
    n11e --> nT1
    n11f --> nT1
    n11g --> nT1
    n11h --> nT1
    n11i --> nT1
    n11j --> nT1
    n11k --> nT1
    n11l --> nT1
    n11m --> nT1
    n11n --> nT1
    n11o --> nT1
    n11p --> nT1
    nT1 --> nC1
    nC1 --> nV1
    nV1 --> nF1
    nV1 --> nF2
    nF2 --> nF3
    nF3 --> nF4
    nF3 --> nF5
    nF1 --> nV2
    nF3 --> nV2
    nF4 --> nV2
    nF5 --> nV2
    nV2 --> ndoc_review
    ndoc_review --> nretrospective
```
<!-- /vrg-diagram:task-graph -->

- **No groups and no coordinated release.** Every vergil-tooling task is releasable on
  its own: each adds a command or a module nothing yet calls, or (task 6) changes the
  guard only for a repo whose `origin` is the forge, which none is until the cutover.
  vergil-services is never released. Each placeholder task is one file in one repo.
- **One epic, through fix-forward.** Fix-forward stays in this epic and is not split
  into a follow-on: §7.10's done criterion is the full loop on Forgejo for every repo,
  so the epic is done only when V2 passes, and closing it at the cutover would close it
  with the forge's tooling still unproven.
- **The fix-forward tasks are reactive** (§7.10). F1–F5 name each step of §7.6 and what
  it must reach; how is settled when the task starts, from what broke, and each may file
  further tasks under the epic (on the forge, by hand, until F1 makes that work). F3
  files one task per repo for the CI that replaces each placeholder, as the
  documentation review does for docs.
- **F4 may be deferred** by the human at the end of the epic (§7.6 step 4). Then it is
  closed as not planned, an intake item is filed for it, and V2 checks the loop with the
  human merging.
- **No fixture runs.** No change to language support, container images, shared CI
  workflows or release tooling ships to the fixtures: each fixture gets only its own
  placeholder file.
- **No `dev-` image validation.** No step runs against freshly published images.
- **No follow-on brainstorm task.** The follow-on epics are already named in §5 and
  filed as planning items (the tracking model, docs publishing
  vergil-project/.github#2185, the v18 upgrade vergil-project/.github#2186).

**Security advisories.** Thirty-six advisories track the planning issue. `file-tasks`
retargets each from the planning issue to the tasks that implement its requirement, or,
for one whose change is to the spec's wording alone, to the documentation task
vergil-project/.github#2173 (`docs` below). All
are vergil-project `.github` advisories and every task is in that org.

| Advisory | Tasks |
|---|---|
| GHSA-8rv7-jmc8-w7qg | 2, 4, 8, 9, C0, T1 |
| GHSA-g365-cw87-c3r7 | 1b, T1, C1 |
| GHSA-c82q-8j49-m8fm | 2, C1, F5 |
| GHSA-wh38-ww64-f26g | 5, F3, F4 |
| GHSA-m666-9m6j-gf2j | 8, 9 |
| GHSA-vq7m-r25v-wvq3 | C1 |
| GHSA-63r8-r5r3-fgw5 | 1b, 11a, 11b, 11c, 11d, 11e, 11f, 11g, 11h, 11i, 11j, 11k, 11l, 11m, 11n, 11o, 11p, T1, C1 |
| GHSA-3f36-w6jh-qxf3 | 2, T1, C1 |
| GHSA-v7vg-4rx8-q89q | 8, 9, C1 |
| GHSA-q2cf-cxh5-hmcj | 10, C1 |
| GHSA-w36j-ch5q-3j66 | 8, 8b, 9 |
| GHSA-p8jx-3xrm-38p3 | 1b, T1 |
| GHSA-6xqv-fppf-x2fm | F4 |
| GHSA-xc4p-h635-3q3w | 2, T1 |
| GHSA-6cjm-qg36-v52p | 2, T1, C1 |
| GHSA-r2h7-wx26-fjfx | 2, T1 |
| GHSA-f79r-j9c7-wrrh | 3 |
| GHSA-233c-jw26-6q7v | 8, 8b, 9 |
| GHSA-7794-rff6-mx95 | 1c |
| GHSA-3264-c7g9-389v | 2, T1, C1 |
| GHSA-4rpm-vf3f-mmgg | 4, 9, C0 |
| GHSA-4w7j-m9f3-jprx | F4 |
| GHSA-5r88-4hqp-wf29 | 2, C1 |
| GHSA-78jq-7v8w-vprf | C1 |
| GHSA-8prf-m667-58qm | 2, T1, C1 |
| GHSA-cwwp-mc57-m8pj | 2, T1 |
| GHSA-h594-rw3f-37cx | 5 |
| GHSA-j64r-cjhm-xf3p | 10, C1 |
| GHSA-jx84-r5jm-9p3c | F1 |
| GHSA-mc76-j27p-r9m8 | docs |
| GHSA-p67q-pjrr-wvvw | 4, 5 |
| GHSA-pc6v-3rx2-3gpx | 4, 5, 7 |
| GHSA-pcqv-26hv-7cmq | 8, 9, C0 |
| GHSA-q37f-36fm-7g7p | C1 |
| GHSA-v8vw-m9rq-qr5m | 4, 5, 7, T1 |
| GHSA-xc63-q4qc-9f49 | 8, 9, C0 |

At the cutover, `fold-advisories` (C1 step 6) writes each advisory onto the Forgejo
copies of the tasks it then tracks and closes it on GitHub.

## Reset points

1. **D1: the human deploys vergil-services to the live forge.** Once 1a, 1b, 1c and 2
   have merged, the human pulls `develop` in the vergil-services main clone on the Mac
   and runs D1's human-run steps.
2. **R1: release vergil-tooling** once task 8 has merged, so C0 can start:
   `cd ~/dev/projects/vergil-project/vergil-tooling && vrg-release`.
3. **C0: the human's decisions on GitHub.** The clean-up needs the human for every
   cross-org link on an open issue, every case outside the standard fixes, and every
   outside-authored item.
4. **R2: release vergil-tooling** once 5, 6, 7, 9 and 10 have merged:
   `cd ~/dev/projects/vergil-project/vergil-tooling && vrg-release`.
5. **T1: the trial migration.** The human makes the trial's GitHub token and sets up
   their own forge credential on the Mac (keychain helper and token file), runs the
   services commands on the Mac, and owns the gate. Once it passes, **the human sets the
   day**.
6. **C1: the cutover.** The human runs it end to end, with the coordinator and host
   sessions (§7.9).
7. **F1–F5 and V2: fix forward.** Each step needs the human: tooling, plugin and VM
   template fixes are installed by hand from the forge, on the Mac and in the agent VMs
   (task 7's path; the marketplace declaration already points at the forge from C1
   step 8), every merge is the human's until F4,
   and F5's releases are the human's.

---

### Task 1a: Any number of orgs, public inside the sealed instance (vergil-services)

§7.4, "Forge settings" and "Any number of orgs".

**Files:** `services/forgejo/app.ini.tmpl`, `services/forgejo/setup-accounts.sh`,
`lib/config.sh`, `bin/services`, `README.md`, `docs/operating.md`,
`tests/check-setup-accounts.sh`, `tests/check-config.sh`, `tests/check-forgejo-stack.sh`,
`tests/check-bootstrap.sh` (its `FORCE_PRIVATE` assertion), `tests/check-lock.sh` (the
commands it runs take `--org`), `tests/check-protect-repo.sh`.

**Interfaces:**

- Produces: `bin/services setup-accounts --org <org> [--org <org>]...` (at least one;
  none exits 2 naming `--org`); for each org, the org owned by the human account with
  `visibility: public`, its `release` and `agents` teams with today's units and rights,
  and the agent account in `agents`. The function `_setup_org <org>` replaces the
  private-org check: a missing org is created `public`; an existing `private` org is
  switched to `public`, with its own line in the output (`changed the organization <org>
  from private to public`), and read back; any other visibility is refused, naming it.
  Then every repo of the org that is private is switched to public, one line each
  (`changed the repository <org>/<repo> from private to public`), and read back: no
  repo on the forge is private, so nothing that depends on visibility (cross-repo
  workflows and actions, task 3) has a private case.
- `app.ini`: `[repository] DEFAULT_PRIVATE = public`, so a repo created later starts
  public.
- `FORGE_ORG` is removed from `lib/config.sh`, its defaults and the keys `config.env`
  may set, and from every place that reads it, in this task, so `develop` never has a
  reader of a removed key: `bin/services protect-repo --org <org> <repo>
  --require-check <context>...` (`--org` required; none exits 2 naming it) takes it in
  its place, sending to `/repos/<org>/<repo>/…`, and task 1b adds the merge whitelist;
  `bin/services update-agents-units --org <org> [--org <org>]...`
  (required, may repeat; none exits 2 naming `--org`) reads and updates each org's
  teams; setup's scope-refusal probe (the agent token cannot create a repository in an
  org) runs once for each `--org`. A `config.env` that still sets `FORGE_ORG` makes
  `config_load` exit 1 with a message naming the key and saying to remove the line,
  never a generic unknown-key error.

- [ ] **Step 1: tests.** In `tests/check-setup-accounts.sh`: `setup-accounts --org
  vergil-project --org vergil-project-trial` creates both orgs `public` with both teams
  and the agent in each `agents` team (stubbed API, asserting the request bodies); an
  existing `private` org is switched to `public`, the output names the change and the
  read-back is checked; a private repo in an org is switched to `public`, the output
  names it and the read-back is checked; a second run changes nothing; with no `--org`
  it exits 2 naming the flag; the scope-refusal probe runs once for each `--org`;
  `update-agents-units --org a --org b` reads and updates both orgs' teams, and with no
  `--org` exits 2 naming the flag. In `tests/check-config.sh`: `FORGE_ORG` is no longer
  set; a `config.env` holding `FORGE_ORG=home` makes `config_load` exit 1 naming the key
  and the removal. In `tests/check-forgejo-stack.sh`: the rendered `app.ini` has
  `FORCE_PRIVATE = false`, `DEFAULT_PRIVATE = public` and still `REQUIRE_SIGNIN_VIEW =
  true`, and `tests/check-bootstrap.sh` asserts the same. In
  `tests/check-protect-repo.sh`: `protect-repo --org vergil-project-trial` sends to
  `/repos/vergil-project-trial/<repo>/…`, and with no `--org` exits 2 naming the flag.
  `tests/check-lock.sh` passes `--org` to the commands it runs.
- [ ] **Step 2:** implement; `--org` may repeat and is required.
- [ ] **Step 3:** `README.md` and `docs/operating.md`: the org rule (every org and
  every repo public inside the sealed instance, sign-in still required for every view; `home` the scratch
  org for unmanaged ad-hoc repos) replaces the private-org rule, naming epic #2172
  §7.4.
- [ ] **Step 4:** `vrg-container-run -- vrg-validate` passes; commit.

### Task 1b: `protect-repo` per org, with only the human allowed to merge (vergil-services)

§7.4, "A placeholder check"; §7.5 step 4.

**Files:** `bin/services`, `lib/forge_api.sh`, `tests/check-protect-repo.sh`,
`README.md`.

**Interfaces:**

- Consumes: `protect-repo --org <org>` from task 1a.
- Produces: on `develop` and `main`, besides today's settings: `enable_merge_whitelist: true` and
  `merge_whitelist_teams: ["<release team>"]`, `merge_whitelist_usernames: []`. The
  read-back (`_protect_readback`) fails, naming the field, when the whitelist is off or
  names anything else.

- [ ] **Step 1: tests:** the request body for each branch carries the three fields; a
  read-back with `enable_merge_whitelist: false`, or with an extra user or team, exits 1
  naming `merge whitelist`; today's tag protection is unchanged.
- [ ] **Step 2:** implement; README's protection section names the whitelist.
- [ ] **Step 3:** `vrg-validate` passes; commit.

### Task 1c: The runner's job images, pinned by digest, and the Node label (vergil-services)

§3.3, §7.4 "Forge settings".

**Files:** `services/forgejo/versions.env`, `lib/forgejo.sh` (`forgejo_versions_load`),
`lib/runner.sh`, `services/forgejo/runner/config.yaml`, `tests/check-runner.sh`,
`tests/check-forgejo-stack.sh`, `README.md`.

Every job image follows `versions.env`'s pin rule (`<image>:<tag>@sha256:<digest>`,
never a tag alone), the existing `debian` one included, which `lib/runner.sh` writes
today as a tag alone.

- [ ] **Step 1: tests:** `forgejo_versions_load` accepts and sets `JOB_IMAGE_DEBIAN`
  and `JOB_IMAGE_NODE`, refuses either as a tag alone, and still refuses an unknown
  key; `runner_label_names`, run after the pins are loaded, yields `debian,node`; the
  rendered `runner/config.yaml` has `runner.labels` as a two-element array, `debian`
  mapped to the `JOB_IMAGE_DEBIAN` value and `node` to `JOB_IMAGE_NODE`.
- [ ] **Step 2:** in `versions.env`, add
  `JOB_IMAGE_DEBIAN=docker.io/library/debian:bookworm-<date>@sha256:<digest>` and
  `JOB_IMAGE_NODE=docker.io/library/node:<22 LTS>-bookworm@sha256:<digest>` (the
  current tags and digests when the task is run); `forgejo_versions_load` knows both
  keys and requires them. `RUNNER_LABELS` stops being a constant set when the file is
  sourced: a function builds it from the loaded pins, comma-joined, as
  `runner_label_names` splits it (`debian:docker://${JOB_IMAGE_DEBIAN},node:docker://${JOB_IMAGE_NODE}`).
  `runner/config.yaml` renders one array element per label in place of the single
  `"@@RUNNER_LABELS@@"` element.
- [ ] **Step 3:** README names the two job images and the pin rule; `vrg-validate`
  passes; commit.

### Task 2: The migration commands (vergil-services)

§3.1, §7.4 ("A migration account", "The migration's outbound access", "The migration's
GitHub credential", "The services schedule suspended"), §7.5 steps 3 and 5.

**Files:** `lib/migrate.sh` (new), `bin/services`, `services/forgejo/app.ini.tmpl`,
`docs/decisions/0003-migration-credential.md` (new),
`docs/decisions/0004-migration-egress.md` (new), `tests/check-migrate.sh` (new), `scripts/bin/validate-custom`, `README.md`,
`docs/operating.md`.

**Interfaces:**

- Produces, each under the lifecycle lock:
  - `bin/services migration-account create|lock|status`: an admin account `migrator`,
    its token in `~/.config/vergil-services/migrator-token` (mode `0600`); `lock` sets
    `prohibit_login`, deletes its tokens and the file; `status` prints `absent`,
    `active` or `locked`. `create` makes the account from `absent`, and re-activates it
    from `locked` (clears `prohibit_login`, mints a new token to the file), so the items
    the trial attributed to it are never orphaned; from `active` it refuses, naming
    `lock`, so a token is never minted twice.
  - `bin/services egress open|close|status`: a pair of runtime nftables rules in the VM
    that lets the Forgejo container alone reach the outside, and logs each new
    destination (address and SNI or Host where readable) to
    `~/.config/vergil-services/egress-<UTC stamp>.log` on the Mac. Both rules:
    - are **inserted at the top** of `table inet services_fw` chain `forward`, ahead of
      its drops (vergil-services ca87fc4), since a drop in any base chain on the hook is
      final and a rule in a table or chain of its own would never match. The replies
      need their own rule: they arrive on the shared interface addressed to the
      container, and the chain's `iifname $SHARED_IF ip daddr @svc_nets` drop has no
      `ct state` qualifier. `open` keeps both handles;
    - match **only the Forgejo container's current address** on the network it routes
      out of, read live at `open` (container addresses are not fixed); never a subnet,
      `@svc_nets`, or any address on forge-internal, so Postgres and every other
      container stay closed.

    The outbound rule matches that address as source, with TCP 443, plus DNS (UDP and
    TCP 53) to an upstream resolver named in the rule, never a resolver local to the VM
    (that traffic takes the `input` hook, where the services drop it, and a `forward`
    rule never sees it). The reply rule matches that address as destination with `ct
    state established,related`, so it admits only replies to connections the container
    opened. `close` deletes both rules by their handles; `status` shows both, their
    handles and their matches. Never written to `lima/services.yaml`, so a VM restart
    drops them. `up` refuses
    while a log has an `open` with no `close`, naming `egress close`. The rule, and how
    it fits the "offline by decision" ruling and `OFFLINE_MODE`, is recorded in
    `docs/decisions/0004-migration-egress.md`, against vergil-project/vergil-services#67.
  - `bin/services migrate --org <forge-org> --from <github-org> --token-file <file>
    --repo <name> [--repo <name>]...`: `--repo` is required (none exits 2 naming it),
    and the repos are exactly those given, from the fixed list (Global Constraints);
    nothing lists the GitHub org's repos. For each, `POST /repos/migrate` as `migrator` with `service: github`, `mirror:
    false`, `private: false`, and issues, labels, milestones, pull requests, releases and
    wiki on. It refuses if the repo exists in `<forge-org>`, if `egress` is closed, or if
    the token file is not mode `0600`. It prints, per repo, its start, end and seconds,
    and a total. After each repo's migration has finished, it deletes that migration's
    row from Forgejo's `task` table if one is present (the repo's migration task, run by
    `migrator`), whatever form Forgejo stored the credential in, then runs
    `migrate-token-check`. It stops on a migration task that is still running, deleting
    nothing. Whether the API path leaves a row at all, and where the credential lands,
    is what step 0's record says; the clean-up is written to hold either way.
  - `bin/services migrate-token-check --token-file <file>`: exits 1 if any migration
    row is left in the `task` table, naming it, if the token's text is found anywhere
    in Forgejo's database (a `pg_dump --data-only` piped through `grep -F -c`, run in
    the VM, never printed), naming the table and row, or if any place step 0's record
    names as holding the credential (an encrypted payload field, say) is non-empty.
- `app.ini`: `[migrations] ALLOWED_DOMAINS = github.com,api.github.com,codeload.github.com,objects.githubusercontent.com,*.githubusercontent.com`,
  `ALLOW_LOCALNETWORKS = false`.

- [ ] **Step 0: where the credential lands, from evidence.** On a throwaway Forgejo
  v17 instance (as decision record `0001`'s spike ran), migrate one small public
  GitHub repo through `POST /repos/migrate` with a token, then read the database:
  whether a `task` row exists during and after the migration, its payload, the repo's
  stored clone URL, and any other place the token or an encrypted form of it is kept.
  Record what was run and seen in `docs/decisions/0003-migration-credential.md` (new),
  and write the clean-up and `migrate-token-check` to it. The token is revoked once the
  probe ends.
- [ ] **Step 1: tests** (stubbed API and VM): `migrate` refuses an existing repo, a
  closed egress and a `0644` token file; it sends the request body above as `migrator`;
  the token never appears in stdout, stderr or any file it writes; `migrate` deletes the
  finished migration's `task` row when there is one, does nothing and succeeds when
  there is none, and refuses to delete a running one; `migrate-token-check` exits 1 on
  a stubbed database holding the credential in each place step 0's record names;
  `migrate-token-check` exits 1 on a stubbed database holding a migration `task` row,
  exits 1 on a stubbed dump holding the token, and 0 after `migrate`'s clean-up;
  `migration-account lock` leaves `prohibit_login: true` and no token; `create` after
  `lock` leaves `prohibit_login: false`, a new `0600` token file and `status` `active`;
  `create` on an `active` account refuses and mints nothing; `up` refuses with an open
  egress log; `migrate` with no `--repo` exits 2 naming it, and sends exactly the repos
  given, with no call listing the org's repos; `egress open` inserts its two rules first
  in `services_fw forward`, ahead of every drop: the outbound rule matching one source
  address (the container's, read at `open`) with TCP 443 and DNS to the upstream
  resolver only, and the reply rule matching that address as destination with `ct state
  established,related` only; neither matches a subnet, set or forge-internal address;
  `egress close` removes both by their handles and leaves the chain as it was; `status`
  shows both.
- [ ] **Step 2:** implement.
- [ ] **Step 3:** `docs/operating.md`: the per-org migration procedure (§7.4, repeated
  for each org): token made, schedule removed, backup, account, egress open, migrate,
  egress close, token check, protect, verify, then account locked, token revoked,
  backup, restore test on that backup, schedule installed.
- [ ] **Step 4:** `vrg-validate` passes; commit.

### Task D1: Deploy the forge settings and orgs to the live forge (deployment)

- **Intro:** makes 1a, 1b, 1c and 2 live, so the spike (3) and the trial (T1) can run.
  `Mode: live-change`.
- **Preconditions:** 1a, 1b, 1c and 2 merged (`vrg-gh issue view` each: closed as
  completed). The human attests a backup taken with `bin/services backup` before the
  first step.
- **Procedure:**
  1. Owner: `cd ~/dev/projects/vergil-project/vergil-services && vrg-git pull` then
     `bin/services rebuild`. Check: `bin/services status` exits 0 and the forge serves
     `app.ini` with `FORCE_PRIVATE = false`. Rollback: `bin/services restore` of the
     attested backup.
  2. Owner: `bin/services setup-accounts --org home --org vergil-project --org
     vergil-project-trial`. Check: each org, `home` included, reads back `public`, with
     both teams; the output names `home`'s change from private to public and each of
     its repos it switched; the forge's repo list (`/api/v1/repos/search` as the admin)
     shows no private repo in any org. Rollback: delete the two new orgs in the web UI;
     `home` and its repos stay public (nothing there depends on being private).
  3. Owner: rerun V1's unauthenticated-read check from epic #1996 (an anonymous `curl` of
     `/api/v1/orgs/vergil-project`, `/explore/repos` and a repo page returns no content).
     Check: none returns org or repo data. Rollback: step 1's.
  4. Owner: read the forge's runner list (`/api/v1/admin/runners`). Check: the runner
     reports the `debian` and `node` labels. Rollback: step 1's.
- **Backout:** restore the attested backup.
- **Acceptance:** all four checks pass.

### Task 3: The Actions spike and its decision record (vergil-services)

§7.4, "The Actions spike".

**Files:** `docs/decisions/0002-actions-spike.md` (new), and throwaway workflows in the
`home/playground` repo on the forge, removed at the end.

The record answers each question with what was run and what was seen, as `0001` does:

1. Cross-repo reusable workflows and actions on a public org, inside the sealed
   instance: resolved and run, or not, and how they are referenced.
2. Action and image resolution: what a job's `uses:` and its job image are fetched
   from at run time, over the route the runner's jobs have today (vergil-services
   `lima/services.yaml`, the `job_out` chain), and what the forge would have to mirror
   (`DEFAULT_ACTIONS_URL`, the images) to serve them itself. The record states the
   decision this epic takes: jobs keep that route for now, and serving actions and
   images from the forge, with the route closed, is follow-on work outside this epic.
   F3's CI follows the record.
3. The `node` label: `actions/checkout` runs on it.
4. Artifacts and commit statuses: the exact status context a job of workflow `ci`, job
   `validate`, on `pull_request` posts (recorded as `PLACEHOLDER_CONTEXT`).
5. A PR merged into a non-default branch (`develop`) with `Closes
   home/<other-repo>#<n>` closes that issue.
6. A repo carrying both `.forgejo/workflows/ci.yml` and `.github/workflows/*.yml` runs
   only the first.
7. Whether a shared-workflow repo exists on the forge, and its name.

- [ ] **Step 1:** run each probe; record it.
- [ ] **Step 2:** remove the throwaway workflows; `vrg-validate` passes; commit.

### Task 4: The Forgejo client and `vrg-forge-issue` (vergil-tooling)

§7.4, "A minimal Forgejo issue client"; §7.2.

**Files:** `src/vergil_tooling/lib/forgejo/__init__.py`, `client.py`, `issues.py`;
`src/vergil_tooling/bin/vrg_forge_issue.py`; `src/vergil_tooling/lib/vm_guest.py`;
`src/vergil_tooling/lib/forge_access.py` (`in_guest()`); `pyproject.toml`; tests
mirroring each.

**Interfaces:**

- Consumes: `lib.forge_access.read_forge_origin(path) -> str`; `lib.epics.IssueRef`.
- Agent VMs do not mount the host's `~/.config`, so the forge's inputs must also exist
  in the guest:
  - `inject_forge_access` also writes the forge origin file
    (`services_forge_origin_path()`, `~/.config/vergil/services-forge-origin`) into
    the guest, beside the token it already writes at `~/.config/vergil/forge-token`.
    The git credential helper it already installs for the forge origin
    (`_set_git_helper`, reading that token file at call time) and `fj`'s credential
    stay as they are, for plain git and `fj` in the guest. `vrg-git` and the
    marketplace clone carry their own per-call credential and do not depend on the
    helper (tasks 5 and 7).
  - `forge_client()` reads the token from the guest's `~/.config/vergil/forge-token`
    when `in_guest()` is true, and from the human's `~/.config/vergil/forge-human-token`
    otherwise (Global Constraints). It never resolves an identity and never reads an identity's
    `forge_token_path`. It fails, naming the path it looked at, when that file holds no
    token.
- Produces:
  - `class ForgejoError(Exception)` with `status: int`, `method: str`, `path: str`,
    `message: str`; `class BlockedCloseError(ForgejoError)` with `blockers:
    list[IssueRef]`.
  - `class ForgejoClient(origin: str, token: str)`, `request(method: str, path: str, *,
    json: object | None = None, ok: tuple[int, ...] = (200,)) -> object`; paginates
    `GET` lists with `page`/`limit` when `paged=True`. Any status outside `ok` raises
    `ForgejoError`; no retry.
  - `forge_client() -> ForgejoClient`.
  - `forge_access.in_guest() -> bool`: true when `/etc/vergil/vm-spec.fingerprint`
    exists, false otherwise (Global Constraints). The path is one module constant,
    which tests point at a temporary file to build a guest-shaped or host-shaped
    machine. `forge_client()`, `_git_auth_env` (task 5) and the forge install and
    marketplace auth (task 7) all call it.
  - `@dataclass(frozen=True) ForgeIssue(ref: IssueRef, title: str, body: str, state:
    str, labels: frozenset[str], author: str, original_author: str | None, is_pull:
    bool)`; `ForgeComment(id: int, body: str, author: str, original_author: str |
    None)`.
  - In `issues.py`: `get_issue(c, ref) -> ForgeIssue`, `list_comments(c, ref) ->
    list[ForgeComment]`, `create_issue(c, repo: str, title: str, body: str, labels:
    list[str]) -> IssueRef`, `comment(c, ref, body) -> int`, `add_labels(c, ref,
    labels)`, `remove_label(c, ref, label)`, `close(c, ref)` (412 → `BlockedCloseError`
    with the open blockers read from `dependencies`), `dependencies(c, ref) ->
    list[IssueRef]`, `blocks(c, ref) -> list[IssueRef]`, `add_dependency(c, dependent,
    blocker)` (a no-op if present), `remove_dependency(c, dependent, blocker)`.
  - `vrg-forge-issue read <owner>/<repo>#<N> [--json]` (body and comments, each under
    its author, with `original author: <name>` whenever set), `create --repo … --title
    … --body-file … [--label …]… [--epic <ref>] [--blocked-by <ref>]…` (writes
    membership and ordering as §7.2 says), `comment`, `label add|remove`, `close`, `dep
    add|remove|list`.

- [ ] **Step 1: tests** against a recorded-response fake of the API:
  `test_close_with_open_blocker_raises_blocked_close` (412 → `BlockedCloseError`, its
  `blockers` the open ones); `test_create_with_epic_adds_membership` (the epic depends
  on the new issue); `test_create_with_blocked_by_adds_ordering`;
  `test_add_dependency_twice_is_noop`; `test_read_shows_original_author`;
  `test_non_ok_status_raises_with_path` (no retry, one request);
  `test_inject_forge_access_writes_origin_file`;
  `test_client_in_guest_uses_guest_token` (a guest-shaped home: the guest token and
  origin files present, no host `forge_token_path`);
  `test_client_on_host_uses_human_token_never_agent_token` (a host-shaped home holding
  the human's token file and agent identities with `forge_token_path` files: the
  human's token is sent, no agent token is read);
  `test_in_guest_true_only_with_fingerprint_file`;
  `test_client_in_guest_without_token_fails_never_uses_host_token` (the fingerprint
  present, the guest token missing, the human's token file present: an error naming
  the guest token's path, and the human's token never read).
- [ ] **Step 2:** implement.
- [ ] **Step 3:** `vrg-validate` passes; commit.

### Task 5: `vrg-git` against a forge remote, and `vrg-forge-pr create` (vergil-tooling)

§7.4, "Landing a change on day one".

**Files:** `src/vergil_tooling/bin/vrg_git.py`, `src/vergil_tooling/lib/git.py` (`_git_auth_env`);
`src/vergil_tooling/lib/forgejo/pulls.py`; `src/vergil_tooling/bin/vrg_forge_pr.py`;
`pyproject.toml`; tests.

**Interfaces:**

- Consumes: `ForgejoClient`, `forge_client()`, `in_guest()` (task 4), which decides
  "in a guest" and "on the host" below.
- Produces:
  - `forge_remote(repo_root: Path) -> bool`: `origin`'s URL starts with the forge's
    origin (`read_forge_origin`). Only `origin` counts. A missing origin file means no
    forge is configured on this machine: the result is `False`, never an error. An
    origin file that exists but is malformed still exits 1, as `read_forge_origin` does.
  - For a forge `origin`, `_git_auth_env` (`lib/git.py`) sends no GitHub token, and:
    - **in a guest**, gives git the agent's guest token
      (`~/.config/vergil/forge-token`) as an `http.<forge origin>.extraHeader` (HTTP
      basic auth with the token, the pattern it already uses for GitHub), with no token
      written to any git config; a missing guest token fails, naming the path;
    - **on the host**, adds no header: git authenticates with the human's own
      credential, the keychain credential helper the human sets up once for the forge
      origin (Global Constraints), as git uses the human's `gh` login for GitHub today.
      This covers the vergil-services recovery clone kept current from the forge (§7.7)
      and C1 step 8's PR. With `GIT_TERMINAL_PROMPT=0`, a missing human credential fails
      at once rather than prompting.

    It never resolves an identity or reads an identity's `forge_token_path` outside a
    guest.
  - For a forge `origin`, `vrg_git.py` skips the GitHub installation-token lookup
    (`github.get_installation_token`) for every remote subcommand, so no GitHub org is
    looked for and none is required; `_git_auth_env` above is `vrg-git`'s auth path.
    In a guest, its per-call header works whether or not the guest's git credential
    helper (task 4) is present.
  - Each push guard, for a forge `origin`: the push deny-list, frozen branch and
    protected branch apply unchanged. The push-target check (`_push_target_refusal`)
    accepts a push only to the configured `origin` remote, whose every push URL is the
    same forge repository as `origin`, and refuses a URL, a path or any other remote,
    as it does for GitHub. The open-PR check looks up open PRs into `develop` on the
    forge through the task 4 client, and still fails closed: a lookup that fails
    refuses the push.
  - `create_pull(c, repo: str, head: str, base: str, title: str, body: str) -> int` in
    `pulls.py`; `vrg-forge-pr create --repo … --head … --base develop --title …
    --body-file …` prints the PR's URL. It never enables auto-merge and has no flag
    for it.

- [ ] **Step 1: tests:** `test_forge_origin_sends_no_github_token`;
  `test_forge_origin_in_guest_uses_guest_token` (run with the guest's git credential
  helper absent);
  `test_forge_origin_on_host_adds_no_header_and_reads_no_agent_token` (a host-shaped
  home with agent identities whose `forge_token_path` files exist: the env carries no
  forge header and no agent token, and no `forge_token_path` is opened);
  `test_forge_origin_in_guest_without_token_fails_naming_path`; `test_github_remote_named_github_is_ignored` (a clone with `origin` on the
  forge and `github` on GitHub is a forge clone);
  `test_missing_origin_file_is_not_forge_remote`; `test_push_to_main_refused_on_forge`;
  `test_forge_push_skips_github_installation_token` (App credentials configured, a
  forge `origin`: no `NoTargetOrgError`, no GitHub token lookup);
  `test_feature_push_to_forge_origin_through_main`, host-shaped and guest-shaped (a
  feature branch pushed through `vrg_git.main` to a forge `origin` passes every guard);
  `test_forge_push_to_branch_with_open_pr_refused` and
  `test_forge_open_pr_lookup_failure_refuses_push`;
  `test_forge_push_to_url_or_other_remote_refused`;
  `test_pr_create_never_sets_automerge` (no merge call is made).
- [ ] **Step 2:** implement.
- [ ] **Step 3:** `vrg-validate` passes; commit.

### Task 6: The hook guard picks the forge from a repo's `origin` (vergil-tooling)

§7.4, "The hook guard chooses the forge by where a repo lives".

**Files:** `src/vergil_tooling/bin/vrg_hook_guard.py`, its tests.

- Produces: in a Vergil repo whose `origin` is the forge (`forge_remote`, task 5's rule,
  reimplemented here from `lib.forge_access` alone, since the guard keeps its import
  graph small), `vrg-gh` and `gh` are refused with a message naming `vrg-forge-issue`
  and `vrg-forge-pr`; raw `git` stays refused as today; `vrg-forge-*` is allowed. A repo
  whose `origin` is GitHub behaves exactly as today, and so does any repo on a machine
  with no forge origin file (task 5's missing-file rule), so the guard never fails
  because the file is absent.

- [ ] **Step 1: tests:** each of those four cases, the `origin`-plus-`github` clone,
  and a GitHub-origin repo with no origin file (in a guest-shaped home), which behaves
  as today.
- [ ] **Step 2:** implement; `vrg-validate` passes; commit.

### Task 7: Install tooling and the plugin from the forge by hand (vergil-tooling)

§7.4, "a hand-run path installs tooling, plugin and VM fixes from the forge".

**Files:** `src/vergil_tooling/bin/vrg_tooling_install.py`,
`src/vergil_tooling/lib/tooling_install.py`, `src/vergil_tooling/lib/vm_packages.py`,
`src/vergil_tooling/lib/vm_guest.py`, `src/vergil_tooling/lib/claude_marketplace.py`,
`src/vergil_tooling/bin/vrg_vm.py`, `src/vergil_tooling/bin/vrg_host.py`,
`src/vergil_tooling/lib/lima.py`, `src/vergil_tooling/lib/vm_cloud.py`,
`docs/site/docs/getting-started.md`, tests.

- Consumes: `in_guest()` (task 4), which decides "on the host" and "in a VM" below.
- Produces:
  - `tooling_install` takes its source as an input in place of the one `GIT_URL`
    constant: GitHub, as today, or `<forge origin>vergil-project/vergil-tooling.git`
    with a forge token. Resolving a ref, listing its tags and the install spec all use
    the source given.
  - `vrg-tooling-install --from-forge <ref>` resolves and fetches `<ref>` from the forge
    with the machine's forge credential (the human's on the host, the guest token in a
    VM, as task 5 gives git), and installs it as today.
  - Agent VMs: `vrg-vm`'s dev install (`vm_packages.dev_install`, reached through
    `vm_guest`) takes the same `--from-forge`, and runs the resolve and the install
    inside the guest against the forge, with the guest's forge token and origin file
    (task 4 injects both). This is how a fix-forward change to `vrg-git`, the hook guard
    or `vrg-forge-*` that exists only on the forge reaches the VMs where agents run
    them, while GitHub holds only released states and the release path waits for F5.
    The released (apt) install is unchanged.
  - The plugin comes from the forge through the marketplace declaration itself, never
    a one-off install, since `claude_marketplace.refresh` (run by `vrg-host plugins` on
    the host and by every VM refresh) re-adds each declared marketplace and verifies it:
    a plugin installed any other way is reverted by the next refresh.
    - The vergil marketplace may be declared as a `git` source at
      `<forge origin>vergil-project/vergil-claude-plugin.git` with a ref, in the host's
      `settings.json` and in the settings VMs get. `refresh` adds and updates it as it
      does a `github` source.
    - Claude Code's clone of it authenticates through `GIT_CONFIG_*` environment
      variables that `refresh` sets for that call alone: the guest token's extraHeader
      in a VM, and on the host nothing, so the human's keychain credential answers (as
      task 5). No token is written to any git config or settings file.
    - `refresh`'s verify checks a `git` source as it checks a `github` one: registered
      at the declared URL and ref, a mismatch a reported failure. If step 0 shows that
      `marketplace list --json` does not report a `git` source's URL and ref, verify
      checks that it is registered by name, and the getting-started page says so.
  - VM template fixes: `vrg-vm` today fetches the Lima template (`lima.fetch_template`,
    from `raw.githubusercontent.com` at a vergil-vm release tag) and the cloud modules
    (`vm_cloud`, from GitHub's tag archive) from GitHub, which holds only released
    states after the cutover. `vrg-vm`'s template fetch (`_st_fetch_template` in
    `vrg_vm.py`) takes the same `--from-forge <ref>`: it reads `templates/agent.yaml`
    and the module archive of `vergil-project/vergil-vm` at `<ref>` from the forge's
    API, with the human's forge credential (`vrg-vm` runs on the host). Without
    `--from-forge`, the source is GitHub at the release tag, as today.
- [ ] **Step 0: probe.** On the pinned Claude Code, add a `git` marketplace source with
  `claude plugin marketplace add <url>#<ref>` (a scratch repo is enough) and run
  `claude plugin marketplace list --json`. Record in the task what a `git` source
  reports (URL, ref, or name alone), and remove the scratch source. Verify follows the
  record.
- [ ] **Step 1: tests:** the fetch URL and auth for `--from-forge`, on the host (no
  header, no agent token read, agent `forge_token_path` files present) and in a
  guest-shaped home (the guest's token and origin file, no host `forge_token_path`),
  the guest dev install's URL included; a ref starting with `-` is refused as today;
  without `--from-forge`, nothing changes and the source is GitHub. For the
  marketplace, on the host and in a guest: a `git` source at the forge is added and
  updated with the auth above; a second refresh keeps the forge source and its ref;
  verify passes on a match and reports a `git` source registered at another URL or
  ref (or, per step 0's record, one not registered by that name); a `github`
  declaration behaves as today. For VM templates: `--from-forge <ref>` reads the Lima
  template and the cloud module archive from the forge at `<ref>` with the human's
  credential and no agent token; without it, both URLs are GitHub's at the release
  tag, as today.
- [ ] **Step 2:** implement; the getting-started page gains a "From the forge" section;
  `vrg-validate` passes; commit.

### Task 8: `vrg-cutover capture` and the link graph file (vergil-tooling)

§7.2, §7.3 ("Capture", "The fleet's accounts"), Goal 2, Goal 4.

**Files:** `src/vergil_tooling/lib/cutover/__init__.py`, `graph.py`, `accounts.py`,
`capture.py`; `src/vergil_tooling/bin/vrg_cutover.py`; `pyproject.toml`; tests with
recorded GitHub fixtures.

**Interfaces:**

- Consumes: the existing GitHub client (`lib/github.py`), bulk GraphQL over each repo's
  issues with `subIssues`, `blockedBy`, labels, state, author and body.
- Produces:
  - `graph.py`: `Edge(kind: Literal["membership", "ordering"], dependent: str, blocker:
    str, source: Literal["sub-issue", "blocked-by-line", "native-blocked-by"], replay:
    bool, outside: bool)` (refs as `<repo>#<N>`, repo without the org); `LinkGraph(org:
    str, captured_at: str, issues: dict[str, IssueFacts], edges: list[Edge],
    continuations: dict[str, str], outside_items: list[OutsideItem])`;
    `write_graph(path, g)` / `read_graph(path) -> LinkGraph` as sorted, indented JSON,
    so two captures of unchanged data are byte-identical.
  - `accounts.py`: `load_accounts(path) -> Accounts` (bare logins, lower-cased, each
    with its type; an entry with `app/` or `[bot]`, or with no type, is refused);
    `is_fleet(login: str, account_type: str | None, accounts) -> bool`, which strips a
    leading `app/` and a trailing `[bot]` from `login`, as `lib/trust.py` does, and
    requires the type to match. The GraphQL query reads each author's `__typename`.
  - `capture(org: str, accounts) -> CaptureResult(graph: LinkGraph, problems:
    list[Problem])`. Continuation tasks map to the chain's head (membership edge from
    the head); the continuation goes into `continuations`. A cross-org edge on a closed
    issue is kept with `replay: False`. `Problem` kinds, each with its refs:
    `body-only-parent`, `blocked-by-on-epic`, `sub-issue-under-non-epic`,
    `cross-org-open`, `blocked-by-names-pr`, `reverse-edge` (two refs with edges in
    both directions, membership and ordering taken together, which Forgejo refuses as a
    circular dependency).
  - `vrg-cutover capture --org <org> --accounts <file> --out <path> [--check]`: lists
    every problem and every outside item; with `--check` writes nothing; without it,
    exits 1 and writes nothing while any problem remains, else writes the file. Outside
    items never block the write; `OutsideItem(kind, ref, item_id, author)` covers issue
    and PR bodies, comments, reviews, review comments and release notes, and each edge
    whose source text is outside is marked `outside: True`. An item whose text is
    empty or whitespace only is not listed (Global Constraints). `item_id` is GitHub's
    id, used only to find the item on GitHub in C0; nothing matches it on the forge.

- [ ] **Step 1: tests:** `test_sub_issue_is_membership_from_epic`;
  `test_blocked_by_line_and_native_both_recorded_with_source`;
  `test_continuation_tasks_map_to_head`; `test_cross_org_closed_not_replayed`;
  `test_cross_org_open_is_problem`; `test_body_only_parent_is_problem`;
  `test_blocked_by_on_epic_is_problem`; `test_blocked_by_names_pr_is_problem`;
  `test_reverse_edge_is_problem` (A blocked by B and B blocked by A; and a task
  blocked by its own epic);
  `test_outside_comment_listed_and_edge_marked_outside`;
  `test_login_case_differs_is_fleet`; `test_app_login_forms_are_fleet` (`app/<login>`,
  `<login>` and `<login>[bot]`, each a `Bot`, from a recorded GraphQL fixture);
  `test_name_match_wrong_type_is_outside`;
  `test_outside_item_with_empty_text_not_listed` (an emptied review and PR body);
  `test_capture_is_byte_stable`;
  `test_problem_blocks_write`.
- [ ] **Step 2:** implement.
- [ ] **Step 3:** `vrg-validate` passes; commit.

### Task 8b: The fleet's accounts file for vergil-project (.github)

§7.3, "The fleet's accounts".

- [ ] **Step 1:** create `cutover/vergil-project/accounts.toml` holding the five
  accounts of Global Constraints, one `[[account]]` table each with `login` (bare) and
  `type` (`User` or `Bot`), and a comment naming spec §7.3 and the audit App as outside
  on purpose.
- [ ] **Step 2:** `vrg-validate` passes; commit.

### Task R1: Release vergil-tooling with Capture (deployment)

- **Intro:** C0 runs `vrg-cutover capture --check` from the released tooling.
- **Preconditions:** `vrg-release-record check vergil-project/vergil-tooling#<task 8>`
  exits 0.
- **Procedure:** the release-record check alone; nothing is left over.
- **Acceptance:** the check passes.

### Task C0: Data clean-up and outside content decided, on GitHub (deployment)

§7.4, "Data cleanup, from measured data" and "Outside content decided".

- **Intro:** settles on GitHub every shape Capture would refuse, and every
  outside-authored item, before the freeze. `Mode: live-change`.
- **Preconditions:** R1 closed; 8b merged.
- **Procedure:**
  1. Agent: `vrg-cutover capture --org vergil-project --accounts
     cutover/vergil-project/accounts.toml --out /dev/null --check` from the `.github`
     main clone; post the counts by problem kind, and the outside items by kind and
     author (never their text), on this task.
  2. Agent, for each standard fix (§7.4): an old parent with sub-issues and no `epic`
     label gets the label (`vrg-gh issue edit --add-label epic`); a body-only `Parent:`
     membership is made native (`vrg-epic-link`). Check: rerun step 1; the kind's count
     is zero. Rollback: remove the label or the link.
  3. Owner, for each `cross-org-open` (#1443 among them) and every other problem: the
     work finished or dropped, or the link removed. Check: rerun step 1.
  4. Owner, for each outside item: remove it on GitHub as its kind allows (Global
     Constraints): an issue, a comment or a review comment deleted; a review or a PR
     body edited to empty text (re-posting anything worth keeping as the owner first).
     Only where the owner decides to keep an item as it is,
     its issue or PR and author go into `build/cutover/vergil-project/decisions.toml`
     as a kept pair (Global Constraints) in the `.github` main clone. Check: rerun step
     1; every outside item left is covered by a kept pair.
- **Backout:** each step's rollback.
- **Acceptance:** step 1 lists no problem, and every outside item it lists is covered by
  a kept pair (none, unless the owner kept some).

### Task 9: `vrg-cutover replay` and `verify` (vergil-tooling)

§7.2, §7.3 ("Replay", "Verify"), Goal 2, Goal 4.

**Files:** `src/vergil_tooling/lib/cutover/replay.py`, `verify.py`; tests.

**Interfaces:**

- Consumes: `read_graph`, `LinkGraph`, `Edge` (task 8); `ForgejoClient`,
  `add_dependency`, `dependencies`, `get_issue`, `list_comments`, `close` (task 4).
- Produces:
  - `read_decisions(path) -> frozenset[tuple[str, str]]`: the kept pairs (ref, author
    lower-cased) of Global Constraints; an absent `--decisions` means none.
  - `replay(c, g: LinkGraph, forge_org: str, kept: frozenset[tuple[str, str]]) ->
    ReplaySummary(written: int, present: int, skipped_outside: int,
    closed_continuations: int)`. It first checks every ref the edges name exists on
    the forge, and refuses, writing nothing, naming every missing one. It writes each
    `replay: True` edge not marked `outside` (or marked and whose source item's ref and
    author are a kept pair), then closes each continuation (a Forgejo close as not
    planned is a plain close with the comment
    `Continuation of <head>; its tasks are on <head>.`).
  - `verify(c, g, forge_org, kept) -> list[Difference]`: each mapped edge present, no
    extra dependency, each edge's kind matching the dependent's labels, each
    continuation closed, and every item whose `original_author` is not a fleet account
    unless its ref and author are a kept pair. It checks the kinds whose original author
    the API gives: issue and PR bodies and comments (`get_issue`, `list_comments`).
    Reviews, review comments and release notes are not checked on the forge (Global
    Constraints). An item whose text is empty or whitespace only is not counted. Forgejo's `original_author` holds only a
    name, so Verify also takes the type judgment from the graph: an item whose ref and
    original author match an outside item in `g.outside_items` is a difference unless
    they are a kept pair, even when the name matches a fleet account. Items are matched
    by ref and author only, never by id.
  - `vrg-cutover replay|verify --graph <path> --forge-org <org> --accounts <file>
    [--decisions <file>]`; `verify` prints each difference and exits 1 if any.
    `--forge-org` differs from the graph's org in the trial.
  - `verify --after-capture`, for the trial only (GitHub is not frozen then): an
    outside-authored item whose creation time on the forge (the original GitHub time
    the migration keeps) is later than `g.captured_at` is listed apart, by kind, ref and
    author, and is not a difference. Without the flag it is a difference, as today. C1
    never passes it.

- [ ] **Step 1: tests:** `test_missing_issue_refuses_before_any_write`;
  `test_replay_twice_writes_nothing_second_time`;
  `test_replay_resumes_after_partial_failure`; `test_outside_edge_skipped_unless_decided`;
  `test_continuation_closed_with_pointer`; `test_verify_reports_missing_and_extra`;
  `test_verify_reports_wrong_kind`; `test_verify_outside_author_case_insensitive`;
  `test_verify_outside_item_with_no_kept_pair_is_difference`;
  `test_verify_kept_pair_covers_every_item_by_that_author_on_that_ref` (two comments,
  new forge ids); `test_verify_outside_user_with_fleet_app_name_is_difference` (a
  `User` whose login is a fleet App's bare name, listed as outside by Capture);
  `test_verify_empty_outside_item_not_counted`;
  `test_forge_org_remaps_refs`; `test_after_capture_lists_later_outside_item_apart`
  (with the flag: listed, exit 0; without it: a difference, exit 1).
- [ ] **Step 2:** implement; `vrg-validate` passes; commit.

### Task 10: `vrg-cutover fold-advisories` (vergil-tooling)

§7.3, "Fold advisories" and "Security records on Forgejo"; §7.5 step 6.

**Files:** `src/vergil_tooling/lib/cutover/advisories.py`; tests.

**Interfaces:**

- Consumes: `lib/security_records.py`'s advisory listing and reading; `ForgejoClient`,
  `comment`, `list_comments`, `add_labels` (task 4).
- Produces: `fold(c, org: str, forge_org: str, *, close: bool) -> FoldSummary(written:
  int, present: int, refused: list[str], listed_apart: list[str], skipped_moved:
  list[str], closed: int)`. For each advisory of the org, in every state (§7.3), each
  tracked issue gets one comment whose first line is `<!-- advisory: <GHSA-id> -->`
  followed by the advisory's summary and description, and the `security` label. A
  comment with that first line already there means present. By state:
  - **A moved original** (a `Moved to:` line; `security_records` holds it closed and
    terminal) is skipped and listed in `skipped_moved`: its copy is folded in its own
    org.
  - **An open (draft) advisory** that tracks nothing, or tracks an issue outside `org`,
    is refused and named in `refused`; nothing is written for it.
  - **A closed advisory** that tracks nothing, or tracks an issue outside `org`, is
    listed in `listed_apart` with what is missing; its in-org tracked issues are still
    written.

  With `close`, each open advisory whose every tracked issue was written or present is
  closed on GitHub directly (the advisory's state, not `vrg-security-record close`,
  whose open-issue rule does not apply on the day); one already closed is left alone.
  `vrg-cutover fold-advisories --org … --forge-org … [--close]` prints each list and
  exits 1 only if `refused` is non-empty.

- [ ] **Step 1: tests:** `test_fold_writes_comment_and_label`;
  `test_fold_twice_writes_nothing`; `test_untracked_advisory_refused_others_written`;
  `test_closed_advisory_folded`; `test_closed_untracked_advisory_listed_apart_exit_0`;
  `test_moved_original_skipped_exit_0`; `test_close_leaves_closed_advisory_alone`;
  `test_details_file_deleted_after_write` (and on an exception);
  `test_close_only_after_all_written`.
- [ ] **Step 2:** implement; `vrg-validate` passes; commit.

### Task R2: Release vergil-tooling with the forge client and the cutover tools (deployment)

- **Intro:** T1 runs the released tools on the Mac and in the agent VMs.
- **Preconditions:** `vrg-release-record check` exits 0 for tasks 5, 6, 7, 9 and 10.
- **Procedure:** the release-record checks alone.
- **Acceptance:** they pass.

### Tasks 11a–11p: Placeholder check, one per repo

§7.4, "A placeholder check". One task per repo, as the delivery table lists.

**Files:** `.forgejo/workflows/ci.yml` (new), exactly:

```yaml
# Placeholder required check for the Forgejo cutover (vergil-project/.github#2172).
# Replaced by the real CI in fix-forward; GitHub ignores this directory.
name: ci
on: pull_request
jobs:
  validate:
    runs-on: debian
    steps:
      - run: "true"
```

`runs-on` is the label task 3 confirms. Nothing under `.github/workflows/` changes.

- [ ] **Step 1:** add the file; `vrg-validate` passes (a repo whose validation lints
  YAML lints it); commit.

### Task T1: The trial migration and the readiness gate (validation)

§7.4, "The trial migration" and "The readiness gate".

- **Intro:** a full migration of every repo into `vergil-project-trial`, with every
  cutover step but the GitHub ones, and the gate. `Mode: live-change`.
- **Preconditions:** D1, R2 and C0 closed; 11a–11p merged. The human attests a
  fine-grained token made for the trial (vergil-project only, read-only, expiring within
  7 days) at a path outside every repo, mode `0600`. The human attests their own forge
  credential on the Mac (Global Constraints): the keychain credential helper answers
  for the forge origin, and `~/.config/vergil/forge-human-token` holds their token,
  mode `0600`. The human attests that R2's vergil-tooling release is installed on the
  Mac and in each agent VM, and that each agent VM was restarted afterwards, so its
  forge origin file is injected.
- **Procedure:**
  1. Owner: `bin/services schedule remove`, then `bin/services backup`. Check: `schedule
     status` shows none; the backup verifies. Rollback: `bin/services schedule install`.
  2. Agent: `vrg-cutover capture --org vergil-project --accounts … --out
     build/cutover/trial/link-graph.json`, before anything migrates, in the order C1
     uses, so every ref the graph names exists on the forge once the migration ends.
     Check: exit 0, no problem.
  3. Owner: `bin/services migration-account create` and `egress open`. Check: `status`
     of each; `egress status` shows the two rules, first in `services_fw forward`, each
     matching the Forgejo container's address alone; from the Forgejo container,
     `api.github.com:443` is reached while egress is open; from the Postgres container,
     a connection to `1.1.1.1:443` still fails while egress is open. After step 5's
     `egress close`, the same attempt from the Forgejo container fails. Rollback:
     `egress close`, then `migration-account lock`.
  4. Owner: `bin/services migrate --org vergil-project-trial --from vergil-project
     --token-file <file>`, with one `--repo` for each repo of the fixed list (Global
     Constraints). Check: all 16 repos created; the total time is recorded here.
     Rollback: step 3's rollback, then step 11's reset of the trial org.
  5. Owner: `egress close`; `migrate-token-check --token-file <file>`. Check: closed;
     exit 0, on the real data: no migration row is left in the `task` table, and the
     token's text is nowhere in the database. The egress log's destinations are posted
     here. Rollback: `egress close`, then `migration-account lock`; revoke the token.
  6. Owner: `bin/services protect-repo --org vergil-project-trial <repo>
     --require-check '<PLACEHOLDER_CONTEXT>'` for each repo. Check: each read-back
     passes. Rollback: step 11's reset of the trial org.
  7. Agent: `replay` and `verify` on step 2's graph, with `--forge-org
     vergil-project-trial --decisions build/cutover/vergil-project/decisions.toml
     --after-capture`. GitHub is not frozen during the trial, so work goes on between
     Capture and the migration: an issue filed then exists on the forge with no edge,
     which is not a difference, and a link added then is not on the forge, since Replay
     writes every dependency. `--after-capture` lists each outside-authored item created
     after the graph's `captured_at` apart, without counting it. Check: verify exits 0;
     the after-capture list is posted here by kind and author (never its text).
  8. Agent: `vrg-cutover fold-advisories --org vergil-project --forge-org
     vergil-project-trial` (no `--close`). Check: exit 0.
  9. Agent: in one trial repo, `vrg-forge-issue read`, `create --epic … --blocked-by
     …`, `comment`, `close` on a blocked issue (refused, naming the blocker). Check:
     each as expected. Then, for each fleet account in the accounts file, read with
     `vrg-forge-issue read --json` a sample of the issues, PRs and comments it authored
     on GitHub (up to three of each kind it has), and post here, per account, the forge
     author and `original_author` seen. Check: each account's items are attributed to
     its forge account, or carry it as their original author (the gate's attribution
     condition).
  10. Agent: in an agent VM, clone each trial repo with `vrg-git clone` from
     `vergil-project-trial` into a scratch directory outside every main clone, so each
     clone's `origin` is the trial repo on the forge. In each, push a branch with
     `vrg-git` and open a PR with
     `vrg-forge-pr create`. Check: the placeholder status reports on each PR; no
     `.github/workflows/` run is listed or queued in any repo; a merge by the agent is
     refused; the owner's merge succeeds on one.
  11. Owner: delete `vergil-project-trial`'s repos and recreate the org empty;
      `migration-account lock`, then `migration-account create` and `lock` again, the
      sequence C1 step 3 starts from; revoke the token; `bin/services backup`;
      `bin/services schedule install`. Check: `status` reads `locked`, then `active`
      with a token file, then `locked` with none. Rollback: none; the step is itself
      the trial's reset, and the owner rules on a failed check.
- **Acceptance (the gate):** verify reports no difference; the fleet's accounts are
  attributed to their forge accounts, or every unmapped item carries its original
  author; protection's check passes on every repo and the placeholder reports on a PR in
  each; the client reads, files and links issues; an agent pushes and opens a PR. The
  migration time and the destinations are recorded here. The human then sets the day,
  in a comment on C1.

### Task C1: Cutover (deployment)

§7.5 and §7.7.

- **Intro:** moves every repo, under one freeze, as §7.5 orders it; lasts as long as
  the migration takes. `Mode: live-change`.
- **Preconditions:** T1 closed; the day set by the human in a comment here; a new
  fine-grained token for vergil-project, as T1's; no open PR in any vergil-project repo
  (`vrg-gh pr list` per repo, empty).
- **Time limit:** T1's migration time, doubled. It is a decision point, not an abort:
  when it is crossed before step 6, the owner chooses to continue or to back out, and
  records the choice in a comment here.
- **Procedure:** §7.5 steps 1–7 in order, then day one. Capture, Replay, Verify and
  Fold are agent steps, run with the commands T1 used and `--forge-org vergil-project`;
  every other step is the owner's. Until step 6, the rollback of every owner step is
  this task's Backout (abort); from step 6 on, abort is gone and a failed check waits
  for the owner's ruling.
  1. Owner: the freeze. Actions off on every repo, nothing queued or running, no
     automation PR open; the org interaction limit set to collaborators only. No open
     branches: in each repo of the fixed list, the only branches on GitHub are
     `develop`, `main` and release refs, and no main clone under
     `~/dev/projects/vergil-project/` has a `.worktrees/` entry; each leftover is
     listed, and wrapped up or deleted before Capture. Check: Owner attests: "the
     freeze holds: Actions off, nothing running, interaction limit set, no leftover
     branch or worktree". Rollback: the Backout.
  2. Agent: Capture to `build/cutover/vergil-project/link-graph.json`. Check: exit 0,
     no problem. A new problem or outside item found here is decided now by the owner,
     or the day is aborted. After any such decision, Capture runs again to the same
     path; check: exit 0, no problem, and no undecided outside item.
  3. Owner: `schedule remove`, `backup`, `migration-account create`, `egress open`,
     `migrate --org vergil-project --from vergil-project` with one `--repo` for each
     repo of the fixed list, `egress close`, `migrate-token-check`. Check: egress's
     status as T1 step 3 checks it; all 16 repos created; egress closed;
     `migrate-token-check` exits 0. Rollback: the Backout.
  4. Owner: `protect-repo --org vergil-project` on every repo. Check: each read-back
     passes. Rollback: the Backout.
  5. Agent: Replay and Verify. Check: verify exits 0. A difference stops the day
     (§7.5 step 5's re-migration of one repo, then Replay and Verify across the org).
     The re-migration is owner steps in this order: delete the repo on the forge;
     `migration-account status` reads `active`; `egress open`; `migrate --org
     vergil-project --from vergil-project --repo <name>`; `egress close`;
     `migrate-token-check`; `protect-repo` on that repo, its read-back passing; then
     the agent runs Replay and Verify across the org. Rollback: the Backout.
     Owner, once verify is clean: `migration-account lock`, the token revoked,
     `backup`, `restore-test` on that backup's snapshot, `schedule install`. Check:
     `migration-account status` reads `locked`; the restore test passes; a failure
     stops the day, with the forge left as it is, until the owner rules. Rollback: the
     Backout.
  6. Agent: `fold-advisories --org vergil-project --forge-org vergil-project --close`.
     Check: exit 0. If an advisory is refused, the owner fixes its tracking on GitHub
     and the agent runs the same command again (Fold is idempotent). From here, abort
     is gone.
  7. Owner: GitHub: issues off on every repo; the fleet's GitHub Apps uninstalled from
     the org; the rulesets replaced by one letting only the human push, force-push and
     tag deletion blocked. Check: the new ruleset reads back with enforcement on, a
     bypass list holding only the human, and the force-push and tag-deletion rules
     present; the org lists no fleet App installation. Rollback: none past the point
     of no return; the owner rules.
  8. Owner: day one. Every clone under `~/dev/projects/vergil-project/` on the Mac
     gets `origin` set to the forge and its GitHub URL kept as `github` (§7.7, the
     recovery source for vergil-services included). Then, from the `.github` main
     clone (its `origin` now the forge): `vrg-git fetch origin`; a worktree
     `.worktrees/issue-<C1>-cutover-records` on a new branch
     `feature/<C1>-cutover-records` from `origin/develop`; `link-graph.json` and
     `decisions.toml` copied into it from `build/cutover/vergil-project/` to
     `cutover/vergil-project/` (the accounts file is already there, task 8b); committed
     with `vrg-commit`, pushed with `vrg-git`, and opened with `vrg-forge-pr create
     --base develop`; the human merges it, and the worktree is removed once it lands.
     Last, the vergil marketplace declaration is switched to the forge's `git` source
     (task 7) in the host's `settings.json` and in the settings the VMs get, then
     `vrg-host plugins` and `vrg-vm update --all` run. Check: the records PR merged;
     each refresh's verify passes with the forge source, so a plugin fix that exists
     only on the forge reaches the Mac and the VMs from day one. Rollback: none past
     the point of no return; the owner rules.
- **Backout (abort, until step 6):** Actions back on, interaction limit lifted, every
  repo of the `vergil-project` org deleted on the forge and the org set up again empty
  (`bin/services setup-accounts --org vergil-project`, its read-back passing), as T1
  step 11 leaves the trial org; egress closed, the migration account locked, the token
  revoked, the schedule installed; a new day is set once the cause is fixed.
- **Acceptance:** steps 1–8 done; verify clean; the post-verify restore test passed;
  every advisory folded and closed.

### Task V1: Day one: issue work and landing a change on the forge (validation)

Goal 3.

- **Preconditions:** C1 closed.
- **Procedure:** from an agent session: `vrg-forge-issue read` this epic; file and
  link a test issue under it with a blocker, close it once the blocker closes; push a
  branch with `vrg-git` in vergil-tooling and open a PR with `vrg-forge-pr create`;
  `vrg-gh` in a forge clone is refused by the guard, naming the forge tools.
- **Acceptance:** each works; the test issue and PR are closed.

### Task F1: Fix forward: issues as the working path (vergil-tooling)

§7.6 step 1. The issue client carries the fleet's work: what the first days need
beyond task 4 is added here (scope set when the task starts, from what broke), and
anything larger is filed as its own task under the epic. It always files one such
task in vergil-claude-plugin: update `docs/paad-policy.md` and the plugin's
security-record handling so that a paad security finding becomes a forge issue
labelled `security`, with its details in the issue (§7.3). Ends when the human runs a
week of normal issue work through it.

### Task F2: Fix forward: git auth and `vrg-git` hardened (vergil-tooling)

§7.6 step 2. Whatever the day-one path needed by hand is made the tool's path. Ends
when agent sessions push and open PRs in every repo with no manual step.

### Task F3: Fix forward: the minimal CI, replacing the placeholder (vergil-tooling)

§7.6 step 3. A `pull_request` workflow running `vrg-validate` in the Vergil image, with
the placeholder's names (Global Constraints), so protection does not change. This task
lands it in vergil-tooling, using task 3's answers on shared workflows and the job
image, and files one task per other repo, each closed by that repo's PR. Ends when every
repo's required check is a real `vrg-validate` run.

### Task F4: Fix forward: the merge identity and auto-merge (vergil-services)

§7.6 step 4. A separate account, the only one allowed to merge (§7.6), that merges a
PR only when each required status was created by Forgejo's Actions user; PR submission
then turns auto-merge on through it. This task creates the account in vergil-services
and changes `protect-repo`'s expected merge whitelist, and its read-back and the
read-back's test, to name it alone: the `release` team leaves the whitelist, and the
read-back fails if the whitelist names anyone but the merge identity. The Global
Constraints rule holds until then. It also files the merging
tool's task in vergil-tooling. If Forgejo adds a server-side source pin
(forgejo/forgejo#14277, #14924), the check moves into protection instead. Deferrable by
the human at the end of the epic (Delivery notes).

### Task F5: Fix forward: the human release path on the forge (vergil-tooling)

§7.6 step 5, §7.7. Tags and releases on the forge, run by the human, ending with a push
of the released state to GitHub's `github` remote, under the human-only ruleset. No
mirror and no GitHub token on the forge. Ends with one release of vergil-tooling made
this way.

### Task V2: Every repo runs the full loop on Forgejo (validation)

§7.10, Goal 5, Goal 6.

- **Preconditions:** F1, F3, F4 (or its deferral) and F5 closed.
- **Procedure:** in each repo, an issue → a PR → CI green → merged (through the merge
  identity, or by the human if F4 was deferred) → the issue closed; one human release
  in each repo that releases.
- **Acceptance:** every repo passes; `vrg-cutover capture --help` and the per-org
  procedure in vergil-services' `docs/operating.md` are current for the next org.

### Documentation review and retrospective

- **doc-review** (vergil-tooling): sweep the site docs (the forge commands, the install
  path, the guard), vergil-services' README and operating guide, and the `docs` hub;
  spawn a task per repo whose docs need work, filed on the forge.
- **retrospective** (.github): `epic-retrospective`, by hand if the skill does not yet
  run on the forge.

## Evolution during execution

The plan has changed during execution. Each entry below records one change, why it
was made and on whose authority. The text above is left as published.

- **2026-12-16: new task 6b, vergil-project/vergil-tooling#5889 (forge-remote rule
  shared).** Task 6 gave the hook guard its own copy of the forge-remote rule, as the
  plan directed. Task 5 then added the same rule to the `vrg-git` path, so the two
  copies could drift. Task 6b makes both share one rule. Authority: the human's ruling
  F-1 `file` on the epic issue, 2026-12-16T01:19:00Z.
- **2026-12-16: new task 9b, vergil-project/vergil-tooling#5890 (org-wide author
  check).** The shipped `vrg-cutover verify` (task 9) read original authors only on
  the issues the link graph names. That is narrower than spec section 7.3, which asks
  for every such item the migration account holds. Task 9b makes `verify` check
  authors across the whole org. Authority: the human's ruling F-2 `file` on the epic
  issue, 2026-12-16T01:19:00Z. Task 9b must land, and be in a vergil-tooling release,
  before T1 (vergil-project/vergil-services#95).
- **2026-12-16: R2 (vergil-project/vergil-tooling#5873) and T1 wait for task 9b.**
  This is a discovered dependency, recorded as blocked-by links. The release that R2
  confirms must include 9b. Authority: the human's approval of the recommended
  blocked-by links, 2026-12-16T03:31:41Z. This adds a stop and widens no scope.
- **2026-12-16: `vrg-cutover verify` takes a required, repeated `--repo`.** It takes
  one `--repo` per repo of the fixed list, and `verify` takes a keyword-only `repos`
  argument. Task 9's interface block therefore no longer matches the shipped
  signature. This is recorded as an interface change that task 9b brings. The plan's
  text above is left as published.
- **2026-12-16: R1 and R2 each name a reset point for a release.** The first release,
  vergil-tooling 2.1.382, covered tasks 4 to 10. A second release is needed for R2
  once tasks 6b and 9b have merged. That second release is a named reset point.
- **2026-12-16: D1 failed once and was re-run as vergil-project/vergil-services#108.**
  The re-run #104 failed at its second `app-ini-sync`: the forge writes `WORK_PATH`
  back into `app.ini`, so the sync never converged and restarted the forge every
  time. It was rolled back to its snapshot. The owner ruled it a failure. Fix task
  #107 pinned `WORK_PATH` in the template, and the second re-run #108 succeeded. #92
  and #104 were closed as not planned, superseded by #108. Authority: the owner's
  `fail` ruling in the implementation session.
- **2026-12-16: new task vergil-project/vergil-services#110 (the database read-back
  for live-change tasks).** D1 had no admin token for its admin-level read-backs, so
  the owner approved reading the forge's database instead. #110 documents that read
  in the operating docs. Authority: the owner's approval to file it, 2026-12-16.
- **2026-12-16: new task vergil-project/vergil-fixture-rust-app#129 (the `serde_json`
  bump).** Task 11i (#127) could not validate: `cargo deny` failed on the repo's
  existing `serde_json 1.0.154`, under advisories RUSTSEC-2026-0649, -0650 and
  -0659. #129 bumped the lock file first (PR #131), and 11i then landed unchanged
  (PR #132). Authority: the owner's `file` ruling, 2026-12-16.
- **2026-12-16: new task vergil-project/vergil-tooling#5902 (Capture's release
  authors).** C0's dry run listed 1,061 release notes by `github-actions` as outside
  content, because GraphQL types a release's author as `User`. #5902 (PR #5904) takes
  the author's type from the REST release listing. C0's last check waited for it in
  a vergil-tooling release, 2.1.384. That release was a reset point the plan did not
  name. Authority: the owner's `file` ruling, 2026-12-16.
- **2026-12-16: C0 kept two kinds of outside content as kept pairs.** 291 items by
  `ghost`, written by a deleted GitHub App of the fleet's own, and 38 review comments
  by `github-advanced-security`, which GitHub's API cannot delete. The decisions file
  in the `.github` main clone's ignored `build/` holds 275 kept pairs, and C1's replay
  and verify read it from there. Authority: the owner's rulings in C0
  (vergil-project/.github#2197), 2026-12-16 and 17.
- **2026-12-17: new task vergil-project/vergil-tooling#5911 (resumable Capture).**
  Each C0 Capture run used a full hour's GraphQL quota in about ten minutes, and a run
  cut short started again from the first repo. The freeze would therefore last hours
  longer at C1. #5911 makes Capture resumable from a state file (`--state`, by default
  `<out>.state`), and logs the rate-limit budget for each page. Authority: the owner's
  ruling to file it, 2026-12-17. It must be in a vergil-tooling release before C1
  (vergil-project/.github#2199), whose Capture runs under the freeze. That release is a
  named reset point. T1 does not wait for it. This adds a stop and widens no scope.
  Authority for the timing: the owner's ruling in the implementation session,
  2026-12-17.
- **2026-12-17: C1 names a `--state` path outside every repo clone.** Capture's state
  file holds the text of every issue, comment, review and release note in the org
  until the read finishes, and a run cut short leaves it on disk. So C1's Capture step
  passes `--state` with a path outside every repo clone, and deletes the file once the
  graph is written. Authority: the owner's ruling N0.7 `accept` on
  vergil-project/vergil-tooling#5911, 2026-12-17T16:36Z.
- **2026-12-20: new cutover step, the remap of migrated authors (vergil-project/.github#2217).**
  `bin/services remap-authors --org <forge-org> --accounts
  cutover/vergil-project/accounts.toml` is added to the cutover as a remap of migrated
  authors to the fleet's forge accounts. It is taken just after a backup, after `migrate`
  and before verify. In T1 it goes between steps 6 and 7 (after protect-repo, before the
  agent's replay and verify), with `--org vergil-project-trial`. In C1 it goes in the same
  place: after the owner's `protect-repo` (step 4) and before the agent's Replay and Verify
  (step 5), with `--org vergil-project`. It is an owner step. The accounts file gains
  `forge_login` and `github_id` on the two mapped accounts (`wphillipmoore` and
  `wphillipmoore-vergil-user`). The plan's text above is left as published; this entry
  records the owner's decision and widens no scope. Authority: the owner's approval of the
  remap design on vergil-project/vergil-services#123 (2026-12-19), and T1's finding on
  vergil-project/vergil-services#95.
- **2026-12-21: the forge rename runs before the author remap (vergil-project/.github#2219).**
  The forge renames its users to their GitHub logins: `pmoore` becomes
  `wphillipmoore`, and `agent-user` becomes `wphillipmoore-vergil-user`. The forge keeps
  each user's ID. `bin/services rename-forge-users` (vergil-services#125; documented in
  vergil-services `docs/operating.md`, "Renaming the forge's accounts") is therefore a
  cutover step that comes before the author remap. In T1 it runs before
  `remap-authors`, and in C1 it runs before `remap-authors` and before `setup-accounts`.
  The accounts file's `forge_login` values become `wphillipmoore` and
  `wphillipmoore-vergil-user`. The plan's text above is left as published; this entry
  records the owner's decision and widens no scope. Authority: the owner's decision of
  2026-12-21, recorded on vergil-project/vergil-services#125.
- **2026-12-21: design amendment, spec section 7.11 (vergil-project/.github#2221).**
  The forge-readiness audit (vergil-tooling `docs/specs/forge-readiness-audit.md`,
  vergil-tooling#5926) held four gaps for a design ruling. Section 7.11 of the spec
  decides each: G3 (the trust layer), G4 (epics and queues), G5 (the PR flow) and
  G13 (security records and release groups). All four are forge-native and land in
  fix-forward, none before C1; G3, G4 and G13 go with F1, and G5, which follows G3,
  goes with F2. The spec's section 5 non-goal "the rest of the tracking model" is
  narrowed to the redesign alone. The plan's text above is left as published. This
  adds no stop before C1 and changes no task above. Proposed tasks, awaiting the
  owner's approval to file (none is filed): (1) vergil-tooling, F1: the `Ghost` and
  `migrator` marker and the corrected docstring in `vrg-forge-issue read`; (2)
  vergil-tooling, F1: the forge trust reader in `lib/trust.py` behind the comment
  stream, with the forge trust rule, the complete-stream check and a forge
  `vrg-issue-read`, and a relay read that refuses on a forge origin; (3)
  vergil-tooling, F1: list and search, body edit, reopen and label ensure in
  `lib/forgejo/issues.py` and `vrg-forge-issue`, with a forge branch for `issue_body`
  and `vrg-checkpoint`; (4) vergil-tooling, F1: the forge path of `vrg-epic-audit
  --epic` and the epic-parent lookup, over `dependencies` and `blocks`; (5)
  vergil-tooling, F1: `vrg-security-record create` and `sync` and `vrg-release-group`
  refuse in a forge clone; (6) vergil-tooling, F2: `get_pull`, `vrg-forge-pr status`
  and `await`, and the forge branch of the branch-to-PR lookup; (7) vergil-tooling,
  F2: the forge branch of `report-ready`, `batch-start`, `vrg-submit-pr`,
  `vrg-finalize-pr` and `vrg-pr-await`, with no auto-merge, and `ReleaseGuard`
  skipped on a forge. Authority: the owner's decision of 2026-12-21 to amend the
  design directly with no `epic-rebase`, recorded on vergil-project/.github#2221;
  design approval at the PR's gate.
- **2026-12-22: design amendment, spec section 7.11 (vergil-project/.github#2224).**
  Section 7.11 of the spec now states which side the release lock lives on. The
  release lock and its history and arming refs stay on GitHub for as long as releases
  do (§7.7), and move only when releases move, in a later epic. The forge submit path's
  skip of `ReleaseGuard` and the release lock therefore stands, and the lock is not
  rebuilt on the forge. The finding is that the code locks on GitHub only through a
  hardcoded URL (vergil-tooling#5988). The owner ruled on 2026-12-22 that the lock stays
  on GitHub while releases do. The plan's text above is left as published. This adds no
  task and no stop before C1, and changes no task above. Authority: the owner's ruling
  of 2026-12-22 on vergil-tooling#5988; design approval at the PR's gate.
