# Session naming, retention and transcript archiving: implementation plan

- **Epic:** vergil-project/.github#1976
- **Planning issue:** vergil-project/.github#1525 (review history is in its comments)
- **Status:** draft

> **For agentic workers:** each task below is filed as its own issue and
> run with `issue-implement` (operational tasks with `issue-deploy` or
> `issue-validate`), driven by `epic-implement`. Steps use checkbox
> (`- [ ]`) syntax for tracking.

**Goal:** A closed set of session labels in three retention classes, a
session list with one row per name, a `vrg-transcripts` tool whose daily
sweep moves the quiet sessions of closed epics, and of the planning issues
that became them, out of the live store into an archive, and deletes
temporary and abandoned-planning sessions, and Claude Code's retention
raised to a year.

**Architecture:** Two global settings, the shared root and `projects_dir`,
move to the top level of `identities.toml` and are provisioned into each VM
as `~/.config/vergil/shared-paths.toml`, read through a new
`lib/shared_paths.py`. Label rules live in `lib/session.py`; the in-VM
resolver checks an issue label against GitHub at `--label` time. The archive
(`lib/transcript_archive.py`) and the sweep (`lib/transcript_sweep.py`) sit
behind a new `vrg-transcripts` command. Archiving moves a session out of the
live store, so the session list needs no archive read. Archive writes go
through a reusable helper (`lib/real_dirs.py`) that never passes through a
symlinked directory. Transcript parsing stays inside the session-store
seam.

**Tech Stack:** Python 3 (vergil-tooling, pytest), Markdown skills
(vergil-claude-plugin), MkDocs (vergil-tooling site docs).

**Spec:** [`spec.md`](spec.md), in this directory. Read it with this plan;
section numbers below (7.0, 7.3, …) are the spec's.

## Global Constraints

- `cleanupPeriodDays` is 365 in the host's `~/.claude/settings.json`, set by
  the human.
- Every path the host and the VMs must agree on is built from the shared
  root or `projects_dir`, never from `~`. A missing setting, or a setting
  whose path does not exist, refuses with a message naming the setting; no
  fallback to `~`.
- The archive root is `<projects_dir>/.vergil-transcripts/<org>/`; the live
  store is `<shared root>/.claude/projects/`.
- Vergil never writes a transcript's content or mtime, `archived.json` or a
  release marker, and never touches a file to postpone its cleanup. The only
  effect on a live file is deletion by the sweep: of a session it deletes,
  or of a source file whose archive copy is checked.
- No tool removes anything from the archive. An archived file is replaced
  only by a live file of which it is an exact prefix (the same transcript,
  grown since); any other difference is a failure, and both files stay.
- A session open in this box's roster, or active within the last
  `ARCHIVE_IDLE` (24 hours), is never moved or deleted as an archived-class
  session, and gets no GitHub read. A session whose transcript has no
  timestamp is never quiet: it is skipped and reported, never moved or
  deleted.
- Idle periods are constants: 24 hours for an older copy of an `adhoc-`
  name, 7 days for the newest copy of an `adhoc-` name, 7 days for an older
  copy of a reused name.
- The sweep acts only on regular files strictly below one session's tree
  (`<id>.jsonl` and `<id>/`), whose `<id>` has the UUID form; it never
  follows a symlink, and skips and reports anything else, except Claude
  Code's own `memory/` folder in a project folder, which it ignores without
  reporting and never enters. Every archive write goes through
  `real_dirs`, never through a symlinked directory. A live store that is
  absent, or not a real directory, refuses; it never reads as empty.
- `vrg-transcripts` runs only on the Mac, in a Lima VM or on the host. On a
  cloud box (`platform_env.is_cloud()`) every subcommand refuses before
  reading anything; cloud transcripts are the cloud follow-up's (task F1).
- The sweep covers every Vergil org (`trusted_authors.vergil_orgs`), or the
  orgs named with `--org`, one pass and one report section per org.
- A failure on one item never stops the sweep; it finishes the pass, then
  reports the failure list and exits 1 if the list is not empty. An
  authentication failure stops the command where it happens, with the
  report of what was done so far.
- `vrg-transcripts` may be run by an agent identity; its GitHub reads use
  the running identity. `vrg-vm` keeps refusing agents.
- Transcripts never go to GitHub. The hoshin logbook carries counts and
  sizes only; session names are shown in the hoshin session only.
- `vrg-vm session` has two verbs, `--label` and `--resume`; `--fresh` is
  gone.

## Review Focus

1. **A closed item whose sessions are open right now.** A planning issue
   closes while its `epic-create` session is still running. The sweep
   leaves the session alone, with no GitHub read, until it is not open and
   has been idle 24 hours, then moves it. Task 4b
   (`test_open_or_recent_session_untouched`). A move interrupted between
   the copy and the delete is finished by the next sweep; a source that
   changed after its copy is left in the live store. Task 4a
   (`test_move_finishes_after_interrupt`,
   `test_source_changed_after_copy_kept`).
2. **A symlink or a non-UUID `.jsonl` in a project folder.** It is skipped
   and reported, never followed, copied or deleted. Task 4b
   (`test_sweep_skips_symlink_and_non_uuid`).
3. **GitHub unreachable during the sweep.** No session of an unread item is
   archived or deleted, every other item is handled, and the exit is 1.
   Task 4b (`test_failed_read_leaves_item_untouched`).
4. **A `--label epic-implement-<N>` where `<N>` is a planning issue, a
   standing queue epic or an ad-hoc epic.** It is refused, as is
   `epic-create-<M>` for an issue outside the planning queue. Task 2a
   (`test_label_check_refuses_non_development_epic`,
   `test_label_check_refuses_issue_outside_planning`).
5. **A VM provisioned before task 1.** It has no `shared-paths.toml`;
   `vrg-transcripts` refuses, naming the file and the command that
   provisions it, never falling back to `~`. Task 1
   (`test_load_refuses_missing_vm_file`).

## Files

| Repo | File | Change | Task |
|---|---|---|---|
| vergil-tooling | `src/vergil_tooling/lib/identity.py` | global `shared_root` and `projects_dir`, with the transitional read of a per-identity `projects_dir`; ignore `session_recent_days` with a warning | 1, 3 |
| vergil-tooling | `src/vergil_tooling/lib/shared_paths.py` | create: `SharedPaths`, `load_shared_paths()` | 1 |
| vergil-tooling | `src/vergil_tooling/lib/vm_guest.py` | `inject_shared_paths` | 1 |
| vergil-tooling | `src/vergil_tooling/bin/vrg_vm.py` | use the global `projects_dir`; inject shared paths; drop `--fresh`; the list | 1, 2b, 3 |
| vergil-tooling | `src/vergil_tooling/lib/epics.py`, `src/vergil_tooling/lib/release_groups/audit.py`, `src/vergil_tooling/lib/release_groups/record.py`, `src/vergil_tooling/lib/release_groups/rules.py` | `TaskEpic.state`; `epic_kind` returns `EpicKind` with state; every caller | 2a |
| vergil-tooling | `src/vergil_tooling/lib/session.py` | label table and classes; remove the slot machinery and `filter_recent` | 2a, 2b, 3 |
| vergil-tooling | `src/vergil_tooling/bin/vrg_vm_resolve_session.py` | `--label` refusal and GitHub check; remove `--fresh`, adoption, retire-rename; in-VM list; transcript helpers that raise on a failed read | 2a, 2b, 3, 4a |
| vergil-tooling | `src/vergil_tooling/lib/session_store.py` | remove `rename`; expose transcript file facts for the sweep | 2b, 4b |
| vergil-tooling | `scripts/dev/strip-archived-markers.py`, `tests/vergil_tooling/test_strip_archived_markers.py` | delete | 2b |
| vergil-tooling | `src/vergil_tooling/lib/real_dirs.py` | create: directory walk and file writes that never pass a symlink | 4a |
| vergil-tooling | `src/vergil_tooling/lib/transcript_archive.py` | create: layout, move, manifest, listing | 4a |
| vergil-tooling | `src/vergil_tooling/lib/transcript_sweep.py` | create: classify, archive, delete, report | 4b |
| vergil-tooling | `src/vergil_tooling/bin/vrg_transcripts.py`, `pyproject.toml` | create the command and its entry point | 4b |
| vergil-tooling | tests: `test_identity.py`, `test_shared_paths.py`, `test_vm_guest.py`, `test_session.py`, `test_vrg_vm_resolve_session.py`, `test_epics.py`, `test_release_group_rules.py`, `test_session_store.py`, `test_vrg_vm.py`, `test_real_dirs.py`, `test_transcript_archive.py`, `test_transcript_sweep.py`, `test_vrg_transcripts.py` | per task | 1–4b |
| vergil-tooling | `docs/site/docs/guides/account-setup.md`, `docs/site/docs/reference/cli-tools-overview.md` | the settings; the commands | 1, 2b, 3, 4b |
| vergil-tooling | `docs/site/docs/guides/sessions-and-transcripts.md`, `docs/site/mkdocs.yml` | create: labels, classes, list, sweep, archive | 5 |
| vergil-claude-plugin | `skills/hoshin/references/daily.md`, `skills/hoshin/SKILL.md` (if it lists the checks) | the transcript sweep check | 6a |
| vergil-claude-plugin | `skills/epic-create/SKILL.md`, `skills/epic-implement/SKILL.md`, `skills/epic-retrospective/SKILL.md` | session labels | 6b |

