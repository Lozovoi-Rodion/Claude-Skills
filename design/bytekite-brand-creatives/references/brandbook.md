# BYTE&KITE — Full Brand Specifications

## Table of Contents
1. Brand Identity
2. Logo
3. Typography
4. Colors
5. Patterns
6. Illustration & UI Rules
7. Social Media

---

## 1. Brand Identity

**Company**: BYTE&KITE — ClickUp and AI implementation partner.
**Tagline**: "Leading for a BYTE&KITE" (always displayed in Satoshi Medium).
**Mission**: Byte&Kite implements ClickUp and agentic workflows to help teams do more with less manual work.
**Certifications**: ClickUp Certified, Make Partner, AI-Native Team.

**Brand Concept**: Byte and Kite are two contrasting yet complementary concepts:
- **Byte** = technicality, structure, precision, detail — the world of modules, cells, pixels, and granular systematicity.
- **Kite** = lightness, creativity, movement, character — air that enlivens the system and adds freedom.
- The logo is a **pixelated kite**: the kite shape conveys creative energy, while pixelated structure conveys the technological nature.

---

## 2. Logo

### Structure
- Main logo = wordmark ("BYTE&KITE") + icon (pixelated kite).
- The icon can be used separately from the wordmark in compact spaces.
- Proportions follow an 8x/32x grid system.

### Minimum Size
- **29px** is the minimum height for the full logo.

### Placement
- Logo goes in the top-left or top-right corner of layouts.
- On dark backgrounds: use white/lime reversed version.
- On light backgrounds: use black version.

### Logo Don'ts
- Don't add drop shadow
- Don't replace with an outline version
- Don't rotate the logo
- Don't place on a non-contrasting background
- Don't add gradients to the logo
- Don't change letter spacing

### Logo Variants
- **Black on light** — default
- **White on dark** — reversed
- **Lime (#8EF648) on dark** — accent reversed
- **Icon only** — for compact spaces (favicons, avatars)
- **Icon in black square** — app icon variant

---

## 3. Typography

### Typefaces
- **Satoshi** — primary typeface for all text (headings, body, labels).
- **Roboto Mono** — secondary, used for labels and code-like elements.

### Type Hierarchy
| Level   | Usage                  | Font          | Size        | Weight      |
|---------|------------------------|---------------|-------------|-------------|
| Display | Headlines              | Satoshi       | 72–80px     | Bold/Black  |
| H1      | Section titles         | Satoshi       | 48–72px     | Bold/Black  |
| H2      | Subsection headings    | Satoshi       | 24–48px     | Bold/Black  |
| Body    | Body text              | Satoshi       | 16–24px     | Medium      |
| Labels  | Label text, tags       | Satoshi       | 14–16px     | Regular     |
| Mono    | Labels, code, metadata | Roboto Mono   | 14–16px     | Regular     |

### Typography Rules
- **Don't use Italic** — never, in any context.
- Display and Headlines: always Bold or Black weight.
- Body text: always Medium weight.
- Labels: always UPPERCASE, Regular weight.
- Labels can use either Satoshi or Roboto Mono.

### Font Loading (for web/HTML artifacts)
```html
<link href="https://api.fontshare.com/v2/css?f[]=satoshi@400,500,700,900&display=swap" rel="stylesheet">
<link href="https://fonts.googleapis.com/css2?family=Roboto+Mono:wght@400;500&display=swap" rel="stylesheet">
```

CSS variables:
```css
--font-primary: 'Satoshi', sans-serif;
--font-mono: 'Roboto Mono', monospace;
```

---

## 4. Colors

### Primary Palette
| Name  | HEX      | RGB             | Usage                              |
|-------|----------|-----------------|------------------------------------|
| White | #FFFFFF  | 255, 255, 255   | Backgrounds, text on dark          |
| Lime  | #8EF648  | 142, 246, 72    | Primary accent, CTAs, highlights   |
| Black | #131313  | 19, 19, 19      | Text, dark backgrounds             |

### Secondary Palette
| Name   | HEX      | RGB             | Usage                              |
|--------|----------|-----------------|------------------------------------|
| Yellow | #E5FE00  | 229, 254, 0     | Alternate accent                   |
| Purple | #6946F5  | 105, 70, 245    | Alternate accent                   |

### Color Usage Rules
- Primary palette (White, Lime, Black) covers 90%+ of all designs.
- Lime is the hero accent — use it for CTAs, highlights, tags, and key visual moments.
- Secondary colors (Yellow, Purple) are for variety and emphasis, not dominant usage.
- Always maintain high contrast between text and background.
- Light theme: White/light gray backgrounds (#F2F2F2 approx) + Black text + Lime accents.
- Dark theme: Black (#131313) backgrounds + White text + Lime accents + green dot pattern.

### CSS Variables
```css
--color-white: #FFFFFF;
--color-lime: #8EF648;
--color-black: #131313;
--color-yellow: #E5FE00;
--color-purple: #6946F5;
--color-gray-light: #E5E5E5;
--color-gray: #999999;
```

---

## 5. Patterns

The brand uses four signature patterns as background textures:

1. **Dots** — grid of small circles, evenly spaced. Used on dark backgrounds with lime/green dots.
2. **Lines** — thin horizontal lines. Used on light backgrounds.
3. **Gradient** — smooth lime-to-green gradient fills. Used for accent blocks.
4. **Square** — grid of thin perpendicular lines forming squares. Used on light backgrounds.

### Pattern Usage
- Dots pattern on dark (#131313) backgrounds is the most iconic brand element — seen throughout the brandbook and social media.
- Light backgrounds often use subtle Lines or Square patterns.
- Gradient is used for large accent areas (hero blocks, section dividers).

---

## 6. Illustration & UI Rules

### Do's
- Use near-3D shapes (clean, geometric, slightly volumetric).
- Use non-device mockups (browser windows, app screenshots without phone frames).
- Use slight rounding or no rounding on corners.
- Use rectangular chips/labels (not pill-shaped).
- Use square buttons (not circular).

### Don'ts
- Don't use glass effects or organic blob shapes.
- Don't use device mockups (phones, tablets).
- Don't use strong/heavy border-radius rounding.
- Don't use round/pill-shaped chips or labels.
- Don't use circular buttons.

### Iconography Style
- Filled icons (not outlined).
- Lime green color (#8EF648) or gradient from green to lighter green.
- Geometric, slightly rounded, consistent weight.

---

## 7. Social Media Creatives

### Layout Patterns (observed from brandbook examples)

**Dark Theme Card:**
- Background: #131313 with dot pattern
- Lime accent bars or labels
- Bold Satoshi headline
- Roboto Mono for tags/labels in UPPERCASE
- BYTE&KITE logo (icon) in top-right corner
- Square arrow button (→) in bottom-right

**Light Theme Card:**
- Background: light gray with subtle grid/line pattern
- Black text
- Lime accent labels/tags
- Same logo placement and button style

**Split Layout:**
- Left side: data/stats with large numbers
- Right side: branding (logo + partner logos)
- Divider line between sections

### Common Elements
- Tags appear as rectangular lime chips with black text: `/CLICKUP`, `/AI`
- Statistics displayed as large bold numbers with Roboto Mono labels underneath
- Arrow buttons: black square with lime or white arrow (→)
- Logo icon (pixelated kite) placed in corners as a watermark

### Content Types (Ukrainian-language brand)
- Case studies with stats
- Educational posts (ClickUp tips, fails)
- Rebrand announcements
- Partner collaborations (co-branded layouts)
- Provocative/attention-grabbing posts with contrast and meta-humor
