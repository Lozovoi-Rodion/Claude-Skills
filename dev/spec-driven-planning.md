# Spec-Driven Planning

**What it produces:** One EPIC ticket and 5–10 Feature tickets in ClickUp, generated from a written spec. Features are standalone tasks (not subtasks) that block the EPIC via dependencies. Each ticket includes Description, Acceptance Criteria, and AI Context with real file paths from your codebase.

**When to use:** Before starting any non-trivial feature. Write the spec first, then run this skill to turn it into a structured, implementation-ready ticket breakdown in ClickUp.

**Requires:** ClickUp MCP connected + run from inside your project repository (Claude Code reads the codebase)

**Recommended model:** claude-sonnet-4-6

> **Note:** The installed Claude skill `clickup-feature-creator` (`~/.claude/skills/clickup-feature-creator/`) is the auto-triggering version of this workflow — use it when working in Claude Code with ClickUp MCP connected. This file is a standalone prompt reference for documentation or use outside Claude Code.

---

## The idea behind this skill

Spec-first means: **write what you're building and why before breaking it into tasks.** The spec is the single source of truth — tickets are derived from it, not the other way around.

This skill reads your codebase to write tickets with real file paths, real patterns, and real constraints — so any developer (or AI coding agent) can pick up a ticket cold and know exactly where to start.

---

## Workflow (4 phases)

### Phase 1 — Discovery

Claude runs this in parallel before writing anything:

**Codebase exploration:**
- Reads `CLAUDE.md` for project structure and conventions
- Reads `package.json` for tech stack
- Maps directory structure: schemas, components, services, API routes
- Finds existing patterns similar to what you're building
- Identifies what already exists vs. what needs to be built

**ClickUp workspace discovery (via MCP):**
- Calls `clickup_get_workspace_hierarchy` to find the right space/list
- Calls `clickup_get_custom_fields` on the target list to get:
  - `Task Type` field ID + option IDs for "Epic" and "Feature"
  - `Repo` field ID + option values (if present)

---

### Phase 2 — Planning

**Provide your spec using this format:**

```
## What we're building
[2–4 sentences. What is this feature? What problem does it solve?]

## Why now
[Business or product reason this matters at this moment]

## Scope — IN
[What is explicitly included]

## Scope — OUT
[What is explicitly excluded]

## Success criteria
[How will we know this is done and working?]

## Technical notes (optional)
[Any constraints, integrations, or non-obvious decisions]
```

Claude will propose a ticket breakdown as a numbered list — short names with one-line descriptions. Grouped by technical boundary:
`schema → backend → frontend → integration`

**Confirm or adjust before anything is drafted.**

---

### Phase 3 — Drafting

Claude drafts all tickets in one message for review.

**EPIC format:**
```
Name: [EPIC]: <Concise feature name>

## Description
<2–4 sentences of business context: what are we building, why it matters, expected impact.>

## Breakdown
<One sentence per Feature ticket summarising the work and its order.>
```

**Feature ticket format:**
```
Name: [<repo-tag>] <Action-oriented title>

## Description
<2–3 sentences. What does this ticket deliver? Specific technical scope.>

## Acceptance Criteria
- [ ] <Specific, testable — happy path>
- [ ] <Edge case or error state>
- [ ] <UI state / API contract / data validation>
(5–8 items)

## AI Context
<For an AI coding agent or developer picking this up cold.>
- Files/directories to read first (real paths only)
- Existing pattern to follow: "follow the schema in `path/to/file.ts`"
- Tickets this depends on
- Non-obvious gotchas or constraints
```

**Rules:**
- 5–10 Feature tickets per EPIC
- Each ticket = ~1–3 days of work
- AI Context must use **real file paths** found during Phase 1 — never generic advice
- Acceptance Criteria: backend tickets name specific tables/mutations; frontend tickets name specific UI states

---

### Phase 4 — Creation (via ClickUp MCP)

Once tickets are confirmed:

1. **Create EPIC** — `clickup_create_task` with Task Type → Epic
2. **Create each Feature** — `clickup_create_task` with Task Type → Feature, same list
3. **Wire dependencies** — `clickup_add_task_dependency` so EPIC is blocked until all Features complete
4. **Confirm** — returns EPIC URL + all Feature URLs

---

## How to run it

1. Open Claude Code inside your project repository
2. Make sure ClickUp MCP is connected
3. Paste this prompt:

```
Run spec-driven planning for a new feature.

Phase 1: Explore the codebase (CLAUDE.md, package.json, directory structure) and find the ClickUp list I use for development tasks — get the Task Type and Repo custom field IDs.

Once discovery is done, ask me for the spec.
```

4. Claude will explore the codebase + ClickUp, then ask for your spec
5. Provide the spec using the Phase 2 format
6. Review the ticket breakdown → confirm → Claude creates everything in ClickUp

---

## Tips

- **Write the spec before running the skill** — even rough notes are fine, but having scope-in and scope-out defined saves a full back-and-forth round
- **The AI Context section is the most valuable part** — it's what makes tickets usable by an AI coding agent without hand-holding
- **Repo tag convention** — use a short uppercase tag for your codebase (`[WEB]`, `[API]`, `[IOS]` etc.) — Claude will ask if not obvious from the codebase
- **Scope-OUT is as important as Scope-IN** — explicitly listing what's not included prevents ticket creep
- **Don't skip the review step** — Phase 3 draft exists so you can catch wrong assumptions before they're in ClickUp

---

*Part of the Byte&Kite Skills Collection*