## Delivery

| ID | Task | Repo | Kind | Group | Blocked by |
|---|---|---|---|---|---|
| H1 | Raise `cleanupPeriodDays` to 365 | vergil-tooling | deployment | - | - |
| 1 | Global shared root and `projects_dir`, provisioned into VMs | vergil-tooling | code | - | - |
| 2a | Closed label table, classes and the `--label` GitHub check | vergil-tooling | code | - | - |
| 2b | Remove `--fresh`, slot naming, legacy adoption and the store's rename | vergil-tooling | code | - | 2a |
| 3 | Session list: one row per name | vergil-tooling | code | - | 2b |
| 4a | Transcript archive library | vergil-tooling | code | - | 1, 2a |
| 4b | `vrg-transcripts`: sweep, archive, list | vergil-tooling | code | - | 4a |
| 5 | Site guide: sessions and transcripts | vergil-tooling | code | - | 3, 4b |
| D1 | Deploy: the vergil-tooling release, the new settings and the session clean-out | vergil-tooling | deployment | - | 1, 2a, 2b, 3, 4a, 4b, H1 |
| V1 | Validate: `vrg-transcripts sweep` and the list against the live store | vergil-tooling | validation | - | D1 |
| 6a | `hoshin start` runs the transcript sweep | vergil-claude-plugin | code | - | V1 |
| 6b | Session labels in `epic-create`, `epic-implement` and `epic-retrospective` | vergil-claude-plugin | code | - | D1 |
| F1 | Follow-on: transcripts on cloud boxes | .github | follow-on (no PR) | - | V1 |
| doc-review | Documentation review: vm-session-hygiene | vergil-tooling | doc review | - | 5, 6a, 6b |
| retrospective | Retrospective: vm-session-hygiene | .github | retrospective | - | doc-review, V1, F1 |

**Groups.** None. Each code task is releasable on merge: none changes an
interface another task relies on before its own merge, tasks 1 and 3 keep
the old `identities.toml` layout readable until D1 changes it, and the
vergil-tooling release that matters is gated by D1.

**Security advisories.** Nine advisories track the planning issue
(GHSA-g36q-v7vq-mw76, GHSA-vwf9-4qhm-8hh7, GHSA-99gr-f6gx-g6c9,
GHSA-wp2p-734g-9p87, GHSA-7w5p-pfww-v63f, GHSA-g2fm-3g2m-jfhr,
GHSA-m685-88vq-xc2m, GHSA-qmf4-qmjf-3923, GHSA-44pq-6c3x-g85w). `file-tasks` retargets each
from the planning issue to the tasks that implement its requirement:

| Advisory | Tasks |
|---|---|
| GHSA-g36q-v7vq-mw76 | 6a |
| GHSA-vwf9-4qhm-8hh7 | 4a |
| GHSA-99gr-f6gx-g6c9 | 4a, 4b |
| GHSA-wp2p-734g-9p87 | 4a, 4b |
| GHSA-7w5p-pfww-v63f | 1, 4a, 4b |
| GHSA-g2fm-3g2m-jfhr | 4a, 4b |
| GHSA-m685-88vq-xc2m | 4a |
| GHSA-qmf4-qmjf-3923 | 6a |
| GHSA-44pq-6c3x-g85w | 4a, 4b |

GHSA-g36q-v7vq-mw76 and GHSA-qmf4-qmjf-3923 are vergil-claude-plugin
advisories and 6a a vergil-claude-plugin task; the others are vergil-tooling advisories with
vergil-tooling tasks, so no retarget spans orgs.

**No fixture runs.** The epic changes no language support, container image,
shared CI workflow or release tooling.

**No `dev-` image validation.** No step runs against freshly published
images.

## Reset points

1. **Before D1: the vergil-tooling release and the human's set-up.** Once
   tasks 1, 2a, 2b, 3, 4a and 4b have merged and H1 is closed, the human
   first checks that every identity in `~/.config/vergil/identities.toml`
   that sets `projects_dir` gives the same value (task 1's load refuses
   identities that disagree, which would stop every `vrg-vm` command until
   D1), then cuts the release, which installs the new tooling on the host
   and every running VM:

   ```bash
   cd ~/dev/projects/vergil-project/vergil-tooling
   vrg-release
   ```

   Then the human runs D1's human-run steps: edit `identities.toml`,
   provision the VMs, and clear out the old sessions. D1 checks the release
   records and the provisioned file; V1 then runs.

2. **H1, at any time before D1.** The human edits the host's
   `~/.claude/settings.json`. H1 blocks nothing but D1, so the run can take
   it whenever it is reached.

The vergil-claude-plugin release that ships 6a and 6b is needed by no later
task of this epic, so it is not a reset point: the human cuts it on the
usual cadence and runs `/reload-plugins` in the sessions that use it.

---

### Task H1: Raise `cleanupPeriodDays` to 365 (deployment)

- **Intro:** Claude Code deletes transcripts older than `cleanupPeriodDays`
  (30 by default). Raising it to 365 on the host governs every VM, since
  `vrg-vm` copies the host's `settings.json` into each VM on every session
  launch (spec 7.0, finding 3).
- **Preconditions:** none.
- **Human-run steps:** in the host's `~/.claude/settings.json`, set
  `"cleanupPeriodDays": 365` at the top level, then start a new
  `vrg-vm session` (which copies the file into the VM).
- **Procedure:** in the VM session, run
  `jq '.cleanupPeriodDays' ~/.claude/settings.json`.
- **Acceptance:** the command prints `365`.

### Task 1: Global shared root and `projects_dir`, provisioned into VMs

**Files:**

- Create: `src/vergil_tooling/lib/shared_paths.py`
- Modify: `src/vergil_tooling/lib/identity.py`, `src/vergil_tooling/lib/vm_guest.py`,
  `src/vergil_tooling/bin/vrg_vm.py` (every `identity.projects_dir` read is
  there; `lib/vm_cloud.py` and `lib/lima.py` take the value as a
  parameter), `docs/site/docs/guides/account-setup.md`
- Test: `tests/vergil_tooling/test_shared_paths.py`, `test_identity.py`,
  `test_vm_guest.py`, `test_vrg_vm.py`

**Interfaces:**

- Produces:
  - `IdentityConfig.shared_root: str | None` and `IdentityConfig.projects_dir: str`
    (both absolute after `~` expansion at load; `Identity.projects_dir`
    stays only as the transitional read below)
  - `@dataclass(frozen=True) class SharedPaths: shared_root: Path | None; projects_dir: Path`
    with properties `live_store: Path` (`shared_root / ".claude" / "projects"`;
    raises `SharedPathsError` naming `shared_root` when it is not set) and
    `archive_root: Path` (`projects_dir / ".vergil-transcripts"`)
  - `class SharedPathsError(Exception)`
  - `load_shared_paths() -> SharedPaths`
  - `VM_FILE_NAME = "shared-paths.toml"`
  - `vm_guest.inject_shared_paths(transport: Transport, shared_root: str, projects_dir: str) -> None`

