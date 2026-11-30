# Audit E — Vergil-produced text parsed by Vergil (plugin, VM, containers, python, packages, docs, repo guards)

Scope read: `vergil-claude-plugin` (`hooks/` incl. `register.tsx`, `hooks.json`, `scripts/bin/validate-custom`, `agents/`, `commands/` — empty), `vergil-vm` (`scripts/`, `templates/`, `opentofu/modules/*/vm`, `tests/`), `vergil-containers` (`docker/build.sh`, `docker/generate.sh`, `docker/versions/*`, `docker/pins/*`, `scripts/bin/*`), `vergil-python` (`packaging/build.sh`, `scripts/`), `packages` (`scripts/`, `packaging/`), `docs` (no scripts beyond the guard), and every repo's `.claude/hooks/guard.sh` (all 14 copies are byte-identical, md5 `607071da…`).

Read-only audit; nothing edited. Line numbers are from the `develop` main checkouts as read on 2026-11-30.

Priority key: **P1** = control flow (allow/deny, gate pass/fail, what runs as root, firewall) depends on parsing our own text. **P2** = our own text parsed for reporting, codegen or a check whose failure is loud. **P3** = third-party text or low impact.

---

## Part 1 — Findings: text Vergil produces and Vergil parses

### E1 — OpenTofu derives the browse firewall by regex over the rendered `provision_env` shell text (P1)

- **Parser:** `vergil-vm/opentofu/modules/gcp/vm/main.tf:22-27` (`regexall("(?m)^PORT_FORWARDS='?([^'\\n]*)'?$", var.provision_env)`, then `split(";")`, then `split("|")[0]`); preconditions at `main.tf:124-131`.
- **Producer:** vergil-tooling `render_provision_env` (named in `gcp/vm/tests/browse_firewall.tftest.hcl:13`: "shlex-quoted, one key per line"); the comment at `main.tf:17-19` documents the shape.
- **Carrier:** a single string variable holding a shell-sourceable env file, with an embedded `;`/`|` record list inside one value.
- **Mechanism:** regex over shell-quoted text, then string splits.
- **Who produces:** Vergil (vrg-vm in vergil-tooling).
- **Decisions:** which host ports the GCP firewall opens (security boundary).
- **Failure modes:** the regex assumes `shlex.quote` emits either a bare word or one `'…'` span. A value containing `'` is emitted as `'a'"'"'b'`, which the regex cannot read. An extra key with the same prefix (`PORT_FORWARDS_X=`) does not match, but any change to quoting style or `export` prefixing breaks it. Today it fails closed (precondition: exactly one match), so the risk is breakage, not silent opening.
- **JSON alternative:** none today. The module could take `port_forwards` as a typed `list(object({port=number,to=string}))` variable next to `provision_env`, with vrg-vm passing both from one source.
- **Direction:** pass structured inputs to tofu (typed variable or `-var-file` JSON). Keep `provision_env` only as an opaque blob for the guest.

### E2 — `provision.env` record lists parsed in bash as root (P1)

