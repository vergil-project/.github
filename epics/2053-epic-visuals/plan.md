# epic-visuals: make visuals a habitual part of the epic workflow — implementation plan

- **Epic:** vergil-project/.github#2053
- **Planning issue:** vergil-project/.github#2052 (review history is in its
  comments)
- **Status:** draft

> **For agentic workers:** each code task is one PR, run with
> `issue-implement`; each deployment task is run with `issue-deploy`.
> Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** the fleet can render and generate diagrams; `epic-create`
puts a context diagram in every spec and a generated task graph in every
plan by default; the six Vergil docs sites render Mermaid; and the main
`docs` site carries the Vergil architecture diagram.

**Architecture:** a pinned D2 binary ships in the base container image
first (Tasks 2–3). `vergil-tooling` then gains `vrg-diagram` (`render`
and `task-graph`) and documents the convention, the delivery-table format,
the style snippet and the templates (Tasks 5–8); its release (Task 9) is
what the plugin skills and the `docs` diagram need. Nothing is added to
`vrg-validate`: the agent runs `vrg-diagram` on the documents it publishes
(spec §6, §7.2). The plugin skills change once the convention exists
(Tasks 12–13) and are released after the tooling (Task 14). The sample
leaves `.github` once the `docs` site carries the published diagram
(Tasks 15, then 4).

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
- **`render` is a thin wrapper** (§7.2). It runs D2 with the fleet's pinned
  version and layout, and checks nothing in the source: D2's own output is
  trusted and not tested here.
- **No standing check** (§6, §7.2). `vrg-validate` does not look at
  diagrams or plans, and `vrg-diagram` has no `check`.
- **The delivery-table format** (§7.2.1), fixed here so the tooling and the
  plugin agree:
  - the section heading is exactly `## Delivery`;
  - the first table under it has exactly the header row
    `| Task | Repo | Kind | What | Group | Blocked by |`;
  - a task ID is a plan ID (`^[A-Z]?[0-9]+[a-z]?$`, such as `5`, `13a`,
    `D1` or `V1a`, the grammar `epic-implement` reads), `doc-review`,
    `retrospective`, or a full ref (`<owner>/<repo>#<N>`) for a proxy task;
  - `Blocked by` is a comma-separated list, each entry written out (no
    ranges such as `9a–9l`), or exactly `-` for none. An entry is a task ID
    from the same table, or a full ref (`<owner>/<repo>#<N>`) to a task
    outside the table, such as a task of another epic; a bare ID not in the
    table is an error;
  - the generated graph sits directly after the table, between the lines
    `<!-- vrg-diagram:task-graph -->` and `<!-- /vrg-diagram:task-graph -->`;
  - the `Repo` cell is `owner/repo`, bare or in backticks;
  - a node shows the task ID as written and its repo, with any backticks
    stripped; the `What` cell stays in the table and is not drawn;
  - a task outside the table named in `Blocked by` is drawn as its own
    node, labelled with its full ref and styled apart from the plan's
    tasks (a Mermaid `classDef`), with an edge to each task it blocks.
  A waiver (§7.4) is a line of prose in the graph's place, with no marker.
  `task-graph` refuses any table that breaks the format; plans written
  before it are left as they are.
- **A skill reruns `task-graph` only on a plan that carries the graph
  markers** (§7.4). A plan without them (one written before the format, or
  one whose graph the human waived) is left alone: no skill calls
  `task-graph` on it or converts its table, and the skill says in its
  progress comment that the plan has no graph to regenerate. The presence
  of the markers is the only signal; the skills never judge from prose
  whether a graph was waived.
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

  With the fence, each site also loads the Mermaid runtime itself: the UMD
  build, `dist/mermaid.min.js`, at exactly 11.17.2 from a CDN URL that names
  the full version, with a Subresource Integrity hash and
  `crossorigin="anonymous"` on the script tag. MkDocs `extra_javascript`
  entries cannot carry those attributes, so every site loads it through
  the same theme override: `theme.custom_dir: overrides` in
  `docs/site/mkdocs.yml`, and `docs/site/overrides/main.html`, which
  extends `base.html` and fills `{% block scripts %}` with the pinned
  script tag **before** `{{ super() }}`. The order matters: Material
  fetches its own default Mermaid at run time whenever the global
  `mermaid` is not yet defined, so the pinned UMD script must run first.
  The implementer computes the hash from the file served at that URL, and
  checks once, by hand, that the pin is what runs: open one built page
  with a Mermaid block in a browser, and confirm in its network panel that
  the only Mermaid request goes to the pinned URL. Every site uses the
  same override file, URL and hash.

  Never edit a `mkdocs.staged.yml` (generated, gitignored).
