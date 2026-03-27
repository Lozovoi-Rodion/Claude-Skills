# Claude Skills by Byte&Kite

A collection of Claude prompts used in-house at Byte&Kite — organized by team function.
Built after our team passed Claude certifications and ran a retrospective on what actually worked.

---

## Installation

### Claude Code users

If you use [Claude Code](https://claude.ai/code), install all skills from this repo in one command:

```bash
claude skills install https://github.com/YOUR_USERNAME/YOUR_REPO_NAME
```

This makes the skills available as slash commands directly inside Claude Code (e.g. `/icp-discovery`, `/demo-call-script`).

### Everyone else (any Claude)

Most skills in this repo are plain prompt templates — no installation needed.

1. Open the `.md` file for the skill you want
2. Copy the prompt
3. Fill in the `[PLACEHOLDERS]` with your specifics
4. Paste into Claude and run

**Recommended model for all skills:** `claude-sonnet-4-6`

---

## Skills by Category

### marketing/ — Go-To-Market & Growth

These 5 skills work as a system — run them in order for best results.

| Skill | What it does | When to use |
|-------|-------------|-------------|
| [ICP Discovery](./marketing/icp-discovery.md) | Figures out who your best customers are — ranks 3–5 customer profiles with pain points, confidence scores, and what to validate before spending on ads | **Start here.** Before any ads or strategy. |
| [Product Brief](./marketing/product-brief.md) | Builds a master briefing document Claude uses in every subsequent skill — product summary, customer profiles, buying journey, brand voice | After ICP Discovery. Review carefully before moving on. |
| [GTM Strategy Playbook](./marketing/gtm-strategy-playbook.md) | Full go-to-market strategy as a Word doc — positioning, paid ads, content, cold outreach, 60-day action plan, metrics | After Product Brief is confirmed. |
| [Meta Ads Creative Tracker](./marketing/meta-ads-creative-tracker.md) | Excel tracker with all your ads pre-loaded, automatic warning flags when an ad underperforms, and a dashboard for weekly review | After the strategy is done. Before launching ads. |
| [Landing Page Copy Brief](./marketing/landing-page-copy-brief.md) | Every word your landing page needs — headlines, social proof, objection answers, booking section, SEO text. One version per customer type. | Before ad launch. Run once per customer profile. |

### sales/ — Demo & Follow-Up

| Skill | What it does | When to use |
|-------|-------------|-------------|
| [Demo Call Script](./sales/demo-call-script.md) | A word-for-word 30-minute demo script — pre-call checklist, discovery questions, 3-act product walkthrough, objection handling, close | Before your first demo. Run once per customer type. |
| [Post-Demo Email Sequence](./sales/post-demo-email-sequence.md) | 5 follow-up emails for after the demo — one set per outcome (interested / lukewarm / no-show), with subject lines, full copy, and send timing | Before your first demo. Prepare all 3 outcome sequences in advance. |

### dev/ — Development & Planning

| Skill | What it does | When to use |
|-------|-------------|-------------|
| [Spec-Driven Planning](./dev/spec-driven-planning.md) | Reads your codebase, then turns a written feature spec into a full EPIC + Feature ticket breakdown in ClickUp — with real file paths so any developer can pick up a ticket cold | Before starting any non-trivial feature. Requires ClickUp MCP + run inside your repo. |
| [Repo Feature Advisor](./dev/repo-feature-advisor.md) | Analyzes your codebase, maps what's built, finds blind spots across user journeys / observability / retention / monetization, and gives a prioritized list of what to build next | Quarterly planning or before a sprint cycle. Optionally pushes top suggestions to ClickUp. |

### clickup/ — ClickUp Agents & Workflows

| Skill | What it does | When to use |
|-------|-------------|-------------|
| [Commercial Proposal Generator](./clickup/commercial-proposal-generator.md) | Turns your discovery call notes into a full, personalized ClickUp implementation proposal — 19 structured slides ready to review and send | Right after a sales call. Paste your notes, get a proposal back. |
| [Bottleneck Analyzer](./clickup/bottleneck-analyzer.md) | Connects to your ClickUp workspace and generates a team health report — who's overloaded, what's stuck, department breakdown, 2-week comparison, and recommendations | Weekly or before planning sessions. Requires ClickUp MCP connected. |
| [ClickUp Feature Creator](./clickup/clickup-feature-creator/SKILL.md) | Turns a feature idea into one EPIC ticket and 4–7 Feature tickets in ClickUp — with descriptions, acceptance criteria, and dependencies set up correctly. Runs a 4-phase workflow: discovery → planning → drafting → creation | Before starting any non-trivial feature. Requires ClickUp MCP connected. |

### design/ — Brand & Creatives

> **Note:** These two skills are specific to the Byte&Kite brand — colors, fonts, logo, and visual guidelines are all hardcoded for internal use. They're included here as a reference so you can see how to structure brand and design system skills for your own company. To adapt them, replace the brand variables (colors, fonts, logo, tone) with your own.

These two skills work as a pair — brand-creatives for brand rules, design-system for layout structure.

| Skill | What it does | When to use |
|-------|-------------|-------------|
| [BYTE&KITE Brand Creatives](./design/bytekite-brand-creatives/skill.md) | Generates on-brand HTML/SVG visuals for BYTE&KITE — social posts, banners, carousels, cards — following the 2026 brand guidelines (colors, fonts, logo, patterns) | Any time you need a visual for BYTE&KITE. Default: dark theme, 1080×1080, Ukrainian. |
| [BYTE&KITE Design System](./design/bytekite-design-system/skill.md) | Layout pattern reference — 11 layout types, composition rules, grid systems, multi-slide background diversity rules, format adaptation (square/story/landscape) | Before choosing a layout or building a carousel. Read alongside brand-creatives. |

### others/ — Cross-Functional

| Skill | What it does | When to use |
|-------|-------------|-------------|
| [Meta → Outbound Loop](./others/gtm-meta-outbound-loop.md) | Takes your real ad performance data and rewrites your cold outreach strategy around it — right customer, right pain point, right opening line | After every 14-day ad sprint. Turns paid results into smarter outreach. |

### b2b-gtm-launch/ — GTM Launch Orchestrator (Claude Code skill)

> **Claude Code users only.** This is an installable skill that orchestrates all 7 GTM steps in sequence — it reads each prompt file automatically and guides you through the system without copy-pasting prompts manually.

| Skill | What it does | When to use |
|-------|-------------|-------------|
| [B2B GTM Launch](./b2b-gtm-launch/SKILL.md) | Full 7-step GTM launch system as a single Claude Code skill — tells you which prompt to run, fills in your context, reminds you to review before moving on, and handles the Meta → Outbound re-entry loop | When you want to run the full GTM system hands-free. Start here if you're on Claude Code. |

The skill includes:
- `prompts/` — the 7 sequential prompt files (one per step)
- `references/meta-outbound-loop.md` — instructions for rewriting outbound after the first ad sprint

---

## The GTM System — Run in Order

The 7 marketing and sales skills form a complete launch system. Run them in this sequence:

```
Step 0 — ICP Discovery          → who are your best customers?
Step 1 — Product Brief          → one master doc Claude uses for everything below
Step 2 — GTM Strategy Playbook  → full strategy document
Step 3 — Meta Ads Tracker       → track ads, flag what's not working
Step 4 — Landing Page Copy      → one page per customer type
Step 5 — Demo Call Script       → ready before your first call
Step 6 — Post-Demo Emails       → 3 sequences ready before your first demo

After 14 days of ads → Meta → Outbound Loop (update your cold outreach with real data)
```

**Two rules that matter:**

**1. Review before moving on.** After each skill, read the output before running the next. A mistake in the Product Brief (Step 1) repeats itself in every skill after it.

**2. Let your ad results improve your outreach.** The cold outreach strategy you write pre-launch is a guess. After 14 days of real ad data, run the Meta → Outbound Loop skill. That one update is worth more than any assumption you made before launch.

---

Made with Claude by [ro.dionysus](https://www.threads.net/@ro.dionysus) / [Byte&Kite](https://bytekite.com)
