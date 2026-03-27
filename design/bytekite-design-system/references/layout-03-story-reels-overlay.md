# Layout 3: Story/Reels Overlay

**Reference files:** `assets/ref_14.png`, `assets/ref_13.png`

## Description
Full-bleed photo or video frame with a bold text bar overlay. Designed for story/reels covers and vertical video thumbnails. Minimal elements — the photo IS the design.

## Structure — Story (1080×1920) [Primary format]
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

## Key Specifications
- **Photo:** fills entire 1080×1920 canvas (object-fit: cover)
- **Corner accent:** black triangle top-right with dot pattern inside, kite icon (white)
- **White diagonal accent:** a subtle white triangle/shape at top creates contrast between photo and corner
- **Text bar:** positioned at bottom 20–30% area
  - **Lime variant:** lime (#8EF648) bg, black text — bolder, more branded
  - **White variant:** white bg, black text — cleaner, more neutral
  - **Green-glow variant:** lime bg with subtle green glow/shadow beneath
- **Text:** Satoshi Black, 32–44px, centered or left-aligned within bar
- **Bar shape:** rectangular, full-width or 90% width with slight margins

## Variants (observed)
1. **Lime bar + shadow:** lime bg with subtle green shadow, text is black Satoshi Black
2. **White bar:** white bg, same text style, cleaner feel
3. **Lime bar + green edge glow:** lime bg with green color bleeding into photo area from left edge

## Adaptation — Square (1080×1080)
- Photo fills canvas, text bar at bottom
- Bar takes ~20% of height
- Corner accent scaled down proportionally
