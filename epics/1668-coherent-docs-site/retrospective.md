# coherent-docs-site — retrospective

- **Epic:** vergil-project/.github#1668
- **Spec:** [`spec.md`](spec.md)
- **Plan:** [`plan.md`](plan.md), with its `## Evolution during execution`
  log (its second entry is added with this retrospective; see §1)
- **Planning issue:** vergil-project/.github#1666

## Span

| Window | Start | End | Elapsed |
| --- | --- | --- | --- |
| Whole epic | Wed 25 Nov 2026, 14:52 UTC | Tue 8 Dec 2026, 12:43 UTC | 12 d 21 h 50 min |
| Planning | Wed 25 Nov 2026, 14:49 UTC | Wed 25 Nov 2026, 22:39 UTC | 7 h 50 min |
| Implementation | Wed 25 Nov 2026, 22:39 UTC | Tue 8 Dec 2026, 12:43 UTC | 12 d 14 h 3 min |

The epic was planned in a day, on 25 Nov. The implementation window starts
at the spec and plan PR (vergil-project/.github#1700). No task was built
until 3 Dec, when the plan was rebased (vergil-project/.github#2013) and
the first code PRs merged. From the first task PR on 3 Dec (15:42 UTC) to
the last (8 Dec, 12:43 UTC) took 4 d 21 h 1 min:

- **3–4 Dec:** the check was built, released and audited, and the audit's
  fixes were released.
- **5–6 Dec:** no task PR merged.
- **7–8 Dec:** the re-audit, the enforcement and the validation ran. The
  re-audit was stretched by stale deploys, a host DNS outage and a VM
  rebuild (§1).

## 0. At a glance

The epic set out to make the in-scope orgs' docs one coherent site:

- a hub per org with a home-page map and a Repositories tab;
- every member site linked back to its hub;
- one navigation standard;
- a check that enforces it in PR CI, in the docs deploy and daily
  across each org.

It shipped as planned, with more fix work than the plan could foresee
between the audit and the enforcement:

- **The check.** `vrg-docs-nav-check` (vergil-tooling) crawls a built
  site for orphan pages, the home-page map, the tab cap and the hub link.
  It runs in `vrg-validate`'s docs stage. It has `--audit` (build and
  published `dev`), `--coverage` (each org's lists against the org's repos)
  and `--merge` modes. Per-org docs-site lists (`lib/doc_sites.py`) drive
  it, and the docs-link check judges each org's own Pages links.
- **The hubs.** The hubs of vergil-project, logical-minds-foundry and
  mnemosys-project have a home-page map and a generated Repositories tab.
  Every member site carries a header link to its hub, staged by
  `vrg-docs-stage`. The plugin site was renamed `Vergil Claude plugin`.
- **The workflows.** vergil-actions' `ci-docs.yml` and `cd-docs.yml` run
  the check after the strict build. In `cd-docs.yml` it runs before
  publishing. A reusable `ops-docs-coverage.yml` runs the coverage check
  daily, and each org's `ops.yml` now calls it.
- **Enforcing.** Since vergil-tooling v2.1.374, the check fails builds and
  deploys in vergil-project, logical-minds-foundry and mnemosys-project.
  mq-rest-admin-project stays report-only.
  - Task 15 saw every one of the 17 docs sites pass on its first enforcing
    deploy.
  - Each org's daily coverage job ran green.
- **The fix-up.** The report-only audit (Task 11) found sites short of the
  standard, list gaps and a generated-page defect. Ten fix tasks and one
  vergil-tooling release cleared them, and the re-audit (Task 12z) passed
  with no finding in 24 repos and 3 orgs.

### Pull requests

| PR | Task | Merged | What it did |
| --- | --- | --- | --- |
| .github#1700 | docs task (.github#1669) | 2026-11-25 | docs(epic-1668): publish the spec and plan for coherent-docs-site |
| .github#2014 | rebase (.github#2013) | 2026-12-03 | docs(epic-1668): rebase coherent-docs-site onto reset points and release groups |
| plugin#1662 | 2c (plugin#1400) | 2026-12-03 | docs(site): rename the plugin site to Vergil Claude plugin |
| docs#220 | 2 (docs#194) | 2026-12-03 | docs(site): restructure the hub with a home-page map and navigation standard |
| tooling#5671 | 1a (tooling#5228) | 2026-12-03 | feat(gitignore): ignore the docs staging outputs in the managed block |
| tooling#5672 | 3 (tooling#5229) | 2026-12-03 | feat(docs-links): add the per-org docs site lists and own-org link judgement |
| ts-app#119 | dependency update (ts-app#118) | 2026-12-03 | chore(deps): update dev dependencies so the audit check passes |
| tooling#5685 | 4 (tooling#5230) | 2026-12-03 | feat(docs-nav): add vrg-docs-nav-check and run it in the docs stage |
| tooling#5692 | 5 (tooling#5231) | 2026-12-03 | feat(docs-nav): add audit, coverage and merge modes to vrg-docs-nav-check |
| tooling#5693 | 6a (tooling#5232) | 2026-12-03 | feat(docs): stage the hub's generated Repositories page |
| tooling#5698 | 6b (tooling#5233) | 2026-12-03 | feat(docs): stage the header link to the hub on member sites |
| tooling#5700 | 7 (tooling#5234) | 2026-12-04 | feat(repo-init): bring the docs site template to the navigation standard |
| actions#1523 | 8b (actions#1454) | 2026-12-04 | feat(ops): add the reusable daily docs coverage workflow |
| docs#231 | 2b (docs#195) | 2026-12-04 | feat(site): add the hub's Repositories tab |
| lmf/docs#54 | 2d (lmf/docs#48) | 2026-12-04 | docs(site): add the Repositories tab to the hub nav |
| mnemosys/docs#49 | 2e (mnemosys/docs#43) | 2026-12-04 | docs(site): add the hub's Repositories tab |
| actions#1524 | 8 (actions#1453) | 2026-12-04 | feat(ci-docs): run the docs navigation check in PR CI and the docs deploy |
| rust-lib#126 | 16 rust-lib (rust-lib#106) | 2026-12-04 | feat(text): add nth_word to return the nth word of a text |
| python-lib#140 | 16 python-lib (python-lib#98) | 2026-12-04 | feat(api): add release_version |
| ts-lib#139 | 16 ts-lib (ts-lib#106) | 2026-12-04 | feat(text): add isBlank and roll back flatted in the lockfile |
| ts-app#121 | 16 ts-app (ts-app#102) | 2026-12-04 | feat(cli): add the vowels subcommand |
| lmf/docs#56 | 12 logical-minds-foundry/docs (lmf/docs#55) | 2026-12-04 | docs(site): link Roadmap, Activity and Getting Started from the home page |
| python-app#110 | 16 python-app (python-app#85) | 2026-12-04 | feat(commands): add the release subcommand |
| rust-app#115 | 16 rust-app (rust-app#100) | 2026-12-04 | feat(odds): add the odds subcommand |
| containers#1102 | 12 vergil-project/vergil-containers (containers#1101) | 2026-12-04 | docs(site): link Languages and Operations from the home page |
| lmf/mq-resiliency-lab-for-linux#1771 | 12 logical-minds-foundry/mq-resiliency-lab-for-linux (lmf/mq-resiliency-lab-for-linux#1770) | 2026-12-04 | docs(site): bring the docs site up to the navigation standard |
| tooling#5740 | 12 coverage (tooling#5737) | 2026-12-04 | feat(docs): list vergil-services and publish the logical-minds-foundry packages output |
| lmf/mq-resiliency-observability#104 | 12 logical-minds-foundry/mq-resiliency-observability (lmf/mq-resiliency-observability#103) | 2026-12-04 | docs(site): link Getting Started from the home page |
| actions#1529 | 12 vergil-project/vergil-actions (actions#1528) | 2026-12-04 | docs(docs-site): bring the docs site to the navigation standard |
| vm#467 | 12 vergil-project/vergil-vm (vm#466) | 2026-12-04 | docs(site): link Sessions from the home page |
| tooling#5742 | 12 generated pages (tooling#5729) | 2026-12-04 | fix(docs-nav): treat the staged changelog and release pages as generated |
| tooling#5743 | 12 vergil-project/vergil-tooling (tooling#5738) | 2026-12-04 | docs(site): link the Standards, Identity & Permissions and Guides sections from the home page |
| tooling#5744 | 12 coverage (tooling#5741) | 2026-12-04 | feat(docs): mark logical-minds-foundry mq-resiliency-observability as versioned |
| lmf/.github#441 | 17b (lmf/.github#432) | 2026-12-07 | ci(ops): run the daily docs coverage check |
| mnemosys/.github#144 | 17c (mnemosys/.github#134) | 2026-12-07 | ci(ops): run the daily docs coverage check |
| tooling#5750 | 13 (tooling#5236) | 2026-12-07 | feat(docs-nav): enforce the docs navigation check in the in-scope orgs |
| tooling#5751 | 17a allowlist (tooling#5749) | 2026-12-07 | feat(secrets-inherit): allow secrets: inherit to ops-docs-coverage.yml |
| .github#2075 | 17a (.github#1697) | 2026-12-07 | ci(ops): run the daily docs coverage check |
| tooling#5766 | doc-review (tooling#5237) | 2026-12-08 | docs: bring the reference pages up to the enforcing docs nav check |
| plugin#1734 | doc-review vergil-project/vergil-claude-plugin (plugin#1732) | 2026-12-08 | docs: rename the old plugin name in repository-standards |
| docs#236 | doc-review vergil-project/docs (docs#234) | 2026-12-08 | docs(site): bring the navigation standard and CI pages up to date |
| actions#1533 | doc-review vergil-project/vergil-actions (actions#1531) | 2026-12-08 | docs(workflows): add the cd-docs workflow page |

### Counts

- Repos touched: 19 with PRs, across three orgs: 13 in vergil-project
  (.github, docs, vergil-tooling, vergil-actions, vergil-claude-plugin,
  vergil-containers, vergil-vm and the six fixtures), 4 in
  logical-minds-foundry (.github, docs, mq-resiliency-lab-for-linux,
  mq-resiliency-observability) and 2 in mnemosys-project (.github, docs).
- Tasks: 62 children besides this retrospective, 42 PRs. The plan filed
  the docs task, Tasks 1a–17c, the 18 fixture-run tasks of Task 16 and the
  bookends. Execution added 17:
  - the rebase (.github#2013);
  - 11 tasks from the audit: 7 site fixes, 2 list fixes, the
    generated-page fix (vergil-tooling#5729, brought in by ruling) and the
    `12 release` deployment;
  - 1 enabling task (tooling#5749, `17a allowlist`);
  - the fixture dependency update (ts-app#118);
  - 3 documentation-review siblings.
  The 20 tasks without a PR are deployments and validations, which record
  their result as a comment.
- Releases carrying the epic's work, all cut by the human:
  - vergil-tooling v2.1.369 (1a), v2.1.370 (3), v2.1.371 (4), v2.1.372 (5,
    6a, 6b, 7; the report-only release of Task 9), v2.1.373 (the fixes of
    `12 release`) and v2.1.374 (13 and the 17a allowlist; Task 14);
  - vergil-actions v2.1.107 (8 and 8b; Task 10);
  - vergil-claude-plugin v2.1.113 (2c);
  - vergil-vm v2.1.57 (its site fix);
  - the six fixtures: python-lib v0.1.11, python-app v0.1.11, rust-lib
    v0.1.11, rust-app v0.1.10, ts-lib v0.1.15 and ts-app v0.1.12.

  Five docs-only PRs in released repos carry no release record:
  vergil-actions#1529 and #1533, vergil-containers#1102,
  vergil-claude-plugin#1734 and vergil-tooling#5766. Their content
  reaches the published `dev` sites through each merge's deploy, and a
  versioned release carries it with each repo's next release. The hubs'
  and labs' PRs were not checked for release records.
- Security: the epic carries the `security` label on one task
  (vergil-fixture-ts-app#118). One security item was recorded during the
  re-audit (vergil-project/.github#2061, GHSA-5m88-r59f-285p), and it is
  tracked outside the epic.

### Triage

From `vrg-non-review-item tally` for each task. No task is from before the
triage release. Task 11 (vergil-project/.github#1694) is **unknown**:
the tally refuses one of its comments as a malformed ruling line, and
counts it nowhere (§4, U2).

| Task | A | B | C | Untiered | Legacy | Out-of-scope | Defect | Accept | Fix | Decline | Dismiss | File | Matched |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| docs task .github#1669 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| rebase .github#2013 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 1a tooling#5228 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 2/2 |
| 1b .github#1691 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 2 docs#194 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1/1 |
| 2b docs#195 | 2 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0/1 |
| 2c plugin#1400 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 2d lmf/docs#48 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0/1 |
| 2e mnemosys/docs#43 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0/1 |
| 3 tooling#5229 | 4 | 1 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1/1 |
| 4 tooling#5230 | 1 | 3 | 6 | 0 | 0 | 0 | 0 | 2 | 2 | 0 | 2 | 0 | 2/6 |
| 5 tooling#5231 | 2 | 0 | 6 | 0 | 0 | 0 | 0 | 4 | 1 | 0 | 0 | 1 | 5/6 |
| 6a tooling#5232 | 2 | 1 | 2 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 2/2 |
| 6b tooling#5233 | 4 | 1 | 4 | 0 | 0 | 0 | 0 | 2 | 0 | 1 | 1 | 0 | 4/4 |
| 7 tooling#5234 | 5 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 1/2 |
| 8 actions#1453 | 2 | 1 | 2 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 1/2 |
| 8b actions#1454 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 9 .github#1692 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 10 .github#1693 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 11 .github#1694 | unknown | unknown | unknown | unknown | unknown | unknown | unknown | unknown | unknown | unknown | unknown | unknown | unknown |
| 12 lmf/docs lmf/docs#55 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 12 lmf/mq-resiliency-lab-for-linux lmf/mq-resiliency-lab-for-linux#1770 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 12 lmf/mq-resiliency-observability lmf/mq-resiliency-observability#103 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 2 | 3/3 |
| 12 vergil-actions actions#1528 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1/1 |
| 12 vergil-containers containers#1101 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 12 vergil-tooling tooling#5738 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0/1 |
| 12 vergil-vm vm#466 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0/1 |
| 12 coverage tooling#5737 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 12 coverage tooling#5741 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 12 generated pages tooling#5729 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0/1 |
| 12 release .github#2059 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 12z .github#1695 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 13 tooling#5236 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 14 .github#1696 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 15 .github#1698 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 16 python-app#85 | 3 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1/1 |
| 16 python-app#86 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 16 python-app#87 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 16 python-lib#100 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0/0 |
| 16 python-lib#98 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1/1 |
| 16 python-lib#99 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 16 rust-app#100 | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 1/1 |
| 16 rust-app#101 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 16 rust-app#102 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 16 rust-lib#106 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0/1 |
| 16 rust-lib#107 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 16 rust-lib#108 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 16 ts-app#102 | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 1/1 |
| 16 ts-app#103 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 16 ts-app#104 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 16 ts-lib#106 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0/1 |
| 16 ts-lib#107 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 16 ts-lib#108 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| dependency update ts-app#118 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 17a .github#1697 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1/1 |
| 17a allowlist tooling#5749 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 17b lmf/.github#432 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 17c mnemosys/.github#134 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| doc-review tooling#5237 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| doc-review docs docs#234 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| doc-review vergil-actions actions#1531 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| doc-review vergil-claude-plugin plugin#1732 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| **Total** | **51** | **7** | **43** | **0** | **0** | **0** | **3** | **12** | **4** | **5** | **18** | **5** | **28/43 (65%)** |

Of the rulings, 28 of 43 used the word their item recommended.

## 1. How the plan evolved

The plan held. Every planned task ran in its planned order, and every
planned human stop happened where the plan put it: the releases before
1b, 9, 10 and 14, the conditional `12 release`, Task 16's fixture releases
and the human's review of the audit. What changed was the volume and shape
of the work between the audit and enforcement, and two gaps the plan could
not see.

- **The rebase (3 Dec).** The epic waited eight days after planning. On
  3 Dec it was rebased onto the plan format of reset points and release
  groups (the plan's first Evolution entry). No design changed.
- **The audit's fix work was broader than one task per site.** The plan
  expected Task 11 to file one `12-*` task per short site. The human's
  review (rulings R1–R6, all accepted) produced:
  - **Seven site fixes**, most of them home-page links to sections the map
    missed.
  - **Two list fixes** (`12 coverage`). The lists lacked vergil-services
    and logical-minds-foundry's `packages` output, and had marked
    mq-resiliency-observability unversioned; #5741 marked it versioned.
  - **A defect in the check itself.** The staged changelog and release
    pages raised orphan and hub-link warnings on every site that had them.
    It was fixed at the source by vergil-tooling#5729, which joined the
    epic on the human's ruling, rather than by a fix per site.

  Scope changes, each drafted by the agent and posted by the human, moved
  work to where it belonged:
  - fixture python-app#85 and tooling#5737 took on extra fixes;
  - lmf/mq-resiliency-observability#103 and tooling#5729 had parts split
    off;
  - .github#2059 changed as described below.
- **`12 release` counted a scheduled deploy (.github#2059).** The task
  expected to dispatch the hub's docs deploy after v2.1.373. The agent
  identity cannot dispatch workflows, and the hub's scheduled `CD Docs
  Refresh` had already run on v2.1.373. On the human's ruling, a scope
  change let that run satisfy the step.
- **The re-audit waited on stale deploys and two outages.**
  - The first 12z run stopped `blocked`: 13 sites' published `dev`
    predated v2.1.373. The human dispatched each site's `cd.yml`.
  - The next run died on a host DNS outage. The one after was killed when
    the VM was rebuilt.
  - On the rebuilt VM, the 24 audits took about four minutes, against
    well over an hour for vergil-tooling's alone before.
  - The re-audit's only findings were two transient HTTP 503s from GitHub
    Pages, which cleared on a rerun.
- **17a needed an enabling task (tooling#5749).** The plan had
  vergil-project's `docs-coverage` job pass the App keys "as its existing
  jobs do", that is `secrets: inherit`. `vrg-validate`'s `secrets-inherit`
  check allowed it only for a fixed list of vergil-actions workflows. On
  the human's `file` ruling, tooling#5749 added `ops-docs-coverage.yml` to
  the list and shipped in the same release as Task 13. 17b and 17c pass
  the keys by name and were not affected.
- **The enforcing release stalled after publishing.** v2.1.374 published
  and installed, but its post-release dependency update failed (a stricter
  `ty` rejected one test). The release then held the repo's release lock,
  which blocked the fix's PR. The human finished it with
  `vrg-release --resume 2.1.374 --without-deps`, and the fix,
  vergil-tooling#5756, landed outside the epic. The guidance gap is in the
  intake queue (vergil-project/.github#2073).
- **The documentation review spawned three siblings.** They were the
  plugin's old name, a missing `cd-docs` workflow page and the hub's
  navigation-standard and CI pages. All three merged before this
  retrospective.

The plan's second Evolution entry, added with this retrospective, records
these deviations and their authority.

## 2. Lessons learned

- **Audit report-only first, then enforce.** Running the released check
  report-only across every site (Task 11) before enforcing (Task 13) cost
  a round of fixes. It also meant enforcement broke nothing: all 17 sites
  passed on their first enforcing deploy. Keep this shape for any new
  gate.
- **A finding repeated on many sites is a defect in the check.** The
  generated-page warnings appeared wherever a site staged a changelog.
  Fixing them at the source (tooling#5729) cleared them everywhere, where
  per-site fixes would have worked around a tool bug.
- **Workflow dispatch is a human step, so plan for it.** The agent
  identity cannot dispatch workflows. That turned stale deploys (12z), the
  hub redeploy (`12 release`) and the post-merge `Ops` runs (17a–17c,
  Task 15) into human hand-offs. A validation task that needs a fresh run
  should say so and batch its dispatches into one list for the human.
- **A pre-release run does not prove post-release behaviour.** Task 15
  refused to count a coverage run from before v2.1.374. That was right:
  the release changed the mode under test.
- **Check a reusable-workflow caller against the gate's allowlists at
  planning time.** 17a's `secrets: inherit` collided with an allowlist
  the plan never consulted. A design-review question ("which
  `vrg-validate` checks does this workflow change touch?") would have
  surfaced it before execution.
- **Driving sub-agents: a background waiter is not a completion.**
  - Several task runners ended their turn on a background job whose
    notice never reached them. One 12z run sat finished but unreported
    for hours.
  - The driver took to watching each submitted PR's state itself instead
    of waiting on the runner. It now stops a runner that has reported its
    final result rather than leaving it holding a stale waiter.
- **Infrastructure speed matters to validation epics.** The audits went
  from over an hour to minutes after the VM rebuild, which was meant to
  fix IPv6 name resolution. A slow host turned every re-audit into a long wait and a
  window for outages to interrupt.

## 3. Compromises & tradeoffs

- **mq-rest-admin-project stays report-only.** It is not in scope. Its
  sites are checked but not gated.
- **The 17a allowlist entry widens `secrets: inherit`.** It is one more
  workflow allowed to receive every secret of its caller. It is accepted
  because the App keys live in the `automation` environment, which reaches
  a reusable workflow only that way. vergil-project's other ops jobs make
  the same trade.
- **v2.1.374 shipped without its dependency update.** It was finished
  with `--without-deps`, and the `ty` bump landed afterwards through
  tooling#5756. The failed update PR (#5755) stays open until the next
  vergil-tooling release closes it.
- **Docs-only fixes wait for their repos' next release.** Five docs-only
  PRs (§0 Counts) are merged but unreleased. Their content reaches the
  published `dev` sites through each merge's deploy, but no versioned
  release carries them yet.
- **One reference note rests on an audit observation.** The note that
  `vrg-docs-nav-check` needs `uv run` in vergil-tooling's own checkout
  (tooling#5766) came from the Task 11 run. Neither the writer nor the
  merge reviewer checked it against the image definition.

## 4. New problems & opportunities

**Unaddressed-findings sweep.** It covered 62 tasks (every child but this
one), their 42 merged PRs, the epic issue and the planning issue
vergil-project/.github#1666. Every item read was trusted, and none was
skipped.

- **Rulings on record, all closed.** Every `Awaiting a ruling` item has a
  trusted ruling.
  - **`file` rulings:** each filed issue exists: vergil-tooling#5669,
    #5690, #5725, #5739, #5741 and #5749, and
    logical-minds-foundry/.github#440.
  - **`fix` rulings:** each was carried out (vergil-tooling#5230 N0.1 and
    N0.2, #5231 N0.6, #5234 N0.3).
  - **`Filed without a ruling`:** every list reads "none".
- **Security:** two items, each closed by a counts ruling on the epic
  (`1 findings: 0 fix, 1 record, 0 reject`). Both are recorded privately.
- **Design review:** 42 findings over five rounds, all accepted. The one
  out-of-scope finding is vergil-project/vergil-claude-plugin#1390, and the
  inactive-org follow-up is mq-rest-admin-project/.github#59.
- **Already tracked:**
  - Validations waiting on a human to dispatch a workflow:
    vergil-project/.github#497 and vergil-project/vergil-claude-plugin#835.
  - The release guidance for a failed dependency update:
    vergil-project/.github#2073.
  - The `ty` fix: vergil-project/vergil-tooling#5756.
  - The vergil-containers image jobs that failed during the re-audit:
    vergil-project/.github#2061.
- **Untracked problems found:** five, each ruled by the human:
  - **U1, dropped.** A python-app fixture submit printed rust-app output.
    Reason: it survives only as a note, with no record to act on.
  - **U2, filed** as vergil-project/.github#2081. `vrg-non-review-item
    tally` rejects Task 11's lettered ruling lines, so the Triage table
    shows Task 11 as unknown.
  - **U3, dropped.** vergil-project/.github#1691's sync evidence names
    vergil-fixture-ts-app refs under the wrong repos. Reason: an error in
    a closed record, with nothing to fix in code.
  - **U4, dropped.** vergil-claude-plugin v2.1.113's release comment
    names a vergil-tooling version. Reason: the pattern predates the epic,
    and the plugin's install step reinstalls vergil-tooling.
  - **U5, dropped.** The `uv run` note in vergil-tooling#5766 was not
    checked against the image definition. Reason: the epic's audit runs
    hit the failure the note describes.

## 5. What's next

- **Release guidance for a failed dependency update:**
  vergil-project/.github#2073, in the intake queue.
- **The open dependency-update PR** vergil-tooling#5755 closes with the
  next vergil-tooling release (a human action), which also ships the
  documentation review's tooling#5766.
- **Next releases** of vergil-actions, vergil-containers and
  vergil-claude-plugin carry their docs-only fixes (§3).
- **The security item** vergil-project/.github#2061 is tracked outside the
  epic.

## Appendix A — Operational notes

The order that worked, for a future gate rolled out the same way:

1. Release the check report-only (Task 9), then the workflows that run it
   (Task 10), each with its release record checked by a deployment task.
2. Rebuild the hubs (2b, 2d, 2e) on the released staging, then run the
   fixture trio (change, release, validate) in each language fixture
   (Task 16). The six fixture releases ran in parallel. A validation
   dispatched before its repo's release runs finished saw the old
   version, so wait until a repo has no queued or running run.
3. Audit every repo (Task 11) with `vrg-docs-nav-check --audit --json`,
   each in its own container, `--coverage <org>` from an org clone, then
   `--merge`.
   - In vergil-tooling's own checkout, run it as `vrg-container-run --
     uv run vrg-docs-nav-check …`.
   - Each output file starts with container provisioning lines, so parse
     from the JSON object.
   - `ls */*/` misses the hidden `.github` repos.
4. Fix, release (`12 release`), then redeploy every fixed site's `dev`
   before the re-audit. A re-audit on a stale `dev` judges the old site.
5. Enforce in one release (Task 13 + 14), then dispatch every site's
   `cd.yml` and each org's `Ops` once, and read the results (Task 15).
