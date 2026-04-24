# Clerk — DESIGN.md

**URL:** https://clerk.com
**Category:** SaaS & Productivity
**Tagline:** The most complete user management platform
**Last extracted:** 2026-04-24

## 1. Visual Theme & Atmosphere
Polished enterprise-SaaS. Clerk is one of the tightest executions in the
auth space — a dark navy-violet canvas, signature Clerk purple (#6C47FF),
and a hero centered on the product itself: a component-variation grid
showing different auth flows in tidy cards. The mood is "SDK companies
that treat UX like a product feature." Premium, confident, slightly
playful gradients in the background. Every card renders a real auth
widget — sign-in, sign-up, multi-factor, org switcher — proving the
product is the marketing.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #131316      | Deep navy-violet canvas                 |
| --surface-secondary   | #1A1A1F      | Secondary dark sections                 |
| --surface-elevated    | #22222A      | Cards, widget previews                  |
| --surface-light       | #FFFFFF      | Light-mode docs sections                |
| --text-primary        | #FFFFFF      | Body on dark                            |
| --text-secondary      | #A5A5AC      | Supporting copy                         |
| --text-on-light       | #131316      | Body on light                           |
| --accent-primary      | #6C47FF      | Signature Clerk purple                  |
| --accent-hover        | #8563FF      | Hover lighter purple                    |
| --accent-gradient-a   | #B692FF      | Gradient stop A                         |
| --accent-gradient-b   | #6C47FF      | Gradient stop B                         |
| --border-subtle       | #2A2A33      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Inter Display — next/font/google (custom variable)
- Body: Inter — next/font/google
- Mono: JetBrains Mono — for code snippets

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking  |
| ----- | ------------- | ------- | ----------- | ------ | --------- |
| H1    | Inter Display | 56–80px | 1.05        | 600    | -0.03em   |
| H2    | Inter Display | 32–44px | 1.1         | 600    | -0.025em  |
| H3    | Inter Display | 20–24px | 1.3         | 600    | -0.015em  |
| Body  | Inter         | 15–17px | 1.55        | 400    | -0.005em  |
| Mono  | JetBrains M.  | 13–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 40px height, 8px radius, 0/18px padding, Inter 600 14px, `#6C47FF` fill, white text. Hover: `#8563FF`. Active: 95% scale. Subtle `0 1px 0 rgba(255,255,255,0.1)` inner highlight.
- **Secondary button**: 40px height, `rgba(255,255,255,0.05)` fill, 1px `rgba(255,255,255,0.1)` border, white text.
- **Widget card** (the hero artifact): `#22222A` fill, 16px radius, 1px `#2A2A33` border, `0 24px 48px rgba(0,0,0,0.4)` shadow, 32px padding, renders a real Clerk `<SignIn />` component inside — email input, OAuth row, divider, submit.
- **Gradient orb**: `radial-gradient(800px circle at 50% 10%, rgba(108,71,255,0.35), transparent 60%)` — sits behind the hero card grid.
- **Input**: 40px height, 8px radius, `rgba(255,255,255,0.04)` fill, 1px `rgba(255,255,255,0.08)` border, focus ring 2px `#6C47FF` at 40% opacity.
- **Navigation**: 64px height, sticky, transparent until scroll → `rgba(19,19,22,0.6)` backdrop blur. Inter 500 14px links, purple "Get started" pill right.

## 5. Layout Principles
- Grid: 1200px max container, 12 columns, 32px gutter.
- Spacing scale: 4px base (4, 8, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: airy — sections clock in at 120px+ vertical padding; copy columns cap at 56ch.
- Section rhythm: hero with multi-card widget grid → "built for teams" feature band → logos wall → product pillar cards → pricing → CTA.

## 6. Depth & Elevation
Soft-shadow ladder calibrated for dark:
- L0: page (`#131316`)
- L1: card (`#22222A` + 1px `#2A2A33`)
- L2: hovered — `0 16px 32px rgba(108,71,255,0.18)` subtle purple lift
- L3: hero widget stack — `0 32px 64px rgba(0,0,0,0.5)` + purple ambient glow
Shadow color is tuned to the Clerk purple — the dark canvas makes pure black shadows invisible.

## 7. Do's and Don'ts
**Do**
- Use exact Clerk purple (`#6C47FF`) for every primary CTA — brand discipline.
- Render real `<SignIn>`, `<SignUp>`, `<OrgSwitcher>` components in the hero — the product IS the art.
- Tune shadows with purple tint (not pure black) — subtle brand reinforcement.
- Use aggressive negative tracking on Inter Display H1s (-0.03em).
- Keep the hero grid at 3-across on desktop, 2-across at 1024px, 1 at 768px.

**Don't**
- Don't use flat images of auth forms; render live components or pixel-accurate mockups.
- Don't stray from the brand purple — no orange, green, or blue primary CTAs.
- Don't use more than one gradient orb per section — it's a hero move.
- Don't use heavy borders; 1px translucent white `rgba(255,255,255,0.1)`.
- Don't round buttons above 8px — Clerk's CTAs are squared-soft.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280px.
- Touch targets: 44px minimum.
- Mobile nav: sheet from right, `#131316` fill, stacked Inter 500 18px links, purple CTA pill at bottom.
- Content collapse: widget grid collapses 3 → 2 → 1; gradient orb shrinks to 400px radius; copy columns cap at 92% viewport width.

## 9. Agent Prompt Guide

**Build me a hero that looks like Clerk's**
> Background `#131316`. 800px radial gradient top-center using
> `rgba(108,71,255,0.35)` to transparent. Container max-width 1200px
> centered. H1 Inter Display 72px weight 600 line-height 1.05 color
> `#FFFFFF` tracking -0.03em. Subhead Inter 18px color `#A5A5AC`
> max-width 520px. Primary CTA `#6C47FF` fill 40px 8px radius "Start
> building". Secondary: ghost "Read the docs". Below: 3-col grid of
> `#22222A` cards, each 16px radius, 32px padding, rendering a
> different real auth widget (SignIn / SignUp / OrgSwitcher), shadow
> `0 32px 64px rgba(0,0,0,0.5)` with subtle purple tint.

**Build me a feature band like Clerk's "built for teams"**
> Full-width `#131316`. H2 Inter Display 44px weight 600 white "Built
> for modern teams" + subhead `#A5A5AC` 17px. 3-col icon-above-text
> cards below: transparent fill, no border, 24px icon tinted `#6C47FF`,
> H3 Inter Display 20px white, Inter 15px `#A5A5AC` body. 64px gap
> between columns.

**Build me a "see it in action" CTA band**
> Full-width gradient band: `linear-gradient(135deg, #22222A 0%,
> #6C47FF 100%)` at 100% lightness multiplied at 0.3 opacity on top
> of `#131316`. H2 Inter Display 40px white centered. Single purple
> `#6C47FF` pill CTA. Subtle `0 16px 48px rgba(108,71,255,0.3)`
> glow beneath.
