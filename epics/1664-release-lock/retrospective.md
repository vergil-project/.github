# release-lock — retrospective

- **Epic:** vergil-project/.github#1664
- **Spec:** [`spec.md`](spec.md)
- **Plan:** [`plan.md`](plan.md), with its `## Evolution during execution` log
- **Planning issue:** vergil-project/.github#1662

**Span** of the epic, in UTC:

| Window | Start | End | Elapsed |
| --- | --- | --- | --- |
| Whole epic | Wed 25 Nov 2026, 13:52 UTC | Sat 28 Nov 2026, 23:04 UTC | 3 d 9 h 12 min |
| Planning | Wed 25 Nov 2026, 13:49 UTC | Thu 26 Nov 2026, 00:12 UTC | 10 h 22 min |
| Implementation | Thu 26 Nov 2026, 00:12 UTC | Sat 28 Nov 2026, 23:04 UTC | 2 d 22 h 51 min |

## 0. At a glance

We set out to give a release a quiet `develop` without slowing the agents:
a per-repo release lock, enforced by the tooling, under which agents keep
working and only merges into `develop` are held. What shipped is that and
the ground it needed. Phase 0 stopped cleanup from removing a running
release's worktree (the incident in vergil-project/vergil-tooling#5187).
Phase 1 moved every tool that gets a PR into `develop` onto one PR path
that always arms auto-merge, and closed every other way to push to or merge
an open PR. Phase 2 built the lock on that path: lock refs taken by
create-only push, an arming handshake, disarm and re-arm sweeps, a
heartbeat, stale reclaim and a human-only break, and `vrg-release` stages
that lock, quiesce, cut, unlock and re-arm. It was validated live across
three vergil-tooling releases and six fixture runs, then burned in: once
deployed and in daily use, it surfaced follow-ups F1 to F19, each fixed
under the epic before the documentation sweep.

**Work delivered**, by measure and by PR:

| Measure | Count |
| --- | --- |
| Tasks (excluding this retrospective) | 81: 59 with a merged PR, 22 operational |
| Merged PRs by repo | vergil-tooling 40, vergil-claude-plugin 7, `.github` 3, fixtures 9 |
| Repos touched | 9: vergil-tooling, vergil-claude-plugin, `.github`, and the six fixtures |
| vergil-tooling releases carrying the epic | 8: v2.1.351 to v2.1.358 |
| vergil-claude-plugin releases carrying the epic | 5: v2.1.98, v2.1.99, v2.1.100, v2.1.101, v2.1.104 |
| Fixture runs | 6 (python, rust, TypeScript; library and application), all green |

| PR | What it did |
| --- | --- |
| .github#1813 | Published the spec and plan |
| tooling#5284 | Cleanup keeps release worktrees while a release tracking issue is open |
| tooling#5283 | Relaxed the provenance check for the one PR path |
| tooling#5288 | Added the one PR path; `vrg-submit-pr` arms through it |
| tooling#5291 | `vrg-submit-pr --push` judges a head before pushing it to an open PR |
| tooling#5292 | Mechanized sync PRs arm through the path; waiting no longer merges |
| tooling#5290 | Dependency-update PRs arm through the path |
| tooling#5294 | The back-merge arms through the path; direct merge kept for `main` only |
| tooling#5293 | Every tooling push to an open develop PR's branch goes through the path |
| tooling#5296 | `vrg-gh` refuses an agent's server-side branch update on a develop PR |
| plugin#1418 | pr-watch pushes its fixes with `vrg-submit-pr --push` |
| tooling#5303 | `vrg-git` refuses a plain push to an open develop PR and every push to the lock refs |
| tooling#5313 | `vrg-finalize-pr` reduced to watching; it never turns auto-merge off |
| plugin#1428 | `issue-implement`'s rebase section says a plain push covers only a branch with no PR (F1) |
| fixture-python-lib#106 | Deliberate one-dependency rollback for the phase 1 validation (F2) |
| .github#1836 | Recorded phase 1's execution changes in the plan |
| tooling#5317 | Lock, history and arming refs |
| tooling#5318 | Staleness, `vrg-release-lock status`, the lock in `vrg-repo-status` |
| tooling#5319 | The lock owner: serialised writes and the background heartbeat |
| tooling#5321 | Cleanup safety also keys on the lock |
| tooling#5320 | The backstop checks in the daily agent audit |
| tooling#5323 | The backstop reads the lock again before judging a breach (F5) |
| tooling#5325 | The arming gate and the holder's pass in the one PR path |
| tooling#5326 | The disarm and re-arm sweeps |
| tooling#5327 | A stale arming ref is taken over on the arm path outside a release (R1 of #5265) |
| tooling#5328 | Stale-lock reclaim and the human-only `vrg-release-lock break` |
| tooling#5329 | `vrg-release` takes the lock and quiesces `develop` before the cut |
| tooling#5330 | The merge watch under the lock (`held by release`, exit 6) |
| tooling#5331 | `vrg-release` unlocks and re-arms, with stray-merge checks and the abandon step |
| tooling#5351 | `--resume` and `--supersede` under the lock |
| tooling#5365 | Two release-lock messages state only what the tool knows (F6) |
| plugin#1457 | The skills re-run the watch on `held by release` |
| fixtures (six PRs) | The fixture change runs: python-lib#113, python-app#93, rust-app#108, rust-lib#114, ts-app#110, ts-lib#114 |
| plugin#1465 | The fixture-run recipe picks a dependency that can actually roll back (F10) |
| tooling#5389 | Submit's record read accepts the human's scope-change comment (F9) |
| plugin#1474 | The fixture-run recipe counts a hand-run config-sync PR (F13) |
| tooling#5402 | A hand-run sync PR's body names who opened it (F13) |
| tooling#5393 | Docs and messages: the one PR path chooses the merge method (Task 32 carrier) |
| tooling#5404 | Isolated the release tail's run log and added a `.vergil/` guard (F11) |
| tooling#5405 | The tracking issue records when the release took the lock (F12) |
| tooling#5411 | Replaced the `.vergil/` snapshot guard with a write-site guard (F15) |
| tooling#5413 | The path retries a merge or arm refused because the base branch moved (F14) |
| tooling#5417 | Docs: the path's `held` outcome (Task 32 carrier) |
| tooling#5435 | `vrg-submit-pr` fails fast (exit 7) while a release holds the lock; `--wait-for-release` (F17) |
| tooling#5420 | Docs: the hand-run sync opener and its exit 2 (Task 32 carrier) |
| plugin#1521 | The skills handle exit 7 and the wait flag (F17) |
| tooling#5453 | `vrg-commit` fails when its staged-changes check errors (N0.1 of plugin#1500) |
| tooling#5455 | `--push` reports the PR's real auto-merge state (F18) |
| tooling#5458 | `[markdownlint].paths`: a repo can add lint paths (N0.2 of plugin#1500) |
| tooling#5467 | The documentation-review sweep: the release lock end to end |
| fixture-rust-lib#120, fixture-ts-lib#120 | Fixture docs brought level with their code |
| .github#1872 | The spec and plan brought up to date with what shipped |
| plugin#1549 | The gate lints the skill files (F19) |

