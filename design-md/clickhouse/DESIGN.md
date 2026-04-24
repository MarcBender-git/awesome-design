# ClickHouse — DESIGN.md

**URL:** https://clickhouse.com
**Category:** Infrastructure & Observability
**Tagline:** The fastest and most resource-efficient open-source database
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Yellow-on-black high-performance. ClickHouse wears its analytics heritage
on its sleeve — a stark near-black canvas, sharp angular typography, and
the instantly recognizable signature yellow (#FAFF69, inferred) used as
the sole accent. The mood is "stadium scoreboard meets column-store
database": charts, benchmarks, and massive performance numbers dominate.
Where Snowflake is corporate-blue and BigQuery is Google-pastel,
ClickHouse chose a punchy neon yellow that signals energy and speed —
appropriate for a database that claims 100x speedups. Voice is technical-
confident ("Query billions of rows in milliseconds").

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #0E0E0E      | Near-black canvas                       |
| --surface-secondary   | #161616      | Secondary dark sections                 |
| --surface-elevated    | #1F1F1F      | Cards, panels                           |
| --surface-light       | #FFFFFF      | Light-mode docs and pricing             |
| --text-primary        | #FAFAFA      | Body text on dark                       |
| --text-secondary      | #A0A0A0      | Supporting copy                         |
| --text-on-light       | #0E0E0E      | Text on light                           |
| --accent-primary      | #FAFF69      | Signature ClickHouse yellow (inferred)  |
| --accent-hover        | #E6EB4C      | Hover deeper yellow                     |
| --accent-glow         | rgba(250,255,105,0.15) | Soft yellow halo                |
| --border-subtle       | #2A2A2A      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Inter Display or Helvetica Now — self-host
- Body: Inter — next/font/google
- Mono: JetBrains Mono — critical for SQL queries and benchmark numbers

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking  |
| ----- | ------------- | ------- | ----------- | ------ | --------- |
| H1    | Inter Display | 64–96px | 1.05        | 700    | -0.03em   |
| H2    | Inter Display | 36–48px | 1.1         | 700    | -0.025em  |
| H3    | Inter Display | 20–24px | 1.3         | 600    | -0.015em  |
| Body  | Inter         | 15–17px | 1.55        | 400    | -0.01em   |
| Mono  | JetBrains Mono| 13–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 44px height, 6px radius, 12/22px padding, Inter 600, yellow (#FAFF69) fill, #0E0E0E text. Hover darkens to #E6EB4C.
- **Secondary button**: Same dimensions, transparent fill, 1px #2A2A2A border, white text. Hover: border turns yellow, text stays white.
- **Card**: #1F1F1F fill, 8px radius, 1px #2A2A2A border, zero shadow, 24–32px padding. Hover: border shifts to yellow at 40% opacity.
- **Benchmark bar**: Horizontal bar, ClickHouse row in yellow (#FAFF69) fill at full width, competitor rows in #2A2A2A fill at proportional lengths. Time label in JetBrains Mono 13px right-aligned.
- **SQL query block**: #161616 fill, 6px radius, JetBrains Mono 13px. Keywords highlighted yellow, identifiers white, strings muted orange, comments #A0A0A0.
- **Navigation**: 60px height, sticky, deep backdrop blur. Slim Inter 500 14px links, yellow "Start free cloud trial" pill right.

## 5. Layout Principles
- Grid: 1280px max container, 12 columns, 24px gutter.
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96).
- Whitespace philosophy: dense-performance. Hero is bold and direct; benchmarks are data-rich.
- Section rhythm: stark hero with stat → benchmark comparison chart → 3-col use-case grid → customer logo wall → SQL example → CTA band with yellow glow.

## 6. Depth & Elevation
Border-and-yellow-glow on dark:
- L0: page (#0E0E0E)
- L1: card (#1F1F1F + 1px #2A2A2A border)
- L2: hovered — border yellow at 40%, `0 0 32px rgba(250,255,105,0.1)` soft glow
- L3: modal `0 24px 64px rgba(0,0,0,0.7)` + scrim
Shadows are rare; yellow glow replaces them as the primary depth cue on hover.

## 7. Do's and Don'ts
**Do**
- Use neon yellow (#FAFF69) as the sole accent — no secondary colors.
- Show benchmark charts with ClickHouse's row clearly winning (full-width yellow bar vs shrunken competitors).
- Feature big performance numbers ("100x", "billions of rows") at Inter Display 128px+.
- Keep the canvas pure dark — #0E0E0E, never softer than #161616.
- Include SQL query blocks with yellow keyword highlighting.

**Don't**
- Don't use blue or green accents — ClickHouse's identity is yellow-on-black.
- Don't use gradient yellows or pastel yellows — the neon punchiness (#FAFF69) is the brand.
- Don't soften the edges too much — 6–8px radius is appropriate, 12px+ feels too friendly.
- Don't hide benchmarks behind marketing polish — the numbers ARE the marketing.
- Don't use emojis or playful illustrations; ClickHouse is serious-engineering.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1440px.
- Touch targets: 44px minimum.
- Mobile nav: Drawer from right, #0E0E0E fill, stacked Inter 500 16px links, yellow CTA pill at bottom.
- Content collapse: Benchmark charts stack vertically (one competitor per row); SQL blocks scroll horizontally; hero stat number scales from 128px → 64px.

## 9. Agent Prompt Guide

**Build me a hero section that looks like ClickHouse's**
> Background #0E0E0E. Two-column at 1024px+. Left 50%: H1 in Inter
> Display 88px weight 700 line-height 1.05 color #FAFAFA tracking
> -0.03em "Query billions of rows in milliseconds." Subhead Inter
> 18px color #A0A0A0 max-width 520px. Primary CTA: yellow (#FAFF69)
> fill, #0E0E0E text, 44px 6px radius "Start free cloud trial".
> Secondary: ghost border. Right 50%: a benchmark chart — 3–4
> horizontal bars, ClickHouse full-width yellow, competitors
> proportionally shrunken in #2A2A2A, time labels JetBrains Mono
> 13px right-aligned.

**Build me a benchmark comparison row set**
> Centered container, max-width 960px, #161616 fill section, 64px
> vertical padding. For each row: 48px height, flex layout. Left
> 120px: vendor name Inter 15px 500 color #FAFAFA. Middle: 600px
> bar container, filled proportionally (ClickHouse = 100% yellow
> #FAFF69, others = % of max, #2A2A2A fill). Right 100px: JetBrains
> Mono 14px time label. ClickHouse row highlighted with subtle
> `0 0 24px rgba(250,255,105,0.08)` glow.

**Build me a SQL query callout block**
> Full-width block, #161616 fill, 6px radius, 20/24px padding. Top
> row: file label "analytics.sql" Inter 13px color #A0A0A0, ghost
> copy button right. Main content JetBrains Mono 13px with syntax
> highlighting: SELECT/FROM/WHERE in yellow (#FAFF69), identifiers
> white, string literals muted orange, comments #A0A0A0. Real query
> sample displaying aggregate over 10B rows.
