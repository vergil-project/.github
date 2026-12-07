# epic-visuals: make visuals a habitual part of the epic workflow — implementation plan

- **Epic:** vergil-project/.github#2053
- **Planning issue:** vergil-project/.github#2052 (review history is in its
  comments)
- **Status:** draft

> **For agentic workers:** each code task is one PR, run with
> `issue-implement`; each deployment task is run with `issue-deploy`; the
> fixture run is filed and run with `fixture-run`. Steps use checkbox
> (`- [ ]`) syntax for tracking.

**Goal:** the fleet can render, generate and check diagrams; `epic-create`
puts a context diagram in every spec and a generated task graph in every
plan by default; the six Vergil docs sites render Mermaid; and the main
`docs` site carries the Vergil architecture diagram.

**Architecture:** a pinned D2 binary ships in the base container image
first (Tasks 2–3). `vergil-tooling` then gains `vrg-diagram` (`render`,
`task-graph`, `check`), runs `check` in `vrg-validate`'s common stage, and
documents the convention, the delivery-table format, the style snippet and
the templates (Tasks 5–8); its release (Task 9) is what the plugin skills
and the `docs` diagram need. The plugin skills change once the convention
exists (Tasks 12–13) and are released after the tooling (Task 14). The
unstamped sample leaves `.github` before the tooling release brings `check`
into force there (Task 4).

**Tech Stack:** Python 3 and pytest (`vergil-tooling`); Dockerfile
fragments and shell invariant checks (`vergil-containers`); markdown skills
(`vergil-claude-plugin`); MkDocs Material with `pymdownx.superfences` (the
docs sites); D2 and Mermaid.

**Spec:** [`spec.md`](spec.md) in this directory. Section references (§7.2)
are to it.

## Global Constraints

- **D2 version and layout** (§3.3, §7.3): D2 `0.10.1`, layout engine
  `elk`, the version the brainstorm's sample was rendered with. Pinned
  `active` in `vergil-containers`' `docker/pins/pins.yml`, not
  auto-bumped, so the fleet's pictures change only when a human bumps it.
- **Every tool runs through `vrg-container-run`.** `vrg-diagram render`
  refuses to run outside the dev container, as `vrg-validate` does.
- **Rendering is hermetic.** `render` runs D2 with no remote asset
  fetching and refuses, with an error naming the file and line, any `.d2`
  that references a remote URL (`http://` or `https://`). Same source, D2
  version and options give the same SVG bytes.
- **The source-hash stamp** (§7.2): `render` writes
  `<!-- vrg-diagram source-sha256: <64 lowercase hex> -->` into each SVG,
  immediately after the XML declaration (or as the first line when there is
  none). The hash is SHA-256 over the `.d2` file's bytes. `check` reads it
  and recomputes it; it never runs D2.
- **The delivery-table format** (§7.2.1), fixed here so the tooling and the
  plugin agree:
  - the section heading is exactly `## Delivery`;
  - the first table under it has exactly the header row
    `| Task | Repo | Kind | What | Group | Blocked by |`;
  - a task ID is a plan ID (`^[0-9]+[a-z]?$`, such as `5` or `13a`),
    `doc-review`, `retrospective`, or a full ref (`<owner>/<repo>#<N>`) for
    a proxy task;
  - `Blocked by` is a comma-separated list of task IDs from the same table,
    each written out (no ranges such as `9a–9l`), or exactly `-` for none;
  - the generated graph sits directly after the table, between the lines
    `<!-- vrg-diagram:task-graph -->` and `<!-- /vrg-diagram:task-graph -->`;
  - the waiver is one line in the graph's place,
    `<!-- vrg-diagram:task-graph waived: <reason> -->`, with a non-empty
    reason.
  A plan is **covered** when it has the heading followed by that exact
  header row. This plan predates the format (its table has none of the
  markers) and is not covered.