Decisions:

- `identities.toml` gains top-level `shared_root` (the host's home
  directory, for example `/Users/<user>`) and `projects_dir`.
- **Both layouts are read during the transition** (the builder's call,
  spec 9). Every vergil-tooling release is installed as soon as it is cut,
  days before D1's configuration edit, and the release before this task
  cannot read the new layout, so no single `identities.toml` would work
  with both if the old one were refused. So:
  - `projects_dir` is the top-level value; with none, it is the
    per-identity `projects_dir`, which every identity that sets one must
    give the same value. Two identities that disagree, or a per-identity
    value that differs from the top-level one, refuse at load, naming the
    identities and the top-level setting. With neither, load keeps `""`,
    as today, and the refusal stays where it is today: `vrg-vm`'s own
    check, and `load_shared_paths` below. So `load_config`'s other caller,
    `lib/conan_token.py`, sees no new refusal but that of identities that
    disagree.
  - `shared_root` is optional at load. Only what uses it refuses without
    it: `SharedPaths.live_store`, and so `vrg-transcripts`. No path is
    built from `~` in its place.
  - Removing the transitional read is
    vergil-project/vergil-tooling#5640, an ad-hoc task started once D1
    has closed.
  - The refusal of identities that disagree stays strict. Before the
    release, the human checks that the identities agree (reset point 1).
- `load_shared_paths()` reads `~/.config/vergil/shared-paths.toml` if it
  exists (a VM), else the host's `identities.toml`, the same order as
  `trusted_authors.load_trusted_authors()`. On the host it resolves
  `projects_dir` through `IdentityConfig`, so the transitional
  per-identity read above applies to it unchanged; it never reads the
  top-level key alone. It refuses (raises
  `SharedPathsError`) when neither file exists, `projects_dir` is missing,
  or a configured directory does not exist. The message names the file and,
  for a VM, the human's command that provisions it: `vrg-vm update --all`.
- `inject_shared_paths` writes the file with `atomic_write_cmd` (mode 600),
  holding `projects_dir = "<path>"`, `shared_root = "<path>"` when it is
  set, and a header comment naming its source. It is called at every site
  that calls `inject_trusted_authors` (create, start, rebuild, update and
  the cloud paths), **and at every session launch**, beside
  `copy_claude_config` in `_cmd_session` and `_cloud_session`, before
  Claude starts. So a running VM gets the file on its next session launch
  once the release is installed, with no restart or `vrg-vm update`, and
  `vrg-transcripts` (task 4b) never meets a running VM without it. With no
  `shared_root` set, `vrg-vm` prints a warning naming the setting and goes
  on.

- [ ] **Step 1: Write the failing tests.**
  - `test_identity.py::test_global_paths_loaded`: top-level `shared_root =
    "~"` and `projects_dir = "~/dev/projects"` load as absolute paths.
  - `test_identity.py::test_old_layout_still_loads`: a per-identity
    `projects_dir` and no top-level settings load, giving that
    `projects_dir` and no `shared_root`.
  - `test_identity.py::test_disagreeing_projects_dir_refused`: two
    identities with different values, and a per-identity value that differs
    from the top-level one, each exit with a message naming the identities
    and the top-level setting.
  - `test_identity.py::test_missing_projects_dir_loads_empty`: with no
    `projects_dir` anywhere, load gives `""` and does not raise;
    `test_vrg_vm.py::test_missing_projects_dir_refused`: `vrg-vm` then
    refuses, as today.
  - `test_shared_paths.py::test_load_prefers_vm_file`,
    `test_load_falls_back_to_host_config`,
    `test_load_refuses_missing_vm_file` (no VM file and no host config:
    `SharedPathsError` naming `vrg-vm update --all`),
    `test_load_refuses_absent_directory`, `test_live_store_and_archive_root`,
    `test_live_store_refuses_without_shared_root`.
  - `test_vm_guest.py::test_inject_shared_paths_without_shared_root`: the
    file holds `projects_dir` only.
  - `test_vm_guest.py::test_inject_shared_paths_writes_file`.
  - `test_vrg_vm.py::test_shared_paths_injected_with_trusted_authors`: each
    lifecycle path that injects the trusted authors injects the shared
    paths.
  - `test_vrg_vm.py::test_session_launch_injects_shared_paths`: a session
    launch (`_cmd_session`, `_cloud_session`) writes the file before
    Claude starts.
  - `test_shared_paths.py::test_host_load_old_layout`: with only a
    per-identity `projects_dir` in `identities.toml`, `load_shared_paths()`
    on the host gives that path.
- [ ] **Step 2: Run them and see them fail.**
  `vrg-container-run -- pytest tests/vergil_tooling/test_shared_paths.py tests/vergil_tooling/test_identity.py tests/vergil_tooling/test_vm_guest.py tests/vergil_tooling/test_vrg_vm.py -q`.
- [ ] **Step 3: Implement** the interfaces and decisions above; switch each
  `identity.projects_dir` use to `config.projects_dir`; document both
  settings in `account-setup.md`'s `identities.toml` part.
- [ ] **Step 4: Run them and see them pass.** Then `vrg-container-run --
  vrg-validate` passes.
- [ ] **Step 5: Commit** with `vrg-commit --type feat --scope vrg-vm`.

### Task 2a: Closed label table, classes and the `--label` GitHub check

**Files:**

- Modify: `src/vergil_tooling/lib/session.py`,
  `src/vergil_tooling/bin/vrg_vm_resolve_session.py`,
  `src/vergil_tooling/bin/vrg_vm.py` (the `--label` help text),
  `src/vergil_tooling/lib/epics.py`,
  `src/vergil_tooling/lib/release_groups/audit.py`,
  `src/vergil_tooling/lib/release_groups/record.py` and
  `src/vergil_tooling/lib/release_groups/rules.py` (the `epic_kind`
  callers)
- Test: `tests/vergil_tooling/test_session.py`,
  `tests/vergil_tooling/test_vrg_vm_resolve_session.py`,
  `tests/vergil_tooling/test_epics.py`,
  `tests/vergil_tooling/test_release_group_rules.py`, and every test that
  builds a `TaskEpic` or unpacks or stubs `epic_kind`

**Interfaces:**

- Produces:
  - `LabelClass = Literal["archived", "temporary", "reused"]`
  - `@dataclass(frozen=True) class LabelSpec: label: str; cls: LabelClass; kind: Literal["epic-create", "epic-implement", "adhoc", "reused"]; number: int | None`
  - `classify_label(label: str) -> LabelSpec | None` (`None` for a label
    outside the table)
  - `validate_label(label: str) -> LabelSpec` (raises `ValueError` for a
    structural fault or a label outside the table; replaces the warning
    list)
  - `parse_session_name(name: str) -> tuple[str, str, str | None] | None`
    (label, workspace, instance)
  - `check_label_issue(spec: LabelSpec, org: str) -> None` in the resolver,
    raising `LabelRefusedError(Exception)`
  - `epics.TaskEpic.state: str`, a **required** field, the task's own
    `"OPEN"` or `"CLOSED"`
  - `@dataclass(frozen=True) class epics.EpicKind: head: IssueRef; kind: str; state: str`,
    `state` being the read issue's own (not the head's), and
    `epics.epic_kind(epic: IssueRef) -> EpicKind` in place of the
    `(head, kind)` tuple

Decisions:

- The table, matched in this order: `epic-implement-adhoc` → reused;
  `^epic-create-(\d+)(-[a-z0-9-]+)?$` → archived, `epic-create`;
  `^epic-implement-(\d+)(-[a-z0-9-]+)?$` → archived, `epic-implement`;
  `^adhoc-[a-z0-9-]+$` → temporary; exactly `epic-review-intake`,
  `epic-review-planning`, `epic-review-deferred`, `epic-review-operations`,
  `hoshin-kanri` → reused. Any other label, including `epic-create-x` and
  `epic-implement-x`, is `None`.
