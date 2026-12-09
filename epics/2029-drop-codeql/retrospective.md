# drop-codeql — retrospective

- **Epic:** vergil-project/.github#2029
- **Spec:** [`spec.md`](spec.md)
- **Plan:** [`plan.md`](plan.md). It has no `## Evolution during execution`
  log: none was written during execution (§1, §3).
- **Planning issue:** vergil-project/.github#2028

**Span:**

| Window | Start | End | Elapsed |
| --- | --- | --- | --- |
| Whole epic | Thu 03 Dec 2026, 21:39 UTC | Wed 09 Dec 2026, 15:47 UTC | 5 d 18 h 7 min |
| Planning | Thu 03 Dec 2026, 21:37 UTC | Fri 04 Dec 2026, 12:55 UTC | 15 h 18 min |
| Implementation | Fri 04 Dec 2026, 12:55 UTC | Wed 09 Dec 2026, 15:47 UTC | 5 d 2 h 51 min |

The implementation window starts with the spec-and-plan PR. No other task
PR merged before Tue 08 Dec 2026, 12:47 UTC, so the code work itself ran
from then to the last merge, in 1 d 2 h 59 min.

## 0. At a glance

**What we set out to do:** remove CodeQL from every repo in
`vergil-project`, `mnemosys-project` and `logical-minds-foundry`, ahead of
the move to a self-hosted Forgejo forge, where the CodeQL licence does not
allow automated CI analysis. Semgrep and Trivy stay. The removal ran in four
steps, each released before the next: rulesets, then the job and action,
then the caller lines and the tooling, then the input.

**What shipped:** all four steps, in order, across 18 repos in three orgs.
No fleet ruleset requires a CodeQL check, `ci-security.yml` has no `codeql`
job and no `run-codeql` input, vergil-tooling no longer knows about CodeQL
(`vrg-sarif-evaluate` is gone), no fleet `ci.yml` passes `run-codeql`, and
the current docs no longer describe CodeQL as fleet tooling. One fixture run
per language (python, rust, TypeScript) confirmed the released change.

**Counts:** 35 tasks (34 closed by the work, plus this retrospective), 23
PRs merged (24 with this one), 18 repos touched and 7 releases cut.

| Step | PR | What it did |
| --- | --- | --- |
| Plan | vergil-project/.github#2046 | Added the spec and plan |
| 1 | vergil-project/vergil-tooling#5768 | Stopped the CI-gates rulesets from requiring `security / codeql` and `CodeQL` |
| 2 | vergil-project/vergil-actions#1534 | Removed the CodeQL action, the `codeql` job and the evidence gate's CodeQL branch; deprecated `run-codeql` |
| Fixture | vergil-project/vergil-fixture-python-lib#145 | Added `is_final_release` and rolled back `packaging` in `uv.lock` |
| Fixture | vergil-project/vergil-fixture-ts-lib#144 | Added `isPalindrome` and rolled back `brace-expansion` in the lockfile |
| Fixture | vergil-project/vergil-fixture-rust-lib#131 | Added `second_word` and refreshed locked dependencies |
| 3 | vergil-project/vergil-tooling#5783 | Removed the remaining CodeQL code and the `vrg-sarif-evaluate` command |
| 3 | vergil-project/docs#238 | Dropped `run-codeql: false` from `ci.yml` |
| 3 | vergil-project/packages#90 | Same |
| 3 | vergil-project/vergil-python#116 | Same |
| 3 | vergil-project/vergil-claude-plugin#1738 | Same |
| 3 | vergil-project/vergil-containers#1117 | Same |
| 3 | vergil-project/.github#2089 | Same |
| 3 | vergil-project/vergil-vm#476 | Same |
| 3 | vergil-project/vergil-services#16 | Same |
| 3 | logical-minds-foundry/docs#57 | Same |
| 3 | logical-minds-foundry/.github#442 | Same |
| 3 | mnemosys-project/docs#51 | Same |
| 3 | mnemosys-project/.github#145 | Same |
| Docs | mnemosys-project/melete#295 | Dropped the CodeQL checks from melete's repository-standards page |
| Docs | mnemosys-project/melete#294 | Updated a locked dependency so melete's gate passed again (added during execution) |
| 4 | vergil-project/vergil-actions#1549 | Deleted the deprecated `run-codeql` input |
| Docs | vergil-project/vergil-tooling#5836 | Dropped CodeQL from the five vergil-tooling site guides |

