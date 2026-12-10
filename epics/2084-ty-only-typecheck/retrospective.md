# ty-only-typecheck — retrospective

- **Epic:** vergil-project/.github#2084
- **Spec:** [`spec.md`](spec.md)
- **Plan:** [`plan.md`](plan.md), with its `## Evolution during execution`
  log (four entries, added by vergil-project/.github#2133)
- **Planning issue:** vergil-project/.github#2071

**Span:**

| Window | Start | End | Elapsed |
| --- | --- | --- | --- |
| Whole epic | Tue 8 Dec 2026, 15:42 UTC | Wed 9 Dec 2026, 21:07 UTC | 1 d 5 h 25 min |
| Planning | Mon 7 Dec 2026, 23:21 UTC | Tue 8 Dec 2026, 20:31 UTC | 21 h 10 min |
| Implementation | Tue 8 Dec 2026, 20:31 UTC | Wed 9 Dec 2026, 21:07 UTC | 1 d 0 h 35 min |

Elapsed times are computed from the queried timestamps to the second, and
the table shows start and end truncated to the minute, so a row can look a
minute longer than its elapsed time. Implementation, for example, ran from
20:31:54 to 21:07:32, which is 1 d 0 h 35 min 38 s.

The implementation window starts with the spec-and-plan PR. The strict
gate itself was on vergil-tooling's `develop` for 40 minutes before its
release: Task 5 merged at 17:10:53 UTC on Wed 9 Dec and v2.1.380 was
published at 17:51:33 UTC. The six sweeps then merged between 18:35 and
18:40 UTC, so no in-scope repo was paused for more than 49 minutes.

## 0. At a glance

**What we set out to do:** remove mypy from Vergil and make ty, at its
strictest, the fleet's only Python type checker. `vrg-validate` runs
`ty check` with warnings as errors, 15 raised rules and `# type: ignore`
no longer honoured, plus ruff's annotation-presence rules over `src/` and
`tests/`, with a minimum ty of 1.3.0. Every Python repo in vergil-project,
mnemosys-project and logical-minds-foundry had to pass it.
mq-rest-admin-python was best effort.

**What shipped:** all of it for the seven required repos. vergil-actions
stopped listing the mypy report (v2.1.109). vergil-tooling released the
strict gate, the rule snapshot and the rename map (v2.1.380), with the
rewritten Python type-hints standard in the same release. Each required
repo was prepared under the old gate first, then swept against the released
one, and none of them names mypy as a Vergil tool any more. The plugin and
containers standards docs now name ty. mq-rest-admin-python left the epic
partway through (§1) and its work is in mq-rest-admin-project/mq-rest-admin-python#540.

**Counts:** 35 tasks (32 closed by the work, 2 closed as moved, plus this
retrospective), 28 PRs merged (29 with this one), 11 repos touched in
three orgs, and 4 releases that carry the epic's work. The 28 PRs changed
414 files, +7,852 / −4,927 lines. Most of that is test annotations, and
nearly 3,000 added lines are mq-resiliency-lab-for-linux's alone.

| Task | PR | What it did |
| --- | --- | --- |
| 1 | vergil-project/.github#2126 | Added the spec and plan |
| 2 | vergil-project/vergil-tooling#5821 | Annotated ~405 test functions, fixed the strict ty diagnostics, removed the straightforward `# type: ignore` comments |
| 3 | vergil-project/vergil-actions#1543 | `python/typecheck` evidence stages `quality-ty.log` alone |
| 5 | vergil-project/vergil-tooling#5840 | The strict ty gate: ty alone, warnings as errors, raised rules, ANN rules, minimum version, rule snapshot and rename map; mypy removed |
| 6 | vergil-project/vergil-tooling#5842 | Rewrote `type-hints.md` for the new gate, closed out `ty-migration-plan.md`, dropped mypy from the other standards pages |
| 7 | vergil-project/vergil-fixture-python-app#117 | ty to 1.3.0, one narrowing fix in `keys.py` |
| 8 | vergil-project/vergil-fixture-python-lib#152 | Added the `ty>=1.3.0` floor |
| 9 | mnemosys-project/melete#298 | 58 annotations, ty to 1.3.0, the one `# type: ignore` removed, 3 of 7 strict diagnostics fixed |
| 10 | logical-minds-foundry/mq-gateway-replay-lab#363 | Annotations, ty to 1.3.0, strict diagnostics fixed but one |
| 11a | logical-minds-foundry/mq-resiliency-lab-for-linux#1780 | Annotated `conftest.py` and the tests up to `test_cli_bootstrap` |
| 11b | logical-minds-foundry/mq-resiliency-lab-for-linux#1781 | Annotated `test_cli_box` to `test_cli_status` |
| 11c | logical-minds-foundry/mq-resiliency-lab-for-linux#1783 | Annotated 26 modules after `test_cli_status` up to `test_m*` (864 ANN reports to 0) |
| 11d | logical-minds-foundry/mq-resiliency-lab-for-linux#1782 | Annotated `test_n*` onward |
| 11e | logical-minds-foundry/mq-resiliency-lab-for-linux#1785 | ty to 1.3.0, 129 strict diagnostics and 75 ANN reports to 0, all three `# type: ignore` removed |
| 12 | logical-minds-foundry/mq-resiliency-observability#109 | 199 annotations, ty to 1.3.0, strict diagnostics to 0 |
| added | logical-minds-foundry/mq-gateway-replay-lab#362 | filelock 4.2.4 → 4.3.3, so the audit stage passed again |
| added | logical-minds-foundry/mq-resiliency-lab-for-linux#1779 | Same |
| added | logical-minds-foundry/mq-resiliency-observability#108 | Same |
| 15 | vergil-project/vergil-fixture-python-app#119 | Removed mypy (already clean under the released gate) |
| 16 | vergil-project/vergil-fixture-python-lib#154 | Same |
| 17 | mnemosys-project/melete#299 | Fixed the last 4 `disjoint-cast` diagnostics, removed mypy |
| 18 | logical-minds-foundry/mq-gateway-replay-lab#365 | Converted the pymqi import's ignore to `ty: ignore[import-not-found]`, removed mypy |
| 19 | logical-minds-foundry/mq-resiliency-lab-for-linux#1786 | Removed mypy; the Python-pin floor test now guards ty's target version |
| 20 | logical-minds-foundry/mq-resiliency-observability#111 | Removed mypy (already clean under the released gate) |
| 22 | vergil-project/vergil-claude-plugin#1764 | Standards example names ty |
| 23 | vergil-project/vergil-containers#1129 | Both standards docs name ty |
| added | vergil-project/.github#2133 | Recorded the execution changes in the plan |
| doc-review | logical-minds-foundry/mq-gateway-replay-lab#367 | Corrected the coverage-exceptions audit for the new `ty: ignore` |

Tasks 4, 14 and quiet-period had no PR (deployment and validation tasks),
and neither did the doc-review task in vergil-tooling: it found nothing to
change there and spawned the one fix above. Tasks 13 and 21
(mq-rest-admin-python) closed as moved.

**Releases:**

| Release | Published | Carries |
| --- | --- | --- |
| vergil-actions v2.1.109 (Task 4) | Wed 9 Dec 2026, 02:23 UTC | vergil-project/vergil-actions#1543 |
| vergil-tooling v2.1.379 | Wed 9 Dec 2026, 14:51 UTC | vergil-project/vergil-tooling#5821 (a routine release) |
| vergil-claude-plugin v2.1.117 | Wed 9 Dec 2026, 15:35 UTC | vergil-project/vergil-claude-plugin#1764 |
| vergil-tooling v2.1.380 (Task 14) | Wed 9 Dec 2026, 17:51 UTC | vergil-project/vergil-tooling#5840 and #5842 |

vergil-project/vergil-containers#1129 (docs only) is not yet in a release.
The fixtures, melete and the three labs cut no release.

**Repos touched (11):** vergil-project/.github, vergil-tooling,
vergil-actions, vergil-claude-plugin, vergil-containers,
vergil-fixture-python-app, vergil-fixture-python-lib;
mnemosys-project/melete; logical-minds-foundry/mq-gateway-replay-lab,
mq-resiliency-lab-for-linux, mq-resiliency-observability.

### Triage

From `vrg-non-review-item tally --issue <task> --json` for each task.

| Task | Tier A | Tier B | Tier C | Untiered | Legacy | Out-of-scope | Defect | Accept | Fix | Decline | Dismiss | File | Matched |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| vergil-project/.github#2085 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-tooling#5808 | 6 | 2 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 3/3 |
| vergil-project/vergil-actions#1541 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1/1 |
| vergil-project/vergil-actions#1542 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-tooling#5809 | 2 | 0 | 5 | 0 | 0 | 0 | 0 | 3 | 0 | 1 | 0 | 1 | 5/5 |
| vergil-project/vergil-tooling#5810 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-fixture-python-app#115 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1/1 |
| vergil-project/vergil-fixture-python-lib#150 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| mnemosys-project/melete#296 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1/1 |
| logical-minds-foundry/mq-gateway-replay-lab#359 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 1 | 3/3 |
| logical-minds-foundry/mq-resiliency-lab-for-linux#1772 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1/1 |
| logical-minds-foundry/mq-resiliency-lab-for-linux#1773 | 1 | 0 | 2 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 1 | 2/2 |
| logical-minds-foundry/mq-resiliency-lab-for-linux#1774 | 0 | 0 | 4 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 2 | 1 | 4/4 |
| logical-minds-foundry/mq-resiliency-lab-for-linux#1775 | 0 | 0 | 5 | 0 | 0 | 0 | 1 | 2 | 0 | 0 | 2 | 1 | 5/5 |
| logical-minds-foundry/mq-resiliency-lab-for-linux#1776 | 3 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1/1 |
| logical-minds-foundry/mq-resiliency-observability#105 | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 2/2 |
| mq-rest-admin-project/mq-rest-admin-python#538 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| logical-minds-foundry/mq-gateway-replay-lab#361 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1/1 |
| logical-minds-foundry/mq-resiliency-lab-for-linux#1778 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| logical-minds-foundry/mq-resiliency-observability#107 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-tooling#5812 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-tooling#5813 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-fixture-python-app#116 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-fixture-python-lib#151 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| mnemosys-project/melete#297 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| logical-minds-foundry/mq-gateway-replay-lab#360 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| logical-minds-foundry/mq-resiliency-lab-for-linux#1777 | 3 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| logical-minds-foundry/mq-resiliency-observability#106 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| mq-rest-admin-project/mq-rest-admin-python#539 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-claude-plugin#1755 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-containers#1121 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/.github#2132 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| vergil-project/vergil-tooling#5814 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| logical-minds-foundry/mq-gateway-replay-lab#366 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| **Total** | **31** | **5** | **30** | **0** | **0** | **1** | **3** | **14** | **0** | **2** | **6** | **8** | **30/30 (100%)** |

The epic issue's own five items (N0.1–N0.5, ruled file, file, file, file,
decline) are not task items and are not in the table.