- **The reviewer prompt is frozen** (the paad review doctrine §2.3: changing
  it is a doctrine change). The diagram check of §7.4's review rounds is
  carried by the main session's walk-through in every spec-pushback,
  plan-pushback and alignment round, as `epic-create` step 7 already does
  for reset points; the walk-through opens any `diagrams/*.d2` the document
  embeds.
- **No generated release files.** `CHANGELOG.md` and `releases/` are
  written by `vrg-release`; no PR edits them.

## Review Focus

The failure modes the spec implies that no task's main tests exercise, most
likely to bite first. Each is pinned in the task that owns it.

1. **A table that almost matches.** A plan whose `Blocked by` names an ID
   not in the table, uses a range, or leaves a cell empty must fail
   `task-graph` with an error naming the rule and the row, never draw a
   partial graph. Pinned in Task 6
   (`test_task_graph_refuses_unknown_blocker`,
   `test_task_graph_refuses_range`, `test_task_graph_refuses_empty_cell`).
2. **IDs Mermaid cannot use.** Task IDs such as `13a`, `doc-review` and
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
| 4 | `vergil-project/.github` | task | Delete the sample diagram once it is published | - | 15 |
| 5 | `vergil-project/vergil-tooling` | task | `vrg-diagram render` | - | 3 |
| 6 | `vergil-project/vergil-tooling` | task | The delivery-table format and `vrg-diagram task-graph` | - | 5 |
| 7 | `vergil-project/vergil-tooling` | task | Mermaid fence in the repo-init template and the tooling site | - | - |
| 8 | `vergil-project/vergil-tooling` | task | Visuals convention, style snippet and templates on the tooling site | - | 1, 6, 7 |
| 9 | `vergil-project/vergil-tooling` | deployment | Release vergil-tooling | - | 5, 6, 7, 8 |
| 11a | `vergil-project/docs` | task | Mermaid fence in the `docs` site | - | - |
| 11b | `vergil-project/vergil-vm` | task | Mermaid fence in the vergil-vm site | - | - |
| 11c | `vergil-project/vergil-containers` | task | Mermaid fence in the vergil-containers site | - | - |
| 11d | `vergil-project/vergil-actions` | task | Mermaid fence in the vergil-actions site | - | - |
| 11e | `vergil-project/vergil-claude-plugin` | task | Mermaid fence in the vergil-claude-plugin site | - | - |
| 12 | `vergil-project/vergil-claude-plugin` | task | `epic-create` produces and keeps visuals by default | - | 8 |
| 13 | `vergil-project/vergil-claude-plugin` | task | `epic-rebase` regenerates the task graph in its draft | - | 8 |
| 14 | `vergil-project/vergil-claude-plugin` | deployment | Release vergil-claude-plugin | - | 9, 11e, 12, 13 |
| 15 | `vergil-project/docs` | task | Publish the Vergil architecture diagram | - | 1, 9, 11a |
| 16 | `vergil-project/.github` | task | Record the Mermaid size requirement in epic #1996 (Evolution entry, scope change on vergil-services#3) | - | - |
| doc-review | `vergil-project/vergil-tooling` | task | Documentation review: epic-visuals | - | 4, 11b, 11c, 11d, 14, 16 |
| retrospective | `vergil-project/.github` | retrospective | Retrospective: epic-visuals | - | doc-review |

- **No groups and no coordinated release.** The one real release order,
  vergil-tooling before vergil-claude-plugin (the skills call
  `vrg-diagram task-graph`), is carried by Task 14 being blocked by Task 9.
