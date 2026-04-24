# Attio — DESIGN.md

**URL:** https://attio.com
**Category:** SaaS & Productivity
**Tagline:** The AI-native CRM
**Last extracted:** 2026-04-24

## 1. Visual Theme & Atmosphere
Editorial-modern SaaS. Attio's marketing is the post-Notion era's answer
to what a CRM should look like — airy white canvas, a massive editorial
serif display for headlines, clean Inter body, subtle pastel gradients,
and the actual CRM product rendered in dimensional mockups as the hero.
The mood is "what Superhuman did for email, Attio is doing for CRM."
Premium, confident, reading-comfortable. The site's restraint is the
signature — almost no color, almost no decoration, almost no visual
noise. Just the product and the type.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FFFFFF      | White canvas                            |
| --surface-secondary   | #FAFAFA      | Subtle off-white bands                  |
| --surface-dark        | #0A0A0A      | Dark sections                           |
| --surface-elevated    | #FFFFFF      | Cards                                   |
| --text-primary        | #0A0A0A      | Body text (deep near-black)             |
| --text-secondary      | #666666      | Supporting copy                         |
| --text-tertiary       | #9A9A9A      | Captions                                |
| --accent-primary      | #0A0A0A      | CTAs (black-on-white)                   |
| --accent-blue         | #2D6FDB      | Link / data viz blue                    |
| --accent-gradient-a   | #FFE6E6      | Soft pink gradient stop                 |
| --accent-gradient-b   | #E6F0FF      | Soft blue gradient stop                 |
| --accent-gradient-c   | #FFF5E6      | Soft peach gradient stop                |
| --border-subtle       | #E8E8E8      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Tiempos Headline (or Söhne Breit as substitute) — self-host (editorial serif with high contrast)
- Body: Inter — next/font/google
- Mono: Geist Mono — for code/IDs

**Hierarchy**
| Level | Font           | Size     | Line-height | Weight | Tracking |
| ----- | -------------- | -------- | ----------- | ------ | -------- |
| H1    | Tiempos Head.  | 64–112px | 0.95        | 400    | -0.03em  |
| H2    | Tiempos Head.  | 40–56px  | 1.05        | 400    | -0.025em |
| H3    | Inter          | 22–26px  | 1.25        | 600    | -0.015em |
| Body  | Inter          | 16–18px  | 1.55        | 400    | -0.005em |
| Mono  | Geist Mono     | 13–14px  | 1.5         | 500    | normal   |

## 4. Component Stylings
- **Primary button**: 44px height, 8px radius, 0/20px padding, Inter 600 14px, `#0A0A0A` fill, white text. Hover: 92% opacity. Minimal shadow.
- **Secondary button**: 44px height, white fill, 1px `#E8E8E8` border, `#0A0A0A` text.
- **Product card** (hero artifact): white fill, 12px radius, 1px `#E8E8E8` border, `0 48px 96px rgba(0,0,0,0.08), 0 16px 24px rgba(0,0,0,0.04)` layered shadow, renders a real Attio CRM screen — deal pipeline, person profile, or attribute table — at pixel-accurate fidelity.
- **Pastel gradient band**: `linear-gradient(135deg, #FFE6E6 0%, #FFF5E6 50%, #E6F0FF 100%)` — used sparingly behind hero or as section backgrounds. Low saturation.
- **Data cell** (CRM mockup detail): Inter 14px, 12px/6px padding, 4px radius, optional colored pill tag (e.g., `#E6F0FF` bg with `#2D6FDB` text "In progress").
- **Navigation**: 64px height, sticky, white `rgba(255,255,255,0.8)` backdrop blur. Inter 500 14px nav links, right: ghost "Log in" + black "Try for free" pill.

## 5. Layout Principles
- Grid: 1200px max container, 12 columns, 40px gutter.
- Spacing scale: 4px base (4, 8, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: editorial-luxurious. Sections clock 128–160px vertical padding. H1 breathes with 64px below it.
- Section rhythm: hero with massive serif H1 + product mockup → customer logo wall → feature cards showcasing real CRM screens → "How teams use Attio" case studies in 2-col editorial → pricing → CTA.

## 6. Depth & Elevation
Multi-layer soft shadows — cinematic depth:
- L0: page (white)
- L1: card (white + 1px `#E8E8E8`, `0 1px 2px rgba(0,0,0,0.03)`)
- L2: hero product card `0 48px 96px rgba(0,0,0,0.08), 0 16px 24px rgba(0,0,0,0.04)` — dramatic lift
- L3: modal `0 64px 128px rgba(0,0,0,0.16)` + scrim
Depth is reserved for key product shots; most UI elements are flat with 1px borders.

## 7. Do's and Don'ts
**Do**
- Use an editorial serif (Tiempos or similar) for H1/H2 — it's the signature typographic move.
- Render the actual CRM product as the hero — pipelines, contact profiles, attributes.
- Use pastel gradients (pink/peach/blue) only in backgrounds, never in CTAs.
- Keep canvas pure white; let typography and product shots do all the visual work.
- Cap copy widths at 56ch for reading comfort.

**Don't**
- Don't substitute sans-serif for the H1 serif — Attio's brand is the serif display.
- Don't use vibrant accent colors — the palette is pastel-only.
- Don't overdecorate; one gradient band + one product shot per hero.
- Don't round corners aggressively; 8–12px max.
- Don't center-align H1s — Attio leads with left-aligned, editorial hierarchy.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1440px.
- Touch targets: 44px minimum.
- Mobile nav: sheet from top, white fill, stacked Inter 500 18px links, black CTA pill at bottom.
- Content collapse: Tiempos H1 scales down 112 → 56 → 40px; product hero card scales to 92% viewport width; pastel bands stay but reduce saturation slightly; 3-col grids stack.

## 9. Agent Prompt Guide

**Build me a hero that looks like Attio's**
> Background `#FFFFFF`. Soft pastel gradient band at top-right:
> `linear-gradient(135deg, #FFE6E6, #FFF5E6, #E6F0FF)` at 40%
> opacity, blurred 200px, occupying ~40% of viewport. Container
> max-width 1200px, 40px gutter, LEFT-aligned (editorial). H1
> Tiempos Headline 96px weight 400 line-height 0.95 color `#0A0A0A`
> tracking -0.03em, 2-line max, 16ch per line. Subhead Inter 19px
> color `#666` max-width 52ch. Primary CTA `#0A0A0A` fill 44px 8px
> radius "Get started free". Secondary: ghost "Request a demo".
> Below (full-width or spanning right half): product card with
> pixel-accurate Attio CRM pipeline view, 12px radius, dramatic
> layered shadow `0 48px 96px rgba(0,0,0,0.08), 0 16px 24px
> rgba(0,0,0,0.04)`.

**Build me an Attio feature card (CRM-screen showcase)**
> White fill, 12px radius, 1px `#E8E8E8` border, 48px padding. Top:
> mini-headline Inter Mono 11px uppercase tracked 0.08em `#666`
> "DEAL PIPELINE". H3 Tiempos Headline 32px weight 400 `#0A0A0A`.
> Body Inter 16px `#666` max 52ch. Below: rendered product screen
> (Attio deal kanban or person profile), 8px radius, subtle border.

**Build me an Attio CTA band**
> Full-width, `#FAFAFA` or pastel-gradient fill. 160px vertical
> padding. Left-aligned H2 Tiempos Headline 56px weight 400 color
> `#0A0A0A`. Right: single black `#0A0A0A` pill CTA + ghost
> secondary. No decoration — just type and buttons.