- **State travels with the kind.** `task_epic` adds `state` to the issue
  node of the query it already runs (`_PARENT_WITH_LABELS_QUERY`), and
  `epic_kind` reads `--json labels,state` in the labels read it already
  makes, so kind and state come from one read, with no extra call.
  `TaskEpic.state` has no default: every constructor, in source and tests,
  passes it, so a missed one fails loudly instead of reading as `None`.
  Every caller of `epic_kind` in `release_groups` takes `.head` and
  `.kind`: the three in `audit.py` and `record.py`, and the two in
  `rules.py` (lines 175 and 327) that reach it through
  `partial(_in_org, …, epics.epic_kind)`, which a search for `epic_kind(`
  does not find. The tuple stub in `test_release_group_rules.py` becomes
  an `EpicKind`.
- `check_label_issue`, for the archived kinds only, makes one
  classification read in `<org>/.github`: for `epic-create`,
  `epics.task_epic(ref)` must give kind `planning` and `state` `OPEN`; for
  `epic-implement`, `epics.epic_kind(ref)` must give `development`
  (`epics.DEVELOPMENT_KIND`) and `state` `OPEN`. Any read failure refuses
  the label, with the error. `org` is the workspace's first path
  segment.
- The resolver's `--label` path calls `validate_label` then
  `check_label_issue` before reserving the name; a refusal prints the reason
  and exits 1 without launching Claude.

- [ ] **Step 1: Write the failing tests.**
  - `test_session.py::test_classify_label_table`: one case per table row,
    plus `epic-create-12-foo` (number 12), `epic-implement-adhoc` (reused,
    not archived), `epic-implement-x` (`None`), `epic-1467-trusted` (`None`),
    `adhoc-intake` (temporary).
  - `test_session.py::test_validate_label_refuses_off_table`.
  - `test_session.py::test_parse_session_name`: two and three fields;
    a slot-style name gives `None` for a label outside the table only at
    classification, not here.
  - `test_vrg_vm_resolve_session.py::test_label_check_refuses_non_development_epic`:
    `epic_kind` giving `planning`, `intake`, `deferred` and `ad-hoc` each
    refuses `epic-implement-<N>`; a closed development epic refuses.
  - `test_label_check_refuses_issue_outside_planning`: `task_epic` kind
    `intake` refuses `epic-create-<M>`; a closed planning issue refuses.
  - `test_label_check_read_failure_refuses`.
  - `test_epics.py::test_task_epic_carries_state` and
    `test_epic_kind_carries_state`: an open and a closed issue each give
    their state from the same read as the kind; for a continuation,
    `EpicKind.state` is the read issue's, not the head's.
  - `test_label_refused_launches_nothing`: no reservation and no exec.
  - `test_release_group_rules.py::test_rules_use_epic_kind_fields`: the
    two `rules.py` reads, given a real `EpicKind`, take its head and kind.
- [ ] **Step 2: Run them and see them fail.**
  `vrg-container-run -- pytest tests/vergil_tooling/test_session.py tests/vergil_tooling/test_vrg_vm_resolve_session.py tests/vergil_tooling/test_epics.py tests/vergil_tooling/test_release_group_rules.py -q`.
- [ ] **Step 3: Implement** the interfaces and decisions above; update the
  `--label` help text in `vrg_vm.py` to name the table.
- [ ] **Step 4: Run them and see them pass.** Then `vrg-container-run --
  vrg-validate` passes.
- [ ] **Step 5: Commit** with `vrg-commit --type feat --scope session`.

### Task 2b: Remove `--fresh`, slot naming, legacy adoption and the store's rename

**Files:**

- Modify: `src/vergil_tooling/bin/vrg_vm.py`,
  `src/vergil_tooling/bin/vrg_vm_resolve_session.py`,
  `src/vergil_tooling/lib/session.py`,
  `src/vergil_tooling/lib/session_store.py`,
  `docs/site/docs/reference/cli-tools-overview.md`
- Delete: `scripts/dev/strip-archived-markers.py`,
  `tests/vergil_tooling/test_strip_archived_markers.py`
- Test: `test_vrg_vm.py`, `test_vrg_vm_resolve_session.py`,
  `test_session.py`, `test_session_store.py`

Removals (spec 7.1):

- `--fresh` from `vrg-vm session` and the resolver, with its mutual
  exclusion checks.
- The slot machinery in `session.py`: `SLOT_MIN`, `SLOT_MAX`, `make_name`,
  `parse_name`, `Slot`, `SessionRow`, `build_slots`, `list_rows`,
  `select`, `select_by_name`, `plan_session` and their helpers, and the
  `Decision` types used only by them. The resolver's `--identity` argument
  goes if nothing else reads it.
- In the resolver: `adopt_legacy`, `_legacy_name`, the legacy branch of
  `_resume_by_name` and `_compose_resume_name`, `retired_name`,
  `plan_fresh`, `_resolve_fresh`, and `_execute`'s `Refuse` branch. A
  `--resume` of a two-field name with `--name` given resolves only the
  three-field name.
- **The `--label` launch stays.** `_resolve_label` still launches through
  `_execute(Create(name), …)`: `_execute` keeps its `Create` path (or is
  replaced by an inlined exec of `--session-id <id> -n <name>`), and
  `Create` stays with it. It is not one of "the `Decision` types used only
  by them".
- `SessionStore.rename` and `ScrapeStore.rename`.
- After this task, `vrg-git grep -n "custom-title" src` finds only reads.

- [ ] **Step 1: Write the failing tests.**
  - `test_vrg_vm.py::test_fresh_flag_rejected`: `vrg-vm session <ws>
    --fresh` is a usage error.
  - `test_vrg_vm_resolve_session.py::test_resume_does_not_adopt_legacy`: a
    two-field session and `--resume <label> --name cloud` gives "no
    session" and writes nothing to any transcript.
  - `test_session_store.py::test_store_has_no_rename`.
- [ ] **Step 2: Run them and see them fail.**
- [ ] **Step 3: Remove** the code above, its tests and the script; update
  `cli-tools-overview.md`'s `vrg-vm session` entry to the two verbs.
- [ ] **Step 4: Run them and see them pass.** Then `vrg-container-run --
  vrg-validate` passes.
- [ ] **Step 5: Commit** with `vrg-commit --type refactor --scope session`.

### Task 3: Session list: one row per name

**Files:**

- Modify: `src/vergil_tooling/bin/vrg_vm.py` (`_list_sessions`),
  `src/vergil_tooling/bin/vrg_vm_resolve_session.py` (`_list_and_guide`),
  `src/vergil_tooling/lib/session.py`, `src/vergil_tooling/lib/identity.py`,
  `docs/site/docs/reference/cli-tools-overview.md`
- Test: `test_session.py`, `test_vrg_vm.py`,
  `test_vrg_vm_resolve_session.py`, `test_identity.py`

**Interfaces:**

- Produces: `@dataclass(frozen=True) class NameGroup: name: str; newest: SessionInfo; earlier: int`
  and `group_by_name(rows: Iterable[SessionInfo]) -> list[NameGroup]`
  in `session.py`.

Decisions:

- One row per name: the newest session (live first, then by
  `last_active`), its state, age, the first 8 characters of its session ID,
  and `(+<k> earlier)` when `k > 0`. Unnamed live sessions are listed one
  per row. A legend line under the table: `* = a session open now`
  (in-VM list) and the same meaning stated for the `STATE` column (host
  list).
- `--all` lists every session, one row each, ungrouped.
- The list reads only the live store. An archived session has been moved
  out of it (spec 7.4), so nothing is hidden and the list reads no archive.
- `session_recent_days` is removed from `identities.toml` handling and
  `filter_recent` is deleted. A value left in the file is ignored with a
  warning naming it as removed, for the reason task 1 keeps the old layout
  readable; vergil-project/vergil-tooling#5640 turns the warning into a
  refusal.

- [ ] **Step 1: Write the failing tests.**
  - `test_session.py::test_group_by_name`: three sessions of one name give
    one group with the newest and `earlier` 2; a live older session is the
    newest.
  - `test_vrg_vm.py::test_list_one_row_per_name_with_id_and_count`.
  - `test_vrg_vm.py::test_list_all_is_ungrouped`.
  - `test_vrg_vm.py::test_list_shows_old_idle_names`: a name idle for 60
    days is listed.
  - `test_vrg_vm_resolve_session.py::test_in_vm_list_groups_and_legend`.
  - `test_identity.py::test_session_recent_days_ignored_with_warning`.
