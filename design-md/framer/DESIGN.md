# Framer — DESIGN.md

**URL:** https://framer.com
**Category:** Design & Creative
**Tagline:** The magic starts with a prompt.
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Built-in-Framer, obviously. The site is itself a Framer production — which
means it's the showcase: parallax scrolls, holo-shader gradients, cursor-
following spotlight effects, and component hero elements that tilt and
respond to pointer movement. The palette blends a deep dark canvas with a
signature cyan-teal highlight (#35E2EB) that appears on holographic
gradients and interactive surface hints. Animation is the site's thesis —
every section demonstrates something you can build in Framer. The mood is
"design tool as art-piece," confident and cinematic. Voice leans magical
("The magic starts with a prompt").

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #0A0A0B      | Deep near-black canvas                  |
| --surface-secondary   | #131317      | Secondary dark sections                 |
| --surface-elevated    | #1C1C22      | Cards, panels                           |
| --surface-light       | #FFFFFF      | Light mode templates / marketplace      |
| --text-primary        | #FAFAFA      | Body text on dark                       |
| --text-secondary      | #9B9BA0      | Supporting copy                         |
| --accent-primary      | #35E2EB      | Signature Framer cyan-teal (Holo hue)   |
| --accent-hover        | #18C8D2      | Hover deeper teal                       |
| --accent-gradient-a   | #35E2EB      | Gradient stop A (cyan)                  |
| --accent-gradient-b   | #A0F0FF      | Gradient stop B (light cyan)            |
| --border-subtle       | #26262C      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Inter Display or custom "Framer Sans" — self-host
- Body: Inter — next/font/google
- Mono: JetBrains Mono or Geist Mono — rare (for code blocks in docs)

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking  |
| ----- | ------------- | ------- | ----------- | ------ | --------- |
| H1    | Inter Display | 72–112px| 1.05        | 600    | -0.04em   |
| H2    | Inter Display | 40–56px | 1.1         | 600    | -0.03em   |
| H3    | Inter Display | 22–28px | 1.3         | 600    | -0.02em   |
| Body  | Inter         | 16–18px | 1.55        | 400    | -0.01em   |
| Mono  | JetBrains Mono| 13–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 44px height, 10px radius, 12/22px padding, Inter 500, white fill, #0A0A0B text. Hover: fill becomes cyan (#35E2EB). Adds subtle scale `1.02` on hover.
- **Secondary button**: Same dimensions, transparent fill, 1px rgba(255,255,255,0.2) border, white text. Hover: border brightens.
- **Card**: #1C1C22 fill, 16px radius (larger than typical), 1px #26262C border, zero shadow, 24–32px padding. Tilts up to 3° on cursor proximity (parallax).
- **Holo gradient panel**: Full-width band, background `conic-gradient(from 180deg at 50% 50%, #35E2EB, #A0F0FF, #FFFFFF, #35E2EB)` at 40% opacity. Used as section divider or feature backdrop.
- **Marketplace card**: White fill in light mode or #1C1C22 dark, 12px radius. 240x180px preview image top, title + price Inter 15px below.
- **Navigation**: 64px height, sticky, transparent until scroll. Framer logo left, pill-link nav items, white "Start for free" CTA right.

## 5. Layout Principles
- Grid: 1280px max container, 12 columns, 24px gutter.
- Spacing scale: 4px base (4, 8, 16, 24, 32, 48, 64, 96, 128, 160).
- Whitespace philosophy: cinematic vertical rhythm. Sections are tall (80–100vh each) with parallax reveals.
- Section rhythm: AI hero with prompt box → holo-shader band → feature carousel (Design / CMS / Collaborate / AI) → marketplace grid → testimonial carousel → pricing tiers.

## 6. Depth & Elevation
Parallax + holo:
- L0: page (#0A0A0B)
- L1: card (#1C1C22 + 1px border) — tilts on cursor proximity
- L2: hero component — 3D perspective transform, floating above backdrop with `0 32px 64px rgba(0,0,0,0.5)` shadow
- L3: modal `0 48px 96px rgba(0,0,0,0.7)` + dark scrim
Motion is the depth cue: static cards read flat; hover tilt gives them "alive" dimensionality.

## 7. Do's and Don'ts
**Do**
- Animate everything subtly — cursor-following spotlights, tilt-on-proximity, parallax scroll.
- Include a holo-shader gradient band (conic-gradient cycling cyan → light cyan → white) at least once.
- Render marketplace cards with real preview imagery at 240x180px or larger.
- Use Inter Display with heavy negative tracking (-0.04em at H1).
- Keep animations smooth (spring easing, not linear); Framer Motion is the reference.

**Don't**
- Don't ship a static site for Framer — the motion IS the pitch.
- Don't dilute the cyan with blue; #35E2EB is the exact holographic hue.
- Don't use sharp 90° corners on cards; 16px+ radius is the softness Framer signals.
- Don't animate hero type bouncing or fade-in-one-character-at-a-time — that's Webflow territory.
- Don't let the canvas go brighter than #131317 — the depth of dark is where the holo pops.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1440px.
- Touch targets: 44px minimum.
- Mobile nav: Full-screen overlay, #0A0A0B fill, stacked Inter 500 18px links, white CTA pill at bottom.
- Content collapse: Parallax simplifies to fade-in on scroll; tilt interactions disabled on touch; hero video/animation still plays but at reduced fidelity.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Framer's**
> Background #0A0A0B. Centered layout, max-width 1280px, 160px top
> padding. Backdrop: a conic-gradient holo band
> `conic-gradient(from 180deg at 50% 50%, #35E2EB, #A0F0FF, #FFFFFF,
> #35E2EB)` at 30% opacity, blurred 80px, positioned mid-viewport.
> H1 in Inter Display 104px weight 600 line-height 1.05 color
> #FAFAFA tracking -0.04em "The magic starts with a prompt.".
> Subhead Inter 18px color #9B9BA0 max-width 560px. Prompt input
> box: 64px height, 32px radius, rgba(255,255,255,0.05) fill,
> backdrop blur, 1px cyan (#35E2EB) border, placeholder "Describe
> your site...". Primary CTA: white fill, #0A0A0B text, 44px 10px
> radius, hover fill cyan.

**Build me a holo-shader section divider**
> Full-width band, 320px tall. Background `conic-gradient(from 180deg
> at 50% 50%, #35E2EB 0%, #A0F0FF 25%, #FFFFFF 50%, #35E2EB 75%,
> #35E2EB 100%)` at 45% opacity, blur 120px. Slow rotation animation
> 20s linear infinite. Centered text Inter Display 48px weight 600
> color #FAFAFA tracking -0.03em "Design, animate, ship.".

**Build me a Framer marketplace template card**
> 3-col grid at 1280px, 24px gap. Each card: #1C1C22 fill, 16px
> radius, 1px #26262C border, zero padding on preview. 16:10
> aspect preview image top. Below: 16px padding. Template name
> Inter 16px 600 color #FAFAFA, creator Inter 13px color #9B9BA0,
> price right-aligned Inter 14px 500 in white "$49". Hover: card
> tilts up to 3°, shadow deepens, border brightens.
