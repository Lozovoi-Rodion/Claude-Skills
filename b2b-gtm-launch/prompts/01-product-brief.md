# Prompt 1 — Product Brief

**What this produces:** A concise master context document that every subsequent prompt references. Claude reads your website and your input, then produces a structured brief you review and correct before moving on.

**When to use:** After Step 0 is done and ICPs are defined.

**Tip:** After Claude produces the brief, read it carefully. Correct anything wrong. The brief is the source of truth for everything that follows — a mistake here propagates into all six deliverables.

---

```
Read my product website: [PRODUCT URL]

Here is additional context that isn't on the website:

**ICPs (from Step 0):**
[Paste the ICP output from Prompt 0, or summarise: name, pain point, status (Active / On Hold)]

**Conversion model:**
[Describe the funnel from ad click to paid customer, step by step.
e.g. Ad → Landing page → Calendly demo booking → 30-min demo call → Platform invite → 14-day free trial → Paid]

**Budget for first paid sprint:**
[Total budget and duration. e.g. €1,200–1,600 / 14 days]

**Ad platform:**
[e.g. Meta (Instagram + Facebook) / LinkedIn / Google]

**Geography:**
[Target countries, split into priority tiers if relevant.]

**What I want you to do:**
Produce a structured Product Brief I can use as the master context for all GTM deliverables.
Include: product summary, value proposition, ICP profiles, funnel, pricing, competitors, brand voice.
Flag anything that seems inconsistent or missing.
```
