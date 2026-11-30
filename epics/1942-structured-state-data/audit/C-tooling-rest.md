# Audit C: vergil-tooling, everything not covered by the other auditors

Scope: `vergil-tooling/src/vergil_tooling/{bin,lib}` except the excluded families
listed in the brief. I also treated `lib/epics.py`, `lib/epic_*.py`,
`bin/vrg_epic_*`, `bin/vrg_issue_*`, `bin/vrg_submit_pr.py`, `bin/vrg_ruling*`,
`bin/vrg_reword.py`, `bin/vrg_scope_change.py`, `bin/vrg_change_class.py`,
`bin/vrg_audit_approve.py`, `bin/vrg_await.py` and `bin/vrg_release*.py` as out of scope,
because they belong to the epic, PR, ruling and release families. `lib/proxies.py`
is not on the exclusion list, so it is covered here (C12). The epic auditor may
also report it.

Method: grep across about 200 in-scope files for `splitlines`, `re.*`,
`partition`, `startswith`, markers and `vrg-*` subprocess calls, then reading
every hit that consumes text. Every `path:line` below is from code I read.
Paths are relative to `vergil-tooling/src/vergil_tooling/`.

Priority key: **P1** = our own text drives control flow; **P2** = our own text
used for reporting, advice or state with limited blast radius; **P3** = text
from a third party or a human, or low impact.

---

## Part 1: Text we produce and parse ourselves (conversion candidates)

### C1. vrg-update-deps parses the human-readable stdout of `vrg-issue-create` (P1)

- **Parser:** `lib/update_deps/pr.py:38-39` (`_CREATED_RE = r"Created (https://github\.com/\S+/issues/\d+),"`), used at `lib/update_deps/pr.py:528-538`.
- **Producer:** `bin/vrg_issue_create.py:215`, which prints `f"Created {url}, linked under epic {epic.slug}{…container_note…}."`.
- **Carrier:** stdout of a child `vrg-issue-create` process (`pr.py:506-518`).
- **Mechanism:** a regex search over the whole stdout.
- **Who produces:** ours.
- **Decisions:** the fix-task URL is recorded on the context and linked into the PR body (`_link_fix_task`, `pr.py:542-546`). With no match the run raises `UpdateDepsError` and reports that no fix task was filed, even though the issue **was** created.
- **Failure modes:** rewording the success sentence (for example dropping the comma, which is the anchor) breaks it. A GHES host or any host other than `github.com` never matches. A failed match after a successful create leaves an orphan issue, and the next run makes a duplicate unless adoption by title finds it (`pr.py:425-460`). Tests pin the string on both sides separately (`tests/vergil_tooling/test_update_deps_pr.py:804,838,1180`, `tests/vergil_tooling/test_vrg_issue_create.py:307`), but no shared contract ties them together.
- **JSON alternative:** none. `vrg-issue-create` has no `--json`; I grepped and found none.
- **Direction:** add `vrg-issue-create --json`, emitting `{schema, url, number, repo, epic}`. Better still, call the library function in-process instead of spawning the CLI.

### C2. vrg-update-deps reconstructs vrg-validate's stages from its rendered progress output (P2, borderline P1)

- **Parser:** `lib/update_deps/failure.py:27-31` (ANSI strip, `_STAGE_START_RE` matching `→ <name>  starting...` or `::group::<name>`), `:44-47` (closing-line regex on `✓⚠✗`), `:50-76` (stage state machine), `:79-84` (summary starts at a 45-char `─` rule).
- **Producer:** `lib/progress.py:53-59` (`_SYMBOLS`), `:278` (`_RULE`), `:335-341` (`_status_line`), `:359` (plain start line), `:395-401` (GHA renderer). Format choice is in `lib/progress.py:225-231` (TTY gives rich, GHA gives gha, anything else gives plain). The run is `lib/update_deps/validate.py:11-17` (`vrg-container-run -- vrg-validate`).
- **Carrier:** captured stdout of `vrg-container-run -- vrg-validate`.
- **Who produces:** ours (the renderer). Stage bodies are third-party tool output.
- **Decisions:** which lines go into the PR body, the fix-task body and the release comment (`failure.py:87-108`), and the heading that names the failing stage(s). If no stage is found, it falls back to the raw tail.
- **Failure modes:** a stage name with whitespace (`\S+`) never opens. Tool output inside a stage that begins with `✓ <same-name>` closes the stage early. The parse depends on the renderer that `detect_format()` picks inside the container: a rich renderer, which would be chosen if stdout looked like a TTY, has no markers, so the parse falls back to the raw tail without saying why. I did not verify whether the container path can allocate a TTY. Any cosmetic change to the plain renderer (two spaces, the arrow, `starting...`) silently breaks isolation. `interrupted` shares `✗`, so it is counted as failed, which is correct but coincidental.
- **JSON alternative:** none for progress. vrg-validate already writes a transcript and a validate record (`validate_record`, out of scope), but they are not used here.
- **Direction:** have vrg-validate emit a machine stream (`--events-json`: NDJSON `{schema, stage, event: start|line|end, status, elapsed, error}`) or write a per-stage result file such as `build/vrg-validate/stages.json` with output paths. update-deps then reads that file and never scrapes the rendering.

### C3. vrg-container-run writes its own banner to stdout, so callers must dig JSON out of mixed output (P1)