- **Task 15 before Task 4.** The sample stays at
  `epics/2053-epic-visuals/diagrams/` on `.github`'s `develop` from the time
  Task 1 merges, and Tasks 8 and 15 read it there. A `.github` PR cannot
  ship with the `docs` PR, so the deletion is its own task, once the
  published diagram has merged (§7.8).
- **No fixture run.** Nothing changes in `vrg-validate`, and the D2
  binary in the base image is covered by its invariant check (Task 2), so
  no fixture behaves differently.
- **No follow-on brainstorm task.** The follow-ons (§5) have no enabling
  chain this epic builds toward.

## Reset points

1. **After Task 2 merges (Task 3).** The human releases vergil-containers
   with `vrg-release`, which publishes the images.
2. **After Tasks 5–8 merge (Task 9).** The human releases vergil-tooling
   with `vrg-release`.
3. **After Tasks 12, 13 and 11e merge (Task 14).** The human releases
   vergil-claude-plugin with `vrg-release`.
4. **Task 16, Step 5.** The human posts the scope change on
   vergil-project/vergil-services#3 with `vrg-scope-change`, from their own
   shell.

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
- Modify: `docker/pins/pins.yml` (a `d2` entry, `active`, version
  `0.10.1`, `inducing_release: null`, and a `reason` saying it is a
  deliberate reproducibility hold, not a break-hold: rendered SVGs must
  not change until a human bumps the version. The schema's `active` is
  documented as a break-hold and has no state for a deliberate hold, so
  the `reason` carries the difference.)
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

- **Intro:** `vrg-diagram render` (Task 5) runs D2 inside the dev container,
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

### Task 5: `vrg-diagram render` (vergil-tooling)

§7.2. The command follows the CLI entry-point standard
(`docs/site/docs/standards/development/python/cli-entry-points.md`); model
it on `src/vergil_tooling/bin/vrg_change_class.py`.

**Files:**

- Create: `src/vergil_tooling/lib/diagram.py`
- Create: `src/vergil_tooling/bin/vrg_diagram.py` (`main`, first function,
  `@cli_main`; subcommand `render`)
- Modify: `pyproject.toml` (`vrg-diagram =
  "vergil_tooling.bin.vrg_diagram:main"`)
- Modify: `src/vergil_tooling/bin/vrg_validate.py` (move
  `_in_dev_container` to `src/vergil_tooling/lib/container.py` as
  `in_dev_container()` and import it in both commands; `vrg_validate.py`
  keeps `_in_dev_container` as a name bound to the imported function, so
  the existing tests that patch it there keep working unchanged)
- Modify: `docs/site/docs/reference/cli-tools-overview.md` (`### vrg-diagram`
  in `## Container tools`), `docs/site/docs/reference/index.md` (Container
  tools row)
- Create: `docs/site/docs/reference/dev/diagram.md`, and add it to the "CLI
  Tools" nav in `docs/site/mkdocs.yml`
- Test: `tests/vergil_tooling/test_diagram.py`,
  `tests/vergil_tooling/test_vrg_diagram.py`

**Interfaces:**

- Produces:
  - `diagram.render(d2: Path) -> Path` (writes `<name>.svg` beside the
    source; raises `DiagramError` on a D2 failure, with D2's stderr in
    the message);
  - `diagram.find_sources(root: Path) -> list[Path]` (every `*.d2` git
    does not ignore, tracked or not yet committed, through `git ls-files
    --cached --others --exclude-standard`, so a new source is found before
    its first commit);
  - `class DiagramError(Exception)`.
  - CLI: `vrg-diagram render [PATH ...]` (default: every source from
    `find_sources`); exit 0 on success, 1 on any problem, each problem
    printed on its own line naming the file. Finding no source to render
    is a problem: exit 1 with a message saying so, never a silent exit 0.

- [ ] **Step 1: Write the failing tests** in `test_diagram.py`:
  - `test_render_writes_svg_beside_source`;
  - `test_render_reports_d2_failure`: a source D2 cannot parse raises
    `DiagramError` carrying D2's stderr, and writes no SVG;
  - `test_find_sources_includes_untracked_source`: a new, uncommitted
    `.d2` is found, and an ignored one is not.
