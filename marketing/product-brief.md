# Product Brief

**What it produces:** A structured one-page summary of your product — who it's for, how it makes money, how customers find and buy it, what competitors exist, and what your brand sounds like.

**When to use:** Any time you need a master context document — whether you've done ICP Discovery first or you're starting with existing customer knowledge.

**Recommended model:** claude-sonnet-4-6

> **Read the output carefully before moving on.** A mistake here repeats itself in every skill you run after this. Treat it as the single source of truth.

---

## Prompt

```
Read my product website: [PRODUCT URL]

Here is additional context that isn't on the website:

**My target customers:**
[Who are you going after? Name each customer type, their main pain point, and status:
Active = targeting now / On Hold = later. Even rough notes work — e.g. "Ops managers at 20–100 person logistics companies, pain: manual reporting"]

**How a customer goes from ad to paying:**
[Describe the full journey step by step.
e.g. Ad → Landing page → Books a demo call → 30-min call → Free trial → Pays monthly]

**Budget for my first ad campaign:**
[Total amount and how long you'll run it. e.g. €1,200 over 14 days]

**Where I'm advertising:**
[e.g. Meta (Instagram + Facebook) / LinkedIn / Google]

**Countries I'm targeting:**
[List them, grouped by priority if relevant. e.g. Priority: UK, Germany. Secondary: Netherlands]

---

**What I want you to do:**
Produce a structured Product Brief I can use as the master context for all my marketing and sales materials.
Include: product summary, value proposition, customer profiles, the buying journey, pricing, competitors, brand voice.
Flag anything that seems inconsistent or missing.
```

---

## Tips

- After Claude produces the brief, **read it carefully and correct anything wrong** — especially pricing, the buying journey, and how you describe the product's value
- You'll paste this brief at the top of every subsequent skill prompt — that's how Claude keeps context across all 6 deliverables
- Don't move to the GTM Strategy Playbook until this brief is confirmed and correct

---

*Part of the B2B SaaS GTM Launch Handbook by [Byte&Kite](https://bytekite.com)*
