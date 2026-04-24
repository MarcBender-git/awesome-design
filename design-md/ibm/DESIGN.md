# IBM — DESIGN.md

**URL:** https://ibm.com
**Category:** Enterprise & Consumer
**Tagline:** Let's create a smarter world
**Last extracted:** 2026-04-24

## 1. Visual Theme & Atmosphere
The gold-standard enterprise brand expression. IBM's marketing runs on
the Carbon Design System — a structured, institutional, blue-chip
aesthetic with IBM Plex typography (their proprietary type family),
signature IBM blue (#0F62FE), and rigorously gridded layouts that
never break alignment. The mood is "serious, intelligent, and
long-game." Confident without shouting. Every element is aligned to an
8-grid. Sharp corners — IBM Carbon explicitly avoids rounded buttons.
Content density is high but never messy. This is the reference for
enterprise-B2B.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FFFFFF      | White canvas                            |
| --surface-secondary   | #F4F4F4      | Subtle gray sections                    |
| --surface-dark        | #161616      | Dark Gray-100 sections                  |
| --surface-blue        | #0F62FE      | IBM blue accent sections                |
| --surface-elevated    | #FFFFFF      | Cards                                   |
| --text-primary        | #161616      | Body text (Gray-100)                    |
| --text-secondary      | #525252      | Supporting (Gray-70)                    |
| --text-tertiary       | #6F6F6F      | Muted (Gray-60)                         |
| --text-on-dark        | #F4F4F4      | Body on dark                            |
| --accent-primary      | #0F62FE      | IBM signature blue                      |
| --accent-hover        | #0353E9      | Hover darker blue                       |
| --border-subtle       | #E0E0E0      | Dividers (Gray-20)                      |

## 3. Typography Rules
**Font families**
- Display / Headings: IBM Plex Sans — self-host (IBM's own family)
- Body: IBM Plex Sans — self-host
- Serif (rare, editorial moments): IBM Plex Serif
- Mono: IBM Plex Mono — for code / data

**Hierarchy**
| Level | Font          | Size     | Line-height | Weight | Tracking |
| ----- | ------------- | -------- | ----------- | ------ | -------- |
| H1    | Plex Sans     | 54–84px  | 1.1         | 300    | 0        |
| H2    | Plex Sans     | 32–54px  | 1.15        | 300    | 0        |
| H3    | Plex Sans     | 20–28px  | 1.3         | 600    | 0        |
| Body  | Plex Sans     | 16–18px  | 1.55        | 400    | 0        |
| Caps  | Plex Sans     | 12px     | 1.3         | 600    | +0.16em  |
| Mono  | Plex Mono     | 13–14px  | 1.5         | 500    | 0        |

**Note:** IBM uses LIGHT (300) weight for H1/H2 — counterintuitive but load-bearing. Creates the "institutional" feel.

## 4. Component Stylings
- **Primary button**: 48px height, 0px radius (sharp!), 0/16px padding, Plex Sans 400 14px, `#0F62FE` fill, white text. Hover: `#0353E9` fill. No shadow. Arrow glyph `→` after label.
- **Secondary button**: 48px height, transparent fill, 1px `#161616` border, dark text, zero radius.
- **Tertiary button**: 48px height, ghost, `#0F62FE` text only with `→` glyph.
- **Card**: white fill, 0px radius (sharp), 1px `#E0E0E0` border, 32px padding. Hover: border darkens to `#161616`.
- **Grid line**: persistent 1px `rgba(0,0,0,0.05)` Carbon grid lines, 8-col grid visible on background in some sections.
- **Navigation**: 48px height (IBM-short), sticky, `#161616` dark fill, Plex Sans 400 14px white links in a row separated by horizontal rules.

## 5. Layout Principles
- Grid: Carbon 16-column grid, 32px gutter at 1584px max width. 2-column / 8-column content splits are dominant.
- Spacing scale: 4px base (2, 4, 8, 12, 16, 24, 32, 40, 48, 64, 96, 128, 160).
- Whitespace philosophy: structured — every element snaps to grid; 32px margins are universal; rhythm is predictable and disciplined.
- Section rhythm: hero with 2-col split (copy left, imagery right) → capability grid (4-col) → case studies in 2-col editorial → newsletter CTA → massive sitemap footer.

## 6. Depth & Elevation
Zero shadow (Carbon's rule):
- L0: page (white or `#F4F4F4`)
- L1: card (white + 1px `#E0E0E0`)
- L2: hovered — border darkens to `#161616`
- L3: modal — 1px `#161616` border only, no shadow
Carbon is explicitly anti-shadow — depth comes from border weight and color.

## 7. Do's and Don'ts
**Do**
- Use IBM Plex Sans (or equivalent Plex-family fallback) — it's the IBM voice.
- Use LIGHT (300) weight for H1/H2 — it's the institutional signature.
- Use sharp 0px radius buttons and cards — Carbon's anti-rounded principle.
- Use 16-col grid with 32px gutter — never collapse to 12-col marketing default.
- Use `→` arrow glyph after every CTA label — Carbon's pattern.

**Don't**
- Don't round any corners — sharp is the language.
- Don't use shadows — borders only.
- Don't use heavy (700+) weights for display — lightness is institutional.
- Don't use warm accent colors; IBM blue is the only accent.
- Don't break the grid — every element snaps.

## 8. Responsive Behavior
- Breakpoints: Carbon-specific: 320, 672, 1056, 1312, 1584px.
- Touch targets: 48px (Carbon spec).
- Mobile nav: slide from left, `#161616` fill, stacked Plex Sans 400 16px links with arrow glyphs.
- Content collapse: 16-col grid collapses 16 → 8 → 4 → 2; 2-col hero splits stack; card grids collapse proportionally.

## 9. Agent Prompt Guide

**Build me a hero section that looks like IBM's**
> Background `#FFFFFF`. Container max-width 1584px, Carbon 16-col
> grid, 32px gutter. 2-col split: left 8 cols, right 8 cols.
> Left: small tracked caps label `#525252` "CONSULTING" Plex Sans
> 12px +0.16em. H1 Plex Sans 72px weight 300 line-height 1.1
> color `#161616` tracking 0 (no negative). Subhead Plex Sans 18px
> color `#525252` max 40ch. Primary CTA `#0F62FE` fill white text
> 48px 0px radius "Explore consulting →". Right: full-bleed
> product photography or abstract illustration.

**Build me an IBM capability grid**
> Full-width `#FFFFFF`. Container 1584px, Carbon grid. 4-col grid
> at 1056px. Each card: white fill, 0px radius, 1px `#E0E0E0`
> border, 32px padding. Small caps label top Plex Sans 12px
> +0.16em `#525252` "CATEGORY". H3 Plex Sans 28px weight 600
> `#161616` tracking 0. Body Plex Sans 16px `#525252`. Bottom:
> text-only "Learn more →" link `#0F62FE`. Hover: border darkens
> to `#161616`.

**Build me an IBM case-study row**
> Container 1584px, Carbon grid. Full-bleed 2-col split (8 cols
> image, 8 cols copy). Left: full-bleed case-study photograph.
> Right: small caps label "CASE STUDY" + H2 Plex Sans 44px weight
> 300 `#161616` + Plex Sans 17px body `#525252` + Plex Sans 16px
> "Read the case study →" link `#0F62FE`. 32px gutter between
> columns. Repeats for additional case studies with alternating
> left/right image positioning.