## 1. How the plan evolved

The plan held its shape: phase 0, then phase 1's one PR path with its
cut-over releases, then phase 2's lock, then a live release and the fixture
runs. Where it bent, it bent at three kinds of seam.

**Interfaces met reality.** Several tasks changed an interface the plan had
fixed: an optional `head=` argument on `arm`, the gate re-check renamed
`gates_at_head` and kept in the path rather than removed, a new lock read
error alongside the write error, the lock rule passed to the watch as an
argument to break an import cycle, and helper moves to break two more
cycles. None changed what the epic promised; each is logged in the plan
with its reason. Two parallel tasks (7 and 8) also collided in meaning
without colliding in text, one adding a call with an argument the other
removed; the second rebased and fixed it before merging.

**Validation asked for more than the plan could stage.** Task 16 needed a
live agent PR and the two mechanized paths in action, which a validation
task cannot carry and the repos did not offer on demand. The human ruled
carrier tasks (F1, F2) and two scope changes, one of which (F3) moved the
live `--push` item to Task 32. Task 32 then took three releases to observe
completely: in 2.1.355 the held PRs belonged to other sessions; in 2.1.356
both carriers lost the race to the lock (the release takes the lock about
13 seconds in, and a submit needs about 12 to arm), and the branch needed
no rebase, so no `--push` came; only in 2.1.357, with the carrier armed
first and the human starting the release on cue, did the in-flight disarm
and two live `--push` runs happen.

**Deployment found what the plan did not.** Once phase 2 was in daily use
across this and other epics' work, it surfaced F5 to F19: false alarms,
stale-ref recovery, messages that asserted state they had not read, a test
guard that broke `develop`'s post-merge validation, and, most significant,
the realisation that pushing to a PR while a release holds the lock wastes
a CI run and can fail `version-bump`. That last one (F17) reversed a design
point of the spec: "CI keeps running on their PRs throughout" became "a new
submit or push fails fast, or waits on request". The human ruled that these
burn-in fixes belong to the epic, before its documentation sweep, rather
than to new epics.

## 2. Lessons learned

