# GTM Strategy Playbook

**What it produces:** A complete Word document (.docx) with 8 sections: positioning, customer deep dives, the buying funnel, paid ad plan, content strategy, cold outreach strategy, 60-day execution timeline, and key metrics to track.

**When to use:** After the Product Brief is reviewed and confirmed correct.

**Recommended model:** claude-sonnet-4-6

> **Part 6 (Outbound / Cold Outreach) is a first draft.** It's based on assumptions before you have real ad data. After your first 14-day ad sprint, use the Meta → Outbound Loop skill to rewrite it with real results.

---

## Prompt

```
Read my product website: [PRODUCT URL]

**Product in one sentence:** [What it does and who it's for]
**Active ICPs (targeting now):** [Name, job title, company size, main pain — one line each]
**Deferred ICPs (Wave 2):** [Same format, or "none"]
**How a customer goes from ad to paying:** [Step-by-step funnel, e.g. Ad → Landing page → Demo booking → Trial → Paid]
**Pricing:** [Plans and prices, or "TBD"]
**Budget for first sprint:** [Total + duration, e.g. €1,200 over 14 days]
**Ad platform:** [Meta / LinkedIn / Google]
**Geography — Tier A:** [Priority countries]
**Geography — Tier B:** [Secondary countries, or "none"]
**Primary conversion event:** [e.g. Demo booking / Free trial signup]
**Main competitors:** [1–3 alternatives]

---

Now build the full GTM Strategy Playbook as a formatted Word document (.docx).

Read the website again for brand identity: [PRODUCT URL]
Use the brand colours, font style, and tone of voice you find there.

Key settings for the ad campaign:
- Campaign structure: ABO (this means each audience group gets its own budget — not one shared pot)
- Active customer profiles to target: [LIST NAMES]
- Customer profiles to save for later: [LIST NAMES — still include ad concepts for these, marked "Wave 2"]
- Primary goal of the ad: [e.g. Get someone to book a demo call / Sign up for a free trial]
- Two budget options: [RECOMMENDED BUDGET] and [STRETCH BUDGET] — no third option
- Geographic priority: Priority countries [LIST], Secondary countries [LIST]

The document must include all 8 sections:

Part 1 — Strategic Positioning (how we describe ourselves vs. competitors)
Part 2 — Customer Deep Dives (one section per active customer profile)
Part 3 — The Buying Funnel (how someone goes from ad to paying customer)
Part 4 — Paid Ad Plan
  - Campaign structure (ABO — one budget per audience group)
  - Two budget scenarios
  - Countries by priority tier
  - Stop rules: pause an ad if CTR (click rate) drops below 0.5% after €15 spent,
    or if cost per lead is 3× higher than the best-performing ad after €60 spent
  - Ad creative briefs (one per customer profile × pain point, 3 versions each)
Part 5 — Organic & Content Strategy
Part 6 — Cold Outreach Strategy (v1 — will be updated after first ad sprint)
Part 7 — 60-Day Execution Timeline (week-by-week table)
Part 8 — Key Metrics & Reporting Dashboard

Output format: Write all 8 sections as markdown first. Then write a Python script using the `python-docx` library that:
- Installs python-docx if not present (`pip install python-docx`)
- Converts the document into a properly formatted .docx file with headings, tables, and bold text preserved
- Saves as: [PRODUCT_NAME]_GTM_Playbook.docx in the current directory
- Executes the script and confirms the file was created

If python-docx is unavailable or Python is not accessible, save the full content as [PRODUCT_NAME]_GTM_Playbook.md instead and note this at the end.
```

---

## Tips

- Paste the full confirmed Product Brief at the top of this prompt — don't repeat information that's already in it
- ABO gives each audience group its own budget — you control spend per segment, Meta doesn't decide for you
- Stop rules cut losing ads early — the two thresholds in the prompt (CTR and cost-per-lead) are the defaults
- After running ads for 14 days, use the Meta → Outbound Loop skill to update Part 6 with real data

---

*Part of the B2B SaaS GTM Launch Handbook by [Byte&Kite](https://bytekite.com)*
