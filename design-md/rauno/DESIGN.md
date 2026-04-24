# Rauno Freiberg — DESIGN.md

**URL:** https://rauno.me
**Category:** Design-Forward Portfolios
**Tagline:** Design engineer at Vercel
**Last extracted:** 2026-04-24

## 1. Visual Theme & Atmosphere
The reference portfolio for "design engineer" as a discipline. Rauno's
site is minimal-experimental — a near-black canvas, monospaced and
humanist-sans typography pairing, an obsession with micro-interaction
detail, and a collection of interactive playgrounds embedded as
in-page experiments (scroll-linked canvas, hover-parallax, snapping
carousels). The mood is "craftsperson's notebook left open." Restrained,
precise, slightly cold, relentlessly detailed. Every element has been
inspected, optimized, and refined. Signature move: hover interactions
that feel sub-16ms — tactile, responsive, physical.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #0A0A0A      | Near-black canvas                       |
| --surface-secondary   | #121212      | Secondary dark                          |
| --surface-elevated    | #191919      | Cards, elevated content                 |
| --text-primary        | #EFEFEF      | Body text (off-white)                   |
| --text-secondary      | #888888      | Supporting copy                         |
| --text-tertiary       | #555555      | Muted metadata                          |
| --accent-primary      | #FFFFFF      | Subtle highlights, hover states         |
| --accent-subtle       | #2A2A2A      | Interactive-element backgrounds         |
| --border-subtle       | #1F1F1F      | Dividers                                |

## 3. Typography Rules
**Font families**
- Display / Headings: Geist or Inter Display — self-host / next-font
- Body: Geist Text or Inter — self-host / next-font
- Mono: Geist Mono or iA Writer Mono — for metadata, timestamps, inline tech
- Serif (rare): Tiempos or EB Garamond — for quoted emphasis

**Hierarchy**
| Level | Font         | Size    | Line-height | Weight | Tracking  |
| ----- | ------------ | ------- | ----------- | ------ | --------- |
| H1    | Geist        | 32–48px | 1.1         | 500    | -0.02em   |
| H2    | Geist        | 22–28px | 1.2         | 500    | -0.015em  |
| H3    | Geist        | 17–19px | 1.3         | 600    | -0.01em   |
| Body  | Geist Text   | 15–17px | 1.6         | 400    | -0.005em  |
| Mono  | Geist Mono   | 12–13px | 1.5         | 400    | 0         |

**Note:** Rauno's H1 is deliberately small — the site isn't about shouting; it's about signal-to-noise.

## 4. Component Stylings
- **Primary button**: 32px height, 6px radius, 0/12px padding, Geist 500 14px, `rgba(255,255,255,0.08)` fill, 1px `rgba(255,255,255,0.1)` inner border, white text. Hover: fill brightens to `rgba(255,255,255,0.14)`.
- **Ghost link**: no button chrome. Inline text with dotted-underline hover that animates.
- **Project card**: `#191919` fill, 8px radius, zero border, 24px padding. Hover: subtle scale(1.01) + border appears.
- **Interactive playground**: embedded experiment — a live canvas / hover-reactive component occupying a ~400px tall block. Uses `framer-motion` or custom canvas with spring physics.
- **Metadata row**: Geist Mono 12px `#555` with em-dash separators. Example: `2024 — Design Engineering — 6 min read`.
- **Navigation**: minimal — site-name anchor top-left, small nav links right in Geist 500 14px, often just "writing", "work", "experiments".

## 5. Layout Principles
- Grid: 680px max container (narrow — reading-optimized), single-column reading with occasional 2-col experiment blocks.
- Spacing scale: 4px base (4, 8, 16, 24, 32, 48, 64).
- Whitespace philosophy: reading-optimized, monospace-inflected. Not a landing page — a portfolio-as-journal.
- Section rhythm: top bio block → project/writing list with metadata → inline interactive playgrounds → footer with social links and contact.

## 6. Depth & Elevation
Almost no shadow; depth is color and scale:
- L0: page (`#0A0A0A`)
- L1: card (`#191919`)
- L2: hovered — scale(1.01), subtle border `rgba(255,255,255,0.08)`
- L3: modal / lightbox `0 24px 48px rgba(0,0,0,0.8)` (rare)
Depth is about motion and micro-scale, not CSS shadow.

## 7. Do's and Don'ts
**Do**
- Use a narrow 680px content column — reading comfort over dashboard density.
- Pair Geist sans with Geist Mono for metadata.
- Embed interactive playgrounds as inline content, not as standalone pages.
- Optimize hover interactions to feel sub-16ms — use CSS transforms, never layout shifts.
- Use monospace metadata rows with em-dash separators (`2024 — Writing — 6 min read`).

**Don't**
- Don't design a traditional hero with giant H1 and CTAs — Rauno's hero is a small bio.
- Don't use multi-column layouts — the site is single-column-dominant.
- Don't use heavy imagery; the experiments and typography are the art.
- Don't over-animate; interactions are quick and purposeful.
- Don't use serif display for headlines; sans is the voice.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024px.
- Touch targets: 40px minimum.
- Mobile nav: minimalist — text links remain in horizontal row, no drawer needed.
- Content collapse: 680px column becomes 92% viewport width; interactive playgrounds scale down proportionally but retain interactivity; metadata rows remain mono on mobile.

## 9. Agent Prompt Guide

> These prompts pivot from standard SaaS hero/feature/CTA to PORTFOLIO-native
> patterns: project grids, interactive playgrounds, and writing lists.

**Build me a project-card list in Rauno's style**
> Background `#0A0A0A`. Container max-width 680px centered. Each
> project entry is a flex row: left-aligned project title in Geist
> 18px weight 500 color `#EFEFEF`, right-aligned metadata in Geist
> Mono 12px `#555` with em-dash separators ("2024 — Design Eng —
> Vercel"). Separator: 1px `#1F1F1F` divider between entries.
> Hover: row background shifts to `rgba(255,255,255,0.02)` and
> title text gains a subtle `text-decoration: underline` with an
> animated offset.

**Build me an inline interactive playground block**
> Full-width block inside the 680px column. Background `#121212`,
> 8px radius, 24px padding, 400px tall. Inside: a hover-reactive
> canvas or spring-animated component (e.g., a cursor-following
> dot, a scroll-linked SVG morph, or a drag-able physics toy).
> Small caption below in Geist Mono 12px `#888` describing the
> effect ("Cursor-tracked with spring damping 18, stiffness 180").

**Build me a minimal portfolio bio hero**
> Background `#0A0A0A`. Container max-width 680px, 64px top
> padding. Small site name link top Geist 500 14px `#EFEFEF`.
> Main bio block: H1 Geist 32px weight 500 `#EFEFEF` tracking
> -0.02em "Rauno Freiberg — design engineer at Vercel". Body
> Geist Text 16px `#888` 2-3 lines. Below: inline link row in
> Geist Mono 13px with em-dash separators ("writing — work —
> experiments — email").
