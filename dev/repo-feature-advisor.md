# Repo Feature Advisor

**What it produces:** A structured product analysis — what the codebase currently does, which user journeys are covered, where the blind spots are, and a prioritized list of feature suggestions with reasoning. Optionally pushes top suggestions to ClickUp as EPIC/Feature tickets.

**When to use:** Quarterly product reviews, before planning a new sprint cycle, when you feel something is missing but can't articulate what, or when onboarding a new dev/PM to the product.

**Requires:** Run from inside your project repository (Claude Code reads the codebase). ClickUp MCP optional — only needed if you want suggestions pushed as tickets.

**Recommended model:** claude-sonnet-4-6

---

## Prompt

```
You are a product analyst and senior engineer. Analyze this repository to understand what the product does, map its current feature coverage, and identify blind spots and high-value missing features.

**Step 1 — Codebase exploration**

Read the following in order:
1. `CLAUDE.md` — project context, conventions, known gaps
2. `README.md` — product description and positioning
3. `package.json` (or equivalent) — tech stack, dependencies, integrations
4. Route/page structure — map all user-facing surfaces
5. Schema/models — understand the data model and what entities exist
6. API endpoints or server actions — what operations are supported
7. Any `/docs` or `/specs` directory if present

Build a mental model of:
- What this product does (one paragraph)
- Who it's for (inferred ICP)
- What stage it's at (MVP / early traction / growth)
- What integrations exist

**Step 2 — Feature coverage map**

List every distinct feature or user journey currently implemented. Group by area:

| Area | Feature | Coverage |
|---|---|---|
| Auth | Sign up / login / password reset | ✅ Full / ⚠️ Partial / ❌ Missing |
| [Area] | [Feature] | [Status] |

Be honest about partial coverage — a feature that exists but has no error handling, no empty states, or no mobile layout is ⚠️ Partial.

**Step 3 — Blind spot analysis**

For each of these dimensions, flag what's missing or underdeveloped:

**User journey gaps**
- Flows that start but don't complete (e.g. onboarding that drops off)
- Happy path exists but edge cases don't (empty states, errors, loading)
- Features that exist in isolation but aren't connected to each other

**Observability gaps**
- What events aren't tracked that should be?
- Is there meaningful error logging?
- Can the team answer: "where are users dropping off?"

**Retention & engagement gaps**
- What brings users back? Is that mechanism built?
- Notifications, digests, re-engagement flows?

**Monetization gaps** (if applicable)
- Is the upgrade path clear?
- Are there features built but not gated/monetized?
- Trial-to-paid friction points?

**Trust & reliability gaps**
- What happens when a third-party integration fails?
- Are there user-facing error messages or silent failures?
- Is data exportable? (users care about lock-in)

**Growth gaps**
- Referral, sharing, or virality mechanics?
- SEO surface if relevant?
- API or embed for ecosystem play?

**Step 4 — Feature suggestions**

Propose 8–12 feature suggestions. For each:

**[Feature Name]**
- **What:** One sentence description
- **Why now:** The specific gap it closes or signal that suggests it's needed
- **Impact:** High / Medium / Low — with reasoning
- **Effort:** High / Medium / Low — rough engineering estimate
- **Priority score:** Impact × (1/Effort) — use H=3, M=2, L=1
- **Type:** Fix (closes a gap) / Extend (expands existing) / New (new surface)

Sort by Priority score descending.

**Step 5 — Top 3 recommendations**

Pick the 3 highest-priority suggestions and write a one-paragraph case for each:
- What's broken or missing today
- What building this unlocks
- What you'd measure to know it worked

---

**Output format:**

Structure the full output as:

1. Product snapshot (what it is, who for, what stage)
2. Feature coverage map (table)
3. Blind spots by dimension
4. Feature suggestions (sorted by priority)
5. Top 3 deep-dives
6. Optional: "Push to ClickUp?" — if ClickUp MCP is connected, ask if you should create tickets for the top 3
```

---

## Optional: Push to ClickUp

If ClickUp MCP is connected, after the analysis add:

```
If I confirmed any suggestions to push to ClickUp:
- Create one EPIC per suggestion using the [EPIC]: naming convention
- Add 3–5 Feature tickets under each EPIC
- Use real file paths from the codebase in the AI Context section
- Wire dependencies so EPIC is blocked until Features complete
```

---

## How to run it

**Basic analysis (no ClickUp):**
```
Analyze this repository using the Repo Feature Advisor skill.
Read the codebase, map current feature coverage, identify blind spots,
and give me a prioritized list of what to build next.
```

**Full run with ticket creation:**
```
Analyze this repository using the Repo Feature Advisor skill.
After the analysis, I'll tell you which suggestions to push to ClickUp as tickets.
ClickUp MCP is connected.
```

**Focused run (specific area):**
```
Analyze this repository using the Repo Feature Advisor skill.
Focus the blind spot analysis on: [retention / monetization / observability / growth]
```

---

## Tips

- Run this **before** your quarterly planning — use the Top 3 as your first agenda item
- The **Observability gaps** section is almost always the most surprising — most early products are flying blind
- If a suggestion scores High Impact / Low Effort — that's your next sprint, full stop
- Use **Focused run** when you already know the area but want Claude to pressure-test your assumptions
- Pair with `spec-driven-planning.md` — use this skill to decide *what* to build, then use spec-driven planning to break it into tickets

---

*Part of the Byte&Kite Skills Collection*
