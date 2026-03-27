# Layout 1: Meme/Collage

**Reference files:** `assets/ref_06.png`

## Description
A playful, attention-grabbing layout with scattered cutout images and emoji-labeled text. Used for listicles, "who is X?" posts, and fun educational content. The energy is intentionally casual but built on an underlying grid.

## Structure — Square (1080×1080)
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

## Key Specifications
- **Background:** light (#F2F2F2 or white) with subtle grid pattern
- **Headline:** 2 lines — first line inside lime (#8EF648) rectangular block, second line plain black
- **Headline font:** Satoshi Black, 48–56px
- **Images:** cutout PNGs (no background), ~180–220px each, scattered in loose 3-column grid
- **Labels:** emoji prefix + Satoshi Bold 18–22px, positioned below/beside each image
- **Spacing:** images loosely placed with 20–40px gaps, not pixel-perfect aligned
- **Corner accent:** black triangle top-right with white kite icon

## Adaptation — Story (1080×1920)
- Same layout but with more vertical spacing between rows
- Can fit 3–4 rows of images instead of 2–3
- Headline area gets more breathing room at top
- Arrow button at bottom-right with more bottom margin

## Adaptation — Landscape (1200×628)
- Headline left side, images in 2 rows on the right
- Or: headline top strip, images in single wide row below
- Reduce to 4–5 images max (less horizontal space per item)
