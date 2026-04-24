# Liveblocks — DESIGN.md

**URL:** https://liveblocks.io
**Category:** SaaS & Productivity
**Tagline:** Ready-made collaboration features
**Last extracted:** 2026-04-24

## 1. Visual Theme & Atmosphere
Presence-as-hero. Liveblocks' entire brand is real-time collaboration, and
the site proves it: colorful cursors and avatar pills scatter across the
viewport, moving subtly as if actual users were browsing alongside you.
The canvas is clean white, the product demos are embedded live, and a
dot-grid backdrop anchors the hero. The mood is "technical infra that
feels human." Bright, confident, playful. Orange accent, multicolored
cursor palette. Proof-by-demo: the marketing page IS the product demo.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FFFFFF      | White canvas                            |
| --surface-secondary   | #F9F9F9      | Subtle sectional bands                  |
| --surface-dark        | #111111      | Dark sections (code, pricing toggle)    |
| --surface-elevated    | #FFFFFF      | Cards                                   |
| --text-primary        | #111111      | Body text                               |
| --text-secondary      | #555555      | Supporting copy                         |
| --text-on-dark        | #FAFAFA      | Body on dark                            |
| --accent-primary      | #FF4F00      | Signature Liveblocks orange             |
| --cursor-pink         | #FF5C8D      | Live-cursor palette stop 1              |
| --cursor-teal         | #00C4A7      | Live-cursor palette stop 2              |
| --cursor-yellow       | #F5D000      | Live-cursor palette stop 3              |
| --cursor-purple       | #8B5CF6      | Live-cursor palette stop 4              |
| --border-subtle       | #E8E8E8      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Inter Display — next/font/google (variable)
- Body: Inter — next/font/google
- Mono: JetBrains Mono — for code snippets

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking  |
| ----- | ------------- | ------- | ----------- | ------ | --------- |
| H1    | Inter Display | 56–84px | 1.05        | 700    | -0.035em  |
| H2    | Inter Display | 32–48px | 1.1         | 700    | -0.03em   |
| H3    | Inter Display | 20–24px | 1.3         | 600    | -0.015em  |
| Body  | Inter         | 15–17px | 1.55        | 400    | -0.005em  |
| Mono  | JetBrains M.  | 13–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 44px height, 8px radius, 0/20px padding, Inter 600 14px, `#111111` fill, white text. Hover: `#000`. Subtle `0 1px 2px rgba(0,0,0,0.04)` shadow.
- **Secondary button**: 44px height, white fill, 1px `#E8E8E8` border, `#111111` text.
- **Cursor pill**: 24px height, 12px radius-full (pill), 4/10px padding, Inter 600 12px, fills from cursor palette (pink/teal/yellow/purple), white text, with a pointer cursor SVG glyph in same color positioned at the top-left corner, slight drop shadow `0 2px 4px rgba(0,0,0,0.1)`.
- **Avatar stack**: 32px circular avatars with 2px white ring, overlap -8px per avatar, tooltip on hover showing name.
- **Feature card**: white fill, 14px radius, 1px `#E8E8E8` border, `0 1px 2px rgba(0,0,0,0.03)` shadow, 32px padding.
- **Dot-grid backdrop**: 24px grid, 1px dots at `rgba(0,0,0,0.06)` — under hero only.
- **Navigation**: 72px height, sticky, white `rgba(255,255,255,0.8)` backdrop blur. Inter 500 14px nav links, right: "Sign in" ghost + orange `#FF4F00` "Sign up" pill.

## 5. Layout Principles
- Grid: 1280px max container, 12 columns, 32px gutter.
- Spacing scale: 4px base (4, 8, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: airy with moments of density — section headers breathe; feature grids cluster tightly.
- Section rhythm: hero with live-cursor animation over dot grid → product demo (embedded live editor with real cursors) → feature grid (presence, comments, threads, broadcast) → customer logos → code API section → pricing → CTA.

## 6. Depth & Elevation
Light shadow system; presence uses color, not depth:
- L0: page (white)
- L1: card (1px border + `0 1px 2px rgba(0,0,0,0.03)`)
- L2: hovered `0 8px 16px rgba(0,0,0,0.06)`
- L3: modal `0 32px 64px rgba(0,0,0,0.12)`
Cursor pills have their own tiny shadow (`0 2px 4px`) to feel "above" the page.

## 7. Do's and Don'ts
**Do**
- Scatter 3–5 live-looking cursor pills across the hero, each in a different palette color, with small idle-drift animation.
- Use the orange `#FF4F00` sparingly — primary CTA and logo only.
- Include a dot-grid backdrop under the hero; remove elsewhere.
- Use avatar stacks to represent "team" or "presence" in feature descriptions.
- Keep copy calm and technical; cursors provide the personality.

**Don't**
- Don't use cursor colors as primary CTAs — they're for presence only.
- Don't overload the hero with cursor pills — 3-5 max, or it looks chaotic.
- Don't replace the orange CTA with a blue or green — it's brand.
- Don't use gradient backgrounds — the dot grid is the texture.
- Don't center-align the hero too strongly; lean left-aligned editorial.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280px.
- Touch targets: 44px minimum.
- Mobile nav: sheet from right, white fill, stacked Inter 500 18px links, orange `#FF4F00` CTA pill at bottom.
- Content collapse: cursor pills reduce to 2 on mobile; dot grid dims to 60%; 3-col feature grid stacks; avatar stacks compress.

## 9. Agent Prompt Guide

**Build me a hero that looks like Liveblocks'**
> Background white with a subtle 24px dot-grid backdrop at
> `rgba(0,0,0,0.06)`. Container max-width 1280px centered. H1 Inter
> Display 80px weight 700 line-height 1.05 color `#111111` tracking
> -0.035em. Subhead Inter 18px color `#555555` max-width 540px.
> Primary CTA `#111111` fill white text 44px 8px radius. Secondary:
> white fill 1px `#E8E8E8` border. Scatter 4 cursor pills across the
> hero area (absolute positioned, varied z-index): each is a 24px
> pill in cursor palette color with a pointer glyph and a name
> ("Alex", "Priya", "Jamie", "Sam"). Apply a subtle idle-drift
> animation (2-4px translate, 6s ease-in-out infinite alternate).

**Build me a feature band for Liveblocks**
> Full-width white. H2 Inter Display 44px weight 700 `#111` "Build
> it in hours, not months". 4-col icon-label grid at 1280px, 32px
> gutter. Each tile: transparent fill, 24px padding. Icon 28px
> monochrome `#111`. H3 Inter Display 20px `#111`. Body Inter 15px
> `#555` max 44ch.

**Build me a collaboration demo card**
> White fill, 14px radius, 1px `#E8E8E8` border, zero padding top,
> 24px side padding, 20px bottom. Mock editor content inside —
> text block with 2–3 live-cursor pills hovering near different
> words. Avatar stack of 4 faces top-right (2px white ring,
> overlapping). Label bottom-left "5 editing now" in Inter 500 13px
> color `#555`.
