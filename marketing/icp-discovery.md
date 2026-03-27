# ICP Discovery

**What it produces:** A ranked list of 3–5 customer profiles with pain points, confidence scores, current workarounds, and a clear recommendation on what to validate before spending money on ads.

**When to use:** Before any ads or GTM work. Every other skill in this collection builds on this output.

**Recommended model:** claude-sonnet-4-6

---

## Prompt

```
I'm building a B2B product. Read my website: [PRODUCT URL]

Based on what you find there, plus the context below, help me define and rank my ICPs
(Ideal Customer Profiles) before we build a GTM strategy.

**What I know about my customers so far:**
[Write 3–10 sentences. Who have you spoken to? Who's already using it, even informally?
What problems are they describing? What job titles are they? Don't overthink it — just write
what you actually know. If you don't know much yet, say so.]

**What I'm guessing (but haven't validated):**
[Who else do you think this could be for? Any adjacent personas you're curious about?]

**My business model:**
[One sentence: how does this make money? e.g. Monthly subscription, per seat, usage-based.]

**Geography I'm targeting:**
[Countries or regions.]

---

Based on this, please:

1. Propose 3–5 ICPs. For each one, give me:
   - Title / role / company size
   - The specific pain this product solves for them
   - What they're doing today instead (their current workaround)
   - The trigger that would make them start looking for a solution
   - The main objection they'd have
   - Your confidence score (High / Medium / Low) — based on how much evidence exists vs. assumption
   - Whether to target them now or defer to Wave 2

2. Rank the ICPs in order of who to go after first, with a one-paragraph rationale for the ranking.

3. Tell me: what's the one ICP assumption I should validate before spending any money on ads?
```

---

## Tips

- Be honest about what you know vs. what you're guessing — Claude will separate validated signals from assumptions
- If you don't know much yet, say so — Claude will tell you what's missing
- Run this **before** Product Brief

---

*Part of the B2B SaaS GTM Launch Handbook by [Byte&Kite](https://bytekite.com)*