- **The six Vergil docs sites** (§7.6): `docs`, `vergil-tooling`,
  `vergil-vm`, `vergil-containers`, `vergil-actions` and
  `vergil-claude-plugin`, each at `docs/site/mkdocs.yml` in its repo. The
  fence is this
  `pymdownx.superfences` block, replacing the bare entry:

  ```yaml
    - pymdownx.superfences:
        custom_fences:
          - name: mermaid
            class: mermaid
            format: !!python/name:pymdownx.superfences.fence_code_format
  ```

  Never edit a `mkdocs.staged.yml` (generated, gitignored).
- **The reviewer prompt is frozen** (the paad review doctrine §2.3: changing
  it is a doctrine change). The diagram check of §7.4's review rounds is
  carried by the main session's walk-through, as `epic-create` step 7
  already does for reset points; the reviewers already read the diagram
  sources as part of the documents.
- **No generated release files.** `CHANGELOG.md` and `releases/` are
  written by `vrg-release`; no PR edits them.

## Review Focus

The failure modes the spec implies that no task's main tests exercise, most
likely to bite first. Each is pinned in the task that owns it.

1. **A repo with no diagrams and no covered plans.** `check` runs in every
   fleet repo's common stage, so in such a repo it must pass, print a
   `Running:` line with a zero count, and add no noticeable time. Pinned in
   Task 5 (`test_check_passes_in_repo_without_diagrams`) and by the fixture
   run (Task 10).
2. **A re-render that churns.** Rendering an unchanged `.d2` twice must give
   byte-identical SVGs, or every re-render shows a diff. Pinned in Task 5
   (`test_render_is_deterministic`, run in the container with the real D2).
3. **Ignored and untracked files.** A `.d2` under `build/` or another
   ignored path, or a stray untracked one, must not fail `check`; only
   tracked, unignored `.d2` files count. Pinned in Task 5
   (`test_check_ignores_gitignored_and_untracked_d2`).
4. **A table that almost matches.** A covered plan whose `Blocked by` names
   an ID not in the table, uses a range, or leaves a cell empty must fail
   `task-graph` and `check` with an error naming the rule and the row, never
   draw a partial graph. Pinned in Task 6
   (`test_task_graph_refuses_unknown_blocker`,
   `test_task_graph_refuses_range`, `test_task_graph_refuses_empty_cell`).
5. **IDs Mermaid cannot use.** Task IDs such as `13a`, `doc-review` and
   `owner/repo#12` must become valid, distinct Mermaid node IDs while the
   label shows the ID as written. Pinned in Task 6
   (`test_task_graph_node_ids_are_safe_and_distinct`).

---

## Delivery

Every task is filed under the epic, vergil-project/.github#2053, in the
repo its PR lands in. The plan task ID is the `Plan task:` key `file-tasks`
writes.

