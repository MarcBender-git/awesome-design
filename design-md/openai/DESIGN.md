# OpenAI — DESIGN.md

**URL:** https://openai.com
**Category:** AI & ML Platforms
**Tagline:** Creating safe AGI that benefits all of humanity
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Institutional-quiet. OpenAI's site is disciplined minimalism at scale: near-
white canvas, black body type, a single subtle accent, and spare editorial
layouts that put research prose and product announcements on equal footing.
The mood is "established research institution" — Bell Labs or Xerox PARC
rather than VC-era SaaS. Never showy; always legible. Custom Söhne
typography does most of the emotional work; everything else gets out of
the way.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FFFFFF      | Page background                         |
| --surface-secondary   | #F7F7F7      | Secondary light sections                |
| --surface-inverse     | #000000      | Dark sections, hero band                |
| --text-primary        | #0D0D0D      | Body text on light                      |
| --text-secondary      | #6E6E80      | Supporting copy                         |
| --text-on-dark        | #FFFFFF      | Text on dark surfaces                   |
| --accent-primary      | #000000      | CTA — black-on-white; no color accent   |
| --accent-emerald      | #10A37F      | ChatGPT product green (inferred)        |
| --border-subtle       | #E5E5E5      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Söhne (OpenAI's signature) — self-host
- Body: Söhne — single-family system
- Serif (editorial): Signifier — self-host, used in research posts
- Mono: Söhne Mono or IBM Plex Mono — for code

**Hierarchy**
| Level | Font        | Size    | Line-height | Weight | Tracking  |
| ----- | ----------- | ------- | ----------- | ------ | --------- |
| H1    | Söhne       | 56–72px | 1.05        | 400    | -0.02em   |
| H2    | Söhne       | 36–44px | 1.1         | 400    | -0.015em  |
| H3    | Söhne       | 22–26px | 1.25        | 500    | -0.01em   |
| Body  | Söhne       | 17–18px | 1.55        | 400    | normal    |
| Small | Söhne Mono  | 12–13px | 1.5         | 500    | 0.04em    |

## 4. Component Stylings
- **Primary button**: 44px height, 22px radius (pill), 12/24px padding, Söhne 500, black (#000) fill, white text. Hover drops opacity to 0.85.
- **Secondary button**: Same pill shape, white fill, 1px #0D0D0D border, black text.
- **Card (post / announcement)**: White or off-white fill, zero radius (rare) or 4px (rare), no border on hero cards, 24–40px padding. Images above, text below — magazine-column style.
- **Post thumbnail**: 16:9 image with 4px radius, masked to crop faces and abstract imagery.
- **Input**: 44px height, 22px radius, 1px #E5E5E5 border, focus ring 2px black.
- **Navigation**: 56px height, sticky, white with 1px bottom border on scroll. All-lowercase Söhne nav links.
- **Category tag**: Söhne Mono 11px tracked 0.08em uppercase, dark gray, no chrome.

## 5. Layout Principles
- Grid: 1200px max container, 12 columns, 24px gutter.
- Spacing scale: 8px base (8, 16, 24, 32, 48, 64, 96, 128, 160).
- Whitespace philosophy: editorial-generous. Research posts get 80ch reading width; navigation stays minimal.
- Section rhythm: hero announcement → research / product posts (3-col grid) → featured video → CTA. Posts are the content; the page is a magazine.

## 6. Depth & Elevation
Barely any shadow:
- L0: page (#FFFFFF)
- L1: card — zero shadow, zero border on editorial cards; just whitespace separation
- L2: product preview inside research post — subtle `0 1px 3px rgba(0,0,0,0.05)`
- L3: modal `0 24px 48px rgba(0,0,0,0.15)` + scrim
Type hierarchy + whitespace IS the depth system.

## 7. Do's and Don'ts
**Do**
- Use Söhne (or a Söhne-equivalent geometric sans) for everything.
- Lead with research — OpenAI's homepage is a feed of announcements.
- Keep buttons pill-shaped (22px radius) at 44px height.
- Write in lowercase nav — "chatgpt / sora / research / safety / company".
- Use minimal accent color; the institution IS the brand, not a logo mark.

**Don't**
- Don't use Inter or Geist; Söhne is non-negotiable to the feel.
- Don't add gradients, 3D objects, or decorative illustrations.
- Don't overload the hero — one big announcement at a time.
- Don't use shadows heavily; whitespace and type do the work.
- Don't center all copy; editorial layouts mix left-aligned prose with centered CTAs.

## 8. Responsive Behavior
- Breakpoints: 768, 1024, 1280px.
- Touch targets: 44px minimum.
- Mobile nav: Full-screen takeover, white fill, stacked lowercase Söhne 20px links.
- Content collapse: 3-col post grid → 1-col at 640px; hero H1 scales 72px → 36px; images maintain 16:9.

## 9. Agent Prompt Guide

**Build me a hero section that looks like OpenAI's**
> White background. Container max-width 1200px, 64px top padding. Large
> editorial layout: top-left, a small uppercase category label in Söhne
> Mono 12px tracked 0.08em color #6E6E80 "RELEASE / MODEL". Below, H1
> in Söhne 72px weight 400 line-height 1.05 color #0D0D0D tracking
> -0.02em. Subhead in Söhne 20px color #6E6E80 max-width 720px. Bottom
> of the section: a pill-shaped primary CTA, black fill white text, 44px
> height 22px radius, "Try ChatGPT" + a ghost secondary "Learn more →".

**Build me a post grid like OpenAI's**
> 3-col grid at 1024px+, 1-col at 640px, 48px row gap and 32px column
> gap. Each post card: 16:9 image on top with 4px radius, below image:
> Söhne Mono category label 11px uppercase color #6E6E80, then H3 in
> Söhne 24px weight 500 color #0D0D0D max-width 36ch, small date stamp
> in Söhne Mono 12px. No card borders or shadows — just column spacing.

**Build me a minimal black CTA band like OpenAI's**
> Full-width black (#000) band, 128px vertical padding, centered. H2 in
> Söhne 44px weight 400 color #FFFFFF max-width 720px. Single pill
> button — white fill, black text, 44px height, 22px radius. Small
> caption below in Söhne Mono 12px tracked 0.06em color rgba(255,255,
> 255,0.6).
