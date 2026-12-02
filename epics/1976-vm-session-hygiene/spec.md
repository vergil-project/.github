# Session naming, retention and transcript archiving — design

- **Epic:** vergil-project/.github#1976
- **Planning issue:** vergil-project/.github#1525 (review history is in its comments)
- **Status:** draft

## 1. Intent

Make `vrg-vm session` sessions manageable. This has four parts:

- a closed set of session labels, each in one of three retention classes;
- a session list that shows one entry per name;
- a daily sweep, run from `/hoshin start`, that archives each planning
  issue's and each epic's sessions once it closes, and clears out the
  temporary ones;
- Claude Code's own retention raised to a year, so the sessions that matter
  outlive the work they record.

The goal is that every planning issue and every epic leaves behind every
transcript in the host's shared store of how it was planned and how it was
built, kept outside Claude Code's reach, for later analysis. Sessions on
other boxes, such as cloud boxes, are not covered (section 8).

## 2. Why

`vrg-vm session vergil-project/.github` lists 375 sessions, with up to 36
under one name. The cause is not a broken guard: `--label` correctly refuses
to create a duplicate. Each `/clear` starts a new session ID and transcript,
and the new session keeps the old one's name. A long-lived session that is
cleared often leaves a chain of same-named transcripts, and the list shows
every one.

Meanwhile the transcripts worth keeping are being lost. Claude Code deletes
transcripts once they are older than `cleanupPeriodDays`, 30 days by default.
The oldest transcript in this workspace dates from 30 days before this design
was written. The planning and implementation conversations of an epic are its
richest forensic record, richer than the issues and documents it leaves
behind, and they are wanted for later analysis across many epics, for
example an architectural review of how Vergil was built. Nothing preserves
them today.

## 3. Findings this design rests on

Each finding is marked **source** (stated by a cited source) or **inference**
(reasoned, not stated).

