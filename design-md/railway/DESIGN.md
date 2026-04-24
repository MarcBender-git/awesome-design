# Railway — DESIGN.md

**URL:** https://railway.com
**Category:** Infrastructure & Observability
**Tagline:** Ship software peacefully
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Infrastructure with a train metaphor. Railway leans fully into its name:
the hero shows a day/dusk train illustration, section transitions evoke
station platforms, and "All Aboard" replaces the usual "Sign up" CTA
language. The palette is a deep warm dark (#13111C) paired with a
signature magenta-violet (#C049FF, inferred) for accents and connector
lines — feeling like a late-night train station lit by neon. Feature
sections pan across 5 stops (Deploy / Network / Scale / Monitor /
Evolve), each visualized as a station card. The mood is calm-competent
("Ship software peacefully") — slower and more thoughtful than the
frenzied deploy-in-30-seconds positioning of Vercel-adjacent peers.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #13111C      | Deep warm-black canvas                  |
| --surface-secondary   | #1C1A28      | Secondary dark sections                 |
| --surface-elevated    | #262336      | Cards, panels                           |
| --surface-light       | #FFFFFF      | Docs / light-mode fills                 |
| --text-primary        | #F5F3FB      | Body text on dark                       |
| --text-secondary      | #8E89A3      | Supporting copy                         |
| --text-on-light       | #13111C      | Text on light                           |
| --accent-primary      | #C049FF      | Signature Railway magenta-violet        |
| --accent-hover        | #A82DFF      | Hover deeper violet                     |
| --accent-gradient-a   | #C049FF      | Gradient stop A                         |
| --accent-gradient-b   | #FF68C2      | Gradient stop B (dusk pink)             |
| --border-subtle       | #2F2C42      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Satoshi or Inter Display — self-host
- Body: Inter — next/font/google
- Mono: JetBrains Mono — for CLI output and service definitions

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking  |
| ----- | ------------- | ------- | ----------- | ------ | --------- |
| H1    | Satoshi       | 56–80px | 1.05        | 700    | -0.03em   |
| H2    | Satoshi       | 36–44px | 1.1         | 700    | -0.02em   |
| H3    | Satoshi       | 20–24px | 1.3         | 600    | -0.015em  |
| Body  | Inter         | 16–18px | 1.55        | 400    | -0.01em   |
| Mono  | JetBrains Mono| 13–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 44px height, 8px radius, 12/20px padding, Inter 600, magenta-to-pink gradient fill (`linear-gradient(135deg, #C049FF, #FF68C2)`), white text. Hover brightens 10%.
- **Secondary button**: Same dimensions, transparent fill, 1px #2F2C42 border, white text. Hover: border becomes magenta at 50%.
- **Card**: #262336 fill, 12px radius, 1px #2F2C42 border, zero shadow, 24–32px padding. Hover: border magenta at 40% + `0 0 32px rgba(192,73,255,0.08)` glow.
- **Station/stop card**: Wider variant — 3:2 aspect, 16px radius. Top 60%: train-station illustration with subtle day/dusk lighting. Bottom 40%: station label ("DEPLOY", "NETWORK", "SCALE") in Satoshi 15px 700 uppercase tracked 0.08em color #C049FF, followed by description in Inter 14px color #8E89A3.
- **Rail connector**: 2px dashed line in #C049FF at 60% opacity, connecting station cards horizontally on desktop.
- **Navigation**: 56px height, sticky, transparent backdrop blur. Minimalist links, magenta gradient "All Aboard" pill CTA right.

## 5. Layout Principles
- Grid: 1200px max container, 12 columns, 24px gutter.
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: cinematic-slow. Hero is tall; sections move at the pace of a train crossing a platform — generous, unhurried.
- Section rhythm: train hero → 5-stop station row (Deploy / Network / Scale / Monitor / Evolve) with dashed-rail connectors → customer logos → visual canvas screenshot → pricing tier cards → CTA "All Aboard".

## 6. Depth & Elevation
Magenta glow on warm-dark:
- L0: page (#13111C)
- L1: card (#262336 + 1px #2F2C42 border)
- L2: hovered — border magenta at 40%, `0 0 32px rgba(192,73,255,0.08)` glow
- L3: modal `0 32px 64px rgba(0,0,0,0.7)` + dark scrim
Warm-dark canvas + magenta glow = the evening-train aesthetic. No bright shadows; moonlight halos only.

## 7. Do's and Don'ts
**Do**
- Lean into the train metaphor — "All Aboard", station platforms, dashed rail connectors.
- Use the magenta-violet (#C049FF) + dusk-pink (#FF68C2) gradient pair for CTAs.
- Include a day/dusk illustration style for station cards (warm palette, ambient lighting).
- Use uppercase tracked section labels ("DEPLOY", "SCALE") as the feature-stop IDs.
- Keep the canvas warm (#13111C, not #000) — the warmth carries the evening mood.

**Don't**
- Don't break the train metaphor — no ships, no rockets, no cloud-abstract icons.
- Don't use frenetic micro-animations; Railway's tempo is slow and deliberate.
- Don't use cyan or green accents; magenta-violet is the identity.
- Don't use pure-black (#000) canvas; Railway's warmth comes from #13111C.
- Don't write copy with hustle language ("deploy in 10 seconds"); the voice is calm-competent.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280px.
- Touch targets: 44px minimum.
- Mobile nav: Drawer from right, #13111C fill, stacked Inter 600 16px links, gradient "All Aboard" pill at bottom.
- Content collapse: Station row 5-col → 2-col at 768px → 1-col at 640px; rail connectors become vertical dashed lines at mobile; train hero illustration scales with aspect preserved.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Railway's**
> Background #13111C with a `radial-gradient(ellipse at 80% 20%,
> rgba(192,73,255,0.15) 0%, transparent 50%)` backdrop. Two-column
> at 1024px+. Left 50%: H1 Satoshi 72px weight 700 line-height 1.05
> color #F5F3FB tracking -0.03em "Ship software peacefully". Subhead
> Inter 18px color #8E89A3 max-width 480px. Primary CTA: magenta-
> pink gradient fill `linear-gradient(135deg, #C049FF, #FF68C2)`,
> white text, 44px 8px radius "All Aboard". Secondary ghost. Right
> 50%: a day/dusk train illustration — a 3D train rendered at a
> warm-lit station, magenta neon glow on signage.

**Build me a station-card row**
> Horizontal row of 5 station cards with dashed rail connector
> running through the bottom third. Each card: #262336 fill, 16px
> radius, 1px #2F2C42 border, 3:2 aspect, 240px wide. Top 60%:
> station illustration. Bottom 40%: uppercase label Satoshi 14px
> 700 tracked 0.08em in magenta (#C049FF) like "DEPLOY". Below:
> description Inter 13px color #8E89A3. 2px dashed magenta
> connector line at 60% opacity spanning between card midpoints.

**Build me a Railway "All Aboard" CTA band**
> Full-width section, #13111C, 128px vertical padding, centered. H2
> Satoshi 48px 700 color #F5F3FB tracking -0.025em "Ready to ship
> peacefully?". Subhead Inter 17px color #8E89A3 max-width 480px.
> Primary button gradient magenta-pink, 44px 8px radius, "All
> Aboard" + subtle `0 8px 24px rgba(192,73,255,0.25)` glow. Below
> button: small subtext "No credit card required" Inter 13px color
> #8E89A3.
