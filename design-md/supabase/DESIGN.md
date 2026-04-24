# Supabase — DESIGN.md

**URL:** https://supabase.com
**Category:** Infrastructure & Observability
**Tagline:** Build in a weekend. Scale to millions.
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Open-source BaaS with an aggressive green signature. Supabase's site reads
like a PostgreSQL console dressed for marketing — deep near-black canvas,
mono-heavy code receipts throughout, and the instantly recognizable
"Supabase green" (#3ECF8E) used for CTAs, status dots, and tasteful accent
strokes. Where Firebase's palette is Google-coded orange-yellow, Supabase
chose green — a colorway that simultaneously signals "go" and "open
source terminal" (think Vim, npm, Homebrew). Copy is terse-technical with
sly humor ("Database, Auth, Edge Functions, Storage. Don't choose.").

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #1C1C1C      | Deep near-black canvas                  |
| --surface-secondary   | #1F1F1F      | Secondary dark sections                 |
| --surface-elevated    | #2A2A2A      | Cards, panels                           |
| --surface-light       | #FFFFFF      | Light mode pricing / docs               |
| --text-primary        | #EDEDED      | Body text on dark                       |
| --text-secondary      | #A1A1A1      | Supporting copy                         |
| --text-on-light       | #1C1C1C      | Text on light                           |
| --accent-primary      | #3ECF8E      | Signature Supabase green                |
| --accent-hover        | #24B47E      | Hover deeper green                      |
| --accent-glow         | rgba(62,207,142,0.15) | Card / button glow              |
| --border-subtle       | #2E2E2E      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Custom Sans or Inter — self-host
- Body: Inter or system-ui — next/font/google
- Mono: JetBrains Mono or Source Code Pro — critical for CLI receipts

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking  |
| ----- | ------------- | ------- | ----------- | ------ | --------- |
| H1    | Custom Sans   | 56–80px | 1.05        | 700    | -0.025em  |
| H2    | Custom Sans   | 36–44px | 1.1         | 700    | -0.02em   |
| H3    | Custom Sans   | 20–24px | 1.3         | 600    | -0.01em   |
| Body  | Inter         | 15–17px | 1.55        | 400    | normal    |
| Mono  | JetBrains Mono| 13–14px | 1.55        | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 40px height, 6px radius, 10/20px padding, Inter 500, green (#3ECF8E) fill, #1C1C1C text. Hover darkens to #24B47E.
- **Secondary button**: Same dimensions, transparent fill, 1px #2E2E2E border, white text. Hover: border tinted green (#3ECF8E at 40% opacity).
- **Card**: #2A2A2A fill, 8px radius, 1px #2E2E2E border, zero shadow, 24–32px padding. Hover: border tinted green + `0 0 24px rgba(62,207,142,0.08)` glow.
- **Code block**: #111111 fill, 6px radius, JetBrains Mono 13px, syntax highlighted (green keywords, #FFD580 strings, #A1A1A1 comments). Copy button top-right in ghost style.
- **Status dot**: 8px circle, green (#3ECF8E), with subtle scale pulse (1 → 1.15 → 1, 2s infinite).
- **Navigation**: 56px height, sticky, deep backdrop blur on scroll. Slim nav links in Inter 500 14px, green "Start your project" pill right-aligned.

## 5. Layout Principles
- Grid: 1280px max container, 12 columns, 24px gutter.
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96).
- Whitespace philosophy: dense-technical with generous hero breathing. Code blocks and product screenshots dominate mid-funnel.
- Section rhythm: dark hero with CLI receipt → product tabs (Database / Auth / Storage / Functions) → architecture diagram → customer logo wall → pricing → CTA band.

## 6. Depth & Elevation
Border-and-glow ladder on dark:
- L0: page (#1C1C1C)
- L1: card (#2A2A2A + 1px #2E2E2E)
- L2: hover — border tinted green + `0 0 24px rgba(62,207,142,0.08)` glow
- L3: modal `0 24px 64px rgba(0,0,0,0.7)` + dark scrim
Shadows are rare; green-tinted borders replace them as the depth cue.

## 7. Do's and Don'ts
**Do**
- Use the exact Supabase green (#3ECF8E) — the brand lives on that hex.
- Show real CLI commands in the hero (`npx supabase init`) with copy buttons.
- Feature the four product pillars as tabs or cards: Database, Auth, Storage, Functions.
- Include a customer carousel — real companies, 32px logos, 60% opacity.
- Use JetBrains Mono for all code, SQL, and identifiers.

**Don't**
- Don't use teal or emerald substitutes — #3ECF8E is the exact shade.
- Don't use blue accents — blue belongs to Firebase and Google.
- Don't overdesign — Supabase is terminal-minimalist, not decorated.
- Don't default to light mode — the dark canvas is the brand.
- Don't animate heavily — one subtle green pulse is the ceiling.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1536px.
- Touch targets: 40px minimum.
- Mobile nav: Drawer from right, #1C1C1C fill, stacked Inter 500 16px links, green CTA pill at bottom.
- Content collapse: Code blocks scroll horizontally on mobile; product tabs collapse to a stacked vertical list at 768px.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Supabase's**
> Background #1C1C1C with `radial-gradient(ellipse at top-right,
> rgba(62,207,142,0.08) 0%, transparent 50%)`. Two-column at 1024px+.
> Left 50%: H1 in custom sans 72px weight 700 line-height 1.05 color
> #EDEDED tracking -0.025em "Build in a weekend. Scale to millions."
> Subhead Inter 18px color #A1A1A1 max-width 480px. Primary CTA:
> green (#3ECF8E) fill, #1C1C1C text, 40px 6px radius "Start your
> project". Secondary ghost "Request a demo". Right 50%: a terminal
> card — #111111 fill, 8px radius, macOS traffic lights top-left,
> JetBrains Mono 13px showing `npx supabase init` with output lines.

**Build me a product tab strip like Supabase's**
> Row of 4 tabs: Database, Auth, Storage, Functions. Active tab has
> a green (#3ECF8E) 2px bottom border, Inter 500 15px white text;
> inactive tabs color #A1A1A1. Below: a card #2A2A2A fill, 8px
> radius, 1px #2E2E2E border, 32px padding, two-column layout (copy
> left 40%, screenshot right 60%). H3 Inter Display 24px 600 color
> #EDEDED, body Inter 15px color #A1A1A1, "Learn more →" link in
> green text.

**Build me a terminal-style status callout**
> Inline block, full-width. 6px radius, #111111 fill, 1px #2E2E2E
> border, 12/16px padding. Leading green (#3ECF8E) 8px circle with
> pulse animation (scale 1 → 1.15 → 1, 2s infinite). Main text in
> JetBrains Mono 13px color #EDEDED. Timestamp right-aligned in
> JetBrains Mono 12px color #A1A1A1.
