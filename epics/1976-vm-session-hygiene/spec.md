# Session naming, retention and transcript archiving — design

- **Epic:** vergil-project/.github#1976
- **Planning issue:** vergil-project/.github#1525 (review history is in its comments)
- **Status:** draft

## 1. Intent

Make `vrg-vm session` sessions manageable. This has three parts:

- a closed set of session labels, each in one of three retention classes;
- a session list that shows one entry per name;
- a daily sweep, run from `/hoshin start`, that keeps the sessions that
  matter alive, archives each planning issue's and each epic's sessions once
  it closes, and clears out the rest.

The goal is that every planning issue and every epic leaves behind the full
transcript of how it was planned and how it was built, kept outside Claude
Code's reach, for later analysis.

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
3. **Source** (this environment): only `~/.claude/projects`,
   `~/.claude/skills` and `~/dev/projects` are shared from the host into a
   Lima VM, at the same absolute paths. The rest of a VM's `~/.claude`,
   including its `settings.json`, is local to the VM.
   **Inference:** the host and every VM each run their own cleanup over the
   same shared transcripts, each with its own settings, so raising
   `cleanupPeriodDays` on one machine protects nothing.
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
- The sessions of every open planning issue and open epic, and the newest
  session of each reused name, never reach Claude Code's cleanup.
- When a planning issue or an epic closes, all its sessions are copied to an
  archive outside `~/.claude`, complete with their subagent transcripts.
- Temporary sessions, and older copies of reused sessions, are deleted sooner
  than Claude Code would delete them.
- All of it runs from one daily habit, `/hoshin start`, and from the session
  launcher the human already uses, with no hook and no background job.

## 5. Non-goals

- **Existing sessions.** Only sessions named under the new convention are
  managed. There is no migration or one-time cleanup: the human renames the
  sessions in current use by hand, and Claude Code's cleanup removes the rest.
- **Cloud boxes.** Their transcripts live on the box, not on the host. How
  transcripts are managed there is a follow-up (section 8). The x86 case,
  running `issue-implement` on a cloud box for one task of a locally driven
  epic, uses an `adhoc-` session.
- **Sessions outside `vrg-vm session`.** Host-side `claude` sessions are not
  managed.
- **An Agent SDK backend.** Reading sessions through the SDK stays a later
  swap behind the existing session-store seam.

## 6. Anti-goals

- **Changing Claude Code's own retention.** `cleanupPeriodDays` is left at its
  default as the backstop. Vergil only touches, copies and deletes files
  earlier than Claude Code would, never later than the default allows without
  a touch.
- **Writing Claude Code's internal files.** The sweep never writes a
  transcript's content, `archived.json` or a release marker. Its only effect
  on a live file is a touch (its mtime).
- **Archiving from inside the session being archived,** or from a session
  exit hook. The human rejected both as fragile.
- **Depending on `derived-from`.** Grouping is by name. The undocumented chain
  record is not read.
- **Putting transcripts on GitHub.** They can hold anything that passed
  through a session, secrets included.

**An accepted trade-off.** The archive under `~/dev/projects` is mounted
read-write into every VM, so every VM session can read it, indefinitely, and
change it. It sits inside the same trust boundary as the live transcripts in
`~/.claude/projects` and the repositories, which every VM already reads and
writes; the archive only removes the 30-day limit on that exposure. The
manifest's checksums detect corruption, not tampering.

## 7. Design

All code changes are in vergil-tooling, except the hoshin step and the
session guidance, which are in vergil-claude-plugin. Transcript reading stays
confined to the session-store seam (`lib/session_store.py` and the scrape
helpers it wraps).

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
- `--label` refuses any label outside the table, replacing today's soft
  warning. A label that starts `epic-create-` or `epic-implement-` and is not
  followed by a number is refused, except `epic-implement-adhoc`.
- `--label epic-create-<M>` checks that `<M>` is an open planning issue, and
  `--label epic-implement-<N>` that `<N>` is an open epic, with one GitHub
  read. A failed lookup refuses the label.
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
  appended a title record to the transcript. With the retire-rename and the
  adoption gone, Vergil writes into no transcript.

The convention for a free-text idea is loose: an `adhoc-` session that files
the planning issue is either left to be deleted, with a fresh
`epic-create-<M>` session started, or renamed to `epic-create-<M>` to keep the
conversation that led to the issue. An issue in the intake or deferred queue,
or under an ad-hoc epic, is routed into planning first
(`vrg-intake-route <ref> planning`), and the `epic-create-<M>` session is
launched after that.

### 7.2 The list

`vrg-vm session <workspace>` with no verb, and the host-side session listing,
show one row per name: the newest session, its age, a short session ID, and
`(+<k> earlier)` when older sessions share the name. A legend explains the
`*` marker (a session open now). `--all` shows every session. Sessions whose
planning issue or epic has been archived (7.4) are hidden.

