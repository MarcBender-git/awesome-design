# Raycast — DESIGN.md

**URL:** https://raycast.com
**Category:** Developer Tools
**Tagline:** Your shortcut to everything
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Cinematic-keyboard. Raycast's site opens with a looping video hero — 3D
rendered iso-cubes and floating keyboard glyphs — set against a pure-black
canvas with a signature red-coral (#FF6363) accent. The feel is "prestige
Apple-adjacent hardware launch" applied to a productivity launcher.
Glass-blurred app previews float above gradient backdrops; command-palette
UI gets rendered at hero scale; every surface reads sealed-aluminum clean.
Where Alfred reads "utility for devs," Raycast reads "designer tool that
devs also love."

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #000000      | Pure-black canvas                       |
| --surface-secondary   | #0A0A0A      | Secondary dark sections                 |
| --surface-elevated    | #111111      | Cards, panels                           |
| --surface-glass       | rgba(255,255,255,0.05) | Glass-blur overlay panels      |
| --text-primary        | #FFFFFF      | Body text on dark                       |
| --text-secondary      | #9B9B9B      | Supporting copy                         |
| --accent-primary      | #FF6363      | Signature Raycast red-coral             |
| --accent-hover        | #FF4747      | Hover deeper coral                      |
| --accent-gradient-a   | #FF6363      | Gradient stop A                         |
| --accent-gradient-b   | #CC2E2E      | Gradient stop B                         |
| --border-subtle       | rgba(255,255,255,0.08) | Dividers, card borders          |

## 3. Typography Rules
**Font families**
- Display / Headings: Inter Display or SF Pro Display — self-host
- Body: Inter — next/font/google
- Mono: SF Mono or JetBrains Mono — for keyboard glyphs and shortcuts

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking  |
| ----- | ------------- | ------- | ----------- | ------ | --------- |
| H1    | Inter Display | 64–96px | 1.05        | 600    | -0.035em  |
| H2    | Inter Display | 36–48px | 1.1         | 600    | -0.025em  |
| H3    | Inter Display | 20–24px | 1.3         | 600    | -0.015em  |
| Body  | Inter         | 15–17px | 1.55        | 400    | -0.01em   |
| Mono  | SF Mono       | 12–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 44px height, 10px radius, 12/22px padding, Inter 500, red-coral (#FF6363) fill, white text. Hover deepens to #FF4747.
- **Secondary button**: Same dimensions, transparent fill, 1px rgba(255,255,255,0.12) border, white text. Hover: border brightens + glass backdrop blur.
- **Card**: #111111 fill, 14px radius, 1px rgba(255,255,255,0.08) border, zero shadow, 24–32px padding.
- **Command-palette pill (hero)**: 56px height, 12px radius, backdrop-filter blur(40px), rgba(255,255,255,0.05) fill, 1px rgba(255,255,255,0.1) border. Left: 20px search icon. Placeholder SF Mono 14px "Type a command...". Right: glowing coral ↵ glyph chip.
- **Keyboard glyph chip**: 22px height, 4/6px padding, 4px radius, rgba(255,255,255,0.08) fill, SF Mono 11px. Used for "⌘", "⌥", "⇧", "↵".
- **Navigation**: 56px height, sticky, transparent until scroll (then heavy backdrop blur). Minimalist links, coral "Download for Mac" CTA right-aligned.

## 5. Layout Principles
- Grid: 1240px max container, 12 columns, 24px gutter.
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: cinematic. Hero sections are tall (100vh+) with generous vertical breathing; feature bands use parallax scroll.
- Section rhythm: video hero with command-palette overlay → animated feature strip (AI, windows, snippets, scripts) → extension marketplace grid → pricing tier cards → testimonial strip with circular avatars.

## 6. Depth & Elevation
Glass + glow:
- L0: page (#000)
- L1: card (#111 + 1px border)
- L2: floating panel — backdrop-filter blur(40px), rgba(255,255,255,0.05) fill, 1px rgba(255,255,255,0.1) border
- L3: modal `0 48px 96px rgba(0,0,0,0.8)` + 20px blurred scrim
Glass is the signature — every hero / floating element uses backdrop-filter.

## 7. Do's and Don'ts
**Do**
- Use pure black (#000000) as the canvas — off-blacks feel generic here.
- Render a command-palette pill at hero scale with visible keyboard glyphs.
- Include a looping video or animated 3D element in the hero.
- Use backdrop-filter blur for floating panels — it's the brand's signature.
- Show keyboard shortcuts throughout (⌘K, ⌥Space, ↵).

**Don't**
- Don't use Geist or generic Inter as the display face — Inter Display with heavy negative tracking is the voice.
- Don't square the command-palette pill; 10–12px radius is correct.
- Don't dilute the coral with pink; #FF6363 is the exact hue.
- Don't use a white canvas by default; Raycast is dark-first.
- Don't over-animate — cinematic parallax only; no bouncy motion.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1440px.
- Touch targets: 44px minimum.
- Mobile nav: Full-screen overlay, black fill, stacked Inter 500 18px links, coral CTA pill at bottom.
- Content collapse: Hero video stays full-width with 3D elements scaling down; command-palette pill stays centered; feature grids 4-col → 2-col at 768px.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Raycast's**
> Background #000000. Full 100vh layout. Backdrop: a looping muted
> video or gradient mesh (#FF6363 radial → transparent at 40%).
> Centered stack: H1 in Inter Display 88px weight 600 line-height
> 1.05 color #FFFFFF tracking -0.035em "Your shortcut to everything".
> Subhead Inter 18px color #9B9B9B max-width 540px. Below: a
> command-palette pill — 56px height, 12px radius, backdrop-filter
> blur(40px), rgba(255,255,255,0.05) fill, 1px rgba(255,255,255,
> 0.1) border. Placeholder SF Mono 14px color #9B9B9B "Type a
> command...". Right edge: coral (#FF6363) glowing ↵ glyph chip.

**Build me an extension card grid like Raycast's**
> 4-column grid at 1240px, 24px gap. Each card: #111111 fill, 14px
> radius, 1px rgba(255,255,255,0.08) border, zero padding on icon.
> 40px rounded-square app icon top-left, Inter Display 17px 600
> color #FFFFFF title, Inter 14px color #9B9B9B body, bottom row:
> 16px avatar circle + author name + star count. Hover: border
> brightens to coral at 40% opacity + `translateY(-2px)` lift.

**Build me a keyboard shortcut inline display**
> Inline row of glyph chips. Each chip: 22px height, 4/6px padding,
> 4px radius, rgba(255,255,255,0.08) fill, 1px rgba(255,255,255,
> 0.08) border, SF Mono 11px color #FFFFFF. Glyphs like "⌘", "⌥",
> "K" — 4px gap between chips. Used inline in docs sentences for
> shortcut display (e.g., "Press ⌘ K to search").
