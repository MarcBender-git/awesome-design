# Turbo — DESIGN.md

**URL:** https://turborepo.com
**Category:** Developer Tools
**Tagline:** Make ship happen
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Post-Vercel dark with magenta signature. Turborepo's site (rebranded
after its move from turbo.build) carries obvious Vercel genetic code —
dark near-black canvas, Geist-family typography, disciplined whitespace —
but distinguishes itself with a hot magenta-red (#FF1E56, inferred) used
for the Turbo "swirl" logo and primary CTAs. The hero features a 3D
rotating Turbo mark and a prominent compute-hours-saved statistic
("9,001,168 hours saved") rendered at headline scale. The voice is
terse, confident, and engineer-direct ("Make ship happen"). Build tooling
meets rocket-fuel marketing.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #0A0A0A      | Near-black page canvas                  |
| --surface-secondary   | #111111      | Secondary dark sections                 |
| --surface-elevated    | #1A1A1A      | Cards, panels                           |
| --surface-light       | #FFFFFF      | Docs / light pricing                    |
| --text-primary        | #FAFAFA      | Body text on dark                       |
| --text-secondary      | #888888      | Supporting copy                         |
| --text-on-light       | #0A0A0A      | Text on light                           |
| --accent-primary      | #FF1E56      | Turbo magenta-red (inferred)            |
| --accent-hover        | #E01144      | Hover deeper magenta                    |
| --accent-gradient-a   | #FF1E56      | Gradient stop A                         |
| --accent-gradient-b   | #9B1EFF      | Gradient stop B (violet)                |
| --border-subtle       | #262626      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Geist Sans — self-host (inherited from Vercel family)
- Body: Geist Sans
- Mono: Geist Mono — for CLI commands and JSON turbo.json snippets

**Hierarchy**
| Level | Font       | Size    | Line-height | Weight | Tracking  |
| ----- | ---------- | ------- | ----------- | ------ | --------- |
| H1    | Geist Sans | 64–96px | 1.0         | 600    | -0.04em   |
| H2    | Geist Sans | 36–48px | 1.05        | 600    | -0.03em   |
| H3    | Geist Sans | 20–24px | 1.25        | 500    | -0.015em  |
| Body  | Geist Sans | 15–17px | 1.5         | 400    | -0.01em   |
| Mono  | Geist Mono | 13–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 40px height, 8px radius, 0/16px padding, Geist 500, magenta (#FF1E56) fill, white text. Hover deepens to #E01144.
- **Secondary button**: Same dimensions, transparent fill, 1px #262626 border, white text. Hover: border brightens to #FF1E56 at 50%.
- **Card**: #1A1A1A fill, 10px radius, 1px #262626 border, zero shadow, 24–32px padding. Hover: border becomes magenta at 40% opacity.
- **Install card (hero)**: #000000 fill, 8px radius, 1px #262626 border, 16/20px padding, Geist Mono 14px "$ npm i turbo". Ghost copy button right-aligned.
- **Stat display (hero)**: Huge Geist 128–192px number in white with magenta "swirl" dot, label Geist Mono 12px uppercase tracked 0.1em in #888.
- **Navigation**: 56px height, sticky, transparent backdrop blur. Turbo swirl logo left, slim Geist 14px links, magenta "Start building" CTA right.

## 5. Layout Principles
- Grid: 1200px max container, 12 columns, 32px gutter.
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: aggressive. Vercel-family minimalism plus one bright magenta color for energy.
- Section rhythm: 3D-swirl hero → compute-hours stat band → remote caching diagram → customer logos → JSON config examples → CTA band.

## 6. Depth & Elevation
Border-and-glow on dark:
- L0: page (#0A0A0A)
- L1: card (#1A1A1A + 1px #262626 border)
- L2: hovered — border magenta at 40%, subtle `0 0 32px rgba(255,30,86,0.12)` glow
- L3: modal `0 24px 64px rgba(0,0,0,0.7)` + scrim
The magenta glow on hover is the brand signature; nothing else on the page glows.

## 7. Do's and Don'ts
**Do**
- Use the magenta-red (#FF1E56) sparingly — one CTA, the swirl logo, hover states only.
- Render the Turbo swirl as a rotating 3D mark in the hero.
- Show compute-hours-saved (or a similar headline stat) at 128px+.
- Keep the layout Vercel-disciplined: pure black, 1px borders, aggressive whitespace.
- Use Geist Sans + Geist Mono — inherit the Vercel type system.

**Don't**
- Don't use blue accents — the brand is magenta now, not Vercel-blue-adjacent.
- Don't over-animate the swirl — one slow 8s rotation is enough.
- Don't use multiple accent colors — magenta is the only one.
- Don't use Inter as a substitute — Geist is the brand's type system.
- Don't soften the canvas to #111 — pure #0A0A0A is the correct black.

## 8. Responsive Behavior
- Breakpoints: 640, 960, 1200px.
- Touch targets: 40px minimum.
- Mobile nav: Fullscreen overlay, #0A0A0A fill, stacked Geist 18px links, magenta CTA pill at bottom.
- Content collapse: 3D swirl scales from 600px → 300px; stat number 192px → 80px; feature cards 3-col → 1-col at 640px.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Turbo's**
> Background #0A0A0A. Centered layout, max-width 1200px, 128px top
> padding. Animated 3D Turbo swirl SVG (magenta #FF1E56 primary,
> violet #9B1EFF secondary) rotating 8s linear infinite, top of
> viewport. Below: H1 in Geist Sans 96px weight 600 line-height 1.0
> color #FAFAFA tracking -0.04em "Make ship happen". Subhead Geist
> 18px color #888 max-width 520px. Primary CTA: magenta (#FF1E56)
> fill, white text, 40px 8px radius "Start building". Secondary
> ghost with #262626 border.

**Build me a compute-hours stat band**
> Full-width section, #0A0A0A, 96px vertical padding, centered. Huge
> number in Geist Sans 160px weight 600 color #FAFAFA "9,001,168".
> Small magenta swirl dot (#FF1E56, 16px) inline after number. Below:
> label Geist Mono 12px uppercase tracked 0.1em color #888 "HOURS OF
> COMPUTE SAVED ACROSS ALL BUILDS". Subtext Geist 15px color #888
> "Remote caching shared across teams".

**Build me a turbo.json config card**
> Card: #000 fill, 10px radius, 1px #262626 border, 20/24px padding.
> Geist Mono 13px color #FAFAFA showing a JSON object with keys
> highlighted in violet (#9B1EFF), strings in magenta (#FF1E56),
> comments in #888. File label top-left "turbo.json" in Geist 13px
> color #888. Ghost copy button top-right.
