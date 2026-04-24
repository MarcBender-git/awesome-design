# Stripe — DESIGN.md

**URL:** https://stripe.com
**Category:** SaaS & Productivity
**Tagline:** Payments infrastructure for the internet
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
The fintech gold standard. Stripe's site has been the most-imitated SaaS
landing on the internet for a decade — widely credited with inventing the
"animated gradient wave" hero that now adorns hundreds of B2B sites. The
palette anchors on a signature indigo-purple (#635BFF) that appears on
every CTA and diagram element, set against a clean white canvas with a
subtle conic-gradient wave animating behind the hero. Typography is
custom (Sohne or Stripe's proprietary variant) with precise negative
tracking. The parallelogram-skew motif from the logo echoes throughout
product photography frames. Voice: confident, global-financial, never
hyperbolic ("Make the world's economy more efficient").

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FFFFFF      | Page background                         |
| --surface-secondary   | #F6F9FC      | Secondary pale-blue sections            |
| --surface-dark        | #0A2540      | Dark deep-navy sections                 |
| --surface-elevated    | #FFFFFF      | Cards (day)                             |
| --text-primary        | #0A2540      | Body text (day) — deep navy             |
| --text-secondary      | #425466      | Supporting copy                         |
| --text-on-dark        | #FFFFFF      | Text on dark                            |
| --accent-primary      | #635BFF      | Signature Stripe indigo-purple          |
| --accent-hover        | #4F46E5      | Hover deeper indigo                     |
| --accent-gradient-a   | #00D4FF      | Wave gradient stop A (cyan)             |
| --accent-gradient-b   | #635BFF      | Wave gradient stop B (indigo)           |
| --accent-gradient-c   | #FF80B5      | Wave gradient stop C (pink)             |
| --border-subtle       | #E3E8EE      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Sohne or Stripe Sans — self-host (proprietary)
- Body: Sohne — self-host
- Mono: Sohne Mono or Source Code Pro — for API snippets

**Hierarchy**
| Level | Font       | Size    | Line-height | Weight | Tracking  |
| ----- | ---------- | ------- | ----------- | ------ | --------- |
| H1    | Sohne      | 56–96px | 1.05        | 700    | -0.025em  |
| H2    | Sohne      | 36–48px | 1.1         | 700    | -0.02em   |
| H3    | Sohne      | 20–24px | 1.3         | 600    | -0.015em  |
| Body  | Sohne      | 16–18px | 1.5         | 400    | -0.005em  |
| Mono  | Sohne Mono | 13–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 40px height, 4px radius (sharp), 0/16px padding, Sohne 500, indigo (#635BFF) fill, white text. Hover darkens to #4F46E5. Subtle `0 2px 4px rgba(99,91,255,0.16)` shadow.
- **Secondary button**: Same dimensions, white fill, 1px #E3E8EE border, indigo text.
- **Card**: White fill, 10px radius, zero border, `0 1px 2px rgba(10,37,64,0.04), 0 20px 48px rgba(10,37,64,0.06)` shadow, 24–40px padding.
- **Gradient wave backdrop**: Conic gradient `conic-gradient(from 45deg at 50% 30%, #00D4FF 0deg, #635BFF 120deg, #FF80B5 240deg, #00D4FF 360deg)` at 40% opacity, blur 100px, animated 30s linear infinite rotation. The hero wave.
- **Parallelogram frame**: skew(-12deg) transform on image containers; the Stripe logo nod. Used on product screenshots and customer photos.
- **API code block**: Deep-navy #0A2540 fill, 8px radius, Sohne Mono 13px, pastel syntax highlighting (indigo keywords, green strings, soft-pink identifiers).
- **Navigation**: 72px height, sticky, transparent until scroll (then white backdrop blur). Logo left, slim mega-menu nav, indigo "Sign in" + "Contact sales" pills right.

## 5. Layout Principles
- Grid: 1080px max container (narrower than peers — editorial reading comfort), 12 columns, 32px gutter.
- Spacing scale: 4px base (4, 8, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: editorial-generous. Stripe uses narrower columns and more vertical breathing than most B2B sites.
- Section rhythm: gradient-wave hero → 3-col product pillar cards → per-product deep-dive with dark band + API code → customer logo wall → parallelogram-framed case studies → global footer with product grid.

## 6. Depth & Elevation
Soft-shadow ladder on white:
- L0: page (#FFFFFF)
- L1: card `0 1px 2px rgba(10,37,64,0.04), 0 20px 48px rgba(10,37,64,0.06)`
- L2: hovered card `0 4px 16px rgba(10,37,64,0.08), 0 24px 56px rgba(10,37,64,0.12)`
- L3: modal `0 48px 96px rgba(10,37,64,0.2)` + scrim
Shadows are precise and multi-layer — one sharp near-surface, one soft-far for lift.

## 7. Do's and Don'ts
**Do**
- Use the exact Stripe indigo (#635BFF) — widely copied, never quite right elsewhere.
- Render a conic-gradient wave in the hero backdrop — cyan → indigo → pink, slowly rotating.
- Include the parallelogram skew(-12deg) transform on product imagery frames.
- Use Sohne (or a close match like Inter with -0.025em tracking) as the typeface.
- Keep CTA buttons sharp — 4px radius, not 8–12px.

**Don't**
- Don't use Inter without aggressive negative tracking (-0.025em at H1).
- Don't round buttons above 4px — Stripe's sharp-corner CTAs are deliberate.
- Don't copy the wave badly — it's a layered conic-gradient at low opacity with heavy blur, not a flat rainbow.
- Don't use hot pink or neon colors; Stripe's pink is pastel (#FF80B5 as a gradient stop only).
- Don't over-decorate — one gradient wave + parallelogram frames + indigo CTAs = the entire system.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1440px.
- Touch targets: 40px minimum.
- Mobile nav: Fullscreen overlay, white fill, stacked Sohne 600 18px links, indigo CTA pill at bottom.
- Content collapse: Gradient wave stays full-width but static (less rotation); parallelogram frames keep their skew; 3-col product grids stack to 1-col at 640px; API code blocks scroll horizontally.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Stripe's**
> Background #FFFFFF with a conic-gradient wave backdrop —
> `conic-gradient(from 45deg at 50% 30%, #00D4FF 0deg, #635BFF 120deg,
> #FF80B5 240deg, #00D4FF 360deg)` at 40% opacity, blur 100px,
> animated 30s linear infinite rotation, positioned top-spanning.
> Container max-width 1080px centered. H1 Sohne 88px weight 700
> line-height 1.05 color #0A2540 tracking -0.025em "Payments
> infrastructure for the internet". Subhead Sohne 19px color
> #425466 max-width 560px. Primary CTA: indigo (#635BFF) fill, white
> text, 40px 4px radius "Start now". Secondary: ghost "Contact
> sales". Below CTAs: small row of trust logos (Amazon, Google,
> Shopify, Slack) at 24px 50% opacity.

**Build me a parallelogram-framed case study**
> Container 1080px, 2-column at 1024px. Left 50%: image container
> with `transform: skew(-12deg)` on the outer frame, content kept
> unskewed via reverse transform. Subject: a product screenshot or
> customer photo. Right 50%: H3 Sohne 22px 600 color #0A2540,
> quote paragraph Sohne 17px color #425466, customer name + role
> + company logo at 20px, "Read the case study →" link in indigo.

**Build me a Stripe API code block**
> Full-width card, #0A2540 fill, 10px radius, 32px padding. Top-row
> label "curl" / "ruby" / "node" tabs in Sohne Mono 12px with
> active tab underlined indigo. Main content Sohne Mono 13px color
> #F6F9FC with pastel syntax highlighting — indigo (#635BFF)
> keywords, muted-green strings, soft-pink identifiers, comments
> in #425466. Ghost copy button top-right.
