# Structured-data audit — consolidated summary (2026-11-30)

The audit covered all Vergil code (not skills prose). It looked for places where text is parsed into data with regex, line matching or marker scanning. It is read-only, and no repository was changed. Detail is in the five area reports in this directory:

| Report | Scope | Own-text findings | Human (H) | 3rd-party |
|---|---|---|---|---|
| A-github-state.md | tooling: rulings, merge-review, epics, intake, checkpoints, linkage | A1–A30 | 8 | brief |
| B-release-pr.md | tooling: release, lock, groups, PR workflow, commits, records, refs | B1–B22 | 8 | B23–B39 |
| C-tooling-rest.md | tooling: config, container, VM, git/gh helpers, hook guard, update-deps | C1–C21 | 8 | section |
| D-actions-workflows.md | vergil-actions + every workflow in the fleet | D1–D14 | 6 | section |
| E-plugin-vm-containers.md | plugin hooks/agents, vergil-vm, vergil-containers, small repos | E1–E28 | 12 | section + skills inventory |

The findings fall into three categories:

1. **Own text** — we write it and we parse it. Convert it to versioned, schema'd JSON.
2. **Human text (H)** — a human writes free text and we parse it. Replace it with a tool that emits the structured form (principle filed as .github#1936).
3. **Third-party text** — use the tool's machine-readable mode where one exists.

## Systemic patterns (seen in every area)

1. **No shared envelope.** There are about 20 `Key: value` regexes, plus HTML-comment markers, title prefixes, `(#N)` commit suffixes, TSV files, env-file strings and first-line markers. Each has its own rules for whitespace, case and anchoring.
2. **No schema versions.** No text format carries a version. Most of the JSON we already write also lacks one; only `pr_workflow/state.py` (v2) and the CI-evidence manifest have one. Compatibility is keyed on the vergil-tooling release number.
3. **Hybrids.** JSON is located by regex inside markdown: the release state block (B1) and the reviewer result fence (A7/E4). Agent results are half JSON with trailing text lines, such as `Diff read:` and `Implementer result:`. When the PR-body prose and the relay JSON disagree, the prose wins (B9).
4. **One string, several grammars.** Released records are parsed twice (B4), security records once in Python and once in jq (B17), and agent descriptions by a guard plus a UI (E6).
5. **Markers with no producer.** The LLM types `Epic:`, `Docs task:`, `Tasks filed:`, `Planning:` and the eligibility line (A10–A11, A5). No tool renders them.
6. **"Any matching line wins."** A quoted old marker counts, and a later contrary record never revokes an earlier one. For example, `Outcome: SUCCESS` in any comment closes the task (A12).
7. **Human-visible identifiers used as keys.** Issue titles (B3, B18, E16), commit subjects (B12, C6), image tags (C4) and asset file names (C13) are all read back as identity.
8. **Our own plain stdout used as a control signal.** Examples: the `Created <url>,` sentence (C1), the container-run banner mixed into JSON stdout (C3), the repo-config audit (D1), branch-sweep (D2), the merge-review request (E3) and the vrg-validate screen output (C2).
9. **Failures are hidden.** Parse misses fail open: freeze state (B), identity-mode (C11/E10), the `.gitignore` worktree line (E9), the D1 silent success, and the D3 `2>/dev/null || ""`.

## P1 hot spots, grouped by subsystem (candidate epic workstreams)

- **Merge gate and rulings** (closest to the alignment-stage epic): A1/A3/A5 (exemption byte-match, eligibility line, record line), A6, A7/E4, H-A1/H-A2/H-E6/H-E7 (human `Decision:` and `<id>: <text>` replies). The reusable envelope already exists: `rulings/marker.py` (agent-authored, last line, single marker) plus `rulings/post.py` and `rulings/comments.read_stream`. It needs a JSON payload.
- **PR linkage and batch identity:** A8/B8 (count of `Closes` lines → batch, which picks squash or rebase), A9/B12/H-B1 (`(#N)` suffix, which collides with GitHub's `(#PR)`), B9, B11 (writer ledger), H-B2.
- **Epic and planning state:** A10–A18 (planning close, parents, blockers, chains, proxies/C12, release-group records B7/A17, checkpoint list), A12 operational outcome.
- **Release pipeline:** B1–B6, B10, B17, B18, D3 (unvalidated `vrg-version show`).
- **Agent result contracts:** E4, E5, E6, E3, E7. These overlap with the planned agent-side audit.
- **Tool stdout contracts:** C1, C3, C2, D1, D2. Every vrg tool that another component reads needs `--json`.
- **VM and containers:** E1 (firewall ports from a regex), E2 (provision.env, see the security note), E11, C4, C8, C13.
- **Human-input tools** (new tools): `vrg-ruling-reply --decision/--items`, `vrg-pr-review`, `vrg-commit --issue`, `vrg-pr-workflow link|unlink`, `vrg-checkpoint approve`, `vrg-config set`, `vrg-pin set`, `vrg-npm-exception add`, `vrg-agent-model set`, `vrg-host identity set`, and others.

## Not epic work — check now

- **E2:** *Withheld: covered by the private security record GHSA-p5w2-rfr2-9j4p (tracked by vergil-project/.github#1939).*
- **E21–E26:** *Withheld: covered by the private security record GHSA-hqc5-r4jw-ch49 (tracked by vergil-project/.github#1940).*
- **D3 / version-divergence:** `2>/dev/null || main_version=""` silently disables the version-bump gate.
- **C4:** `vrg-container-cache clean-all` deletes any local image whose tag contains `--`, from any repository.
- **C3:** the container-run banner goes to stdout. Moving it to stderr is a one-line fix that helps every caller.
- **E:** `agents/bootstrap.md:38` tells the agent to run raw `git`.

## First slices the agents proposed independently (they agree)

1. Shared JSON codec and envelope: a schema id and version, last-line agent-authored marker, and strict unknown-key refusal. Retrofit versions onto the existing JSON.
2. Merge gate and rulings records, including the structured human `vrg-ruling-reply`. This directly unblocks the alignment-stage epic.
3. `--json` on every vrg tool whose output another component consumes, and banners moved to stderr.
4. PR linkage and batch identity via relay JSON and commit trailers.
5. Release tracking state and records.
6. Epic, planning and proxy markers.
7. VM provision manifest and container image labels.