- **Producer:** `bin/vrg_container_run.py:198-211` prints `Language:`, `Image:`, `Command:`, `Conan:`, `Window:`, `Network:` and `---` to **stdout** before the wrapped command runs.
- **Parsers:**
  - `lib/update_deps/updaters/cargo.py:145-163` takes the docstring's assumption that "the last non-blank line is the document", then `json.loads(lines[-1])` on `cargo metadata` output.
  - `lib/update_deps/updaters/npm.py:232-238` skips lines until the first line that starts with `{`, then parses the rest as `npm outdated --json`.
- **Carrier:** stdout of `vrg-container-run -- <tool --json>`.
- **Who produces:** mixed. Our banner contaminates third-party JSON.
- **Decisions:** which dependencies update (cargo metadata) and which are outdated (npm), so this is control flow.
- **Failure modes:** any trailing line after cargo's JSON (a warning on stdout, a future banner footer) breaks the parse. In npm, a banner line beginning with `{` (for example a `Command:` value is not, but a future field could be) would be taken as the JSON start. Multi-document output is not detected. The `---` separator is never used as a delimiter. Every new caller has to rediscover this.
- **JSON alternative:** the wrapped tools already emit JSON. Only our banner is in the way.
- **Direction:** send the banner to stderr (or suppress it with `--quiet` / when stdout is not a TTY), so stdout is exactly the wrapped command's stdout. This is a one-line contract fix that removes both heuristics. It also helps `lib/version.py:899-915` and every other `vrg-container-run` caller (`lib/lang_scaffold.py`, `lib/changelog.py`, `lib/update_deps/updaters/{repo_hook,python_uv}.py`).

### C4. Cached-image identity is encoded in the image tag and parsed back by regex (P1)

- **Producer:** `lib/container_cache.py:642-660` (`cache_image_tag`: `<base_repo>:<base_tag>--<sanitized_branch>--<sanitized_repo>.<hash8>`), with sanitizers at `:602` and `:613`.
- **Parsers:**
  - `lib/container_cache.py:668-679` (`_CACHE_REF_RE`, `_LEGACY_CACHE_REF_RE`) and `:690-713` (`parse_cache_image_ref`).
  - `lib/container_cache.py:733-764` (`find_cached_image`: a per-call regex over `images --format {{.Repository}}:{{.Tag}}`).
  - `lib/cache_prune.py:85-115` (`list_cache_images`, from `images --format '{{.Repository}}:{{.Tag}}\t{{.ID}}'`).
  - `bin/vrg_container_cache.py:211-227` (`clean-all`: `doomed = [... if "--" in line.split(":")[-1]]`).
- **Carrier:** container-runtime image references.
- **Who produces:** ours. The runtime only stores the string.
- **Decisions:** reusing a cached image, pruning images of "finished" branches (`cache_prune`), and `clean-all` deletion.
- **Failure modes:**
  - **`clean-all` deletes any local image whose tag contains `--`, from any repository**, not just vergil cache images. The heuristic ignores `parse_cache_image_ref`. The test (`tests/vergil_tooling/test_vrg_container_cache.py:575-588`) only shows the happy case.
  - The branch is sanitized lossily (`feature/1-x` and `feature-1-x` both read `feature-1-x`, as documented at `container_cache.py:694-697`), so prune and reuse decisions are made on a lossy key.
  - `base_image.split(":")` (`:650-651`, `:745-746`) mis-splits a registry with a port (`host:5000/img:tag`).
  - `find_cached_image` returns `None` when the runtime fails to list images (`:757-758`), so a runtime failure looks like "no cache" and forces a rebuild.
  - A legacy format already needed a second regex (`#4162`), which shows the format is not versioned.
- **JSON alternative:** OCI labels. Write `--label`/`--change "LABEL vergil.cache={json}"` (schema, repo, branch unsanitized, hash, tooling) at commit, and read them with `images --format json` / `image inspect --format '{{json .Config.Labels}}'`.
- **Direction:** keep the tag as an opaque unique name. Make the label JSON the source of truth for identity. Make `clean-all` select by label.

### C5. Cached image's tooling release stored as the image commit message (P2)

- **Producer:** `lib/container_cache.py:1029` (`commit += ["--message", _tooling_message(label)]`), `:1074-1078` (`"vergil-tooling " + label`).
- **Parser:** `lib/container_cache.py:1095-1110` (`cached_tooling`: `image inspect --format {{.Comment}}`, `startswith("vergil-tooling ")`).
- **Who produces:** ours.
- **Decisions:** the remediation advice when a line pin cannot be resolved offline (`container_cache.py:1152-1170`, `bin/vrg_container_cache.py:184`): whether the cached release is an exact tag that can be pinned.
- **Failure modes:** any other tool that sets a commit message, or a format change, makes this read `None` silently. An inspect failure also reads `None`.
- **Direction:** fold this into the C4 label JSON (`tooling`, `pin`, `sha`).

### C6. repo-init resume reads its own `chore(init): step N -` commit subjects (P1)

