# Locomotive — DESIGN.md

**URL:** https://locomotive.ca
**Category:** Design-Forward Portfolios
**Tagline:** Design & development studio from Montréal
**Last extracted:** 2026-04-24

## 1. Visual Theme & Atmosphere
The reference for advanced-motion agency sites. Locomotive (creators of
Locomotive Scroll) is a Montréal studio whose marketing is a
demonstration of their own craft: buttery-smooth lenis-style inertia
scroll, horizontal scroll sections, image morphs on scroll, pinned
full-viewport moments, custom cursor with contextual morphing. The mood
is "scroll is a performance medium." Dark canvas with rare bursts of
warm accent color, massive editorial typography, cinematic case-study
openers, and heavy video. Every interaction rewards engagement. This
is what "advanced motion" means in a deliverable form.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #0D0D0F      | Deep near-black canvas                  |
| --surface-secondary   | #151518      | Secondary dark                          |
| --surface-warm        | #F7F2E9      | Rare warm cream sections (case studies) |
| --surface-accent      | #FF6433      | Signature warm orange accent            |
| --text-primary        | #F7F2E9      | Body on dark                            |
| --text-secondary      | #8A8A8F      | Muted supporting                        |
| --text-on-light       | #0D0D0F      | Body on warm-cream                      |
| --accent-primary      | #FF6433      | Warm orange for accents and hovers      |
| --accent-yellow       | #F9E16B      | Rare yellow highlight                   |
| --border-subtle       | rgba(247,242,233,0.08) | Translucent light border       |

## 3. Typography Rules
**Font families**
- Display / Headings: Migra or PP Editorial New — self-host (high-contrast editorial serif)
- Body: Manrope or Inter — self-host / next-font
- Mono: PP Fraktion Mono or JetBrains Mono — for technical accents
- Accent: small caps SF Pro or Manrope uppercase tracked

**Hierarchy**
| Level | Font          | Size      | Line-height | Weight | Tracking |
| ----- | ------------- | --------- | ----------- | ------ | -------- |
| H1    | Migra         | 80–200px  | 0.9         | 400    | -0.025em |
| H2    | Migra         | 48–80px   | 0.95        | 400    | -0.02em  |
| H3    | Manrope       | 22–28px   | 1.2         | 600    | -0.01em  |
| Body  | Manrope       | 17–19px   | 1.55        | 400    | -0.005em |
| Caps  | Manrope       | 12–14px   | 1.3         | 600    | +0.1em   |
| Mono  | PP Frak. Mono | 13–14px   | 1.5         | 500    | 0        |

**Note:** H1 can go to 200px — Locomotive uses massive display type that scroll-animates as sections pin.

## 4. Component Stylings
- **Primary button**: 56px height, 28px radius (pill), 0/32px padding, Manrope 600 15px uppercase +0.1em tracking, `#FF6433` fill, `#0D0D0F` text. Hover: custom cursor morph + button slight scale(1.03).
- **Secondary button**: 56px height, pill, transparent fill, 1.5px `rgba(247,242,233,0.3)` border, warm text.
- **Case-study opener (pinned)**: full-viewport-height section, pinned as you scroll. Client name in small caps top, massive H1 center with scroll-driven mask reveal, cover image behind that fades/morphs on scroll progress.
- **Horizontal-scroll section**: container with `overflow-x: auto`, pinned vertically as scroll translates content horizontally. Typically 3–5 project tiles side by side, each 600–800px wide.
- **Image morph on scroll**: case-study hero image starts aspect-ratio 3:4 (portrait), morphs to 16:9 (landscape) as user scrolls, with parallax shift.
- **Custom cursor**: 16px circle, `mix-blend-mode: difference`, morphs to a 64px filled blob with "View" label when hovering project tiles.
- **Navigation**: 80px height, transparent with backdrop blur on scroll, Manrope 500 14px nav links + large "Menu" hamburger trigger that opens a full-viewport overlay with animated nav items.

