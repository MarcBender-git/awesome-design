# MiniMax — DESIGN.md

**URL:** https://minimax.io
**Category:** AI & ML Platforms
**Tagline:** A world-leading general AI technology company
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Futuristic, vibrant, and maximalist in the good way. MiniMax feels like a
CES booth rendered at 144fps: gradient meshes in cyan and violet, numbered
stat cards with "NEW" badges, dense modular grids stacking model cards
across TEXT / SPEECH / VIDEO / MUSIC categories. Where Western AI sites pull
toward minimalism, MiniMax turns the saturation up. Confident, techno-
optimistic, and unashamedly international.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FFFFFF      | Page background                         |
| --surface-secondary   | #F5F7FA      | Secondary light sections                |
| --surface-inverse     | #0A0E1C      | Dark hero + showcase sections           |
| --text-primary        | #0A0E1C      | Body text                               |
| --text-secondary      | #5A6378      | Supporting copy                         |
| --text-on-dark        | #FFFFFF      | Text on dark surfaces                   |
| --accent-primary      | #2E5BFF      | Electric blue CTA (inferred)            |
| --accent-secondary    | #00D4FF      | Cyan gradient stop (inferred)           |
| --accent-tertiary     | #8E5CFF      | Violet gradient stop (inferred)         |
| --border-subtle       | #E8ECF2      | Card borders                            |

## 3. Typography Rules
**Font families**
- Display / Headings: Space Grotesk or PingFang SC (CJK-ready) — next/font/google
- Body: Inter or PingFang SC — next/font/google
- Mono: JetBrains Mono (inferred)

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking   |
| ----- | ------------- | ------- | ----------- | ------ | ---------- |
| H1    | Space Grotesk | 56–72px | 1.1         | 700    | -0.02em    |
| H2    | Space Grotesk | 36–44px | 1.15        | 700    | -0.015em   |
| H3    | Space Grotesk | 22–26px | 1.3         | 600    | -0.01em    |
| Body  | Inter         | 16–18px | 1.6         | 400    | normal     |
| Small | Inter         | 13–14px | 1.5         | 500    | 0.02em     |

## 4. Component Stylings
- **Primary button**: 44px height, 22px radius (pill), 16/24px padding, Inter 600, electric blue (#2E5BFF) → violet (#8E5CFF) gradient fill, white text. Hover brightens gradient by 10%.
- **Secondary button**: Same pill shape, 1px #E8ECF2 border, transparent fill, dark text.
- **Card**: White background, 16px radius, 1px #E8ECF2 border, `0 4px 24px rgba(10,14,28,0.06)` shadow, 24–32px padding.
- **Stat card**: Larger radius (20px), gradient border (1px conic blue→violet), white fill, giant number (72px Space Grotesk 700) + small label.
- **Category badge**: 6px radius, 4/10px padding, uppercase Inter 600 11px tracked 0.08em, pastel fill (blue/cyan/violet/pink).
- **Navigation**: 64px height sticky, white with 1px bottom border on scroll. Dropdown mega-menu with category columns.

## 5. Layout Principles
- Grid: 1440px max container, 12 columns, 24px gutter.
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96).
- Whitespace philosophy: dense. Cards pack tight; the vibrancy fills the air, not the margin.
- Section rhythm: gradient hero → 3-col feature grid → numbered stat band → model category grid (4 cols) → dark CTA. Frequent rhythm changes, lots of visual variety.

## 6. Depth & Elevation
Shadow + gradient border combined:
- L0: page surface
- L1: card `0 4px 24px rgba(10,14,28,0.06)` — warm, soft shadow
- L2: featured card adds a 1px gradient border (conic blue→violet)
- L3: modal `0 32px 64px rgba(10,14,28,0.2)` + scrim
Gradients replace shadow as the hero depth cue.

## 7. Do's and Don'ts
**Do**
- Use the blue→violet gradient as the brand's emotional heartbeat.
- Show numbers big — 0+ countries, 0M+ users, giant stat cards.
- Badge new model releases with "NEW" tags.
- Mix English and CJK typography gracefully (use PingFang SC fallback).
- Keep cards rounded softly at 16px; nothing here is sharp-edged.

**Don't**
- Don't go monochrome — the vibrancy is the brand.
- Don't use serif display fonts; the mood is geometric sans.
- Don't shrink H1 below 56px on desktop; the site leans large.
- Don't strip the gradient from the primary CTA.
- Don't use shadow-heavy cards alongside gradient borders — pick one.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1440px.
- Touch targets: 44px minimum.
- Mobile nav: Full-screen overlay, dark background (#0A0E1C), categorized links; close X top-right. CTA gradient pill pinned at bottom.
- Content collapse: 4-col model grid → 2-col at 768px → 1-col at 480px. Stat cards stack vertically on mobile.

## 9. Agent Prompt Guide

**Build me a hero section that looks like MiniMax's**
> Background linear-gradient from #0A0E1C (top-left) to #2E5BFF (bottom-
> right) with a radial #8E5CFF glow in upper-left at 40% opacity. Headline
> in Space Grotesk 72px weight 700 line-height 1.1 color #FFFFFF. Subhead
> in Inter 20px weight 400 color rgba(255,255,255,0.75). Two CTAs: primary
> is blue→violet gradient pill (44px / 22px radius); secondary is ghost
> with 1px rgba(255,255,255,0.3) border. Add a "NEW" pastel pill badge
> above the H1.

**Build me a stat card row like MiniMax's**
> 3 cards side-by-side, white fill, 20px radius, 1px conic-gradient border
> (blue→violet→cyan). Giant number in Space Grotesk 72px 700, "+" sign
> smaller. Label below in Inter 14px 500 uppercase tracked 0.06em color
> #5A6378.

**Build me a model category grid like MiniMax's**
> 4-column grid of cards (2-col at 768px). Each card: white fill, 16px
> radius, category badge top-left (uppercase 11px tracked, pastel blue/
> cyan/violet/pink fills), model name in Space Grotesk 24px 600, one-line
> description in Inter 14px #5A6378. Hover lifts card by 4px with shadow
> growing to `0 12px 32px rgba(10,14,28,0.1)`.
