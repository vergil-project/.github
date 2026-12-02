# Session naming, retention and transcript archiving — design

- **Epic:** vergil-project/.github#1976
- **Planning issue:** vergil-project/.github#1525 (review history is in its comments)
- **Status:** draft

## 1. Intent

Make `vrg-vm session` sessions manageable. This has four parts:

- a closed set of session labels, each in one of three retention classes;
- a session list that shows one entry per name;
- a daily sweep, run from `/hoshin start`, that moves each closed epic's
  sessions, and each closed planning issue's sessions under the epic it
  became, out of the live store into an archive once they are idle, and
  deletes the temporary
  sessions and those of abandoned planning;
- Claude Code's own retention raised to a year, so the sessions that matter
  outlive the work they record.

The goal is that every epic leaves behind every transcript in the host's
shared store of how it was planned and how it was built, kept outside
Claude Code's reach, for later analysis, while the live list holds only
work still in progress. Sessions on other boxes, such as cloud boxes, are
not covered (section 8).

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
- When an epic closes, all its sessions in the host's shared store are
  moved out of the live store into an archive outside
  `<shared root>/.claude`; when a planning issue closes, its sessions are
  moved the same way, under the epic it became. Each moves complete with its
  subagent transcripts, once it is no longer in use.
- Temporary sessions, older copies of reused sessions, and the sessions of
  planning that was abandoned, are deleted by the sweep, long before Claude
  Code would delete them.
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
  only effect on a live file is to delete it: once its archive copy is
  verified (7.4), or as clean-up (7.3 step 3).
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
exposure. Nothing in the archive detects tampering with its contents.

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
  root, never from `~`. A tool that builds a path from the shared root
  refuses when the setting is missing or its path absent, and never falls
  back to `~`. During the transition `vrg-vm`, which builds no such path,
  only warns when the setting is missing, and the session store's existing
  reads through `~/.claude/projects` move to the shared root with the other
  shared paths (section 8). Every shared path in this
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
| `epic-create-<M>[-<slug>]` | archived (planning issue `<M>`, once it has become an epic) |
| `epic-implement-<N>[-<slug>]` | archived (epic `<N>`) |
| `adhoc-<slug>` | temporary |
| `epic-implement-adhoc` | reused |
| `epic-review-intake`, `-planning`, `-deferred`, `-operations` | reused |
| `hoshin-kanri` | reused |

- `<M>` and `<N>` are issue numbers in the workspace org's `.github`. Only the
  number is used for matching; the slug is for the human.
- Sessions are normally launched with `<org>/.github` as their workspace:
  epics, planning, hoshin and ad-hoc work are org-level units of work that
  can span repos and orgs, so they are not tied to one repo. A repo
  workspace is allowed but rare.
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
ungrouped. An archived session has been moved out of the live store (7.4),
so the list never shows it and needs no archive read to hide it.

### 7.3 `vrg-transcripts sweep`

A new `vrg-transcripts` tool, separate from `vrg-vm`. `vrg-vm` refuses every
agent identity, a deliberate rule this design leaves intact; `vrg-transcripts`
is a tool an agent may run, so `/hoshin start` can run it from a VM. It also
runs on the host. It runs only on the Mac, in a Lima VM or on the host: the
Mac is the home base whose shared store it manages, and on a cloud box it
refuses (section 8). Its GitHub reads use the identity of whoever runs it:
the user agent under hoshin, the human on the host. `sweep` makes one pass
over the shared transcripts of each Vergil org, every org the trusted
authors list unless the orgs are named. An org's pass covers the transcript
folders of every repo workspace under `<projects_dir>/<org>/`, `.github`
included; in practice it sees mostly `<org>/.github` (7.1). Within one
org's pass:

1. **Wait for a session to be quiet.** A session of the archived class is
   acted on only once it is not open in this box's roster and has had no
   activity (by its transcript timestamps) for 24 hours, a constant. Until
   then it is left untouched, with no GitHub read: an item usually closes
   while its session is still running (a planning issue at its docs PR's
   merge, an epic at its retrospective's), and a session in use is never
   moved or deleted. The 24 hours are also the margin for sessions open on
   another box, which this box's roster cannot see. A session whose
   transcript has no timestamp is never quiet, in any class: it is left
   untouched and reported.
2. **Classify** each quiet session of the archived class by its label (7.1),
   with one GitHub read per number:
   - `epic-create-<M>`: if `<M>` is closed and a trusted comment carries a
     `Planned as <ref>` line naming a development epic in the same org's
     `.github`,
     the session is archived under that epic (7.4). If it is closed as not
     planned with no such line, the planning was abandoned and the session
     is deleted. If it is open and in the planning queue, the planning is
     in progress and the session is kept. If it is open in the deferred or
     intake queue or under an ad-hoc epic, the planning was set aside and
     the session is deleted: planning that comes back starts over in a
     fresh `epic-create-<M>` session. Deletion needs one of these positive
     signals: a closed `<M>` with no `Planned as` line that was not closed
     as not planned, an open `<M>` under any other parent or none, and a
     `Planned as` line naming another org's epic, or a number that is not a
     development epic, each make the session off-convention.
   - `epic-implement-<N>`: `<N>` must be a development epic, open or closed
     (7.1). Open is kept; closed is archived (7.4).

   A definite answer that the number is not found, or for `<N>` that it is
   not a development epic, makes the session off-convention: it is left
   untouched and reported.
3. **Archive** (7.4) every session that step 2 archives, and **delete** the
   tree of every session it deletes. Also delete the tree of every `adhoc-`
   session, and of every reused session other than the newest of its name,
   that is not open in this box's roster and has had no activity for its
   idle period: 24 hours for an older copy of an `adhoc-` name, 7 days for
   the newest copy of an `adhoc-` name, and 7 days for an older reused copy.
   Each period is a constant. The newest `adhoc-` copy gets the longer
   period because standalone work can wait at a human gate for days.
4. **Report** a summary: sessions archived (per item, with count and size),
   deleted, every off-convention name, every skipped entry, and every
   failure (below).

Every step after classification is idempotent, so a repeated or interrupted
sweep is safe. A failure on one item never stops the sweep. A GitHub read
that fails leaves that item's sessions untouched, treated as neither open
nor closed, and a failed move or delete is handled the same way: a failed
read never leads to a delete. Each such failure goes on a list; the sweep
finishes its pass over every other session, then reports the list and exits
non-zero if it is not empty. An authentication failure is not one item's
failure: it stops the command where it happens, with the report of what
the pass has done so far, and a non-zero exit. There is no check before the
first read; the read itself finds it.

**Staying inside the session tree.** A session is accepted only when its ID,
taken from its transcript's file name, has the session-ID (UUID) form; any
other `.jsonl` is skipped and reported as a skipped entry. The sweep, the
move and the deletion act only on regular files inside a session's
tree, its `<id>.jsonl` and its `<id>/` folder under
`<shared root>/.claude/projects/<slug>/` (7.0), `<slug>` being Claude
Code's own folder for a workspace, and check that each resolved path lies
strictly below that tree. They never follow a symbolic link, at any
directory on the way to a file, when reading and deleting as when
writing, and they skip
and report any symlink or other non-regular file they meet. Claude Code's
own `memory/` folder in a project folder is not a session: it is ignored,
never entered and not reported. A live store that is absent refuses the
command; it never reads as an empty store.

Further subcommands:

- `vrg-transcripts archive <ref>` archives, by hand, the quiet sessions of
  one closed epic, or of one closed planning issue that became an epic.
- `vrg-transcripts list` shows what the archive holds.

### 7.4 The archive

Archiving moves a session out of the live store: once archived, it is no
longer in `<shared root>/.claude/projects/`, so the session list (7.2) no
longer shows it. Copying alone would be a backup, not an archive.

The archive root is `<projects_dir>/.vergil-transcripts/<org>/`, built from
the global `projects_dir` (7.0) by every tool that reads or writes it: the
sweep, `archive` and `list`.

```text
<projects_dir>/.vergil-transcripts/<org>/
  epic-<N>/create/        the sessions of the planning issue that became the epic
  epic-<N>/implement/     the epic's own sessions
  epic-<N>/manifests/     one manifest per archived session
```

- A planning issue's sessions are archived once it is closed and its
  sessions are quiet (7.3 step 1). The epic it became comes from the
  `Planned as <ref>` line of its handoff comment, read as a trusted
  comment, and its sessions go to that epic's `create/`. A planning issue
  with no such line never reaches the archive (7.3 step 2).
- An epic's own sessions are archived to its `implement/` once it is closed
  and they are quiet.
- **The move.** The live store and the projects mount are separate mounts in
  a VM, so a move is a copy, a check and a delete, never a rename across
  them. Each file of the session's tree is copied plain, keeping its
  relative path, and the copy is checked against the source's checksum.
  Only once every file's copy is checked and the manifest is written are the
  sources deleted, each only if it has not changed since it was copied. A
  move that stops partway leaves the session in the live store, and the
  next sweep finishes it. No tool removes anything from the archive. An
  archived file is replaced only by a live file of which it is an exact
  prefix, the same transcript grown since; any other difference is a
  failure, and both files are kept.
- **Writes stay inside the archive.** Every directory on the way to a file
  the archive writes is a real directory below the archive root, never a
  symbolic link, and an archive root that is itself a symbolic link
  refuses. An absent archive root is created by the first move, under the
  same checks. This holds whether the tool runs in a VM or on the host.
- Each archived session has its own manifest, written once by its own
  move, recording its ID, name, first and last timestamps, and its files.
  It also states that sessions on other boxes are not covered, so a reader
  of the archive knows it holds only the host's shared store.
- An archived transcript is a plain `.jsonl`: it can be read as it is, and
  resumed by copying its tree back into the live store and resuming it by
  ID.
- An epic's sessions on another box, such as a cloud box, are not archived
  by this design (section 8).

### 7.5 `/hoshin start`

`hoshin start` gains one step that runs `vrg-transcripts sweep` and adds
its summary to the day's logbook entry in general terms: counts and sizes per
item, and the number of off-convention names, never transcript content. The
names themselves are free text, so they are shown to the human in the hoshin
session only, in the check's own output, and never published: they are not
carried into the day's follow-ups, and the human renames a session there,
in the terminal.

### 7.6 Session guidance

`epic-create` and `epic-implement` say which label to start the session with
(`epic-create-<M>`, `epic-implement-<N>`, or `epic-implement-adhoc` for an
ad-hoc run: every ad-hoc run, whichever repo's ad-hoc epic it serves,
shares the one reused `epic-implement-adhoc` session of the `<org>/.github`
workspace (7.1)). `epic-implement`'s step that prints a paste-ready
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
  (7.0). Filed in intake as vergil-project/.github#1982.

## 9. Left to the builder

- The exact row layout of the list and its legend.
- The manifest's field names and format.
- Whether the sweep's GitHub reads go through the existing issue-read helpers
  or one batched query.
- How `list` presents an archive.
- Whether a per-identity `projects_dir` left in an existing
  `identities.toml` is refused or read as before (7.0).
