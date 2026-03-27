# Meta Ads Creative Tracker

**What it produces:** A 6-tab Excel file (.xlsx) — one tab for tracking all ads with automatic stop-rule flags, plus tabs for performance by customer profile, by pain point, a log of paused ads, a weekly scorecard, and a legend explaining everything.

**When to use:** After the GTM Strategy Playbook is done. The ad names in this tracker must match the playbook exactly — copy them, don't retype.

**Recommended model:** claude-sonnet-4-6

> **This tracker feeds your cold outreach strategy.** After 14 days of ads, open the Customer Profile Summary tab — the profile with the lowest cost per lead is who you should be cold-emailing too.

---

## Prompt

```
Read website for brand colours: [PRODUCT URL]

**Product name:** [PRODUCT NAME]
**Active ICPs:** [Names only, e.g. "Head of Talent, Operations Manager"]
**Deferred ICPs:** [Names only, or "none"]
**Primary conversion event (Meta pixel):** [e.g. Schedule / Lead / CompleteRegistration]
**CTA text on all ads:** [e.g. "Book a Demo Call →"]

Build a Meta Ads Creative Tracker as a formatted Excel workbook (.xlsx).

Use the website brand colours for the header rows and customer profile colour coding.

Structure:
- Active customer profiles (targeting now): [LIST NAMES] — [NUMBER] total
- Profiles saved for later: [LIST NAMES] — include in tracker, shown in grey marked "On Hold"
- 5 pain point angles per customer profile
- 3 ad variations per pain point
- Total ad rows: [ACTIVE PROFILES × 5 × 3]

Call-to-action button text on all ads: [e.g. "Book a Demo Call →"]
What counts as a conversion in Meta: [e.g. "Schedule" / "Lead" / "CompleteRegistration"]

Automatic warning flags to build into the spreadsheet:
- Show "🚫 CTR" warning if: money spent > €15 AND click rate < 0.5%
  (CTR = click-through rate — the % of people who clicked the ad after seeing it)
- Show "⚠️ CPL" warning if: cost per lead is more than 3× the best-performing ad
  (CPL = cost per lead — how much you paid for each person who completed the conversion action)

Include these 6 tabs:
1. Creative Tracker (main tracking sheet)
2. Customer Profile Summary (performance by profile)
3. Pain Point Ranking (which pain points get the best response)
4. Stop Rules Log (record of paused ads and why)
5. Weekly Scorecard
6. Legend (explains all columns and flags)

Implementation: Write a Python script using the `openpyxl` library that builds this workbook programmatically:
- Install openpyxl if needed (`pip install openpyxl`)
- Create all 6 tabs with correct headers and pre-filled ad rows from the structure above
- Add conditional formatting rules for the 🚫 CTR and ⚠️ CPL warning columns using openpyxl's formula cells (IF statements checking the relevant columns)
- Apply header row fill colors using the brand colors found on the product website
- Save as: [PRODUCT_NAME]_Meta_Ads_Tracker.xlsx in the current directory
- Execute the script and confirm the file was created
```

---

## Tips

- Copy ad names exactly from the GTM Playbook — don't retype or rename or the two documents will be out of sync
- **After 14 days of live ads**, open the tracker and read it like this:
  - Customer Profile Summary tab → lowest cost per lead = who to cold-email first
  - Pain Point Ranking tab → top-ranked pain point = opening line for cold outreach
  - Best-performing ad headline = your cold email subject line
- Then run the Meta → Outbound Loop skill to rewrite your outreach strategy using this real data

---

*Part of the B2B SaaS GTM Launch Handbook by [Byte&Kite](https://bytekite.com)*
