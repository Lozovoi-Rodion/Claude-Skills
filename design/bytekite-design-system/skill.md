---
name: bytekite-design-system
description: Layout pattern guidance for BYTE&KITE creatives — 11 layout types, composition rules, background diversity systems, and format-specific adaptations (square 1080×1080, story 1080×1920, landscape 1200×628). Use this skill before choosing any layout for a BYTE&KITE creative, when adapting content across formats, or when building multi-slide carousels. Trigger alongside bytekite-brand-creatives for any BYTE&KITE visual creation task. Pair with bytekite-brand-creatives for colors, fonts, and logo rules.
---

# BYTE&KITE Design System

**What it produces:** Layout pattern guidance for all BYTE&KITE creatives — structural templates, composition rules, grid systems, and format-specific adaptations across 11 layout types.

**When to use:** When creating any BYTE&KITE visual — before choosing a layout, when adapting across formats (square/story/landscape), or when building a multi-slide carousel. Pair with `../bytekite-brand-creatives/skill.md` for colors, fonts, and logo rules.

**Recommended model:** claude-sonnet-4-6

> Read `references/layouts.md` for detailed ASCII diagrams of each layout type. Reference images are in `assets/` (ref_01.png – ref_25.png).

---

**Relationship to bytekite-brand-creatives:** That skill covers brand DNA (colors, fonts, logo rules, patterns). This skill covers **how to arrange elements on the canvas** — layout structures, visual hierarchy, grid systems, and format-specific adaptations.

Before generating any creative, read:
1. This file (skill.md) for layout patterns and composition rules
2. `references/layouts.md` for detailed layout specifications with ASCII diagrams
3. `../bytekite-brand-creatives/references/brandbook.md` for brand specs (colors, fonts, logo rules)
4. Read `assets/ref_01.png` through `assets/ref_06.png` as real production reference examples (remaining ref_07–ref_25 are available for additional reference if needed)

## Table of Contents
1. Format Specifications
2. Universal Structural Elements
3. Layout Types (11 types)
4. Composition Rules
5. Format Adaptation Strategy
6. Content Type → Layout Mapping

---

## 1. Format Specifications

| Format    | Size        | Ratio | Usage                          |
|-----------|-------------|-------|--------------------------------|
| Square    | 1080×1080   | 1:1   | Instagram feed, carousel       |
| Story     | 1080×1920   | 9:16  | Stories, Reels, vertical video |
| Landscape | 1200×628    | ~1.9:1| LinkedIn, Facebook, ads        |

Every layout must be **designed format-first** — not a cropped version of another format. Each format has its own composition logic. See `references/layouts.md` for format-specific adaptations of each layout type.

---

## 2. Universal Structural Elements

These elements appear across ALL layout types. They are non-negotiable brand anchors.

### 2.1 Corner Accent (The "Black Triangle")
- A **diagonal black triangle** in the **top-right corner** of the canvas
- Created via `clip-path: polygon(100% 0, 0 0, 100% X%)` or similar
- The **kite icon** sits inside this triangle (white or lime on black)
- Triangle size: ~15–20% of canvas width
- This is the **most recognizable structural element** — present in nearly every design
- On dark backgrounds: triangle may be omitted, kite icon placed directly

### 2.2 Kite Icon Placement
- **Primary position:** top-right corner (inside black triangle on light bgs)
- **Alternative:** top-left (when wordmark "BYTE&KITE" is used instead)
- Never place in center or bottom positions as primary logo
- Size: 40–56px on 1080-wide canvas

### 2.3 Arrow Button (→)
- **Position:** bottom-right corner (always)
- **Style:** black square (48–64px) with lime arrow inside
- **Variants:**
  - Standard: black square, lime arrow (most common)
  - Inverted: lime/green square, black arrow (on lime backgrounds)
  - Large: up to 80px for emphasis on CTA slides
- No border-radius or minimal (2–4px max)

### 2.4 Background Patterns
- **Light backgrounds:** subtle cross-hatch grid (thin gray lines, ~36px spacing)
- **Dark backgrounds:** lime dot grid (radial-gradient, 28px spacing, 12–18% opacity)
- **Lime/gradient backgrounds:** subtle dark dot grid (5–6% opacity)
- **Dark green backgrounds:** lime square grid (perpendicular lines, 40px, 6% opacity)
- **Horizontal lines:** thin repeating lines (12px spacing, 7% opacity) — on dark or light
- Pattern is always **behind all content**, never on top

### 2.4b Background Diversity Rule (CRITICAL for multi-slide content)

