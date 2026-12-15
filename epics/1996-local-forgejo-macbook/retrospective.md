# local-forgejo-macbook — retrospective

- **Epic:** vergil-project/.github#1996
- **Spec:** [`spec.md`](spec.md)
- **Plan:** [`plan.md`](plan.md), with its `## Evolution during execution`
  log (fourteen entries: thirteen added by this epic's tasks
  vergil-project/.github#2043, #2048, #2087, #2140, #2160 and #2187, and
  one by epic vergil-project/.github#2053's task #2077)
- **Planning issue:** vergil-project/.github#1995

**Span:**

| Window | Start | End | Elapsed |
| --- | --- | --- | --- |
| Whole epic | Wed 2 Dec 2026, 18:48 UTC | Tue 15 Dec 2026, 13:14 UTC | 12 d 18 h 26 min |
| Planning | Wed 2 Dec 2026, 18:46 UTC | Thu 3 Dec 2026, 22:30 UTC | 1 d 3 h 43 min |
| Implementation | Thu 3 Dec 2026, 22:30 UTC | Tue 15 Dec 2026, 13:14 UTC | 11 d 14 h 44 min |

The implementation window starts with the spec-and-plan PR and ends with
the last plan-evolution PR. The whole-epic window ends at the last child
closed before this retrospective.

## 0. At a glance

**What we set out to do:** stand up a self-hosted Forgejo on the MacBook
Pro, in a disposable Lima VM (`services`) whose durable data lives on a
separate data disk, reached as `forge.home.arpa` from the Mac and from the
agent VMs, with an account model that mirrors production Vergil (agents
merge on green into `develop`, only the `release` team touches `main` and
tags), one isolated runner, a one-command rebuild, daily verified backups
proven by a restore test, and pinned images moved only by an `upgrade`
command. Then rehearse the v17 → v18 upgrade, and draft the roadmap for
leaving GitHub (Stage 2).

**What shipped:** all of Stage 1 except the v18 rehearsal. The forge has
run on the MacBook Pro since D1 (9 Dec), on a data disk that has been
backed up daily since its first day, and V1, V2 and V3 passed live: the
merge model and network boundary, the runner and its job isolation, and
rebuild, backup and restore, with the restore test proven on the
scheduled path. The agent VMs reach the forge with `fj` and raw `git`, and
the hook guard lets raw `git` reach forge checkouts only. The v18 upgrade
(Tasks 9 and U1), the roadmap (R1) and the host-session guide (X1) left
the epic on its last day, by the owner's scope change, for the fleet's move
onto the forge (vergil-project/.github#2171) and the upgrade window
(vergil-project/.github#2186).

**Counts:** 67 tasks: 61 closed by the work, 5 closed as not planned (R1,
Tasks 9 and U1, X1, and vergil-project/vergil-services#66 as not needed),
plus this retrospective. 20 tasks were planned at creation, 3 were added
by the rebase, 35 were found by running the services host (§1), 6 kept the
plan's evolution log, and 3 came from the documentation review. 54 PRs
merged (55 with this one), in 5 repos: vergil-services 38, `.github` 7,
vergil-vm 5, vergil-tooling 3 and docs 1, changing +22,144 / −1,653
lines, two thirds of it in vergil-services. 6 releases carry the epic's
work (Appendix A); vergil-services is deployed from `develop` and has none.

| Merged | PR | Task | What it did |
| --- | --- | --- | --- |
| 2026-12-03 | .github#2035 | .github#1997 | docs(epic-1996): add the spec and plan for running Forgejo locally on the MacBook Pro |
| 2026-12-04 | .github#2045 | .github#2043 | docs(epic-1996): record the host-session way of working in the plan |
| 2026-12-07 | .github#2072 | .github#2048 | docs(epic-1996): rebase local-forgejo-macbook onto the data-disk ruling |
| 2026-12-08 | vergil-tooling#5765 | vergil-tooling#5757 | feat(hook-guard): decide raw git's scope from the command's target |
| 2026-12-08 | vergil-services#15 | vergil-services#1 | docs(decisions): record the bootstrap spike's decisions |
| 2026-12-08 | .github#2090 | .github#2087 | docs(epic-1996): align the spec and plan with the host-trial rulings |
| 2026-12-08 | vergil-vm#477 | vergil-vm#464 | feat(template): install the pinned forgejo-cli (fj) client on Lima agent VMs |
| 2026-12-08 | vergil-services#17 | vergil-services#2 | feat(vm): add the services VM and the CLI's VM lifecycle |
| 2026-12-08 | vergil-tooling#5785 | vergil-tooling#5694 | feat(vm): give a forge identity's Lima VMs the shared network, forge hosts lines and token |
| 2026-12-08 | vergil-services#18 | vergil-services#3 | feat(forgejo): add the Forgejo and Postgres stack and its first bootstrap |
| 2026-12-08 | vergil-services#19 | vergil-services#5 | feat(runner): add the runner, its isolated job runtime and its fixed registration |
| 2026-12-08 | vergil-services#20 | vergil-services#6 | feat(snapshot): add backup, verify, retention, restore and upgrade |
| 2026-12-08 | vergil-services#21 | vergil-services#4 | feat(forgejo): add accounts, private organization, release team, branch and tag protection and the agent token |
| 2026-12-08 | vergil-services#22 | vergil-services#14 | feat(restore-test): add the restore test and the per-user backup schedule |
| 2026-12-08 | vergil-services#25 | vergil-services#23 | fix(forgejo): move the stack directory off /etc/services |
| 2026-12-08 | vergil-services#28 | vergil-services#24 | fix(template): drop the macAddress pin that user-v2 ignores |
| 2026-12-08 | vergil-services#29 | vergil-services#26 | fix(hosts): read the host agent PID from hostAgentPID in limactl's JSON |
| 2026-12-08 | vergil-services#31 | vergil-services#27 | fix(firewall): keep the forge-internal network's traffic to itself |
| 2026-12-09 | vergil-services#34 | vergil-services#33 | fix(firewall): keep the VM's NAT and DNS rules across a restart |
| 2026-12-09 | vergil-services#35 | vergil-services#32 | fix(runner): strip the secret's trailing newline and retry only transient registration errors |
| 2026-12-09 | vergil-services#39 | vergil-services#38 | fix(firewall): limit the services VM to the stack's container networks |
| 2026-12-09 | vergil-services#40 | vergil-services#37 | fix(docs): make the live checks in operating.md read names and the probes' inner exit code |
| 2026-12-09 | vergil-services#42 | vergil-services#41 | fix(docs): drop nft -n from the live network check |
| 2026-12-09 | vergil-services#43 | vergil-services#36 | fix(setup-accounts): parse Forgejo's real create output and create forge-admin before the throwaway |
| 2026-12-09 | vergil-services#45 | vergil-services#44 | fix(services): accept nerdctl's built-in host and none networks in the status check |
| 2026-12-09 | vergil-services#47 | vergil-services#46 | fix(services): send each team's units in setup-accounts and read the teams back |
| 2026-12-09 | vergil-services#49 | vergil-services#48 | fix(setup-accounts): prove the agent's limits by read-back and name each refusal check |
| 2026-12-09 | vergil-services#53 | vergil-services#50 | fix(services): read the pinned reference and release name in upgrade |
| 2026-12-09 | vergil-services#54 | vergil-services#52 | fix(firewall): limit the services VM's listeners to the expected services |
| 2026-12-09 | vergil-services#58 | vergil-services#56 | ci(ops): add the agent-audit job and refresh the guard shim |
| 2026-12-09 | vergil-services#59 | vergil-services#30, vergil-services#51 | feat(services): pin the forge networks' subnets and show service state in status |
| 2026-12-09 | .github#2145 | .github#2140 | docs(epic-1996): record D1's plan evolution and correct the agent-limit check text |
| 2026-12-09 | vergil-vm#487 | vergil-vm#486 | fix(template): apply the search-domain drop-in after D-Bus is up; check fj with 'fj version' |
| 2026-12-10 | vergil-vm#492 | vergil-vm#491 | feat(template): limit the agent VM's access to the host gateway |
| 2026-12-10 | vergil-vm#499 | vergil-vm#497 | fix(host-access): drop the unneeded forge-port allowance to the gateway |
| 2026-12-10 | vergil-services#61 | vergil-services#60 | fix(runner): register the runner under RUNNER_NAME and check the stored name |
| 2026-12-11 | vergil-services#63 | vergil-services#62 | feat(forgejo): give the agents team the actions unit and add update-agents-units |
| 2026-12-11 | vergil-services#65 | vergil-services#64 | fix(runner): register the runner with label names only and check its stored labels |
| 2026-12-11 | .github#2161 | .github#2160 | docs(epic-1996): record the plan's evolution through V2 and correct agent VM host reach |
| 2026-12-14 | vergil-services#73 | vergil-services#70 | fix(restore-test): accept the throwaway VM's SSH from Lima's user-mode subnet |
| 2026-12-14 | vergil-services#74 | vergil-services#72 | fix(firewall): drop the job_out DNS accept to the Lima gateway |
| 2026-12-14 | vergil-services#76 | vergil-services#75 | fix(restore-test): check Forgejo's /api/healthz, not /api/v1/version |
| 2026-12-14 | vergil-services#79 | vergil-services#67 | fix(firewall): drop the forge containers' new outbound connections, offline by decision |
| 2026-12-14 | vergil-services#78 | vergil-services#69 | perf(backup): copy and hash only the allocated extents, and log each phase |
| 2026-12-14 | vergil-services#80 | vergil-services#71 | fix(restore-test): wait for the lifecycle lock and warn on a missed weekly test (#71) |
| 2026-12-14 | vergil-services#81 | vergil-services#68 | fix(operating): check the after-restart load order by container start, strip the %lo scope, exit 1 on FAIL |
| 2026-12-15 | vergil-services#83 | vergil-services#77 | fix(backup): report a failed restart, prune or log append instead of ok |
| 2026-12-15 | vergil-services#84 | vergil-services#82 | fix(restore-test): report a restore test whose result cannot be logged, never as passed |
| 2026-12-15 | vergil-services#86 | vergil-services#55 | docs(diagrams): publish the services host architecture diagram |
| 2026-12-15 | vergil-tooling#5864 | vergil-tooling#5696 | docs(forge): reflect the local forge epic in the site docs |
| 2026-12-15 | docs#257 | docs#256 | docs(platform): say the local Forgejo forge runs for trials |
| 2026-12-15 | vergil-vm#504 | vergil-vm#503 | docs: document the fj client and the host-access firewall |
| 2026-12-15 | vergil-services#87 | vergil-services#85 | docs: close the documentation-review gaps for the local forge |
| 2026-12-15 | .github#2188 | .github#2187 | docs(epic-1996): record the plan's evolution since V2 |

Tasks with no PR of their own: H1 (vergil-project/.github#2032, the repo
created by hand), the deployments and validations D1, D2, V1, V2 and V3
(vergil-project/vergil-services#7, #8, #9, #10 and
vergil-project/vergil-tooling#5695), the tasks closed as not planned, and
this retrospective.

### Triage

From `vrg-non-review-item tally --issue <task> --json` for each task.
Refs are within `vergil-project`.

| Task | Tier A | Tier B | Tier C | Untiered | Legacy | Out-of-scope | Defect | Accept | Fix | Decline | Dismiss | File | Matched |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| .github#1997 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| .github#2032 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| .github#2033 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| .github#2043 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| .github#2048 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| .github#2087 | 3 | 1 | 3 | 0 | 0 | 1 | 1 | 2 | 1 | 0 | 0 | 0 | 2/3 |
| .github#2140 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| .github#2160 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| .github#2187 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| docs#256 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#4 | 4 | 7 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1/1 |
| vergil-services#5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#12 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#14 | 8 | 0 | 4 | 0 | 0 | 0 | 1 | 2 | 1 | 1 | 0 | 0 | 4/4 |
| vergil-services#23 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#24 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#26 | 6 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#27 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#30 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#32 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#33 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#36 | 4 | 1 | 2 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 2/2 |
| vergil-services#37 | 4 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#38 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#41 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#44 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#46 | 3 | 0 | 2 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 2/2 |
| vergil-services#48 | 8 | 0 | 2 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 2/2 |
| vergil-services#50 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#51 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#52 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#55 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#56 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#60 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#62 | 2 | 0 | 3 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 2 | 0/3 |
| vergil-services#64 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#66 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#67 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#68 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#69 | 3 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0/2 |
| vergil-services#70 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#71 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#72 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#75 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#77 | 3 | 0 | 6 | 0 | 0 | 0 | 0 | 3 | 2 | 0 | 0 | 1 | 6/6 |
| vergil-services#82 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-services#85 | 2 | 0 | 2 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 2/2 |
| vergil-tooling#5694 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-tooling#5695 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-tooling#5696 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-tooling#5706 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-tooling#5757 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-vm#464 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-vm#486 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1/1 |
| vergil-vm#491 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-vm#497 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0/1 |
| vergil-vm#503 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| **Total** | 100 | 13 | 29 | 0 | 0 | 1 | 7 | 16 | 5 | 2 | 2 | 4 | 22/29 (76%) |

The 29 rulings matched their item's recommendation 22 times. Six of the 7
that did not were the owner going further than the recommendation: on
vergil-project/vergil-services#62 two `dismiss` items became `file`
(vergil-project/vergil-tooling#5852, #5853) and one became `accept`; a
`decline` on #69 became `file` (#77); a `decline` on
vergil-project/vergil-vm#497 became `fix`; and a `file` on
vergil-project/.github#2087 became `fix`. The seventh, a `file` on #69,
became `decline` because the coordinator already carried that plan entry.

The planning issue's design review ran seven rounds (spec pushback 2,
plan pushback 3, alignment 2, plus one broken round whose result was not
used) and raised 40 findings, all accepted into the spec or plan. It also
counted 34 security items; 2 were rejected and the rest accepted or
recorded as known, each decision in its advisory.

## 1. How the plan evolved

The plan held at its core and moved a great deal at its edges. The build
tasks (1 to 6, 6b, 7, 7b and 8) all merged within about a day of each
other, on 8 Dec, and were not reworked in shape. What grew the epic from
20 planned tasks to 67 was contact with the real machine: every live run,
D1 through V3, found things the plan, its seven review rounds and every
merge review had not.

**A host session, before anything was built (4 Dec).** The agent VMs
cannot run Lima on the Mac, and the issue skills run only in the `user`
agent mode, so Task 1's trials and the human-run steps of D1, D2, V1, V3
and U1 had no executor. The owner set up a second way of working: the
coordinator session drives the epic and makes every code change, and a
separate Claude Code session on macOS, with the human's rights, runs host
work from a paste-ready host prompt in the task's body, with fixed limits.
Its result block, posted by the human as their own comment, is the run's
evidence. This carried the whole epic. Letting the issue skills run as
the human is intake vergil-project/.github#2041, and the guide to the
pattern (X1) moved into the fleet migration's planning.

**The data-disk rebase (4 to 7 Dec).** Task 1's first host round found
that a virtiofs host directory on a `vz` VM does not keep a file's owner,
group or mode inside the VM, and that the Mac's APFS volume is
case-insensitive. The design's host-directory storage could not work. The
owner ruled that the durable data moves to a dedicated Lima data disk,
formatted ext4 in the VM, with automated snapshot, verify and restore in
this epic and the disk excluded from Time Machine. The rebase
(vergil-project/.github#2048) rewrote most of the spec and plan, added
Task 6b (the restore test and the backup schedule) and Task 7b (the hook
guard deciding raw `git`'s scope from the command's target), moved the
host's travel between the Macs to vergil-project/.github#2060, and
tightened dozens of details through its own review rounds.

**The host-trial rulings (8 Dec).** Task 1's second round settled what the
Mac really supports: Lima `user-v2` for the shared network with no
root-installed helper, the Mac reaching the forge only through its
loopback forward, a throwaway site administrator per setup run instead of
any `forge-admin` API token, `fj` pinned by a trust-on-first-use hash, a
plain `cp` snapshot with a size bound, and the v17 limits the epic
accepts (§3). The decision record in vergil-services became the authority
for exact configuration, and the tasks point to it instead of copying it.
One ruling changed `vrg-vm`'s design: a repository's explicit port
forwards come first and the ignore-all rule after them, so a lab that
forwards its own ports keeps working.

**D1 met the machine (8 to 9 Dec).** The first deployment found 17
defects and gaps, each filed and fixed under the epic: the stack directory
collided with Ubuntu's `/etc/services`; `user-v2` ignores the MAC pin;
`limactl`'s JSON keys were not the ones the plan named; Forgejo 17's
create output and team-unit API differed from what setup parsed; the
firewall's subnets, listeners and boot-time load order needed work; and
the live-check scripts in `docs/operating.md` misread `nft` and probe exit
codes. Two parallel fix PRs editing the same files turned `develop` red
(vergil-project/vergil-services#41), after which related follow-ups were
batched (#30 with #51). D1 closed after two rebuilds, deployed from
`develop`.

**D2 and the agent VMs (9 Dec).** Rebuilding the agent VMs on the
forge-aware template failed on vergil-vm v2.1.57 and v2.1.58. The owner
rolled `v2.1` back to v2.1.56 and the fix went forward in v2.1.59
(vergil-project/vergil-vm#486).

**V1 and V2 (10 to 11 Dec).** V1 changed the agent VM's boundary: by the
owner's decision, vergil-project/vergil-vm#491 limits the agent VM's
access to the Mac's gateway to what it needs, and #497 then dropped the
gateway's forge-port allowance, so agents reach the forge directly on the
shared network. The runner had been stored under the wrong name (#60),
agents could not read job logs (#62, given the Actions unit at write as a
step towards agent-run releases), and after a nightly restart the runner
re-registered with labels it could not match and took no jobs (#64).
Pinning container addresses was dropped, because nerdctl 2.4.3 cannot pin
a container on two networks.

**V3 (14 to 15 Dec).** V3's first outcome was FAILURE: the restore test
had never passed. Its throwaway VM's firewall dropped Lima's SSH (#70),
and once that was fixed its Forgejo check got a 403 from a forge that
requires sign-in (#75). V3 also measured the daily backup at 35 m 43 s,
with the forge down for about 19 minutes, against the plan's 280 s; #69
now copies and hashes only the disk's allocated data, and the next live
backup took 18 s with 16 s of downtime. The owner ruled that the forge
runs offline, with any outbound need its own deliberate task (#67), and
that the host keeps only the configuration it needs (#72). Two silent
failures in the backup and the restore test were fixed (#77, #82). A
rebuild on 15 Dec proved every fix live.

**Scope changes at the close (15 Dec).** The owner decided to close the
epic and start the fleet's move onto the forge
(vergil-project/.github#2171) at once. R1 was closed as not planned,
since #2171 supersedes the roadmap, and its inputs were carried there;
vergil-project/.github#1967 stays open for it. Tasks 9 and U1 moved to
vergil-project/.github#2186, which upgrades the forge in Forgejo's
quarterly window of 14 to 28 Jan 2027, so the epic closes without the v18
rehearsal and the slip rule was not invoked. X1 moved into #2171's
planning. The documentation review covered only this epic's own docs and
spawned three doc tasks, and the services-host diagram (#55) published
alone, without a lifecycle diagram.

## 2. Lessons learned

- **Put the real machine in front of the design before reviewing it.**
  The planning issue's seven review rounds accepted 40 findings into a
  design that its first host trial then broke (host-directory storage).
  The rebase cost three days and a second full set of review rounds. A
  short spike on the target machine, done before the review rounds, would
  have found it at the start. Next time: when the design rests on
  platform behaviour nobody has observed (a filesystem, a network mode, a
  CLI's output), make a host trial the first planning step, not Task 1.
- **Reviews do not catch what only the machine knows.** 35 of the 67
  tasks were found by running things, and most were about real tool
  output: `limactl`'s JSON keys, Forgejo 17's CLI and API, `nft`'s
  output, nerdctl's networks. The engineering principle on
  machine-readable output was right; what was missing was the real output
  itself. Next time: have the spike capture each tool's actual output as
  test fixtures for the build tasks.
- **Run the scheduled jobs for real before calling them done.** The
  restore test, which is what proves the backups, had never passed until
  V3, and failed twice there. The backup's duration was an estimate until
  V3 measured it at nearly eight times the plan's figure. Both were built,
  reviewed and merged on 8 Dec. Next time: a scheduled job's acceptance
  includes one real run on the schedule's own path, with its measurements
  recorded.
- **The host session worked, at a cost in coordination.** Splitting the
  coordinator (code) from a host session (the human's rights, a scoped
  prompt, the human posting the evidence) kept every host action
  reviewable and every change attributable, with no trust shortcut. The
  cost was a host prompt drafted and approved per task, results relayed
  by hand, and helpers that lived only in a host prompt (§4, U3).
  vergil-project/.github#2041 is the way to shrink it.
- **Fixes that touch the same files go in one batch.** Parallel fix PRs
  on `docs/operating.md` and the status code turned `develop` red once
  (#41); batching #30 with #51 avoided a repeat. The coordinator already
  does this; it is worth keeping.
- **Keeping the plan's evolution log paid off.** Six small docs PRs kept
  the plan in step with what merged, so later tasks were never driven
  from instructions a ruling had replaced, and this retrospective's §1
  could be written from the log. The cost was a docs task per phase.
- **Silent failures hide in the paths nobody runs.** The backup logged
  `ok` after a failed restart or prune, and the restore test could pass
  with its result unrecorded. Both were found by merge review of
  neighbouring changes, not by the original reviews. The owner's rulings
  kept them in scope rather than accepting them, consistently.

## 3. Compromises & tradeoffs

- **Forgejo v17's limits, accepted.** The Actions job token's permissions
  cannot be lowered: on `push` runs a job can write its own repository.
  V2 proved the release gate holds against it (no push to `main`, no
  merge into it, no tag), and every upgrade must re-check it. Tokens have
  no expiry; `rotate-agent-token` is the control.
- **`fj` pinned by trust on first use.** Upstream publishes no checksum,
  so the pin is a hash taken by us.
- **Plain HTTP, for the bootstrap.** The Mac's sessions stay on its own
  loopback, and agents reach the forge on the shared network. TLS drops
  in later for the same names.
- **The flush-durability risk** of snapshotting a stopped disk was
  accepted, with checksum verification and the restore test as the check.
- **Time Machine encryption is attested by the human, not checked.** The
  Mac reports it only as a last-known state.
- **Container addresses are dynamic.** nerdctl 2.4.3 cannot pin a
  container on two networks, so the checks read addresses live.
- **The forge runs offline.** Mirrors, webhooks out and any other outbound
  need are each a deliberate future task.
- **No v18 rehearsal.** The epic closed on v17, with the upgrade moved to
  vergil-project/.github#2186. The `upgrade` command and its checks exist,
  but have only been exercised on the pin they were built against.
- **Stage 2 was not done here.** The roadmap is superseded by
  vergil-project/.github#2171, which absorbed R1's inputs, and
  vergil-project/.github#1967 stays open. The spec's founding argument,
  that the roadmap be drafted from experience, is now #2171's to keep.
- **X1, the host-session guide, was not written.** Its learnings are on
  #2171.
- **The host stays on the MacBook Pro.** Moving it between the Macs, with
  a fence and a way back, is vergil-project/.github#2060, gated on the
  Mac Studio's arrival.
- **Accepted review items.** Three items on vergil-project/vergil-services#77
  were accepted as they are (a persistent restart warning, a repeated
  append error, and no restart note on a snapshot that failed verify),
  and #14's restore-test last-passed time was kept as built.
- **Security.** The planning rounds rejected 2 security findings; each
  decision is in its advisory.

## 4. New problems & opportunities

**Unaddressed-findings sweep.** 66 tasks swept (every child but this
one), with their 54 merged PRs, the epic issue and planning issue
vergil-project/.github#1995. One untrusted item, an automated comment on
one PR, was skipped and shown to the owner. Every structured `Awaiting a
ruling` item has a closing ruling; every `fix` ruling was fixed; every
`file` ruling's issue exists. Every planning finding was accepted into
the spec or plan. Three untracked problems were found (U1 to U3 below),
and one set of security items lacked a counts line (U4); the owner ruled
on each.

Problems the epic surfaced, and where they went:

| Problem | Outcome |
| --- | --- |
| The issue skills cannot run as the human for host work | Found: vergil-project/.github#2041 (open) |
| Upstream contribution candidates for Forgejo, `fj` and nerdctl | Found: vergil-project/.github#2086 (open) |
| `fj` is not installed on amd64 agent VMs | Found: vergil-project/.github#2092 (open) |
| The cloud VM setup needs rethinking or retiring | Found: vergil-project/.github#2019 (open) |
| Moving the services host between the Macs | Found: vergil-project/.github#2060 (open, gated on the Mac Studio) |
| `repo-init` leaves new repos without `agent-audit` | Found: vergil-project/vergil-tooling#5841 (open) |
| `vrg-vm restart` skipped start stages | Filed and fixed: vergil-project/vergil-tooling#5846 |
| The agent VM's first-boot rebuild hung after the host-access change | Filed and fixed: vergil-project/vergil-vm#496 |
| `vrg-validate` does not shellcheck suffixless scripts | Filed on the owner's ruling: vergil-project/vergil-tooling#5852 (open) |
| `vrg-validate` lints a fixed set of Markdown paths | Filed on the owner's ruling: vergil-project/vergil-tooling#5853 (open) |
| A suspected dead nameserver in jobs | Measured and not found: vergil-project/vergil-services#66 (closed, not needed) |
| The v17 → v18 upgrade | Moved: vergil-project/.github#2186 (open) |
| The roadmap for leaving GitHub, and the host-session guide | Moved: vergil-project/.github#2171 (open) |
| U1. D2's result asked for the issue's step 3 (an authenticated `curl`) and step 4 (`fj version`) to be corrected, with no ruling | Dropped by the owner: D2 is closed, its result records the right commands, and the template's check was fixed in vergil-project/vergil-vm#486 |
| U2. V3 recorded that the host prompt's Time Machine check helper broke on the Mac's newer output and was fixed only in the owner's scratch copy | Found, on the owner's ruling: commented on vergil-project/.github#2171 (comment 7737796095), as input to the host-session guide |
| U3. Host-prompt helpers live only in task bodies, outside any repo and any test | Found, on the owner's ruling: the same comment on vergil-project/.github#2171 |
| U4. 4 security items on vergil-project/vergil-services#7 (D1) have no `Human ruling: security:` counts line | Ruled by the owner, who records the counts line on vergil-project/vergil-services#7 |

## 5. What's next

- **The fleet's move onto the forge:** vergil-project/.github#2171, the
  top-priority architecture change, now carrying the roadmap and the
  host-session guide.
- **The v18 upgrade:** vergil-project/.github#2186, in Forgejo's window of
  14 to 28 Jan 2027.
- **The Mac Studio:** vergil-project/.github#2060 and
  vergil-project/.github#1967.
- **Letting the issue skills run as the human:**
  vergil-project/.github#2041.

## Appendix A — Operational notes

**Releases carrying the epic's work**, from the first semver tag that
contains each PR's merge:

| Repo | Release | PRs |
| --- | --- | --- |
| vergil-tooling | v2.1.375 | vergil-project/vergil-tooling#5765 (hook guard) |
| vergil-tooling | v2.1.376 | vergil-project/vergil-tooling#5785 (`vrg-vm` forge access) |
| vergil-vm | v2.1.58 | vergil-project/vergil-vm#477 (`fj`) |
| vergil-vm | v2.1.59 | vergil-project/vergil-vm#487 (the rebuild fix) |
| vergil-vm | v2.1.60 | vergil-project/vergil-vm#492 (host access) |
| vergil-vm | v2.1.61 | vergil-project/vergil-vm#499 (forge-port allowance dropped) |

vergil-project/vergil-tooling#5864 and vergil-project/vergil-vm#504 (docs)
are not yet in a release. vergil-vm's `v2.1` was rolled back to v2.1.56
while v2.1.57 and v2.1.58 could not rebuild an agent VM, and moved forward
again with v2.1.59.

**Deployment.** vergil-services has no releases: D1 deployed from
`develop` (`aa0abc0`), and each later fix was proven by a rebuild from
`develop` with the live checks in `docs/operating.md`. D2 rebuilt every
Lima VM on the Mac, of every identity, because the ignore-all forward
rule is set at a VM's creation.

**Order.** The services host first (D1, with the backup schedule
installed so the data disk was backed up from its first day), then the
agent VMs (D2), then V1, V2 and V3. V3 was held open by `Blocked-by:`
lines for #70 and #75 and closed on a re-run of its step 7 alone, with no
rebuild.

**Nightly Ops.** The plan asked for a green scheduled Ops run including
`agent-audit` before the epic closed: vergil-services' scheduled runs of
10 to 14 Dec all passed, `agent-audit` included.
