# Cal.com — DESIGN.md

**URL:** https://cal.com
**Category:** SaaS & Productivity
**Tagline:** The open-source scheduling infrastructure
**Last extracted:** 2026-04-24

## 1. Visual Theme & Atmosphere
Warm-minimal scheduling. Cal.com is one of the cleanest modern SaaS
executions on the internet — soft off-white canvas (not pure white), a
single restrained accent, and the product itself as the visual hero: a
pixel-accurate rendered booking widget tilted slightly in front of a
blurred gradient bloom. The mood is "beautifully engineered replacement
for Calendly." Calm, confident, inviting, not screaming. Light-mode by
default with a matched dark mode. This is a template other SaaS sites
should emulate for discipline.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #F8F8F7      | Soft off-white canvas                   |
| --surface-secondary   | #FFFFFF      | White cards                             |
| --surface-dark        | #101010      | Dark-mode canvas                        |
| --surface-elevated    | #FFFFFF      | Elevated cards                          |
| --text-primary        | #101010      | Body text                               |
| --text-secondary      | #6B7280      | Supporting copy                         |
| --text-on-dark        | #F2F2F2      | Body on dark                            |
| --accent-primary      | #111111      | CTAs, signature black-on-light          |
| --accent-highlight    | #FFE8A3      | Subtle yellow highlight (schedule marks)|
| --accent-blue         | #0099FF      | Link blue                               |
| --border-subtle       | #E5E5E5      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Inter — next/font/google (variable)
- Body: Inter — next/font/google
- Mono: Geist Mono or JetBrains Mono — rare; for developer docs

**Hierarchy**
| Level | Font         | Size    | Line-height | Weight | Tracking  |
| ----- | ------------ | ------- | ----------- | ------ | --------- |
| H1    | Inter        | 56–80px | 1.05        | 700    | -0.03em   |
| H2    | Inter        | 32–44px | 1.1         | 700    | -0.025em  |
| H3    | Inter        | 20–24px | 1.3         | 600    | -0.015em  |
| Body  | Inter        | 16–18px | 1.55        | 400    | -0.005em  |
| Mono  | JetBrains M. | 13–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 40px height, 8px radius, 0/18px padding, Inter 600 14px, `#111111` fill, white text. Hover: `#000` fill. Crisp subtle `0 1px 2px rgba(0,0,0,0.05)` shadow.
- **Secondary button**: 40px height, white fill, 1px `#E5E5E5` border, `#111111` text.
- **Booking widget card** (the hero): white fill, 14px radius, 1px `#E5E5E5` border, `0 24px 64px rgba(0,0,0,0.08), 0 2px 4px rgba(0,0,0,0.04)` layered shadow, ~520px wide, renders the real Cal booking UI — event picker, calendar grid with available slots, selected slot confirmation.
- **Gradient bloom**: `radial-gradient(900px ellipse at 50% 30%, rgba(255,200,100,0.15), rgba(0,153,255,0.08), transparent 70%)` — soft warm-to-cool behind hero widget.
- **Input**: 40px height, 8px radius, white fill, 1px `#E5E5E5` border, focus ring 2px `#0099FF` at 40% opacity.
- **Navigation**: 64px height, sticky, `rgba(248,248,247,0.8)` backdrop blur. Inter 500 14px nav links, right: "Log in" ghost + black "Sign up" pill.

## 5. Layout Principles
- Grid: 1200px max container, 12 columns, 32px gutter.
- Spacing scale: 4px base (4, 8, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: airy, reading-optimized. Sections have generous 96–128px vertical padding. Copy columns cap at 52ch.
- Section rhythm: hero with tilted booking widget → "loved by teams" logo wall → feature cards in a 3-col grid → use-case video demos → open-source and pricing → CTA.

## 6. Depth & Elevation
Soft layered shadows on light, border-forward elsewhere:
- L0: page (`#F8F8F7`)
- L1: card (white + 1px `#E5E5E5`)
- L2: hovered `0 4px 12px rgba(0,0,0,0.06)` soft lift
- L3: hero widget `0 24px 64px rgba(0,0,0,0.08), 0 2px 4px rgba(0,0,0,0.04)` — two-layer depth
Shadows are always soft and multi-layered; hard shadows feel wrong.

## 7. Do's and Don'ts
**Do**
- Use off-white `#F8F8F7` canvas, never pure `#FFF` for page background.
- Render the booking widget pixel-accurately as the hero — the product is the art.
- Use a single black CTA — `#111111` — do not introduce colored primary buttons.
- Tilt the hero widget 3–5deg for the signature "floating" feel.
- Cap copy widths at 52ch for reading comfort.

**Don't**
- Don't use gradient buttons or colored primary CTAs.
- Don't overshadow — Cal's depth is gentle; hard shadows break the mood.
- Don't decorate — the site is deliberately sparse. Add nothing extra.
- Don't use Inter without aggressive negative tracking (-0.03em at H1).
- Don't shout — Cal's copy is calm. Match the voice.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280px.
- Touch targets: 44px minimum.
- Mobile nav: sheet from top, `#F8F8F7` fill, stacked Inter 500 18px links, black CTA pill at bottom.
- Content collapse: booking widget untilt and scales to full width at 768px; gradient bloom shrinks to 600px ellipse; 3-col grids stack to 1-col.

## 9. Agent Prompt Guide

**Build me a hero that looks like Cal.com's**
> Background `#F8F8F7` off-white. 900px radial gradient bloom at
> center-top using `rgba(255,200,100,0.15)` to `rgba(0,153,255,0.08)`
> to transparent. Container max-width 1200px centered. H1 Inter 72px
> weight 700 line-height 1.05 color `#101010` tracking -0.03em. Subhead
> Inter 19px color `#6B7280` max-width 540px. Primary CTA `#111111`
> fill white text 40px 8px radius. Secondary: white fill 1px `#E5E5E5`
> border. Below: pixel-accurate Cal booking widget mockup (white fill,
> 14px radius, soft layered shadow) tilted 4deg with a calendar grid
> showing available time slots, selected slot highlighted `#FFE8A3`.

**Build me a Cal.com feature card**
> Container 1200px, 3-col at 1024px, 32px gutter. Each card: white
> fill, 12px radius, 1px `#E5E5E5` border, 32px padding, `0 1px 2px
> rgba(0,0,0,0.03)` resting shadow. 28px SVG icon top-left in
> `#111111`. H3 Inter 22px weight 600 `#101010`. Body Inter 15px
> `#6B7280` max 48ch. Bottom: "Learn more →" link Inter 500 14px
> `#0099FF`. Hover: shadow deepens to `0 8px 24px rgba(0,0,0,0.06)`.

**Build me a Cal.com pricing panel**
> Container 960px, 3-col at 1024px. Each tier card: white fill, 14px
> radius, 1px `#E5E5E5` border, 40px padding. Middle "Teams" tier
> gets a 2px `#111111` border and a "Most popular" tag at top-right
> in Inter 500 12px with `#FFE8A3` background pill. H3 Inter 22px,
> price Inter 56px weight 700 tracking -0.03em. Feature list:
> checkmark icons with Inter 15px `#6B7280` rows.
