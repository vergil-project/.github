# python-build-check — retrospective

- **Epic:** vergil-project/.github#1914
- **Spec:** [`spec.md`](spec.md)
- **Plan:** [`plan.md`](plan.md), with its `## Evolution during execution` log
- **Planning issue:** vergil-project/.github#1211

## Span

| Window | Start | End | Elapsed |
| --- | --- | --- | --- |
| Whole epic | Sun 29 Nov 2026, 18:56 UTC | Tue 1 Dec 2026, 20:39 UTC | 2 d 1 h 42 min |
| Planning | Mon 16 Nov 2026, 19:05 UTC | Sun 29 Nov 2026, 20:24 UTC | 13 d 1 h 18 min |
| Implementation | Sun 29 Nov 2026, 20:24 UTC | Tue 1 Dec 2026, 20:21 UTC | 1 d 23 h 57 min |

The planning window runs from the day the planning issue was filed in the
queue. The design work itself (epic-create, brainstorm to docs PR) ran on
29 Nov from 18:56 to 20:24 UTC. The implementation window runs from the
merge of the spec and plan PR (Task 1, vergil-project/.github#1922) to the
last task PR merged (vergil-project/vergil-actions#1510). The code tasks
themselves all ran on 1 Dec, from 16:06 UTC (PR #1504 merged) to 20:21 UTC.
The whole-epic window ends when Task 5, the vergil-tooling release gate,
closed.

## 0. At a glance

The epic set out to turn on the language-neutral BUILD check for Python, so
`vrg-validate` and CI run `uv build` on every PR and a broken release build
(packaging metadata, the build backend, the files in the sdist and wheel)
fails on the PR, not first in the release job. It shipped as planned:
vergil-actions gained the `python/build` entry in the CI evidence report
contract and was released first, then vergil-tooling turned BUILD on for
Python. CI's new `quality / build / 3.15` job ran `uv build` on the
vergil-tooling PR itself and passed. Every Python repo picks the check up
from vergil-tooling v2.1.366.

### Pull requests

| PR | Task | What it did |
| --- | --- | --- |
| vergil-project/.github#1922 | 1 (#1915) | Added the spec and plan. |
| vergil-project/vergil-actions#1504 | 2 (#1478) | Added the `python/build` entry (`quality-build.log`, tool `uv`) to the evidence report contract, its tests and site docs. |
| vergil-project/vergil-tooling#5625 | 4 (#5554) | Turned BUILD on for Python: `validate_build=True`, the BUILD transcript and evidence entries, tests and site docs. |
| vergil-project/vergil-actions#1510 | added (#1509) | Realigned one row of the `reports.sh` header table that PR #1504 left one space short. |

### Counts

- Repos touched: 3 with PRs (.github, vergil-actions, vergil-tooling).
- Tasks: 8 children (5 plan tasks, 2 bookends, 1 added by the
  documentation sweep); 4 PRs; 2 deployment tasks with no PR, their results
  recorded as comments (Tasks 3 and 5); the documentation review closed
  with no change.
- Releases cut for the epic: vergil-actions v2.1.105; vergil-tooling
  v2.1.366.

### Triage

From `vrg-non-review-item tally --issue <task> --json`.

| Task | A | B | C | Untiered | Legacy | Out of scope | Defect | accept | fix | decline | dismiss | file | Matched / total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| .github#1915 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-actions#1478 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-actions#1479 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-tooling#5554 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-tooling#5555 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-tooling#5556 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-actions#1509 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| **Total** | 5 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 (n/a) |

## 1. How the plan evolved

Very little. The task list, its order and the two release gates ran
exactly as planned, and no task's scope changed. Three things differ from
the plan as written:

- **One task added by the documentation sweep.** Task 2's merge review
  noted, below its bar, that the `rust test` row of the `reports.sh`
  header table lost one space of padding. The note was recorded on the
  documentation-review bookend, and the sweep, which edits only its own
  repo, spawned vergil-project/vergil-actions#1509 for it. It merged an hour
  later. The sweep otherwise found every BUILD-language list already naming
  Python, because Tasks 2 and 4 had named their docs pages exactly.
- **Task 4's submit hit a release lock.** The run finished, validated and
  passed merge review, but `vrg-submit-pr` exited 7: an unrelated
  vergil-tooling release (2.1.365) held the repository's lock. The human
  chose to wait; a second run resumed at submit with `--wait-for-release`
  and merged the PR. The branch was frozen throughout, so nothing was redone.
- **Task 4 found one more pin than the plan named.** Besides the tests the
  plan listed, `test_build_on_for_typescript` also looped over Python with
  BUILD off, and two test fakes had to accept the new `transcript=` keyword.
  The run settled both as Tier A; neither changed the plan's shape.

The Evolution log in `plan.md` was not kept during execution; its entries
are added in this PR.

## 2. Lessons learned

- **Precise plans make small epics cheap.** Task 2 and Task 4 each
  named their files, test cases and docs lines, refined over three review
  rounds (one spec, one plan, one alignment). Both code tasks merged on the
  first submit with no defects found in merge review, and the
  documentation sweep had nothing to fix in either repo's prose. The review
  rounds' line-reference checks earned their cost here.
- **The pushback rounds caught a real overclaim.** Plan pushback P1.1
  found that the plan said vergil-tooling's next PR would run the released
  check end to end, when vergil-tooling's CI installs itself from the PR's
  checkout. The human kept the epic small and fixed the wording, so the
  record says plainly that nothing exercises the released check in a
  consumer repo before the fleet does (§3).
- **Releases and task submits share one lock.** A release the human ran
  for other work blocked Task 4's submit. The fail-fast default made that a
  clean stop and an easy decision, but it cost a gate round-trip. When the
  human is known to be releasing the same repo, a dispatch that waits for
  the release from the start would avoid it.
- **The release-gate gate asked for an attestation it did not need.** At
  the first reset point the driver checked for a vergil-actions release
  record before the release had run, and so handed over the attestation
  command too. The release then left its own `Released:` record, which
  Task 3's check found; the attestation the human posted was redundant but
  harmless. Re-checking the record after the release, before asking for an
  attestation, would have saved that step.

Next time: the same shape. A two-repo, one-release-between change with
precise plan steps is a good fit for this framework at its smallest.

## 3. Compromises & tradeoffs

- **No fixture run, and no check of the released check in a consumer
  repo.** The fixture-run rule would have seeded a run on
  `vergil-fixture-python-lib`; the spec dropped it (§6.3) to keep the
  epic small. Validation is the unit tests, the two releases and Task 4's
  own CI, which runs the check from the PR's checkout, not from a release.
  So the first real exercise of the released check (v2.1.366) in a
  consumer is the next PR in any Python repo, and a fault found there is
  fixed forward. This was the human's decision at plan review (P1.1), and
  it stands.
- **Every Python repo's validate now runs `uv build`.** This adds a build to
  every local validate and a `build` job to every Python repo's CI, with no
  opt-out beyond the language-wide flag. The spec accepted the cost as the
  price of catching packaging faults on the PR; it was not measured
  across the fleet.
- **Out of scope as planned:** wheel-content checks, `twine check`,
  `uv build --no-sources`, any change to the release job's build or publish,
  and cleaning `dist/` locally.

## 4. New problems & opportunities

Unaddressed-findings sweep: 7 tasks swept (every child but this one), with
the epic issue, the planning issue's round comments and the four merged
PRs' conversations. Every planning finding was accepted or rejected with
its reason (A1.4 rejected: a generic refactor step adds churn to a small
epic). No task has an open `Awaiting a ruling` item, no merged PR carries a
review comment, and nothing was noted and left unfiled. None found.

| Problem | Outcome |
| --- | --- |
| The `rust test` header-table row in vergil-actions `reports.sh` lost a space in PR #1504 | Filed and fixed: vergil-project/vergil-actions#1509 (PR #1510) |
| The released check (vergil-tooling v2.1.366) has not yet run in a consumer Python repo | Logged, not yet acted on: by design (§3); it first runs on the next Python repo PR |
| vergil-actions#1510 is merged but no vergil-actions release carries it yet (the latest is v2.1.105) | Logged, not yet acted on: a comment-only change; it ships with the next vergil-actions release, a human action |
| The plan's Evolution log was not kept during execution | Fixed in this PR (entries added) |

## 5. What's next

No follow-on epic. The BUILD check is now on for Python, Rust and
TypeScript; Go and C++ remain off, and this epic files nothing for them. Watch
the first Python repo PR after v2.1.366 for the `quality / build` job.
