# Arc — DESIGN.md

**URL:** https://arc.net
**Category:** SaaS & Productivity
**Tagline:** A better way to use the internet
**Last extracted:** 2026-04-24

## 1. Visual Theme & Atmosphere
Playful-premium consumer software. Arc (by The Browser Company) is one
of the boldest brand expressions in SaaS — rainbow-spectrum gradients,
illustrated whimsical vignettes, hand-drawn marginalia, generous serif
type mixed with friendly sans, and heavy animation throughout. The mood
is "software that has a soul." Optimistic, humanist, a rebuke to Chrome's
clinical UI. Signature move: the spectrum-gradient (peach → pink → blue
→ teal) appears as bands, sidebar mode backgrounds, and hover states.
Every section has personality — marginalia, doodles, or animated
illustrations.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FDFBF5      | Warm paper-cream canvas                 |
| --surface-secondary   | #FFFFFF      | White sections                          |
| --surface-dark        | #16161A      | Dark sections (video demos)             |
| --surface-elevated    | #FFFFFF      | Cards                                   |
| --text-primary        | #16161A      | Body text                               |
| --text-secondary      | #6A6A70      | Supporting copy                         |
| --text-on-dark        | #FDFBF5      | Body on dark                            |
| --accent-primary      | #FF6B35      | Signature Arc warm orange (CTAs)        |
| --spectrum-peach      | #FFB897      | Spectrum gradient stop 1                |
| --spectrum-pink       | #FF8FB8      | Spectrum gradient stop 2                |
| --spectrum-violet     | #B58FFF      | Spectrum gradient stop 3                |
| --spectrum-blue       | #6FA8FF      | Spectrum gradient stop 4                |
| --spectrum-teal       | #6FE5D9      | Spectrum gradient stop 5                |
| --border-subtle       | #E8E4D8      | Dividers on cream                       |

## 3. Typography Rules
**Font families**
- Display / Headings: GT Super Display — self-host (chunky editorial serif)
- Body: Inter or custom Arc sans — next/font/google
- Hand-drawn accent: Caveat or custom script — for marginalia
- Mono: JetBrains Mono — rare

**Hierarchy**
| Level | Font         | Size    | Line-height | Weight | Tracking  |
| ----- | ------------ | ------- | ----------- | ------ | --------- |
| H1    | GT Super     | 64–112px| 0.95        | 600    | -0.02em   |
| H2    | GT Super     | 40–56px | 1.0         | 600    | -0.015em  |
| H3    | Inter        | 22–26px | 1.3         | 600    | -0.01em   |
| Body  | Inter        | 17–19px | 1.6         | 400    | -0.005em  |
| Script| Caveat       | 18–32px | 1.2         | 500    | normal    |
| Mono  | JetBrains M. | 13–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 48px height, 24px radius (pill), 0/28px padding, Inter 600 16px, spectrum gradient fill OR `#FF6B35` orange fill, white text. Hover: animated gradient rotation.
- **Secondary button**: 48px height, pill, white fill, 1.5px `#16161A` border, dark text.
- **Spectrum gradient band**: `linear-gradient(90deg, #FFB897 0%, #FF8FB8 25%, #B58FFF 50%, #6FA8FF 75%, #6FE5D9 100%)` — used as top-of-section accent stripe, button fills, or the sidebar-mode hero mockup background.
- **Illustrated vignette**: custom hand-drawn SVG illustrations, flat-ish with soft gradients, featuring browser elements anthropomorphized (tab with a face, sidebar with a personality).
- **Marginalia / script annotation**: Caveat script font at 18–24px, in muted `#16161A` or spectrum color, often with a hand-drawn arrow pointing to a feature.
- **Navigation**: 72px height, sticky with cream backdrop blur. Inter 500 15px nav links (sometimes with Caveat annotations nearby), right: orange `#FF6B35` pill "Download Arc".

