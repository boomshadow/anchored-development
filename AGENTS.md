# AI instructions

This repository is the authoritative home of the Anchored Development
framework. The official specification is
[SPEC-000](docs/specs/SPEC-000-anchored-development.md).

This project follows its own framework. The specs, ADRs, and skills in this
repo are not examples — they are the real artifacts governing this project.

## Documentation — Anchored Development

This project follows [Anchored Development](docs/specs/SPEC-000-anchored-development.md).

- **Specs**: `docs/specs/` — behavioral expectations by domain
- **ADRs**: `docs/decisions/` — architectural reasoning and rejected alternatives
- **Skills**: `.claude/skills/` — spec and adr
- **Agents**: `.claude/agents/` — drift-detector
- **Drift detection**: `.claude/agents/drift-detector.md` — runs in CI on every branch other than `main`, which every pull request has; invoke locally to verify artifact consistency before pushing
- **CI**: GitHub is the source of truth. `.github/workflows/gitlab-mirror.yml` triggers the GitLab pull mirror (gitlab.com/boomshadow-dev/anchored-development), which runs `.gitlab-ci.yml` on every branch and reports the result back to GitHub as the `ci/gitlab/gitlab.com` check that `main` requires

## Versioning & releases

Anchored Development is a versioned standard ([SemVer](https://semver.org)). Any change to [SPEC-000](docs/specs/SPEC-000-anchored-development.md) is a release and MUST:

1. **Bump** the `version` field in SPEC-000 frontmatter — major for a breaking change (e.g. renumbered principles, a new or removed MUST), minor for additive changes, patch for clarifications and fixes.
2. **Tag** the release with an annotated tag and a one-line summary (`git tag -a X.Y.Z` — no `v` prefix) once merged to `main`.
3. **Publish** a GitHub release for the tag, with release notes written as [SPEC-002](docs/specs/SPEC-002-releases.md) describes.

CI enforces step 1: a change to SPEC-000 fails unless it also bumps the version. Website changes and dependency updates are not releases. See [ADR-007](docs/decisions/ADR-007-releases-over-changelog.md) for why there is no changelog file.

## Website

`site/` contains source files for the static site at anchored-dev.org.
Built with Eleventy v3 (Build Awesome), deployed as a Cloudflare Worker by Workers Builds.
See [SPEC-001](docs/specs/SPEC-001-website.md) for behavioral expectations,
[ADR-002](docs/decisions/ADR-002-website-technology-stack.md) for technology decisions,
[ADR-003](docs/decisions/ADR-003-dark-mode-approach.md) for the dark mode approach,
[ADR-004](docs/decisions/ADR-004-rule-level-anchors.md) for rule-level anchors,
and [ADR-005](docs/decisions/ADR-005-link-color-and-state.md) for link color and state.
Build config: `eleventy.config.js` at repo root. Source: `site/src/`. Output: `site/_site/`.