- [ ] **Step 2: Run them and see them fail.**
- [ ] **Step 3: Implement**, and update `cli-tools-overview.md`.
- [ ] **Step 4: Run them and see them pass.** Then `vrg-container-run --
  vrg-validate` passes.
- [ ] **Step 5: Commit** with `vrg-commit --type feat --scope vrg-vm`.

### Task 4a: Transcript archive library

**Files:**

- Create: `src/vergil_tooling/lib/real_dirs.py`,
  `src/vergil_tooling/lib/transcript_archive.py`
- Modify: `src/vergil_tooling/lib/session_store.py`,
  `src/vergil_tooling/bin/vrg_vm_resolve_session.py` (the transcript
  helpers `name_by_session`, `_last_activity` and `_last_session_name`
  live there today)
- Test: `tests/vergil_tooling/test_real_dirs.py`,
  `tests/vergil_tooling/test_transcript_archive.py`,
  `tests/vergil_tooling/test_session_store.py`,
  `tests/vergil_tooling/test_vrg_vm_resolve_session.py`

**Interfaces:**

- Consumes: `shared_paths.SharedPaths` (task 1); `session.parse_session_name`
  (task 2a).
- Produces:
  - In `real_dirs.py`, a reusable helper for any tool that writes below a
    root another party can write to:
    `class RealDirError(OSError)`;
    `open_real_dir(root: Path, relative: PurePosixPath, *, create: bool) -> int`
    (a directory descriptor);
    `write_file_atomic(dir_fd: int, name: str, data_source: BinaryIO) -> str`
    (returns the sha256 of the bytes written).
  - `ArchiveTarget = tuple[str, str]`: the item directory and the part,
    `("epic-<N>", "create")` or `("epic-<N>", "implement")`
  - `@dataclass(frozen=True) class SessionTree: session_id: str; name: str; project_dir: Path; files: tuple[Path, ...]; first_ts: float | None; last_ts: float | None`
    (built by the seam; `files` the regular files of `<id>.jsonl` and
    `<id>/`, relative to `project_dir`)
  - `session_store.session_trees(live_store: Path) -> tuple[list[SessionTree], list[Skip]]`
    and `@dataclass(frozen=True) class Skip: path: Path; reason: str`
  - `@dataclass(frozen=True) class MoveResult: files: int; bytes: int`
  - `class SourceChangedError(OSError)`
  - `class ArchiveConflictError(OSError)`: an archived file that is not a
    prefix of its live source
  - `move_session(paths: SharedPaths, org: str, target: ArchiveTarget, tree: SessionTree) -> MoveResult`
  - `list_archive(paths: SharedPaths, org: str) -> list[ArchivedItem]` with
    `@dataclass(frozen=True) class ArchivedItem: item: str; sessions: int; bytes: int`
  - `MANIFESTS_DIR = "manifests"`

Decisions:

- Layout: `<archive_root>/<org>/<item>/<part>/<project-dir-name>/<relative file path>`,
  each file plain, as in the live store, and
  `<archive_root>/<org>/<item>/manifests/<id>.json`, one per session.
  Sessions reach an item in separate moves, often months apart, so no move
  reads, merges or rewrites another session's manifest.
- **Manifest** (format the builder's call within this), one file per
  session: a `coverage` string stating that only the host's shared store is
  covered, not sessions on other boxes; the session's `id`, `name`, `part`,
  `first_ts` and `last_ts`; and `files`, the list of relative paths with
  each file's size.
- **The move** (spec 7.4), for one session:
  1. For each file, open the source with `O_NOFOLLOW`, relative to its
     directory's descriptor (below), `fstat` it and
     record its size and mtime **before** reading; copy it through
     `write_file_atomic`, which hashes the bytes it writes; then read the
     written file back and check its sha256 against those bytes. A
     destination that already holds a file whose sha256 equals the
     source's is left as it is (a re-run after an interrupted move). A
     destination that differs is replaced by the checked copy only when it
     is an exact prefix of the source: the sha256 of the source's first
     `len(destination)` bytes equals the destination's (the same
     transcript, grown since). Any other destination raises
     `ArchiveConflictError`, and both files are left as they are.
  2. Once every file's copy is checked, write the session's manifest,
     `manifests/<id>.json`, the same way, replacing only its own.
  3. Delete the sources: the files under `<id>/` first, then the `<id>/`
     directories bottom-up when empty, and `<id>.jsonl` **last**. Before
     each unlink, `lstat` the source again: if its size or mtime differs
     from what step 1 recorded, it is left in place and the move raises
     `SourceChangedError`, so the next sweep copies it again.
  A move that stops partway leaves the session's `<id>.jsonl` in the live
  store, so the next sweep finds it and finishes the move.
- **Writes never pass a symlinked directory** (spec 7.4). `open_real_dir`
  opens `root` with `O_DIRECTORY | O_NOFOLLOW`, refusing a root that is a
  symlink, then opens each component of `relative` relative to its parent
  descriptor the same way, creating a missing one with `mkdirat`, mode
  700, before opening it. `relative` may hold no `..`, absolute part or
  empty component. Any symlink or non-directory on the way raises
  `RealDirError`. `write_file_atomic` creates a temporary name in `dir_fd`
  with `O_CREAT | O_EXCL | O_NOFOLLOW`, writes and fsyncs it, then renames
  it into place within `dir_fd`. Every archive write, files and manifest
  alike, goes through these, with `root` the `projects_dir` and `relative`
  starting `.vergil-transcripts/<org>/`, so an absent archive root is
  created by the same `mkdirat` path under the same checks, and a
  symlinked archive root raises `RealDirError`.
- **Reads and deletes never pass a symlinked directory either** (spec
  7.3). The live side is walked with descriptors too: `open_real_dir(…,
  create=False)` opens `live_store`, the project folder, `<id>/` and each
  folder below it, each relative to its parent with `O_DIRECTORY |
  O_NOFOLLOW`. Every file is opened, `lstat`ed (`follow_symlinks=False`),
  unlinked and every directory removed through its parent's descriptor
  (`dir_fd=`), never through a whole path. This holds in `session_trees`,
  in the move above, and in task 4b's delete. A directory swapped for a
  symlink after the tree was listed raises `RealDirError`, which is that
  item's failure; nothing outside the tree is read or deleted.
- `session_trees` is the only new transcript reader, and lives in the
  seam. A `.jsonl` whose stem is not a UUID, a symlink anywhere, any
  non-regular file, and an `<id>/` folder with no `<id>.jsonl` beside it
  are each a `Skip`. A `memory/` directory directly in a project folder is
  Claude Code's own and is ignored: not entered, not followed and not a
  `Skip`; any other unknown entry is still a `Skip`. Every resolved path is
  checked to lie strictly below its session's tree. The walk starts at
  `SharedPaths.live_store`, never at `~/.claude/projects` (a symlink inside
  a VM); a `live_store` that is itself a symlink, or absent, or not a
  directory, raises `SharedPathsError` and refuses the whole read, never
  reading as an empty store. Names and timestamps come from the seam's
  existing helpers (`name_by_session`, `_last_activity`,
  `_last_session_name`), moved or shared as needed so that no other module
  parses a transcript. The versions `session_trees` uses raise `OSError` on
  a failed read instead of returning `None`; `last_ts` is `None` only for
  a transcript that was read and holds no timestamped line.
- `list_archive` reads every session manifest under `<archive_root>/<org>/`
  and adds them up per item; an absent `<archive_root>/<org>` gives an
  empty list. An unreadable or malformed manifest raises.