- [ ] **Step 2: Write the failing CLI tests** in `test_vrg_diagram.py`:
  `render` outside the container exits 1 with a message naming
  `vrg-container-run`; `test_render_with_no_sources_exits_1`: a repo with
  no `.d2` exits 1 with a message saying no source was found.
- [ ] **Step 3: Run them to see them fail.** Run:
  `vrg-container-run -- pytest tests/vergil_tooling/test_diagram.py
  tests/vergil_tooling/test_vrg_diagram.py -q`. Expected: FAIL.
- [ ] **Step 4: Implement** `lib/diagram.py`, the command and the move of
  `in_dev_container`. `render` runs `d2 --layout elk <src> <tmp>` and
  moves the result into place.
- [ ] **Step 5: Write the docs pages** listed above.
- [ ] **Step 6: Run the gate.** `vrg-container-run -- vrg-validate`.
  Expected: pass.
- [ ] **Step 7: Commit** with `vrg-commit --type feat --scope diagram`.

### Task 6: The delivery-table format and `task-graph` (vergil-tooling)

§7.2, §7.2.1, with the format of Global Constraints.

**Files:**

- Create: `src/vergil_tooling/lib/delivery_table.py`
- Modify: `src/vergil_tooling/bin/vrg_diagram.py` (subcommand `task-graph
  PLAN`)
- Modify: `docs/site/docs/reference/dev/diagram.md`
- Test: `tests/vergil_tooling/test_delivery_table.py`,
  `tests/vergil_tooling/test_vrg_diagram.py`

**Interfaces:**

- Consumes: the `vrg-diagram` command (Task 5).
- Produces:
  - `@dataclass(frozen=True) class Row: task: str; repo: str; kind: str;
    what: str; group: str; blocked_by: tuple[str, ...]`;
  - `delivery_table.parse(text: str) -> list[Row]` (raises
    `DeliveryTableError(rule: str, line: int)` on any break of the format);
  - `delivery_table.render_graph(rows: list[Row]) -> str` (the Mermaid
    `flowchart TD` block, fenced, without the markers; each node shows the
    task ID as written and its repo, and each blocker outside the table is
    a node of its own, styled apart);
  - `delivery_table.apply_graph(text: str) -> str` (inserts or replaces the
    block between the markers, directly after the table);
  - CLI: `vrg-diagram task-graph PLAN` rewrites the plan in place; exit 1
    with the `DeliveryTableError` rule and line on a bad table, the plan
    unchanged.

- [ ] **Step 1: Write the failing tests** in `test_delivery_table.py`:
  - `test_parse_reads_ids_refs_and_blockers` (plan IDs, `13a`, `D1`,
    `V1a`, `doc-review`, a full ref, `-`, and a full ref in `Blocked by`
    to a task outside the table);
  - `test_task_graph_draws_external_blocker`: a full ref in `Blocked by`
    that is not a row becomes one node, labelled with the ref and given the
    external class, with an edge to each task it blocks;
  - `test_task_graph_refuses_unknown_blocker`,
    `test_task_graph_refuses_range`, `test_task_graph_refuses_empty_cell`,
    `test_task_graph_refuses_duplicate_id`;
  - `test_task_graph_node_ids_are_safe_and_distinct`: `13a`, `doc-review`
    and `owner/repo#12` map to distinct node IDs matching
    `^[A-Za-z][A-Za-z0-9_]*$`, and each label shows the ID as written and
    its repo;
  - `test_render_graph_draws_one_edge_per_blocker`, from blocker to task;
  - `test_apply_graph_is_idempotent` and
    `test_apply_graph_replaces_stale_block`.
