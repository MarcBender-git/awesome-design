# Uber — DESIGN.md

**URL:** https://uber.com
**Category:** Enterprise & Consumer
**Tagline:** Go anywhere, get anything
**Last extracted:** 2026-04-24

## 1. Visual Theme & Atmosphere
Urban-modern consumer platform. Uber's marketing is aggressively minimal
— stark black/white, edge-to-edge content, a custom sans-serif with
tight tracking (Uber Move), and full-bleed photography of cities at
night, drivers at work, and riders in transit. The mood is "movement
and momentum." Confident, direct, without ornament. Sharp rectangular
corners throughout (0px radius by default), massive H1s, and a
deliberate lack of decorative elements. This is the reference for
consumer-platform brands that want to feel institutional yet kinetic.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FFFFFF      | White canvas                            |
| --surface-secondary   | #F6F6F6      | Soft off-white sections                 |
| --surface-dark        | #000000      | True black canvas (alternate sections)  |
| --surface-elevated    | #FFFFFF      | Cards (rare)                            |
| --text-primary        | #000000      | Body on white                           |
| --text-secondary      | #545454      | Supporting copy                         |
| --text-on-dark        | #FFFFFF      | Body on black                           |
| --accent-primary      | #000000      | Primary CTAs (black)                    |
| --accent-inverse      | #FFFFFF      | Inverse CTAs on black sections          |
| --border-subtle       | #E2E2E2      | Dividers                                |

## 3. Typography Rules
**Font families**
- Display / Headings: Uber Move — self-host (proprietary — condensed geometric sans)
- Body: Uber Move Text — self-host
- Alternate: Geist or Inter (substitute for Uber Move)
- Mono: rare, Inter Mono for technical content

**Hierarchy**
| Level | Font          | Size     | Line-height | Weight | Tracking |
| ----- | ------------- | -------- | ----------- | ------ | -------- |
| H1    | Uber Move     | 56–112px | 1.0         | 700    | -0.02em  |
| H2    | Uber Move     | 32–56px  | 1.05        | 700    | -0.015em |
| H3    | Uber Move     | 20–24px  | 1.2         | 700    | -0.01em  |
| Body  | Uber Move T   | 16–18px  | 1.45        | 400    | 0        |
| Caps  | Uber Move     | 13px     | 1.3         | 700    | +0.04em  |

## 4. Component Stylings
- **Primary button**: 48px height, 0px radius (sharp!), 0/24px padding, Uber Move 500 16px, `#000` fill, white text. Hover: `#2C2C2C`. No shadow.
- **Secondary button**: 48px height, white fill, 1px `#000` border, black text. On black sections: inverse (white fill + black text).
- **Input (hero search)**: 56px height, 0px radius, white fill, 1px `#E2E2E2` border, Uber Move Text 16px placeholder, with a pin-icon prefix for location inputs.
- **Product card**: white fill, 0px radius, 1px `#E2E2E2` border, 32px padding. Hover: border darkens to `#000`. Small motion — 2px translateY.
- **Full-bleed hero image**: cinematic night-city or driver-POV photography, full-width, often with a gradient overlay bottom `linear-gradient(180deg, transparent, rgba(0,0,0,0.6))` for H1 legibility.
- **Navigation**: 72px height, `#000` fill, Uber Move 500 14px white links, right: "Log in" ghost + white pill "Sign up" (inverse on black bg).

## 5. Layout Principles
- Grid: 1280px max container, but many sections go full-bleed (100vw).
- Spacing scale: 4px base (4, 8, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: dramatic — hero images go edge-to-edge; type sections breathe at 96px vertical padding.
- Section rhythm: hero with full-bleed image + massive H1 → 2-col "Ride / Drive / Eat / Business" pillar cards → full-bleed split-image testimonial → application CTA (Sign up to drive / Sign up to ride) → global product grid → footer.

## 6. Depth & Elevation
Shadow-free:
- L0: page (white or `#000`)
- L1: card (white + 1px border)
- L2: hovered — border darkens to `#000` + 2px translateY
- L3: modal `0 8px 24px rgba(0,0,0,0.15)` (rare)
Uber's depth language is flat with subtle motion on hover — shadows are sparse.

## 7. Do's and Don'ts
**Do**
- Use Uber Move (or Geist/Inter substitute) with tight negative tracking — the typography is a signature.
- Use 0px radius corners on ALL elements — Uber's sharpness is the brand.
- Use cinematic full-bleed photography (cities at night, drivers, riders) for hero moments.
- Alternate black and white sections for rhythm — Uber's layouts oscillate.
- Keep UI elements minimalist — let the photography and type do the work.

**Don't**
- Don't round any corners — sharp is the Uber rule.
- Don't use any accent colors — the palette is truly black/white.
- Don't use shadows as a depth language — border and color flip are the tools.
- Don't use soft illustrations or decorative elements; Uber is photographic-literal.
- Don't use centered narrative layouts; Uber leads with left-aligned hierarchy.

## 8. Responsive Behavior
- Breakpoints: 600, 900, 1200, 1600px.
- Touch targets: 48px minimum.
- Mobile nav: hamburger top-right, sheet from top with `#000` fill, stacked Uber Move 500 18px white links.
- Content collapse: full-bleed images stay full-bleed; H1 scales 112 → 40px; 4-col pillar grids collapse to 2-col then 1-col; hero search input stacks on mobile.

## 9. Agent Prompt Guide

**Build me an Uber-style hero**
> Background `#000`. Full-viewport-height section. Full-bleed
> cinematic night-city photograph filling the viewport with a
> bottom-gradient overlay `linear-gradient(180deg, transparent
> 40%, rgba(0,0,0,0.7) 100%)` for text legibility. Container
> 1280px positioned bottom-left with 64px margin. H1 Uber Move
> 96px weight 700 line-height 1.0 color `#FFFFFF` tracking
> -0.02em "Go anywhere". Subhead Uber Move Text 18px `#FFFFFF`
> 70% opacity. Two search inputs below H1: "Pickup location" and
> "Dropoff location", each 56px height, 0px radius, white fill
> with pin icon. Primary CTA `#FFFFFF` fill `#000` text 48px 0px
> radius "See prices".

**Build me an Uber product grid**
> Full-width `#FFFFFF`. H2 Uber Move 56px weight 700 `#000`
> "Explore Uber". 2x2 grid at 1280px, zero gap (edge-to-edge).
> Each tile: 50% width, 0px radius, full-bleed background image
> (Ride / Drive / Eat / Business), dark gradient overlay, H3
> Uber Move 24px white bottom-left + "Learn more →" link in
> white. Hover: image scales(1.05) with overflow hidden, text
> stays anchored.

**Build me an Uber "become a driver" band**
> Full-width 2-col split, 50/50. Left: `#000` fill, 128px
> padding. H2 Uber Move 48px white "Drive when you want, make
> what you need." CTA white pill "Sign up to drive". Right:
> full-bleed photograph of a driver in their car at night, color
> grade toward warm/neutral. No overlay; photography stands
> alone.