- [ ] **Step 1: Write the failing tests** (on a temporary tree):
  - `test_real_dirs.py::test_refuses_symlinked_components`: a symlinked
    root, a symlinked item folder and a symlinked part folder each raise
    `RealDirError`, and nothing is written outside the root.
  - `test_transcript_archive.py::test_first_move_creates_archive_root`: with
    no `.vergil-transcripts` under `projects_dir`, the first move creates
    it as a real directory, mode 700, and the session lands below it; a
    `.vergil-transcripts` that is a symlink raises `RealDirError` and
    nothing is written.
  - `test_real_dirs.py::test_refuses_dot_dot_and_absolute`.
  - `test_real_dirs.py::test_creates_missing_dirs_and_writes_atomically`.
  - `test_move_session_plain_tree`: a session with a `.jsonl` and a
    subagent transcript under `<id>/` gives both files, byte-identical, at
    their relative paths in the archive, and neither source remains.
  - `test_manifest_records_session`: ID, name, part, timestamps, files and
    sizes, and the `coverage` statement.
  - `test_second_session_into_existing_item`: a second session moved into
    an item that already holds one leaves the first session's manifest
    unchanged, and `list_archive` counts both.
  - `test_move_replaces_prefix_only`: an archived copy that is a prefix of
    a grown source is replaced; a shorter, different source raises
    `ArchiveConflictError`, the longer archived copy is unchanged and the
    source stays in the live store.
  - `test_jsonl_deleted_last`: an unlink failure under `<id>/` leaves
    `<id>.jsonl` in place.
  - `test_move_finishes_after_interrupt`: with every file already copied
    and the sources still present, a second move checks the copies and
    deletes the sources.
  - `test_source_changed_after_copy_kept`: a source that grows between its
    copy and its delete stays in the live store and the move raises
    `SourceChangedError`; the next move copies the grown file.
  - `test_archive_never_removes`: no move removes a file from the archive.
  - `test_move_swapped_dir_not_followed`: a folder under `<id>/` replaced
    by a symlink to a directory outside the tree, after `session_trees`
    listed the tree, makes the move raise `RealDirError`; nothing outside
    the tree is read, copied or deleted.
  - `test_session_trees_skips`: a symlinked `.jsonl`, a symlink inside
    `<id>/`, a FIFO, `notes.jsonl`, `..jsonl` and an `<id>/` with no
    `<id>.jsonl` are each a `Skip`, never in `files`, and nothing outside
    the tree is read.
  - `test_session_trees_from_real_live_store`: with a home-directory
    `.claude/projects` symlinked to the live store, as in a VM,
    `session_trees(live_store)` lists the sessions; a `live_store` that is
    itself a symlink, or absent, raises `SharedPathsError`.
  - `test_session_trees_ignores_memory`: a `memory/` folder in a project
    folder is neither listed nor a `Skip`, and nothing in it is read; an
    unknown folder beside it is a `Skip`.
  - `test_session_trees_timestamps`: a transcript with no timestamped line
    gives `last_ts` `None`; an unreadable transcript raises `OSError`.
  - `test_list_archive`: items, session counts and sizes from two
    manifests; empty for an absent org directory; a malformed manifest
    raises.
- [ ] **Step 2: Run them and see them fail.**
  `vrg-container-run -- pytest tests/vergil_tooling/test_real_dirs.py tests/vergil_tooling/test_transcript_archive.py tests/vergil_tooling/test_session_store.py tests/vergil_tooling/test_vrg_vm_resolve_session.py -q`.
- [ ] **Step 3: Implement** the interfaces and decisions above.
- [ ] **Step 4: Run them and see them pass.** Then `vrg-container-run --
  vrg-validate` passes.
- [ ] **Step 5: Commit** with `vrg-commit --type feat --scope transcripts`.

### Task 4b: `vrg-transcripts`: sweep, archive, list

**Files:**

- Create: `src/vergil_tooling/lib/transcript_sweep.py`,
  `src/vergil_tooling/bin/vrg_transcripts.py`
- Modify: `pyproject.toml` (`vrg-transcripts =
  "vergil_tooling.bin.vrg_transcripts:main"`),
  `docs/site/docs/reference/cli-tools-overview.md`
- Test: `tests/vergil_tooling/test_transcript_sweep.py`,
  `tests/vergil_tooling/test_vrg_transcripts.py`

**Interfaces:**

- Consumes: `session_store.session_trees`, `transcript_archive.*` (4a),
  `session.classify_label`, `session.parse_session_name` (2a),
  `shared_paths.load_shared_paths` (1), `epics.task_epic` and
  `epics.epic_kind` with their `state` (2a), `trust.read_issue`,
  `trusted_authors.vergil_orgs`, `github.run_tolerating`,
  `github.is_http_404`, `platform_env.is_cloud`.
