# superpowers-adoption — retrospective

- **Epic:** vergil-project/.github#2020
- **Spec:** [`spec.md`](spec.md)
- **Plan:** [`plan.md`](plan.md), with its `## Evolution during execution`
  log (added with this retrospective; see §1)
- **Planning issue:** vergil-project/.github#1550

## Span

| Window | Start | End | Elapsed |
| --- | --- | --- | --- |
| Whole epic | Thu 3 Dec 2026, 18:52 UTC | Fri 4 Dec 2026, 14:51 UTC | 19 h 58 min |
| Planning | Mon 23 Nov 2026, 18:43 UTC | Fri 4 Dec 2026, 12:21 UTC | 10 d 17 h 37 min |
| Implementation | Fri 4 Dec 2026, 12:21 UTC | Fri 4 Dec 2026, 14:51 UTC | 2 h 30 min |

The planning window runs from the day the idea was filed in the planning
queue. The design work itself (`epic-create`) ran from the epic opening on
3 Dec, 18:52 UTC, to the spec and plan PR merging on 4 Dec, 12:21 UTC, with
the alignment round on the morning of 4 Dec. The implementation window
starts at that docs PR (vergil-project/.github#2040) and ends at the last
task PR merged (vergil-project/vergil-tooling#5735, the documentation
review's sibling). From the first code PR merged (12:52 UTC) to that last
merge took 1 h 59 min.

## 0. At a glance

The planning issue asked for the same deep review of Superpowers that paad
had been given. The design found the fleet's workflow use of Superpowers
already settled and working, and put the value in `writing-skills`, the
guidance vergil's skills scored poorly against, and in a live bug: five
skill descriptions were cut short at an unquoted `#` and three did not
parse at all. The epic shipped as specified, bar the follow-on brainstorm
(Task 8), which the human moved to the planning queue:

- **The bug and its guard.** Every skill description is quoted, the four
  over 1024 characters were cut to fit with no trigger dropped, and the
  plugin's frontmatter check is rebuilt on `yq`. It fails on unparseable
  frontmatter, plain-scalar descriptions, duplicated keys and descriptions
  over 1024 characters, for skills and agents alike. Task 2 confirmed that
  Claude Code now lists all eight formerly broken descriptions in full.
- **One parser.** The agent tools and model checks read the parsed
  frontmatter, and the old line-based helper is gone.
- **The policy.** `docs/superpowers-policy.md` in vergil-claude-plugin
  records the install, what is used, replaced and unused, how vergil's
  precedence is enforced, `writing-skills` as a reference rather than a
  gate, and a deviations register. The docs repo's workflow page links to
  it.
- **Descriptions.** All 17 skill descriptions now say when to use the
  skill, keep every trigger and routing sentence, and drop the workflow
  summary. The longest is 870 characters.
- **Restructure.** Seven oversized skills moved the detail only some runs
  need into `skills/<skill>/references/`, verbatim, with every link checked
  by two new tools. Skills over 500 lines went from seven to four (Appendix
  B).

### Pull requests

| PR | Task | What it did |
| --- | --- | --- |
| vergil-project/.github#2040 | docs (#2021) | Added the spec and plan. |
| vergil-project/vergil-claude-plugin#1696 | 1 (plugin#1676) | Rebuilt the frontmatter check on `yq` (`scripts/lib/frontmatter.sh`), quoted every skill description and cut the four over 1024. |
| vergil-project/vergil-claude-plugin#1694 | 3 (plugin#1678) | Added the Superpowers usage policy and pointed the skills-architecture section at it. |
| vergil-project/docs#228 | 4 (docs#226) | Linked the policy from the workflow page. |
| vergil-project/vergil-claude-plugin#1701 | 5 (plugin#1679) | Moved the agent tools and model checks onto the parsed frontmatter and deleted `frontmatter_value`. |
| vergil-project/vergil-claude-plugin#1699 | 6a (plugin#1680) | Rewrote the nine epic and issue skill descriptions. |
| vergil-project/vergil-claude-plugin#1700 | 6b (plugin#1681) | Rewrote the other eight skill descriptions. |
| vergil-project/vergil-claude-plugin#1697 | 7a (plugin#1682) | Restructured `issue-implement` and added `tools/check_markdown_links.py` and `tools/check_skill_restructure.py`. |
| vergil-project/vergil-claude-plugin#1704 | 7b (plugin#1683) | Restructured `epic-create`. |
| vergil-project/vergil-claude-plugin#1710 | 7c (plugin#1684) | Restructured `merge-review`. |
| vergil-project/vergil-claude-plugin#1714 | 7d (plugin#1685) | Restructured `epic-implement`. |
| vergil-project/vergil-claude-plugin#1715 | 7e (plugin#1686) | Restructured `epic-review`, one reference file per mode. |
| vergil-project/vergil-claude-plugin#1719 | 7f (plugin#1687) | Restructured `fixture-run`. |
| vergil-project/vergil-claude-plugin#1720 | 7g (plugin#1688) | Restructured `pr-repair`; its re-measure filed no further task. |
| vergil-project/vergil-claude-plugin#1725 | doc-review (plugin#1689) | Described the `references/` layout and the two checks in the site docs, and fixed the plain-text and link leftovers the restructure tasks had reported. |
| vergil-project/vergil-tooling#5735 | doc-review sibling (tooling#5733) | Fixed a dead `epic-implement` anchor in `standards/github-issues.md`. |

### Counts

- Repos touched: 4 with PRs (.github, vergil-claude-plugin, docs,
  vergil-tooling).
- Tasks: 17 children besides this retrospective (the docs task, 14 plan
  tasks, the documentation review and its one sibling), against the
  planning estimate of about 8 tasks (size S, low confidence). Task 8
  (vergil-project/.github#2038) was filed under the epic and later moved
  to the planning queue (§1). There were 16 PRs; the validation task
  (Task 2, plugin#1677) had none and recorded its result as a comment.
- Releases carrying the epic's work, both vergil-claude-plugin, both cut by
  the human on 4 Dec: v2.1.114 (13:20 UTC; Tasks 1, 3, 5, 6a, 6b, 7a and
  7b) and v2.1.115 (14:20 UTC; Tasks 7c to 7g). The documentation review's
  plugin#1725 and vergil-tooling#5735 merged after them and are not yet
  released.
- Design review: 32 findings over 5 rounds (spec pushback 2, plan pushback
  2, alignment 1). 30 were accepted and 2 rejected, each with its reason.
  Security: 2 findings, both accepted and tracked by advisories:
  GHSA-3pwp-gfqm-fp9m (vergil-project/.github#2021) and
  GHSA-xmhg-h96h-4x99 (vergil-claude-plugin#1676 and #1679). Both
  advisories are closed.
- Merge reviews: 16 records over 16 tasks. All were eligible at the first
  review, with no findings raised.

### Triage

From `vrg-non-review-item tally` for each task. No task is from before the
triage release.

| Task | A | B | C | Untiered | Legacy | Out-of-scope | Defect | Accept | Fix | Decline | Dismiss | File | Matched |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| docs #2021 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 1 plugin#1676 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 2 plugin#1677 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 3 plugin#1678 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 4 docs#226 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 5 plugin#1679 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 6a plugin#1680 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 6b plugin#1681 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 7a plugin#1682 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 7b plugin#1683 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 7c plugin#1684 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 7d plugin#1685 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 7e plugin#1686 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 7f plugin#1687 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| 7g plugin#1688 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| doc-review plugin#1689 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0/0 |
| sibling tooling#5733 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0/1 |
| **Total** | **12** | **1** | **1** | **0** | **0** | **0** | **0** | **0** | **0** | **1** | **0** | **0** | **0/1 (0%)** |

The one ruling recommended `file` and was ruled `decline`. Two more
rulings, F1 (accept) and F2 (decline), were made on the epic issue, not on
a task, so the tally does not count them (§4).

## 1. How the plan evolved

The plan had no `## Evolution during execution` section while the epic
ran. The one change that needed an entry, moving Task 8 out, was recorded
on the epic issue with a note that its plan entry would go in with this
retrospective. This PR adds the section to `plan.md`, with that entry and
the other deviations below.

- **Everything ran in parallel, fast.** The tasks were filed at 12:08 UTC
  on 4 Dec; Tasks 1, 3 and 7a ran at once, 4, 5, 6a and 6b followed as
  their blockers merged, and 7b to 7g ran in their planned chain. The 15
  task PRs after the docs PR merged in under two hours. The plan's one reset point
  (release the plugin after Task 1) held: the human cut v2.1.114, and
  Task 2 validated against it.
- **The under-500 target was not reached for four skills.** The plan set
  under 500 lines as the target and kept "workflow skills may exceed 500
  lines once their detail is in reference files" as a deviation. Moving
  only the conditional detail left `issue-implement` at 1,088 lines,
  `epic-create` at 1,562, `merge-review` at 1,117 and `epic-implement` at
  607. The human ruled on `issue-implement` (F1, accept: no follow-up). 7g's
  re-measure filed nothing, because every skill still over 500 already had
  a restructure task.
- **7a put its check scripts in `tools/`.** The plan left the move check's
  form to 7a's builder. 7a wrote two Python checks, which could not live
  under `scripts/` because the gate runs ShellCheck over everything there.
  The writer was stuck twice on that, and the driver redispatched a third
  time instead of stopping as the writer-escalation rule requires. The
  human accepted the `tools/` location as merged and kept the rule strict
  for the remaining runs; none of them hit it again.
- **7d moved more than the named seams.** The plan suggested the resume and
  repair paths for `epic-implement`; 7d also moved the `adhoc` mode, which
  only adhoc runs need.
- **Task 8 left the epic.** The human chose not to run the follow-on
  brainstorm inside this epic. vergil-project/.github#2038 moved to the
  planning queue (vergil-project/.github#439), and its `Blocked-by` line
  was removed from the documentation review so the sweep could run.
- **The documentation review became the restructure's clean-up.** A
  restructure PR rewords nothing, so 7a, 7b, 7d and 7e posted what they
  could not touch (plain-text "above" mentions, a link that named one mode
  of four, missing site-doc text) as sweep items on the documentation
  review task. The review fixed them all in plugin#1725 and filed one
  sibling, vergil-tooling#5733, for an anchor that was dead before this
  epic.

## 2. Lessons learned

- **Build the check in the first of a repeated task.** 7a's two checks
  (prose unchanged, every link and anchor resolves) were reused by 7b to
  7g. All seven restructure PRs passed merge review at the first try with
  no findings, and none needed a human to diff moved prose by eye. A
  "verbatim move" rule is only cheap to review once a tool proves it.
- **Moving conditional detail does not shrink the core.** The largest
  skills stayed well over 500 lines because most of their text is the
  path every run takes. Under a rule that rewords nothing, this was the
  most the restructure could do. Getting the big workflow skills further
  down needs rewriting, which needs the skill-testing method the follow-on
  brainstorm is to design.
- **The design rounds front-loaded the risk.** 32 findings over 5 rounds
  reshaped the epic: the second frontmatter check in another repo was
  dropped for the plugin's own (S1.1), the routing sentences were kept
  (S1.2), link rewriting and stub headings were added (S1.3, S1.4), and
  `writing-skills` became a reference instead of a gate (S2.3). The 16
  merge reviews then found nothing.
- **Sizing undercounted tasks, not effort.** The estimate was about 8
  tasks; the epic had 14 plan tasks, plus the documentation review and
  its sibling. Splitting the
  restructure one skill per PR and the rewrite in two kept each PR small
  and reviewable, so the higher count cost little time.
- **A writer escalation rule needs the driver to honour it.** 7a's third
  dispatch broke the rule without harm, but only because the human
  reviewed it afterwards. The human chose to keep the rule strict rather
  than relax it.
- **"Security run: no" again produced a security epic.** As in
  vergil-project/.github#1976, the planning issue had no security signals,
  yet design review raised 2 security findings and 3 tasks carry the
  `security` label. The review rounds' security pass is what caught them.

## 3. Compromises & tradeoffs

- **Four skills remain over 500 lines** (Appendix B). The policy records
  this as a deviation for workflow skills whose detail is in reference
  files. Only `issue-implement` had an explicit ruling (F1).
- **Nine descriptions are over the 500-character target** (the longest,
  `epic-review`, is 870). The target was a goal and 1024 the limit; keeping
  every trigger and routing sentence won over length.
- **Task 1's cuts came before the rewrite.** To fit under 1024, Task 1
  dropped explanatory clauses from four descriptions, which 6a and 6b then
  rewrote anyway. The cuts were needed for Task 1 to pass its own check
  and ship on its own.
- **No skill testing and Superpowers unpinned**, both deliberate and in the
  policy's deviations register. Neither the descriptions nor the
  restructured skills were tested against agents; the evidence that they
  still work is the release validation (Task 2) and the use since.
- **A new top-level `tools/` directory** exists in the plugin for Python
  checks, because of a gate constraint, not by design.
- **The epic closes without its follow-on brainstorm**, which was part of
  the plan. vergil-project/.github#2038 waits in the planning queue.
- **The documentation review's changes are unreleased:** plugin#1725 and
  vergil-tooling#5735 wait for the next human-cut releases.

## 4. New problems & opportunities

**Unaddressed-findings sweep.** Swept 17 tasks (every child but this one),
their 16 merged PRs, the epic issue and the planning issue
vergil-project/.github#1550. Every item read was trusted; none was skipped.

- **Rulings on record, all closed:** F1 (accept: no follow-up for
  `issue-implement` over 500 lines), F2 (decline: the entity-escaped angle
  brackets in Claude Code's skill listing are harness display behaviour),
  and vergil-tooling#5733 N0.1 (decline: pre-existing docs-build warnings
  unrelated to the epic). The process note on 7a's writer escalation was
  reviewed by the human on the epic issue.
- **Sweep items posted on the documentation review:** all fixed, in
  vergil-claude-plugin#1725 and vergil-tooling#5735.
- **Design review:** the 2 rejected findings carry their reasons (S2.5: the
  human accepts the risk of open branches conflicting with a moved
  section; S2.6: already decided in S1.6). Every round's discards carry
  their reasons. Security findings: 2, both tracked by advisories, both
  closed.
- **Untracked problems found:** 2, both dropped by the human:
  - **U1, dropped.** `epic-create` (1,562 lines), `merge-review` (1,117)
    and `epic-implement` (607) remain over 500 lines. Reason: as with F1
    for `issue-implement`, they sit within the policy's recorded deviation
    for workflow skills, and a second pass belongs to the follow-on
    brainstorm (vergil-project/.github#2038).
  - **U2, dropped.** Nine descriptions are over the 500-character target.
    Reason: the spec sets 500 as a target and 1024 as the limit, and every
    description is within the limit.

**Opportunities the epic surfaced**, already tracked:

- How vergil develops and tests skills, whether to pin Superpowers, and
  whether to wire `writing-skills` into the tooling:
  vergil-project/.github#2038, in the planning queue.

## 5. What's next

- **The follow-on brainstorm**, vergil-project/.github#2038, when there is
  time. It is the route to testing skills and to any second restructure
  pass.
- **Releases:** the next vergil-claude-plugin release ships plugin#1725,
  and the next vergil-tooling release ships tooling#5735 (human actions).

## Appendix B — Extended metrics

Skill sizes before and after, in lines of `SKILL.md`. Before is the plan's
measurement (plugin `a682ac38`); after is plugin `develop` on 4 Dec, after
the epic.

| Skill | Task | Before | After | Reference files |
| --- | --- | --- | --- | --- |
| `issue-implement` | 7a | 1,983 | 1,088 | 3 |
| `epic-create` | 7b | 1,957 | 1,562 | 2 |
| `merge-review` | 7c | 1,367 | 1,117 | 3 |
| `epic-implement` | 7d | 945 | 607 | 6 |
| `epic-review` | 7e | 855 | 391 | 4 |
| `fixture-run` | 7f | 695 | 223 | 5 |
| `pr-repair` | 7g | 651 | 477 | 5 |

The seven SKILL.md files went from 8,453 lines to 5,465, 35% fewer.
Description lengths (parsed characters) before Task 1 ranged up to 1,413;
after 6a and 6b the longest is 870, and the median is 536.
