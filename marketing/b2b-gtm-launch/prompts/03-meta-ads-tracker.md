# Prompt 3 — Meta Ads Creative Tracker

**What this produces:** A 6-sheet Excel workbook. Sheet 1: Creative Tracker with all creatives, analytics columns, and auto-flagging kill rules. Sheets 2–6: ICP Summary, Pain Point Ranking, Kill Rules Log, Weekly Scorecard, Legend.

**When to use:** After the GTM Playbook is done — the creative names and pain points in this tracker should match the playbook exactly.

**Tip:** Copy creative names from the playbook output. Don't invent new ones here or the two documents will diverge.

**⚠️ Meta → Outbound loop:** This tracker is the direct input for your outbound strategy. After 14 days of live campaigns: open the **ICP Summary** sheet — the ICP with the lowest CPL is your outbound target #1. Open the **Pain Point Ranking** sheet — the top-ranked pain point is what your cold outreach should lead with. The hook from that ICP's best-performing creative is your opening line. Take these three data points and re-run Part 6 of Step 2 before writing any outbound sequences.

---

```
[PASTE CONFIRMED PRODUCT BRIEF FROM STEP 1]

---

Build a Meta Ads Creative Tracker as a formatted Excel workbook (.xlsx).

Read the website for brand colours: [PRODUCT URL]
Use those colours for the workbook header rows and ICP colour coding.

Structure:
- Active ICPs: [LIST NAMES] — [NUMBER] ICPs
- Deferred ICPs: [LIST NAMES] — include in tracker, marked "On Hold" (grey rows)
- 5 pain points per ICP
- 3 creative variations per pain point
- Total rows: [ACTIVE ICPs × 5 × 3]

CTA for all creatives: [PRIMARY CTA TEXT — e.g. "Book a Demo Call →"]
Primary conversion event (Meta pixel): [e.g. "Schedule" / "Lead" / "CompleteRegistration"]

Kill rule logic to build into formulas:
- Flag "🚫 CTR" if: Spend > €15 AND CTR < 0.5%
- Flag "⚠️ CPL" if: CPL > 3× the lowest CPL in the sheet

Include sheets: Creative Tracker / ICP Summary / Pain Point Ranking / Kill Rules Log / Weekly Scorecard / Legend

Implementation: Write a Python script using the `openpyxl` library that builds this workbook
programmatically. Install openpyxl if needed (`pip install openpyxl`). Create all 6 sheets with
correct headers, pre-filled ad rows, conditional formatting for the kill rule flags, and header
fill colors from the product website. Execute the script and confirm the file was created.
Save as: [PRODUCT_NAME]_Meta_Ads_Tracker.xlsx
```