## 1. How the plan evolved

The plan's Evolution log has four entries. They show the same thing from
four angles: the plan was sound on the code and the release order, but
wrong about the environment it would run in.

**The epic shrank to three orgs.** The first dispatch could not start
Task 13: mq-rest-admin-python's `CLAUDE.md` had no managed-template
markers, so the task-dispatch hook refused the run. Bringing an org that
had been idle for months back into line was its own job, so on the
human's ruling the org left the epic (N0.1). Tasks 13 and 21 closed as
moved, and their combined work became mq-rest-admin-project/mq-rest-admin-python#540,
blocked by the gate release. Plan reset point 4 had foreseen this exit
for trouble during the work. Here it was taken before any work began.

**Dormant repos had drifted out of green.** All three logical-minds-foundry
repos failed `vrg-validate`'s audit stage on `develop`, on filelock 4.2.4,
before any epic change. Every preparation run there stopped on it. One
lock-only bump per repo was added (N0.2) and merged within minutes, then
the preparations re-ran. In mq-resiliency-lab-for-linux, the first runs of
Tasks 11a, 11b and 11d had already committed their work when they stopped,
so their writer-commits ledger lines were backfilled by hand (§4).

**The plan's own command did not run.** The plan gave the strict command
as bare `ty check …` through `vrg-container-run`, but ty is not on the
container's PATH. Task 7 found this, and every later task ran
`vrg-container-run -- uv run ty check …` with the same arguments. The
plan's text was left as written, and the Evolution log records the form
that actually works.

