# PlanetScale — DESIGN.md

**URL:** https://planetscale.com
**Category:** Infrastructure & Observability
**Tagline:** The world's fastest and most scalable cloud databases
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Vitess-branded cyan on navy. PlanetScale's site leans into its core
technical thesis — horizontally-sharded MySQL via Vitess — by rendering
distributed architecture diagrams as the primary visual motif. Deep navy
(#0F1520, inferred) canvas, signature cyan-teal (#00E0D5, inferred) for
VTGate boxes and performance-graph highlights, and ASCII-art-styled
topology diagrams showing primary → replica → shard fan-out. The mood is
"serious database-at-scale" — confident-technical, aimed at enterprise
infra buyers rather than weekend-project builders. Voice is performance-
metric-heavy ("P50/P95/P99", "zero-downtime schema changes").

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #0F1520      | Deep navy canvas                        |
| --surface-secondary   | #171F2E      | Secondary dark sections                 |
| --surface-elevated    | #1F293A      | Cards, panels                           |
| --surface-light       | #FFFFFF      | Light-mode docs                         |
| --text-primary        | #F5F7FA      | Body text on dark                       |
| --text-secondary      | #8993A5      | Supporting copy                         |
| --text-on-light       | #0F1520      | Text on light                           |
| --accent-primary      | #00E0D5      | Signature cyan-teal (inferred)          |
| --accent-hover        | #00C5BC      | Hover deeper cyan                       |
| --accent-purple       | #6D60FF      | Secondary accent (replica nodes)        |
| --border-subtle       | #2A354B      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Inter Display or Söhne — self-host
- Body: Inter — next/font/google
- Mono: JetBrains Mono or IBM Plex Mono — heavy use for SQL, topology diagrams

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking  |
| ----- | ------------- | ------- | ----------- | ------ | --------- |
| H1    | Inter Display | 56–80px | 1.05        | 700    | -0.03em   |
| H2    | Inter Display | 32–44px | 1.1         | 700    | -0.025em  |
| H3    | Inter Display | 20–24px | 1.3         | 600    | -0.015em  |
| Body  | Inter         | 15–17px | 1.55        | 400    | -0.01em   |
| Mono  | IBM Plex Mono | 13–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 44px height, 6px radius, 12/22px padding, Inter 600, cyan (#00E0D5) fill, #0F1520 text. Hover deepens to #00C5BC.
- **Secondary button**: Same dimensions, transparent fill, 1px #2A354B border, white text.
- **Card**: #1F293A fill, 8px radius, 1px #2A354B border, zero shadow, 24–32px padding. Hover: border cyan at 40%.
- **VTGate/shard diagram box**: 1.5px cyan (#00E0D5) border on 8px radius rect, Plex Mono 12px label ("VTGATE", "PRIMARY", "REPLICA"). Connected by 1.5px dashed lines in cyan at 50% opacity. Box fill: #0F1520 with #00E0D5 inner glow at 10%.
- **Latency graph**: Line chart with cyan (P50), purple (P95), pink/orange (P99) lines at 2px stroke. Axis labels Plex Mono 11px color #8993A5.
- **Navigation**: 64px height, sticky, transparent backdrop blur. Cyan "Get started" pill CTA right.

## 5. Layout Principles
- Grid: 1280px max container, 12 columns, 24px gutter.
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: structured-technical. Diagrams and charts are the primary content; hero is bold but not decorative.
- Section rhythm: navy hero with topology diagram → horizontal scaling visualization → P50/P95/P99 latency charts → customer case studies → SQL/schema change animation → enterprise CTA.

## 6. Depth & Elevation
Cyan glow on navy:
- L0: page (#0F1520)
- L1: card (#1F293A + 1px #2A354B border)
- L2: hovered — border cyan at 40%, `0 0 24px rgba(0,224,213,0.1)` glow
- L3: modal `0 32px 64px rgba(0,0,0,0.7)` + scrim
Diagrams use cyan inner-glow at 10% as the "active node" cue rather than shadow.

## 7. Do's and Don'ts
**Do**
- Use the signature cyan-teal (#00E0D5) on VTGate boxes and primary CTAs.
- Render distributed-architecture diagrams as the hero motif — topology is the product.
- Show P50/P95/P99 latency charts with real numbers (sub-ms at P50).
- Use IBM Plex Mono (not JetBrains) for a slightly more institutional-SQL feel.
- Pair cyan with secondary purple (#6D60FF) for replica vs primary differentiation.

**Don't**
- Don't use Supabase green or Upstash green — PlanetScale's identity is cyan-teal.
- Don't soften the navy to royal blue; #0F1520 is the exact enterprise weight.
- Don't skip the topology diagrams — they ARE the marketing.
- Don't use playful illustrations; PlanetScale is serious-enterprise-database.
- Don't use bright white canvas as primary; navy + cyan is the identity.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1440px.
- Touch targets: 44px minimum.
- Mobile nav: Drawer from right, #0F1520 fill, stacked Inter 600 16px links, cyan CTA pill at bottom.
- Content collapse: Topology diagrams simplify to 2-shard layouts at 768px; latency charts rotate to vertical stacking; 3-col feature grid → 1-col at 640px.

## 9. Agent Prompt Guide

**Build me a hero section that looks like PlanetScale's**
> Background #0F1520 with a subtle `radial-gradient(ellipse at
> 80% 20%, rgba(0,224,213,0.08) 0%, transparent 50%)` backdrop.
> Two-column at 1024px+. Left 50%: H1 Inter Display 72px weight
> 700 line-height 1.05 color #F5F7FA tracking -0.03em "The world's
> fastest and most scalable cloud databases." Subhead Inter 18px
> color #8993A5 max-width 520px. Primary CTA: cyan (#00E0D5) fill,
> #0F1520 text, 44px 6px radius "Get started". Right 50%: a
> topology diagram — VTGate box top, 3 primary shard boxes middle,
> 6 replica boxes bottom, connected by 1.5px dashed cyan lines at
> 50% opacity. Plex Mono 12px labels.

**Build me a latency chart card**
> Card: #1F293A fill, 8px radius, 1px #2A354B border, 24px padding.
> Title Inter 15px 600 color #F5F7FA "Query latency". Legend row
> in Plex Mono 11px: cyan dot "P50", purple dot "P95", orange dot
> "P99". SVG line chart below, 300x180px — 3 lines at 2px stroke,
> grid in #2A354B, axis labels #8993A5. Subtle cyan glow on active
> data point.

**Build me a VTGate topology diagram**
> Centered SVG, 800x500px. Top: 140x60px "VTGATE" box, cyan
> (#00E0D5) border, #0F1520 fill, Plex Mono 14px label. Middle
> row: 3x 120x60px "PRIMARY" boxes, same styling, 40px gap. Bottom
> row: 6x 100x40px "REPLICA" boxes, lighter weight. Connect tiers
> with 1.5px dashed cyan lines at 50% opacity, terminating in 8px
> cyan dots at both ends.