**When creating carousels, stories, or any multi-slide content, NEVER use the same background+pattern combo on every slide.** Each slide MUST have a visually distinct background. This is a core brand principle — variety keeps the viewer engaged.

**Available background systems (mix these across slides):**

| # | Background | Pattern | Accents | Best for |
|---|-----------|---------|---------|----------|
| A | Dark #131313 | Lime dot grid | Green/purple radial glow | Cover slides, data slides |
| B | Light #F2F2F2 | Square cross-hatch grid | Black triangle corner, lime left bar | Lists, features, educational |
| C | Dark green #0D1F0D | Lime square grid | Green radial glow bottom | AI/tech slides, feature cards |
| D | Split: dark top + lime diagonal bottom | Horizontal lines (top) + dark dots (on lime) | Diagonal clip-path gradient | Stats, before/after, emphasis |
| E | Lime gradient (full) | Dark dot grid | Purple glow, dark top strip | CTA slides, final slides |
| F | Dark #131313 | Horizontal lines | Lime vertical accent bar left | Quote slides, single-point slides |
| G | White #FFFFFF | Subtle dot pattern (gray) | Lime gradient band at bottom | Clean, minimal slides |

**Carousel distribution rules:**
- For 3–5 slides: use **minimum 3 different** background systems
- For 6–10 slides: use **minimum 4 different** background systems
- **Never** place two identical backgrounds next to each other
- Cover slide (first) and CTA slide (last) should have the most distinct backgrounds
- If the user doesn't specify backgrounds, auto-distribute using this order priority: A → B → C → D → E

**Glow accents add depth — use them:**
- Green radial glow: `radial-gradient(circle, rgba(142,246,72,.1) 0%, transparent 65%)` — position bottom-left or bottom-right
- Purple radial glow: `radial-gradient(circle, rgba(105,70,245,.08) 0%, transparent 60%)` — position top-right or top-left
- Combined: green + purple on opposite corners for rich depth
- At least 2 slides per carousel should have glow accents

