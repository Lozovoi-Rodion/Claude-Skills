# Meta → Outbound Feedback Loop

**What it produces:** A rewritten cold outreach strategy — the right customer to target, the right pain point to open with, and a first-line for cold emails taken directly from your best-performing ad.

**When to use:** After your first 14 days of live Meta (Instagram/Facebook) ads. Run it after every sprint to keep improving.

**Recommended model:** claude-sonnet-4-6

---

## The Idea

Your cold outreach strategy is not written once — it's **earned through real ad data.**

When you run Meta ads, you're running a live experiment: which customer types respond, which pain points get clicks, which messages make people stop scrolling. After 14 days, you have real signal — not assumptions. That signal should directly update who you email and what you say.

| What the data tells you | Where to find it | What to do with it |
|---|---|---|
| Which customer type had the lowest cost per lead | Customer Profile Summary tab in the tracker | Email that type first |
| Which pain point got the most clicks and leads | Pain Point Ranking tab | Open every cold email with that problem |
| Which ad headline performed best | Creative Tracker (highest click rate row) | Use that as your email subject line or opening line |
| Which customer types and pain points were paused | Stop Rules Log | Don't waste time emailing those |

---

## Prompt

```
Read my product: [PRODUCT URL]

**Product in one sentence:** [What it does and who it's for]
**ICPs I was targeting:** [List names and their main pain points]
**Conversion goal:** [e.g. Demo booking / Free trial signup]

---

Here are my Meta ad results after [NUMBER] days of live campaigns.

**Performance by customer profile:**
[Paste or summarise from the Customer Profile Summary tab:
profile name, total spent, number of leads, cost per lead — for each profile]

**Pain point ranking:**
[Paste or summarise from the Pain Point Ranking tab:
pain point, best click rate, best cost per lead, current status — listed in order]

**Best-performing ad:**
[Paste the headline or opening line of the ad with the best click rate]

**What was paused and why:**
[List any customer profiles or pain points that were stopped, and the reason]

---

Based on this data, please rewrite the Cold Outreach Strategy (Part 6 of the GTM Playbook).

Specifically:
1. Which customer type should be cold outreach priority #1, and why (based on cost per lead)
2. Which pain point to lead with in cold emails
3. A rewritten email opening line adapted from the winning ad headline
4. Which customer types and pain points to stop targeting in outreach
5. Any changes to the outreach sequence structure based on what the data showed
```

---

## Tips

- Run this after **every** 14-day ad sprint — each round should make your outreach sharper and more targeted
- The winning ad headline is your cold email opening — someone who clicked it in their feed will recognise the language in their inbox too
- Be ruthless about who to stop targeting: if a customer type burned ad spend without converting, they won't convert via cold email either
- This prompt connects what you learn in the Meta Ads Tracker (Skill 3) with the GTM Playbook's cold outreach section (Part 6)

---

*Part of the B2B SaaS GTM Launch Handbook by [Byte&Kite](https://bytekite.com)*
