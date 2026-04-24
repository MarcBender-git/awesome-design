# Pitch — DESIGN.md

**URL:** https://pitch.com
**Category:** SaaS & Productivity
**Tagline:** Presentation software for modern teams
**Last extracted:** 2026-04-24

## 1. Visual Theme & Atmosphere
Bold-creative SaaS. Pitch is a presentation tool that markets itself with
the same visual confidence it hopes you'll use to make decks — vibrant
color, chunky typography, animation-heavy hero with slides scrubbing
through in perspective, and high-contrast editorial typography. The mood
is "the design team's favorite business tool." Premium-playful. The hero
often features a 3D perspective deck stack animating forward, each slide
rendered pixel-accurate with real Pitch templates. The brand leans into
creative confidence with bold off-black canvas and neon yellow/green
accents.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #0A0A0A      | Near-black canvas                       |
| --surface-secondary   | #141414      | Dark sections                           |
| --surface-light       | #FAFAF7      | Light-mode sections (feature bands)     |
| --surface-elevated    | #1A1A1A      | Cards                                   |
| --text-primary        | #FAFAF7      | Body text on dark                       |
| --text-secondary      | #9A9A98      | Supporting copy                         |
| --text-on-light       | #0A0A0A      | Text on light bands                     |
| --accent-primary      | #D7FA55      | Signature neon yellow-green (Pitch)     |
| --accent-pink         | #FF5EA3      | Secondary hot pink                      |
| --accent-purple       | #A185FF      | Tertiary pastel purple                  |
| --accent-orange       | #FF7A3D      | Tertiary hot orange                     |
| --border-subtle       | #2A2A2A      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: GT Super Display or National 2 — self-host (heavy editorial serif with chunky weights)
- Body: Inter or National 2 Text — next/font/google
- Mono: Fira Code — for code snippets (rare)

**Hierarchy**
| Level | Font         | Size     | Line-height | Weight | Tracking |
| ----- | ------------ | -------- | ----------- | ------ | -------- |
| H1    | GT Super     | 64–120px | 0.95        | 700    | -0.025em |
| H2    | GT Super     | 40–60px  | 1.0         | 700    | -0.02em  |
| H3    | Inter        | 22–28px  | 1.2         | 700    | -0.015em |
| Body  | Inter        | 16–18px  | 1.55        | 400    | -0.005em |
| Mono  | Fira Code    | 13–14px  | 1.5         | 500    | normal   |

## 4. Component Stylings
- **Primary button**: 48px height, 24px radius (pill), 0/24px padding, Inter 600 15px, `#D7FA55` fill, `#0A0A0A` text. Hover: 95% brightness. No shadow.
- **Secondary button**: 48px height, pill, transparent fill, 1px `#FAFAF7` border, light text.
- **Deck slide card**: slide aspect ratio 16:9, white or brand-color fill, 12px radius, layered shadow `0 24px 48px rgba(0,0,0,0.5)`, content rendered pixel-accurate (title + subtitle + image or chart).
- **Deck stack (hero artifact)**: 3–4 slide cards in perspective, each rotated -8deg on X + 4deg on Y, staggered Z translate, animating forward on scroll.
- **Color accent chip**: 24px diameter circle, fills from palette (yellow/pink/purple/orange), used as decorative punctuation in copy.
- **Navigation**: 64px height, sticky, transparent with backdrop blur. National 500 15px nav links, right: yellow-green pill "Start free".

## 5. Layout Principles
- Grid: 1320px max container, 12 columns, 32px gutter.
- Spacing scale: 8px base (8, 16, 24, 32, 48, 64, 96, 128, 160).
- Whitespace philosophy: dramatic — sections alternate dense deck stacks with generous empty space.
- Section rhythm: hero with animated deck stack → "built for collaboration" dark band → customer decks showcase (carousel or masonry of real customer slides) → feature grid on light background → template library → pricing → big CTA.

## 6. Depth & Elevation
Cinematic shadow on deck cards, flat elsewhere:
- L0: page (`#0A0A0A` or `#FAFAF7` alt)
- L1: card (`#1A1A1A` or white + 1px border)
- L2: deck card `0 24px 48px rgba(0,0,0,0.5)` on dark, `0 16px 32px rgba(0,0,0,0.15)` on light
- L3: hovered deck — scale(1.03) + shadow depth increase
Non-deck elements stay flat; depth belongs to the decks.

## 7. Do's and Don'ts
**Do**
- Use neon yellow-green `#D7FA55` as the primary CTA — it's the brand hero color.
- Render real slide templates in the deck stack — pixel-accurate, not wireframed.
- Use chunky serif (GT Super or similar) for H1; the weight + slight vertical-compression is distinctive.
- Alternate light and dark sections aggressively — Pitch's page rhythm is high-contrast.
- Use 3D perspective transforms on the hero deck stack (`perspective(1200px) rotateX(-8deg) rotateY(4deg)`).

**Don't**
- Don't use muted colors; Pitch embraces saturation.
- Don't use Inter for H1 — the serif makes the editorial character work.
- Don't skip the perspective on the deck stack; flat 2D slides feel generic.
- Don't use hot-pink as primary CTA; it's accent-only.
- Don't add soft illustrative decoration — the slides ARE the decoration.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1440px.
- Touch targets: 48px (matches pill height).
- Mobile nav: sheet from top, `#0A0A0A` fill, stacked Inter 500 18px links, yellow-green pill CTA at bottom.
- Content collapse: deck stack flattens to single featured slide at 768px; chunky H1 scales 120 → 56px; template masonry collapses to single column.

## 9. Agent Prompt Guide

**Build me a hero that looks like Pitch's**
> Background `#0A0A0A`. Container max-width 1320px centered. H1 GT
> Super 112px weight 700 line-height 0.95 color `#FAFAF7` tracking
> -0.025em, 2 lines max. Subhead Inter 19px color `#9A9A98` max-
> width 520px. Primary CTA `#D7FA55` fill `#0A0A0A` text 48px pill
> "Start for free". Secondary: ghost pill "Talk to sales". Right
> side: 3-slide deck stack in perspective — `perspective(1200px)
> rotateX(-8deg) rotateY(4deg)`, each slide 16:9, 12px radius, `0
> 24px 48px rgba(0,0,0,0.5)`, staggered 40px translateZ, animating
> slowly forward on scroll.

**Build me a Pitch deck-showcase masonry**
> Full-width light band `#FAFAF7`. H2 GT Super 56px weight 700 `#0A0A0A`
> "Decks our customers made". Masonry grid, 3 columns at 1280px, 16px
> gutter. Each card: 16:9 ratio, 12px radius, pixel-accurate slide
> preview from real customer decks, `0 16px 32px rgba(0,0,0,0.15)`
> shadow. Hover: scale(1.03) + shadow deepens.

**Build me a Pitch feature band on light**
> Full-width `#FAFAF7`. H2 GT Super 48px `#0A0A0A`. 3-col feature
> grid: each tile has a colorful accent chip (palette circle) above
> the H3. H3 Inter 24px `#0A0A0A`. Body Inter 16px `#4A4A4A`. Each
> tile gets a different accent color from the palette — yellow,
> pink, purple, orange.
