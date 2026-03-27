# Demo Call Script

**What it produces:** A full 30-minute script — what to check before the call, how to open, what questions to ask, how to walk through the product in 3 moments, how to handle pushback, how to close, and what to do right after the call ends.

**When to use:** Before your first demo with a new customer type. Run once per customer profile — the questions and objections are different depending on who you're talking to.

**Recommended model:** claude-sonnet-4-6

---

## Prompt

```
Read my product: [PRODUCT URL]

**Product in one sentence:** [What it does and who it's for]
**Customer this script is for:** [Job title, company size, main pain point]
**Who's running the demo:** [Founder / Sales rep]
**Goal of the call:** [e.g. Start a free trial / Agree to a paid plan]
**Pricing / trial model:** [e.g. 14-day free trial, then €X/month]

Write a 30-minute demo call script for [PRODUCT NAME].

The 3 moments in the product that make people say "oh, that's clever" or "I need this":
1. [Describe briefly — e.g. "When they see how fast the CV filtering works"]
2. [Describe briefly — e.g. "When the automated email goes out in real time"]
3. [Describe briefly — e.g. "When they see the dashboard showing time saved"]

Write the full script including:
- Pre-call checklist (what to prepare and check before joining)
- Opening (0–3 min): how to start without being awkward
- Discovery questions (3–8 min): what to ask to understand their situation
- Product walkthrough — 3 acts (8–22 min): one act per "wow moment" above
- Handling objections (22–27 min): how to respond to hesitation
- Close (27–30 min): how to ask for the next step clearly
- Post-call checklist: what to do in the first 30 minutes after hanging up

Write every line in full — not bullet points. Format it to be easy to read on a second monitor during a live call.
```

---

## Tips

- **The 3 "wow moments" are the most important thing to fill in** — they become the 3 acts of the demo. If you can't name them, figure that out before running this prompt. They should be specific product screens or features, not vague descriptions
- Run once per customer type — a founder-focused demo asks different discovery questions than one aimed at an operations manager
- The script is meant to be read, not memorised — keep it visible on a second screen or tablet during the call
- After your first real demo, note which objections actually came up and update the script

---

*Part of the B2B SaaS GTM Launch Handbook by [Byte&Kite](https://bytekite.com)*
