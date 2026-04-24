# Plain — DESIGN.md

**URL:** https://plain.com
**Category:** SaaS & Productivity
**Tagline:** The support tool for modern business
**Last extracted:** 2026-04-24

## 1. Visual Theme & Atmosphere
Editorial warmth in a category (support tooling) known for clinical dashboards.
Plain's site is a deliberate rejection of Zendesk/Intercom visual language —
warm cream canvas, editorial serif display, generous whitespace, illustrations
drawn with intention rather than stock. The mood is "a support tool designed
by people who hate most support tools." Calm, grown-up, human. A single soft
green accent, restrained typography pairing, and illustrated vignettes that
feel closer to The New Yorker than a B2B landing. Classy.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #F7F3EC      | Warm cream canvas (signature)           |
| --surface-secondary   | #FFFFFF      | White sections                          |
| --surface-dark        | #151515      | Dark sections                           |
| --surface-elevated    | #FFFFFF      | Cards                                   |
| --text-primary        | #151515      | Body text (near-black)                  |
| --text-secondary      | #6A6A6A      | Supporting copy                         |
| --text-on-dark        | #F7F3EC      | Body on dark                            |
| --accent-primary      | #21573E      | Signature Plain green (deep)            |
| --accent-soft         | #B9D9B2      | Soft green highlight                    |
| --accent-warm         | #E8A87C      | Warm terracotta secondary               |
| --border-subtle       | #E8E0D0      | Dividers on cream                       |

## 3. Typography Rules
**Font families**
- Display / Headings: Söhne Breit or Tiempos Text — self-host (editorial serif)
- Body: Söhne or Inter — self-host / next-font substitute
- Mono: JetBrains Mono — rare; for email IDs

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking  |
| ----- | ------------- | ------- | ----------- | ------ | --------- |
| H1    | Tiempos Text  | 56–88px | 1.0         | 400    | -0.02em   |
| H2    | Tiempos Text  | 32–44px | 1.1         | 400    | -0.015em  |
| H3    | Söhne         | 20–24px | 1.3         | 600    | -0.01em   |
| Body  | Söhne / Inter | 16–18px | 1.6         | 400    | -0.005em  |
| Mono  | JetBrains M.  | 13–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 46px height, 23px radius (pill), 0/24px padding, Söhne 600 15px, `#151515` fill, `#F7F3EC` text. Hover: `#21573E` fill.
- **Secondary button**: 46px height, pill radius, transparent fill, 1px `#151515` border, dark text.
- **Quote card**: cream-dark fill (`#FFFFFF`), 16px radius, 1px `#E8E0D0` border, 40px padding, editorial quote mark glyph in soft green top-left at 72px.
- **Illustration**: hand-drawn style, warm palette, often featuring people or objects — terracotta, cream, green strokes. Placed asymmetrically adjacent to copy blocks.
- **Navigation**: 72px height, non-sticky at top (becomes sticky on scroll with cream backdrop blur). Söhne 500 15px nav links, right: "Log in" ghost + black pill "Get started".
- **Chat message mockup**: white fill, 14px radius, 1px `#E8E0D0` border, 20px padding, sender avatar 32px round, name Söhne 500 14px, message body Söhne 15px, reaction emoji pills.

## 5. Layout Principles
- Grid: 1200px max container, 12 columns, 32px gutter.
- Spacing scale: 8px base (8, 16, 24, 32, 48, 64, 96, 128, 160).
- Whitespace philosophy: editorial-generous. Sections breathe at 128–160px vertical padding.
- Section rhythm: hero with serif H1 + illustrated vignette → customer quote with dramatic serif → feature grid with hand-drawn icons → pricing → warm CTA band.

## 6. Depth & Elevation
Minimal shadows, border-forward:
- L0: page (`#F7F3EC` cream)
- L1: card (white + 1px `#E8E0D0`)
- L2: hovered — border darkens to `#D4CAB5`
- L3: modal `0 24px 48px rgba(21,21,21,0.15)` + cream scrim
Illustrations have no shadow; they sit on the canvas as if printed.

## 7. Do's and Don'ts
**Do**
- Use cream canvas `#F7F3EC` — Plain without cream is not Plain.
- Pair a serif display (Tiempos Text) with a humanist sans (Söhne / Inter).
- Use pill-radius CTAs (23px) — never square or soft-square.
- Include hand-drawn illustrations where stock photos would usually go.
- Write copy with warmth — "Plain is here because support should feel human."

**Don't**
- Don't use saturated colors; the palette is muted throughout.
- Don't use sans-serif for H1 — the serif is the brand voice.
- Don't use soft Gaussian shadows under cards — borders do the work.
- Don't use stock imagery of customer service agents; illustrations only.
- Don't center-align the hero; lean editorial with H1 left.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280px.
- Touch targets: 46px minimum (matches button height).
- Mobile nav: sheet from right, `#F7F3EC` fill, stacked Söhne 500 18px links, black pill CTA at bottom.
- Content collapse: illustrations scale to 60% width on mobile, often repositioning below copy rather than beside it. Serif H1 scales 88 → 48px.

## 9. Agent Prompt Guide

**Build me a hero that looks like Plain's**
> Background `#F7F3EC` cream. Container max-width 1200px centered,
> 128px top padding. 2-col layout at 1024px. Left: H1 Tiempos Text
> 80px weight 400 line-height 1.0 color `#151515` tracking -0.02em.
> Subhead Söhne 18px color `#6A6A6A` max-width 44ch. Primary CTA
> `#151515` fill `#F7F3EC` text 46px pill radius 23px "Get started".
> Secondary: ghost pill "Talk to us". Right 50%: hand-drawn
> illustration vignette — maybe a person at a desk, terracotta and
> green strokes, cream background, no shadow.

**Build me a customer quote card like Plain's**
> White fill, 16px radius, 1px `#E8E0D0` border, 48px padding. Top-
> left: large serif-style quote mark glyph (open-double-quote) in
> soft green `#21573E` at 72px. Main quote: Tiempos Text 28px weight
> 400 color `#151515` tracking -0.01em, 3-line max. Below: avatar
> 48px round + name Söhne 500 15px + role Söhne 14px `#6A6A6A`.

**Build me a Plain CTA band**
> Full-width dark `#151515` OR cream — test both; Plain alternates.
> 128px vertical padding. Left-aligned H2 Tiempos Text 48px weight
> 400 color `#F7F3EC` if dark, `#151515` if cream. Single pill CTA
> opposite color. Tiny illustration or soft-green underline flourish
> beneath the H2.
