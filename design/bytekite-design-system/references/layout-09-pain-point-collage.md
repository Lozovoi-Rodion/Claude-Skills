# Layout 9: Pain Point Collage

## Description
Top portion filled with scattered "pain" screenshots (Reddit posts, Telegram messages, chaotic tool setups), a lime diagonal split divider in the middle, and a solution (ClickUp UI) in the bottom. Creates visual tension between chaos (top) and order (bottom).

## Structure
```
┌──────────────────────────────────────┐
│ [pain screenshot] [pain screenshot]  │ ← rotated 2–5°, overlapping
│    [pain screenshot] [pain]          │    Reddit, Telegram, sheets
│ [pain]    [pain screenshot]          │
│                                      │
│▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓│ ← lime diagonal divider
│▓▓▓ clip-path polygon divider ▓▓▓▓▓▓│    (clip-path polygon)
│                                      │
│  HEADLINE IN ROBOTO MONO             │ ← Roboto Mono Bold, 36–48px
│                                      │
│  ┌────────────────────────────────┐  │ ← ClickUp solution screenshot
│  │  ClickUp UI — clean, ordered  │  │
│  └────────────────────────────────┘  │
│                              [→]     │
└──────────────────────────────────────┘
```

## Key Specifications
- **Pain screenshots:** rotated 2–5°, slightly overlapping, fill top 40–50%
- **Lime diagonal:** `clip-path: polygon(0 X%, 100% 0, 100% 100%, 0 100%)` — dramatic divider
- **Headline:** Roboto Mono Bold (not Satoshi) — reinforces the "structured solution" feeling
- **Solution screenshot:** raw ClickUp UI, no device frame, bottom 30–35%
- **Background:** dark (#131313) with dot pattern works best — amplifies the chaos-to-order contrast
