# Cohere — DESIGN.md

**URL:** https://cohere.com
**Category:** AI & ML Platforms
**Tagline:** Own your AI — enterprise-grade LLM infrastructure
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Editorial, confident, and enterprise-serious without being cold. Cohere's site
reads like a New Yorker feature with AI inside: big serif display type, warm
saturated gradient photography in the hero (sunset oranges, city-dawn blues),
and a lot of white between ideas. The mood is "institutional adult" — built
for Fortune 500 procurement teams who want AI without the memelord aesthetic.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FAFAFA      | Off-white page background               |
| --surface-secondary   | #FFFFFF      | Cards, elevated panels                  |
| --surface-inverse     | #1C1C1C      | Dark sections, footer                   |
| --text-primary        | #1C1C1C      | Body text                               |
| --text-secondary      | #5A5A5A      | Supporting copy, metadata               |
| --text-on-dark        | #FAFAFA      | Text on dark surfaces                   |
| --accent-primary      | #FF7759      | Coral gradient accent (inferred)        |
| --accent-secondary    | #B93DD1      | Magenta gradient stop (inferred)        |
| --border-subtle       | #E5E5E5      | Dividers, form borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: CoHeadline (custom serif, self-host) — editorial contrast
- Body: CoText Sans (custom sans, self-host) — falls back to Inter
- Mono: JetBrains Mono (inferred, code samples in docs)

**Hierarchy**
| Level | Font         | Size    | Line-height | Weight | Tracking   |
| ----- | ------------ | ------- | ----------- | ------ | ---------- |
| H1    | CoHeadline   | 72–96px | 1.0         | 400    | -0.03em    |
| H2    | CoHeadline   | 44–56px | 1.1         | 400    | -0.02em    |
| H3    | CoText Sans  | 24–28px | 1.2         | 600    | -0.01em    |
| Body  | CoText Sans  | 16–18px | 1.6         | 400    | normal     |
| Small | CoText Sans  | 13–14px | 1.5         | 500    | 0.04em     |

## 4. Component Stylings
- **Primary button**: 48px height, 4px radius (nearly square), 16/28px padding, CoText Sans 500, charcoal (#1C1C1C) background, white text. Hover inverts to white fill + 1px charcoal border.
- **Secondary button**: Same dimensions, transparent fill, 1px charcoal border, charcoal text.
- **Card**: White background, 8px radius, subtle `0 1px 2px rgba(0,0,0,0.04)`, 32px padding. Border only on feature grid cards (1px #E5E5E5).
- **Input**: 44px height, 4px radius, 1px #E5E5E5 border, focus ring 2px charcoal.
- **Navigation**: 72px height, sticky, transparent → white with subtle shadow on scroll. Links in CoText Sans 500 15px.
- **Hero image panel**: Full-width photographic background with the coral-to-magenta gradient overlaid at 40% opacity for readability.

## 5. Layout Principles
- Grid: 1280px max-width container, 12 columns, 32px gutter.
- Spacing scale: 8px base (8, 16, 24, 32, 48, 64, 96, 128, 160).
- Whitespace philosophy: editorial-airy. Headlines get 40vh of vertical room to themselves.
- Section rhythm: photographic hero → white card section → dark dense section → logo strip → CTA. Photography carries the emotional weight; type does the work.

## 6. Depth & Elevation
Cohere is subtle-shadow, not flat:
- L0: page surface
- L1: card `0 1px 2px rgba(0,0,0,0.04)` — almost invisible, just a crease
- L2: popover / dropdown `0 4px 16px rgba(0,0,0,0.08)`
- L3: modal `0 24px 48px rgba(0,0,0,0.15)` + rgba(0,0,0,0.4) scrim
Photographic hero panels replace shadow as the primary depth cue.

## 7. Do's and Don'ts
**Do**
- Lead with a big serif headline — Cohere lives and dies by the display font.
- Use photography (architecture, cityscapes, nature) as the hero surface.
- Keep buttons nearly square (4px radius) and charcoal-first.
- Apply the coral-to-magenta gradient only as an overlay on photography, never as a button fill.
- Reserve white pages for mid-funnel content; lead with images.

**Don't**
- Don't use rounded pill buttons — it breaks the editorial tone.
- Don't place the gradient on solid backgrounds (it reads cheap).
- Don't use Inter or Geist — the custom serif is the whole voice.
- Don't overload hero imagery with text blocks; one H1 + one subhead.
- Don't animate photography (no Ken Burns pans).

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1440px.
- Touch targets: 44px minimum.
- Mobile nav: Drawer from left, opaque white, charcoal links stacked; "Request a demo" CTA pinned at drawer bottom.
- Content collapse: 12-col → 1-col at 768px; photographic hero crops to 4:5 on mobile with headline stacked below.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Cohere's**
> Full-viewport photographic background (cityscape at dusk, warm tones).
> Overlay a coral-to-magenta gradient (#FF7759 → #B93DD1) at 40% opacity.
> Headline in a serif display font (CoHeadline or Fraunces) at 88px
> desktop / 44px mobile, weight 400, line-height 1.0, color #FAFAFA,
> tracking -0.03em. Max 6 words. Subhead in sans at 18px, 60% opacity.
> Primary CTA: solid #1C1C1C background, white text, 4px radius, 48px
> height. Secondary CTA: ghost with 1px white border.

**Build me a product card section like Cohere's**
> 3-column grid, #FAFAFA page background. Each card: white fill, 8px
> radius, 1px #E5E5E5 border, 32px padding. Card title in serif 28px
> weight 400, body in sans 16px color #5A5A5A. Small arrow icon lower-left
> instead of a button. Hover: nothing — Cohere doesn't animate cards.

**Build me a logo strip like Cohere's**
> Grayscale logos at 40px height, evenly spaced across 1280px container,
> color #5A5A5A at 60% opacity. "Trusted by" label in small-caps sans
> 12px tracked 0.08em above the row.
