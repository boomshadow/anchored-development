# Contributing to Anchored Development

Contributions are welcome. This repository is the authoritative source for the Anchored Development framework, so changes here have broad impact.

## How to Contribute

- **Spec changes**: Open an issue first to discuss before submitting a PR.
- **Website, tooling, or typo fixes**: PRs are welcome directly.

## Workflow

This repository, on GitHub, is the source of truth: code, pull requests, issues and releases live here.

CI runs on [`boomshadow-dev/anchored-development`](https://gitlab.com/boomshadow-dev/anchored-development), a public GitLab pull mirror whose only job is to run `.gitlab-ci.yml` on the maintainer's self-hosted runners. It has no merge requests or issues, so CI runs in branch pipelines. A GitHub Actions workflow triggers the mirror pull right after each push, and the pipeline's result posts back to the GitHub commit as the `ci/gitlab/gitlab.com` status.

### Pull requests from forks

The mirror copies only branches of this repository, so a pull request from a fork gets no CI. The maintainer reviews a fork's pull request locally and, when satisfied, pushes its commits to a branch in this repository. CI then runs on those same commits, and the status shows on the pull request.

### Branch protection

A ruleset on `main` blocks force-pushes and deletion, and admits a commit only once it carries a passing `ci/gitlab/gitlab.com` status. That pipeline includes the drift detection CI job, so every change is checked for artifact consistency before it lands.

## Licensing

By contributing, you agree that your contributions are licensed under the project's existing terms — MPL 2.0 for code, CC BY-SA 4.0 for spec text and website files.
See [ADR-001](docs/decisions/ADR-001-licensing.md) for details.