- **Burn-in is a real phase.** The lock was correct as specified and still
  needed nineteen follow-ups once agents used it at volume. Running the
  documentation sweep after them meant the docs describe what actually
  ships. This is now proposed as a formal phase (vergil-project/.github#1868).
- **A live validation is choreography.** Timing a PR to be in flight when
  a lock is taken needs the carrier armed before the release starts, a
  human present at the terminal, and an explicit go. Plan it as a script,
  not as "submit while it runs".
- **Messages must read what they state.** Three separate defects (F6, F14,
  F18) were messages that said what a PR's or lock's state probably was.
  The rule now applied: read it, or say you could not.
- **Guards can break what they guard.** The `.vergil/` snapshot guard (F11)
  failed `develop`'s post-merge validation because another process writes
  there; validating only inside a worktree missed it. Prove a guard against
  the environment it runs in (F15 did, with a concurrent writer).
- **Gates read the same comments.** Submit's record read and the merge
  review's builder disagreed about the human's scope-change comments (F9).
  Readers of one record should share one rule.
- **Drivers need ownership, not inference.** Fixture runs queued behind an
  idle epic's runs because an open run was read as ownership (F7); the
  human granted ownership by hand. Epic vergil-project/.github#1818 is the
  mechanism.
- **Writer discipline slipped under load.** Three runs did work themselves
  instead of through the implementer, or lost the writer ledger, and task
  runners stalled waiting on a writer's notification that could not
  arrive. The work was sound (review and validation held), but the process
  record was not; this belongs in the model-tiering work.

**Same next time:** test-first with tests seen failing, one PR per task,
merge review on every change, release gates as their own tasks, the human
deciding every ruling, and fixes landing under the epic that caused them.
**Different next time:** script any live validation up front; run a long
epic's documentation sweep only after burn-in; give task runners a wait on
their writer that survives the end of a turn.

## 3. Compromises & tradeoffs

- **The live `--push` was moved, not dropped** (F3): Task 16 closed without
  it on the strength of the other three items, and Task 32 carried it until
  it was seen live.
- **Task 16's step 3 accepted equivalents** (scope change): a hand-dispatched
  sync run and a deliberate fixture downgrade, because no natural sync PR
  or pending update existed after the release.
- **Task 32 recorded SUCCESS with one reading left to the human:** #5420's
  first watch ended `failed: CI` on `version-bump`, not one of step 5's two
  outcomes; it recovered by rebase. The cause is the case F17 then removed.
- **#5427 handed off not-eligible (result-malformed)** on the human's ruling:
  its check step's reviewer twice read only the fix diff. The fix was small,
  tested and confirmed by both checks; the gap is in the review tooling (§4).
- **Fixture ownership was granted by hand** (F7) until epic #1818 adds the
  mechanism; the six other-epic fixture runs it overtook wait behind it.
- **Arming-side expiry waits** up to about five minutes once when a call hits
  a stale ref, the price of every caller healing a stale ref itself rather
  than adding an operator command.
- **A refusal matched by text:** the path retries GitHub's "Base branch was
  modified" by its message, because the API gives no code for it (F14).
- **Accepted warnings:** release-record checks print notes for the user
  agent's own comments, which they do not accept as records; harmless, and
  left as is.

## 4. New problems & opportunities

**Surfaced and acted on under the epic:** F1 to F19 (rulings on #1664, all
filed and closed, each in §0's table or the plan's evolution log).

**Captured for later:**

- vergil-project/.github#1864 (intake): run Actions-built ops jobs through
  Actions by default once `ops.yml` is split; hand runs become break-glass.
- vergil-project/.github#1868 (intake): a burn-in and patching phase in the
  development epic lifecycle, before the documentation sweep.
- vergil-project/.github#1818 (epic): fixture and repo ownership for a run.

**Unaddressed-findings sweep.** All 81 tasks other than this retrospective,
their 59 merged PRs, the epic issue and the planning issue were read through
the trust layer. Every `Awaiting a ruling` item has a closing ruling, and
every filed issue exists; every merge-review `fix` was made. Seven
candidates were noted but never ruled or filed; the human ruled each:

| # | Source | Problem | Outcome |
| --- | --- | --- | --- |
| U1 | vergil-project/vergil-tooling#5427 (M1) | The merge-review check step's reviewer read only the fix diff, twice, so the step could not confirm a whole-branch read | Filed: vergil-project/.github#1877 |
| U2 | vergil-project/vergil-tooling#5277 | An undocumented probe module in a fixture | Dropped: the fixtures are sample code, used only as Vergil's test fixtures |
| U3 | vergil-project/vergil-tooling#5268 | After a failed delete push and a failed re-read, `break` records `break-failed` and says the lock was not removed, though the delete may have landed | Filed: vergil-project/.github#1878 |
| U4 | vergil-project/vergil-tooling#5262 | `vrg-gh run view --log` failed repeatedly with a stream error after the run completed | Dropped: GitHub-side, with a working fallback |
| U5 | vergil-project/vergil-tooling#5246 | Two minor logging inconsistencies in cleanup, below the reviewer's bar | Dropped: minor, below the reviewer's bar |
| U6 | vergil-project/vergil-tooling#5276 | Run logs from an earlier release window were pruned before the validation read them | Found: vergil-project/.github#235 (managing accumulating side-effect data) |
| — | security-labelled tasks | 1 candidate | Recorded: 1 advisory (vergil-project/.github#1879, GHSA-28vv-xjf5-99ph) |

Also noted: the release-lock fixes vergil-project/vergil-tooling#5468,
vergil-project/vergil-tooling#5469 and vergil-project/vergil-tooling#5479
were filed and closed outside this epic during its burn-in; they are not
linked to it.

## 5. What's next

- Epic vergil-project/.github#1818 (fixture and repo ownership) replaces F7's
  hand grant.
- The two intakes above go through `epic-review intake`.
- The epics that have been trading bug reports with this one (release
  batching, model selection) carry on with the lock as it now stands.