1. **Source:** `cleanupPeriodDays` defaults to 30 and has a minimum of 1. `0`
   is rejected, and there is no documented way to turn the cleanup off. The
   sweep deletes `projects/*/*.jsonl` and listed per-session data under
   `~/.claude`
   ([claude-directory](https://code.claude.com/docs/en/claude-directory.md#cleaned-up-automatically)).
2. **Source** (the Claude Code 2.1.332 binary, undocumented): the sweep
   deletes a file when `stat(file).mtime` is older than the cutoff. Touching
   a file restarts its clock. A later release may change this.
3. **Source** (this environment and vergil-tooling): only the host's
   `~/.claude/projects`, `~/.claude/skills` and `~/dev/projects` are shared
   into a Lima VM, at the host's absolute paths (for example
   `/Users/pmoore/dev/projects`). A VM's home directory differs from the
   host's, so `~` names a different place in each; the VM reaches the shared
   transcripts through a link from its own `~/.claude/projects`. The rest of
   a VM's `~/.claude` is local to the VM, but `vrg-vm` copies the host's
   `settings.json` over the VM's copy on every session launch, start,
   rebuild and update (`copy_claude_config` in `lib/vm_guest.py`).
   **Inference:** the host and every VM each run their own cleanup over the
   same shared transcripts, all with the host's `cleanupPeriodDays`, so one
   setting on the host governs them all.
4. **Source:** the transcript format is internal and changes between
   versions
   ([sessions](https://code.claude.com/docs/en/sessions.md#where-transcripts-are-stored)).
   The `derived-from` record that links a cleared session to its predecessor
   is undocumented.
5. **Source:** a copy of a transcript placed under `projects/` can make
   `--resume <id>` fail, and `--resume` accepts an absolute `.jsonl` path
   ([sessions](https://code.claude.com/docs/en/sessions.md#resume-by-session-id-or-name)).
6. **Source:** `/clear` keeps a `--name` or `/rename` name for the new session
   ([sessions](https://code.claude.com/docs/en/sessions.md#manage-context-within-a-session)).
7. **Source** (vergil-tooling): the list takes a session's age from the
   timestamps inside its transcript, not from the file's mtime, so touching a
   file does not change the age shown.
8. **Source** (the Claude Code binary, undocumented): Claude Code has its own
   `archived.json` and "release marker" files for desktop sessions.

## 4. Goals

- One entry per session name in the list, the newest, with a count of the
  older ones.
- A closed set of labels, enforced at `--label` time, each in one retention
  class.
- Claude Code's cleanup keeps every transcript for a year, so the sessions of
  an open planning issue or open epic, and of each reused name, are not lost
  while the work goes on.
- When a planning issue or an epic closes, all its sessions in the host's
  shared store are copied to an
  archive outside `<shared root>/.claude`, complete with their subagent transcripts.
- Temporary sessions, and older copies of reused sessions, are deleted by
  the sweep, long before Claude Code would delete them.
- All of it runs from one daily habit, `/hoshin start`, with no hook and no
  background job.

## 5. Non-goals

- **Existing sessions.** Only sessions named under the new convention are
  managed. There is no migration and no tooling for a one-time cleanup: the
  human renames the sessions in current use by hand and moves the rest out
  of the transcript folder.
- **Cloud boxes.** Their transcripts live on the box, not on the host. The
  labels apply there as everywhere (7.1), but how a box's transcripts are
  swept and brought back for archiving is a follow-up (section 8).
- **Sessions outside `vrg-vm session`.** Host-side `claude` sessions are not
  managed.
- **An Agent SDK backend.** Reading sessions through the SDK stays a later
  swap behind the existing session-store seam.

## 6. Anti-goals

- **Keeping transcripts alive by touching them.** Claude Code's cleanup
  goes by a file's mtime (finding 2), which is undocumented and may change.
  Vergil never touches a transcript to postpone its cleanup; the retention
  setting (7.0) does that job.
- **Writing Claude Code's internal files.** The sweep never writes a
  transcript's content, its mtime, `archived.json` or a release marker. Its
  only effect on a live file is to delete it (7.3 step 3).
- **Archiving from inside the session being archived,** or from a session
  exit hook. The human rejected both as fragile.
- **Depending on `derived-from`.** Grouping is by name. The undocumented chain
  record is not read.
- **Putting transcripts on GitHub.** They can hold anything that passed
  through a session, secrets included.

**An accepted trade-off.** The archive under the shared projects mount is
mounted read-write into every VM, so every VM session can read it,
indefinitely, and change it. It sits inside the same trust boundary as the
live transcripts in `<shared root>/.claude/projects` and the repositories, which every VM
already reads and writes; the archive only removes the time limit on that
exposure. The manifest's checksums detect corruption, not tampering.

## 7. Design

All code changes are in vergil-tooling, except the hoshin step and the
session guidance, which are in vergil-claude-plugin. Transcript reading stays
confined to the session-store seam (`lib/session_store.py` and the scrape
helpers it wraps).

### 7.0 Retention and the shared root

- **Retention.** The host's `~/.claude/settings.json` sets
  `cleanupPeriodDays` to 365. `vrg-vm` already copies that file into every
  VM (finding 3), so one setting governs every cleanup over the shared
  transcripts. The host file is the human's to edit, so setting it is a
  human-run step. A transcript not written for a year, an open item's
  included, is lost: an accepted limit.
- **The shared root.** `~` names a different directory on the host and in a
  VM, while the projects mount sits at the host's absolute path on both. A
  new setting names that absolute path, the host's home directory (for
  example `/Users/pmoore`), and `vrg-vm` provisions it into each VM, which
  has no copy of the host's identity configuration. Every path in this
  design that the host and the VMs must agree on is built from the shared
  root, never from `~`. A tool that finds the setting missing, or its path
  absent, refuses and never falls back to `~`. Every shared path in this
  epic's scope is built from it: the live transcript store,
  `<shared root>/.claude/projects/`. Converting the tooling's other
  `~`-based shared paths is separate work (section 8).
- **The projects directory.** `projects_dir`, the shared projects mount
  `vrg-vm` creates, is today a field of each identity in
  `~/.config/vergil/identities.toml`, so the identities can disagree. It
  becomes one global setting of the human's configuration, beside the shared
  root, which is global too: neither is set per identity. `vrg-vm`
  provisions both into each VM. The transcript archive (7.4) is built from
  `projects_dir`, never from a path assumed under the shared root. Whether
  a per-identity `projects_dir` left in an existing file is refused or
  read as before is the builder's call (section 9).

### 7.1 Labels and classes

A session name is `<label>:<workspace>[:<instance>]`. Its class comes from the
label:

| Label | Class |
| --- | --- |
| `epic-create-<M>[-<slug>]` | archived (planning issue `<M>`) |
| `epic-implement-<N>[-<slug>]` | archived (epic `<N>`) |
| `adhoc-<slug>` | temporary |
| `epic-implement-adhoc` | reused |
| `epic-review-intake`, `-planning`, `-deferred`, `-operations` | reused |
| `hoshin-kanri` | reused |

- `<M>` and `<N>` are issue numbers in the workspace org's `.github`. Only the
  number is used for matching; the slug is for the human.
- A label is a container for the work, not a choice of skill: the human
  decides which skill runs in it. One epic can have several
  `epic-implement-<N>-<slug>` sessions on different boxes, for example the
  local session that drives `epic-implement` and a cloud session, under the
  same label, that runs one task's `issue-implement` on x86. All of them
  belong to the epic. Any work on an epic's tasks runs in a session with its
  label, so none of it falls into the temporary class.
- `--label` refuses any label outside the table, replacing today's soft
  warning. A label that starts `epic-create-` or `epic-implement-` and is not
  followed by a number is refused, except `epic-implement-adhoc`.
- `--label epic-create-<M>` checks that `<M>` is an open issue in the
  planning queue, and `--label epic-implement-<N>` that `<N>` is an open
  development epic, never a standing epic (the intake, planning and deferred
  queue epics, or an ad-hoc epic), with one GitHub read. A failed lookup
  refuses the label.
- The convention replaces renaming: every session is named once, by
  `--label`. `/rename` inside Claude cannot be blocked, so the sweep reports
  every session name outside the table as off-convention.
- `--fresh` is removed, with the legacy slot naming it alone keeps alive and
  its retire-rename to `<name>~<stamp>`. `vrg-vm session` keeps two verbs:
  `--label` to create and `--resume` to attach. Starting over under an
  existing name is `--resume` and then `/clear`, which grouping by name
  (7.2) already handles.
- Support for session names outside this convention is dropped. The
  adoption of a pre-instance `<label>:<workspace>` session when it is resumed
  with an instance is removed, and with it the session store's rename, which
  appended a title record to the transcript, and its last caller, the
  one-time `scripts/dev/strip-archived-markers.py`. With the retire-rename and
  the adoption gone, Vergil writes into no transcript.

For a free-text idea, the `adhoc-` session that files the planning issue is
never renamed: a fresh `epic-create-<M>` session is started, and the `adhoc-`
session ages out under its idle period (7.3). An issue in the intake or deferred queue,
or under an ad-hoc epic, is routed into planning first
(`vrg-intake-route <ref> planning`), and the `epic-create-<M>` session is
launched after that.

### 7.2 The list

`vrg-vm session <workspace>` with no verb, and the host-side session listing,
show one row per name: the newest session, its age, a short session ID, and
`(+<k> earlier)` when older sessions share the name. A legend explains the
`*` marker (a session open now). Grouping replaces the recency window
(`session_recent_days`), which is removed: the default list shows every
name, however long it has been idle. `--all` has one meaning: every session,
ungrouped. Sessions whose planning issue or epic has been archived (7.4) are
hidden.

### 7.3 `vrg-transcripts sweep`

A new `vrg-transcripts` tool, separate from `vrg-vm`. `vrg-vm` refuses every
agent identity, a deliberate rule this design leaves intact; `vrg-transcripts`
is a tool an agent may run, so `/hoshin start` can run it from a VM. It also
runs on the host. Its GitHub reads use the identity of whoever runs it: the
user agent under hoshin, the human on the host. `sweep` makes one pass over
the shared transcripts of the workspace org:

1. **Classify** every session by its label (7.1). For the archived class, read
   whether its planning issue or epic is open, one GitHub read per number,
   and for a closed planning issue, which epic it became (7.4). For an
   `epic-create-<M>` session, the state alone decides: `--label` already
   checked at launch that `<M>` was in the planning queue, so the sweep
   does not re-check where the issue now sits (a closed planning issue is
   moved out of the queue). Open, including deferred, is kept; closed is
   archived. For an `epic-implement-<N>` session, `<N>` must be a
   development epic, open or closed (7.1). A definite answer that the
   number is not found, or for `<N>` that it is not a development epic,
   makes the session off-convention: it is left untouched and reported.
2. **Archive** every session of a closed planning issue or closed epic (7.4).
3. **Delete** the tree of every `adhoc-` session, and of every reused session
   other than the newest of its name, that is not open in this box's roster
   and has had no activity (by its transcript timestamps) for its idle
   period: 24 hours for an older copy of an `adhoc-` name, 7 days for the
   newest copy of an `adhoc-` name, and 7 days for an older reused copy.
   Each period is a constant. The newest `adhoc-` copy gets the longer
   period because standalone work can wait at a human gate for days. The
   idle period is also the margin for sessions open on another box, which
   this box's roster cannot see.
4. **Report** a summary: sessions archived (per item, with count and size),
   deleted, every off-convention name, every skipped entry, and every
   failure (below).

Every step after classification is idempotent, so a repeated or interrupted
sweep is safe. A failure on one item never stops the sweep. A GitHub read
that fails (transport or authentication) leaves that item's sessions
untouched, treated as neither open nor closed, and a failed copy or delete
is handled the same way. Each such failure goes on a list; the sweep
finishes its pass over every other session, then reports the list and exits
non-zero if it is not empty.

**Staying inside the session tree.** A session is accepted only when its ID,
taken from its transcript's file name, has the session-ID (UUID) form; any
other `.jsonl` is skipped and reported as off-convention. The sweep, the
archive copy and the deletion act only on regular files inside a session's
tree, its `<id>.jsonl` and its `<id>/` folder under
`<shared root>/.claude/projects/<slug>/` (7.0), `<slug>` being Claude
Code's own folder for a workspace, and check that each resolved path lies
strictly below that tree. They never follow a symbolic link, and they skip
and report any symlink or other non-regular file they meet.

Further subcommands:

- `vrg-transcripts archive <ref>` archives one closed planning issue or
  epic by hand.
- `vrg-transcripts list` shows what the archive holds.

### 7.4 The archive

The archive root is `<projects_dir>/.vergil-transcripts/<org>/`, built from
the global `projects_dir` (7.0) by every tool that reads or writes it: the
sweep, `archive`, `list` and the session list's hiding (7.2).

```text
<projects_dir>/.vergil-transcripts/<org>/
  epic-<N>/create/        the epic's planning issue sessions
  epic-<N>/implement/     the epic's own sessions
  epic-<N>/manifest.json
  planning-<M>/           a planning issue that never became an epic
```

- A planning issue's sessions are archived as soon as it closes: its
  `epic-create` work is over once its docs PR merges. The epic it became
  comes from the `Planned as <ref>` line of its handoff comment, read as a
  trusted comment, and its sessions go to that epic's `create/`. A planning
  issue closed with no `Planned as` line is archived as `planning-<M>`.
- An epic's own sessions are archived to its `implement/` once it closes.
- Each session's whole tree is copied, each file gzipped, keeping its
  relative path. A file is copied again if its source's size or checksum
  differs from its manifest entry. Nothing in the archive is ever deleted by the tool.
- The manifest records, per session: its ID, name, first and last
  timestamps, and each file's size and checksum. It also states that
  sessions on other boxes are not covered, so a reader of the archive knows
  it holds only the host's shared store.
- An archived transcript can be read with `zcat`, or unpacked and resumed
  with `claude --resume <path>`.
- The live copies stay where they are, hidden from the list (7.2), until
  Claude Code's cleanup removes them a year after their last write.
- An epic's sessions on another box, such as a cloud box, are not archived
  by this design (section 8).

### 7.5 `/hoshin start`

`hoshin start` gains one step that runs `vrg-transcripts sweep` and adds
its summary to the day's logbook entry in general terms: counts and sizes per
item, and the number of off-convention names, never transcript content. The
names themselves are free text, so they are shown to the human in the hoshin
session only and never published.

### 7.6 Session guidance

`epic-create` and `epic-implement` say which label to start the session with
(`epic-create-<M>`, `epic-implement-<N>`, or `epic-implement-adhoc` for an
ad-hoc run, org-wide or one-repo alike: the workspace in the session name
already separates repos). `epic-implement`'s step that prints a paste-ready
`/rename` line (`epic-<N>-<slug>`, `epic-adhoc`, `epic-adhoc-<repo>`) is
removed: the session is named once, by `--label`, and the skill states the
label the session should have been started with instead. The planning session and the
implementation session are always separate sessions. `epic-retrospective` is
the last step of an epic's implementation: it runs in the epic's
`epic-implement-<N>` session, usually after a `/clear`, and is archived with
it. The skill says so. The site docs describe
the labels, the classes and the archive.

## 8. Follow-up

- **Transcripts on cloud boxes.** Examine how the classes, the sweep and the
  archive apply on a cloud box, whose transcripts are not on the host, and
  how that differs from macOS, including whether and how an epic's cloud
  sessions are brought back to the host's archive, so that later analysis
  can find every session of an epic in one place. Filed as a follow-on task
  of this epic.
- **The shared root for every shared path.** Convert the tooling's other
  `~`-based paths that the host and the VMs must agree on to the shared root
  (7.0). Filed in intake.

## 9. Left to the builder

- The exact row layout of the list and its legend.
- The manifest's field names and format.
- Whether the sweep's GitHub reads go through the existing issue-read helpers
  or one batched query.
- How `list` presents an archive.
- Whether a per-identity `projects_dir` left in an existing
  `identities.toml` is refused or read as before (7.0).
