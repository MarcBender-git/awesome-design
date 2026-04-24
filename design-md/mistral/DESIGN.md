# Mistral — DESIGN.md

**URL:** https://mistral.ai
**Category:** AI & ML Platforms
**Tagline:** Frontier AI. In your hands.
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
French-minimalist but warm — think Le Monde typography meets a well-lit
atelier. Mistral pairs a dark near-black canvas with their signature warm
orange accent, using a custom gradient mesh hero that evokes a setting
Mediterranean sun. The feeling is European restraint over American
maximalism: fewer words, better fonts, one accent color, done well. It's
the most "designed" of the frontier-AI homepages.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #0A0A0A      | Near-black page background              |
| --surface-secondary   | #141414      | Secondary dark sections                 |
| --surface-elevated    | #1F1F1F      | Cards, elevated surfaces                |
| --text-primary        | #FAFAFA      | Body text on dark                       |
| --text-secondary      | #A3A3A3      | Supporting copy                         |
| --accent-primary      | #FA500F      | Signature Mistral orange (inferred)     |
| --accent-warm         | #FFB75E      | Gradient mesh warm stop                 |
| --accent-cool         | #FF2D55      | Gradient mesh cool stop                 |
| --border-subtle       | #2E2E2E      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Migra or Tuner (editorial serif, self-host) — distinctive French display
- Body: Söhne or Inter (self-host / next/font) — neutral sans
- Mono: JetBrains Mono — for code blocks

**Hierarchy**
| Level | Font   | Size     | Line-height | Weight | Tracking   |
| ----- | ------ | -------- | ----------- | ------ | ---------- |
| H1    | Migra  | 80–112px | 0.95        | 400    | -0.03em    |
| H2    | Migra  | 48–64px  | 1.05        | 400    | -0.02em    |
| H3    | Söhne  | 22–26px  | 1.25        | 500    | -0.01em    |
| Body  | Söhne  | 16–18px  | 1.55        | 400    | normal     |
| Small | Söhne  | 12–13px  | 1.45        | 500    | 0.06em     |

## 4. Component Stylings
- **Primary button**: 44px height, 6px radius, 14/24px padding, Söhne 500, orange (#FA500F) fill, white text. Hover darkens to #E03E00.
- **Secondary button**: Same dimensions, transparent fill, 1px #FAFAFA border at 30% opacity, white text. Hover fills border to 100%.
- **Card**: #1F1F1F background, 8px radius, zero border, zero shadow, 24–32px padding. Hover barely brightens background to #242424.
- **Input**: 44px height, 6px radius, 1px #2E2E2E border, focus ring 2px #FA500F at 50% opacity.
- **Navigation**: 64px height, transparent over hero, solidifies to #0A0A0A on scroll with 1px #2E2E2E bottom border.
- **Check-list item**: Orange checkmark icon (#FA500F) followed by Söhne 16px copy — the primary feature-list idiom.

## 5. Layout Principles
- Grid: 1280px max container, 12 columns, 32px gutter.
- Spacing scale: 4px base (4, 8, 16, 24, 32, 48, 64, 96, 128, 160).
- Whitespace philosophy: dramatic. H1 gets the full viewport; everything else earns its space.
- Section rhythm: gradient-mesh hero → dense feature rows → logo strip → dark-on-dark CTA. Minimal color variation; rhythm comes from type scale.

## 6. Depth & Elevation
Mistral is flat-dark; almost no shadow:
- L0: page surface (#0A0A0A)
- L1: card elevated via background lift to #1F1F1F, no shadow
- L2: popover `0 8px 24px rgba(0,0,0,0.4)` — the only shadow in the system
- L3: modal `0 24px 64px rgba(0,0,0,0.6)` + rgba(0,0,0,0.7) scrim
Gradient mesh in the hero is the depth cue; cards stay calm.

## 7. Do's and Don'ts
**Do**
- Lead with a massive serif H1 (Migra or equivalent) at 100px+ on desktop.
- Use one orange — #FA500F — everywhere. Don't dilute with secondary accents.
- Build the hero around a custom gradient mesh; reuse it subtly in feature panels.
- Keep buttons at 6px radius — not pill, not sharp.
- Check-mark feature lists in orange; they're Mistral's signature component.

**Don't**
- Don't go light-mode — Mistral is dark-first by identity.
- Don't use Inter or Roboto as display; the serif is the voice.
- Don't add neon blues, violets, or teals — they kill the warmth.
- Don't over-shadow cards — flat dark is the aesthetic.
- Don't auto-play the gradient mesh or layer video heroes; keep it static.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1440px.
- Touch targets: 44px minimum.
- Mobile nav: Overlay sheet from top, #0A0A0A background, stacked Söhne 500 links at 20px, orange CTA pill at bottom.
- Content collapse: H1 drops from 112px → 48px at 768px; gradient-mesh hero crops to maintain proportion. Feature cards stack to single column.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Mistral's**
> Background #0A0A0A with a custom gradient mesh: radial gradients of
> #FA500F at 30% opacity (upper-right), #FFB75E at 20% opacity (lower-
> left), #FF2D55 at 15% opacity (center), blurred heavily (120px filter
> blur). Headline in a serif display (Migra or Fraunces) at 112px weight
> 400 line-height 0.95 color #FAFAFA tracking -0.03em. Max 5 words.
> Subhead in Söhne or Inter 18px color #A3A3A3. Primary CTA: #FA500F fill
> white text 44px height 6px radius. Secondary CTA: ghost with 1px white
> border at 30% opacity.

**Build me a feature check-list like Mistral's**
> Two-column row, left column H2 in serif 56px weight 400, right column
> stacked check items: each item is `[orange checkmark icon #FA500F] +
> Söhne 16px color #FAFAFA`, separated by 16px vertical gap.

**Build me a dark CTA band like Mistral's**
> Full-width #141414, 128px vertical padding, centered layout. H2 in
> serif 64px weight 400 color #FAFAFA. Orange pill button below, 44px
> height 6px radius #FA500F fill. Subtle repeat of the gradient mesh at
> 10% opacity in the background.