- [ ] **Step 2: Run them to see them fail** (RED).
- [ ] **Step 3: Implement** until they pass (GREEN).
- [ ] **Step 4: Document** the subcommand and the format's summary in
  `reference/dev/diagram.md` (the full format is Task 8's convention page).
- [ ] **Step 5: Run the gate** and **commit** with `vrg-commit --type feat
  --scope diagram`.

### Task 7: Mermaid fence in the repo-init template and the tooling site (vergil-tooling)

§7.6.

**Files:**

- Modify: `src/vergil_tooling/lib/repo_init.py` (`render_mkdocs_yml`: the
  fence block of Global Constraints in place of the bare
  `pymdownx.superfences` line, and `theme.custom_dir: overrides`; and a
  new renderer and file writer for `docs/site/overrides/main.html`, the
  theme override of Global Constraints, written beside `mkdocs.yml` at
  repo init)
- Modify: `docs/site/mkdocs.yml` (the same block and `custom_dir`)
- Create: `docs/site/overrides/main.html` (the same override)
- Test: `tests/vergil_tooling/test_repo_init.py` (`TestRenderMkdocsYml`,
  and a test class for the override renderer and its writer)

- [ ] **Step 1: Write the failing tests:**
  `test_superfences_has_mermaid_fence` and
  `test_own_docs_site_has_the_same_mermaid_fence`, on the pattern of
  `test_own_docs_site_confines_snippets_the_same_way`;
  `test_mermaid_runtime_is_pinned_with_integrity`, for both the template
  and the tooling site: the override loads the UMD runtime of Global
  Constraints at its exact URL with its integrity hash, before
  `{{ super() }}`; `test_repo_init_writes_theme_override`: repo init
  writes `docs/site/overrides/main.html` and sets `custom_dir`; and
  `test_own_docs_site_override_matches_template`: the committed
  `docs/site/overrides/main.html` is byte-identical to the override
  renderer's output.
- [ ] **Step 2: Run them to see them fail** (RED).
- [ ] **Step 3: Make both changes**; the tests pass (GREEN). Then make the
  one-time check of Global Constraints on the tooling site's built pages.
- [ ] **Step 4: Run the gate** (its docs build is strict) and **commit**
  with `vrg-commit --type feat --scope repo-init`.

### Task 8: Visuals convention, style snippet and templates (vergil-tooling)

§7.5. The tab row is full (seven entries), so every page goes under
Standards.

**Files:**

- Create: `docs/site/docs/standards/visuals.md`, in the Standards ›
  Authoring nav next to `markdown-authoring.md`: the two tiers and
  placement (§7.1); the required visuals and the waiver, a line of prose
  where the diagram would be (§7.4); the delivery-table format, verbatim
  from Global Constraints; the rule that a skill editing a plan's delivery
  table reruns `vrg-diagram task-graph` in the same commit, only when the
  plan carries the graph markers, worded as Global Constraints words it
  (a plan without them is left alone and its table never converted); how
  the brainstorm shows a diagram in the visual companion (a screen loading
  mermaid.js pinned to 11.17.2 for Mermaid; `vrg-diagram render` and the
  SVG for D2); the Forgejo-first design goal (§3.2); and how to render,
  and to re-render before publishing.
- Create: on the same page, the **shared D2 style** as a copyable block:
  one fill colour per layer (host, VM, containers, forge), taken from the
  sample's colours (`epics/2053-epic-visuals/diagrams/vergil-architecture.d2`
  on `.github`'s `develop`), with the note that each `.d2` copies it in and
  nothing enforces it.
- Create: `docs/site/docs/standards/visuals-templates/` with
  `context.md`, `architecture.md` and `problem-solution.md` (each a D2
  source using the style, and its rendered SVG beside it), and
  `flow.md`, `sequence.md` and `state.md` (each a Mermaid block); a nav
  group under the convention page.
- Modify: `docs/site/mkdocs.yml` (the Standards › Authoring nav entries;
  the site has no Standards index page), and add a link from
  `docs/site/docs/standards/markdown-authoring.md` to the convention page
  if the docs navigation check needs one to reach the new pages.

- [ ] **Step 1:** write the pages; render the three D2 templates with
  `vrg-container-run -- vrg-diagram render`.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` passes: the docs
  build and the nav check (no orphans).
- [ ] **Step 3:** commit with `vrg-commit --type docs --scope standards`.

### Task 9: Release vergil-tooling (deployment)

- **Intro:** the plugin skills (Tasks 12–13) and the `docs` diagram
  (Task 15) need `vrg-diagram` installed.
- **Preconditions:** `vrg-release-record check
  vergil-project/vergil-tooling#<T>` exits 0 for Tasks 5, 6, 7 and 8.
- **Procedure:** the release-record checks alone; the release itself
  installs the tooling on the host and every running VM.
- **Acceptance:** the checks pass; the result records the release version.

### Tasks 11a–11e: Mermaid fence in each docs site

One PR per repo (§7.6), each the same change.

**Files:** `docs/site/mkdocs.yml` in `docs` (11a), `vergil-vm` (11b),
`vergil-containers` (11c), `vergil-actions` (11d) and
`vergil-claude-plugin` (11e): the fence block of Global Constraints in
place of the bare `- pymdownx.superfences` line, and
`theme.custom_dir: overrides`; and a new `docs/site/overrides/main.html`
in each, identical to the one Task 7 adds (the same URL and hash).

- [ ] **Step 1:** make the change, then make the one-time check of Global
  Constraints on the site's built pages.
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
  - steps 4 and 7 (spec pushback, around 1181–1188; plan pushback and
    alignment, around 1268–1284): point to the two round rules in
    `references/design-review-rounds.md` (below), without restating them;
  - step 6 (plan, around 1189–1267): the delivery table follows the format
    on the convention page, and the plan carries the generated graph
    (`vrg-container-run -- vrg-diagram task-graph <plan>`) or a waiver
    line the human asked for;
  - step 9 (docs PR): before validating, if
    `epics/<N>-<slug>/diagrams/` holds any `.d2` source, re-render only
    those, each named by explicit path (`vrg-container-run -- vrg-diagram
    render <path> …`); an epic with no `.d2` (a Mermaid-only one) skips
    the render. Then, if the plan carries the graph markers, rerun
    `task-graph`, and commit any change.
- Modify: `skills/epic-create/references/design-review-rounds.md`, the one
  place both `epic-create` and `epic-rebase` run their rounds from:
  - its step 4 (the walk-through): the main session checks that each
    diagram agrees with the document under review, opening any
    `diagrams/*.d2` it embeds, and raises any disagreement as a finding;
  - before its step 5 (the round commit): a round that changes the
    delivery table of a plan carrying the graph markers reruns
    `task-graph` so the graph is in the round commit; a plan without them
    is left alone, as Global Constraints says.
- Modify: `docs/superpowers-policy.md` §3 (the brainstorm's context
  diagram in the companion is a deliberate override of brainstorming's
  just-in-time offer).
- Modify: `docs/site/docs/skills/index.md` (the epic-create section, around
  lines 99–173).

- [ ] **Step 1:** make the edits. Check that every instruction the edits
  add to call `task-graph` is conditioned on the plan carrying the graph
  markers.
- [ ] **Step 2:** `vrg-container-run -- vrg-validate` passes (links and
  anchors included).
- [ ] **Step 3:** commit with `vrg-commit --type feat --scope epic-create`.

### Task 13: `epic-rebase` regenerates the task graph in its draft (vergil-claude-plugin)

§7.4, "keeping the graph current".

**Files:**

- Modify: `skills/epic-rebase/SKILL.md`, `## The draft` (around lines
  261–296): when the draft changes the delivery table of a plan carrying
  the graph markers, rerun
  `vrg-container-run -- vrg-diagram task-graph <plan>` before the draft
  commit, so the human reviews a current graph. A plan without the
  markers, such as one written before the format, is left alone: the
  draft neither runs `task-graph` on it nor converts its table, and the
  progress comment says the plan has no graph to regenerate.
- Modify: `skills/epic-rebase/SKILL.md`, `## Close, approve, rebuild and
  apply`, step 1: after the human's edits and any merge-review fix, and
  before `vrg-design-approval` is asked for, rerun `task-graph` on the plan
  if it carries the graph markers, and commit any change, so the graph is
  part of what the human approves and no edit follows the approval.
- Modify: `docs/site/docs/skills/index.md` (the epic-rebase section, around
  lines 431–475).

- [ ] **Step 1:** make the edits. Check that neither edited step calls
  `task-graph` on a plan without the graph markers.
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
  `architecture.d2` and the rendered `architecture.svg` beside it.
  The `.d2` starts from the sample (`vrg-git -C
  ~/dev/projects/vergil-project/.github show origin/develop:epics/2053-epic-visuals/diagrams/vergil-architecture.d2`),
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
  build and the nav check).
