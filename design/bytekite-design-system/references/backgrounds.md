# Background Systems & Common CSS Patterns

## Background Systems for Carousels (CRITICAL)

When generating multi-slide content, **each slide MUST use a different background**.
Below are the 7 ready-to-use background systems with full CSS. Pick a different one for each slide.

---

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

---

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

---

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

---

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

---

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

---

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

---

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

---

## Quick-pick table for 5-slide carousels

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
