---
name: generate-knowledge-base
description: Explore the current codebase and generate comprehensive documentation split into topic files under .claude/docs/. Covers architecture, data flows, APIs, database schemas, external dependencies, key files, gotchas, and common operations.
argument-hint: [service-or-feature-name]
user-invocable: true
disable-model-invocation: true
---

# Generate Knowledge Base

Thoroughly explore this codebase and generate comprehensive documentation.
Focus area (if specified): **$ARGUMENTS**

## Output Structure

Generate the following files under `.claude/docs/`:

### 1. `.claude/docs/index.md` — Always-loaded summary

A concise overview (aim for under 80 lines) containing:
- **Executive Summary**: 2-3 sentence description of what this codebase does
- **Tech Stack**: languages, frameworks, key libraries
- **High-Level Architecture**: brief ASCII diagram of major components
- **Directory Map**: what lives where (1-liner per top-level dir)
- **Quick Reference**: most important commands (build, test, run)

This file should be self-contained and useful on its own. Do NOT use `@` imports
in this file — it must stay lightweight since it's always loaded.

### 2. `.claude/docs/architecture.md` — Detailed architecture

- Component breakdown with responsibilities
- ASCII diagrams showing how components relate
- Design patterns in use
- How the codebase is layered (e.g., controllers → services → repositories)

### 3. `.claude/docs/data-flows.md` — Data movement

- Request/response lifecycle
- ASCII diagrams for key data flows
- Event/message flows if applicable
- How data transforms as it moves through layers

### 4. `.claude/docs/api-routes.md` — API surface

- All endpoints: method, path, auth requirements, request/response shapes
- Middleware chain
- Error handling patterns
- Rate limiting, pagination, or other API conventions

Skip this file if the codebase has no HTTP/API layer.

### 5. `.claude/docs/database.md` — Data storage

- Schema overview (tables/collections, key columns, relationships)
- ASCII ER diagram for core entities
- Migration strategy
- Seeding/fixtures if present

Skip this file if the codebase has no database layer.

### 6. `.claude/docs/dependencies.md` — External services and integrations

- What external services are called (APIs, queues, caches, etc.)
- How connections are configured
- Auth mechanisms for each
- Retry/fallback behavior

### 7. `.claude/docs/key-files.md` — Code map

- Entry points
- Where the core business logic lives
- Configuration files and what they control
- Files that are frequently changed vs. rarely touched

### 8. `.claude/docs/gotchas.md` — Gotchas and tribal knowledge

- Non-obvious behavior
- Known footguns or sharp edges
- Things that look wrong but are intentional
- Undocumented assumptions
- Common mistakes when modifying this code

### 9. `.claude/docs/operations.md` — Day-to-day operations

- How to run locally
- How to run tests (unit, integration, e2e)
- How to deploy
- How to debug common issues
- Environment variables and configuration
- Useful scripts

## After generating docs, do these setup steps:

### Update CLAUDE.md

Check if a `CLAUDE.md` file exists in the project root. If not, create one.
Then check whether it already contains an import for `.claude/docs/index.md`.

- If the import **already exists**, do nothing.
- If it does **not** exist, add this block to the TOP of CLAUDE.md:

```
# Project Knowledge Base
@.claude/docs/index.md
```

### Create context rules for auto-loading topic docs

Examine the codebase directory structure and create `.claude/rules/` files that
auto-load relevant topic docs based on what directories the user is working in.

For example, if API routes live in `src/routes/` and `src/controllers/`, create:

`.claude/rules/api-context.md`:
```yaml
---
paths:
  - "src/routes/**"
  - "src/controllers/**"
---
```
```
@.claude/docs/api-routes.md
```

Similarly for database-related paths → database.md, etc.

Use your judgment on path patterns based on the actual directory structure.
Only create rules for topic files that were generated (skip any you omitted).
Consolidate rules where it makes sense — don't create a rule file for every
single topic doc if the codebase is small. For small codebases, it's fine to
just load everything from CLAUDE.md instead of using path-specific rules.

## Updating existing docs

If documentation files already exist under `.claude/docs/`, update them in place
rather than regenerating from scratch. Preserve accurate content and focus edits
on sections that have drifted from the current state of the codebase. If no
existing docs are found, generate them fresh.

## Important guidelines

- **Read actual source files.** Do not guess or hallucinate. Every claim should
  be traceable to something you read.
- **Be specific.** Use real file paths, real function names, real endpoint paths.
- **Skip sections that don't apply.** Not every codebase has a database or API.
  Omit irrelevant files entirely rather than writing "N/A".
- **ASCII diagrams** should be simple and readable, not overly detailed.
- **Keep the index file concise.** It loads every session — respect context limits.
