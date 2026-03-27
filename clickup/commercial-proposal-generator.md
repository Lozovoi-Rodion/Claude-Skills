# Commercial Proposal Generator

**What it produces:** A full structured proposal covering the client's specific situation, pain points, a roadmap, service packages, case studies, pricing section, and a call-to-action. Written in the language of your call notes (Ukrainian or English).

**When to use:** Right after a discovery or sales call. The more detail in your notes, the sharper the output.

**Recommended model:** claude-sonnet-4-6

---

## Quick start

1. Run your discovery call and take notes (or record + transcribe)
2. Copy the prompt below into Claude
3. Paste your call notes where it says `[PASTE CALL NOTES OR TRANSCRIPT HERE]`
4. Review Slide 2 (pain points) and Slide 4 (roadmap) most carefully — those are the most client-specific
5. Replace all `[TO CONFIRM WITH CLIENT]` flags before sending

---

## Prompt

```
You are a ClickUp implementation specialist. Based on the conversation notes below,
generate a complete commercial proposal for ClickUp implementation.

The proposal must follow this exact structure:

**Slide 1 — Offer + Personalization**
- Open with the client's name and company
- State what ClickUp will be implemented for (task tracking, operations, HR, CRM, etc.)
- Make it specific to their situation, not generic

**Slide 1.2 — About the Client's Company**
- Who they are (team size, structure, departments)
- What they do (business model, how they work with clients)
- What tools they currently use
- Their main goal / what they asked for

**Slide 2 — Problem / Cost of Inaction**
- List 4–6 specific pain points pulled directly from the conversation
- End with a paragraph on what it costs them every month to stay in the current state

**Slide 3 — Desired Outcomes**
- 4–5 concrete results they want to achieve
- Written from the client's perspective, not yours

**Slide 4 — Implementation Roadmap**
- 4–5 phases with names that are descriptive AND engaging (not just "Phase 1, Phase 2")
- Each phase: what you do + what result they get
- End each phase with: "Result: [specific outcome]"

**Slide 5 — What's Included**
- Full bulleted list of everything in the engagement
- Grouped by category (audit, setup, training, automations, etc.)

**Slide 6 — What It Looks Like After**
- "Just imagine…" format
- Describe their specific day-to-day after implementation
- No generic promises — make it about their actual situation

**Slide 7 — Guarantee**
- Communication SLA (response time, update format)
- Audit credit (audit fee applies toward the implementation package)
- Certified team mention

**Slide 8 — Transition**
- One-line bridge to the "about us" section

**Slide 9 — About Us**
- Who we are, our approach, expertise, certifications, team
- Use: [YOUR COMPANY NAME], [YOUR APPROACH], [YOUR CERTIFICATIONS]

**Slide 10 — Past Results**
- 3–4 relevant outcomes from past work
- Use placeholders marked [TO CONFIRM] if specific numbers aren't ready

**Slide 11 — Price Bridge**
- Short, human, informal — e.g. "Ok, so what about $$$?"

**Slide 12 — Packages**
- 3–4 tiers matching the client's scale
- For each: name, what's included, investment ([TBD after scope confirmation] if not fixed)
- Recommend the most appropriate tier for this client

**Slide 13 — Add-Ons**
- 3–5 extras relevant to their context (AI agents, integrations, dashboards, training, etc.)

**Slides 14–16 — Case Studies**
- 3 cases relevant to their industry or company size
- Format: Client / Industry / Team size / Challenge / What we did / Result
- Use [to be confirmed] placeholders if needed

**Slide 17 — Why Now**
- 3 reasons specific to their situation why starting soon matters
- End with a quote or guiding principle

**Slide 18 — Contract & Payment**
- How the engagement starts (audit first, then implementation)
- Payment structure
- Documentation process

**Slide 19 — Call to Action**
- 3 concrete next steps
- Your contact details:
  - Email: [YOUR EMAIL]
  - Contact: [YOUR TELEGRAM / PHONE / LINK]

---

CONVERSATION NOTES / CALL TRANSCRIPT:
[PASTE CALL NOTES OR TRANSCRIPT HERE]

---

Rules for generating the proposal:
- Write in the same language as the notes (Ukrainian or English)
- Every slide must be specific to this client — no filler content
- Pain points must come from what the client actually said, not invented
- Roadmap phase names must be engaging and informative
- Flag anything uncertain with [TO CONFIRM WITH CLIENT]
```

---

## Tips

- **The more specific your notes, the better the proposal** — include what they said about current tools, team size, biggest frustrations, and what success looks like for them
- **Review Slide 2 and Slide 4 most carefully** — pain points and roadmap are the most client-specific parts and the ones most likely to need your edits
- **Don't send with placeholders** — before sharing, replace every `[TO CONFIRM WITH CLIENT]` item

---

## Example notes format

```
Call with: [Client name], [Title]
Company: ~[X] people, [industry]
Current tools: [list their tools]
Key pain: [what they said in their own words]
Goal: [what they want to achieve]
Budget signal: [any pricing signals from the call]
Next step: [agreed next action]
```

---

*Part of the Byte&Kite Skills Collection*