- **Producers:** `lib/repo_init.py:1345, 1573, 1625, 1654` (`git commit -m "chore(init): step N - …"`).
- **Parser:** `lib/repo_init.py:29` (`_CHECKPOINT_RE = r"chore\(init\): step (\d+) -"`, unanchored `search`), `:121-128` (`detect_completed_steps`), called at `:2049-2056` on `git log --oneline`.
- **Carrier:** git history (commit subjects).
- **Who produces:** ours, but the history is shared with humans.
- **Decisions:** which wizard steps are **skipped** on resume (`ctx.completed_steps`, `:2062`, used for example at `:1112-1147`, `:1449`).
- **Failure modes:** unanchored `search`, so a revert (`Revert "chore(init): step 3 - …"`), a squash subject or a human commit quoting the text counts as completion. A failure of `git log` is swallowed into `""` (`:2053-2055`). `_check_remote_steps` swallows every `CalledProcessError` of `gh repo view` as "step 1 not done" (`:2017-2028`), which is a silent failure per CLAUDE.md. The guard against unrelated repos (`:2047-2050`) exists only because the marker is not tied to the target.
- **JSON alternative:** none.
- **Direction:** record progress in a versioned state file (for example `.vergil/repo-init.json`: `{schema, repo, steps:{n:{sha, at}}}`) or in git trailers (`Vergil-Init-Step: 3`, read with `git log --format=%(trailers:key=…)`). Distinguish "gh said not found" from other failures.

### C7. The generated ci.yml is parsed back with indentation regexes instead of a YAML parser (P1)