- Produces:
  - `ARCHIVE_IDLE = timedelta(hours=24)`,
    `ADHOC_OLDER_IDLE = timedelta(hours=24)`, `ADHOC_NEWEST_IDLE = timedelta(days=7)`,
    `REUSED_OLDER_IDLE = timedelta(days=7)`
  - `@dataclass(frozen=True) class SweepReport: archived: dict[str, tuple[int, int]]; deleted: int; off_convention: list[str]; skipped: list[Skip]; failures: list[str]; stopped: str | None`
    (`archived` item to session count and bytes; `stopped` the
    authentication error that stopped the pass, or `None`)
  - `class SweepStopped(Exception)` carrying the partial `SweepReport`
  - `sweep(paths: SharedPaths, org: str, *, now: datetime, open_ids: set[str]) -> SweepReport`
    (one org's pass)
  - CLI: `vrg-transcripts sweep [--org <org>]... [--json]`,
    `vrg-transcripts archive <ref>`,
    `vrg-transcripts list [--org <org>]... [--json]`

Decisions:

- **Mac only.** Every subcommand first checks `platform_env.is_cloud()`;
  on a cloud box it prints that `vrg-transcripts` runs only on the Mac host
  and its Lima VMs, and that cloud transcripts are not swept or archived
  yet, then exits 1 before reading anything.
- **Orgs:** `sweep` and `list` cover each org named with `--org`, or, with
  none named, every org `trusted_authors.vergil_orgs(authors)` lists, from
  the trusted authors loaded at the start. `sweep` runs one `sweep()` pass
  per org, in that order, and reports one section per org; the exit is 1 if
  any org's pass has a failure. An authentication stop ends the whole
  command, with the report of every pass so far. `archive <ref>` takes the
  org from the ref.
- **Scope**, within one org's pass: the sessions are the trees whose
  **project folder** is the Claude Code
  project-folder name of a workspace directory under
  `<projects_dir>/<org>/`: list those directories, derive each one's
  folder name with the seam's helper, and compare names exactly, never by
  prefix. Sessions normally run in `<org>/.github` (spec 7.1), so in
  practice that is the folder that matters; every other repo workspace
  under the org is covered the same way. The session's name plays no
  part in scope, so a name with no
  workspace field (`/rename foo`) is still in scope and reported as
  off-convention. `open_ids` comes from this box's roster through the
  seam.
- **Quiet first** (spec 7.3 step 1). A session of the archived class that
  is in `open_ids`, or whose `last_ts` is newer than `now` minus
  `ARCHIVE_IDLE`, is left untouched and not counted anywhere. A number
  whose sessions are all in that state gets no GitHub read. A session of
  any class whose `last_ts` is `None` (a transcript with no timestamp) is
  never quiet or idle: it is left untouched, never moved or deleted, and
  reported as a `Skip` with that reason.
- **Classify** (spec 7.3 step 2), for each number with a quiet session:
  1. **The status read.** `gh api -i repos/<org>/.github/issues/<n>`
     through `github.run_tolerating(…, is_answer=github.is_http_404)`, its
     status taken from the response's status line. HTTP 404 is a definite
     not-found and makes the number off-convention: `<org>/.github` is
     public, so a 404 there means the issue does not exist, not that it
     cannot be read. Any other error is a failure (below).
  2. `epic-create-<M>`: `epics.task_epic(ref)` gives the kind and
     `TaskEpic.state` (2a); the status read's body gives `state_reason`.
     Closed: the latest trusted comment carrying a
     `Planned as <owner>/.github#<N>` line, read with `trust.read_issue`,
     names the epic. If `<owner>` is the swept org (compared without
     regard to case) and `epics.epic_kind(<owner>/.github#<N>)` gives
     `development`, the sessions are moved to `(epic-<N>, create)`; any
     other owner, or any other kind, is off-convention, since nothing ever
     removes a misfiled session from the archive. With no such line, a `state_reason`
     of `not_planned` deletes them, and any other reason is
     off-convention. Open with kind `planning`: kept. Open with kind
     `deferred`, `intake` or `ad-hoc`: deleted. Open with any kind but
     `planning`, `deferred`, `intake` and `ad-hoc` (among them `none`,
     `not-epic`, `archive`, `development`, `proxy`, `hoshin` and
     `operations`): off-convention.
  3. `epic-implement-<N>`: `epics.epic_kind(ref)` must give `development`,
     open or closed; open is kept, closed is moved to
     `(epic-<N>, implement)`. Any other kind is off-convention.

  A name whose label is outside the table, or that does not parse, is
  off-convention.
- **Delete** (spec 7.3 step 3): the quiet `epic-create` sessions step 2
  deletes, and every `adhoc-` or reused session not in `open_ids` whose
  `last_ts` is older than `now` minus its period. The files under `<id>/`
  go first, then the `<id>/` directories bottom-up when empty, and
  `<id>.jsonl` last, so a delete stopped partway leaves a tree the next
  sweep still finds. Every unlink and `rmdir` goes through its parent's
  descriptor, as task 4a's walk does, never through a whole path. The
  newest copy of a reused name is never deleted.
- **Failures:** a read that raises (`github.GitHubAPIError`,
  `trust.TrustReadError`, `epics.EpicRefusalError`, and the chain helpers'
  `RuntimeError` for chain drift and `epics.AmbiguousEpicCategoryError`, a
  `ValueError`), or a transcript read, move or delete that raises `OSError`
  (with `RealDirError`, `SourceChangedError` and `ArchiveConflictError`),
  adds a line naming the item and
  the error, and the item's sessions are left as they are: a failed read
  never deletes. These are the exceptions named, not a catch-all: any other
  exception is a defect and stops the command.
- **Authentication stops the command where it happens.** There is no
  check before the first read. `github.MissingGitHubTokenError`, caught
  ahead of `GitHubAPIError`, of which it is a subclass, and the minting
  errors `AppAuthError`, `NoInstallationError`, `NoTargetOrgError` and
  `gh_version.GhVersionError` are never one item's failure: the sweep
  raises `SweepStopped` with the report of what the pass has done so far
  and the error in `stopped`. The CLI prints that report, names the error
  once and exits 1. What the pass did before the stop stands: every step is
  idempotent, and the next sweep goes on from there.
- `SharedPathsError` and a failure to load the trusted authors stop the
  command before any change.
- **Trusted authors are loaded once,** with
  `trusted_authors.load_trusted_authors()` at the start of the sweep, before
  any change, and passed to every `trust.read_issue` call as `authors=`, so
  no read loads them lazily partway through the pass.
- **Output:** text, or `--json` with the `SweepReport` fields. Exit 0 with
  no failures and no stop, 1 otherwise; the report is always printed.
  Session names appear in the output (it is the operator's terminal); the
  hoshin step keeps them out of the logbook.
- `archive <ref>` refuses an open item and a closed planning issue with no
  `Planned as` line, and moves the quiet sessions of one closed epic, or of
  one closed planning issue that became an epic, as the sweep would. `list`
  prints `list_archive`.
- Nothing in `vrg-transcripts` checks the identity mode: an agent may run
  it.

- [ ] **Step 1: Write the failing tests** (temporary trees, GitHub reads
  patched):
  - `test_open_or_recent_session_untouched`: a closed epic's session in
    `open_ids`, and one active 23 hours ago, are neither moved nor deleted,
    and their number gets no GitHub read; at 25 hours idle it is moved.
  - `test_closed_planning_issue_moved_under_epic`: a trusted `Planned as`
    comment sends the sessions to `epic-<N>/create`, and they leave the
    live store.
  - `test_closed_not_planned_without_planned_as_deleted`: closed as not
    planned with no `Planned as` line, or one from an untrusted author
    only, the sessions are deleted and nothing is archived.
  - `test_closed_completed_without_planned_as_off_convention`: closed as
    completed with no `Planned as` line, the sessions are left untouched
    and reported off-convention.
  - `test_planned_as_other_org_off_convention`: a trusted `Planned as`
    line naming another org's epic leaves the sessions untouched and
    reports them off-convention.
  - `test_planned_as_non_epic_off_convention`: a trusted `Planned as` line
    whose `<N>` `epic_kind` gives anything but `development` leaves the
    sessions untouched, archives nothing and reports them off-convention.
  - `test_open_planning_issue_kept`.
  - `test_open_issue_outside_planning_deleted`: an open `<M>` whose kind is
    `deferred`, `intake` or `ad-hoc` has its quiet sessions deleted.
  - `test_open_issue_other_kind_off_convention`: an open `<M>` whose kind
    is `none`, `not-epic`, `archive`, `development`, `proxy`, `hoshin` or
    `operations` has its sessions left untouched and reported
    off-convention.
  - `test_closed_epic_moved_to_implement`, and an open development epic's
    sessions kept.
  - `test_non_development_epic_is_off_convention`, and
    `test_unknown_number_is_off_convention`.
  - `test_adhoc_idle_periods`: an older `adhoc-` copy idle 25 hours is
    deleted and one idle 23 hours is not; the newest copy idle 6 days is
    kept and 8 days deleted.
  - `test_reused_newest_never_deleted`, `test_reused_older_idle_7_days`.
  - `test_open_session_not_deleted`: a session in `open_ids` past its
    period is kept.
  - `test_delete_jsonl_last`: an unlink failure under `<id>/` leaves
    `<id>.jsonl`, and the failure is reported.
  - `test_delete_swapped_dir_not_followed`: a folder under an `adhoc-`
    session's `<id>/` replaced by a symlink to a directory outside the
    tree, after listing, gives a failure line for that session, and
    nothing outside the tree is deleted.
  - `test_sweep_skips_symlink_and_non_uuid`.
  - `test_name_without_workspace_in_scope`: a session in an org workspace's
    project folder named `foo` is reported off-convention; a folder outside
    the org (including one whose name only starts with the org's prefix) is
    out of scope.
  - `test_trusted_authors_load_failure_stops_before_change`: with no
    trusted authors configured, the sweep stops before any move or
    delete.
  - `test_failed_read_leaves_item_untouched`: one item's read raises; its
    sessions are neither moved nor deleted, another item is moved, and the
    report's failures name it.
  - `test_chain_drift_is_item_failure`: `epic_kind` raising `RuntimeError`
    (a chain head without the `epic` label) and
    `AmbiguousEpicCategoryError` each give a failure line for that item;
    the sweep goes on and prints the report.
  - `test_auth_failure_stops_with_report`: an `adhoc-` session past its
    period is deleted, then the first read raises
    `MissingGitHubTokenError` (and, in a second case, `AppAuthError`); the
    command stops with exit 1, the report shows the delete and names the
    error once in `stopped`, and no item failure line carries it.
  - `test_not_found_vs_other_failure`: a 404 status read makes the number
    off-convention; a 403, a 500 and a transport error are each a failure,
    and none deletes.
  - `test_sweep_idempotent`: a second sweep moves and deletes nothing.
  - `test_session_without_timestamp_untouched`: an `adhoc-` session and a
    closed epic's session, each with no timestamped line, are neither
    deleted nor moved, and each is a `Skip` with its reason.
  - `test_absent_live_store_refuses`: with no live store at
    `SharedPaths.live_store`, the sweep exits 1 naming it, with no empty
    report.
  - `test_vrg_transcripts.py::test_refuses_on_cloud_box`: with
    `is_cloud()` true, `sweep`, `archive` and `list` each exit 1 with the
    message and read nothing.
  - `test_sweep_every_vergil_org`: with no `--org`, each org
    `vergil_orgs` lists gets its own pass and report section, and a
    failure in one org's pass gives exit 1 while the other org's pass
    still runs; with `--org`, only the named orgs are swept.
  - `test_vrg_transcripts.py::test_exit_codes_and_json`,
    `test_archive_refuses_open_item`,
    `test_archive_refuses_planning_without_planned_as`,
    `test_no_identity_mode_check`.
  - `test_vrg_transcripts.py::test_archive_moves_closed_epic`: `archive
    <epic ref>` moves the closed epic's quiet sessions to `implement/`,
    and leaves one open in `open_ids` and one active within
    `ARCHIVE_IDLE` in the live store.
  - `test_vrg_transcripts.py::test_archive_moves_planning_under_epic`:
    `archive <planning ref>` moves a closed planning issue's quiet
    sessions to the epic's `create/`, and leaves a recent one in place.
- [ ] **Step 2: Run them and see them fail.**
  `vrg-container-run -- pytest tests/vergil_tooling/test_transcript_sweep.py tests/vergil_tooling/test_vrg_transcripts.py -q`.
- [ ] **Step 3: Implement** the interfaces and decisions above, and add the
  command to `cli-tools-overview.md`.
- [ ] **Step 4: Run them and see them pass.** Then `vrg-container-run --
  vrg-validate` passes.
- [ ] **Step 5: Commit** with `vrg-commit --type feat --scope transcripts`.

### Task 5: Site guide: sessions and transcripts

**Files:** Create `docs/site/docs/guides/sessions-and-transcripts.md`;
modify `docs/site/mkdocs.yml` (nav entry under Guides).

The page covers spec 7.0 to 7.4 for a reader running sessions: the label
table and classes; which label each skill's session uses (as task 6b states
them); the two verbs and starting over with `--resume` and `/clear`; the
list; retention at 365 days and why; the sweep, the 24-hour quiet rule,
what it archives and what it deletes (abandoned planning included), its
idle periods and its report; that archiving moves a session out of the
live list; the archive's layout, the per-session manifests and their
coverage statement, and resuming an archived session by copying its tree
back into the live store, then resuming it by ID; that `vrg-transcripts`
runs only on the Mac, in a Lima VM or on the host, and refuses on a cloud
box; that it covers every Vergil org; and that cloud sessions use the same
labels but are not swept or archived yet.

- [ ] **Step 1:** write the page and its nav entry.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` passes.
- [ ] **Step 3:** commit with `vrg-commit --type docs --scope guides`.

### Task D1: Deploy the release, the new settings and the session clean-out (deployment)

- **Intro:** Make tasks 1 to 4b usable: the vergil-tooling release, the
  global settings in `identities.toml`, the provisioned `shared-paths.toml`
  in each VM, and the clear-out of sessions named before the convention
  (spec section 5), so the first sweep acts only on sessions the human
  chose to keep under the new labels.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-tooling#<T>` exits 0 for each of tasks 1, 2a, 2b, 3,
  4a and 4b; H1 is closed.
- **Human-run steps:**
  1. In `~/.config/vergil/identities.toml`, add top-level
     `shared_root = "<your home directory>"` and move `projects_dir` from
     the identity stanzas to the top level; remove any
     `session_recent_days`.
  2. `vrg-vm update --all`, which writes `shared-paths.toml` into each
     running VM.
  3. Rename each session in current use to a label from the table
     (`/rename <label>:<workspace>` inside it), and move every other session
     tree (`<id>.jsonl` and `<id>/`) out of
     `<shared root>/.claude/projects/` to a place of your choosing.
  4. Comment on this task that steps 1 to 3 are done.
- **Procedure:** run the release-record checks; in a VM session, run
  `cat ~/.config/vergil/shared-paths.toml` and `vrg-transcripts list`.
- **Acceptance:** every check exits 0; the file names both settings with
  absolute paths that exist in the VM; `vrg-transcripts list` exits 0; the
  human's comment is present. The comment names the release version.

### Task V1: Validate the sweep and the list against the live store (validation)

- **Intro:** The unit tests use temporary trees and patched GitHub reads.
  This runs the sweep on the real shared store from a VM, as hoshin will.
- **Preconditions:** D1 is closed.
- **Procedure:**
  1. In a VM session in the `vergil-project/.github` workspace, run
     `vrg-transcripts sweep --json > <scratch>/sweep1.json; echo $?`.
  2. Run it again into `sweep2.json`.
  3. For one archived item, if any, run `vrg-transcripts list` and `head -n 1`
     one archived transcript, and confirm its session is no longer in the
     live store.
  4. Ask the human to run `vrg-vm session vergil-project/.github` on the
     host and paste the listing.
- **Acceptance:** step 1 exits 0, or exits 1 with every failure explained
  in the result comment; step 2 archives no new files and deletes nothing;
  step 3's line is valid JSON; the listing shows one row per name with a
  short ID and no archived session. The comment gives counts only, no
  session names.

### Task 6a: `hoshin start` runs the transcript sweep

**Files:** Modify `skills/hoshin/references/daily.md` (and
`skills/hoshin/SKILL.md` where it lists the chōrei checks).

Changes:

- A new chōrei check, **Check: Transcript sweep**, in the format of the
  other checks: **Answers** (which epics' sessions, planning included, were
  archived today, how many temporary and abandoned-planning sessions were
  deleted, and which session names are off-convention); **Sources** (the shared transcript
  store and the archive); **Window** (none: the store now); **Output** (per
  archived item its ref, session count and size; the number deleted; the
  number of off-convention names and of skipped entries; any failure, named
  to the human as a finding), each per org; **Tool:**
  `vrg-transcripts sweep --json`, run once from the
  `vergil-project/.github` workspace, which sweeps every Vergil org. A run
  that exits 1 is
  reported with its failures, never as a clean sweep; a run that prints
  nothing is **not read**, with stderr.
- The off-convention names are shown to the human only in the check's own
  output in the session, where the human renames any session there and
  then; the logbook entry carries the counts and sizes per item. No name
  is carried into "what needs action today" or any follow-up it files.
- Checklist: a new step after Owned repos runs the check; the "what needs
  action today" step gains any sweep failure, named by its item ref.

- [ ] **Step 1:** make the changes above.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` passes.
- [ ] **Step 3:** commit with `vrg-commit --type feat --scope hoshin`.

### Task 6b: Session labels in `epic-create`, `epic-implement` and `epic-retrospective`

**Files:** Modify `skills/epic-create/SKILL.md`,
`skills/epic-implement/SKILL.md`, `skills/epic-retrospective/SKILL.md`.

Changes (spec 7.6):

- `epic-create`: the session for planning issue `<M>` is started with
  `vrg-vm session <ws> --label epic-create-<M>[-<slug>]`; for an issue in
  intake, deferred or under an ad-hoc epic, route it into planning first,
  then launch that session; a free-text idea filed from an `adhoc-` session
  is continued in a fresh `epic-create-<M>` session, never by renaming.
- `epic-implement`: step 1 "Emit the rename line" is removed. In its place,
  the skill states the label the session should have been started with,
  `epic-implement-<N>[-<slug>]`, or `epic-implement-adhoc` for an ad-hoc
  run, org-wide or one-repo; the planning and implementation sessions are
  always separate. Renumber later steps and every cross-reference to them.
- `epic-retrospective`: it runs in the epic's `epic-implement-<N>` session,
  usually after a `/clear`, and is archived with it.

- [ ] **Step 1:** make the changes above; `vrg-git grep -n "/rename"
  skills` finds none of the removed lines.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` passes.
- [ ] **Step 3:** commit with `vrg-commit --type feat --scope skills`.

### Task F1: Follow-on: transcripts on cloud boxes

Filed in `.github`. It has no PR and is not run with `issue-implement`: it
is run by hand. Its outcome is a planning item, not code: capture the
spec 8 follow-up ("Transcripts on cloud boxes") into intake with
`intake-capture`, recording what V1 and the first weeks of sweeps showed,
then close this task with a comment naming the intake issue. The spec's
other follow-up, the shared root for every shared path, is already filed
in intake as vergil-project/.github#1982.

### Task doc-review: Documentation review: vm-session-hygiene

Filed in vergil-tooling, where the bulk of the sweep lands (task 5's guide,
the `vrg-vm` and `vrg-transcripts` references, `account-setup.md`). Sweep
vergil-tooling's site docs, the plugin's skill docs, the docs repo
(`docs/site/docs/management/epics-and-tasks.md` names `vrg-vm session
--label`), and `.github`, for anything still naming `--fresh`, slot names,
`session_recent_days`, a per-identity `projects_dir` or the rename line;
spawn a same-repo doc task in each repo that needs work.

### Task retrospective: Retrospective: vm-session-hygiene

Filed in `.github` with `--kind retrospective`, run with
`epic-retrospective` once every other task is closed.
