# Nvidia — DESIGN.md

**URL:** https://nvidia.com
**Category:** Enterprise & Consumer
**Tagline:** The engine of AI
**Last extracted:** 2026-04-24

## 1. Visual Theme & Atmosphere
Industrial-modern tech power. Nvidia's site is a deliberate power move —
the canvas is true black, the signature Nvidia green (#76B900) is
deployed sparingly but with authority, and massive 3D product renders
(GPUs, data-center racks, robot dog concepts) fill hero spaces. The
mood is "we build the hardware that powers AI." Confident, technical,
aggressive. Typography is NVIDIA Sans — clean, wide-apertured, geometric.
Product photography is cinematic — motion-blurred, dramatic lighting,
hero-angle. Heavy use of motion: particle fields, product rotations,
and scroll-synced GPU exploded-view animations.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #000000      | True black canvas                       |
| --surface-secondary   | #0F0F0F      | Near-black sections                     |
| --surface-light       | #FFFFFF      | Rare white sections                     |
| --surface-elevated    | #1A1A1A      | Cards                                   |
| --text-primary        | #FFFFFF      | Body on dark                            |
| --text-secondary      | #AAAAAA      | Supporting copy                         |
| --text-tertiary       | #6F6F6F      | Muted                                   |
| --accent-primary      | #76B900      | Signature Nvidia green                  |
| --accent-hover        | #8ACD1A      | Hover brighter green                    |
| --accent-glow         | #76B900      | Used with glow filter for data-viz      |
| --border-subtle       | #2A2A2A      | Dividers, card borders                  |
| --gradient-dark       | #000000→#0A1F00 | Subtle green-black gradients          |

## 3. Typography Rules
**Font families**
- Display / Headings: NVIDIA Sans — self-host (proprietary)
- Body: NVIDIA Sans Text — self-host
- Alternate: DINPro (substitute for Nvidia Sans if unavailable)
- Mono: JetBrains Mono — for specs / code

**Hierarchy**
| Level | Font          | Size     | Line-height | Weight | Tracking |
| ----- | ------------- | -------- | ----------- | ------ | -------- |
| H1    | NVIDIA Sans   | 64–112px | 1.02        | 700    | -0.02em  |
| H2    | NVIDIA Sans   | 40–60px  | 1.08        | 700    | -0.015em |
| H3    | NVIDIA Sans   | 22–28px  | 1.3         | 600    | -0.01em  |
| Body  | NVIDIA Sans T | 16–18px  | 1.55        | 400    | 0        |
| Caps  | NVIDIA Sans   | 12–14px  | 1.3         | 700    | +0.12em  |
| Mono  | JetBrains M.  | 13–14px  | 1.5         | 500    | 0        |

## 4. Component Stylings
- **Primary button**: 48px height, 4px radius, 0/20px padding, NVIDIA Sans 700 14px uppercase tracked +0.05em, `#76B900` fill, `#000` text. Hover: `#8ACD1A` + subtle `0 0 24px rgba(118,185,0,0.4)` glow.
- **Secondary button**: 48px height, transparent fill, 1px `#76B900` border, green text.
- **Product hero render**: No card — products (GPUs, racks) are rendered with dramatic lighting against `#000`, often with subtle green ambient glow, motion-blurred spin or exploded-view animation.
- **Data-viz accent**: thin `#76B900` lines with `filter: drop-shadow(0 0 8px rgba(118,185,0,0.8))` for glow — used in benchmark charts.
- **Grid-texture backdrop**: faint `rgba(118,185,0,0.04)` 48px grid overlay on hero sections — technical feel.
- **Navigation**: 72px height, `#000` with 1px `#2A2A2A` bottom border. NVIDIA Sans 500 14px links, right: `#76B900` pill "Try now".

## 5. Layout Principles
- Grid: 1440px max container, 12 columns, 24px gutter.
- Spacing scale: 8px base (8, 16, 24, 32, 48, 64, 96, 128, 160).
- Whitespace philosophy: cinematic-spacious. Hero product renders get 100vh; feature sections breathe at 120px padding.
- Section rhythm: hero with massive H1 + 3D product render → product categories grid (Gaming, AI, Data Center, Professional Visualization) → deep-dive pillar sections with 3D renders → benchmark charts with green data-viz → customer/partner logos → CTA.

## 6. Depth & Elevation
Glow-based depth, not shadow:
- L0: page (`#000`)
- L1: card (`#1A1A1A` + 1px `#2A2A2A`)
- L2: hovered — `0 0 24px rgba(118,185,0,0.3)` green glow
- L3: modal `0 32px 64px rgba(0,0,0,0.8)` + green-tinted scrim
Product renders use HDR lighting (not CSS shadow) for their dimensional feel.

## 7. Do's and Don'ts
**Do**
- Use true black `#000` canvas — `#0F0F0F` is for secondary sections only.
- Use Nvidia green `#76B900` with authority — on CTAs, data-viz lines, logo glow.
- Render 3D product shots with dramatic lighting — never flat photography.
- Use uppercase tracked caps on CTAs (signature industrial-modern).
- Add green glow filters (`drop-shadow(0 0 8px rgba(118,185,0,0.8))`) to accent elements.

**Don't**
- Don't use any green hex other than `#76B900` — brand discipline.
- Don't soften CTAs with pill radius; 4px max.
- Don't use illustrations; Nvidia is photographic/3D-render only.
- Don't use warm accents; the palette is green-on-black exclusively.
- Don't break the technical feel with playful motifs.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1440, 1920px.
- Touch targets: 48px minimum.
- Mobile nav: sheet from right, `#000` fill, stacked NVIDIA Sans 500 18px links, green pill CTA at bottom.
- Content collapse: 3D renders scale to 92% viewport, occasionally simplified to static pose; H1 scales 112 → 48px; benchmark charts scroll horizontally.

## 9. Agent Prompt Guide

**Build me an Nvidia-style product hero**
> Background `#000`. Full-viewport-height section. Container
> max-width 1440px centered. H1 NVIDIA Sans 104px weight 700
> line-height 1.02 color `#FFFFFF` tracking -0.02em. Small caps
> label above H1 NVIDIA Sans 14px +0.12em tracking `#76B900`
> "INTRODUCING". Subhead NVIDIA Sans Text 19px color `#AAAAAA`
> max 56ch. Primary CTA `#76B900` fill `#000` text 48px 4px
> radius uppercase "LEARN MORE" + `0 0 24px rgba(118,185,0,0.4)`
> glow. Full-bleed 3D product render on right or behind H1 with
> HDR lighting — GPU or data-center rack at dramatic angle,
> motion-blurred or slowly rotating.

**Build me an Nvidia benchmark chart band**
> Background `#0F0F0F`. H2 NVIDIA Sans 48px weight 700 `#FFFFFF`
> "Up to 10x faster AI training". Below: horizontal bar chart
> with `#76B900` bars having `drop-shadow(0 0 8px rgba(118,185,
> 0,0.8))` glow; labels Plex Mono 13px `#AAAAAA`; chart axis
> lines 1px `#2A2A2A`.

**Build me an Nvidia product category grid**
> Background `#000`. H2 NVIDIA Sans 48px `#FFFFFF`. 4-col grid
> at 1280px. Each tile: `#1A1A1A` fill, 4px radius, 1px `#2A2A2A`
> border, 32px padding. Category thumbnail (GPU 3D render) 16:9,
> H3 NVIDIA Sans 22px `#FFFFFF`, 1-line description NVIDIA Sans
> Text 14px `#AAAAAA`, "Learn more →" in green `#76B900`. Hover:
> border becomes `#76B900` + `0 0 24px rgba(118,185,0,0.3)` glow.
