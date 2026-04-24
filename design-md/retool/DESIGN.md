# Retool — DESIGN.md

**URL:** https://retool.com
**Category:** SaaS & Productivity
**Tagline:** Ship internal tools and AI agents, fast
**Last extracted:** 2026-04-24

## 1. Visual Theme & Atmosphere
Dashboard-aesthetic SaaS marketing. Retool's site spotlights the product
directly: real Retool-built dashboards, internal tools, and AI-agent
interfaces fill the hero and feature sections. The canvas is off-white
day-mode with dark sections for product showcases. Typography is clean
neo-grotesque; a single vibrant teal-green accent anchors CTAs. The
mood is "enterprise-serious but designed by people with taste." The
marketing feels like a Retool dashboard — dense but orderly, rows and
columns and component permutations.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #F4F0E6      | Warm off-white (signature beige)        |
| --surface-secondary   | #FFFFFF      | White cards                             |
| --surface-dark        | #1A1817      | Dark product-showcase sections          |
| --surface-elevated    | #FFFFFF      | Cards                                   |
| --text-primary        | #1A1817      | Body text                               |
| --text-secondary      | #5E5954      | Supporting copy                         |
| --text-on-dark        | #F4F0E6      | Body on dark                            |
| --accent-primary      | #3D5AFE      | Retool electric blue (CTAs)             |
| --accent-green        | #22C55E      | Success / highlights                    |
| --accent-orange       | #F97316      | Warn / notification states              |
| --border-subtle       | #DAD3C4      | Dividers on warm canvas                 |
| --border-dark         | #2A2725      | Dividers on dark                        |

## 3. Typography Rules
**Font families**
- Display / Headings: National 2 — self-host (Klim Type Foundry)
- Body: National 2 Text or Inter — self-host / next-font substitute
- Mono: National 2 Mono or JetBrains Mono — for code/component names

**Hierarchy**
| Level | Font         | Size    | Line-height | Weight | Tracking  |
| ----- | ------------ | ------- | ----------- | ------ | --------- |
| H1    | National 2   | 56–80px | 1.05        | 500    | -0.025em  |
| H2    | National 2   | 32–48px | 1.1         | 500    | -0.02em   |
| H3    | National 2   | 20–24px | 1.3         | 600    | -0.01em   |
| Body  | National 2 T | 16–18px | 1.55        | 400    | normal    |
| Mono  | National 2 M | 13–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 40px height, 6px radius, 0/16px padding, National 500 14px, `#3D5AFE` fill, white text. Hover: slight darken. Subtle `0 1px 2px rgba(0,0,0,0.08)` shadow.
- **Secondary button**: 40px height, transparent fill, 1px `#1A1817` border, dark text.
- **Dashboard preview card** (hero artifact): white fill, 10px radius, 1px `#DAD3C4` border, `0 24px 48px rgba(26,24,23,0.1), 0 4px 12px rgba(26,24,23,0.05)` layered shadow, renders a real Retool dashboard — table with editable cells, KPI tiles, a query panel on the side.
- **Component chip**: Inline badge in Retool UI, 24px height, 4px radius, `rgba(61,90,254,0.1)` fill, `#3D5AFE` text, Mono 12px, used to label component names ("Table", "Form", "Chart").
- **Input**: 36px height, 6px radius, white fill, 1px `#DAD3C4` border, focus ring 2px `#3D5AFE` at 40%.
- **Navigation**: 60px height, sticky, `rgba(244,240,230,0.9)` backdrop blur. National 500 14px nav links, right: "Sign in" ghost + blue pill "Get started".

## 5. Layout Principles
- Grid: 1200px max container, 12 columns, 24px gutter.
- Spacing scale: 4px base (4, 8, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: dense-but-orderly. Sections clock 96–128px padding; feature grids are tight to emulate dashboard density.
- Section rhythm: hero with dashboard mockup → customer logo wall → feature grid ("Build internal tools in minutes") → use-case carousel with real dashboards → AI-agents product showcase → pricing → CTA.

## 6. Depth & Elevation
Soft layered shadows (dashboard-aesthetic):
- L0: page (`#F4F0E6`)
- L1: card (white + 1px `#DAD3C4`)
- L2: dashboard preview `0 24px 48px rgba(26,24,23,0.1), 0 4px 12px rgba(26,24,23,0.05)` — two-layer
- L3: modal `0 48px 96px rgba(26,24,23,0.2)` + warm scrim
Consistent soft shadow language.

## 7. Do's and Don'ts
**Do**
- Use warm beige canvas `#F4F0E6` — it's the Retool signature, not pure white.
- Render real Retool dashboards as the hero — not wireframes, not mockups.
- Use electric blue `#3D5AFE` for all primary CTAs and data viz accents.
- Include component-name chips ("Table", "Form") in Mono throughout copy.
- Keep section density high — Retool's audience is engineers who like information density.

**Don't**
- Don't use pure white page background; the warm beige is the brand.
- Don't swap the electric blue CTA for another color — brand discipline.
- Don't use soft decorative illustrations; the dashboards do the work.
- Don't use chunky-serif; National 2 is Retool's neo-grotesque voice.
- Don't over-space — the dashboard-aesthetic favors density.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280px.
- Touch targets: 40–44px minimum (buttons grow on mobile).
- Mobile nav: sheet from right, `#F4F0E6` fill, stacked National 500 18px links, blue CTA pill at bottom.
- Content collapse: dashboard preview scales to full viewport width; multi-col grids collapse 4 → 2 → 1; dashboard table-style component previews scroll horizontally.

## 9. Agent Prompt Guide

**Build me a hero that looks like Retool's**
> Background `#F4F0E6` warm beige. Container max-width 1200px
> centered. H1 National 2 72px weight 500 line-height 1.05 color
> `#1A1817` tracking -0.025em. Subhead National 2 Text 18px color
> `#5E5954` max-width 540px. Primary CTA `#3D5AFE` fill white text
> 40px 6px radius. Secondary: transparent 1px `#1A1817` border.
> Below: pixel-accurate Retool dashboard mockup — table with 6
> columns and editable cells, KPI tiles top, query panel right
> side. White fill, 10px radius, `0 24px 48px rgba(26,24,23,0.1),
> 0 4px 12px rgba(26,24,23,0.05)` layered shadow.

**Build me a Retool feature grid**
> Full-width `#F4F0E6`. H2 National 2 44px weight 500 `#1A1817`.
> 4-col grid at 1200px, 24px gutter. Each card: white fill, 8px
> radius, 1px `#DAD3C4` border, 28px padding. Mono component-name
> chip top-left in `rgba(61,90,254,0.1)` bg `#3D5AFE` text. H3
> National 2 20px `#1A1817`. Body National 2 Text 15px `#5E5954`.
> 4 tiles: "Tables", "Forms", "Charts", "Workflows".

**Build me a Retool AI-agents showcase card**
> Dark band `#1A1817`, 128px vertical padding. H2 National 2 48px
> weight 500 `#F4F0E6`. 2-col split at 1024px. Left: copy + CTA.
> Right: agent-interaction mockup — a chat window with user prompts
> on right, agent responses with data-tool invocation blocks on
> left, shown inside a bordered `#2A2725` card with `#3D5AFE`
> accent pills for tool calls.
