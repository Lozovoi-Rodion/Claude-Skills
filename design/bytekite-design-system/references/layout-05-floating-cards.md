# Layout 5: Floating Cards

**Reference files:** `assets/ref_25.png`, `assets/ref_23.png`, `assets/ref_24.png`

## Description
Premium, modern layout with UI screenshots styled as floating 3D cards with subtle depth. Comes in two distinct variants. Used for feature showcases and tool-replacement messaging.

## Variant A: Clean Float (Glassmorphism)
```
┌──────────────────────────────────────┐
│                              ▓▓▓▓▓▓▓│ ← black triangle + large kite icon
│                              ▓▓▓▓▓▓ │    (kite can be lime, ~80px)
│  Headline Text                       │ ← Satoshi Black, 48–56px
│  Bold question                       │
│                                      │
│  Body text, Satoshi Medium           │ ← 20–24px, gray
│                                      │
│  [→]                                 │ ← arrow btn (black, can be rounded)
│                                      │
│     ┌─────────┐    ┌─────────┐       │
│    ╱│ card 1  │   ╱│ card 2  │       │ ← tilted ±5°, soft shadows
│   ╱ │ UI shot │  ╱ │ UI shot │       │    glassmorphism tint
│  ╱  └─────────┘ ╱  └─────────┘      │    (subtle purple/blue)
│ ┌──Label──┐  ┌──Label──┐            │ ← pastel pill labels (exception)
│                                      │
│ ░░░░ lime-to-green gradient ░░░░░░░░│ ← bottom 20–30%
└──────────────────────────────────────┘
```

**Specifications:**
- Cards have: 8–12px border-radius, box-shadow with 20–40px blur, subtle pastel tint
- Labels near cards: pastel purple/lavender pill-style (exception to rectangular rule — specific to this variant only)
- Gradient: smooth lime → light green → almost white, bottom 25%
- Arrow button can be **rounded pill** style (another exception specific to this variant)
- Overall feel: clean, Apple-like, premium

## Variant B: Framed Float (Bordered)
```
┌──────────────────────────────────────┐
│                              ▓▓▓▓▓▓▓│ ← black triangle + kite icon
│                              ▓▓▓▓▓▓ │
│  Headline Text                       │ ← Satoshi Black, 48–56px
│                                      │
│  Body text                           │
│                                      │
│  [→]                                 │
│     ┌═══════════════════════┐        │
│ TAG │                       │ TAG    │ ← rectangular lime tags
│     │  screenshot with      │        │    attached to card edges
│     │  solid lime/green     │        │
│     │  BORDER (3–4px)       │        │ ← 3–4px solid #8EF648 border
│     │                       │        │
│ TAG └═══════════════════════┘ TAG    │
│                                      │
│ ░░░░ lime-to-green gradient ░░░░░░░░│
└──────────────────────────────────────┘
```

**Specifications:**
- Cards have: solid lime/green border (3–4px), NO shadow, slight rotation (±3°)
- Tags: rectangular lime (#8EF648) bg, black text, Roboto Mono UPPERCASE
  - Positioned at corners/edges of cards: `/ЗВІТИ`, `/АНАЛІТИКА`, `/КЕРУВАННЯ`, `/ПРОГРЕС`
- More on-brand than Variant A (follows standard tag/button rules)
- Grid pattern visible on light bg

## Format Adaptation
- **Story:** cards stack vertically, headline at top, gradient at bottom, more space between cards
- **Square:** cards overlap/cluster in center-bottom area, headline top-left
- **Landscape:** cards right side, headline and text left side
