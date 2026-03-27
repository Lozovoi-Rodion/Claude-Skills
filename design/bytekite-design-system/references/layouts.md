# BYTE&KITE Layout Patterns — Detailed Reference

This document contains detailed structural specifications for each of the 6 layout types, with ASCII diagrams showing element placement for each format (Square, Story, Landscape).

Reference images for these layouts are stored in the `assets/` folder.

---

## Layout 1: Meme/Collage

**Reference files:** `assets/ref_06.png`

### Description
A playful, attention-grabbing layout with scattered cutout images and emoji-labeled text. Used for listicles, "who is X?" posts, and fun educational content. The energy is intentionally casual but built on an underlying grid.

### Structure — Square (1080×1080)
```
┌──────────────────────────────────────┐
│                              ▓▓▓▓▓▓▓│ ← black triangle + kite icon
│  ┌────────────────────┐      ▓▓▓▓▓▓ │
│  │  HEADLINE (lime bg) │             │
│  │  BOLD BLACK TEXT    │             │
│  └────────────────────┘             │
│  SECOND LINE (no bg, just bold)      │
│                                      │
│  [img1]      [img2]       [img3]     │ ← cutout images
│  🔧Label1   🧯Label2    ⏳Label3    │ ← emoji + label
│                                      │
│  [img4]      [img5]       [img6]     │
│  📁Label4   ❤️Label5    🎯Label6    │
│                                      │
│  [img7]      [img8]          [→]     │ ← arrow btn
└──────────────────────────────────────┘
```

