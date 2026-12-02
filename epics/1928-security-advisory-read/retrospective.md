# security-advisory-read — retrospective

- **Epic:** vergil-project/.github#1928
- **Spec:** [`spec.md`](spec.md)
- **Plan:** [`plan.md`](plan.md), with its `## Evolution during execution` log
- **Planning issue:** vergil-project/.github#1466

## Span

| Window | Start | End | Elapsed |
| --- | --- | --- | --- |
| Whole epic | Sun 29 Nov 2026, 21:01 UTC | Wed 2 Dec 2026, 15:18 UTC | 2 d 18 h 16 min |
| Planning | Sat 21 Nov 2026, 13:04 UTC | Sun 29 Nov 2026, 22:48 UTC | 8 d 9 h 43 min |
| Implementation | Sun 29 Nov 2026, 22:48 UTC | Wed 2 Dec 2026, 15:18 UTC | 2 d 16 h 29 min |

The planning window runs from the day the planning issue was filed in the
queue. The design work itself (epic-create, brainstorm to docs PR) ran on
29 Nov from 21:01 to 22:48 UTC. The implementation window runs from the
merge of the spec and plan PR (Task 1, vergil-project/.github#1931) to the
last task PR merged (vergil-project/vergil-tooling#5643). The code and
skill tasks themselves all ran on 2 Dec, from 13:08 UTC (PR #5634 merged)
to 15:18 UTC. The whole-epic window ends when the documentation review,
vergil-project/vergil-tooling#5566, closed.

## 0. At a glance

The epic set out to stop agents concluding that they cannot read the
private advisories behind a `security` item, when
`vrg-security-record show` reads them for the user identity. Three things
fed that wrong conclusion: no skill named `show`, the planning hold's
`held:` note told the agent to re-run with a different token, and no fleet
steering said otherwise. It shipped as planned: vergil-tooling's `held:`
note now says the advisory listing does not return the named advisory and
sends the agent to check the GHSA ID and hand it to the human; the managed
CLAUDE.md template gained a line naming `show` and forbidding the
"unreadable" conclusion without running it; and `epic-review`,
`epic-create` and `issue-implement` read a `security` item's advisories
with `show` before they recommend, design or fix anything, under one
failure rule. `issue-implement`'s driver now makes a `security`-labelled
task's fix itself, never passing advisory details to the writer. Both
releases are out and the plugin is loaded in every running session.

### Pull requests

| PR | Task | What it did |
| --- | --- | --- |
| vergil-project/.github#1931 | 1 (#1929) | Added the spec and plan. |
| vergil-project/vergil-tooling#5634 | 2 (#5563) | Replaced the token advice in the `held:` note (and the docs PR's `planning_close` skip reason, which shares it) with the listing-does-not-return-it advice, singular and plural; tests and site docs. |
| vergil-project/vergil-tooling#5637 | 3 (#5564) | Added the `vrg-security-record show` line to the CLAUDE.md template and vergil-tooling's own copy, and removed the 60-line template cap test that blocked it. |
| vergil-project/vergil-claude-plugin#1637 | 4 (#1604) | Named `show` in `epic-review`, `epic-create` and `issue-implement` under a failure rule, quoted the new `held:` note, and extended the driver's security-fix exception to a `security`-labelled task's fix. |
| vergil-project/vergil-claude-plugin#1642 | added (#1641) | Stated the extended exception in `pr-repair`, `merge-review` and the skills catalogue, and noted in the catalogue that three skills read advisories with `show`. |
| vergil-project/vergil-tooling#5643 | doc-review (#5566) | Listed the new line in the two site docs that describe the CLAUDE.md template region. |

### Counts

- Repos touched: 3 with PRs (.github, vergil-tooling, vergil-claude-plugin).
- Tasks: 8 children (5 plan tasks, 2 bookends, 1 added by the
  documentation sweep); 6 PRs; 1 deployment task with no PR, its result
  recorded as a comment (Task 5, vergil-project/vergil-tooling#5565).
- Releases cut for the epic: vergil-claude-plugin v2.1.111; vergil-tooling
  v2.1.367. Two later PRs are merged but not yet released (§4).

### Triage

From `vrg-non-review-item tally --issue <task> --json`.

| Task | A | B | C | Untiered | Legacy | Out of scope | Defect | accept | fix | decline | dismiss | file | Matched / total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| .github#1929 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-tooling#5563 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-tooling#5564 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 / 1 |
| vergil-claude-plugin#1604 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-claude-plugin#1641 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-tooling#5565 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| vergil-tooling#5566 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| **Total** | 7 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 / 1 (100%) |

## 1. How the plan evolved

The task list, its order and the two releases ran as planned. Two things
changed during execution, and one task was added:

- **Task 3 hit a hard cap on the template's size.** The managed CLAUDE.md
  template was already exactly 60 lines, and
  `test_template_within_line_budget` failed anything longer, so the new
  line could not land as planned. The plan had checked the 200-line limit
  on each repo's CLAUDE.md but not this one. The writer stopped; the
  driver recommended raising the cap to 64. The human widened the scope
  instead: the 60 was a design target from epic #558, never an outside
  limit, so the test was deleted outright and template size left to
  review. The 200-line audit is unchanged.
- **The same stop surfaced a bigger question.** Investigating the cap, the
  session found that no CLAUDE.md outside `.github` loads in a session
  started there, so the repo-specific steering in the other repos never
  reaches agents. The human ruled it filed as a planning item,
  vergil-project/.github#1984, which now has its own epic (§5). For this
  epic it means the copy of the new line that matters for the fleet's
  workflow is `.github`'s own, which the nightly sync delivered in
  vergil-project/.github#1991 shortly after the deployment closed.
- **One task added by the documentation sweep.** Task 4 extended
  `issue-implement`'s security-fix exception, and both its driver and its
  merge reviewer noticed three passages outside its three-file scope that
  still stated the old scope (`pr-repair`, `merge-review`, the skills
  catalogue). They were recorded on the documentation-review bookend, and
  the sweep, which edits only its own repo, spawned
  vergil-project/vergil-claude-plugin#1641 for them; it also settled spec
  §8's open question by adding the catalogue line naming `show`.

The Evolution log in `plan.md` was not kept during execution; its entries
are added in this PR.

## 2. Lessons learned

- **The review rounds caught the trap in the obvious fix.** The natural fix
  was to point the `held:` note at `show`. Spec pushback S1.1 found that
  `show` looks the advisory up through the same listing and refuses one it
  does not return, so the note would have sent agents to a command that
  fails in exactly the case the note covers. Plan pushback P1.1 then found
  that `show` on an issue ref prints only the advisories tracking it and
  notes the rest as `not shown:`. Both became the single failure rule every
  new passage carries. Without them the epic would have swapped one
  misleading instruction for another.
- **Changing one rule means finding every place that states it.** The
  security-fix exception was stated in several passages of
  `issue-implement` and in three other files. Alignment round 2 (A2.2)
  found the ones inside `issue-implement`; the three outside it were found
  only during execution and needed an added task. A repo-wide search for the rule's phrasing, run at plan time
  and recorded in the plan, would have put them in Task 4's scope.
- **A hard-coded design target behaved like an outside limit.** The
  60-line template test had no source beyond an earlier epic's target, yet
  it stopped a one-line steering change and nearly drove an arbitrary
  bump to 64. The plan's reality checks verified the limits it knew about
  (the 200-line audit) and missed this one. A plan that adds to a managed
  file should look for every test that pins that file's size or shape.
- **Writer-side scope discipline worked.** Task 4's writer and reviewer
  both held to the three named files and noted the out-of-scope passages
  instead of editing them; the documentation sweep then picked them up
  through the normal channel. That is the intended flow, and it cost one
  short extra task.

Next time: the same shape for a steering fix, with a plan-time search for
every statement of any rule the epic changes.

## 3. Compromises & tradeoffs

- **No check that agents now behave differently.** By design (plan,
  delivery-table notes), there is no validation task: whether an agent runs
  `show` is steering, and checking it needs a live `security` item. The
  plan left it to this retrospective to record whether the guidance held.
  No `security` item has been reviewed, planned or implemented since the
  releases, so that is **unknown**; the first planning or intake review of
  a `security` item is the real test.
- **The CLAUDE.md line was left to the nightly sync.** The deployment
  checked the releases and the plugin load, not the fleet's CLAUDE.md
  copies; a repo not yet synced only falls back to today's behaviour. The
  human accepted this at plan pushback (P1.2). Given §1's finding that only
  `.github`'s copy loads in the fleet's sessions, the line's reach outside
  `.github` is limited until #1984 is resolved.
- **The plugin was released before the tooling.** vergil-claude-plugin
  v2.1.111 (13:41 UTC) quoted the new `held:` note 34 minutes before
  vergil-tooling v2.1.367 (14:15 UTC) began printing it. The plan accepted
  this: Task 4 needed Task 2 merged, not released, because the text is
  fixed at merge.
- **The template's size is no longer tested.** Removing the 60-line cap
  trades a mechanical check for review judgement; the 200-line audit on
  each repo's CLAUDE.md remains the only hard limit.
- **Out of scope as planned:** any change to how `show`, the advisory
  listing or the advisory hold behave, and a tool that surfaces an item's
  advisories on its own.

## 4. New problems & opportunities

Unaddressed-findings sweep: 7 tasks swept (every child but this one), with
the epic issue, the planning issue's round comments and the six merged
PRs' conversations; every record read was trusted, and nothing was
skipped. Every planning finding was accepted (5 spec pushback, 2 plan
pushback, 8 alignment). The only `Awaiting a ruling` items, Task 3's N0.1
and the epic's F1 and F2, all carry rulings, and F2's filed issue exists.
The open items found:

| Problem | Outcome |
| --- | --- |
| The 60-line CLAUDE.md template cap blocked a needed line (Task 3, N0.1; epic F1) | Fixed: the cap test was removed in vergil-project/vergil-tooling#5637 |
| CLAUDE.md steering outside `.github` never loads in sessions started there (epic F2) | Filed: vergil-project/.github#1984, now epic vergil-project/.github#1985 |
| Three passages outside Task 4's scope stated the security-fix exception's old scope | Filed and fixed: vergil-project/vergil-claude-plugin#1641 (PR #1642) |
| The delegate closed its security section with a second start marker (alignment round 2) | Found: vergil-project/vergil-claude-plugin#1037 (open) |
| vergil-claude-plugin#1642 (skill text in `pr-repair` and `merge-review`) is merged but in no release yet (latest is v2.1.111) | Logged, not yet acted on: it ships with the next plugin release, a human action |
| vergil-tooling#5643 (site docs) is merged but in no release yet (latest is v2.1.367) | Logged, not yet acted on: it ships with the next tooling release, a human action |
| Whether agents now read advisories with `show` is unobserved | Logged, not yet acted on: by design (§3); the first `security` item reviewed after the releases is the test |
| The plan's Evolution log was not kept during execution | Fixed in this PR (entries added) |

## 5. What's next

The follow-on is epic vergil-project/.github#1985, a home for fleet
steering that loads, planned from vergil-project/.github#1984 (spec and
plan task vergil-project/.github#1986). It decides where fleet-wide rules
such as this epic's CLAUDE.md line should live so that every session sees
them. Watch the next planning or intake review of a `security` item for
`vrg-security-record show` being run before any recommendation.
