# Read security advisories with vrg-security-record show — design

- **Epic:** vergil-project/.github#1928
- **Planning issue:** vergil-project/.github#1466 (review history is in its comments)
- **Status:** approved

## 1. Intent

An agent that checks or acts on a `security`-labelled item reads the item's
private advisories with `vrg-security-record show` before it concludes
anything about them. No skill, steering file or tool message suggests that
reading an advisory needs a special token or API access.

## 2. Why

Agents keep concluding that they cannot read the advisories behind a
`security` item, although `vrg-security-record show <GHSA-id|owner/repo#N>`
reads them for the user identity. The human has had to correct this in more
than one review. In the planning review of 2026-11-21 an agent repeated an
earlier, unchecked claim that the advisories "need the API", and the wrong
premise reached a public sizing reason (vergil-project/.github#579).

The guidance points the wrong way. No skill names `show` as the way to read
an advisory, and the one passage about an advisory that "cannot be read"
tells the agent to re-run with a different token. That passage quotes a
message the tooling itself writes, so fixing the skills alone would leave
the tool repeating the wrong advice.

## 3. Goals, non-goals, anti-goals

### Goals

- Every skill that reads or reasons about a `security` item's advisories
  names `vrg-security-record show` at that point.
- The tooling's `held:` note, and every place that states its advice, say
  what happened (the listing does not return the advisory) and send the
  agent to the ID and the human, not to a token.
- The fleet CLAUDE.md carries one line naming `show` and forbidding the
  "unreadable" conclusion without running it.
- The changes are released, so the guidance is live.

### Non-goals

- Making `vrg-issue-read` or another tool surface an item's advisories on its
  own (a mechanical nudge). It may be captured as a follow-on if prose
  steering proves too weak.
- Changing how `vrg-security-record show`, the advisory listing or the
  advisory hold itself behave.
- Rewording accurate statements about the access a GitHub App identity needs
  to list advisories (for example `vrg-queue`'s documented preconditions).

### Anti-goals

- Any text that sends security details into public records. Reading an
  advisory with `show` keeps its details in the terminal, under the existing
  public-wording and security-finding rules.

## 4. Current state

- **The tooling's `held:` note.** `vergil_tooling.lib.queue_view.hold_reason`
  writes the planning hold's reason. For a `security`-labelled planning item
  whose `Security advisory:` line names an advisory the org's listing does not
  return, it says the advisory "cannot be read" and adds "re-run with a token
  that can read the repository's advisories, or have the human check it".
  `vrg-queue planning` shows it as the `held:` note, and `planning_close`
  reuses it as the docs PR's skip reason. A listing the identity cannot make
  fails the whole read loudly (exit 1), so by the time this note appears the
  listing has worked, but did not return the named advisory: a wrong or
  deleted ID, or an advisory this identity's listing leaves out. The note
  does not say which, and sends the agent to a token instead of to the ID
  and the human. `vrg-security-record show` finds an advisory through the
  same listing, and refuses one it does not return (`does not exist in
  <home>`), so `show` cannot read an advisory this note names. The advice
  is stated in the note itself, in the `queue_view.py` module docstring, in
  the prose and the quoted note of `docs/site/docs/guides/security-records.md`,
  and in the quoted note of `docs/site/docs/reference/dev/security-record.md`;
  `tests/vergil_tooling/test_queue_view.py` asserts it.
- **The fleet CLAUDE.md.** Its shared part is the managed template
  `vergil-tooling/src/vergil_tooling/data/claude_md_consumer.md`. After a
  vergil-tooling release, each repo's nightly ops job runs
  `vrg-github-repo-config update`, which opens an auto-merging PR when the
  repo's copy has drifted (epic vergil-project/.github#1064).
- **`epic-review`.** Step 3 ("Present a batch of 4") checks each item's
  current state but has no advisory read for a `security` item. The
  planning-mode held-item passage repeats the token advice.
- **`epic-create`.** Step 10's `held:` note bullets repeat the token advice,
  and add that reading the advisories "needs Repository security advisories
  access on the org's `.github`". The advisory hold under the planning
  states carries no token advice: it says only that the advisory listing
  does not return the advisory.
- **`issue-implement`'s security-fix exception.** The driver makes a fix
  itself, and never passes it to the writer, only for "a security item's
  fix", a security item raised in review. Several passages state that scope
  or the writer-only flow: the opening of `## Implement` ("you never patch
  it yourself"), `### The rule`, the driver-work marker under Resume, the
  writer-commits ledger's `security-fix` kind, and the merge-review
  hand-off.
- **`issue-implement`.** It never reads an advisory. A fix task that an
  advisory tracks has a deliberately neutral public body, so the implementing
  agent has no sanctioned way to learn the finding it fixes.

## 5. Approaches considered

1. **Name `show` at each decision point** (chosen). Each skill names `show`
   where it reads or reasons about an advisory, the tool's note says the
   same, and the CLAUDE.md line covers every other context. The guidance
   sits where the mistake happens.
2. **One shared reference linked from each skill.** Less repetition, but it
   adds a hop at exactly the moment an agent skips steps.
3. **Have a tool surface the advisories** (for example `vrg-issue-read` on a
   `security` item printing the `show` command on stderr). Mechanical and
   harder to miss, but a new behaviour in a widely used tool, beyond the
   planning issue's scope. Out of scope (section 3).

## 6. Design

### 6.1 vergil-tooling: the `held:` note

`hold_reason`'s "cannot be read" part keeps its count, subject and GHSA list,
and replaces the re-run advice with what actually happened and what to do,
in substance: the advisory listing does not return it; check the GHSA ID on
the issue's `Security advisory:` line, and have the human check the
advisory. It does not point to `show`, which refuses an advisory the
listing does not return (section 4). The `planning_close` skip reason takes
the same text, since it calls the same function.

Every place section 4 names changes with it: the note, the module
docstring, the guide's prose and quoted note, the reference page's quoted
note, and the test. Acceptance includes an empty case-insensitive search
for "re-run with a token" across vergil-tooling and vergil-claude-plugin
(release notes and changelogs, which record history, excepted).

### 6.2 vergil-tooling: the CLAUDE.md template

`claude_md_consumer.md` gains one line: a security item's private advisories
are read with `vrg-security-record show <GHSA-id|owner/repo#N>`, and an agent
never concludes that an advisory is unreadable without running it. The
template's audit requires every repo's copy to match, so the line reaches
the fleet through the nightly update once vergil-tooling is released.

### 6.3 vergil-claude-plugin: the skills

- **`epic-review`.** Step 3 adds a check for a `security`-labelled item: read
  its advisories with `vrg-security-record show <owner>/<repo>#<N>` before
  recommending anything, the details staying in the terminal and out of the
  item's paragraph, sizing reason and every other public text. The
  planning-mode held-item passage follows the new note: an advisory the
  listing does not return is one to check by its ID and hand to the human,
  never one to re-read with another token, and never proof that the
  advisory does not exist.
- **`epic-create`.** In a security run, read the planning issue's
  advisories with `vrg-security-record show <owner>/<repo>#<M>` before the
  brainstorm, the details staying in the terminal and out of every public
  text under the public-wording rule, with the failure rule of §7. Step
  10's `held:` note bullets follow the new note, and the claim that reading
  needs Repository security advisories access is removed. The advisory hold
  under the planning states, and the planning-state rule itself (what holds
  an item), are unchanged.
- **`issue-implement`.** For a `security`-labelled task, read its
  advisories with `vrg-security-record show <owner>/<repo>#<N>` before
  designing the fix. The label is the trigger: `retarget` labels every fix
  task it hands an advisory to, and a tracked task without the label is a
  broken pair, which `vrg-security-record sync` reports. The details stay
  in the terminal and out of commits, the PR and every other public text,
  under the skill's existing security rules. The driver's security-fix
  exception (section 4) is extended to the fix of a `security`-labelled
  task: the driver makes it itself, under the driver-work marker and with
  the ledger's `security-fix` kind, and never passes the advisory's details
  to the writer. Every passage section 4 names that states the exception's
  scope or the writer-only flow is updated to match.

The plugin text quotes the tool's note, so the plugin change lands after the
tooling change merges.

### 6.4 Release and deployment

Both releases are human actions. After the vergil-tooling release, the
nightly ops jobs open the CLAUDE.md sync PRs on their own. After the plugin
release, each running session needs `/reload-plugins`.

A deployment task gates on both releases' `Released:` records. Its
acceptance is that `vrg-plugin-loaded` passes for the plugin task, with
`/reload-plugins` as the human-run step that makes it pass, and that its
result reminds the human that `vrg-github-repo-config update --repo
<owner>/<repo>` applies the CLAUDE.md line at once to any repo they want it
in sooner.

The epic does not wait for the line to reach every repo. A repo whose copy
has not synced yet only falls back to today's behaviour, which the human
corrects by hand, and the nightly sync delivers the line within a day.

## 7. Failure model

- **`show` fails.** The agent says so and hands the advisory to the human. It
  never reports the advisory as unreadable without having run `show`, and
  never guesses its content. A "does not exist" refusal means the listing
  does not return the advisory, not that the advisory is gone: the agent
  checks the ID and hands it to the human.
- **The listing fails.** Unchanged: `vrg-queue` and `planning_close` already
  fail loudly.

## 8. Left to the builder

- The exact wording of the note, the CLAUDE.md line and each skill passage.
- Where the CLAUDE.md line sits in the template.
- Whether the plugin's site docs (the skills catalogue) need a matching line,
  which the documentation review settles.
