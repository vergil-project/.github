# index-build-resilience — retrospective

- **Epic:** vergil-project/.github#1934
- **Spec:** [`spec.md`](spec.md)
- **Plan:** [`plan.md`](plan.md), with its `## Evolution during execution` log
- **Planning issue:** vergil-project/.github#1933

## Span

| Window | Start | End | Elapsed |
| --- | --- | --- | --- |
| Whole epic | Mon 30 Nov 2026, 13:34 UTC | Tue 1 Dec 2026, 00:22 UTC | 10 h 48 min |
| Planning | Mon 30 Nov 2026, 13:33 UTC | Mon 30 Nov 2026, 18:02 UTC | 4 h 29 min |
| Implementation | Mon 30 Nov 2026, 18:02 UTC | Mon 30 Nov 2026, 23:36 UTC | 5 h 33 min |

The implementation window runs from the merge of the spec and plan PR
(Task 1, vergil-project/.github#1951) to the last task PR merged
(vergil-project/vergil-containers#1079). The whole-epic window ends when
Task 12, the last validation, closed.

## 0. At a glance

On 2026-11-30 degraded Ubuntu mirrors failed the index publish of the
vergil-tooling 2.1.362 release, because `build-index` (`publish-index.yml`)
and `package-sign` (`cd-release.yml`) apt-installed their tools on a bare
runner on every run. The epic set out to make a slow or failing mirror
unable to fail a release: bake the tools into the Vergil base image once,
run both jobs in `<prefix>-base:latest` with no apt step, guard against a
bare-runner apt call coming back, and prove both jobs before any product
release depended on them. All of it shipped. The first proof release of
`package-sign` failed on an rpm macro that names `gpg2`, which the base
image does not carry; a forward fix and a stronger image check followed
within the hour, and the proof release then completed. The next
vergil-tooling release (v2.1.364) ran both jobs in the container and
succeeded.

### Pull requests

| PR | Task | What it did |
| --- | --- | --- |
| vergil-project/.github#1951 | 1 (#1935) | Added the spec and plan. |
| vergil-project/vergil-containers#1074 | 2 (#1071) | Installed `createrepo-c` in the base image and added the `release tools run` build invariant over the seven tools. |
| vergil-project/vergil-actions#1492 | 5 (#1486) | Ran `build-index` in the prefixed base image, with a `container-prefix` input and no apt step. |
| vergil-project/vergil-actions#1491 | 6 (#1487) | Ran `package-sign` in the base container, with no apt step. |
| vergil-project/vergil-actions#1494 | 7 (#1488) | Added `check-bare-apt` to `validate-custom`. |
| vergil-project/packages#83 | 10 (#81) | Said in the README where the index is built and the packages signed. |
| vergil-project/vergil-actions#1499 | doc-review (#1490) | Documented the base image both jobs run in. |
| vergil-project/vergil-actions#1500 | added (#1498) | Signed rpms with the `gpg` on `PATH`, not the macro's `gpg2`. |
| vergil-project/vergil-containers#1079 | added (#1078) | Made the release tools invariant sign and verify a throwaway rpm. |

### Counts

- Repos touched: 4 with PRs (.github, vergil-containers, vergil-actions,
  packages), plus vergil-tooling for the last validation.
- Tasks: 16 children (12 plan tasks, 2 bookends, 2 added during
  execution); 9 PRs; 6 operational tasks with no PR, their results
  recorded as comments (deployments 3 and 8, validations 4, 9, 11
  and 12).
- Releases cut for the epic: vergil-containers v2.1.52; vergil-actions
  v2.1.103 and v2.1.104; packages v1.1.4 (the proof release, resumed after
  the fix). vergil-tooling v2.1.364 was the release Task 12 validated.

### Triage

From `vrg-non-review-item tally --issue <task> --json`.

| Task | A | B | C | Untiered | Legacy | Out of scope | Defect | accept | fix | decline | dismiss | file | Matched / total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| .github#1935 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-containers#1071 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-containers#1072 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-containers#1073 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-actions#1486 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-actions#1487 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-actions#1488 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-actions#1489 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| packages#80 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| packages#81 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 / 0 |
| packages#82 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-actions#1490 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-actions#1498 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-containers#1078 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-tooling#5587 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| **Total** | 0 | 0 | 0 | 6 | 1 | 0 | 0 | 6 | 1 | 0 | 0 | 0 | 0 / 0 (n/a) |

Every item was a writer's "beyond the issue" report with no
recommendation, so no ruling could match one. Every merge review passed
with no findings.

## 1. How the plan evolved

The plan held. Its task list, order and proofs ran as written; the
changes were two added tasks after one proof failed, and one release
coordination choice. The plan's Evolution log records them; it was
written at this retrospective, not as they happened (§2).

- **The vergil-actions release hold stayed in place of a release group.**
  The plan recorded no group for Tasks 5, 6 and 7, and asked the human to
  hold vergil-actions releases from the first merge of Task 5 or 6 until
  Task 7 merged, so no release carried part of the switch. The three
  tasks met every group rule and would have shipped as one batch PR with
  no hold. Tasks 5 and 6 were already in flight as separate runs when
  this was noticed, so the hold stayed for this epic, and the planning
  gap went to vergil-project/vergil-claude-plugin#1612. The hold worked:
  Task 7 merged at 21:21 and v2.1.103 carried all three at 21:29.
- **Task 11's proof release failed, and was fixed forward.** The
  packages 1.1.4 release failed in `package-sign`: `rpmsign --addsign`
  could not exec `gpg`, because Ubuntu's rpm macros set `%__gpg` to
  `/usr/bin/gpg2`, which the base image does not ship. The bare runner
  had it, so the old job never showed this, and the base image's
  invariant only ran `rpmsign --version`, which never execs gpg. The plan
  said to cut a revert release; the human chose to fix forward instead,
  and two tasks joined the epic: vergil-project/vergil-actions#1498
  (`package-sign` defines `__gpg` as the `gpg` on `PATH`) and
  vergil-project/vergil-containers#1078 (the invariant signs and verifies
  a throwaway rpm). vergil-actions v2.1.104 carried the fix, the human
  resumed packages 1.1.4, and Task 11 then passed. The freeze held
  throughout and lifted when Task 11 closed.

## 2. Lessons learned

- **A smoke check has to do the job, not just start the tool.** Seven
  `--version` calls proved the tools ran, and still missed that
  `rpmsign` could not sign. The check that would have caught it is a real
  sign and verify, which #1078 now does. Same next time: an image
  invariant for a tool a release depends on exercises the operation the
  release uses.
- **Moving a job off the bare runner moves its implicit environment.**
  The runner image carried `gpg2`; the base image did not, and nothing in
  the job named it. A move like this needs a check of what the old
  environment supplied without being asked, not only of what the job
  installs.
- **The proof ordering paid for itself.** Proving `package-sign` with a
  packages release first, before any product release, kept the failure to
  the packages repo's own lock. The plan's alignment round found that
  fixture runs could never reach `package-sign` (A1.1); without that, the
  first real run would have been a product release.
- **Same-repo code tasks that must release together are a release group,
  not a release hold.** See vergil-project/vergil-claude-plugin#1612.
- **The Evolution log was not kept during execution.** The driver
  recorded each change and ruling on the epic issue, but never appended
  it to the plan. The entries were written at this retrospective from
  those comments. Different next time: append the entry when the change
  is ruled.
- **Planning depth was proportionate.** Five review rounds raised 27
  findings and accepted 25; the two rejected were refactor steps with no
  defect behind them. The epic ran from approved plan to last merge in
  under six hours.

## 3. Compromises & tradeoffs

- **The moving `prod-base:latest` tag, not a digest pin.** Both
  secret-holding jobs follow the moving tag, as the spec's §7 chose. The
  trust check of Task 4 compared every writer of `dev-base` and
  `prod-base` with the writers of the release images and found none
  wider, but it was proven at the workflow level only: the per-package
  repository access setting in GHCR could not be read, since the API is
  denied to the agent identity. The design-review advisories of this epic
  (GHSA-7hc3-4j5h-72qv, GHSA-wqw4-j7qw-8jv2, GHSA-x74x-627q-hc4m,
  GHSA-3354-36j7-r3m4, tracked on vergil-project/vergil-containers#1073,
  and GHSA-277j-xfrw-frc9, tracked on vergil-project/vergil-actions#1488)
  concern this area. All five are now closed: the first four at the
  human's ruling in this retrospective.
- **Fix forward over the planned revert.** The plan's failure path was a
  revert release. The human chose a forward fix, which kept the freeze
  and the packages release lock held about an hour longer than a revert
  would have, in exchange for not shipping and then re-shipping the
  bare-runner jobs.
- **No test for the `__gpg` define.** No cd-release test asserts on the
  rpmsign invocation, so #1498 added none (ruled accept). The real
  sign-and-verify in the image invariant (#1078) and the packages and
  vergil-tooling releases are its coverage.
- **The release hold over a release group**, as §1 says.

## 4. New problems & opportunities

**The unaddressed-findings sweep.** 15 tasks swept (every child but this
retrospective), with each task's merged PR, the epic issue and the
planning issue, all read through the trust layer. No comment or review
was skipped as untrusted. Every `Awaiting a ruling` item on a task has a
ruling that ends it; the planning issue's findings were all accepted into
the spec or plan, or rejected with a reason (A1.6, A1.9).

| Problem | Outcome |
| --- | --- |
| Tasks 5–7 should have been a release group (F1) | Filed: vergil-project/vergil-claude-plugin#1612 |
| `package-sign` failed on the `gpg2` macro (F2) | Filed and fixed: vergil-project/vergil-actions#1498 |
| The image invariant could not catch a tool that runs but cannot sign (F3) | Filed and fixed: vergil-project/vergil-containers#1078 |
| vergil-containers#1078 is merged but no vergil-containers release carries it yet (the latest is v2.1.52) | Logged, not yet acted on: it ships with the next vergil-containers release, a human action |
| `epic-implement`'s run watchdog builds the transcript path from `$HOME`, which differs from where Claude Code writes transcripts on this host, so the watch failed until given the path | Filed: vergil-project/vergil-claude-plugin#1625 |
| The plan's Evolution log was not kept during execution | Fixed in this PR (entries added); lesson in §2 |
| Security: 4 | Human ruling: security: 4 findings: closed 4 (GHSA-7hc3-4j5h-72qv, GHSA-wqw4-j7qw-8jv2, GHSA-x74x-627q-hc4m, GHSA-3354-36j7-r3m4) |

## 5. What's next

- vergil-project/vergil-claude-plugin#1612: release groups in place of
  release holds in `epic-create`'s plan stage.
- The next vergil-containers release carries #1078's sign-and-verify
  invariant into the published images.
- vergil-project/vergil-claude-plugin#1625: the run watchdog finds
  transcripts without assuming `$HOME`.
- No follow-on epic or brainstorm.

## Appendix A — Operational notes

The order things shipped, all on Mon 30 Nov 2026 unless noted (UTC):

1. 19:05 vergil-containers#1074 merged; 19:49 vergil-containers v2.1.52
   released; Tasks 3 and 4 confirmed both `dev-base` and `prod-base` ran
   `release tools run` in a real (not cached) build step.
2. 20:46 and 20:47 vergil-actions#1491 and #1492 merged, under the
   release hold; 21:21 #1494 (the apt guard) merged; 21:29 vergil-actions
   v2.1.103 released, moving `v2.1`. The freeze started.
3. 21:42 Task 9 passed: a dispatched publish-index ran `build-index` in
   the container. 21:46 packages#83 merged.
4. The packages 1.1.4 proof release failed in `package-sign` (CD run
   46527312862, attempt 1). Fix forward: 22:44 vergil-actions#1500
   merged; 23:00 vergil-actions v2.1.104; the human resumed packages
   1.1.4 (23:12); attempt 2 succeeded. 23:20 Task 11 passed and the
   freeze lifted. 23:36 vergil-containers#1079 merged.
5. Tue 1 Dec 00:05 vergil-tooling v2.1.364 released; 00:22 Task 12
   passed: `package-sign` (CD run 46541757838) and `build-index`
   (publish-index run 46542304571) both ran in `prod-base:latest` and
   succeeded.

Gotcha: the containerised `package-sign` depends on `--define "__gpg
$(command -v gpg)"`. Anything that reintroduces a bare `rpmsign
--addsign` in the base image fails the same way.