**The quiet period was replaced by two short windows.** This was the
largest change, and it is also the part the design reviews had worked on
most. The plan had a whole-fleet pause from the end of preparation until
the gate's release. In practice two things made that wrong. First,
vergil-tooling could not stop for long, because other epics were fixing
bugs there. Second, preparation had already absorbed nearly all the
work. The human replaced it with a vergil-tooling freeze from their
confirmation on Task 5 until the release, and a per-repo pause from the
release until that repo's sweep merged. Task 5 started before the freeze
and was rebased once the freeze began. The strict gate found nothing new
in what had landed in the meantime. The quiet-period task closed on the
human's scope change, which served as the attestation.

Smaller deviations, not in the log: Task 5 also edited the root
`.gitignore` and four docs pages that were not in its file list, both
accepted by ruling. Its PR body left out the Step 7/7a answers, and
Task 6 re-verified them on ty 1.3.0 and ruff 0.15.4/0.17.6.

## 2. Lessons learned

- **Prepare-then-sweep was the right reversal.** Spec round 1 chose
  release-then-sweep, and round 3 (S3.1) reversed it to prepare everything
  under the old gate first. Execution bore that out. Four of the six sweeps
  found zero diagnostics against the released gate. mq-gateway-replay-lab
  had one ignore to convert, and melete had four casts. Every repo's pause
  lasted under an hour. Next time: wherever a stricter gate's fixes also
  pass today's gate, land them first.