### 7.3 `vrg-transcripts sweep`

A new `vrg-transcripts` tool, separate from `vrg-vm`. `vrg-vm` refuses every
agent identity, a deliberate rule this design leaves intact; `vrg-transcripts`
is a tool an agent may run, so `/hoshin start` can run it from a VM. It also
runs on the host. Its GitHub reads use the identity of whoever runs it: the
user agent under hoshin, the human on the host. `sweep` makes one pass over
the shared transcripts of the workspace org:

1. **Classify** every session by its label (7.1). For the archived class, read
   whether its planning issue or epic is open, one GitHub read per number,
   and for a closed planning issue, which epic it became (7.4). A definite
   answer that the number is not an open or closed planning issue or epic
   (not found, or another kind of issue) makes the session off-convention:
   it is left untouched and reported.
2. **Keep alive.** Touch every file of a session's tree (its `.jsonl` and its
   `<session-id>/` folder) whose mtime is more than 2 days old, for every
   session of an open planning issue or open epic, and for the newest session
   of each reused name. A file that disappears mid-touch is skipped, not an
   error.
3. **Archive** every session of a closed planning issue or closed epic (7.4).
4. **Delete** the tree of every `adhoc-` session, and of every reused session
   other than the newest of its name, that is not open in this box's roster
   and has had no activity (by its transcript timestamps) for its idle
   period: 24 hours for an older copy of an `adhoc-` name, 7 days for the
   newest copy of an `adhoc-` name, and 7 days for an older reused copy.
   Each period is a constant. The newest `adhoc-` copy gets the longer
   period because standalone work can wait at a human gate for days. The
   idle period is also the margin for sessions open on another box, which
   this box's roster cannot see.
5. **Report** a summary: sessions touched, archived (per item, with count and
   size), deleted, every off-convention name, every skipped non-regular
   file, and every failure (below).

Every step after classification is idempotent, so a repeated or interrupted
sweep is safe. A failure on one item never stops the sweep. A GitHub read
that fails (transport or authentication) leaves that item's sessions
untouched, treated as neither open nor closed, and a failed touch, copy or
delete is handled the same way. Each such failure goes on a list; the sweep
finishes its pass over every other session, then reports the list and exits
non-zero if it is not empty.

**Keep-alive at launch.** `vrg-vm session` runs a keep-alive pass just
before it starts `claude`, so a long gap between `/hoshin start` runs never
lets Claude Code's cleanup, which a new session can trigger, reach a kept
session. It touches as step 2 does, with no archiving or deleting, and with
no GitHub read: it touches every archived-class session and the newest
session of each reused name, except the sessions of a planning issue or epic
that the archive already holds (the same local record 7.2 uses to hide
rows). Touching a closed item's sessions until the next sweep archives them
is harmless. A failure in this pass is reported and does not stop the
launch.

**Staying inside the session tree.** The sweep, the archive copy, the
deletion and the launch keep-alive act only on regular files inside a
session's tree under `~/.claude/projects/<slug>/`. They never follow a
symbolic link, and they skip and report any symlink or other non-regular
file they meet.

Further subcommands:

- `vrg-transcripts archive <ref>` archives one closed planning issue or
  epic by hand.
- `vrg-transcripts list` shows what the archive holds.

### 7.4 The archive

```text
~/dev/projects/.vergil-transcripts/<org>/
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
  timestamps, and each file's size and checksum.
- An archived transcript can be read with `zcat`, or unpacked and resumed
  with `claude --resume <path>`.
- The live copies stay where they are. They are no longer touched, so Claude
  Code's cleanup removes them.

### 7.5 `/hoshin start`

`hoshin start` gains one step that runs `vrg-transcripts sweep` and adds
its summary to the day's logbook entry in general terms: counts and sizes per
item, and the number of off-convention names, never transcript content. The
names themselves are free text, so they are shown to the human in the hoshin
session only and never published.

### 7.6 Session guidance

`epic-create` and `epic-implement` say which label to start the session with
(`epic-create-<M>`, `epic-implement-<N>`). The planning session and the
implementation session are always separate sessions. `epic-retrospective` is
the last step of an epic's implementation: it runs in the epic's
`epic-implement-<N>` session, usually after a `/clear`, and is archived with
it. The skill says so. The site docs describe
the labels, the classes and the archive.

## 8. Follow-up

- **Transcripts on cloud boxes.** Examine how the classes, the sweep and the
  archive apply on a cloud box, whose transcripts are not on the host, and
  how that differs from macOS. Filed as a follow-on task of this epic.

## 9. Left to the builder

- The exact row layout of the list and its legend.
- The manifest's field names and format.
- Whether the sweep's GitHub reads go through the existing issue-read helpers
  or one batched query.
- How `list` presents an archive.