- **Producer:** `lib/repo_init.py:573` (`render_ci_workflow`), written at `:1605-1606`.
- **Parser:** `lib/github_config.py:755-786` (`_CI_JOB_RE = r"^ {2}([a-z][a-z0-9_-]*):\s*$"`, `_CI_USES_RE = r"^ {4}uses:…"`, a line state machine), used at `:851` and `:917`.
- **Who produces:** ours (repo-init's template). Later the file may be hand-edited.
- **Decisions:** `unproducible_ci_yaml_contexts`: repo-init **fails** when a required status context cannot be produced by the jobs found.
- **Failure modes:** depends on exact two- and four-space indentation, unquoted keys, and `uses:` being the first key after the job line (`current = None` after the first `uses`). A job with `uses:` after another key at four-space depth still works, but a job with a comment line, a quoted key, a flow mapping, or a different indent is invisible, so contexts are reported unproducible (a false failure) or missed. Third-party YAML would need a real parser anyway.
- **JSON alternative:** `yaml.safe_load` (PyYAML is already a dependency: `lib/package/nfpm.py:222` uses `yaml.safe_dump`).
- **Direction:** parse with `yaml.safe_load` and read `jobs.<id>.uses`. Optionally have repo-init emit the job-to-workflow map it rendered, so the check needs no parse at all.

### C8. Ad-hoc in-guest probe protocols that vrg-vm writes and parses itself (P1)

All of these are shell scripts **we author**, run over the VM transport, whose stdout we then parse:

| Probe | Producer (script) | Parser | Protocol |
|---|---|---|---|
| Occupancy and fingerprint | `lib/vm_guest.py:822-848` (`_OCCUPANCY_SCRIPT`), `:858` (`_FINGERPRINT_PROBE`) | `lib/vm_guest.py:853, 860, 868-899` | regex `agents=(\d+)\s+humans=(\d+)` searched anywhere in stdout; `^fingerprint=(.*)$` |
| Guest settings read | `lib/vm_guest.py:503-508` (`_READ_GUEST_SETTINGS`) | `lib/vm_guest.py:535-546` | first line is the status `missing`, `unreadable` or `ok`, then the JSON content |
| Login PATH update | `lib/vm_guest.py:304-321` | `lib/vm_guest.py:335-342` | single token `changed` or `unchanged` |
| Prune capability | `lib/vm_guest.py:414-420` (`_PRUNE_PROBE`) | `lib/vm_guest.py:443-460` | single token `absent`, `ok` or `no-prune` |
| Apt leftovers | `lib/vm_packages.py:194-198` | same | echo of each existing path, filtered against the known set |

- **Who produces:** ours.
- **Decisions:** the occupancy probe gates destructive VM actions. Its docstring cites GHSA-ch78-r3p7-2wmx: an occupied VM must never read as unoccupied. The fingerprint drives "needs-rebuild". The settings status gates plugin refresh. PATH drives reconnect.
- **Failure modes:** the occupancy regex uses `search`, so any earlier line on stdout (a login banner or a motd echo on stdout) that contains `agents=1 humans=0` would win. The fingerprint regex is `MULTILINE` with `(.*)`, so a value that is not hex is accepted and simply compares unequal. Each probe re-invents framing (status-line-then-body, single tokens, `key=value`), and none carries a version, so an old guest tooling paired with a new host has no way to signal "unknown protocol". The handling is good: unknown tokens raise or warn rather than passing silently.
- **JSON alternative:** none yet. The guest has vergil-tooling installed, and `vrg-vm-resolve-session --list-json` (`bin/vrg_vm.py:3126, 3141`) shows that the pattern already exists.
- **Direction:** one guest-side command, `vrg-vm-probe --json` (or `python3 -c` emitting `json.dumps`), that returns `{schema, occupancy:{agents,humans}, fingerprint, settings:{status, content}, login_path, prune}`. The host checks `schema`.

### C9. VM state persisted as single-value text files (P2)

- **Producers and parsers:**
  - tooling tag: written by `lib/vm_guest.py:30, 271-272`; read by `:393-394` (`cat … || true`, empty read as absent, then `fallback_tag`).
  - dev ref: written by `lib/vm_packages.py:160-162`; read by `:165-170`.
  - spec fingerprint `/etc/vergil/vm-spec.fingerprint`: written by `lib/vm_guest.py:776-792` (`stamp_fingerprint`, plus cloud-init at create); read by `:756-770`, `lib/vm_cloud.py:536`.
  - cloud state dir `zone`, `volume_id`, `host`: written by `lib/vm_cloud.py:774-775, 848`; read by `:893-922`.
- **Who produces:** ours.
- **Decisions:** which tooling version an update installs, whether a box is a dev install, drift and rebuild, and which zone, volume or host to act on.
- **Failure modes:** a missing file, an empty file and an unreadable file collapse together in the guest reads (`2>/dev/null || true`). That is deliberate and documented, but it means a corrupted tag file falls back to the host's guess. The state is split across several files with no atomic multi-value update (the cloud state). There is no schema to migrate.
- **JSON alternative:** Lima already gets a JSON sidecar (`lib/lima.py:325`, `vergil-meta.json`), which is the model to follow.
- **Direction:** one `~/.config/vergil/vm-state.json` in the guest (`{schema, tooling_tag, dev_ref, spec_fingerprint}`) and one `state.json` in the cloud state dir.

### C10. `app.env` written as `APP_ID=…` and read back with a lenient hand parser (P1)

- **Producer:** `lib/vm_guest.py:91-95` (writes `f"APP_ID={identity.app_id}\n"`).
- **Parser:** `lib/github.py:233-247`: split on lines, skip `#`, `split("=", 1)`, strip.
- **Who produces:** ours (VM provisioning). On a host it may be hand-made.
- **Decisions:** whether App credentials are configured (`return None` means no App identity), which affects every authenticated `gh` and `git` call.
- **Failure modes:** malformed lines are skipped silently. Quoted values (`APP_ID="123"`) keep their quotes. A missing `APP_ID` returns `None` (no App), with no error saying the file exists but is unusable. Compare `lib/conan_token.py:90-118`, which parses its own `conan.env` strictly and fails loudly. That is the right model.
- **Direction:** JSON (`app.json` `{schema, app_id}`). At minimum, make the parse strict and loud, as conan_token does.

### C11. identity-mode file: an unparseable value silently falls through (P2)

- **Producer:** `lib/vm_guest.py:123-140` (writes `f"{mode}\n"` to `~/.config/vergil/identity-mode`).
- **Parser:** `lib/identity_mode.py:117-125` (`_parse_mode`: an unknown value becomes `None`), `:131-146`, `:186-197`.
- **Who produces:** ours.
- **Decisions:** the identity mode (human, user or audit), which drives every wrapper allowlist.
- **Failure modes:** by design, "a present-but-unparseable value … means fall through". On an audit VM, a corrupted mode file therefore resolves through `app.pem` to **USER**, a different and broader role, with no error. It is a single token, but it is security-relevant.
- **Direction:** keep it a single token if shell `export` needs it, but treat "present and unparseable" as an error, or move to JSON plus a generated shell line.

### C12. Epic proxy links: `Primary:` / `Proxy:` lines in issue bodies and comments (P1)

- **Producers:** `lib/proxies.py:64-72` (`primary_line`, `proxy_line`).
- **Parsers:** `lib/proxies.py:47-53` (regexes), `:91-97` (`_marker_lines`: any line that starts with the marker), `:132-142` (`_primary_in_body`), `:145-170` (`proxies_of` over trusted comments).
- **Carrier:** GitHub issue body and comments (markdown).
- **Who produces:** ours, in human-visible and human-editable text.
- **Decisions:** the cross-org proxy and primary link that epic tooling follows.
- **Failure modes:** a trusted human comment with a prose line that starts with `Proxy:` (for example "Proxy: see above") raises `ProxyLinkError`, which breaks every read of the primary's proxies. A second `Primary:` line in an edited body is fatal. Both failures are loud (good), but they are triggered by prose.
- **Direction:** use the fleet's machine-record convention (a fenced JSON block or HTML-comment JSON with a schema). This should align with whatever the epic and issue_body auditors propose.

### C13. Release-identity check parses our own package file names (P1)

- **Parsers:** `lib/package/index/published.py:56-59` (`_DEB_FILE`, `_RPM_FILE`), `:78-85` (`parse_filename`), `:89-105` (`published`); `lib/package/index/collect.py:120-133` (asset-name regexes per revision); `:184-186` (`package_names` by suffix).
- **Producer:** nFPM naming driven by our config (`naming.package_name` / `package_version`), uploaded as release assets.
- **Who produces:** mixed. The tool is third-party, but every field comes from our config.
- **Decisions:** `check_unpublished` **refuses a release** whose identity was already published (`published.py:108-125`).
- **Failure modes:** the regex assumes Debian names and versions have no `_`, and rpm versions and releases have no `-` (`published.py:56-57`). A name the regex cannot read raises, which blocks every later release of the product until fixed.
- **JSON alternative:** a partial one already exists. Each packaged release attaches `packages-manifest.json` (`collect.py:40, 189-200`), but it carries only `fmt/arch/suite` (`published.py:72-75`).
- **Direction:** extend `packages-manifest.json` (versioned) with each artifact's `{name, version, release, arch, filename, sha256}`, and read identities from it instead of from file names.

### C14. vergil-python runtime version string read back from the package indexes (P2)

- **Parser:** `lib/update_deps/vergil_index.py:45-49` (`_SERIES_PKG_RE`, `_SERVED_RE = r"^(\d+\.\d+\.\d+)\+(\d+)(?:\.(\d+\.\d+\.\d+))?$"`).
- **Producer:** our package naming (`<cpython>+<pbs>[.<repo-version>]`) published into apt and rpm indexes that we generate (`lib/package/index/`).
- **Decisions:** which runtime patch update-deps pins, or holds back.
- **Failure modes:** any naming change needs a lockstep regex change, and a version the regex does not match is not a served patch.
- **Direction:** the index site already publishes `index-generations.json` with `SCHEMA = 1` (`lib/package/index/generations.py:47-48`). Publish a sibling `runtimes.json` (`{schema, series:{x.y:{cpython, pbs, per_index}}}`) and read that. Debian version strings stay as they are, because that format is mandatory.

### C15. Install log lines filtered by the prefix `vergil-tooling:` (P2)

- **Producer:** `lib/tooling_install.py:238-249` (`_fail` prefixes `vergil-tooling:`), plus the install script's own log lines.
- **Parser:** `lib/vm_packages.py:51, 97-101` (`_print_log`: lines that start with `_LOG_PREFIX`).
- **Decisions:** reporting only (which lines of the uv install stderr are shown).
- **Direction:** fine as is, or emit NDJSON on a separate fd if the install starts reporting structured results such as the tag or SHA installed.

### C16. Warmup-skip marker line in captured container build output (P2)

- **Producer:** `lib/container_cache.py:278` (`WARMUP_SKIPPED_MARKER = "VRG-WARMUP-SKIPPED:"`), `:311`.
- **Parser:** `lib/container_cache.py:337-346`, used at `:1025`.
- **Decisions:** reporting only (prints a NOTICE).
- **Direction:** low priority. A marker line is acceptable for a log notice.

### C17. Managed regions inside human co-owned files: begin/end markers (P2, not JSON candidates)

- **CLAUDE.md template region:** producer `lib/repo_init.py:424-440`; markers `lib/repo_config.py:483-484`; parser `:494-625` (`claude_md_marker_lines`: exactly one begin then one end, else an explicit error. Strict and good).
- **.gitignore fence:** producer `lib/gitignore.py:137-150` (`render_block`); parser `:153-176` (`parse`). A begin marker with no end marker becomes "no fence", and every line is treated as repo-local (`:159-172`). `check` then reports it, but `sync` would add a second fence after the orphaned begin line. The begin marker is matched by prefix only, because the descriptor varies (`:23-26`).
- **Generated MQSC methods:** `bin/vrg_generate_commands.py:538-592` (`source.index(marker)` raises `ValueError` if the marker is missing, which is loud). An end marker before the begin marker is not checked.
- **Who produces:** ours (markers), inside files whose format is fixed (markdown, gitignore, source).
- **Direction:** these cannot become JSON. Standardize one marker grammar with a version and descriptor (`vergil:managed:<id>:v1:begin`), and optionally a sidecar manifest (`.vergil/managed.json`: `{path, region_id, template_version, sha256}`). Drift detection then compares a hash rather than re-deriving the template. Make the gitignore malformed-fence case an explicit error, as the CLAUDE.md parser already does.

### C18. Docs: line-editing a generated mkdocs.yml and reading release-note headers (P2)

- `lib/docs.py:166-209` (`patch_nav`): finds `- Release Notes:` and `releases/index.md` by `startswith` / substring in `mkdocs.yml`, and rewrites the lines by indentation. If either anchor is missing it **returns silently** (`:186-187`), which is a silent no-op. Producer: `lib/repo_init.py:1644` (mkdocs.yml template). Direction: `yaml` round-trip (ruamel, to keep comments) or a generated `nav` include file.
- `lib/docs.py:18, 36-54` (`collect_releases`): `^#\s+Release\s+(\S+)\s+\((\d{4}-\d{2}-\d{2})\)` on the first line of `releases/v*.md`. A non-match silently falls back to `date=""`. Producer: `lib/changelog.py:182-191` (git-cliff with our `cliff-release-notes.toml` template, which I did not read). Direction: front-matter (YAML) or a `releases/index.json` written at release time.

### C19. Version-pin rewrites in generated ci.yml and vergil.toml by regex (P2/P3)

- `lib/vergil_refs.py:29-37` (`_REF_RE` on `uses: vergil-…@vX.Y`, `_SOURCE_RE` on the `vergil = "…"` line), `lib/update_deps/updaters/vergil_eco.py:55, 193`. The reads use `tomllib` (`vergil_refs.py:52-60`). The regexes are for format-preserving edits of files we generated and humans may have edited.
- **Direction:** acceptable for in-place edits. Verify after each edit by re-parsing, as `lib/version.py:167-188` and `:338-390` already do for Cargo files.

### C20. repo-init preserves hand-authored vergil.toml tables by line splitting (P3, good pattern)

- `lib/repo_init.py:381-421`: line-based header split, **verified** by `tomllib` re-parse, and it raises on mismatch. This is the right way to edit text when no round-trip parser is available. No change needed.

### C21. upstream-refresh hook report: free-text lines from a repo hook (P2)

- `lib/upstream_refresh.py:205-226`: notes are the non-empty lines of `$VRG_UPSTREAM_REPORT`. The hook is repo-owned (ours or the consuming repo's).
- **Direction:** if the notes ever need structure (severity, path), make the contract NDJSON with a schema, as `lib/update_deps/report.py:59-86` already does for held-back reports.

### C22. GitHub Actions outputs written as `key=value` (P3)

- `bin/vrg_package.py:252-261` (`enabled=…`, `tier=…`), `lib/output.py:46`. The format is mandated by GHA and consumed by workflow expressions. Not a candidate. If a structured value is ever needed, emit `key=<json>` and use `fromJSON()` in the workflow.

### C23. Checkout lock holder record `<pid> <purpose>` (P3)

- Written and read in `lib/checkout_lock.py` (reader at `:124-134`). Reporting only, and it degrades to "holder not recorded".

### C24. `vrg-whoami --mode` single token consumed by shell `export` (P3)

- `bin/vrg_whoami.py:13-16, 69`. A single enum token on stdout is a fine contract. No change needed.

### Already structured (keep as is; examples to copy)

- `lib/update_deps/report.py:59-86`: NDJSON with required and optional keys validated, loud on error. It has no `schema` field; add one.
- `lib/package/index/generations.py:47-48`: `index-generations.json`, `SCHEMA = 1`.
- `bin/vrg_vm.py:3126, 3141`: `vrg-vm-resolve-session --list-json`.
- `lib/lima.py:106-170`: `limactl list --json` (NDJSON). Note that `vm_status`, `list_vms` and `vm_age_days` swallow a failed `limactl list` into `""`, `[]` or `None` (`:108-111`, `:128-131`, `:470-473`), which is a silent failure unrelated to format.
- `bin/vrg_plugin_loaded.py`: `--json` output, and a strict JSONL transcript parse (`:485-500`).

---

## Part 1b: Category H (human-authored text that we parse)

Added after the scope change. Each entry is free text or hand-edited content that a human (sometimes an agent) writes and that tooling parses outside a real parser, or that the tooling edits by line. For each one I name the tool that would let the human produce the structured form instead. These entries replace the "human-authored" rows I had put in Part 2.

### H1. npm audit and license exception files (P1)

- **Parser:** `lib/exception_file.py:20-24` (`_EXPIRY`, `_TRACKING` regexes), `:35-40` (`content_lines`); `lib/npm_licenses.py:403-480` (`parse_exceptions`, `_parse_entry`: a whitespace-split five-field line `<package> <license|-> exp:<date> <tracking> <reason>`, with quoted-value handling in `_parse_value`); `lib/npm_audit.py` (imports the same rules, `:35`).
- **Carrier:** `.npm-license-exceptions`, `.npm-audit-exceptions` in each repo, hand-edited.
- **Gates:** the npm license gate and the npm audit gate. An entry waives a failing package or advisory, so this is control flow in a security and compliance gate.
- **Failure modes:** the parse is strict and loud. Every bad line is reported, and expiry windows are enforced. The risk is ergonomic: quoting rules, field order, a free-text reason, typos in the GHSA or package name that only show up as "entry not matched". Nothing ties an exception to the exact finding it waives.
- **Replacement tool:** `vrg-npm-exception add --package P --license L|--advisory GHSA-… --tracking owner/repo#N --days N --reason "…"`. It would validate against the current gate findings, so only a live finding can be waived, and write a schema'd `.vergil/npm-exceptions.json` (or TOML). It would come with `list`, `renew` and `remove`. The gate reads only the structured file.

### H2. Agent and human shell command text read by the hook guard (P1)

- **Parser:** `bin/vrg_hook_guard.py:69-86` (regex quote-strip, plus command-position regexes for raw `git`/`gh`, plus the `bash -c` re-scan), `:170-200` (`_content_read`), `:203-250` (a hand-written shell lexer), `:300+` (`--json` field and API-path checks for `vrg-gh`).
- **Carrier:** the `tool_input.command` string inside Claude Code's hook JSON. The JSON envelope is parsed properly, but the command is free shell text.
- **Gates:** allow or deny of every Bash tool call in managed repos, and the agent's raw content reads.
- **Failure modes:** *Withheld: covered by the private security record GHSA-hqc5-r4jw-ch49 (tracked by vergil-project/.github#1940).*
- **Replacement tool:** this text cannot be made structured, because it is a shell. The replacement direction is the existing one: more dedicated `vrg-*` commands (`vrg-issue-read` already replaces raw content reads), so the guard can move toward an **allowlist** of known `vrg-*` entry points rather than a regex blocklist. A shared tokenizer, the lexer used for both checks, would at least make the two matchers agree.

### H3. Hand-edited eslint and tsconfig files read with a home-made JSONC stripper and JS regexes (P1)

- **Parser:** `lib/typescript_tools.py:173-215` (`_strip_jsonc_comments`, `_TRAILING_COMMA`), `:306-370` (`_BASE_IMPORT`, `_EXPORT_DEFAULT`, `_CALLEE` regexes and a bracket walker over `eslint.config.mjs`).
- **Carrier:** `tsconfig.json`, `eslint.config.mjs`, `.prettierrc*` in TypeScript repos, which humans edit.
- **Gates:** the TypeScript checks of repo config and validate. They confirm that the repo extends the managed bases (`./tsconfig.vergil.json`, `./eslint.vergil.config.mjs`).
- **Failure modes:** any valid but unusual JS (a re-export, a renamed import, a spread through a helper) is read as "does not extend the base". A JSONC edge case (a string containing `//` is handled, but other cases may not be) is a false failure.
- **Replacement tool:** `vrg-ts-config init|check`, which owns a minimal wrapper file it generates and re-generates (for example `eslint.config.mjs` = `export default [...vergilBase, ...await import("./eslint.local.mjs")]`). Humans edit only the local file. The check then becomes an exact comparison of the generated wrapper. Alternatively, ask Node itself (`node -e` to import the config and print JSON) instead of reading it with regex.

### H4. Hand-authored vergil.toml tables preserved by line splitting during repo-init adopt (P2)

- **Parser:** `lib/repo_init.py:375-421` (`_TOML_HEADER_RE`, a line split by table header, verified by a `tomllib` re-parse, raising on any mismatch). This was C20 in Part 1, where I called it a good pattern, which it is.
- **Gates:** whether repo-init adopt can run at all. An unusual layout (dotted top-level keys, header-like lines in strings) makes adopt refuse.
- **Replacement tool:** `vrg-config set|get|edit <table.key> <value>`, a format-preserving TOML editor (tomlkit) used by both humans and repo-init. Humans stop hand-editing managed tables, and adopt rewrites only managed tables through the same editor, with no line split.

### H5. Human content around managed markers in CLAUDE.md and .gitignore (P2)

- **Parser:** `lib/repo_config.py:551-625`, `lib/gitignore.py:153-176` (C17). The repo-local, human-written parts are the lines outside the markers. Humans can also damage the markers themselves (for example deleting an end marker). The gitignore parser then silently treats the file as having no fence.
- **Gates:** the repo-config drift check and `vrg-github-repo-config update`'s rewrite.
- **Replacement tool:** `vrg-gitignore add <pattern>` / `remove`, and a `vrg-claude-md local` include file (CLAUDE.md = managed region + `@CLAUDE.local-section.md`, or similar), so humans never edit inside or next to a fence by hand.

### H6. README structure rules read by regex (P3)

- **Parser:** `bin/repo_profile.py:19-21, 72+`: code-fence, `## Table of Contents` and heading-level regexes over a human-written README.md.
- **Gates:** a profile validation check (it fails on missing TOC, multiple H1s or skipped heading levels).
- **Replacement tool:** low value. A `vrg-readme toc --fix` that generates the TOC would remove the most common failure. The markdown itself must stay free text.

### H7. repo-init interactive answers (P3)

- **Parser:** `lib/repo_init.py:180-300` (`prompt_choice`, `prompt_multi_choice`, `prompt_yes_no`, `prompt_free_text` via `input()`). Every prompt re-prompts on bad input, and every answer has a flag, with `--non-interactive` (`bin/vrg_github_repo_init.py:22-127`).
- **Gates:** the repository that is created (language, license, publishing, description).
- **Failure modes:** low. Input is validated, but answers are not recorded, so a re-run cannot replay them.
- **Replacement tool:** `vrg-github-repo-init --answers answers.json` (schema'd), with the interactive run writing that file at the end. That gives a reviewable, replayable record, and it pairs with the C6 state file.

### H8. Host-side `app.env` when written by hand (P1)

- This is the same parser as C10 (`lib/github.py:233-247`). On an agent VM the tooling writes the file. On a host it is typically created by hand, and malformed lines are skipped silently, so a typo means "no App identity" with no error.
- **Replacement tool:** `vrg-host identity set --app-id N --key PATH` (or an extension of the existing `identities.toml` flow, which has a real TOML parser), writing the schema'd JSON proposed in C10.

---

## Part 2: Third-party text parsing (secondary)

| Where | Tool / text | Machine mode available? |
|---|---|---|
| `lib/worktrees.py:456-490` | `git worktree list --porcelain` (no `-z`) | **Yes:** `--porcelain -z` (git 2.36+). Paths with newlines break it. |
| `lib/worktrees.py:280-282` | `git ls-files` / `--others` (no `-z`) | **Yes:** `-z`. Non-ASCII paths come back C-quoted, `stat` raises `FileNotFoundError`, and the file is **silently skipped** (`:286-288`). |
| `lib/worktrees.py:319-330, 357` | `git status --porcelain` via `git.read_output`, which **strips** stdout (`lib/git.py:289`) | **Yes:** `--porcelain=v1 -z`. The strip eats the leading space of the first `M path` line, so `line[3:]` cuts the first character off the first path in the dirt summary. |
| `bin/vrg_git.py:607-618` | `rev-parse --abbrev-ref @{upstream}` then `partition("/")` | **Yes:** `for-each-ref --format=%(upstream:remotename)%09%(upstream:remoteref)`, already used in `lib/git.py:753`. |
| `lib/git.py:42-45, 78-104` | git stderr (workflow-push refusal, ref-lock race) | No. Anchored and conservative. |
| `lib/upstream_refresh.py:108, 670-690, 732` | `git diff` unified hunks, used for policy enforcement | No structured diff. `--numstat -z` covers only parts of it. |
| `lib/github.py:428-445` | `gh` stderr substrings `"not found"`, `"could not resolve to a repository"`, `"repository was archived…"` | Partly. `gh api` prints the JSON error body (`message`, `status`) on stdout. `"not found"` is broad (for example "token not found"). |
| `lib/github_config.py:1200-1232`, `lib/dependabot_alerts.py:45-55` | `"403"` / `"404"` / `"disabled"` substrings in gh stderr | Same as above: use `gh api -i` status, which `lib/github.py:1094-1100` already reads, or the JSON error body. |
| `lib/github.py:1325-1350`, `:1094-1096` | `gh api -i` header and body split | No better mode. Already strict. |
| `lib/github.py:1600-1609, 2650, 2687` | `gh pr checks` "no checks reported" stderr | No. |
| `lib/gh_version.py:125` | `gh --version` first line | No JSON mode. |
| `lib/cd_runs.py:511-560` | GitHub annotation message "Canceling since a higher priority…" | No. |
| `lib/container_cache.py:113-125, 405-430` | docker/podman pull stderr classification | No. |
| `lib/container_cache.py:750-752`, `lib/cache_prune.py:111`, `bin/vrg_container_cache.py:213` | `images --format '{{…}}'` | **Yes:** `--format json` (docker, and podman `--format json`). |
| `lib/vm_cloud.py:342-423` | `cloud-init status --long` (`status:` / `detail:` lines) | **Yes:** `cloud-init status --format json`. |
| `bin/vrg_vm.py:2600-2621` | `gcloud … --format=value[separator='\|']`, plus stderr `"not found"` | **Yes:** `--format=json`. A "not found" substring test classifies MISSING, and every other failure becomes `("", "")`, which is silent. |
| `lib/vm_provider.py:61-64, 140-215` | gcloud `--format=value(...)`, capacity stderr regex | `--format=json` exists. The stderr part has no alternative. |
| `lib/vm_guest.py:239-253`, `lib/host_methods.py:227-266` | `uv tool list` / `--outdated` | **None that I am aware of** (worth re-checking against current uv). Parsing is strict where it matters. |
| `lib/audit_retry.py:34-58` | pip-audit stderr (network-error regex, "Found N known vulnerabilit") | Findings: `pip-audit -f json`. Network errors: stderr only. |
| `lib/semgrep.py:144-170` | last non-empty line of semgrep output, for the message only | SARIF/JSON is already used for results. |
| `lib/package/index/collect.py:310-360`, `lib/package/index/site.py:81-93`, `lib/package/repo_setup.py:284-300`, `lib/package/install_test.py:141-142` | `dpkg-deb -f`, `rpm --qf`, `gpg --with-colons`, `dpkg -L` / `rpm -ql` | These are the machine formats. Fine. |
| `lib/container.py:243-250` | `.git` file `gitdir:` | git's format. Fine. |
| (moved) | typescript_tools, the npm exception files, hook-guard command text | Now H3, H1 and H2 in Part 1b. |
| `bin/vrg_gh.py:796+, 1050-1130` | argv (already tokenized by the shell), with a re-implementation of gh's value-flag grammar and regexes for owners in URLs, search qualifiers and API paths | No machine mode. The risk is drift from gh's real flag grammar. |
| `bin/vrg_git.py` | argv (tokenized). Reads git with `%00`-separated `for-each-ref` (`:580-598`) under `LC_ALL=C` | Good. |

---

## Cross-cutting patterns

1. **Human-readable CLI stdout is used as an API between vrg tools.** C1 (`vrg-issue-create`), C2 (the `vrg-validate` renderer) and C3 (the `vrg-container-run` banner polluting the wrapped stdout) are one problem: no fleet convention that every vrg tool has a `--json` mode with a `schema` field, and that diagnostics go to stderr. Fix the convention once: `--json` emits a single object `{schema: "<tool>/vN", …}` on stdout, and everything human-readable goes to stderr when `--json` is set.
2. **Identity encoded in names, then regex-parsed back.** C4 (image tags), C13 (package file names), C14 (runtime version strings), C6 (commit subjects). In each case a sidecar or metadata channel exists (OCI labels, `packages-manifest.json`, an index JSON, git trailers or a state file), and the name should become opaque.
3. **Bespoke framing in remote shell probes.** C8 and C9: status-line-plus-body, single tokens, `key=value`, `cat || true`. Each is handled carefully, but each is a separate protocol with no version. A guest-side `--json` probe command would replace all of them.
4. **Dotenv-style files with inconsistent strictness.** `conan.env` is strict (`lib/conan_token.py:90-118`). `app.env` is lenient and silent (C10). `identity-mode` falls through silently (C11). Pick strict-and-loud, or JSON, for everything the tooling reads.
5. **Generated config files re-parsed by regex.** C7 (ci.yml), C18 (mkdocs.yml). When we generate a YAML file and later need to read it, use `yaml.safe_load`. When we must edit in place, verify by re-parsing, as `lib/version.py` and `lib/repo_init.py:381-421` already do.
6. **Marker-delimited managed regions** (C17) cannot become JSON because the host format is fixed. A single versioned marker grammar, plus an optional hash manifest, is the realistic target. The CLAUDE.md parser (`lib/repo_config.py:551-625`) is the strict model to copy, and the gitignore parser is the lenient one to fix.
7. **Silent failures found next to the parsing.** These fall under the engineering principles rather than format: `lib/repo_init.py:2017-2028, 2053-2055`; `lib/lima.py:108-111, 128-131, 470-473`; `lib/container_cache.py:757-758`; `bin/vrg_vm.py:2613-2619`; `lib/docs.py:186-187`; `lib/worktrees.py:286-288`.
8. **Human-authored inputs (H) need an authoring tool, not a better parser.** The parsers for H1, H4 and H7 are already strict. What is missing is a `vrg-*` command that writes the structured form, so humans stop hand-editing line formats: exceptions (H1), config tables (H4), ignore patterns and local CLAUDE.md content (H5), init answers (H7), App identity (H8). This parallels how `vrg-*` already mechanizes agent steps.
9. **Positive models already in the tree** that an epic can generalize: `update_deps/report.py` (NDJSON validated with required and optional keys; add `schema`), `package/index/generations.py` (`SCHEMA = 1`), `vrg-vm-resolve-session --list-json`, and the `vrg-plugin-loaded --json` output.
