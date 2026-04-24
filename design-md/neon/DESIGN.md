# Neon — DESIGN.md

**URL:** https://neon.com
**Category:** Infrastructure & Observability
**Tagline:** Serverless Postgres for the AI Engineering era
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Electric-neon Postgres. Neon's site wears its name like a leather jacket:
a near-black canvas dusted with noise-texture overlays, and a signature
electric-green (#00E599, inferred) paired with hot neon-pink (#FF4BCA,
inferred) on dot-patterns and callout borders. The visual thesis is
"serverless Postgres with superpowers," and every section demonstrates
one: copy-on-write branching illustrated with git-like iconography,
live metric counters ticking active/idle databases, and CLI entry
points (`$ npx neonctl init`) as first-class CTAs. Voice: technical-
modern ("Postgres, but agentic"). The mood is "neon sign on a rainy
night" — dark, saturated, and alive.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #0A0A0A      | Near-black canvas                       |
| --surface-secondary   | #121212      | Secondary dark sections                 |
| --surface-elevated    | #1A1A1A      | Cards, panels                           |
| --surface-noise       | url(noise.png) | SVG noise texture overlay at 3% opacity |
| --text-primary        | #F5F5F5      | Body text on dark                       |
| --text-secondary      | #A0A0A0      | Supporting copy                         |
| --accent-primary      | #00E599      | Signature electric-green (inferred)     |
| --accent-pink         | #FF4BCA      | Neon-pink co-accent (inferred)          |
| --accent-gradient-a   | #00E599      | Gradient stop A (green)                 |
| --accent-gradient-b   | #FF4BCA      | Gradient stop B (pink)                  |
| --border-subtle       | #242424      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Inter Display or Geist Sans — self-host
- Body: Inter — next/font/google
- Mono: JetBrains Mono — critical for CLI snippets and SQL

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking  |
| ----- | ------------- | ------- | ----------- | ------ | --------- |
| H1    | Inter Display | 64–88px | 1.05        | 700    | -0.03em   |
| H2    | Inter Display | 36–48px | 1.1         | 700    | -0.025em  |
| H3    | Inter Display | 20–24px | 1.3         | 600    | -0.015em  |
| Body  | Inter         | 15–17px | 1.55        | 400    | -0.01em   |
| Mono  | JetBrains Mono| 13–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 44px height, 8px radius, 12/20px padding, Inter 600, green (#00E599) fill, #0A0A0A text. Hover deepens + `0 0 24px rgba(0,229,153,0.25)` green glow.
- **Secondary button**: Same dimensions, transparent fill, 1px #242424 border, white text. Hover: pink border at 50%.
- **Card**: #1A1A1A fill, 10px radius, 1px #242424 border, noise texture overlay at 3%, 24–32px padding. Hover: gradient border (green→pink).
- **Numbered callout**: "01", "02" labels in Inter Display 96px weight 700 color transparent with 1.5px green stroke (`-webkit-text-stroke: 1.5px #00E599`). Used as section anchors.
- **Branch-icon diagram**: Git-style tree showing parent branch → child branch, nodes as 12px green circles, edges as 2px green dashed lines. Used to illustrate copy-on-write.
- **Live metric counter**: Number animates up on scroll-into-view, Inter Display 56px 700 color #00E599, label Inter 13px color #A0A0A0. Subtle flicker effect (5% opacity variation at 0.3s intervals — the "neon sign" touch).
- **Navigation**: 56px height, sticky, transparent backdrop blur. Green "Sign up" pill CTA right.

## 5. Layout Principles
- Grid: 1240px max container, 12 columns, 24px gutter.
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: atmospheric-dense. Noise texture and glow fill the "empty" space; hero breathes big.
- Section rhythm: glowing hero with CLI → "01 / 02 / 03" numbered feature callouts → branch-diagram (copy-on-write) → live metric counter band → AI partnerships logo row (Databricks etc) → CTA.

## 6. Depth & Elevation
Glow + noise:
- L0: page (#0A0A0A) with 3% noise overlay
- L1: card (#1A1A1A + 1px #242424 border)
- L2: hovered — gradient border (green→pink), `0 0 32px rgba(0,229,153,0.15)` glow
- L3: modal `0 40px 96px rgba(0,0,0,0.8)` + dark scrim
Noise texture on the canvas is the signature — even "blank" backgrounds feel alive.

## 7. Do's and Don'ts
**Do**
- Overlay 3% SVG noise texture on every dark surface — the film-grain neon feel.
- Use giant stroked numerals ("01", "02") for section anchors.
- Pair green (#00E599) with pink (#FF4BCA) for contrast accents, never solo.
- Show branch-iconography (git-like trees) for copy-on-write visualization.
- Use live animated counters with a subtle flicker — 5% opacity variation at 0.3s.

**Don't**
- Don't use a flat-dark canvas without noise — the texture is the atmosphere.
- Don't substitute mint or emerald for the electric green; brightness is the point.
- Don't over-saturate with pink — it's an accent on borders, not primary.
- Don't skip the flicker on metric counters — neon-sign motion is the brand poetry.
- Don't use Vercel's Geist without negative tracking; Neon needs -0.03em at H1.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1440px.
- Touch targets: 44px minimum.
- Mobile nav: Drawer from right, #0A0A0A fill, stacked Inter 600 16px links, green CTA pill at bottom.
- Content collapse: Branch diagrams simplify to 3-node trees; metric counter band 3-col → 1-col at 640px; giant stroked numerals scale 96px → 48px.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Neon's**
> Background #0A0A0A with SVG noise texture overlay at 3% opacity,
> plus a `radial-gradient(ellipse at 70% 30%, rgba(0,229,153,0.12)
> 0%, transparent 50%)` glow. Centered layout, max-width 960px.
> H1 Inter Display 80px weight 700 line-height 1.05 color #F5F5F5
> tracking -0.03em "Serverless Postgres for the AI Engineering era."
> Subhead Inter 18px color #A0A0A0 max-width 540px. CLI entry box:
> 48px height, 8px radius, #121212 fill, 1px #242424 border,
> JetBrains Mono 14px color #F5F5F5 "$ npx neonctl init", ghost
> copy button right-aligned. Primary CTA green "Sign up free"
> 44px 8px radius with green glow.

**Build me a numbered section anchor**
> Inline block, top of a section. Numeral "01" in Inter Display
> 96px weight 700, color transparent with `-webkit-text-stroke:
> 1.5px #00E599`. Subtle flicker animation (5% opacity variation
> at 0.3s intervals). To the right: section title Inter Display
> 32px 600 color #F5F5F5 "Instant branching". Below: description
> Inter 16px color #A0A0A0.

**Build me a live metric counter band**
> Full-width section, #121212 fill with noise overlay, 96px
> vertical padding. 3-column grid, 48px gap. Each counter block:
> centered. Number Inter Display 56px weight 700 color #00E599
> animated from 0 → target on scroll. Subtle 0.3s flicker at 5%
> opacity variance. Below number: label Inter 13px uppercase
> tracked 0.08em color #A0A0A0 "ACTIVE DATABASES".