### 2.5 Lime Accent Zones
- Lime (#8EF648) appears as:
  - **Gradient bands** at bottom or side of canvas
  - **Text highlight bars** behind key phrases
  - **Tag backgrounds** (rectangular, no rounding)
  - **Separator lines** between content zones
  - **Diagonal splits** dividing content zones (pain→solution layouts)
- Lime gradient direction: typically bottom-up or diagonal (135°–160°)

### 2.6 Headline Font Variants
- **Default:** Satoshi Black — used for most headlines
- **Monospace variant:** Roboto Mono Bold — used for social proof/tech posts, creates a code-like, data-driven feel. Often paired with Roboto Mono tags.
- **Lime keyword highlight:** On dark backgrounds, one key word in headline can be colored lime (#8EF648) for emphasis (e.g., "звітує в **Telegram**?" where Telegram is lime)

---

## 3. Layout Types

BYTE&KITE uses **11 distinct layout types**. Each has specific structural rules. For detailed specifications with ASCII diagrams, see `references/layouts.md`.

### Layout 1: Meme/Collage
**When:** Fun, attention-grabbing posts; "who is X?" type content; listicles with visual items
**Structure:** Light background, large bold headline at top (often in lime block), scattered images with emoji+text labels, casual/chaotic energy with underlying grid
**Key rules:** Images are cutout-style (no frames), labels use emoji prefix, 6–8 visual items in loose grid

### Layout 2: Media + Analysis
**When:** Educational content, case studies, social proof analysis, "why X works" carousels
**Structure:** Large media (image/screenshot) in top ~50%, headline + body text below, social proof element (comment screenshot) on lime bg, slightly rotated (-3° to 5°)
**Key rules:** Media bleeds to edges or has subtle white frame, comment overlays are rotated and placed on lime strips, body text is left-aligned

### Layout 3: Story/Reels Overlay
**When:** Video covers, story posts, Reels thumbnails
**Structure:** Full-bleed photo/video frame, text bar overlay at bottom (lime or white bg), bold headline inside the bar
**Key rules:** Photo fills entire canvas, text bar is ~15–20% of height, text bar can be lime (primary) or white (variant), kite icon in top-right on black triangle

### Layout 4: Dashboard/Product Showcase
**When:** ClickUp features, product demos, "your team still does X?" posts
**Structure:** Bold provocative headline (top 40%), ClickUp UI screenshots below (non-device, raw UI), lime gradient band at bottom
**Key rules:** Screenshots are flat (no device frames), can extend past canvas edges, monospaced font for quoted text, headline uses provocative/question format
**Dark variant:** Black bg with grid pattern, lime-colored key words in headline, white text, lime arrow button. Screenshots placed in bottom half.

### Layout 5: Floating Cards
**When:** Feature comparisons, "one tool replaces X" posts, modern/premium feel
**Structure:** Light bg with grid, headline top, 3D-tilted UI cards floating in lower portion, labels attached to cards, subtle shadows and lime gradient bottom
**Key rules:** Cards have slight rotation (±5°), soft shadows, lime or green borders on some variants; labels are rectangular lime tags; pastel/gradient tints optional
**Variants:**
- **Clean float:** cards with subtle glassmorphism shadows, pastel tints (purple, blue)
- **Framed float:** cards with solid lime/green border frames, no shadow, rectangular tags

### Layout 6: Stats/Numbers
**When:** Case study results, before/after comparisons, achievement highlights
**Structure:** Large numbers (Satoshi Black, 64–120px) with Roboto Mono labels, can be vertical stack or horizontal grid, lime accent dividers
**Key rules:** Numbers are always the largest element, labels are UPPERCASE Roboto Mono, can combine with split layout (stats left, branding right)

### Layout 7: Social Proof Collage
**When:** Showcasing audience reactions, engagement proof, "people love this" slides, comment-driven content
**Structure:** Multiple social media comment screenshots scattered across the canvas on lime strips, mixed with video stills or media thumbnails. Headline + body text in the bottom portion. Comments are rotated at various angles (-5° to 8°).
**Key rules:** Comments always on lime (#8EF648) background strips, each rotated differently, 3–5 comment screenshots per slide, headline is bold and short (2–3 words)

### Layout 8: Brand Cover
**When:** Carousel cover slides, brand-level announcements, first slide of analytical carousels
**Structure:** Full background image (blurred or dimmed), centered white card overlay (~70% width) with brand/product logo + bold headline inside. Subtitle + small arrow at the bottom of the card.
**Key rules:** Background image covers 100% of canvas, white card has slight shadow, headline is short and provocative (UPPERCASE, Satoshi Black), arrow is inline (not separate button)

### Layout 9: Pain Point Collage
**When:** "You're doing it wrong" posts, problem→solution flows, "still using X?" CTA posts, Reddit/forum pain showcases
**Structure:** Top portion filled with scattered "pain" screenshots, lime diagonal split divider in the middle, bottom portion has Roboto Mono headline + ClickUp solution UI screenshot. Creates visual tension between chaos (top) and order (bottom).
**Key rules:** Pain screenshots rotated 2–5°, slightly overlapping. Lime diagonal acts as a dramatic divider (clip-path polygon). Headline in Roboto Mono.

### Layout 10: Blog Article Banner
**When:** Blog post covers, article thumbnails, LinkedIn/Facebook landscape banners, ad creatives
**Format:** Primarily landscape (1200×628 or 1200×720)
**Structure:** Dark background, BYTE&KITE logo + kite icon top-left, row of lime rectangular tags below logo, bold headline left side, 3D illustration/mascot or product screenshot on right side, Roboto Mono subtitle at bottom-left
**Key rules:** Logo always top-left (not top-right), tags row spans width (`/HR`, `/MARKETING`, `/PM` etc.), 3D illustration occupies right 40–50%

### Layout 11: Integration/Connection Map
**When:** Showing how ClickUp connects to other tools, integration showcases, ecosystem diagrams
**Format:** Landscape (1200×628 or wider)
**Structure:** Light bg with dot pattern, app icons in white squares connected by dark gray circuit-like lines, ClickUp icon centered and larger, other tool icons positioned around
**Key rules:** App icons in white rounded-square cards with thin border, connected by angular (not curved) lines, ClickUp icon is the largest/central node, no text on this layout (purely visual)

---

## 3b. 3D Illustration System

BYTE&KITE uses a distinct 3D illustration style for blog covers and banner images:

### Mascot Character
- Green-haired character with lime-green jacket and green VR/tech goggles
- 3D rendered, clean cartoon style
- Often surrounded by glassmorphism bubble/portal effect
- Holds or interacts with product icons (ClickUp, Notion, Trello, Jira)

### 3D Icon Style
- All custom icons are **lime green** (#8EF648 or slightly darker)
- Volumetric/3D rendered with soft shadows
- Icon subjects: gears, clocks, calendars, chains, warning signs, shields, question marks
- Used on: light bg with line pattern, or dark bg with dot pattern

---

## 4. Composition Rules

### 4.1 Visual Hierarchy (top to bottom priority)
1. **Headline** — always the dominant text, Satoshi Bold/Black
2. **Media/Screenshots** — large, commanding presence
3. **Supporting text** — Satoshi Medium, 60% opacity or lighter weight
4. **Tags/Labels** — small, rectangular, UPPERCASE
5. **Navigation** (arrow btn, slide counter) — subtle, consistent position

### 4.2 Text Sizing by Format

| Element      | Square (1080) | Story (1920h) | Landscape (628h) |
|-------------|---------------|---------------|------------------|
| Display HL  | 48–64px       | 52–72px       | 40–52px          |
| Subtitle    | 24–32px       | 28–36px       | 20–28px          |
| Body        | 18–22px       | 20–24px       | 16–20px          |
| Tags        | 12–14px       | 13–15px       | 11–13px          |
| Counter     | 12–14px       | 12–14px       | 11–13px          |

### 4.3 Spacing System
- **Canvas padding:** 40–60px from all edges
- **Between headline and body:** 16–24px
- **Between content sections:** 40–80px
- **Tag gap:** 8–12px between tags
- **Arrow button margin:** 40px from bottom-right corner

### 4.4 Content Zones
Every layout divides the canvas into **2–3 vertical zones**:
- **Header zone** (10–15%): logo, corner accent
- **Content zone** (60–75%): headline, media, body text
- **Action zone** (15–25%): tags, arrow button, gradient accent

### 4.5 Screenshot Placement Rules
- Screenshots are **never in device frames** (no phone/tablet mockups)
- Raw UI screenshots placed directly on canvas
- Can extend past canvas edges (bleed effect)
- Slight rotation (±3–5°) for dynamic feel
- Subtle drop shadow for depth (optional)

---

## 5. Format Adaptation Strategy

When adapting content across formats, DON'T just crop. Follow these principles:

### Square → Story:
- Move screenshot/media to upper portion
- Stack text elements vertically (more vertical space)
- Arrow button stays bottom-right
- Increase headline size slightly

### Square → Landscape:
- Consider side-by-side layout (text left, media right)
- Reduce headline size
- Compress vertical spacing
- Arrow button stays bottom-right
- May need to simplify content (fewer items)

### Multi-version approach:
BYTE&KITE often creates **2–6 layout variations** for the same content, testing:
- Different screenshot placements (top vs bottom, left vs right)
- With/without lime gradient zones
- Monospace vs Satoshi for subheadlines
- Light vs dark background for the same content
- With/without Roboto Mono tags

---

## 6. Content Type → Layout Mapping

| Content Type                    | Primary Layout        | Alternative         |
|--------------------------------|-----------------------|---------------------|
| Fun listicle / "хто такий X?"  | Meme/Collage          | —                   |
| Case study / ad analysis       | Media + Analysis      | Stats/Numbers       |
| Video/Reels cover              | Story Overlay         | —                   |
| ClickUp feature showcase       | Dashboard             | Floating Cards      |
| Tool comparison                | Floating Cards        | Dashboard           |
| Stats / results                | Stats/Numbers         | Dashboard           |
| Engagement / reactions proof   | Social Proof Collage  | Media + Analysis    |
| Carousel cover slide           | Brand Cover           | Dashboard           |
| Problem→solution / "still X?"  | Pain Point Collage    | Dashboard           |
| Blog article cover             | Blog Article Banner   | Brand Cover         |
| Integration/ecosystem visual   | Integration Map       | Floating Cards      |
| Educational carousel slide     | Media + Analysis      | Dashboard           |
| CTA / final slide              | (any with lime bg)    | —                   |

---

## Output Checklist

Before finalizing any creative, verify:

- [ ] Corner accent (black triangle + kite icon) is present
- [ ] Arrow button in bottom-right corner
- [ ] Background pattern matches theme (grid for light, dots for dark)
- [ ] **CAROUSEL: each slide has a DIFFERENT background system (see 2.4b)**
- [ ] **CAROUSEL: no two adjacent slides share the same bg+pattern combo**
- [ ] **CAROUSEL: at least 2 slides use glow accents for depth**
- [ ] Text hierarchy is clear (headline > subtitle > body > tags)
- [ ] Screenshots are frameless (no device mockups)
- [ ] Lime accent is present (gradient, tags, highlights, or separators)
- [ ] Canvas padding is consistent (40–60px)
- [ ] Layout matches one of the 11 defined types
- [ ] Format-specific sizing is applied (not just scaled)
- [ ] Content is in Ukrainian with English technical terms

---

*Part of the Byte&Kite Skills Collection*
