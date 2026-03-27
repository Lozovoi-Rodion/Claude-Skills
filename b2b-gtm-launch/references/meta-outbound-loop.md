# Meta → Outbound Feedback Loop

The outbound strategy is not written once. It is earned through paid data.

When you launch Meta campaigns, you are running a structured experiment: which ICPs respond, which pain points land, which messages stop the scroll. After the first sprint (14 days), you have real signal — not assumptions.

## What to extract from the tracker (Step 3)

| Data point | Where to find it | What to do with it |
|---|---|---|
| ICP with lowest CPL | ICP Summary sheet | This is outbound target #1 — cold-reach them first |
| Top-ranked pain point | Pain Point Ranking sheet | Open every cold email with this problem |
| Best-performing creative hook | Creative Tracker (highest CTR row) | Use as cold email subject line or opening line |
| Paused ICPs / pain points | Kill Rules Log | Don't waste time emailing these — if they didn't click ads, they won't reply to email |

## How to rewrite outbound

Ask Claude:

```
Here are my Meta results after [N] days of live campaigns:

**ICP performance:**
[ICP name] — €[spend] spent, [N] leads, €[CPL] cost per lead
[repeat for each ICP]

**Pain point ranking (by CPL, best first):**
1. [Pain point] — €[CPL], [N] leads
2. [Pain point] — ...
[paused pain points at the bottom, mark them PAUSED]

**Best-performing creative:**
[Paste the headline or opening line of the ad with the highest CTR]

**Paused ICPs:**
[List any ICPs paused under kill rules]

---

Rewrite Part 6 (Outbound Strategy) of the GTM Playbook using this real data.
Specifically:
1. Which ICP to cold-reach first and why (use the CPL data)
2. Which pain point to lead with in all outreach
3. Rewrite the cold email opening line adapted from the winning ad hook
4. Which ICPs and pain points to stop targeting entirely
5. Any changes to the outreach sequence structure based on what converted
```

## When to run this

- After every 14-day Meta sprint
- Before writing any outbound sequences (don't invest in sequences before you have data)
- If an ICP that performed well in ads isn't responding to outreach — the pain point may be right but the channel is wrong; bring that signal back too
