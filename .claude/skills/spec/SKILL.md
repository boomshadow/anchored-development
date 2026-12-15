---
name: spec
description: 'Tooling for Specifications: validate frontmatter and generate docs/specs/INDEX.md with anchor-watch index, and guide spec lifecycle (create, update, delete). Use after any spec creation, edit, rename, or deletion. Writing rules and philosophy live in docs/specs/SPEC-000-anchored-development.md ("Writing Specs" section).'
---

# Spec Skill

## Writing Rules

Read the **Writing Specs** section of `docs/specs/SPEC-000-anchored-development.md` for all spec formatting, frontmatter, granularity, and lifecycle rules. Do not duplicate them here.

### Project Writing Conventions

Specs in this project describe **observable behavior**, not implementation details. Write what a consumer, visitor, or adopter would perceive — not how the code achieves it.

**The test:** if a developer could reasonably change this detail during normal development without needing a spec amendment, it's too specific for the spec. Specs should be stable across routine implementation adjustments.

**Too prescriptive** — describes CSS properties, not the experience:
> Tables use aubergine borders with alternating row backgrounds (warm cream and pale mauve). Header rows use lavender background.

**Observable** — describes what a visitor sees, with room for design intent:
> Tables have alternating row backgrounds and subtle borders drawn from the warm palette. Header rows stand apart.

Structural decisions (page names, page count, build tool) belong in specs. Palette color names (sage green, dusty rose, lavender) are design vocabulary and welcome in specs — they communicate intent. Hex codes, CSS property values, and other implementation specifics belong in the code or in self-documenting artifacts like the colophon.

## Lifecycle Operations

### Create

1. Scan `docs/specs/` for existing `SPEC-*.md` files.
2. Find the highest `NNN` number. Use `NNN + 1` for the new spec, zero-padded to three digits. SPEC-000 is reserved for the framework specification.
3. Name the file `SPEC-NNN-short-descriptive-slug.md` (lowercase, hyphens).
4. Include required frontmatter: `title`, `description`, `status`, `tags`.
5. No required body sections. Structure the body to serve the domain — lifecycle phases, scenarios, subsystems, or whatever makes the behavior clearest. Include a Related Artifacts section when relevant cross-references exist.
6. Set `status: accepted` unless the spec is a handoff for a future session (use `draft`). Draft is a local/branch-only state — the validator and CI will block merging until all drafts are resolved to `accepted`.
7. Run the validator.

### Update

Edit the spec in place. Never create a "superseded" replacement — this project follows the living-document approach. Git preserves history.

After editing, run the validator.

### Delete

Delete the file. Do not archive or mark superseded. Gaps in numbering are intentional and expected — numbers are never reused.

After deleting, run the validator.

## Validator

### When to Run

After any spec creation, edit, rename, or deletion.

### How to Run

```bash
anchor-watch-local index
```

`anchor-watch-local` is the local plug from [anchor-watch](https://github.com/boomshadow/anchor-watch) (`bin/anchor-watch-local`): it runs `anchor-watch index` in the anchor-watch image, so nothing is installed in this repository. CI runs `anchor-watch index --check` through anchor-watch's `index-check` component, and fails when either index is stale.

### What It Does

1. **Validates** every spec and ADR — the `SPEC-*.md` files in `docs/specs/` and the `ADR-*.md` files in `docs/decisions/`: filename format, unique numbers, frontmatter presence and shape, required fields (`title`, `description`, `status`, `tags`), status values, that tags are a list of lowercase strings, and required ADR body sections (`Context`, `Decision`, `Consequences`). Each problem is reported against its file and line, and checking continues across the remaining files.
2. **Generates** both `docs/specs/INDEX.md` and `docs/decisions/INDEX.md` — but only if validation passes with zero errors.

### On Failure

If the command exits non-zero, fix the reported errors before proceeding.

**Draft status errors are never pre-existing conditions to ignore.** If the validator reports that a status is draft (`status is draft, which signals incomplete work`), the current session must resolve it. Verify the spec reflects current codebase reality, set `status: accepted`, and re-run the validator.