### Key Specifications
- **Background:** light (#F2F2F2 or white) with subtle grid pattern
- **Headline:** 2 lines — first line inside lime (#8EF648) rectangular block, second line plain black
- **Headline font:** Satoshi Black, 48–56px
- **Images:** cutout PNGs (no background), ~180–220px each, scattered in loose 3-column grid
- **Labels:** emoji prefix + Satoshi Bold 18–22px, positioned below/beside each image
- **Spacing:** images loosely placed with 20–40px gaps, not pixel-perfect aligned
- **Corner accent:** black triangle top-right with white kite icon

### Adaptation — Story (1080×1920)
- Same layout but with more vertical spacing between rows
- Can fit 3–4 rows of images instead of 2–3
- Headline area gets more breathing room at top
- Arrow button at bottom-right with more bottom margin

### Adaptation — Landscape (1200×628)
- Headline left side, images in 2 rows on the right
- Or: headline top strip, images in single wide row below
- Reduce to 4–5 images max (less horizontal space per item)

---

## Layout 2: Media + Analysis

**Reference files:** `assets/ref_08.png`, `assets/ref_10.png`

### Description
Educational/analytical slides that combine a large media element (screenshot, photo, video still) with explanatory text. Often includes social proof elements (comment screenshots) overlaid on lime backgrounds. The core pattern is: **show something → explain it**.

### Structure — Square (1080×1080)
```
┌──────────────────────────────────────┐
│                              ▓▓▓▓▓▓▓│ ← black triangle + kite icon
│                              ▓▓▓▓▓▓ │
│  ┌────────────────────────────────┐  │
│  │                                │  │
│  │    LARGE IMAGE / SCREENSHOT    │  │ ← ~50% of height
│  │                                │  │
│  │     ┌─────────────────┐        │  │
│  │     │ comment on lime ╱│  ←──────── rotated comment overlay
│  └─────│ bg, rotated 3°  │───────┘  │    on lime strip
│        └─────────────────┘          │
│                                      │
│  Headline Text                       │ ← Satoshi Black, 36–48px
│  Bold = emphasis                     │
│                                      │
│  Body text explaining                │ ← Satoshi Medium, 18–22px
│  the media above.                    │    rgba(0,0,0,0.6)
│                                      │
│  Secondary body text                 │ ← lighter weight/color
│                              [→]     │
└──────────────────────────────────────┘
```

### Key Specifications
- **Background:** light with grid pattern
- **Media zone:** top 45–55% of canvas, image can bleed to edges
- **Social proof overlay:** comment screenshot on lime (#8EF648) background strip, rotated -3° to 5°, positioned overlapping media zone and text zone
- **Headline:** Satoshi Black 36–48px, left-aligned, black
- **Body text:** Satoshi Medium 18–22px, darker text for main point, lighter for secondary
- **Bold words within body:** used for emphasis (key terms bolded)
- **Text alignment:** always left-aligned, max-width ~75% of canvas

### Social Proof Overlay Pattern
This is a signature BYTE&KITE element:
- Screenshot of an Instagram/social media comment
- Placed on a lime (#8EF648) rectangular strip
- Strip is rotated slightly (-3° to 5°) for dynamic energy
- Shadow: subtle, 4–8px blur
- Position: overlapping the boundary between media and text zones

### Adaptation — Story (1080×1920)
```
┌────────────────────┐
│                ▓▓▓▓│
│                ▓▓▓ │
│ ┌────────────────┐ │
│ │                │ │
│ │  LARGE IMAGE   │ │ ← top 35–40%
│ │                │ │
│ └────────────────┘ │
│                     │
│  ┌──────────────┐   │
│  │ comment/lime ╱│   │ ← rotated overlay
│  └──────────────┘   │
│                     │
│  Headline Text      │
│                     │
│  Body text          │ ← more breathing room
│  explaining it      │
│                     │
│  Secondary text     │
│                     │
│                [→]  │
└────────────────────┘
```

---

## Layout 3: Story/Reels Overlay

**Reference files:** `assets/ref_14.png`, `assets/ref_13.png`

### Description
Full-bleed photo or video frame with a bold text bar overlay. Designed for story/reels covers and vertical video thumbnails. Minimal elements — the photo IS the design.

### Structure — Story (1080×1920) [Primary format]
```
┌────────────────────┐
│▒▒▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓▓│ ← dot pattern on black triangle
│▒▒▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓ │    kite icon inside
│▒▒ FULL BLEED ▒▒▒▒ │
│▒▒ PHOTO/VIDEO▒▒▒▒ │
│▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒ │ ← photo fills 100% of canvas
│▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒ │
│▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒ │
│▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒ │
│▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒ │
│▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒ │
│┌──────────────────┐│
││ BOLD HEADLINE    ││ ← text bar: lime bg or white bg
││ TEXT ON LIME BG  ││    Satoshi Black, 32–44px
│└──────────────────┘│
│▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒ │
└────────────────────┘
```

### Key Specifications
- **Photo:** fills entire 1080×1920 canvas (object-fit: cover)
- **Corner accent:** black triangle top-right with dot pattern inside, kite icon (white)
- **White diagonal accent:** a subtle white triangle/shape at top creates contrast between photo and corner
- **Text bar:** positioned at bottom 20–30% area
  - **Lime variant:** lime (#8EF648) bg, black text — bolder, more branded
  - **White variant:** white bg, black text — cleaner, more neutral
  - **Green-glow variant:** lime bg with subtle green glow/shadow beneath
- **Text:** Satoshi Black, 32–44px, centered or left-aligned within bar
- **Bar shape:** rectangular, full-width or 90% width with slight margins

### Variants (observed)
1. **Lime bar + shadow:** lime bg with subtle green shadow, text is black Satoshi Black
2. **White bar:** white bg, same text style, cleaner feel
3. **Lime bar + green edge glow:** lime bg with green color bleeding into photo area from left edge

### Adaptation — Square (1080×1080)
- Photo fills canvas, text bar at bottom
- Bar takes ~20% of height
- Corner accent scaled down proportionally

---

## Layout 4: Dashboard/Product Showcase

**Reference files:** `assets/ref_20.png`, `assets/ref_21.png`

### Description
Provocative headline combined with real product UI screenshots. Used to showcase ClickUp features, dashboards, and workflows. The headline asks a pain-point question, the screenshot shows the solution.

### Structure — Square (1080×1080)
```
┌──────────────────────────────────────┐
│                         BYTE&KITE ♦  │ ← wordmark + kite icon, top-right
│                                      │
│  Команда ще досі                     │ ← Satoshi Black, 48–64px
│  звітує в Telegram?                  │    provocative question headline
│                                      │
│  В ClickUp ніхто не питає -          │ ← Satoshi Medium or Mono, 24–32px
│  "а що там по задачах?"              │    monospace for quoted text
│                                      │
│  ┌─────────────┐  ┌─────────────┐   │
│  │ ClickUp UI  │  │ ClickUp UI  │ ←─── raw UI screenshots
│  │ screenshot1  │  │ screenshot2  │   │  no device frames
│  │ (workload)  │  │ (user stats) │   │  can extend past edge
│  └─────────────┘  └─────────────┘   │
│ ┌──────────────────────────────┐     │
│ │▓▓▓▓▓▓ lime gradient ▓▓▓▓▓▓▓│ [→]  │ ← lime gradient band + arrow
│ └──────────────────────────────┘     │
└──────────────────────────────────────┘
```

### Key Specifications
- **Background:** light with grid pattern
- **Logo:** "BYTE&KITE" wordmark + kite icon, top-right (not in triangle for this layout)
- **Headline:** Satoshi Black, 48–64px, provocative question format
  - Examples: "Команда ще досі звітує в Telegram?", "Trello, Notion, Sheets... Скільки ще?"
- **Subheadline/quote:** can be Roboto Mono for quoted speech, or Satoshi Medium
- **Screenshots:** raw ClickUp UI, no frames, placed in lower 40–50%
  - Can overlap/extend past canvas edges for bleed effect
  - Multiple screenshots side by side or overlapping
- **Lime gradient:** band at bottom, 20–30% height, gradient from lime to light green
- **Arrow button:** larger (56–80px), placed on or near lime gradient

### Adaptation — Story (1080×1920)
```
┌────────────────────┐
│            BYTE&KITE♦│
│                     │
│ Headline text       │ ← top 30%
│ bold question       │
│                     │
│ Quote/subtitle      │
│ in mono font        │
│                     │
│ ┌────────────────┐  │
│ │  ClickUp UI    │  │ ← middle area
│ │  screenshots   │  │
│ │  (larger)      │  │
│ └────────────────┘  │
│                     │
│ ┌────────────────┐  │
│ │  More UI       │  │
│ │  screenshots   │  │
│ └────────────────┘  │
│                     │
│ ▓▓ lime gradient ▓▓ │ ← bottom gradient area
│              [→]    │
└────────────────────┘
```

---

## Layout 5: Floating Cards

**Reference files:** `assets/ref_25.png`, `assets/ref_23.png`, `assets/ref_24.png`

### Description
Premium, modern layout with UI screenshots styled as floating 3D cards with subtle depth. Comes in two distinct variants. Used for feature showcases and tool-replacement messaging.

### Variant A: Clean Float (Glassmorphism)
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

### Variant B: Framed Float (Bordered)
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

### Format Adaptation
- **Story:** cards stack vertically, headline at top, gradient at bottom, more space between cards
- **Square:** cards overlap/cluster in center-bottom area, headline top-left
- **Landscape:** cards right side, headline and text left side

---

## Layout 6: Stats/Numbers

**Reference:** see `bytekite-creatives` SKILL.md for split stats layout

### Structure — Square (1080×1080)
```
┌──────────────────────────────────────┐
│ BYTE&KITE ♦                          │
│                                      │
│  120+                                │ ← Satoshi Black, 72–120px, lime
│  PROJECTS                            │ ← Roboto Mono, 14px, UPPERCASE
│  ─────────── (lime line)             │
│                                      │
│  50%                                 │
│  TIME SAVED                          │
│  ───────────                         │
│                                      │
│  24/7                                │
│  AUTOMATION                          │
│  ───────────                         │
│                              [→]     │
└──────────────────────────────────────┘
```

### Key Specifications
- **Numbers:** Satoshi Black, 72–120px, lime on dark bg / black on light bg
- **Labels:** Roboto Mono, 12–16px, UPPERCASE, 50–60% opacity
- **Dividers:** thin lime lines (1–2px) between stat groups
- **Layout:** vertical stack (default) or 2-column grid (for 4+ stats)
- **Background:** dark with dot pattern (most common for stats)

---

## Background Systems for Carousels (CRITICAL)

When generating multi-slide content, **each slide MUST use a different background**.
Below are the 7 ready-to-use background systems with full CSS. Pick a different one for each slide.

### System A — Dark + Lime Dots + Glow
The signature BYTE&KITE look. Best for: cover slides, data-heavy slides.
```css
.bg-a {
  background: #131313;
}
.bg-a .pattern {
  background-image: radial-gradient(circle, rgba(142,246,72,.16) 1.2px, transparent 1.2px);
  background-size: 28px 28px;
}
.bg-a .glow-green {
  position: absolute; bottom: -250px; left: -200px;
  width: 700px; height: 700px;
  background: radial-gradient(circle, rgba(142,246,72,.1) 0%, transparent 65%);
}
.bg-a .glow-purple {
  position: absolute; top: -200px; right: -150px;
  width: 500px; height: 500px;
  background: radial-gradient(circle, rgba(105,70,245,.06) 0%, transparent 65%);
}
/* Text: white. Accents: lime. */
```

### System B — Light + Square Grid + Black Triangle
Clean, editorial feel. Best for: lists, features, educational content.
```css
.bg-b {
  background: #F2F2F2;
}
.bg-b .pattern {
  background-image:
    linear-gradient(to right, rgba(19,19,19,.05) 1px, transparent 1px),
    linear-gradient(to bottom, rgba(19,19,19,.05) 1px, transparent 1px);
  background-size: 36px 36px;
}
/* Add: .corner-accent (black triangle) + lime left bar (8px wide).
   Text: black #131313. Accents: lime tags, black numbered squares. */
```

### System C — Dark Green + Lime Grid + Glow
Techy, premium feel. Best for: AI features, automation content.
```css
.bg-c {
  background: #0D1F0D;
}
.bg-c .pattern {
  background-image:
    linear-gradient(to right, rgba(142,246,72,.06) 1px, transparent 1px),
    linear-gradient(to bottom, rgba(142,246,72,.06) 1px, transparent 1px);
  background-size: 40px 40px;
}
.bg-c .glow {
  position: absolute; bottom: -200px; right: -200px;
  width: 700px; height: 700px;
  background: radial-gradient(circle, rgba(142,246,72,.08) 0%, transparent 55%);
}
/* Text: white. Cards: rgba(142,246,72,.04) bg + 1px lime border. */
```

### System D — Dark/Lime Diagonal Split
Dramatic, high-impact. Best for: stats, key numbers, before/after.
```css
.bg-d-base { background: #131313; }
.bg-d-base .pattern-top {
  background-image: repeating-linear-gradient(
    0deg, transparent, transparent 11px,
    rgba(142,246,72,.07) 11px, rgba(142,246,72,.07) 12px
  );
}
.bg-d-lime {
  position: absolute; bottom: 0; left: 0; width: 100%; height: 55%;
  background: linear-gradient(155deg, #8EF648 0%, #72D63A 40%, #5BC22E 100%);
  clip-path: polygon(0 28%, 100% 0, 100% 100%, 0 100%);
}
.bg-d-lime .dots {
  background-image: radial-gradient(circle, rgba(19,19,19,.05) 1.3px, transparent 1.3px);
  background-size: 24px 24px;
}
/* Top zone: white text on dark. Bottom zone: black text on lime. */
```

### System E — Full Lime Gradient + Dark Strip
Energetic, CTA-focused. Best for: final slides, CTAs, announcements.
```css
.bg-e {
  background: linear-gradient(165deg, #8EF648 0%, #72D63A 35%, #4DB825 70%, #3A8E1E 100%);
}
.bg-e .pattern {
  background-image: radial-gradient(circle, rgba(19,19,19,.06) 1.5px, transparent 1.5px);
  background-size: 24px 24px;
}
.bg-e .dark-strip {
  position: absolute; top: 0; left: 0; width: 100%; height: 180px;
  background: #131313;
}
.bg-e .glow-purple {
  position: absolute; top: -150px; right: -150px;
  width: 500px; height: 500px;
  background: radial-gradient(circle, rgba(105,70,245,.1) 0%, transparent 60%);
}
/* Text: black on lime. Logo/tags on dark strip: white/lime. */
```

### System F — Dark + Horizontal Lines + Lime Bar
Minimal, quote-like. Best for: single-point slides, insights, quotes.
```css
.bg-f {
  background: #131313;
}
.bg-f .pattern {
  background-image: repeating-linear-gradient(
    0deg, transparent, transparent 11px,
    rgba(142,246,72,.05) 11px, rgba(142,246,72,.05) 12px
  );
}
/* Add: 8px lime vertical bar on left edge.
   Text: white. Subtle, editorial feel. */
```

### System G — White + Subtle Gray Dots + Lime Bottom Band
Clean, open. Best for: minimal feature slides, breathing room.
```css
.bg-g {
  background: #FFFFFF;
}
.bg-g .pattern {
  background-image: radial-gradient(circle, rgba(19,19,19,.06) 1px, transparent 1px);
  background-size: 24px 24px;
}
.bg-g .lime-band {
  position: absolute; bottom: 0; left: 0; width: 100%; height: 25%;
  background: linear-gradient(180deg, rgba(142,246,72,0) 0%, rgba(142,246,72,.3) 100%);
}
/* Text: black #131313. Tags: lime bg. Arrow: black. */
```

### Quick-pick table for 5-slide carousels

| Slide | Role | Recommended System |
|-------|------|--------------------|
| 1 | Cover | **A** (dark + dots + dual glow) |
| 2 | Content 1 | **B** (light + grid) or **G** (white + dots) |
| 3 | Content 2 | **C** (dark green + grid) or **F** (dark + lines) |
| 4 | Content 3 | **D** (diagonal split) |
| 5 | CTA | **E** (lime gradient + dark strip) |

---

## Common CSS Patterns

### Black Triangle Corner Accent
```css
.corner-accent {
  position: absolute;
  top: 0;
  right: 0;
  width: 200px; /* ~18% of 1080 */
  height: 200px;
  background: #131313;
  clip-path: polygon(100% 0, 0 0, 100% 100%);
  z-index: 10;
}
```

### Subtle Grid Pattern (Light)
```css
.grid-pattern {
  background-image:
    linear-gradient(to right, rgba(19,19,19,0.04) 1px, transparent 1px),
    linear-gradient(to bottom, rgba(19,19,19,0.04) 1px, transparent 1px);
  background-size: 36px 36px;
}
```

### Lime Gradient Band (Bottom)
```css
.lime-gradient {
  background: linear-gradient(180deg, 
    rgba(142,246,72,0) 0%, 
    rgba(142,246,72,0.15) 30%, 
    rgba(142,246,72,0.4) 100%
  );
}
```

### Rotated Social Proof Overlay
```css
.comment-overlay {
  background: #8EF648;
  transform: rotate(-3deg);
  padding: 12px 20px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.15);
}
```

### Floating Card (Variant A)
```css
.floating-card {
  border-radius: 12px;
  box-shadow: 0 20px 60px rgba(0,0,0,0.08);
  transform: rotate(-3deg);
  background: rgba(255,255,255,0.9);
  backdrop-filter: blur(10px);
}
```

### Floating Card (Variant B)
```css
.framed-card {
  border: 3px solid #8EF648;
  transform: rotate(3deg);
  background: white;
}
```

---

## Layout 4 — Dark Variant: Dashboard on Dark Background

**Reference files:** `assets/ref_22.png`, `assets/ref_19.png`

### Description
Same Dashboard/Product layout but on dark (#131313) background. Key words in the headline are colored lime (#8EF648) for emphasis. Creates stronger contrast and a more premium/bold feel. Grid pattern on dark is a subtle cross-hatch (not dots).

### Structure — Square (1080×1080)
```
┌──────────────────────────────────────┐
│▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓│ ← dark bg + grid
│                              ♦       │ ← kite icon (white/lime)
│                                      │
│  Headline white text                 │ ← Satoshi Black, 48–64px
│  with LIME keyword?                  │    key word in #8EF648
│                                      │
│  Subheadline in mono/medium          │ ← Roboto Mono or Satoshi Medium
│  "quoted text"                       │    lighter opacity
│                                      │
│  ┌────────────┐ ┌────────────┐      │
│  │ ClickUp UI │ │ ClickUp UI │      │ ← screenshots
│  │ screenshot  │ │ screenshot  │      │
│  └────────────┘ └────────────┘      │
│                                      │
│ ░░░░░░ lime gradient band ░░░░░░░░░░│ ← bottom accent
│                              [→]     │ ← lime arrow on black btn
└──────────────────────────────────────┘
```

### Key Differences from Light Variant
- Background: #131313 with subtle grid (rgba white lines, 3–4% opacity)
- Headline text: white, with one keyword in lime (#8EF648)
- Subheadline: Roboto Mono, white at 60% opacity
- Screenshots get subtle glow/shadow on dark
- Arrow button: black square with lime arrow (or lime square with black arrow)
- Lime gradient band at bottom still present

---

## Layout 7: Social Proof Collage

**Reference files:** `assets/ref_09.png`, `assets/ref_03.png`

### Description
A dynamic, high-energy layout showcasing multiple social media comments/reactions as proof of engagement. Comments are placed on lime background strips at various rotation angles. Mixed with video stills or media thumbnails. The effect is curated chaos — it looks organic but follows composition rules.

### Structure — Square (1080×1080)
```
┌──────────────────────────────────────┐
│                              ▓▓▓▓▓▓▓│ ← black triangle + kite
│  ┌──comment 1 on lime──┐            │
│  │ rotated -4°         ╱│    [img]   │ ← video still, rotated 3°
│  └─────────────────────┘             │
│                                      │
│       ┌──comment 2 on lime──┐        │
│       │ rotated 6°          ╱│       │
│       └──────────────────────┘       │
│                                      │
│    ┌──comment 3 (white bg)──┐        │
│    │ not rotated or slight  │  ♡ 5   │
│    └────────────────────────┘        │
│                                      │
│  Headline              Body text     │ ← 2-column bottom
│  Bold 2-3              explaining    │
│  words                 the insight   │
│                              [→]     │
└──────────────────────────────────────┘
```

### Key Specifications
- **Comments on lime:** dark screenshot on lime (#8EF648) strip, each rotated differently (-5° to 8°)
- **Video stills:** can be mixed in, also rotated, with subtle shadow
- **Comment count:** 3–5 per slide (more = too cluttered)
- **Bottom section:** 2-column — bold headline left, body text right
- **Headline:** Satoshi Black, 36–48px, short (2–4 words)
- **Body:** Satoshi Medium, 18–22px, explains the social proof insight
- **Background:** light with grid pattern

### Social Proof with Tags Variant
Sometimes combined with Roboto Mono tags at the top:
```
┌──────────────────────────────────────┐
│                         BYTE&KITE ♦  │
│                                      │
│ [social post screenshot]             │ ← top, slight rotation
│                                      │
│  [/ЕКОНОМІЯ ЧАСУ] [/ПІДВИЩЕННЯ ЕФ.] │ ← Roboto Mono tags
│                                      │
│  Trello, Notion,                     │ ← Roboto Mono headline
│  Sheets, Telegram...                 │    (monospace for this variant)
│  Скільки ще?                         │
│                                      │
│  Body text in Satoshi                │
│  in ClickUp                          │
│                                      │
│  [more social posts, rotated]        │ ← bottom social proof
│                              [→]     │
└──────────────────────────────────────┘
```

### CSS Pattern — Rotated Comment Strip
```css
.comment-strip {
  background: #8EF648;
  padding: 8px 16px;
  transform: rotate(-4deg);
  box-shadow: 0 4px 20px rgba(0,0,0,0.12);
  display: inline-block;
}
.comment-strip img {
  /* dark mode comment screenshot */
  border-radius: 4px;
}
```

---

## Layout 8: Brand Cover

**Reference files:** `assets/ref_07.png`

### Description
A dramatic cover slide with a full-bleed background image (often showing a brand's ad, environment, or visual context) with a centered white card overlay containing a product logo + bold provocative headline. Used as the first slide of analytical carousels.

### Structure — Square (1080×1080)
```
┌──────────────────────────────────────┐
│▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓▓▓▓▓▓│ ← full bg image
│▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓▓▓▓▓ │    + black triangle + kite
│▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒ │
│▒▒▒▒ ┌──────────────────────┐ ▒▒▒▒▒ │
│▒▒▒▒ │                      │ ▒▒▒▒▒ │
│▒▒▒▒ │   [Product Logo]     │ ▒▒▒▒▒ │ ← white card, centered
│▒▒▒▒ │                      │ ▒▒▒▒▒ │
│▒▒▒▒ │   BOLD HEADLINE      │ ▒▒▒▒▒ │ ← Satoshi Black, 40–52px
│▒▒▒▒ │   UPPERCASE TEXT      │ ▒▒▒▒▒ │    centered in card
│▒▒▒▒ │                      │ ▒▒▒▒▒ │
│▒▒▒▒ │   Subtitle text  →   │ ▒▒▒▒▒ │ ← Satoshi Medium + inline arrow
│▒▒▒▒ └──────────────────────┘ ▒▒▒▒▒ │
│▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒ │
│▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒ │
└──────────────────────────────────────┘
```

### Key Specifications
- **Background image:** 100% cover, slightly desaturated or with overlay for readability
- **White card:** centered both horizontally and vertically, ~65–75% width, auto height
  - Padding: 48–64px
  - No border-radius or very slight (4px max)
  - Subtle shadow: `box-shadow: 0 20px 60px rgba(0,0,0,0.15)`
- **Product logo:** centered at top of card (brand being analyzed, e.g., Claude logo)
- **Headline:** Satoshi Black, 40–52px, UPPERCASE, centered
- **Subtitle:** Satoshi Medium, 18–22px, at card bottom, with inline arrow (→)
- **Corner accent:** black triangle + kite icon (always present over background)

### CSS Pattern
```css
.brand-card {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background: white;
  padding: 56px;
  width: 70%;
  text-align: center;
  box-shadow: 0 20px 60px rgba(0,0,0,0.15);
}
```

---

## Layout 9: Pain Point Collage

**Reference files:** `assets/ref_04.png`

### Description
Problem→solution layout with a dramatic diagonal lime split. The "pain" zone (top/left) contains scattered screenshots of frustrated user content (Reddit posts, complaints, messy tools). The "solution" zone (bottom/right) shows clean ClickUp UI. The lime diagonal creates visual tension and a clear narrative: chaos → order.

### Structure — Square (1080×1080)
```
┌──────────────────────────────────────┐
│                              ▓▓▓▓▓▓▓│ ← black triangle + kite
│  ┌─────────┐                 ▓▓▓▓▓▓ │
│  │ Reddit  │  ┌──────────┐          │
│  │ post 1  │  │ Reddit   │          │ ← scattered pain screenshots
│  │ rotated │  │ post 2   │          │    rotated 2–5°, overlapping
│  └─────────┘  │ rotated  │          │
│               └──────────┘          │
│   ┌──────────┐                      │
│   │ post 3   │                      │
│   └──────────┘                      │
│▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░│ ← LIME DIAGONAL SPLIT
│                                      │
│  Still figuring out      ┌─────────┐│
│  ClickUp from Reddit?    │ClickUp  ││ ← Roboto Mono headline
│                          │ UI clean ││
│  Let us build the        │ screenshot│
│  system for you.         └─────────┘│
│  [→]                                │
└──────────────────────────────────────┘
```

### Key Specifications
- **Pain zone (top ~50%):** 
  - 3–6 scattered screenshots of complaints/messy content
  - Rotated 2–5°, slight overlap
  - Subtle desaturation or gray tint optional
  - On dark variant: screenshots on black bg with grid
- **Lime diagonal split:**
  - Created with `clip-path: polygon(0 45%, 100% 35%, 100% 55%, 0 65%)` or similar
  - Lime (#8EF648) gradient fill
  - Acts as dramatic visual divider
- **Solution zone (bottom ~50%):**
  - Headline: Roboto Mono, 36–48px (code-like feel)
  - Body: Satoshi Medium, 20–24px
  - ClickUp UI screenshot: clean, no rotation, anchored to corner
  - Arrow button: bottom-left (exception — usually follows text flow)
- **Background:** light with grid pattern, or dark with grid

### CSS Pattern — Lime Diagonal Split
```css
.lime-split {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, #8EF648, #6BD832);
  clip-path: polygon(0 40%, 100% 25%, 100% 60%, 0 75%);
  z-index: 2;
}
```

### Dark Variant
```css
/* Dark bg with lime diagonal */
.canvas-dark {
  background: #131313;
  background-image:
    linear-gradient(to right, rgba(255,255,255,0.03) 1px, transparent 1px),
    linear-gradient(to bottom, rgba(255,255,255,0.03) 1px, transparent 1px);
  background-size: 36px 36px;
}
```

---

## Layout 10: Blog Article Banner

**Reference files:** `assets/ref_02.png`, `assets/ref_01.png`, `assets/ref_15.png`, `assets/ref_18.png`

### Description
Landscape banner for blog article covers, LinkedIn/Facebook ads, and YouTube thumbnails. Split layout: text + tags on the left, 3D illustration or product screenshot on the right. Always on dark background with green gradient accent.

### Structure — Landscape (1200×628 or 1200×720)
```
┌────────────────────────────────────────────────────────────────┐
│                                                                │
│  BYTE&KITE ♦                                                   │ ← logo top-left
│                                                                │
│  [/HR] [/MARKETING] [/PM] [/FINANCE] [/OPS]                   │ ← lime tag row
│                                                                │
│  Хочете                       ┌─────────────────────┐         │
│  автоматизацій               │                      │         │
│  у бізнесі?                  │   3D ILLUSTRATION    │         │ ← 3D mascot/objects
│                               │   OR PRODUCT UI      │         │    right 40-50%
│  Почніть з бази              │                      │         │
│                               └─────────────────────┘         │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

### Key Specifications
- **Canvas:** 1200×628 (standard) or 1200×720 (tall variant)
- **Background:** dark (#131313) with subtle green gradient in bottom-right area
  - Green tint: `radial-gradient(circle at 80% 80%, rgba(142,246,72,0.15) 0%, transparent 50%)`
- **Logo placement:** top-LEFT (exception — this layout uses left-aligned logo)
  - "BYTE&KITE" wordmark + kite icon, white on dark
  - Size: ~20px height for wordmark
- **Tags row:** horizontal row of rectangular lime tags
  - Tags: `/HR`, `/MARKETING`, `/PM`, `/FINANCE`, `/OPS` (or topic-specific)
  - Lime (#8EF648) bg, black text, Roboto Mono UPPERCASE, 12–14px
  - Positioned below logo, above headline
- **Headline:** Satoshi Black, 36–48px, white, left-aligned
  - Provocative question format: "Хочете автоматизацій у бізнесі?"
  - Max-width: 50% of canvas
- **Subtitle:** Roboto Mono, 18–22px, white at 70% opacity
  - Short action phrase: "Почніть з бази"
- **Right side (40–50%):** 3D illustration or product screenshot
  - Can bleed past canvas edge on the right
  - Typical subjects: mascot, robotic arm, ClickUp Brain UI, tool icons

### Illustration Variants for Right Side
1. **3D Mascot + objects:** Green-haired character with laptop, folders, coins
2. **Robotic arm + dashboard:** Mechanical arm over laptop showing charts
3. **Product UI with glow:** ClickUp Brain chat UI on dark bg, lime glow behind it
4. **Tool icons cluster:** ClickUp, Notion, Trello, Jira icons in glassmorphism bubbles

### CSS Pattern
```css
.blog-banner {
  width: 1200px;
  height: 628px;
  background: #131313;
  position: relative;
  overflow: hidden;
}
.blog-banner::after {
  content: '';
  position: absolute;
  bottom: -20%;
  right: -10%;
  width: 60%;
  height: 80%;
  background: radial-gradient(circle, rgba(142,246,72,0.12) 0%, transparent 60%);
  pointer-events: none;
}
.tags-row {
  display: flex;
  gap: 12px;
  margin-bottom: 24px;
}
.tag-banner {
  background: #8EF648;
  color: #131313;
  font-family: 'Roboto Mono', monospace;
  font-size: 13px;
  font-weight: 500;
  text-transform: uppercase;
  padding: 8px 16px;
  letter-spacing: 0.5px;
}
```

---

## Layout 11: Integration/Connection Map

**Reference files:** `assets/ref_15.png` (integration diagram variant)

### Description
Visual diagram showing ClickUp at the center connected to other tools via angular circuit-like lines. Used as a blog illustration or within carousels to show the ecosystem/integrations. Purely visual — no headline text on the image itself.

### Structure — Landscape (1456×816 or similar)
```
┌────────────────────────────────────────────────────────────────┐
│  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  · │ ← dot pattern bg
│       ┌───────┐                                                │
│  ┌────│ Google│──────────────┐                                 │
│  │    └───────┘              │                                 │
│  │                    ┌──────┴──────┐                          │
│  │   ┌───────┐        │             │                          │
│  └───│ Excel │────────│  ClickUp    │──────┐                  │
│      └───────┘        │  (larger)   │      │                  │
│                       └──────┬──────┘      │                  │
│                              │       ┌─────┴───┐              │
│                              └───────│  Slack   │              │
│                                      └─────────┘              │
└────────────────────────────────────────────────────────────────┘
```

### Key Specifications
- **Background:** light (#F5F5F5) with subtle dot pattern (gray, 3–4% opacity)
- **App icons:** in white square cards with thin border (1px gray), slight border-radius (8–12px)
  - ClickUp: centered and larger (~120×120px)
  - Other tools: ~80×80px
- **Connection lines:** dark gray (#555), 2px, angular/orthogonal (90° turns, not curved)
  - Lines connect from card edges, not centers
  - Circuit-board aesthetic
- **No text:** this layout is purely visual
- **Usage:** embedded as illustration within blog posts or carousel slides

### 3D Illustration Variants (for blog covers)

These are full-canvas 3D renders used as hero images:

**Dark Background Renders:**
- ClickUp Brain: dark dot pattern bg, ClickUp logo large, Brain UI panel floating with lime glow behind
- Mascot with tools: character emerging from glassmorphism portal, holding ClickUp icon, competitor icons scattered/broken below
- Mascot with comparisons: character surrounded by ClickUp, Trello, Notion, Jira icons in glass bubbles

**Light Background Renders:**
- 3D lime icons: floating lime-green 3D icons (gears, warning signs, chains, shields) on light bg with line pattern
- Calendar + gears: 3D calendar icon + clock + gears on light bg with ClickUp UI screenshot

**Color Rules for 3D:**
- Green/lime tones dominant
- Glassmorphism/chrome reflections for premium feel
- Dark bgs always have green gradient accent (bottom or right)
- Light bgs use horizontal line pattern or dot pattern