- [ ] **Step 3:** commit with `vrg-commit --type docs --scope platform`.

A link from the org profile README is a nice-to-have (§7.8) and not part of
this task.

### Task 4: Delete the sample diagram once it is published (.github)

§7.8. Exactly one copy is maintained, the one Task 15 published.

- **Precondition:** Task 15 is closed (its PR merged).

**Files:**

- Delete: `epics/2053-epic-visuals/diagrams/vergil-architecture.d2` and
  `vergil-architecture.svg` (the directory goes with them)

- [ ] **Step 1:** delete the files; `vrg-container-run -- vrg-validate`
  passes.
- [ ] **Step 2:** commit with `vrg-commit --type docs --scope epic-2053`.

### Task 16: Record the Mermaid size requirement in epic #1996 (.github)

§7.7. This epic changes nothing in the Forgejo build. Epic #1996 is in
execution, so the requirement goes in two places: an appended Evolution
entry in its plan, which the design-approval guard passes without
approval, and a scope change on the issue that builds its forge,
vergil-project/vergil-services#3, since that task runs from its issue body
and not from the plan.

**Files:**

- Modify: `epics/1996-local-forgejo-macbook/plan.md`: append only, to its
  `## Evolution during execution` section, a dated entry saying that the
  fleet's Forgejo must render Mermaid sources as large as the fleet's
  largest generated task graph, setting `[markup]
  MERMAID_MAX_SOURCE_CHARACTERS` as needed (default 5000), with a link to
  this epic. Nothing else in the file changes.