**Releases:**

| Release | Published |
| --- | --- |
| vergil-tooling v2.1.375 (step 1) | Tue 08 Dec 2026, 13:05 UTC |
| vergil-actions v2.1.108 (step 2) | Tue 08 Dec 2026, 16:23 UTC |
| vergil-fixture-ts-lib v0.1.16 | Tue 08 Dec 2026, 18:02 UTC |
| vergil-fixture-python-lib v0.1.12 | Tue 08 Dec 2026, 18:05 UTC |
| vergil-fixture-rust-lib v0.1.12 | Tue 08 Dec 2026, 18:15 UTC |
| vergil-tooling v2.1.376 (step 3) | Tue 08 Dec 2026, 18:37 UTC |
| vergil-actions v2.1.110 (step 4) | Wed 09 Dec 2026, 14:43 UTC |

**Repos touched (18):** vergil-project/.github, docs, packages,
vergil-actions, vergil-claude-plugin, vergil-containers, vergil-python,
vergil-services, vergil-tooling, vergil-vm and the three fixtures
(python-lib, rust-lib, ts-lib); mnemosys-project/.github, docs and melete;
logical-minds-foundry/.github and docs. Every fleet repo's rulesets were
updated too (step 1), without a PR.

### Triage

From `vrg-non-review-item tally --json`, one row per task. Columns: Tier
A, B and C items, untiered items, legacy comments, the merge review's
out-of-scope and defect findings, the human's rulings (accept, fix, decline,
dismiss, file), and rulings matching their recommendation over all rulings.

| Task | A | B | C | Untiered | Legacy | Out-of-scope | Defect | Accept | Fix | Decline | Dismiss | File | Matched |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| logical-minds-foundry/.github#439 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| logical-minds-foundry/docs#53 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1/1 |
| mnemosys-project/.github#143 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| mnemosys-project/docs#48 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1/1 |
| mnemosys-project/melete#292 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| mnemosys-project/melete#293 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/.github#2030 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/.github#2042 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/docs#227 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1/1 |
| vergil-project/packages#89 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-actions#1518 | 3 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1/1 |
| vergil-project/vergil-actions#1519 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-actions#1520 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-actions#1521 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-actions#1522 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-claude-plugin#1692 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-containers#1097 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-fixture-python-lib#136 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-fixture-python-lib#137 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-fixture-python-lib#138 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-fixture-rust-lib#123 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-fixture-rust-lib#124 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-fixture-rust-lib#125 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-fixture-ts-lib#136 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-fixture-ts-lib#137 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-fixture-ts-lib#138 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-python#115 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1/1 |
| vergil-project/vergil-services#13 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-tooling#5701 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-tooling#5702 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-tooling#5703 | 5 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1/1 |
| vergil-project/vergil-tooling#5704 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-tooling#5834 | 2 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-vm#465 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| **Total** | **25** | **0** | **6** | **0** | **0** | **0** | **1** | **1** | **0** | **0** | **4** | **1** | **6/6 (100%)** |

The epic issue's own rulings are not in the table: two follow-ups ruled
`decline`, and two security-related items ruled `fix` (§4).

## 1. How the plan evolved

No "Evolution during execution" log was written into `plan.md`, so this
section is rebuilt from the epic's and the tasks' issue comments.

The design held. The four-step order and the deprecate-then-delete handling
of the input under `v2.1` ran as planned: Task 4 was blocked by the ruleset
rollout, Tasks 9a–9l by the step 2 release, and Task 10 by every caller
line. The records show no PR waiting on a CodeQL check that never reported.
The plan filed 33 tasks; 35 ran. The two extra tasks were:

