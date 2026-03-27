# Layout 2: Media + Analysis

**Reference files:** `assets/ref_08.png`, `assets/ref_10.png`

## Description
Educational/analytical slides that combine a large media element (screenshot, photo, video still) with explanatory text. Often includes social proof elements (comment screenshots) overlaid on lime backgrounds. The core pattern is: **show something → explain it**.

## Structure — Square (1080×1080)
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

## Key Specifications
- **Background:** light with grid pattern
- **Media zone:** top 45–55% of canvas, image can bleed to edges
- **Social proof overlay:** comment screenshot on lime (#8EF648) background strip, rotated -3° to 5°, positioned overlapping media zone and text zone
- **Headline:** Satoshi Black 36–48px, left-aligned, black
- **Body text:** Satoshi Medium 18–22px, darker text for main point, lighter for secondary
- **Bold words within body:** used for emphasis (key terms bolded)
- **Text alignment:** always left-aligned, max-width ~75% of canvas

## Social Proof Overlay Pattern
This is a signature BYTE&KITE element:
- Screenshot of an Instagram/social media comment
- Placed on a lime (#8EF648) rectangular strip
- Strip is rotated slightly (-3° to 5°) for dynamic energy
- Shadow: subtle, 4–8px blur
- Position: overlapping the boundary between media and text zones

## Adaptation — Story (1080×1920)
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
