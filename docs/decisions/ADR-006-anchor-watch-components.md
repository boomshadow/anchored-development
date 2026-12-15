---
title: "Drift Detection, Index Checks and the Spec and ADR Skills Come From anchor-watch"
description: "This repository's CI checks every change for drift and checks its indexes with anchor-watch's GitLab CI/CD components, drift-check and index-check, included at a pinned anchor-watch release that Renovate proposes the next version of. The drift check runs in branch pipelines (branch_pipelines: true), because the GitLab project that runs CI is a pull mirror with no merge requests. How the drift detector works (its read-only tool set, its isolation from repository and user settings, and its instructions) is decided and specified in anchor-watch, not here. The spec and ADR skills come from anchor-watch's Claude Code plugin, anchored-development@anchor-watch, enabled in the committed .claude/settings.json and pinned by release tag through the marketplace ref, which the central Renovate configuration advances. Rejected: keeping a copy of the drift detector's runner, its instructions and the index generators in this repository; keeping copies of the spec and ADR skills; and running the drift check in merge request pipelines only."
status: accepted
tags: [ci, drift-detection, index-generation, anchor-watch, gitlab-components, claude-code-plugin, skills, dogfooding, renovate]
---

# ADR-006: Drift Detection, Index Checks and the Spec and ADR Skills Come From anchor-watch

## Context

SPEC-000 requires drift detection on every change and generated spec and ADR indexes, and leaves the tooling to each project. This repository follows its own framework, so its changes are checked the way an adopting project's are.

[anchor-watch](https://github.com/boomshadow/anchor-watch) is the reference tooling for that: one versioned Docker image whose `anchor-watch drift` checks a change for drift and whose `anchor-watch index` generates and checks the indexes, published with GitLab CI/CD components that run it. A project includes the components at a version. anchor-watch also publishes a Claude Code plugin whose `spec`, `adr` and `drift-check` skills write and check specs and ADRs through the same image.

The alternative is for each repository to keep its own copy of the drift detector's runner script, its instructions, the index generators and the spec and ADR skills, so that every fix to that tooling is copied into each repository by hand.

CI for this repository runs on its GitLab pull mirror, which has no merge requests. Every change reaches `main` through a branch, and the branch pipeline is where it is checked.

## Decision

- **`.gitlab-ci.yml` includes anchor-watch's `drift-check` and `index-check` components** at a pinned anchor-watch release. Renovate proposes the next version; the maintainer's central Renovate configuration, which this repository's `renovate.json` does not show, offers only versions whose release was published.
- **The drift check runs in branch pipelines** (`branch_pipelines: true`), on every branch other than `main`, Renovate's included. The component's default, merge request pipelines only, would never run on a project with no merge requests.
- **The index check runs in the `validate` stage** on every branch, `main` included.
- **The drift detector's behaviour is anchor-watch's.** Its read-only tool set and its isolation from repository and user settings, hooks and MCP servers are decided in anchor-watch's [ADR-003](https://github.com/boomshadow/anchor-watch/blob/main/docs/decisions/ADR-003-read-only-drift-detector-tools.md), the image as a CLI toolkit with Claude Code as the engine in its [ADR-004](https://github.com/boomshadow/anchor-watch/blob/main/docs/decisions/ADR-004-cli-toolkit-with-claude-as-engine.md), and where the detector's instructions come from in its [ADR-005](https://github.com/boomshadow/anchor-watch/blob/main/docs/decisions/ADR-005-drift-instructions-split.md). Its [SPEC-002](https://github.com/boomshadow/anchor-watch/blob/main/docs/specs/SPEC-002-drift-check.md) specifies the check.
- **This repository adds no instructions of its own.** Its conventions, such as its branching model, are in `AGENTS.md`, which the detector reads as data about the repository.
- **Before a push, `anchor-watch-local drift` runs the same check locally**, with the developer's own Claude Code, from the image version the plug names.
- **The spec and ADR skills come from anchor-watch's Claude Code plugin.** The committed `.claude/settings.json` adds the `anchor-watch` marketplace, pinned by release tag through its `ref`, and enables `anchored-development@anchor-watch`. The maintainer's central Renovate configuration advances that `ref` with each release, as it does the component pins. This repository carries no copied skills; its own writing conventions are in `AGENTS.md`, which the skills read.

### Rejected: a copy of the tooling in this repository

Each fix to the runner or the instructions becomes a change copied by hand into every repository that holds a copy, and the copies diverge between rounds. A copy also makes this repository's checks bespoke, so they prove nothing about the tooling adopters run.

### Rejected: copies of the spec and ADR skills in this repository

The same reasoning as for the runner: each improvement to a skill becomes a change copied by hand into every repository, and the copies diverge. The skills a contributor uses here would also differ from the ones adopters use.

### Rejected: running the drift check in merge request pipelines only

That is the component's default, and it suits a project that has merge requests. This project's CI runs on a pull mirror with none, so the check would never run.

## Consequences

- An improvement to the drift detector or the index generator reaches this repository as a version bump.
- How the detector reads a change, what it may do and what it is told are documented in anchor-watch, not here.
- The drift check needs a Claude credential: a masked CI/CD variable on the mirror project.
- Every push to a branch runs one drift check.
- A developer trusts the folder once and installs the plugin with `claude plugin install anchored-development@anchor-watch --scope project`; Claude Code then serves the pinned release's skills.
- An improvement to the spec or ADR skills reaches this repository as a bump of the marketplace `ref`.

## Related Artifacts

- [SPEC-000](../specs/SPEC-000-anchored-development.md) — "Drift Detection" sets the requirement this satisfies
- `.gitlab-ci.yml` — the component includes
- `.claude/settings.json` — the plugin's marketplace pin and enablement
- `AGENTS.md` — this repository's writing conventions, which the skills read
- [anchor-watch](https://github.com/boomshadow/anchor-watch) — the components, the image, the local plug, and the Claude Code plugin