- **vergil-project/vergil-tooling#5834**, the vergil-tooling doc task. Spec
  §6.6 expected the documentation review to spawn it, so it was planned in
  kind but filed at run time.
- **mnemosys-project/melete#293**, which was not foreseen. Task 9m's
  `vrg-validate` failed for a reason outside its scope: one security-related
  item, ruled `fix`. The fix landed first, then 9m merged.

The deviations were in how the deployments and validations ran:

- **Ruleset convergence (Task 3).** §6.4 relied on the nightly `ops.yml`
  runs to apply the released rulesets overnight, with a hand-run `update`
  only where the audit still flagged a repo. On its first run, Task 3 found
  no completed `ops.yml` run since v2.1.375, and 11 repos still required
  CodeQL. The human then ran `vrg-github-repo-config update` on every active
  repo, and once more on `logical-minds-foundry/mq-gateway-replay-lab`,
  which still had four CodeQL lines after the first pass. This undid a
  planning change: the original plan handed the human all 24 `update`
  commands, and plan review P1.6 replaced them with the overnight
  convergence. The audit then
  showed no CodeQL check in any of the 24 repos. In six repos the latest
  `ops.yml` run had failed. The human declined a follow-up because those
  failures are known and are being fixed outside this epic.
- **Fixture validations.** All three validations (Task 6) first ended
  `blocked` on check 2, which needs an `ops.yml` run started after the
  vergil-actions release under test. v2.1.108 touched the `ops-*`
  workflows through its pin updates. The agent identity cannot dispatch a
  workflow, so the human dispatched `ops.yml` on the three fixtures and the
  validations passed within minutes. The proposed change to the
  `fixture-run` recipe was declined, because agents are being given dispatch
  access.
- **The rust-lib fixture change.** It also stopped before merge review on a
  security-related item outside its scope, ruled `fix`, and was fixed in the
  change PR.
- **The step 4 slip.** Every caller-line PR merged on Tue 08 Dec except
  vergil-containers#1117. It opened at 16:43, sat overnight, and merged on
  Wed 09 Dec at 13:22 after its one commit was re-made at 12:50. Its cause
  is **unknown** from the trusted record. Task 10 was blocked by every
  caller line, so this moved step 4 and the v2.1.110 release to the next
  day.
- **The documentation review** found the five vergil-tooling site guides
  that spec §6.6 named, and spawned #5834. That PR's merge review caught one
  defect: the evidence-convention examples still listed `python.sarif`, the
  per-language CodeQL output. It was fixed before merge. The review found no
  other current fleet doc describing CodeQL.

## 2. Lessons learned

- **Removing in step, with one release per step, works and costs little.**
  Four releases in two repos, plus three fixture releases, ran in about 26
  hours. Ordering by `Blocked-by` kept every fleet PR mergeable throughout.
  Next time, keep the pattern for any removal that crosses a reusable
  workflow and the rulesets.
- **Relying on the nightly ops runs did not hold when timing mattered.** The
  plan counted on overnight convergence, but the rollout happened in the
  afternoon, and six repos' `ops.yml` runs were failing. The plan review
  had removed the 24 hand-run commands as redundant (P1.6), and execution
  went back to them. A review finding that removes a human step deserves a
  second look at timing. A deployment that
  depends on ops convergence should assume a hand-run or dispatched update.
  Agent dispatch access, now in progress, should remove the wait.
- **Fixture validation is gated on ops runs after a vergil-actions
  release.** Any vergil-actions release that touches an `ops-*` workflow,
  even through a pin bump, blocks fixture check 2 until `ops.yml` runs
  again. This is worth knowing when timing a release that fixture runs
  depend on.