## 5. Layout Principles
- Grid: 1440px max container for structured sections, full-bleed for cinematic moments.
- Spacing scale: 8px base (8, 16, 24, 32, 48, 64, 96, 128, 192, 256).
- Whitespace philosophy: cinematic — sections are giant; type breathes at 256px above/below.
- Section rhythm: hero with masked H1 reveal → studio intro in editorial 2-col → horizontal-scroll project showcase → pinned case-study opener → service list (staggered reveal) → contact CTA → large footer.

## 6. Depth & Elevation
Motion-driven depth, not CSS shadow:
- L0: page (`#0D0D0F`)
- L1: case-study card (full-bleed image with subtle border)
- L2: hover — scale + image morph + cursor label appears
- L3: modal — full-viewport overlay with staggered enter animation
Depth is always time-based (scroll position, hover state), not stacked z-axis shadows.

## 7. Do's and Don'ts
**Do**
- Use Lenis or Locomotive Scroll for buttery inertia scroll — it's the baseline.
- Implement scroll-pinned H1 masked reveals for major section openers.
- Include at least one horizontal-scroll section (pinned vertically, translate horizontally).
- Use GSAP + ScrollTrigger for image morphs, clip-path reveals, and staggered entries.
- Use `mix-blend-mode: difference` custom cursor that morphs on project hover.

**Don't**
- Don't ship without inertia scroll; native scroll feels wrong against this design.
- Don't use multi-color palette — warm orange or yellow accents are enough.
- Don't use SaaS-style feature-grid cards; Locomotive's feature rhythm is editorial.
- Don't skip the performance budget — motion must maintain 60fps.
- Don't over-animate every element; motion lives at section boundaries.

## 8. Responsive Behavior
- Breakpoints: 480, 768, 1024, 1440, 1920px.
- Touch targets: 56px (matches button height).
- Mobile nav: full-viewport overlay with animated-in links, accessed via hamburger.
- Content collapse: horizontal-scroll sections convert to vertical on mobile (scroll hijacking is disabled <768px for accessibility); custom cursor disabled on touch; H1 scales 200 → 48px; inertia scroll preserved.

## 9. Agent Prompt Guide

> These prompts pivot from SaaS patterns to AGENCY-native sections:
> pinned case-study openers, horizontal-scroll showcases, masked
> reveals.

**Build me a pinned case-study opener in Locomotive's style**
> Full-viewport-height section with `position: sticky; top: 0`.
> Background `#0D0D0F`. Small caps label top Manrope 13px +0.1em
> `#8A8A8F` "CASE STUDY — 01". Massive H1 Migra 160px weight 400
> line-height 0.9 color `#F7F2E9` tracking -0.025em "Client
> Name". On scroll progress 0→1: apply clip-path mask from left
> to right, revealing a full-bleed case-study cover image behind.
> At scroll-progress 1: image covers the entire section, H1 has
> translated up out of view. Use GSAP ScrollTrigger for pinning.

**Build me a horizontal-scroll project showcase**
> Full-viewport-height section, pinned vertically via GSAP
> ScrollTrigger. Inside: horizontal flex row containing 4–5
> project tiles, each 700px wide × 80vh tall, 32px gutter. As
> user scrolls vertically, translate the flex row horizontally
> from 0 → -(total width - 100vw). Each tile: full-bleed
> project image, 12px radius, case-study name bottom-left in
> Manrope 500 14px small caps `#F7F2E9`, year top-right in PP
> Fraktion Mono 12px `#8A8A8F`. Hover: custom cursor morphs
> to "View ↗" label.

**Build me a studio-intro editorial 2-col section**
> Background `#0D0D0F`. Container 1440px, 2-col split at 1024px
> (40/60). Left 40%: small caps label "ABOUT" Manrope 13px
> +0.1em `#8A8A8F`. Right 60%: H2 Migra 64px weight 400 `#F7F2E9`
> line-height 0.95 tracking -0.02em, 3-line editorial statement.
> Below: Manrope 17px body `#8A8A8F` 2 paragraphs. Orange
> `#FF6433` link "Learn about us ↗". Animate H2 on scroll-into-view
> with word-stagger opacity fade-in using GSAP SplitText.