- [ ] **Step 1:** first check that epic #1996 has no open rebase task
  (`vrg-epic-audit --epic vergil-project/.github#1996`, any open child whose
  body has a `Rebase task:` line). If one is open, stop for the human: the
  requirement goes through that rebase instead.
- [ ] **Step 2:** check vergil-project/vergil-services#3. If it is closed
  (its PR merged), stop for the human: the requirement then needs a task of
  its own under epic #1996 instead of a scope change.
- [ ] **Step 3:** append the Evolution entry; `vrg-container-run --
  vrg-validate` passes.
- [ ] **Step 4:** commit with `vrg-commit --type docs --scope epic-1996`.
- [ ] **Step 5 (human-run):** draft the scope change for
  `vergil-project/vergil-services#3` with `vrg-ruling draft-scope --issue
  'vergil-project/vergil-services#3' --text-file <file>` (the same
  requirement, naming the key and its default), run from the
  vergil-services main clone, since `draft-scope` runs only in a clone
  whose `origin` is the issue's repo (it pushes a draft ref and edits no
  file there), and hand the human
  the command it prints. The human runs `vrg-scope-change --issue
  'vergil-project/vergil-services#3'` in their own shell. Task 16 is done
  only once the scope change is posted.

### Documentation review and retrospective

- **Documentation review** (`Plan task: doc-review`, vergil-tooling, title
  `Documentation review: epic-visuals`), blocked by Tasks 4, 11b, 11c,
  11d, 14 and 16. Check that the convention page, the `vrg-diagram`
  reference and the CLI overview match what shipped;
  fix those in this task's own PR. Check the plugin's skills index and
  superpowers policy, and the vergil-containers tool lists, against what
  shipped; spawn a same-repo doc task for any that drifted.
- **Retrospective** (`Plan task: retrospective`, `.github`, `--kind
  retrospective`, title `Retrospective: epic-visuals`), blocked by the
  documentation review. Authored with `epic-retrospective`; its merge
  closes the epic.

## Evolution during execution

**2026-12-09: a security-class task added to unblock Task 3's release.** Task vergil-project/vergil-containers#1115 ("Suppress the two new tar-8-only node-tar findings in .trivyignore", merged as vergil-containers PR #1116) was added under the epic to unblock Task 3's vergil-containers release, after its release PR failed the image vulnerability gate on a newly published finding unrelated to this epic. Authority: the human's ruling recorded on the epic, `Human ruling: security: 1 findings: file — vergil-project/vergil-containers#1115`, <https://github.com/vergil-project/.github/issues/2053#issuecomment-7523264681> (2026-12-08T16:19:59Z).
