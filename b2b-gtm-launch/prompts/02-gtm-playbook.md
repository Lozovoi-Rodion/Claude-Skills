# Prompt 2 — GTM Strategy Playbook

**What this produces:** A complete, formatted Word document (.docx) with all 8 parts: Strategic Positioning, ICP Deep Dives, Funnel & Conversion Model, Paid Acquisition Plan (Meta), Organic & Content Strategy, Outbound Strategy, 60-Day Execution Timeline, North Star Metrics. Includes all ad creative briefs — 5 pain points × 3 variations per active ICP.

**When to use:** After Step 1 is reviewed and confirmed correct.

**Tip:** Paste the confirmed Product Brief from Step 1 at the top. Don't re-specify what's already in it.

**⚠️ Meta → Outbound loop:** Part 6 (Outbound Strategy) produced here is a v1 hypothesis — based on ICP assumptions before any campaign data exists. After the first 14-day Meta sprint, re-run Part 6 using real results from Step 3's ICP Summary and Pain Point Ranking sheets. The ICP with the lowest CPL = outbound priority #1. The winning pain point = cold outreach opening line. Do not invest heavily in outbound sequences until you have that signal.

---

```
[PASTE CONFIRMED PRODUCT BRIEF FROM STEP 1]

---

Now build the full GTM Strategy Playbook as a formatted Word document (.docx).

Read the website again for brand identity: [PRODUCT URL]
Use the brand colours, font style, and tone of voice you find there.

Key constraints:
- Campaign structure: ABO (budget at ad set level — NOT CBO)
- Active ICPs: [LIST ACTIVE ICP NAMES]
- Deferred ICPs: [LIST ON HOLD ICP NAMES — include creative briefs marked "Wave 2"]
- Primary conversion event: [e.g. Demo booking via Calendly / Free trial signup]
- Budget scenarios: [RECOMMENDED BUDGET] and [STRETCH BUDGET] only — no minimal tier
- Geographic tiers: Tier A [COUNTRIES], Tier B [COUNTRIES]

The document must include all 8 parts:

Part 1 — Strategic Positioning
Part 2 — ICP Deep Dives (one section per active ICP)
Part 3 — Funnel & Conversion Model
Part 4 — Paid Acquisition Plan
  - Campaign architecture (ABO — note this explicitly in the doc)
  - Budget scenarios (2 only)
  - Geographic targeting by tier
  - Kill rules (CTR < 0.5% after €15 spend / CPL > 3× best performer after €60 spend)
  - Ad creative briefs (one per ICP × pain point, 3 variations each)
Part 5 — Organic & Content Strategy
Part 6 — Outbound Strategy
Part 7 — 60-Day Execution Timeline (week-by-week table)
Part 8 — North Star Metrics & Reporting Dashboard

Output format: Write all 8 parts as markdown first. Then write a Python script using the
`python-docx` library that converts the content into a properly formatted .docx file with
headings, tables, and bold text preserved. Install python-docx if needed (`pip install python-docx`),
execute the script, and confirm the file was created.
Save as: [PRODUCT_NAME]_GTM_Playbook.docx

If python-docx is unavailable, save as [PRODUCT_NAME]_GTM_Playbook.md and note this.
```
