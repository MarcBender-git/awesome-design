# Perplexity — DESIGN.md

**URL:** https://perplexity.ai
**Category:** AI & ML Platforms
**Tagline:** Where knowledge begins — the answer engine
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Editorial-calm, library-at-dusk. Perplexity's site reads like The Atlantic's
online edition mixed with a citation-heavy research tool: ivory cream canvas
in day mode, deep ink-blue in night mode, one unmistakable turquoise accent
that appears only on the primary CTA and interactive text. The mood is
"thoughtful reader" — trustworthy, unhurried, competent. Less cinematic than
Runway, less brutalist than xAI, but more refined than both.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FBF9F4      | Ivory cream page background (day)       |
| --surface-secondary   | #FFFFFF      | Cards on day mode                       |
| --surface-night       | #091717      | Deep ink-dark background (night mode)   |
| --surface-elevated    | #13292A      | Cards on night mode                     |
| --text-primary        | #13272B      | Body text on day                        |
| --text-secondary      | #667B7E      | Supporting copy                         |
| --text-on-dark        | #E8E5DA      | Text on night mode                      |
| --accent-primary      | #20B8CD      | Signature Perplexity turquoise          |
| --accent-hover        | #1CA0B4      | Hover turquoise                         |
| --border-subtle       | #E8E5DA      | Dividers, card borders (day)            |

## 3. Typography Rules
**Font families**
- Display / Headings: FK Display or Tiempos Headline — editorial serif, self-host
- Body: FK Grotesk Neue or Inter — self-host
- Mono: Berkeley Mono or JetBrains Mono — for citation URLs, code

**Hierarchy**
| Level | Font           | Size    | Line-height | Weight | Tracking  |
| ----- | -------------- | ------- | ----------- | ------ | --------- |
| H1    | FK Display     | 64–88px | 1.0         | 400    | -0.025em  |
| H2    | FK Display     | 40–52px | 1.1         | 400    | -0.02em   |
| H3    | FK Grotesk     | 22–26px | 1.25        | 600    | -0.01em   |
| Body  | FK Grotesk     | 17–19px | 1.6         | 400    | normal    |
| Small | Berkeley Mono  | 12–13px | 1.5         | 500    | 0.04em    |

## 4. Component Stylings
- **Primary button**: 48px height, 24px radius (fully rounded pill), 14/28px padding, FK Grotesk 600, turquoise (#20B8CD) fill, deep ink text. Hover darkens to #1CA0B4.
- **Secondary button**: Same pill shape, 1px #13272B border, transparent fill, ink text. Hover fills border to 100%.
- **Answer card**: Ivory/white fill, 16px radius, 1px #E8E5DA border, zero shadow, 24–32px padding. Citation chips below as small mono tags.
- **Citation chip**: Pill, 24px height, Berkeley Mono 12px, transparent fill, 1px #E8E5DA border with numbered superscript like `[1]`.
- **Search input (centerpiece)**: 64px height, 32px radius (pill), 1px #E8E5DA border on day, soft `0 4px 16px rgba(19,39,43,0.06)` shadow. Focus ring 2px turquoise.
- **Navigation**: 64px height, transparent, sticky. Logo left, minimal nav + "Pro" badge right.

## 5. Layout Principles
- Grid: 1200px max container, 8 columns (reader-style narrow), 24px gutter.
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96).
- Whitespace philosophy: airy-editorial. The central search pill sits in 40vh of negative space on load.
- Section rhythm: minimal hero with search-as-hero → featured answer examples → feature cards → testimonial → CTA. Center-aligned throughout; no multi-column complexity.

## 6. Depth & Elevation
Soft shadow + warm palette:
- L0: page (ivory or night-ink)
- L1: answer card — 1px border, no shadow
- L2: search pill — `0 4px 16px rgba(19,39,43,0.06)` on day, `0 4px 24px rgba(0,0,0,0.4)` on night
- L3: modal `0 24px 64px rgba(19,39,43,0.2)` + scrim
Turquoise glow on focus states; the accent is restrained but present.

## 7. Do's and Don'ts
**Do**
- Use ivory (#FBF9F4), never pure white; it's the brand's day-mode signature.
- Lead with the search-pill as the hero element, centered.
- Pair editorial serif display with humanist grotesque body.
- Keep turquoise (#20B8CD) scarce — only on primary CTAs and links.
- Support both day (ivory) and night (ink) modes equally; the palette swaps cleanly.

**Don't**
- Don't use stark white (#FFFFFF) as the primary page background on day mode.
- Don't use bright neon teal — Perplexity's turquoise is muted and mineral.
- Don't use Inter for headlines; the serif is the editorial voice.
- Don't crowd the hero — search-first requires restraint.
- Don't put the turquoise accent on large surfaces; keep it under 5% of viewport.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280px.
- Touch targets: 48px minimum (search input leans generous).
- Mobile nav: Drawer from right, ivory/ink background depending on theme, stacked serif-styled links.
- Content collapse: Answer cards full-width at 640px; citation chips wrap; search pill scales from 64px → 56px height.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Perplexity's**
> Background #FBF9F4 (ivory). Container max-width 800px centered, 120px
> top padding. H1 in FK Display or Fraunces 80px weight 400 line-height
> 1.0 color #13272B tracking -0.025em. Subhead in FK Grotesk or Inter
> 19px color #667B7E max-width 600px. Below: a large search pill —
> 64px height, 32px radius, 1px #E8E5DA border, white fill, soft shadow
> `0 4px 16px rgba(19,39,43,0.06)`, placeholder "Ask anything..." in
> FK Grotesk 17px #667B7E. Below the pill: 4 example-query chips (pill
> shape, 1px border, ivory fill, mono 13px label).

**Build me an answer card like Perplexity's**
> White fill, 16px radius, 1px #E8E5DA border, 32px padding, zero
> shadow. H3 in FK Display 26px weight 400. Body paragraph in FK
> Grotesk 17px color #13272B, line-height 1.6. Below body: a row of 3-5
> citation pills — each 24px height, transparent fill, 1px #E8E5DA
> border, Berkeley Mono 12px with a superscript number (¹, ², ³).
> Sources strip at card bottom: small favicon icons + muted mono text.

**Build me a turquoise CTA button like Perplexity's**
> Pill button, 48px height, 24px radius, 14/28px padding, FK Grotesk
> 600 16px, #20B8CD fill, #13272B dark text. Hover: darken to #1CA0B4
> with a subtle 2px scale translate-y. No glow, no shadow — just color
> change.