- **Parsers:** `vergil-vm/templates/provision/40-profile.sh:19-27` (`APT_REPOS`: `;`-separated records of `name|key_url|uri|suite|components`, split with `IFS`, written into `/etc/apt/sources.list.d/<name>.list` and used as a keyring path); `40-profile.sh:29-52` (`EXTRA_PACKAGES`, word-split); `40-profile.sh:135-185` and `50-libvirt-groups.sh:12-13`, `60-time.sh:14-15` (`VAGRANT_PLUGINS`, `EXTRA_PACKAGES` matched with `case " ${X} " in *" name "*`); `80-port-forwards.sh:22-31` (`PORT_FORWARDS`: `;`/`|`).
- **Producer:** the Lima template writes `/etc/vergil/provision.env` from `{{.Param.*}}` (`templates/agent.yaml.skel:101-114`); the cloud path splices vergil-tooling's shlex-quoted body (`opentofu/modules/*/vm/main.tf:6-7`, `:22-23` azure). The values come from vrg-vm, from the repo's `vergil.toml [vm]`.
- **Carrier:** shell env file (sourced: `. /etc/vergil/provision.env`) with values that are home-grown delimited records.
- **Mechanism:** `IFS=';' read -ra`, `IFS='|' read -r`, unquoted word-splitting, `case` globs.
- **Who produces:** Vergil.
- **Decisions:** which apt sources and keys are trusted, which packages and vagrant plugins install as root, which systemd relay units exist, whether libvirt groups and the NTP server are set up.
- **Failure modes:** *Withheld: covered by the private security record GHSA-p5w2-rfr2-9j4p (tracked by vergil-project/.github#1939).*
- **JSON alternative:** none. `jq` is installed in the base layer (`10-base.sh:22`), so the guest could read `/etc/vergil/provision.json`.
- **Direction:** emit a versioned `/etc/vergil/provision.json` (`{"schema":"vergil-provision/1","apt_repos":[{name,key_url,uri,suite,components}],…}`) and read it with `jq`. Keep `provision.env` only for scalar `VERGIL_USER`-style values, or drop it.

### E3 — `vrg-merge-review-request --ensure-dir` plain stdout compared as a path to authorise writing a stored result (P1)

- **Parser:** `vergil-claude-plugin/hooks/scripts/capture-merge-review-result.sh:112-114` (`ensured=$(… --ensure-dir)`, then `[ "$ensured" = "$dir" ]`).
- **Producer:** `vrg-merge-review-request` (vergil-tooling).
- **Carrier:** stdout, one line.
- **Mechanism:** command substitution and string equality.
- **Who produces:** Vergil.
- **Decisions:** whether the SubagentStop hook writes `result-/reply-/capture-<step>`.
- **Failure modes:** any extra stdout line (a warning, a deprecation notice, a future "created …" message) makes the equality fail, and the hook exits 1. The failure is loud (the skill treats a missing capture as an error), but it is brittle across tool versions. A trailing-newline difference is masked by `$(…)`.
- **JSON alternative:** not known. Check whether the tool has `--json`.
- **Direction:** `--ensure-dir --json` → `{"schema":…,"dir":…}` read with `jq -r .dir`.

### E4 — The merge reviewer's reply: a JSON block embedded in Markdown, plus a plain-text `Diff read: through line <n>` trailer that gates coverage (P1)

- **Parsers:** vergil-tooling `vrg-merge-review-check` (the fenced block, the `leading_prose` tolerance) and the agent itself under `skills/merge-review/SKILL.md:585-629`, which takes the **last non-empty line** of `result-<step>.md` with `wc -l` and `tail -c1 | od` arithmetic.
- **Producer:** the `vergil:merge-reviewer` LLM, under the contract in `agents/merge-reviewer.md:303-415`. The reply is stored byte for byte by `capture-merge-review-result.sh:128`.
- **Carrier:** free Markdown: a ```` ```merge-review-result ```` fenced JSON object (`schema: merge-review-result/1`), then prose, then 1–2 trailer lines.
- **Mechanism:** fence extraction plus line-anchored text match on the trailer.
- **Who produces:** Vergil (our agent spec; LLM-generated).
- **Decisions:** whether a review counts as complete (an incomplete read makes the step fail), and the eligibility path.
- **Failure modes:** the trailer is outside the schema, so it is not versioned with `merge-review-result/1`. `merge-review/SKILL.md:629` already carries a "stale agent definition" message for a missing trailer, which is a symptom of that drift. Prose before the block is tolerated by the tool, while the agent spec calls it malformed (`merge-reviewer.md:305-324`), so two parsers apply two strictness levels.
- **JSON alternative:** partial: the block is JSON, the coverage claim is not.
- **Direction:** move `diff_read_through` / `fix_diff_read_through` into the JSON object (bump to `/2`), and have `vrg-merge-review-check` do the coverage arithmetic and print the verdict as JSON. The agent should stop doing `wc`/`od` math.

### E5 — The implementer's `Implementer result:` plain-text block drives the run (P1, agent-side)

- **Parser:** the driver agent, per `skills/issue-implement/SKILL.md:396-410` (well-formedness, first line `Implementer result: green|stuck`, the `Beyond the issue:` line stops the run), and `agents/task-runner.md:90-97`.
- **Producer:** the `vergil:implementer` LLM, per `agents/implementer.md:234-261`.
- **Carrier:** the subagent's last message, as a `key: value` line block.
- **Mechanism:** an LLM reads the lines. No tool validates them.
- **Who produces:** Vergil (our agent contract).
- **Decisions:** green/stuck, retry/escalate, and stop-for-human when `Beyond the issue:` is not `none`.
- **Failure modes:** a multi-line `Notes`/`Beyond the issue` value, or a list under `Commits:`, is ambiguous. "none" versus "None." versus "n/a" is left to judgement. The contract warns of a "one-release compatibility rule" (`implementer.md:260`), which is schema versioning by convention.
- **JSON alternative:** none. The merge-review path shows the pattern (fenced JSON block, SubagentStop capture hook, check tool).
- **Direction:** ```` ```implementer-result ```` JSON block (`schema: implementer-result/1`, `beyond_the_issue: []`), captured by a SubagentStop hook like E4 and checked by a tool.

### E6 — Task-run dispatch identity is regex over the Agent `description` (P1 hook deny; P2 UI)

- **Parsers:** `vergil-claude-plugin/hooks/scripts/guard-task-dispatch.sh:88-130` (four POSIX ERE forms, the `TASK_LIKE` prefix, a `FULL_REF` search, then deny/allow), and `hooks/register.tsx:9-48` (a different grammar: `TASK_ID` = `[a-z]?\d+[a-z]?|doc-review`, `/`-joined batch IDs, case-insensitive `Task|Batch`, label rendering).
- **Producer:** `epic-implement` skill's task-description table (`skills/epic-implement/SKILL.md:~185-216`).
- **Carrier:** the Claude Code Agent tool's `tool_input.description`, a free string we compose. It is read with jq (fine); the payload inside it is ours.
- **Mechanism:** bash `[[ =~ ]]` and JS RegExp.
- **Who produces:** Vergil (skill-instructed agent text).
- **Decisions:** deny or allow of the Agent dispatch, and the enforcement of the model-pin policy.
- **Failure modes:** two grammars for one string. The guard's `Task [^ ]+ owner/repo#N` accepts IDs that `register.tsx`'s `TASK_ID` would not label, and `register.tsx` matches `Task 15` anywhere and case-insensitively, while the guard anchors on a leading capital `Task`. A description in the right form but with an extra trailing word is denied.
- **JSON alternative:** none. The Agent tool has no metadata field, and the description is the only carrier.
- **Direction:** one canonical grammar, defined once (for example in a tooling module plus shared test vectors used by both the bash and the TS tests), or carry a structured header line in `tool_input.prompt` that the hook parses with one anchored regex.

### E7 — Reviewer prompt-as-path protocol read back from the transcript (P2)

- **Parser:** `capture-merge-review-result.sh:84-100` (the first `type=="user"` transcript message, whitespace-trimmed, matched against `request_re`, and `step` derived from the file name and cross-checked against `.step` in the request JSON at `:102-106`).
- **Producer:** the merge-review skill's dispatch (one-line prompt), plus Claude Code's transcript JSONL format.
- **Carrier:** the transcript JSONL (third-party, read with jq: fine), holding our one-line prompt.
- **Decisions:** which request a captured reply belongs to.
- **Failure modes:** if the harness ever prepends system-injected user content (reminders) to the first user message, the regex fails, loudly (exit 1). The JSON request file is already authoritative, and the path is used only to locate it.
- **Direction:** acceptable. Optionally also accept a `request_id` echoed inside the reviewer's JSON block and match on it (E4's `/2`).

### E8 — Plugin `validate-custom` parses YAML frontmatter with awk and a Markdown table as the model-pin source of truth (P2)

- **Parsers:** `vergil-claude-plugin/scripts/bin/validate-custom:17-42` (`frontmatter_value`, a hand-rolled YAML subset: block scalars, quotes), `:91-115`, `:148-218`, and `:122-140` (`model_map_agent_rows`, which splits the pipe table under `## Agents` in `docs/site/docs/agents/models.md`).
- **Producer:** our own skill/agent Markdown and docs page.
- **Carrier:** YAML frontmatter, and a Markdown table in a docs page.
- **Decisions:** the validation gate (pass/fail) for agent tool sets and model pins. These pins enforce the Haiku/Sonnet tiering that E6 also polices.
- **Failure modes:** a valid YAML form the awk does not know (a flow list `tools: [Read, Glob]`, a comment after a value, `tools:` repeated in nested keys) is misread. Escaped `|` in a table cell breaks the split. Failures are mostly loud (a row count of 0 leads to an error).
- **JSON alternative:** a real YAML parser (`yq`, python `yaml`) is in the container. The model map could be generated from a data file (`models.yml`) rather than parsed from prose.
- **Direction:** make a data file canonical and render the docs table from it, and parse frontmatter with a YAML library. `git ls-files --stage` (`:250`) is a stable plumbing format, but `-z` would harden it.

### E9 — Worktree-convention activation keyed on a literal `.worktrees/` line in `.gitignore` (P2)

- **Parser:** `vergil-claude-plugin/hooks/scripts/block-worktree-bypass-write.sh:139` (`grep -qxF '.worktrees/' .gitignore`).
- **Producer:** likely vergil-tooling's repo bootstrap/sync, which writes `.gitignore`. Not verified here.
- **Decisions:** whether every Write/Edit to the main worktree is denied. An absent line means the guard is off.
- **Failure modes:** `/.worktrees/`, `.worktrees`, a trailing space, or CRLF switch the guard **off silently** (fail-open).
- **JSON alternative:** `vergil.toml` is already the managed-repo marker. A `[worktrees] convention = true` key, read with a TOML parser, or `git check-ignore -q .worktrees/x`, would answer the real question ("is it ignored?") in machine terms.
- **Direction:** use `git check-ignore` (exit code), as the same hook already does for `build/` at `:159`, or a `vergil.toml` key.

