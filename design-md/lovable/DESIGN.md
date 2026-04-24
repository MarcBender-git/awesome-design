# Lovable — DESIGN.md

**URL:** https://lovable.dev
**Category:** Developer Tools
**Tagline:** Build something Lovable — chat-to-app code generator
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Romantic-tech. Lovable pairs a dark near-black canvas with a soft pink-red
glow — a pulsing gradient that evokes a beating heart or a sunrise, in
contrast to the hard-edged cyan of most AI-coding competitors. The feeling
is "affectionate tool" — the name is literal. Chat-first UI previews sit
at the hero, big serif-meets-sans display type, and subtle generative
animations that feel warmer than Cursor's IDE-native coldness.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #0A0A0B      | Deep near-black page background         |
| --surface-secondary   | #111114      | Secondary dark sections                 |
| --surface-elevated    | #1A1A1F      | Cards, panels                           |
| --text-primary        | #F8F8F8      | Body text on dark                       |
| --text-secondary      | #A0A0A8      | Supporting copy                         |
| --accent-primary      | #FF4D88      | Signature coral-pink (inferred)         |
| --accent-secondary    | #FF6F5C      | Warm peach gradient stop                |
| --accent-tertiary     | #FFD166      | Gold highlight (for hearts / accents)   |
| --border-subtle       | #24242A      | Dividers, card borders                  |
| --glow-primary        | rgba(255,77,136,0.2) | Hero pulse glow                 |

## 3. Typography Rules
**Font families**
- Display / Headings: Söhne or Inter Display — self-host
- Body: Inter — next/font/google
- Mono: Geist Mono — for code previews

**Hierarchy**
| Level | Font        | Size    | Line-height | Weight | Tracking  |
| ----- | ----------- | ------- | ----------- | ------ | --------- |
| H1    | Söhne       | 64–88px | 1.05        | 500    | -0.03em   |
| H2    | Söhne       | 36–48px | 1.1         | 500    | -0.02em   |
| H3    | Söhne       | 20–24px | 1.3         | 500    | -0.01em   |
| Body  | Inter       | 16–18px | 1.55        | 400    | normal    |
| Mono  | Geist Mono  | 13–14px | 1.55        | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 44px height, 10px radius, 12/22px padding, Söhne 500, pink-to-peach gradient fill (`linear-gradient(135deg, #FF4D88, #FF6F5C)`), white text. Hover brightens gradient by 10%.
- **Secondary button**: Same dimensions, transparent fill, 1px #24242A border, white text. Hover: border brightens to #FF4D88.
- **Card**: #1A1A1F fill, 14px radius, 1px #24242A border, soft `0 4px 24px rgba(0,0,0,0.4)`, 24px padding.
- **Chat input (hero element)**: 56px height, 28px radius (pill), #111114 fill, 1px #24242A border, focus ring 2px coral-pink at 50% opacity. Submit button inside: pink gradient circle, 36px, arrow icon.
- **Pulse animation**: Radial coral-pink glow behind the hero chat input, 6s ease-in-out infinite pulse from 0.1 → 0.3 opacity.
- **Navigation**: 56px height, sticky, backdrop blur. Minimal links, CTA "Get started" in pink pill right-aligned.

## 5. Layout Principles
- Grid: 1200px max container, 12 columns, 24px gutter.
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: center-dense. Hero is centered around the chat input with lots of room; feature sections below tighten up.
- Section rhythm: chat-input hero with pulse glow → "built with Lovable" app gallery (cards grid) → feature pills → testimonial → CTA. Romance of the brand comes from the glow; structure is pragmatic.

## 6. Depth & Elevation
Glow-based depth:
- L0: page (#0A0A0B)
- L1: card `0 4px 24px rgba(0,0,0,0.4)` with 1px border
- L2: hero chat-input — coral-pink glow at rgba(255,77,136,0.2), 60px blur
- L3: modal `0 32px 64px rgba(0,0,0,0.7)` + dark scrim
Glow is what makes this feel "lovable"; without it, the site reads generic.

## 7. Do's and Don'ts
**Do**
- Center a chat input as the hero element; conversational UI IS the product.
- Use the pink-peach gradient on the primary CTA only — restraint amplifies it.
- Include a pulsing glow behind the hero input to sell the "lovable" emotion.
- Show a gallery of real apps built with Lovable as social proof.
- Use warm pink-gold palette; reject cold cyans and blues.

**Don't**
- Don't use cyan or teal accents; those belong to Cursor/Replit's aesthetic.
- Don't square the chat input; pill (28px radius) is the mood.
- Don't over-animate — the pulse is subtle; everything else stays still.
- Don't use pure black (#000000); #0A0A0B is warmer and intentional.
- Don't place the pink gradient on large surfaces; it becomes garish.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280px.
- Touch targets: 44px minimum.
- Mobile nav: Dropdown from top, #0A0A0B fill, stacked links, coral-pink CTA pill at bottom.
- Content collapse: Hero chat input stays centered, scales from 640px → full-width at 480px. App gallery grid 3-col → 1-col at 640px.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Lovable's**
> Background #0A0A0B. Centered 100vh layout. Behind the main content: a
> radial gradient `radial-gradient(ellipse at 50% 60%, rgba(255,77,136,
> 0.2) 0%, transparent 60%)` with a 6s ease-in-out infinite pulse
> (opacity 0.1 → 0.3 → 0.1). H1 in Söhne 80px weight 500 line-height
> 1.05 color #F8F8F8 tracking -0.03em: "Build something Lovable". Below
> H1: a large pill chat input — 56px height, 28px radius, #111114 fill,
> 1px #24242A border, placeholder in Inter 17px color #A0A0A8 "Describe
> the app you want to build...". Submit button inside right: 36px
> circle with pink-to-peach gradient, white arrow icon.

**Build me an app gallery card like Lovable's**
> 3-column grid, 24px gap. Each card: #1A1A1F fill, 14px radius, 1px
> #24242A border, zero padding on image, app screenshot filling top
> 60% of card. Below image: 16px padding, app name in Söhne 17px 500
> color #F8F8F8, one-line tag in Inter 13px color #A0A0A8, small
> "Built with ♥" footer in 11px color coral-pink at 70% opacity.

**Build me a primary CTA button like Lovable's**
> 44px height, 10px radius, `linear-gradient(135deg, #FF4D88, #FF6F5C)`
> fill, Söhne 500 16px white text, 12/22px padding. Below the button:
> a subtle coral-pink glow `0 8px 24px rgba(255,77,136,0.25)`. Hover:
> gradient brightens 10% and glow grows to `0 12px 32px rgba(255,77,
> 136,0.35)`.