- **Rulings that follow the recommendation can treat the same issue
  differently.** The "pages not in the mkdocs nav" note came up in three
  docs repos. Two agents recommended `dismiss`, one recommended `file`, and
  each ruling followed its recommendation. So mnemosys-project/docs got
  mnemosys-project/docs#50, while vergil-project/docs and
  logical-minds-foundry/docs got nothing. All six Tier C rulings matched
  their recommendation. Matching is not the same as consistency across
  tasks.
- **A small, mechanical change still found side issues.** Two
  security-related items surfaced only because a gate ran on otherwise
  unrelated repos. The one-line caller tasks were cheap carriers for this
  kind of fleet hygiene.

## 3. Compromises and tradeoffs

- **The plan has no Evolution log.** The deviations in §1 were recorded only
  in issue comments, and §1 is rebuilt from them. The plan, read alone,
  still describes overnight ruleset convergence as the way it went.
- **Repos outside the fleet were left to break** (spec §5). A repo in
  another org that calls `ci-security.yml@v2.1` and still passes
  `run-codeql`, or whose ruleset still requires a CodeQL check, now fails or
  waits. It is fixed if and when it is revived.
- **The action was removed outright under `v2.1`**, a deliberate break of
  the minor-version contract. No fleet repo called it directly.
- **Existing CodeQL code-scanning alerts are stale**, and
  `codeql-action/upload-sarif` stays in use. Both are left to the Forgejo
  migration.
- **`run-standards`, the other unused input of `ci-security.yml`, stays**
  (spec §5). It is now tracked in intake as vergil-project/.github#2135.
- **The ruleset rollout rests partly on the human's report.** The
  fleet-wide `update` runs were recorded from the human's report with no
  pasted output, and confirmed by the agent's own audits.

## 4. New problems and opportunities

**The unaddressed-findings sweep.** 34 tasks were swept, plus the epic
issue and the planning issue, all through `vrg-issue-read`: their trusted
comments and their 23 merged PRs (bodies only; no PR had a conversation,
review or inline comment). No item was skipped as untrusted.

- **Task rulings:** 6 `Awaiting a ruling` items, all ruled (1 accept, 4
  dismiss, 1 file). The `file` ruling's issue exists:
  mnemosys-project/docs#50 (open). No item was ruled `fix` and left
  unfixed, and no task has a `Filed without a ruling` entry.
- **Epic rulings:** two follow-ups ruled `decline` (the `ops.yml` failures,
  and the `fixture-run` recipe change), and 2 security-related items, both
  ruled `fix` and both fixed.
- **Planning issue:** 17 design-review findings over four rounds, all
  accepted. The 31 discards (8, 6, 8 and 9 by round) each give a reason.
  The one problem outside the spec went to intake as
  mnemosys-project/.github#141.
- **Untracked problems found:** three, each ruled by the human:
  - **U1, filed.** The unused `run-standards` input of `ci-security.yml`
    had no issue tracking it. It is now vergil-project/.github#2135, in
    intake: remove it the way `run-codeql` was removed.
  - **U2, dropped.** This epic's plan was never given its Evolution log.
    The human dropped it because §1 of this retrospective holds the record.
  - **U3, dropped.** The overnight delay of vergil-containers#1117 has no
    recorded cause. The human dropped it: it had no lasting effect.

**Opportunities:**

- The same step-ordered pattern fits the next tool removals. Epic
  vergil-project/.github#2084 (drop mypy) is already running that way.
- Agent workflow dispatch, already in progress, would remove both human
  waits this epic hit: the ruleset convergence and the fixture `ops.yml`
  runs.

## 5. What's next

- **The Forgejo migration**, where SARIF upload, code scanning and the
  remaining GHAS checks get settled: running notes in
  vergil-project/.github#1492, and the Henocles direction in
  vergil-project/.github#1964.
- **vergil-project/.github#2084**, drop mypy and adopt ty, the next
  removal in the same shape.
- **mnemosys-project/docs#50**, the nav follow-up this epic filed.
- **vergil-project/.github#2135**, removing the `run-standards` input, in
  intake.