### E10 — Guest marker and state files in `/etc/vergil` (P2)

- **Producers and parsers:**
  - `40-profile.sh:15` writes `vm-spec.fingerprint`, which vrg-vm reads back during `create` (`cloud-init.yaml.skel:115` comment). The parse side is in vergil-tooling.
  - The `*.requested` files (`port-forwards.requested` written at `80-port-forwards.sh:18,23`, plus `nested-virt`, `libvirt-groups` and `ntp-server`) are read by `tests/test_port_forwards.sh:24`, `test_nested_virt.sh:21`, `test_libvirt_groups.sh:23` and `test_time.sh:79` through `tr -d '[:space:]'` + `case`.
  - `provision-error` is free text written by several scripts (`40-profile.sh:49,113,123,140,149,180`, `70-nested-virt.sh:18`, `80-port-forwards.sh:29,74`). The readiness probe tests whether it exists (`agent.yaml.skel:296`), and `tests/e2e-provision-failure.sh:273` greps its content.
  - `~/.config/vergil/identity-mode` is `cat`'d into `VRG_IDENTITY_MODE` (`30-toolchain.sh` `.zshenv`). That value gates `guard-audit-writes.sh:22` (`!= "audit"`) and the zsh prompt `case`.
- **Carrier:** one-value text files and free-text error lines.
- **Decisions:** readiness fail-fast, the in-guest test verdicts, and the AUDIT write guard (identity).
- **Failure modes:** `identity-mode` is not trimmed or validated, so `audit\r` or `audit` makes the AUDIT guard a no-op (soft gate by design, but fail-open). `provision-error` holds only the last writer's text (`tee` truncates).
- **Direction:** one `/etc/vergil/state.json` (schema'd: `fingerprint`, `requested.{nested_virt,port_forwards,…}`, `error:{step,code,message}`). Normalise `identity-mode` (or make it TOML/JSON) in a single resolver; vergil-tooling already has `identity_mode.current_mode()`.

### E11 — Provision-script manifest in a line-2 comment decides root versus user execution (P1, build-time)

- **Parsers:** `vergil-vm/scripts/build-cloud-init.sh:20-22` (`sed -n '2p' | grep -oE 'context=(root|user)'`), which picks `bash` as root or `sudo -iu "$VERGIL_USER"` (`:50-57`). `tests/check-provision-manifest.sh:14-40` validates the line and cross-checks it against the skel's `- mode:` by awk over YAML (`:33-35`).
- **Producer:** `# vergil-provision: context=… cadence=… guard=…` on line 2 of each `templates/provision/*.sh`.
- **Carrier:** a shell comment.
- **Decisions:** the privilege each provision script runs with on cloud VMs.
- **Failure modes:** a missing or misplaced manifest gives an empty `ctx`. The `pipefail` exit then aborts generation, and the check script catches it in CI. The cross-check parses YAML with awk.
- **JSON alternative:** a `templates/provision/manifest.yml`/`.json` listing script → context/cadence/guard, which both generators and the Lima skel could be generated from.
- **Direction:** move the manifest to a data file. It is low risk today because of the CI check.

### E12 — Version pins embedded as text in source files, then sed/regex scraped and rewritten (P2)

- **vergil-vm:** `scripts/dev/update-deps.sh:74` (`NERDCTL_VERSION=` in each `cloud-init.yaml.skel`), `:100` (`minimumLimaVersion:` in `agent.yaml.skel`), `:112` (`deb.nodesource.com/setup_N.x` in `10-base.sh`); rewrite in `update-deps-lib.sh:37-45`.
- **vergil-containers:** `docker/pins/extract_pins.py:20-39` (seven install-idiom regexes over Dockerfiles), `resolve_latest.py:404,422,705-712` (rewrites `ARG *_VERSION=`/`*_SHA256_<ARCH>=`), `workflow_images.py:96-105` (`trivy_version` reads `ARG TRIVY_VERSION=` to choose the CI gate image), `workflow-images.txt` (`NAME=x.y.z` lines).
- **Producer:** our hand-written or generated files. The pins are text in code.
- **Decisions:** the automated dependency-bump PRs, the CI pin-justification gate (`check_pins.py`), and the Trivy image the gate runs.
- **Failure modes:** a new install idiom escapes `extract_pins` (an unjustified pin with no gate). A duplicated assignment line breaks single-value scraping, which mostly fails loud thanks to the count checks.
- **JSON alternative:** `docker/pins/pins.yml` and `toolchains.yml` already exist as data; `generate.py` already renders `ARG` defaults from `manifest.yml` (`generate.py:248-258`).
- **Direction:** extend the existing manifest → generate pattern, so every `ARG *_VERSION` default and vergil-vm's three pins are rendered from one YAML/JSON pins file. The scrapers then become generators.

### E13 — `build_plan.py` TSV consumed by `build.sh` (P2)

- **Parser:** `vergil-containers/docker/build.sh:74,175` (`IFS=$'\t' read role lang version parent args`, then `read -r -a` on the space-joined `NAME=value` args at `:120`).
- **Producer:** `docker/versions/build_plan.py:127-134` (format documented at `:10-17`; values validated `^[^\s=]+$` at `:30`).
- **Carrier:** stdout TSV with an inner space-separated list.
- **Decisions:** what gets built and with which build-args.
- **Failure modes:** the producer validates, so the risk is low. A build-arg value with a space is refused upstream, not mis-split.
- **JSON alternative:** `pr-image-build` already consumes the same matrix as JSON with `jq` (`scripts/bin/pr-image-build:62-121`).
- **Direction:** emit JSON Lines and read with `jq`, matching `pr-image-build`. Low urgency.

### E14 — `build.sh` and `pr-image-build` grep generated Dockerfiles to decide build-args (P2)

- **Parsers:** `docker/build.sh:129` (`^ARG APT_MIRROR=`), `:132` (`^ARG UPGRADE_DATE$`); `scripts/bin/pr-image-build:143`.
- **Producer:** `docker/generate.sh` (an `@include` expansion of our templates and fragments).
- **Decisions:** whether `--build-arg UPGRADE_DATE` / `APT_MIRROR` is passed, and so whether the daily OS-upgrade cache bust happens.
- **Failure modes:** a default value added to `ARG UPGRADE_DATE` (`ARG UPGRADE_DATE=x`) silently stops the date being passed, and the upgrade layer goes stale.
- **JSON alternative:** `manifest.yml` / `matrix.json` could declare the per-image build-args. `matrix.json` already carries `build-args`.
- **Direction:** declare them in the manifest and emit them in the plan (E13).

### E15 — `trivy-image-scan` → `GITHUB_OUTPUT` `result=` → `pr-image-build` sed (P2)

- **Parser:** `scripts/bin/pr-image-build:176` (`sed -n 's/^result=//p' | tail -n 1`), then `trivy-gate`.
- **Producer:** `scripts/bin/trivy-image-scan:119-123`.
- **Carrier:** the GitHub Actions output-file `key=value` format, reused locally as a temp file.
- **Decisions:** the image scan gate status in PR CI.
- **Failure modes:** low. The gate itself fails closed on a missing report (`trivy-gate:50`). This is a good design (SARIF presence plus explicit result), just a string key.
- **Direction:** fine as is, since it mirrors the Actions contract. Optionally write a small JSON result file.

### E16 — Lifecycle publisher identifies its managed issues and epics by title prefix (P2)

- **Parser:** `vergil-containers/docker/versions/lifecycle/publish.py:87-88,138-151,240-247` (`CHANGE_PREFIX = "language lifecycle: "`, `FAILURE_PREFIX = "lifecycle check failing for "`, parsed by `startswith` + `split(" ")`); ad-hoc epic found by title `Epic (ad hoc): <name>` (`:509-521`). Lists are fetched with `gh … --json number,title` (good).
- **Producer:** the same module's `change_title`/`failure_title` (`:130-136`).
- **Carrier:** GitHub issue titles (plus a label scope).
- **Decisions:** which issues are refreshed, closed or created (dedupe).
- **Failure modes:** a human retitling an issue orphans it, and a duplicate is opened. A title collision from another writer is excluded only by the label, and the code already treats an unparsed title as "labelled by hand" (`:247`).
- **JSON alternative:** a hidden body marker with a versioned JSON payload (`<!-- vrg-lifecycle {"schema":…,"family":…,"kind":…} -->`) read through the trusted-read layer, or a key label.
- **Direction:** key on a machine field, not the title. Same family as the `ops: <repo> / <job> failing` titles that hoshin reads (Part 2).

### E17 — `cleanup_verify.py` regex over the Actions job log of a third-party action, plus our own job names (P2/P3)

- **Parser:** `docker/versions/cleanup_verify.py:46-53,64-76` (`deleting package id:` and `wasn't found while trying to delete it` from dataaxiom/ghcr-cleanup-action logs; `LEG` regex over **our** matrix job names `cleanup: <pkg>` / `reap: <pkg> (…)`).
- **Producer:** the third-party action's log text, and our workflow's job `name:` template.
- **Decisions:** the `verify-deletes` job pass/fail.
- **Failure modes:** an upstream log wording change makes the check pass vacuously. "No not-found lines" means pass (`judge` at `:79-81`). The docstring already notes the action has no outputs.
- **Direction:** for the job-name half (ours), put the package in a job output or artifact JSON. For the log half, there is no alternative. Add a "planned ≥ 1 for a non-dry-run leg" sanity check so a wording change fails loudly.

### E18 — vergil-python `build.sh` reads six positional lines from an inline Python, and decomposes `VRG_PACKAGE_VERSION` (P2)

- **Parser:** `vergil-python/packaging/build.sh:136-144` (`mapfile` of 6 lines, count-checked), `:152-158` (`${VRG_PACKAGE_VERSION#"${inputs}."}` + regex; `smoke` substring match).
- **Producer:** the inline Python at `:55-133` (ours), and the `staged` builder in vrg-package (vergil-tooling), which sets `VRG_PACKAGE_VERSION=<cpython>+<pbs_tag>.<X.Y.Z>`.
- **Decisions:** which PBS archive and sha256 get fetched and laid out, and the version-consistency gate.
- **Failure modes:** positional coupling (field order). Count-checking makes it loud. The version string is a structured value packed into a string.
- **JSON alternative:** the Python could print JSON, parsed with `jq`, or do the whole layout itself. vrg-package could export the components as separate env vars or a JSON file.
- **Direction:** low urgency. Prefer one JSON object over positional lines.

### E19 — Hook-report formats differ: JSONL in vergil-vm, plain-text lines in vergil-python (P2)

- **vergil-vm:** `scripts/dev/update-deps-lib.sh:49-55` writes `$VRG_DEPS_REPORT` as JSON Lines (`json.dumps`, spec §7.2). This is the good pattern.
- **vergil-python:** `scripts/dev/upstream_refresh.py:516-522` appends free-text notes, one per line, to `$VRG_UPSTREAM_REPORT`. vrg-upstream-refresh (vergil-tooling) then reads them into the PR body.
- **Failure modes:** a note containing a newline splits into two. There is no kind, severity or schema.
- **Direction:** give `VRG_UPSTREAM_REPORT` the same JSONL contract as `VRG_DEPS_REPORT`.

### E20 — Begin/end and include sentinel blocks in our own files (P3)

These are all single-writer codegen or test-only, with exact-count checks. They are acceptable, and are listed for completeness:

- `vergil-vm/scripts/build-template.sh:21` (`# @@INCLUDE path@@`)
- `build-cloud-init.sh:65-69` (`@@PROVISION_FILES@@`/`@@PROVISION_RUNCMD@@`), `opentofu/*/vm/main.tf:7` (`@@PROVISION_ENV@@` `replace()`)
- `tests/check-host-check-lists.sh:62-81` (BEGIN/END host-checks in `validate-custom:25-40` and `run-host-tests.sh`)
- `tests/check-vagrant-plugins.sh:15,105` (extracts the helper block from `40-profile.sh:67-133`)
- `tests/check-test-base.sh:22-26` (extracts heredoc bodies)
- `tests/check-opentofu-contract.sh:324-325` (greps `variable "x"`/`output "x"` from `.tf`; `tofu`'s JSON config output, or `terraform-config-inspect --json`, would be the machine form)
- `tests/check-azure-volume-id-parse.sh:293-298`
- `vergil-containers/docker/generate.sh:244` and `versions/includes.py:24` (`# @include`), `versions/generate.py:79-110,248-258,298` (`BEGIN generated:`/`END generated:` blocks, `ARG` default rewrite, `FROM` read)
- `docker/build.sh:157-159` (generated `smoke_tests` block)
- `vergil-python/scripts/dev/upstream_refresh.py:249-292` (`re.subn` on `vergil.toml` lines with a re-parse check)
- `docker/base/checks-invariants.sh:263,286,300` (sed of our own `/usr/local/bin` wrapper `exec` lines)

---

## Part 1b — Hooks that decide allow/deny by regex over a command string (agent-authored text)

The command text is written by the agent, not emitted by a `vrg-*` tool, so JSON cannot replace it. It is listed because the brief asks for it, and because these are control-flow gates. Every Claude Code payload is read with `jq` (the good pattern) through the fail-closed `hooks/scripts/lib/hook-input.sh:48-100`. The matching that follows is regex over shell text, after `strip_quoted_segments` (`lib/command-match.sh:36-38`, a jq `gsub`).

| ID | Path:line | Decision | Notes |
|---|---|---|---|
| E21 | `.claude/hooks/guard.sh:37-51` (all 14 repos) | deny raw `git`/`gh` when `vrg-hook-guard` is absent | *Withheld: covered by the private security record GHSA-hqc5-r4jw-ch49 (tracked by vergil-project/.github#1940).* |
| E22 | `hooks/scripts/block-raw-git-commit.sh:43` | deny `git commit` (fallback when no guard) | *Withheld: covered by the private security record GHSA-hqc5-r4jw-ch49 (tracked by vergil-project/.github#1940).* |
| E23 | `block-raw-gh-pr-create.sh:38-42`, `lib/command-match.sh:47-74` | deny `gh pr create` / `gh api POST …/pulls` | *Withheld: covered by the private security record GHSA-hqc5-r4jw-ch49 (tracked by vergil-project/.github#1940).* |
| E24 | `block-agent-merge.sh:36-64` | deny merge/approve incl. GraphQL mutation names in the raw text | *Withheld: covered by the private security record GHSA-hqc5-r4jw-ch49 (tracked by vergil-project/.github#1940).* |
| E25 | `block-autoclose-linkage.sh:29-30` | deny `vrg-submit-pr --linkage Fixes\|Closes\|Resolves` | *Withheld: covered by the private security record GHSA-hqc5-r4jw-ch49 (tracked by vergil-project/.github#1940).* |
| E26 | `block-heredoc.sh:20`, `block-associative-arrays.sh:30` | deny | *Withheld: covered by the private security record GHSA-hqc5-r4jw-ch49 (tracked by vergil-project/.github#1940).* |
| E27 | `enforce-host-container-split.sh:37-46` | warn only | list in `lib/host-container-tools.sh:11-22` |
| E28 | `detect-deprecation-warnings.sh:28,38` | advisory | Matches only bare `pytest`/`cargo test`/`go test` in command position. Under the fleet rule that tests run as `vrg-container-run -- …` (or via `vrg-validate`), the leading `--` is not a separator, so **this hook likely never fires** in normal use. It then greps the tool response, which is third-party test output. It also reads stdin without the fail-closed helper (`:10-24`). |

Direction for this family: where hard enforcement matters, keep it in `vrg-hook-guard`, credentials and server-side checks (as the comments already say). For the plugin fallbacks, parsing the command into a real shell AST beats ERE. `shfmt --to-json` (shfmt is already a container tool) or bashlex would give command-position words without the quote-stripping heuristic.

---

## Part 1c — Third-party text (brief)

| Where | What is parsed | Machine-readable mode available but unused? |
|---|---|---|
| `vergil-vm/templates/agent.yaml.skel:290,297` (readiness probe) | `cloud-init status` grepped for `^status: done` / `^status: error` | **Yes**: `cloud-init status --format json` (and `--wait`, plus exit codes 0/1/2 on recent cloud-init) |
| `vergil-vm/templates/provision/40-profile.sh:111,121,131,180` | `vagrant plugin install` output grepped for error phrases; `vagrant plugin list \| grep "^name "` | **Yes**: `vagrant plugin list --machine-readable`; install errors have no structured form |
| `40-profile.sh:41` | `apt-cache madison` emptiness | `apt-cache policy` is no better; acceptable |
| `opentofu/*/vm/cloud-init.yaml.skel:34,76` | `/etc/fstab` grep; `SHA256SUMS` grep then `sha256sum -c` | `findmnt --fstab --json` exists; SHA256SUMS is fine |
| `vergil-vm/tests/test_services.sh:28` | `dpkg -l \| grep '^ii'` | **Yes**: `dpkg-query -W -f='${db:Status-Abbrev}'` (already used in `test_vergil.sh:14`) |
| `vergil-vm/tests/test_credentials.sh:31`, `scripts/vm-verify-credentials.sh:30` | `git config … \| grep` | `git config --get` exit code is enough |
| `vergil-vm/scripts/vm-metrics.sh:17` | `limactl list --json` | already JSON (good) |
| `vergil-claude-plugin/hooks/scripts/block-worktree-bypass-write.sh:117,131,159` | `git rev-parse --show-toplevel`, `--git-common-dir`, `check-ignore -q` | plumbing and exit codes: fine |
| `hooks/scripts/warn-stale-plugin-version.sh:73-136` | Claude Code `installed_plugins.json` via jq; cache path layout `<cache>/<mkt>/<plugin>/<ver>` by string splitting | JSON read is good; the path-layout inference is an undocumented harness detail |
| `vergil-containers/docker/pins/harvest_installed.py:14-45` | first `x.y.z` in `<tool> --version` | per-tool JSON flags exist for some tools; inherent otherwise |
| `docker/pins/resolve_latest.py:316-345` | `curl -I` `Location:` header to find the latest release tag | **Yes**: the GitHub REST `releases/latest` JSON (the vergil-vm `update-deps.sh:32-44` already uses the releases API JSON) |
| `docker/pins/resolve_latest.py:547-621`, `resolve_toolchains.py:401-420,677` | upstream SHA256SUMS / checksum files split on whitespace | inherent |
| `docker/versions/lifecycle/adapters/gcc.py:49-59`, `sources.py:189` | regex over gcc.gnu.org HTML and directory listings | no API; inherent and fragile |
| `docker/versions/lifecycle/runtime.py:36-57` | deb822 `Packages`/`Release` stanzas | inherent (a proper deb822 parse) |
| `docker/versions/lifecycle/publish.py:620-630,682-686` | `gh pr create` stdout URL regex; `git ls-remote` tab split | `gh pr create` has no `--json`; `gh api` POST would return JSON. `ls-remote` is a plumbing format |
| `docker/rust/checks.sh:101`, `cpp-gcc/checks.sh:64,111`, `cpp-clang/checks.sh:70,91`, `base/checks-invariants.sh:92-93,172,325-332` | `rustup component list`, `--version` lines, `clang -v` "Selected GCC installation", `/etc/os-release`, `dpkg-query` | os-release is a key=value spec (could be sourced); others inherent |
| `vergil-python/packaging/build.sh:170` | `tar -tzf \| cut -d/ -f1` | inherent |
| `scripts/ghcr-personal-cleanup.sh:39-53` | `gh api --jq` | already JSON (good) |

---

## Part 1d — Category H: human-authored text, parsed (owner scope change)

Here a human wrote the text (a hand-edited file, a typed chat reply, or comment text), and a hook, script or skill-driven agent parses it to decide something. For each entry: what gates on it, its priority, and the **tool that would let the human produce the structured form**, the way vrg tools already mechanize the agent's steps.

The hooks in my scope do **not** parse human prompt text: there is no `UserPromptSubmit` hook in `hooks/hooks.json`, and every PreToolUse/PostToolUse/SubagentStop hook reads agent-authored tool input or our own files. The human-text parsing sits in (a) hand-edited repo files read by scripts and gates, and (b) skills that have the agent read a human's chat or comment reply as a decision (listed in Part 2b). H1–H5 are the script/hook side; H6–H12 are the skill side.

| ID | Parser (path:line) | Human text | Gates | Priority | Replacement tool |
|---|---|---|---|---|---|
| H1 | `vergil-claude-plugin/hooks/scripts/block-worktree-bypass-write.sh:139` | hand-editable `.gitignore` line `.worktrees/` (E9) | whether every main-worktree Write/Edit is denied; fails **open** on `/.worktrees/`, CRLF or a trailing space | P1 | `vrg-repo-config worktrees enable` (or a `vergil.toml [worktrees]` key set by `vrg-github-repo-config`), with the hook switched to `git check-ignore` exit codes |
| H2 | `vergil-claude-plugin/scripts/bin/validate-custom:17-42,122-218` | hand-edited YAML frontmatter (`tools:`, `model:`) and the hand-edited Markdown table under `## Agents` in `docs/site/docs/agents/models.md` (E8) | the validation gate on agent tool sets and model pins | P1 (gate) | `vrg-agent-model set <agent> <model> --reason …`, which writes a `models.yml` data file and regenerates the docs table and frontmatter; validate-custom then reads YAML with a parser |
| H3 | `vergil-vm/scripts/build-cloud-init.sh:20-22`, `tests/check-provision-manifest.sh:14-40` | hand-written line-2 comment `# vergil-provision: context=… cadence=… guard=…` (E11) | root versus user execution of each provision script on cloud VMs | P1 | `vrg-vm provision-step add <script> --context root\|user --cadence once\|boot [--guard …]`, writing a`templates/provision/manifest.yml` that both generators read |
| H4 | `vergil-containers/docker/pins/extract_pins.py:20-39`, `resolve_latest.py:404-422,705-712`, `workflow_images.py:96-105`; `vergil-vm/scripts/dev/update-deps.sh:74,100,112` | hand-typed version literals in Dockerfiles, fragments, YAML skeletons and shell (`ARG X_VERSION=`, `pip==`, `go install …@v`, `NERDCTL_VERSION=`, `setup_N.x`, `minimumLimaVersion:`) (E12) | the CI pin-justification gate (an unrecognised idiom escapes it), the auto-refresh PRs, and the Trivy image the gate runs | P1 (gate escape) | `vrg-pin set <tool> <version> --reason … [--state active\|auto-managed]`, writing`pins.yml`;`generate.py` renders every `ARG` default and the vm pins from it |
| H5 | `vergil-containers/docker/build.sh:129,132`, `scripts/bin/pr-image-build:143` | hand-written `ARG UPGRADE_DATE` / `ARG APT_MIRROR=` lines in templates (E14) | whether the daily OS-upgrade cache bust is passed (silent staleness if someone adds a default) | P2 | a `build-args` declaration in `docker/versions/manifest.yml`, edited with a `vrg-image-manifest` subcommand or validated by `manifest.py` |
| H6 | `skills/merge-review/SKILL.md:1012-1020` | the human's exemption reply body: exactly one `Decision: approve` line (`vrg-ruling-reply` posts it; `vrg-ruling read` returns `{"request","reply","body"}`, and the agent then text-parses `body`) | merge-review exemption, and so whether a PR can be handed off unreviewed | P1 | the tool already exists. `vrg-ruling read` should return a typed `decision: "approve"\|"refuse"` field (the reply already carries a `<!-- vrg-ruling kind=response … -->` marker; put the decision in it as JSON), so the agent never reads `body` |
| H7 | `skills/merge-review/SKILL.md:708-716`, `issue-implement/SKILL.md:1594-1601`, `issue-validate/references/operational-task-lifecycle.md:110-130`, `epic-implement/SKILL.md:696-700`, `hoshin/references/daily.md:513` | `Human ruling: <ID> <word>: …` and `Human ruling: security: <k> findings: …` lines. The human rules in chat; the agent transcribes the ruling into a trusted comment, and later runs parse that line to settle items | whether a non-review item, security item or batch extract/unbatch is settled, filed or acted on | P1 | `vrg-ruling` for non-review items: `vrg-non-review-item request` posts the request, the human answers with `vrg-ruling-reply <id> --item <ID> --ruling file\|fix\|drop\|extract…`, and readers get JSON. This removes the agent transcription step |
| H8 | `skills/epic-review/SKILL.md:198-204` | one free-text chat reply that "confirms or redirects the whole batch" | routing of 4 queue items (close, move, size, defer) | P1 | `vrg-intake-route plan --batch` writes a decision sheet (TOML/JSON, one row per item with a default action). The human edits or approves it with `vrg-intake-route apply <sheet>` |
| H9 | `skills/epic-create/SKILL.md:522-528,815,971-972,1038,1426,1541` | "only on the human's word": another review round, a stage tick, the design approved, the stages confirmed | the epic-create stage machine (dispatch of review rounds, checkpoint ticks) | P1 | `vrg-checkpoint` already owns the block. Add a human-run `vrg-checkpoint approve <ref> --stage <s> [--another-round]` (a ruling-style command whose marker the skill reads), in place of conversational assent |
| H10 | `skills/epic-create/SKILL.md:1300-1336` | the human's answer to "is this a security run", recorded by the agent as `Security run: yes\|no` plus a prose first line | whether the run follows the security path for its whole life | P1 | `vrg-ruling-reply`-style `vrg-security-run set <planning-ref> yes\|no`, emitting a JSON marker |
| H11 | `skills/hoshin/references/calendar.md:85-95,229`, `hoshin/references/logbook.md:289-291`, `hoshin/references/security.md:51,257,275`, `hoshin/SKILL.md:202` | chat answers: late or not performed, edit or approve, file this follow-up | the logbook entries published (public), the follow-ups filed, and the screened text | P2 (public record) | `vrg-hoshin decide` — a sheet of pending decisions (period closure, entry approval, follow-ups), edited and applied like H8 |
| H12 | `skills/steering-audit/SKILL.md:182`, `issue-implement/SKILL.md:782-788,814`, `epic-implement/SKILL.md:827,852`, `epic-create/SKILL.md:384,1132-1139,1280,1689` | free-text approval or confirmation in chat (split approved, bookend key matches confirmed, abandon confirmed, org choice) | issue creation, splits, keys that "silently mark" items, and abandonment | P1–P2 | per decision: route through `vrg-ruling` request/reply (it already gives a machine marker and a trusted author), not conversational assent |

Pattern: the fleet already has the right primitive in `vrg-ruling` / `vrg-ruling-reply` (a human-run command, a machine marker, trusted-author checks and a JSON read), but it is used only for merge-review exemptions. The other human decisions arrive as chat or free-text comment lines that an agent reads or transcribes. Generalising `vrg-ruling` (typed decision field, item IDs, batch sheets) would cover H6–H12. For hand-edited files (H1–H5), the move is a data file plus a small `vrg-*` setter, so humans never hand-type a format that a regex later reads.

---

## Part 2 — Skills inventory (agent reads a vrg tool's plain text or a structured block out of a GitHub comment)

One line each. These are prose instructions to the agent (an LLM parser), recorded to seed the agent-side audit. Paths are under `vergil-claude-plugin/skills/`.

1. `issue-implement/SKILL.md:142-150`, `epic-retrospective/SKILL.md:115`, `epic-create/SKILL.md:602`, `merge-review/SKILL.md:439-448`: `vrg-epic-parent` "prints one line, `<epic ref> <kind>`", which the agent splits to pick the epic and its kind. `issue-implement/SKILL.md:886` implies a JSON form exists ("an exit 1 there, with no JSON").
2. `issue-implement/SKILL.md:396-410`: parse the implementer's `Implementer result:` text block (E5).
3. `agents/task-runner.md:90-97`: a non-empty `Beyond the issue:` line stops the run (same block).
4. `merge-review/SKILL.md:585-629`: the agent checks the reviewer reply's last non-empty line `Diff read: through line <n>` against `wc -l` and `tail -c1 | od` (E4).
5. `merge-review/SKILL.md:65`, `:1223-1252`, `issue-implement/SKILL.md:1047-1049,1082`, `hoshin/SKILL.md:298`, `hoshin/references/logbook.md:189`, `epic-retrospective/SKILL.md:346`: the **eligibility line** is the closing comment's first line and is copied verbatim into `report-ready --notes`, where downstream tools read it.
6. `merge-review/SKILL.md:1012-1020`: the exemption reply's decision is read as exactly one line starting `Decision:` that equals `Decision: approve` (case/whitespace rules spelled out).
7. `merge-review/SKILL.md:492`: entries between `<!-- vrg-epic-docs -->` and `<!-- /vrg-epic-docs -->` in a body.
8. `epic-create/SKILL.md:732-750`: progress-comment marker lines `Epic: <ref>`, `Docs task: <ref>`, `Tasks filed: yes`, `Security run: yes|no` ("the queue view parses them; the latest of each wins"). `vrg-queue` parses these too.
9. `epic-create/SKILL.md:725`: the progress comment's **first line** is shown by `vrg-queue planning` as the item's note, and a `held:` note overrides it.
10. `epic-create/SKILL.md:771-781`, `:1243`: the `<!-- vrg-checkpoint:epic-create -->` … `<!-- /vrg-checkpoint:epic-create -->` block. `:981-983`: `vrg-checkpoint reconcile` prints change lines and posts a comment with first line `vrg-checkpoint: reconciled epic-create`.
11. `epic-create/SKILL.md:494-500`, `:521`: the round count is rebuilt from the latest trusted comment whose first line starts `Design review: <stage> round <n>`.
12. `epic-create/SKILL.md:430`: a delegate's reported `Files written:` line (other than `none`).
13. `epic-create/SKILL.md:800,947,1024`, `:1250-1316`: marker semantics across resume (closed-not-planned refs, yes/no precedence).
14. `epic-review/SKILL.md:150`: `vrg-intake-route … size` prints `Sized <ref>: epic-size <X>, about <n> tasks.` `:160-162`: dated `Size cleared <date>: …` marker comments reset sizing. `:313,413`: the `Epic:` marker on an item.
15. `fixture-run/SKILL.md:293-296`: take the issue number from `vrg-issue-create`'s `Created <url>, linked under epic <slug>.` `:310`: `created <url>` on partial failure.
16. `intake-capture/SKILL.md:46`: report the URL from `Created <url> (intake, under <epic>).`
17. `issue-implement/SKILL.md:1125-1132`, `agents/task-runner.md:118-123`: "read the merge from the tool's output, never from the exit status alone" (`vrg-submit-pr` stdout).
18. `pr-repair/SKILL.md:390-404,419`: `vrg-submit-pr --push`: "the push is confirmed from its output", and the release and reason the output names.
19. `issue-implement/SKILL.md:642`: abort when git prints any `fatal:` during a rebase (git text, via vrg-git).
20. `issue-implement/SKILL.md:420-421,552-555`, `:1707-1715`, `hoshin/SKILL.md:98`, `steering-audit/SKILL.md:167`: `status --porcelain` / `git log a..b` "prints nothing" emptiness checks. These are fine as machine formats, but `-z` is not used.
21. `issue-implement/SKILL.md:113`, `issue-deploy/SKILL.md:44`, `issue-validate/SKILL.md:43`, `epic-implement/SKILL.md:24`, `epic-retrospective/SKILL.md:37`, `epic-create/SKILL.md:539`, `epic-review/SKILL.md:101`, `pr-repair/SKILL.md:149`, `steering-audit/SKILL.md:59`, `issue-validate/references/operational-task-lifecycle.md:24`: `vrg-whoami --mode` text compared to `user`, which must print `ok`.
22. `merge-review/SKILL.md:92-98`, `issue-implement/SKILL.md:212-228`, `epic-implement/SKILL.md:87-94`, `pr-repair/SKILL.md:161,271`, `fixture-run/SKILL.md:260,376`, `issue-validate/references/operational-task-lifecycle.md:36-74`: work only from what `vrg-issue-read` printed to stdout, with untrusted items "reported on stderr as metadata only". This is a text-stream trust split; a `--json` form exists (used in `hoshin/references/daily.md:150-156`).
23. `merge-review/SKILL.md:524,934,1115-1127`, `:1242`: tools "print the request's path" / "comment ID" on stdout, and `vrg-ruling-reply` commands on stderr, which the agent picks up.
24. `merge-review/SKILL.md:578`: `vrg-merge-review-check` exit 0 "prints the summary" (`counts`, `security`, `fix_status`, `leading_prose`), read by the agent for the step comment. Shape not confirmed here.
25. `hoshin/references/daily.md:74-82`, `:156-160`: ops issues identified by title `ops: <repo> / <job> failing` plus label, and each report's **first line** marker `ops-report: failure|cancelled|recovered`; "the latest marker gives the state".
26. `hoshin/references/daily.md:243-300`: `agent-audit` `missing-marker` findings read from workflow logs and run conclusions.
27. `hoshin/references/daily.md:505-532`: `<!-- vrg-ruling kind=request -->` and `<!-- vrg-ruling kind=response request=<id> reply=<id> -->` markers; lists under `Awaiting a ruling` with no later `Human ruling:` line; `open-request.json` read from the state dir.
28. `issue-validate` (`operational-task-lifecycle.md`) and `hoshin/references/daily.md:252`: a validation recorded as `Outcome: SUCCESS` in a closing comment gates the go-live interpretation.
29. `epic-implement/SKILL.md:730`: a run "reports `closed: no change`" to show at the gate.
30. `fixture-run/SKILL.md:335-340`: `<Python:>`/`<Rust:>`/`<TypeScript:>` paragraph markers in a template body, stripped by the agent.
31. `issue-implement/SKILL.md:740`: `vrg-non-review-item next-id` prints the next `N0.<i>` ID.
32. `deprecation-triage/SKILL.md:50`: issue search results on stdout, with the rest on stderr as metadata only.

Size: **32 inventory entries** covering about 60 distinct line references across 14 skills plus 2 agent files. The hits cluster in `epic-create`, `merge-review`, `issue-implement` and `hoshin`. Positive counter-examples already in the skills: `batch-start` prints `{"ok","resumed","issues","base_sha"}` (`issue-implement/SKILL.md:1371-1376`), `unbatch` check prints `{"ok","split","remaining"}` (`:1637`), `vrg-ruling read` prints `{"request","reply","body"}` (`merge-review/SKILL.md:960`), and `vrg-issue-read --json` (`hoshin/references/daily.md:150`).

### Part 2b — Skills that have the agent read a human's free-text reply as a decision

One line each (paths under `vergil-claude-plugin/skills/`):

1. `merge-review/SKILL.md:1012-1020`: the exemption reply's `Decision: approve|refuse` line in the reply body (H6).
2. `merge-review/SKILL.md:708-716`: `Human ruling: <ID> <word>: …` lines settle review items (H7).
3. `merge-review/SKILL.md:1096-1104`: a merge-review exemption only when "the human says so in this session" or the caller's prompt carries it.
4. `issue-implement/SKILL.md:47,77,462,726`: non-review items filed or fixed "only as the human approves". The ruling comes from the session and is recorded as a ruling line.
5. `issue-implement/SKILL.md:782-788,814`: the human approves a split or a new issue's form in chat.
6. `issue-implement/SKILL.md:1594-1654`: extract/unbatch/stop decisions, recorded with "the word its `Human ruling:` line records".
7. `issue-validate/SKILL.md:188`, `issue-deploy/SKILL.md:339`, `issue-validate/references/operational-task-lifecycle.md:110-130`: items filed only as the human approves, and the security counts line `Human ruling: security: <k> findings: …`.
8. `epic-implement/SKILL.md:696-700`: the same counts line at the epic gate.
9. `epic-implement/SKILL.md:827,852`: change the plan or ordering "only as the human says", and "when the human says" to submit.
10. `epic-create/SKILL.md:384`: the human's confirmation of a listing.
11. `epic-create/SKILL.md:522-528`: dispatch another review round only "on the human's word".
12. `epic-create/SKILL.md:815,971-972`: tick a stage when "the human says it is done".
13. `epic-create/SKILL.md:1038`: init with "the stages the human confirms".
14. `epic-create/SKILL.md:1132-1139`: bookend key matches confirmed by the human ("a wrong key silently marks…").
15. `epic-create/SKILL.md:1280`: abandoning the skeleton on the human's confirmation.
16. `epic-create/SKILL.md:1300-1336`: the security-run yes/no answer (H10).
17. `epic-create/SKILL.md:1426,1541`: the design approved in conversation, and "once the human says" the spec is done.
18. `epic-create/SKILL.md:643`: the human chooses what to plan next from the summary.
19. `epic-create/SKILL.md:1689`: the human's choice between duplicate-or-move for cross-org tasks.
20. `epic-review/SKILL.md:198-204`: one free-text reply confirms or redirects a batch of 4 (H8).
21. `epic-review/SKILL.md:243,275`: an item belongs to an epic when "the human says", and a ruling that narrows scope goes to the human.
22. `hoshin/SKILL.md:202`: no follow-up filed without "the human's decision in this run".
23. `hoshin/references/calendar.md:85-95,229`: the human chooses late or not performed for open periods.
24. `hoshin/references/logbook.md:289-291`, `hoshin/references/security.md:51,257,275`: the human picks edit or approves the text of public entries and issues.
25. `steering-audit/SKILL.md:182`: wait for the human's decision per finding.
26. `pr-repair/SKILL.md:356-358`: the human replies with `vrg-ruling-reply`. This is structured; it is listed as the positive model.

Size: **26 entries** (about 45 line references across 10 skills).

---

## Part 3 — Cross-cutting patterns

1. **Records hidden inside a string inside an env file.** `provision.env` carries `;`/`|` record lists (E1, E2) that three different parsers read (bash `IFS`, the OpenTofu regex, `case` globs), one of which feeds a firewall. This is the clearest single candidate for a versioned JSON document (`vergil-provision/1`) emitted by vrg-vm and read with `jq` in the guest and as typed variables in tofu.
2. **LLM result contracts split between JSON and trailer lines.** The merge reviewer got a schema'd JSON block, but its completeness claim (`Diff read:`) stayed a plain-text trailer, and the implementer's whole result is plain `key: value` lines (E4, E5). Both are versioned "by convention". Moving every field into one fenced JSON block with a `schema`, captured by a SubagentStop hook and checked by a tool, would remove the agent's own `wc`/`od`/line-matching work.
3. **One string, several grammars.** The Agent `description` (guard bash ERE versus `register.tsx` JS regex, E6), marker lines in comments (skills plus `vrg-queue`), the eligibility line (skill, report-ready notes, downstream readers). There is no single owned grammar with shared test vectors.
4. **Identity by human-visible text.** Issue titles (`language lifecycle: …`, `ops: … failing`, `Epic (ad hoc): …`, E16 and skills #25), first lines of comments, and `.gitignore` lines (E9) are used as keys. A human edit can silently orphan or duplicate. Hidden versioned markers or labels, read through the trusted-read layer, are sturdier.
5. **Pins as text in code.** The vm and containers both scrape version literals out of Dockerfiles, YAML skeletons and shell (E12). vergil-containers already has the better pattern for families and toolchains (`manifest.yml` → `generate.py` renders `ARG` defaults); extending it would turn the scrapers into generators.
6. **Plain-stdout control signals from our own tools.** `--ensure-dir` path equality (E3), `vrg-epic-parent` "one line", `vrg-whoami --mode`, "read the merge from `vrg-submit-pr` output", `Created <url>` (skills #1, #15–18, #21). Several tools already have JSON modes (`vrg-issue-read --json`, batch tools); the rest should get them, and the hooks and skills should switch.
7. **Inconsistent hook-report contracts.** `VRG_DEPS_REPORT` is JSONL with a spec, while `VRG_UPSTREAM_REPORT` is free text (E19). One schema'd JSONL contract for every repo hook would fit the engineering principle.
8. **Good patterns to copy.** jq over Claude Code hook payloads with fail-closed shape checks (`lib/hook-input.sh`); the `merge-review-capture/1` JSON record with sha256 (`capture-merge-review-result.sh:162-168`); `limactl list --json`; `gh … --json`; SARIF-presence plus explicit `result=` in the Trivy gate; `dpkg-query -f` formats; strict count checks on every sentinel rewrite (`generate.py`, `check-host-check-lists.sh`).
9. **Silent no-ops in advisory hooks.** `detect-deprecation-warnings.sh` probably never matches the containerised test commands the fleet mandates (E28). The `.gitignore` worktree signal and the untrimmed `identity-mode` value fail open (E9, E10). Fail-open on a parse miss is the failure mode to look for in the remaining audits.

10. **Human decisions arrive as chat, then get transcribed.** Most human rulings reach the record through the agent retyping a chat reply as a `Human ruling:` or `Security run:` line (Part 1d, Part 2b). `vrg-ruling` is the one place where the human runs a command and the record is machine-written. Generalising it is the H-category fix.

Side note (not parsing): `agents/bootstrap.md:38` instructs running raw `git branch --show-current`, which the hook guard blocks in managed repos. It should be `vrg-git`.