| Task | Repo | Kind | What | Group | Blocked by |
|---|---|---|---|---|---|
| 1 | `vergil-project/.github` | task | Spec and plan (vergil-project/.github#2054) | - | - |
| 2 | `vergil-project/vergil-containers` | task | Add the pinned D2 binary to the base image | - | - |
| 3 | `vergil-project/vergil-containers` | deployment | Release vergil-containers; the dev image carries D2 | - | 2 |
| 4 | `vergil-project/.github` | task | Delete the unstamped sample diagram | - | - |
| 5 | `vergil-project/vergil-tooling` | task | `vrg-diagram render` and the D2 half of `check`, run by `vrg-validate` | - | 3 |
| 6 | `vergil-project/vergil-tooling` | task | The delivery-table format, `vrg-diagram task-graph` and the plan half of `check` | - | 5 |
| 7 | `vergil-project/vergil-tooling` | task | Mermaid fence in the repo-init template and the tooling site | - | - |
| 8 | `vergil-project/vergil-tooling` | task | Visuals convention, style snippet and templates on the tooling site | - | 6, 7 |
| 9 | `vergil-project/vergil-tooling` | deployment | Release vergil-tooling | - | 4, 5, 6, 7, 8 |
| 10 | fixtures | fixture run | `python-lib` against the Task 9 release | - | 9 |
| 11a | `vergil-project/docs` | task | Mermaid fence in the `docs` site | - | - |
| 11b | `vergil-project/vergil-vm` | task | Mermaid fence in the vergil-vm site | - | - |
| 11c | `vergil-project/vergil-containers` | task | Mermaid fence in the vergil-containers site | - | - |
| 11d | `vergil-project/vergil-actions` | task | Mermaid fence in the vergil-actions site | - | - |
| 11e | `vergil-project/vergil-claude-plugin` | task | Mermaid fence in the vergil-claude-plugin site | - | - |
| 12 | `vergil-project/vergil-claude-plugin` | task | `epic-create` produces and keeps visuals by default | - | 8 |
| 13 | `vergil-project/vergil-claude-plugin` | task | `epic-rebase` regenerates the task graph in its draft | - | 8 |
| 14 | `vergil-project/vergil-claude-plugin` | deployment | Release vergil-claude-plugin | - | 9, 11e, 12, 13 |
| 15 | `vergil-project/docs` | task | Publish the Vergil architecture diagram | - | 4, 9, 11a |
| 16 | `vergil-project/.github` | task | Record the Mermaid size requirement in epic #1996's plan | - | - |
| doc-review | `vergil-project/vergil-tooling` | task | Documentation review: epic-visuals | - | 10, 11b, 11c, 11d, 14, 15, 16 |
| retrospective | `vergil-project/.github` | retrospective | Retrospective: epic-visuals | - | doc-review |

- **No groups and no coordinated release.** The one real release order,
  vergil-tooling before vergil-claude-plugin (the skills call
  `vrg-diagram task-graph`), is carried by Task 14 being blocked by Task 9.
- **Task 4 before Task 9.** `.github` floats on `vergil = "v2.1"`, so the
  Task 9 release brings `check` into force there at once; the sample, which
  has no stamp, must be gone first (§7.8). Task 15 takes the sample's
  source from git history.
- **One fixture run.** The change reaches every fixture through the base
  image and `vrg-validate`'s common stage, but it is the same for every
  language, so one fixture (`python-lib`) shows that `check` passes in a
  repo with no diagrams.
- **No follow-on brainstorm task.** The follow-ons (§5) have no enabling
  chain this epic builds toward.

## Reset points

1. **After Task 2 merges (Task 3).** The human releases vergil-containers
   with `vrg-release`, which publishes the images.
2. **After Tasks 4–8 merge (Task 9).** The human releases vergil-tooling
   with `vrg-release`.
3. **During the fixture run (Task 10).** Its release task is the human's
   release of the fixture.
4. **After Tasks 12, 13 and 11e merge (Task 14).** The human releases
   vergil-claude-plugin with `vrg-release`.

---

### Task 2: Add the pinned D2 binary to the base image (vergil-containers)

§7.3. One fragment, on the pattern of `docker/common/yq.dockerfile`.

**Files:**

- Create: `docker/common/d2.dockerfile`: `ARG TARGETARCH`,
  `ARG D2_VERSION=0.10.1`, `ARG D2_SHA256_AMD64=<hex>`,
  `ARG D2_SHA256_ARM64=<hex>`; download the `linux-amd64` or `linux-arm64`
  release archive from `github.com/terrastruct/d2` releases, verify it
  against the pinned SHA-256 (taken from the release's checksums file
  once, written into the fragment), and install the `d2` binary to
  `/usr/local/bin/d2` with mode 0755.
- Modify: `docker/base/Dockerfile.template` (add `# @include
  common/d2.dockerfile` with the other tool fragments)
- Modify: `docker/pins/pins.yml` (a `d2` entry, `active`, version `0.10.1`)
- Modify: `docker/pins/CATALOG.md` (regenerate with
  `generate_catalog.py`)
- Modify: `docker/base/checks-invariants.sh` (a `d2_runs` check, registered
  with `check`, and the header list)
- Modify: the base tool lists in `README.md`,
  `docs/site/docs/images/index.md`, `docs/site/docs/architecture/index.md`
  and `docs/site/docs/operations/version-management.md`

- [ ] **Step 1: Write the invariant check** `d2_runs`: `d2 --version`
  prints `v0.10.1`, and `d2 --layout elk` renders a one-line source
  (`a -> b`) from stdin to an SVG on stdout that starts with `<?xml`.
- [ ] **Step 2: Add the fragment, the include and the pin.**
- [ ] **Step 3: Run the pin and catalog checks.** Run:
  `vrg-container-run -- vrg-validate`. Expected: pass, including
  `check_pins.py` and `generate_catalog.py --check`.
- [ ] **Step 4: Build the base image** with the repo's documented local
  build and confirm the invariant checks pass (`d2_runs` among them).
- [ ] **Step 5: Commit** with `vrg-commit --type feat --scope base`.

### Task 3: Release vergil-containers; the dev image carries D2 (deployment)

- **Intro:** `vrg-diagram` (Tasks 5–6) runs D2 inside the dev container,
  so the images must be published with it before the tooling task can test
  against the real binary.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-containers#<Task 2>` exits 0.
- **Procedure:** the release covers publishing; the dev image each repo
  builds on top of it is left over.
  1. From the vergil-tooling main clone, run `vrg-container-run -- d2
     --version`, which pulls the published base and rebuilds the dev image.
- **Acceptance:** the command prints `v0.10.1`; the result records the
  release version.

### Task 4: Delete the unstamped sample diagram (.github)

§7.8. The sample's source stays in git history for Task 15.

**Files:**

- Delete: `epics/2053-epic-visuals/diagrams/vergil-architecture.d2` and
  `vergil-architecture.svg` (the directory goes with them)

- [ ] **Step 1:** record, in the PR body, the commit SHA on `develop` that
  last holds the two files, so Task 15 can read them with `vrg-git show
  <sha>:epics/2053-epic-visuals/diagrams/vergil-architecture.d2`.
- [ ] **Step 2:** delete the files; `vrg-container-run -- vrg-validate`
  passes.
- [ ] **Step 3:** commit with `vrg-commit --type docs --scope epic-2053`.

### Task 5: `vrg-diagram render` and the D2 half of `check` (vergil-tooling)

§7.2. The command follows the CLI entry-point standard
(`docs/site/docs/standards/development/python/cli-entry-points.md`); model
it on `src/vergil_tooling/bin/vrg_change_class.py`.

**Files:**

- Create: `src/vergil_tooling/lib/diagram.py`
- Create: `src/vergil_tooling/bin/vrg_diagram.py` (`main`, first function,
  `@cli_main`; subcommands `render` and `check`)
- Modify: `pyproject.toml` (`vrg-diagram =
  "vergil_tooling.bin.vrg_diagram:main"`)
- Modify: `src/vergil_tooling/bin/validate_common.py` (call
  `_check_diagrams` in `main`, after `_check_runner_labels`; add it to the
  module docstring)
- Modify: `src/vergil_tooling/bin/vrg_validate.py` (move
  `_in_dev_container` to `src/vergil_tooling/lib/container.py` as
  `in_dev_container()` and import it in both commands)
- Modify: `docs/site/docs/reference/cli-tools-overview.md` (`### vrg-diagram`
  in `## Container tools`), `docs/site/docs/reference/index.md` (Container
  tools row), `docs/site/docs/guides/validation-matrix.md` (Check Summary
  row and Common checks entry)
- Create: `docs/site/docs/reference/dev/diagram.md`, and add it to the "CLI
  Tools" nav in `docs/site/mkdocs.yml`
- Test: `tests/vergil_tooling/test_diagram.py`,
  `tests/vergil_tooling/test_vrg_diagram.py`,
  `tests/vergil_tooling/test_validate_common.py`

**Interfaces:**

- Produces:
  - `diagram.source_hash(d2: Path) -> str` (64 lowercase hex);
  - `diagram.read_stamp(svg: Path) -> str | None`;
  - `diagram.render(d2: Path) -> Path` (writes the stamped `<name>.svg`
    beside the source; raises `DiagramError` on a remote reference or a D2
    failure, with D2's stderr in the message);
  - `diagram.find_sources(root: Path) -> list[Path]` (tracked, unignored
    `*.d2`, through `git ls-files` and `_drop_gitignored`'s rule);
  - `diagram.check_sources(root: Path) -> list[str]` (one message per
    problem; empty means pass);
  - `class DiagramError(Exception)`.
  - CLI: `vrg-diagram render [PATH ...]` (default: every source from
    `find_sources`), `vrg-diagram check`; exit 0 on success, 1 on any
    problem, each problem printed on its own line naming the file.

- [ ] **Step 1: Write the failing tests** in `test_diagram.py`:
  - `test_source_hash_is_sha256_of_bytes`;
  - `test_render_stamps_after_xml_declaration`: the second line of the
    SVG is the stamp, with the source's hash;
  - `test_render_is_deterministic`: two renders of the same source are
    byte-identical (runs the real `d2`; skipped with a stated reason only
    when `d2` is not on PATH, never silently);
  - `test_render_refuses_remote_reference`: a source containing
    `icon: https://example.com/x.svg` raises `DiagramError` naming the file
    and line, and writes no SVG;
  - `test_check_fails_d2_without_svg`, `test_check_fails_stale_stamp`,
    `test_check_fails_missing_stamp` (the case of the brainstorm's sample);
  - `test_check_passes_svg_without_d2` (an SVG with no source is not this
    check's business);
  - `test_check_ignores_gitignored_and_untracked_d2`;
  - `test_check_passes_in_repo_without_diagrams`.
- [ ] **Step 2: Write the failing CLI and stage tests:** in
  `test_vrg_diagram.py`, `render` outside the container exits 1 with a
  message naming `vrg-container-run`; `check` exits 1 and prints each
  problem; in `test_validate_common.py`, `test_main_diagrams_fails` on the
  pattern of `test_main_runner_labels_fails`.
- [ ] **Step 3: Run them to see them fail.** Run:
  `vrg-container-run -- pytest tests/vergil_tooling/test_diagram.py
  tests/vergil_tooling/test_vrg_diagram.py
  tests/vergil_tooling/test_validate_common.py -q`. Expected: FAIL.
- [ ] **Step 4: Implement** `lib/diagram.py`, the command, the move of
  `in_dev_container`, and the common-stage call. `render` runs
  `d2 --layout elk <src> <tmp>` and inserts the stamp; it checks for
  remote references before running D2.
- [ ] **Step 5: Write the docs pages** listed above.
- [ ] **Step 6: Run the gate.** `vrg-container-run -- vrg-validate`.
  Expected: pass, with a `Running: diagrams (0 files …)` line.
- [ ] **Step 7: Commit** with `vrg-commit --type feat --scope diagram`.

### Task 6: The delivery-table format, `task-graph` and the plan half of `check` (vergil-tooling)

§7.2, §7.2.1, with the format of Global Constraints.

**Files:**

- Create: `src/vergil_tooling/lib/delivery_table.py`
- Modify: `src/vergil_tooling/lib/diagram.py` (`check_plans`; `check` runs
  it after `check_sources`)
- Modify: `src/vergil_tooling/bin/vrg_diagram.py` (subcommand `task-graph
  PLAN`)
- Modify: `docs/site/docs/reference/dev/diagram.md`
- Test: `tests/vergil_tooling/test_delivery_table.py`,
  `tests/vergil_tooling/test_diagram.py`,
  `tests/vergil_tooling/test_vrg_diagram.py`

**Interfaces:**

- Consumes: `diagram.check_sources`, `DiagramError` (Task 5).
- Produces:
  - `@dataclass(frozen=True) class Row: task: str; repo: str; kind: str;
    what: str; group: str; blocked_by: tuple[str, ...]`;
  - `delivery_table.is_covered(text: str) -> bool`;
  - `delivery_table.parse(text: str) -> list[Row]` (raises
    `DeliveryTableError(rule: str, line: int)` on any break of the format);
  - `delivery_table.render_graph(rows: list[Row]) -> str` (the Mermaid
    `flowchart TD` block, fenced, without the markers);
  - `delivery_table.apply_graph(text: str) -> str` (inserts or replaces the
    block between the markers, directly after the table);
  - `diagram.check_plans(root: Path) -> list[str]` (every tracked markdown
    file that `is_covered`: its graph matches `render_graph(parse(...))`,
    or it carries a waiver with a reason).
  - CLI: `vrg-diagram task-graph PLAN` rewrites the plan in place; exit 1
    with the `DeliveryTableError` rule and line on a bad table, the plan
    unchanged.

- [ ] **Step 1: Write the failing tests** in `test_delivery_table.py`:
  - `test_is_covered_needs_exact_heading_and_header`;
  - `test_parse_reads_ids_refs_and_blockers` (plan IDs, `13a`,
    `doc-review`, a full ref, `-`);
  - `test_task_graph_refuses_unknown_blocker`,
    `test_task_graph_refuses_range`, `test_task_graph_refuses_empty_cell`,
    `test_task_graph_refuses_duplicate_id`;
  - `test_task_graph_node_ids_are_safe_and_distinct`: `13a`, `doc-review`
    and `owner/repo#12` map to distinct node IDs matching
    `^[A-Za-z][A-Za-z0-9_]*$`, and each label shows the ID as written with
    its `What`;
  - `test_render_graph_draws_one_edge_per_blocker`, from blocker to task;
  - `test_apply_graph_is_idempotent` and
    `test_apply_graph_replaces_stale_block`.
- [ ] **Step 2: Write the failing check tests** in `test_diagram.py`:
  `test_check_fails_covered_plan_without_graph`,
  `test_check_fails_stale_graph`, `test_check_passes_waiver`,
  `test_check_fails_waiver_without_reason`,
  `test_check_ignores_uncovered_plan` (a `## Delivery` table with another
  header row, as in older plans).
- [ ] **Step 3: Run them to see them fail**, then **implement**.
- [ ] **Step 4: Document** the subcommand and the format's summary in
  `reference/dev/diagram.md` (the full format is Task 8's convention page).
- [ ] **Step 5: Run the gate** and **commit** with `vrg-commit --type feat
  --scope diagram`.

### Task 7: Mermaid fence in the repo-init template and the tooling site (vergil-tooling)

§7.6.

**Files:**

- Modify: `src/vergil_tooling/lib/repo_init.py` (`render_mkdocs_yml`: the
  fence block of Global Constraints in place of the bare
  `pymdownx.superfences` line)
- Modify: `docs/site/mkdocs.yml` (the same block)
- Test: `tests/vergil_tooling/test_repo_init.py` (`TestRenderMkdocsYml`)

- [ ] **Step 1: Write the failing tests:**
  `test_superfences_has_mermaid_fence` and
  `test_own_docs_site_has_the_same_mermaid_fence`, on the pattern of
  `test_own_docs_site_confines_snippets_the_same_way`.
- [ ] **Step 2: Make both changes**; the tests pass.
- [ ] **Step 3: Run the gate** (its docs build is strict) and **commit**
  with `vrg-commit --type feat --scope repo-init`.

### Task 8: Visuals convention, style snippet and templates (vergil-tooling)

§7.5. The tab row is full (seven entries), so every page goes under
Standards.

**Files:**

- Create: `docs/site/docs/standards/visuals.md`, in the Standards ›
  Authoring nav next to `markdown-authoring.md`: the two tiers and
  placement (§7.1); the required visuals and the waiver (§7.4); the
  delivery-table format, verbatim from Global Constraints; the rule that a
  skill editing a covered plan's delivery table reruns `vrg-diagram
  task-graph` in the same commit; how the brainstorm shows a diagram in the
  visual companion (a screen loading mermaid.js pinned to 11.17.2 for
  Mermaid; `vrg-diagram render` and the SVG for D2); the Forgejo-first
  design goal (§3.2); and how to render and check.
- Create: on the same page, the **shared D2 style** as a copyable block:
  one fill colour per layer (host, VM, containers, forge), taken from the
  sample's colours (`vrg-git show <Task 4's SHA>:…/vergil-architecture.d2`),
  with the note that each `.d2` copies it in and nothing enforces it.
- Create: `docs/site/docs/standards/visuals-templates/` with
  `context.md`, `architecture.md` and `problem-solution.md` (each a D2
  source using the style, and its rendered, stamped SVG beside it), and
  `flow.md`, `sequence.md` and `state.md` (each a Mermaid block); a nav
  group under the convention page.
- Modify: `docs/site/mkdocs.yml` (nav) and the Standards index page.

- [ ] **Step 1:** write the pages; render the three D2 templates with
  `vrg-container-run -- vrg-diagram render`.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` passes: the docs
  build, the nav check (no orphans) and `vrg-diagram check`.
- [ ] **Step 3:** commit with `vrg-commit --type docs --scope standards`.

### Task 9: Release vergil-tooling (deployment)

- **Intro:** the plugin skills (Tasks 12–13) and the `docs` diagram
  (Task 15) need `vrg-diagram` installed; the release also brings `check`
  into force fleet-wide.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-tooling#<T>` exits 0 for Tasks 5, 6, 7 and 8, and
  Task 4 is closed (its PR merged).
- **Procedure:** the release-record checks alone; the release itself
  installs the tooling on the host and every running VM.
- **Acceptance:** the checks pass; the result records the release version.

### Task 10: Fixture run (`python-lib`)

Seeded with:

```bash
fixture-run vergil-project/.github#2053 python-lib \
  --validates "vergil-tooling <Task 9 version>: vrg-diagram check in the common stage, on the base image with D2 0.10.1" \
  --after vergil-project/vergil-tooling#<Task 9>
```

The run's validation passes when the fixture's `vrg-validate` prints the
`diagrams` line with a zero count and passes.

### Tasks 11a–11e: Mermaid fence in each docs site

One PR per repo (§7.6), each the same change.

**Files:** `docs/site/mkdocs.yml` in `docs` (11a), `vergil-vm` (11b),
`vergil-containers` (11c), `vergil-actions` (11d) and
`vergil-claude-plugin` (11e): the fence block of Global Constraints in
place of the bare `- pymdownx.superfences` line.

- [ ] **Step 1:** make the change.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` passes (its strict
  docs build included).
- [ ] **Step 3:** commit with `vrg-commit --type docs --scope site`.

### Task 12: `epic-create` produces and keeps visuals by default (vergil-claude-plugin)

§7.4. Point to the convention page (Task 8) rather than restating it.

**Files:**

- Modify: `skills/epic-create/SKILL.md`:
  - step 2 (brainstorm, around lines 1063–1154): early in every
    brainstorm, draw the change's context diagram and show it in the visual
    companion, as the convention page says, without waiting for the
    companion's own trigger; the agreed source goes into the spec;
  - step 3 (spec, around 1155–1180): every spec carries a context diagram
    (Mermaid or D2) or a recorded waiver;
  - step 6 (plan, around 1189–1267): the delivery table follows the format
    on the convention page, and the plan carries the generated graph
    (`vrg-container-run -- vrg-diagram task-graph <plan>`) or a waiver
    marker the human asked for;
  - step 7 (around 1268–1284): a plan-pushback or alignment round that
    changes the delivery table reruns `task-graph` before its round
    commit; in each round's walk-through, the main session checks that
    each diagram agrees with its document and raises any disagreement as a
    finding.
- Modify: `docs/superpowers-policy.md` §3 (the brainstorm's context
  diagram in the companion is a deliberate override of brainstorming's
  just-in-time offer).
- Modify: `docs/site/docs/skills/index.md` (the epic-create section, around
  lines 99–173).

- [ ] **Step 1:** make the edits.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` passes (links and
  anchors included).
- [ ] **Step 3:** commit with `vrg-commit --type feat --scope epic-create`.

### Task 13: `epic-rebase` regenerates the task graph in its draft (vergil-claude-plugin)

§7.4, "keeping the graph current".

**Files:**

- Modify: `skills/epic-rebase/SKILL.md`, `## The draft` (around lines
  261–296): when the draft changes a covered plan's delivery table, rerun
  `vrg-container-run -- vrg-diagram task-graph <plan>` before the draft
  commit, so the graph is part of what the human approves and no edit
  follows the approval.
- Modify: `docs/site/docs/skills/index.md` (the epic-rebase section, around
  lines 431–475).

- [ ] **Step 1:** make the edits.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` passes.
- [ ] **Step 3:** commit with `vrg-commit --type feat --scope epic-rebase`.

### Task 14: Release vergil-claude-plugin (deployment)

- **Intro:** the skill changes reach sessions only through the plugin
  release, which must follow the tooling release (Task 9).
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-claude-plugin#<T>` exits 0 for Tasks 11e, 12 and
  13; Task 9 is closed.
- **Procedure:** the release-record checks alone. Nothing later in this
  epic runs the new skills, so no session reload is planned.
- **Acceptance:** the checks pass; the result records the release version.

### Task 15: Publish the Vergil architecture diagram (docs)

§7.8.

**Files:**

- Create: `docs/site/docs/platform/architecture.md`, with
  `architecture.d2` and the rendered, stamped `architecture.svg` beside it.
  The `.d2` starts from the sample (`vrg-git -C
  ~/dev/projects/vergil-project/.github show <Task 4's SHA>:epics/2053-epic-visuals/diagrams/vergil-architecture.d2`),
  is checked against the real architecture (the vergil-vm and
  vergil-containers architecture pages) and restyled with the shared style
  (Task 8). The page explains the picture in prose, so it stays complete
  without it, and links the vergil-vm and vergil-containers architecture
  pages through `/latest/`.
- Modify: `docs/site/mkdocs.yml` (nav, under Platform),
  `docs/site/docs/platform/index.md` and the Platform list in
  `docs/site/docs/index.md`.

- [ ] **Step 1:** write the `.d2` and the page; render with
  `vrg-container-run -- vrg-diagram render`.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` passes (the docs
  build, the nav check and `vrg-diagram check`).
- [ ] **Step 3:** commit with `vrg-commit --type docs --scope platform`.

A link from the org profile README is a nice-to-have (§7.8) and not part of
this task.

### Task 16: Record the Mermaid size requirement in epic #1996's plan (.github)

§7.7. This epic changes nothing in the Forgejo build.

**Files:**

- Modify: `epics/1996-local-forgejo-macbook/plan.md`: beside the pinned
  `app.ini` keys of its forge task, a note that the fleet's Forgejo must
  render Mermaid sources as large as the fleet's largest generated task
  graph, setting `[markup] MERMAID_MAX_SOURCE_CHARACTERS` as needed
  (default 5000), with a link to this epic.

- [ ] **Step 1:** first check that epic #1996 has no open rebase task
  (`vrg-epic-audit --epic vergil-project/.github#1996`, any open child whose
  body has a `Rebase task:` line). If one is open, stop for the human: the
  note goes through that rebase instead.
- [ ] **Step 2:** make the edit; `vrg-container-run -- vrg-validate`
  passes.
- [ ] **Step 3:** commit with `vrg-commit --type docs --scope epic-1996`.

### Documentation review and retrospective

- **Documentation review** (`Plan task: doc-review`, vergil-tooling, title
  `Documentation review: epic-visuals`), blocked by Tasks 10, 11b, 11c,
  11d, 14, 15 and 16. Check that the convention page, the `vrg-diagram`
  reference, the validation matrix and the CLI overview match what shipped;
  fix those in this task's own PR. Check the plugin's skills index and
  superpowers policy, and the vergil-containers tool lists, against what
  shipped; spawn a same-repo doc task for any that drifted.
- **Retrospective** (`Plan task: retrospective`, `.github`, `--kind
  retrospective`, title `Retrospective: epic-visuals`), blocked by the
  documentation review. Authored with `epic-retrospective`; its merge
  closes the epic.
