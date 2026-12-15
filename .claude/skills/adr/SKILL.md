---
name: adr
description: 'Tooling for Architecture Decision Records: validate frontmatter/body and generate docs/decisions/INDEX.md with anchor-watch index, and guide ADR lifecycle (create, update, delete). Use after any ADR creation, edit, rename, or deletion. Writing rules and philosophy live in docs/specs/SPEC-000-anchored-development.md ("Writing ADRs" section).'
---

# ADR Skill

## Writing Rules

Read the **Writing ADRs** section of `docs/specs/SPEC-000-anchored-development.md` for all ADR formatting, frontmatter, body structure, and lifecycle rules. Do not duplicate them here.

### Project Writing Conventions

ADR Decision sections document specific technical choices — naming the tool, the pattern, the tradeoff. That specificity is the point.

Consequences sections should describe what changes for the team, not restate implementation details. Avoid claims about the current state of other files (e.g., "`.gitlab-ci.yml` is unchanged") — those go stale. Instead, describe the structural outcome (e.g., "No deployment stage was added to CI").

## Lifecycle Operations

### Create

1. Scan `docs/decisions/` for existing `ADR-*.md` files.
2. Find the highest `NNN` number. Use `NNN + 1` for the new ADR, zero-padded to three digits.
3. Name the file `ADR-NNN-short-descriptive-slug.md` (lowercase, hyphens).
4. Include required frontmatter: `title`, `description`, `status`, `tags`.
5. Include required body sections: **Context**, **Decision**, **Consequences**.
6. Set `status: accepted` unless the ADR is a handoff for a future session (use `draft`). Draft is a local/branch-only state — the validator and CI will block merging until all drafts are resolved to `accepted`.
7. Run the validator.

### Update

Edit the ADR in place. Never create a "superseded" replacement — this project follows the living-document approach. Git preserves history.

After editing, run the validator.

### Delete

Delete the file. Do not archive or mark superseded. Gaps in numbering are intentional and expected — numbers are never reused.

After deleting, run the validator.

## Validator

### When to Run

After any ADR creation, edit, rename, or deletion.

### How to Run

```bash
anchor-watch-local index
```

`anchor-watch-local` is the local plug from [anchor-watch](https://github.com/boomshadow/anchor-watch) (`bin/anchor-watch-local`): it runs `anchor-watch index` in the anchor-watch image, so nothing is installed in this repository. CI runs `anchor-watch index --check` through anchor-watch's `index-check` component, and fails when either index is stale.

### What It Does

1. **Validates** every spec and ADR — the `SPEC-*.md` files in `docs/specs/` and the `ADR-*.md` files in `docs/decisions/`: filename format, unique numbers, frontmatter presence and shape, required fields (`title`, `description`, `status`, `tags`), status values, that tags are a list of lowercase strings, and required body sections (`Context`, `Decision`, `Consequences`). Each problem is reported against its file and line, and checking continues across the remaining files.
2. **Generates** both `docs/specs/INDEX.md` and `docs/decisions/INDEX.md` — but only if validation passes with zero errors.

### On Failure

If the command exits non-zero, fix the reported errors before proceeding.

**Draft status errors are never pre-existing conditions to ignore.** If the validator reports that a status is draft (`status is draft, which signals incomplete work`), the current session must resolve it. Verify the ADR reflects current codebase reality, set `status: accepted`, and re-run the validator.
