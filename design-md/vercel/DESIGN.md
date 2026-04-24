# Vercel — DESIGN.md

**URL:** https://vercel.com
**Category:** Infrastructure & Observability
**Tagline:** Your complete platform for the web
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Pure minimalism, Geist-everything. Vercel's site is the reference point for
"modern-minimal dev infra" — pure white canvas (or inverted pure black in
dark mode), near-invisible borders, and a type system built around their
own Geist Sans + Geist Mono typefaces. The signature motif is the black
triangle logo rendered at headline scale; beyond that, Vercel leaves
surfaces clean and lets whitespace do the work. The mood is "we ship more
than you do, and we don't need decoration to prove it." Animations are
SVG-flat with subtle on-scroll reveals — never decorative, always
functional.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FFFFFF      | Page background (day)                   |
| --surface-dark        | #000000      | Page background (dark mode)             |
| --surface-secondary   | #FAFAFA      | Secondary light sections                |
| --surface-elevated    | #0A0A0A      | Cards on dark                           |
| --text-primary        | #000000      | Body text (day)                         |
| --text-secondary      | #666666      | Supporting copy                         |
| --text-on-dark        | #FFFFFF      | Text on dark                            |
| --accent-legacy-blue  | #0070F3      | Retired legacy Vercel blue (rare)       |
| --border-subtle       | #EAEAEA      | Dividers, card borders (day)            |
| --border-dark         | #333333      | Dividers on dark                        |

## 3. Typography Rules
**Font families**
- Display / Headings: Geist Sans — self-host (Vercel's proprietary)
- Body: Geist Sans
- Mono: Geist Mono — for code and identifiers

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking  |
| ----- | ------------- | ------- | ----------- | ------ | --------- |
| H1    | Geist Sans    | 56–96px | 1.0         | 600    | -0.04em   |
| H2    | Geist Sans    | 36–48px | 1.05        | 600    | -0.03em   |
| H3    | Geist Sans    | 20–24px | 1.25        | 500    | -0.015em  |
| Body  | Geist Sans    | 15–17px | 1.5         | 400    | -0.011em  |
| Mono  | Geist Mono    | 13–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 40px height, 8px radius, 0/16px padding, Geist Sans 500, black (#000) fill, white text. Hover inverts — white fill, black text, 1px black border.
- **Secondary button**: Same height, white fill, 1px #EAEAEA border, black text. Hover: fill darkens to #FAFAFA.
- **Pill announce (hero)**: 40px height, 20px radius, gradient outline border (linear-gradient black→gray), Geist Sans 14px for marquee messages ("Next.js 16 is here →"). Hover: border brightens.
- **Card**: White fill, 8px radius, 1px #EAEAEA border, zero shadow, 24–32px padding. Hover: border deepens to #999.
- **Code block**: Black (#000) fill, 8px radius, Geist Mono 13px white text, 16px padding, traffic-light dots top-left, ghost copy button top-right.
- **Navigation**: 64px height, sticky, transparent until scroll then white backdrop blur. Triangle logo left, slim Geist Sans 14px links, black "Sign Up" pill right.

## 5. Layout Principles
- Grid: 1200px max container, 12 columns, 32px gutter (wider than typical).
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: aggressive. Vercel leaves more empty space than any peer; sections breathe.
- Section rhythm: minimal hero with pill announce → product modules with SVG illustrations → customer logo wall → developer quotes → CTA. Illustrations are flat vector with subtle on-scroll animation.

## 6. Depth & Elevation
Nearly flat, borders-only:
- L0: page (#FFFFFF)
- L1: card (1px #EAEAEA border)
- L2: hovered — border deepens to #999
- L3: modal `0 24px 64px rgba(0,0,0,0.15)` + scrim
Vercel is more committed to flatness than any other site in this collection. Shadows are almost absent — 1px borders are the depth language.

## 7. Do's and Don'ts
**Do**
- Use Geist Sans and Geist Mono — no substitutes; they're free via next/font.
- Keep the canvas pure white (#FFFFFF) or pure black (#000000) — no off-whites.
- Render the triangle logo at hero scale in at least one section.
- Use aggressive negative tracking on display type (-0.04em at H1).
- Let whitespace carry the layout; resist decoration.

**Don't**
- Don't use Inter or Helvetica — Geist is the brand's voice.
- Don't add shadows to cards; 1px borders are the depth system.
- Don't tint the canvas — no off-whites like #FAFAFA as primary.
- Don't use legacy Vercel blue (#0070F3) liberally; it's retired from the current marketing homepage.
- Don't crowd the hero; one H1 + one subhead + one pill announce is plenty.

## 8. Responsive Behavior
- Breakpoints: 640, 960, 1200px.
- Touch targets: 40px minimum.
- Mobile nav: Fullscreen overlay, white fill, stacked Geist Sans 18px links, black CTA pill at bottom.
- Content collapse: Hero H1 scales from 96px → 48px; 3-col feature grids stack to 1-col at 640px; code blocks scroll horizontally.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Vercel's**
> Background #FFFFFF. Centered layout, max-width 1200px, 128px top
> padding. Above the H1: a pill announcement — 40px height, 20px
> radius, 1px gradient border (black→gray), Geist Sans 14px "Next.js
> 16 is here →", hover brightens the border. H1 in Geist Sans 96px
> weight 600 line-height 1.0 color #000000 tracking -0.04em. Subhead
> in Geist Sans 18px color #666666 max-width 560px. Primary CTA:
> black fill, white text, 40px height, 8px radius, "Start Deploying".
> Secondary: ghost "Get a Demo".

**Build me a feature card like Vercel's**
> 3-column grid at 1200px, 32px gap. Each card: white fill, 8px
> radius, 1px #EAEAEA border, 32px padding, zero shadow. Flat vector
> SVG illustration top (2-color, geometric, subtle on-hover animation).
> Eyebrow label Geist Mono 12px uppercase tracked 0.1em color #666666.
> H3 Geist Sans 22px 500 color #000000 tracking -0.015em. Body Geist
> Sans 15px color #666666. Link at bottom: "Learn more →" in black,
> subtle underline on hover.

**Build me a Vercel-style code block**
> Full-width block, #000 fill, 8px radius, 24px padding. Top row:
> three macOS traffic lights (red/yellow/green, 12px each) left-
> aligned; ghost copy button top-right Geist Sans 12px white. Main
> content Geist Mono 13px white with syntax highlighting — keywords
> muted violet, strings muted coral, comments #666666. No scrollbar
> chrome.