- **A heavily reviewed mechanism can still be the wrong one.** Eight of the
  55 design-review findings (S2.1, S3.1, P1.2, P1.3, P2.1, P3.4, A1.3,
  A2.1) shaped the quiet period, and execution replaced it within a day.
  Pushback and alignment check whether documents are consistent and
  complete. They could not see what a long vergil-tooling pause would cost
  other epics. Next time: ask the human about the operational cost of a
  fleet-wide pause during brainstorming, not after three rounds of
  refining it.
- **Check that in-scope repos are dispatchable and green at planning
  time.** The plan counted annotations per repo carefully but never ran
  the gate on each `develop`, and never checked whether each repo could
  take a dispatch. Both gaps cost a ruling and extra tasks on the first
  day: filelock in three repos, the template markers in mq-rest-admin-python.
  A `vrg-validate` run and a dispatch check per repo belong in planning's
  reality check.
- **Run the plan's commands before the plan ships.** The bare `ty check`
  command reached every preparation task untested. The planning review's
  discards confirmed flags against the docs, but nobody ran the command
  in the container.
- **Cheap mechanical writers have a recognisable failure mode.** The
  4,000-annotation split for mq-resiliency-lab-for-linux worked: four PRs,
  all merged within seven hours of filing. But three of the four left the same
  defect: a runtime `from pathlib import Path` next to an existing
  `TYPE_CHECKING` import. Lint did not catch it, and merge review caught
  it each time. A one-line brief note ("annotation-only imports go under
  the existing `TYPE_CHECKING` block") would probably have prevented all
  three.
- **Un-ignoring a generated file needs a cleanup step.** Dropping
  `quality-mypy.xml` from the managed `.gitignore` turned the stale copy in
  each main clone into an untracked file, which blocked vergil-tooling's
  next `vrg-finalize-pr` (N0.5). The human cleared every main clone by hand.
- **Reading the CI wiring at plan time paid off.** The plan's one departure
  from the spec was that vergil-actions must release before the tooling
  gate merges, because tooling's own CI runs its unreleased gate under the
  released actions. It came from reading `ci.yml`, and that release order
  held without a hitch.

## 3. Compromises & tradeoffs

- **Strict mypy is not fully replaced.** The plan's mapping lists the
  accepted gaps: `disallow_subclassing_any`, `no_implicit_reexport`,
  `strict_equality`, `extra_checks`, `var-annotated` and calls into untyped
  third-party code. Task 6 confirmed that no ty 1.3.0 rule reports
  unreachable code, so `warn_unreachable` is a gap too. `type-hints.md`
  documents all of them.
- **The gate can still be lowered from inside a repo.** Per-file ruff
  ignores, `noqa` comments and a repo's own ty rule settings still win
  (S1.3, S3.3, P3.3). This is accepted until the planned exception-management
  work (spec §5.5), which has no issue ref yet.
- **Explicit `Any` is still allowed.** ANN401 was left out (S1.4), and
  vergil-tooling's preparation saw ANN401 findings in both `src/` and
  `tests/`. Banning it is vergil-project/.github#2088.
- **Two repos are not on the gate.** mq-rest-admin-python moved out to
  mq-rest-admin-project/mq-rest-admin-python#540, and diogenes stays on
  v2.0 with diogenes-project/diogenes#252. Spec S1.1 noted that a repo on
  floating `v2.1` pins takes the stricter gate. mq-rest-admin-python is
  such a repo, so its `develop` will most likely fail the released gate
  until #540 runs. This is judgment, not checked.
- **Casts stand in for runtime checks in places.** Several ty fixes assert
  a type rather than check it. `box_build_arch` in mq-resiliency-lab-for-linux
  casts the catalog arch to `str` (N0.4, accepted). vergil-tooling's JSON
  reads check the container but not each item (N0.9, declined). melete's
  tests cast deliberately invalid data to `Any`. Each was ruled to keep the
  preparation behaviour-neutral.
- **The gate shipped with a known stale-evidence gap.** A refused ty
  (below the minimum, or an unparsed version) leaves the previous
  `quality-ty.log` in place. This was found in Task 5 and ruled to file,
  not fix: vergil-project/vergil-tooling#5835.
- **The rule snapshot is not packaged.** `data/ty/rules-1.3.0.txt` is
  outside `package-data`, because only tests read it (N0.5, accepted).
- **Merge-review exemptions: none.** One review, mq-resiliency-lab-for-linux#1774,
  ended `not-eligible (human-ruling)`: the human kept an out-of-scope
  `monkeypatch.setattr` change that the new annotations required.

## 4. New problems & opportunities

**Unaddressed-findings sweep.** 34 tasks swept (every child but this one),
along with their 28 merged PRs, the epic issue and planning issue
vergil-project/.github#2071. No untrusted item was skipped. Every
`Awaiting a ruling` item on a task or on the epic has a closing ruling,
and every `file` ruling's issue exists. Every planning finding was
accepted into the spec or plan or rejected with its reason (S3.3, P3.4).

Problems the epic surfaced, and where they went:

| Problem | Outcome |
| --- | --- |
| filelock 4.2.4 failed the audit stage in three labs | Filed and fixed: logical-minds-foundry/mq-gateway-replay-lab#361, logical-minds-foundry/mq-resiliency-lab-for-linux#1778, logical-minds-foundry/mq-resiliency-observability#107 |
| mq-rest-admin-python could not be dispatched (no template markers) | Filed: mq-rest-admin-project/mq-rest-admin-python#540 (open) |
| Writers used scratch directories other than their own run's | Filed: vergil-project/vergil-claude-plugin#1760 (open) |
| Intermittent coverage at `lima.py:481->478` | Filed: vergil-project/vergil-tooling#5820 (open) |
| A refused ty gate leaves a stale `quality-ty.log` | Filed: vergil-project/vergil-tooling#5835 (open) |
| Stale coverage-exceptions audit in mq-gateway-replay-lab | Filed and fixed by the doc review: logical-minds-foundry/mq-gateway-replay-lab#366 |
| Ban explicit `Any` (ANN401) | Found: vergil-project/.github#2088 (open) |
| diogenes needs the same move when revived | Found: diogenes-project/diogenes#252 (open) |
| Stale `quality-mypy.xml` blocks the first finalize after the `.gitignore` sync | Declined (N0.5): cleared once by hand in every main clone |
| trivy prints "No enabled scanners found" during validate | Dismissed (N0.3 on mq-gateway-replay-lab#361) |
| U1. Task 4's body had a doubled ref (`vergil-project/vergil-actions#vergil-project/vergil-actions#1541`): `file-tasks` put a full ref into a placeholder that already had the `owner/repo#` prefix | Filed on the human's ruling: vergil-project/.github#2146 |
| U2. Writer-commits ledger missing when a writer's run stops on an unrelated failure after committing; backfilled by hand three times (lab-for-linux #1780, #1781, #1782) | Filed on the human's ruling: vergil-project/.github#2147 |
| U3. Records the plan asks for in the PR body (counts, Task 5's Step 7/7a answers) are invisible to merge review, which said so on at least six tasks. Task 5's answers were lost and recovered only by Task 6 | Filed on the human's ruling: vergil-project/.github#2148 |
| U4. mq-resiliency-lab-for-linux's validate log shows markdownlint and ansible-lint deprecation warnings (deprecated callbacks, DSA) that do not fail the gate | Filed on the human's ruling: logical-minds-foundry/.github#445 |
| U5. Host uv reports vergil-tooling's worktree `.venv` as broken (Task 2, N0.6) | Dropped by the human: the `.venv` is built by the container's Python, and the gate never runs it on the host |
| U6. The managed `.gitignore` fence still lists `.mypy_cache/` and `quality-mypy.xml` on `develop` in five repos (both fixtures and the three labs; melete is already synced) | Dropped by the human: the nightly managed-files sync removes them by design (plan Tasks 15–21 Step 4), and the lines are harmless in the meantime |

## 5. What's next

- vergil-project/.github#2088: decide whether to ban explicit `Any`.
- The exception-management work (spec §5.5) that would let a human approve
  each suppression. No issue ref yet.
- mq-rest-admin-project/mq-rest-admin-python#540, after its `CLAUDE.md`
  template sync, and diogenes-project/diogenes#252 if diogenes is revived.
- Open follow-ups: vergil-project/vergil-tooling#5820,
  vergil-project/vergil-tooling#5835 and vergil-project/vergil-claude-plugin#1760.
- New intake from this retrospective's sweep: vergil-project/.github#2146,
  vergil-project/.github#2147, vergil-project/.github#2148 and
  logical-minds-foundry/.github#445.

## Appendix A — Operational notes

The order that worked, all on Wed 9 Dec 2026 (UTC) except the first
merges:

1. **Tue 8 Dec, 20:46–21:32:** most preparation PRs merged (fixtures,
   melete, gateway, observability, lab 11a/11b/11d), plus the three
   filelock bumps that had to come first. Lab 11c merged at 02:59 after its
   merge-review ruling. Tooling's preparation (#5821) merged at 03:00 and
   shipped in the routine v2.1.379 at 14:51.
2. **02:23:** vergil-actions v2.1.109, the evidence contract without the
   mypy report. Recorded on Task 4 at 10:38.
3. **10:44:** lab 11e (ty 1.3.0 and the strict fixes) merged, the last of
   the preparation.
4. **13:28:** the human's scope change replaced the quiet period, and the
   quiet-period task closed at 13:29.
5. **17:10:** the strict gate (#5840) merged after a rebase under the
   freeze. **17:36:** its docs (#5842) merged. **17:51:** vergil-tooling
   v2.1.380 released, carrying both.
6. **18:35–18:40:** all six sweeps merged.
7. **20:59:** the doc review closed and spawned one audit fix, merged at
   21:07.

Gotchas:

- `ty` is not on the container PATH: use `vrg-container-run -- uv run ty
  check …`.
- After the managed `.gitignore` drops a generated file, delete that file
  from every main clone, or `vrg-finalize-pr` refuses a dirty `develop`.
- `quality-mypy.xml` stays harmless between the actions release and the
  tooling release, because `reports.sh` stages only listed files.
