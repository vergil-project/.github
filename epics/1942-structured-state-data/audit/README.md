# Structured-data audit (2026-11-30)

This directory holds the input documentation for epic
[vergil-project/.github#1942](https://github.com/vergil-project/.github/issues/1942).
The audit was ad hoc and read-only. It surveyed the code of every Vergil repo for places where
text is parsed into data with regexes, line matching or marker scanning, and classified each by
who produces the text:

1. **Own text.** Vergil writes it and Vergil parses it. Candidate: versioned, schema-defined JSON.
2. **Human text (H).** A human writes free text and Vergil parses it. Candidate: a tool the human
   runs that emits the structured form (vergil-project/.github#1936).
3. **Third-party text.** Candidate: the tool's machine-readable mode, where one exists.

| File | Scope |
| --- | --- |
| [00-SUMMARY.md](00-SUMMARY.md) | Consolidated summary: patterns, P1 hot spots by subsystem, proposed first slices |
| [A-github-state.md](A-github-state.md) | vergil-tooling: rulings, merge review, epics, intake, checkpoints, linkage |
| [B-release-pr.md](B-release-pr.md) | vergil-tooling: release, release lock and groups, PR workflow, commits, records, refs |
| [C-tooling-rest.md](C-tooling-rest.md) | vergil-tooling: config, containers, VMs, git/gh helpers, hook guard, update-deps |
| [D-actions-workflows.md](D-actions-workflows.md) | vergil-actions and every workflow in the fleet |
| [E-plugin-vm-containers.md](E-plugin-vm-containers.md) | Plugin hooks and agents, vergil-vm, vergil-containers, the smaller repos; skills inventory |

The reports are kept as the audit produced them, with one exception: details covered by
private security records are withheld, and each withheld spot names its record. Path and line
references are to each repo's `develop` branch as of 2026-11-30.