## 5. Layout Principles
- Grid: 1320px max container, 12 columns, 32px gutter.
- Spacing scale: 8px base (8, 16, 24, 32, 48, 64, 96, 128, 160).
- Whitespace philosophy: generous and rhythmic — sections alternate quiet editorial moments with exuberant illustrated ones.
- Section rhythm: hero with large serif H1 + spectrum band → "Let the internet be fun again" feature band with illustrations → browser screenshot showcase in perspective → spaces/sidebar deep-dive → "Made by The Browser Company" founder note with handwriting → download CTA.

## 6. Depth & Elevation
Soft, illustrative depth:
- L0: page (cream `#FDFBF5`)
- L1: card (white + 1px `#E8E4D8`)
- L2: hovered `0 12px 32px rgba(22,22,26,0.08)` soft lift
- L3: hero browser mockup `0 48px 96px rgba(22,22,26,0.15), 0 16px 32px rgba(22,22,26,0.08)` dramatic
Illustrations themselves have no shadows; they sit like printed art.

## 7. Do's and Don'ts
**Do**
- Use the spectrum gradient (peach → pink → violet → blue → teal) as a signature moment — once per page, typically the hero or a feature band.
- Pair chunky serif H1 (GT Super) with clean sans body (Inter).
- Include hand-drawn script marginalia (Caveat) with arrows or underlines — brand personality.
- Render the browser itself in perspective as the product-hero.
- Write copy with warmth and personality — avoid corporate tone.

**Don't**
- Don't overuse the spectrum gradient — once or twice per page, not on every element.
- Don't use strict grid alignment for all elements; Arc breaks the grid with illustrations.
- Don't use Chrome-style clinical language; Arc's voice is literary.
- Don't use square CTAs; pill-radius (24px) is the language.
- Don't use black `#000`; near-black `#16161A` preserves the warm feel.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1440px.
- Touch targets: 48px (matches pill height).
- Mobile nav: sheet from top, cream fill, stacked Inter 500 18px links, orange pill CTA at bottom.
- Content collapse: spectrum gradient bands stay but reduce in height; illustrations scale to ~70% viewport width; chunky H1 scales 112 → 48px; marginalia hides below 768px (optional).

## 9. Agent Prompt Guide

**Build me a hero that looks like Arc's**
> Background `#FDFBF5` cream. Top: full-width spectrum gradient
> stripe 80px tall `linear-gradient(90deg, #FFB897, #FF8FB8,
> #B58FFF, #6FA8FF, #6FE5D9)`. Container 1320px centered. H1 GT
> Super 104px weight 600 line-height 0.95 color `#16161A` tracking
> -0.02em "A better way to use the internet". Caveat script
> annotation nearby at 24px, maybe "← made with love in NYC" with
> hand-drawn arrow. Subhead Inter 19px `#6A6A70` max-width 520px.
> Primary CTA `#FF6B35` fill white text 48px pill "Download for
> Mac". Below: perspective mockup of the Arc browser showing a
> sidebar with multiple spaces, each space color-coded from the
> spectrum palette.

**Build me an Arc feature-band with illustrated vignette**
> Full-width cream `#FDFBF5`, 160px vertical padding. 2-col at
> 1024px. Left 50%: illustrated vignette — a hand-drawn tab
> character with a face, maybe peering over a stack of browser
> windows, spectrum palette colors. Right 50%: H2 GT Super 52px
> weight 600 `#16161A`. Body Inter 18px `#6A6A70` max 52ch.
> "Learn more →" link in orange `#FF6B35`.

**Build me an Arc "founders letter" section**
> Cream background. Container narrow 720px centered. Caveat 28px
> "A note from our founders" script header. Body Inter 18px
> `#16161A` line-height 1.7, 56ch column width. Signature at
> bottom: small handwritten-style "— Josh & Hursh" in Caveat 22px.
> Optional: scanned signature SVG glyph beneath. No CTA — this
> section is editorial.
