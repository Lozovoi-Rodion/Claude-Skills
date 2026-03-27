# Landing Page Copy Brief

**What it produces:** A complete copy document — headline options, subheadline, trust signals, problem statement, how-it-works section, social proof, objection answers, the booking section, and even the SEO text for Google. One version per customer type.

**When to use:** Before launching ads. Run once per active customer profile — one generic page will underperform a targeted one.

**Recommended model:** claude-sonnet-4-6

---

## Prompt

```
Read my product website for tone and brand: [PRODUCT URL]

**Product in one sentence:** [What it does and who it's for]
**Pricing / trial model:** [e.g. 14-day free trial, then €X/month]
**Main competitors:** [1–2 alternatives people would compare you to]
**Brand voice:** [e.g. Direct and no-fluff / Friendly and approachable / Technical and precise]

Write a complete landing page copy brief for [PRODUCT NAME].

This page has one job: turn an ad click into a demo booking.

The visitor just clicked an ad targeting: [CUSTOMER PROFILE NAME]
The pain point the ad spoke to: [PAIN POINT — e.g. "spending hours filtering CVs manually"]
What we want them to do: [e.g. "Book a 20-minute demo call"]

Produce:
1. Main headline (H1) — 3 options: one focused on the problem, one on the outcome, one on the contrast ("Stop doing X, start doing Y")
2. Subheadline — 2 options (the sentence just below the main headline)
3. Trust bar — 4–5 short credibility signals (use placeholders if no real data yet, e.g. "[X] companies trust us")
4. Problem paragraph — 2–3 sentences written in second person ("You're spending...")
5. How it works — 3 steps, with a short explanation of each
6. Social proof — 1 main testimonial + 2 shorter quotes + 1 result stat
7. Objection section — 3 common reasons people hesitate, with answers to each
8. Booking section — headline, 3 bullet points on what they'll get from the call, button text, reassurance line under the button
9. Bottom CTA — closing line + button text
10. SEO text — page title (max 60 characters) + description for Google (max 155 characters)

Format everything as a brief a designer can use directly — labelled, structured, ready to hand off.
```

---

## Tips

- Run this once per customer profile — the pain point angle should match the exact ad they clicked (same language, same problem)
- If you have no real testimonials yet, Claude will write believable placeholders — just make sure to flag them before the page goes live
- Hand this document directly to a designer — every section is labelled and structured to make implementation straightforward
- The "How it works" section (step 3) often needs the most editing — make sure the 3 steps actually reflect your real product

---

*Part of the B2B SaaS GTM Launch Handbook by [Byte&Kite](https://bytekite.com)*
