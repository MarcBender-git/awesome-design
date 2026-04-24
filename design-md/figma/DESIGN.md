# Figma — DESIGN.md

**URL:** https://figma.com
**Category:** Design & Creative
**Tagline:** Where teams design together
**Last extracted:** 2026-04-24

## 1. Visual Theme & Atmosphere
Playful-professional design-tool marketing. Figma's site channels the
brand's multicolor logo throughout — red/orange/green/teal/purple shapes
appearing as decorative accents, cursor pills, and illustrated vignettes.
The canvas is white with a friendly, slightly illustrated feel. The mood
is "tool-as-community" — not just software, but a movement. Typography
leans clean-modern with bold H1s; product screenshots are rendered with
real collaborative artifacts visible (multiple cursors, comment threads,
version history). Premium but warm, confident but approachable.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FFFFFF      | White canvas                            |
| --surface-secondary   | #F5F5F5      | Subtle gray sections                    |
| --surface-dark        | #0D0D0D      | Dark sections (community showcases)     |
| --surface-elevated    | #FFFFFF      | Cards                                   |
| --text-primary        | #000000      | Body text                               |
| --text-secondary      | #6B6B6B      | Supporting copy                         |
| --text-on-dark        | #FFFFFF      | Body on dark                            |
| --accent-red          | #F24E1E      | Logo red, heading accents               |
| --accent-orange       | #FF7262      | Logo orange, hover accents              |
| --accent-green        | #0ACF83      | Logo green, success states              |
| --accent-teal         | #1ABCFE      | Logo teal, info                         |
| --accent-purple       | #A259FF      | Logo purple, accent                     |
| --accent-primary      | #000000      | Primary CTA (black-on-white)            |
| --border-subtle       | #E5E5E5      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Whyte Inktrap (unique inktrap cuts) or Inter Display — self-host
- Body: Inter — next/font/google
- Mono: Fira Code or Berkeley Mono — for code snippets

**Hierarchy**
| Level | Font           | Size    | Line-height | Weight | Tracking |
| ----- | -------------- | ------- | ----------- | ------ | -------- |
| H1    | Whyte Inktrap  | 56–96px | 1.0         | 500    | -0.03em  |
| H2    | Whyte Inktrap  | 32–48px | 1.05        | 500    | -0.025em |
| H3    | Inter Display  | 22–26px | 1.25        | 600    | -0.015em |
| Body  | Inter          | 16–18px | 1.55        | 400    | -0.005em |
| Mono  | Fira Code      | 13–14px | 1.5         | 500    | normal   |

## 4. Component Stylings
- **Primary button**: 44px height, 6px radius, 0/18px padding, Inter 600 14px, `#000` fill, white text. Hover: `#2C2C2C`. Subtle `0 1px 2px rgba(0,0,0,0.05)` shadow.
- **Secondary button**: 44px height, white fill, 1px `#E5E5E5` border, `#000` text.
- **Canvas preview card** (hero artifact): white fill, 12px radius, 1px `#E5E5E5` border, `0 32px 64px rgba(0,0,0,0.08), 0 8px 16px rgba(0,0,0,0.04)` shadow, rendered as a Figma canvas with frame outlines, multiple cursor pills, and comment threads.
- **Cursor pill**: 28px pill-radius, Inter 600 12px, fills from logo palette (red/orange/green/teal/purple), tiny pointer SVG glyph top-left with name like "Alex M.".
- **Frame outline**: `#A259FF` (logo purple) 1.5px dashed border around product screenshots, with a small "Frame 1" label at top-left in `#A259FF` Mono 11px.
- **Navigation**: 72px height, sticky with white backdrop blur, Inter 500 14px links, right: "Log in" + black pill "Sign up".

## 5. Layout Principles
- Grid: 1280px max container, 12 columns, 32px gutter.
- Spacing scale: 4px base (4, 8, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: airy-but-populated — sections have strong breathing but multiple colorful shape decorations scattered asymmetrically.
- Section rhythm: hero with canvas preview + cursor scatter → "what people make with Figma" community showcase → feature cards (Design, Prototype, Collaborate, FigJam, Dev Mode) → customer stories → pricing → CTA.

## 6. Depth & Elevation
Soft layered shadows, cinematic on the hero:
- L0: page (white)
- L1: card (white + 1px `#E5E5E5`)
- L2: canvas preview `0 32px 64px rgba(0,0,0,0.08), 0 8px 16px rgba(0,0,0,0.04)`
- L3: modal `0 48px 96px rgba(0,0,0,0.12)`
Colored shapes (logo-palette blobs) have no shadow — they're flat geometric decorations.

## 7. Do's and Don'ts
**Do**
- Use Figma's logo colors (red/orange/green/teal/purple) as scattered shape decorations or cursor accents.
- Render real Figma canvas as the hero — frames, cursors, comment threads visible.
- Use Whyte Inktrap (or similar inktrap-cut display) — distinctive at large sizes.
- Include live-cursor pills with colorful names in the hero.
- Use `#A259FF` purple frame outlines around product shots, mimicking Figma's own UI.

**Don't**
- Don't mute the palette — Figma thrives on vibrant multicolor.
- Don't use Chrome-style bland imagery; always render Figma-native artifacts.
- Don't center everything; Figma's layouts use asymmetric decoration.
- Don't replace inktrap display with generic sans; the inktraps are the signature.
- Don't use shadow on the colorful shapes — they're flat.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1440px.
- Touch targets: 44px minimum.
- Mobile nav: sheet from right, white fill, stacked Inter 500 18px links, black CTA pill at bottom.
- Content collapse: cursor pills reduce to 2 on mobile; canvas preview scales to 92% width; colorful shape decorations repositon to not crowd H1.

## 9. Agent Prompt Guide

**Build me a hero that looks like Figma's**
> Background white. Container max-width 1280px centered. H1 Whyte
> Inktrap 88px weight 500 line-height 1.0 color `#000` tracking
> -0.03em "Where teams design together". Subhead Inter 19px color
> `#6B6B6B` max-width 52ch. Primary CTA `#000` fill white text
> 44px 6px radius "Get started for free". Scatter 5 colorful
> geometric shapes around the hero area in logo palette (red,
> orange, green, teal, purple) — circles and rounded squares,
> flat, no shadow. Below CTA: canvas-preview card (white fill,
> 12px radius, soft layered shadow) showing a mock Figma frame
> with 3–4 cursor pills in palette colors labeled "Alex",
> "Priya", "Jamie".

**Build me a Figma community-showcase masonry**
> Full-width `#F5F5F5`. H2 Whyte Inktrap 44px weight 500 `#000`
> "Made in Figma". Masonry grid, 3 cols at 1280px, 16px gutter.
> Each tile: white fill, 8px radius, 1px `#E5E5E5` border,
> embedded Figma community file preview, author avatar + name at
> bottom. Hover: `0 12px 32px rgba(0,0,0,0.1)` lift.

**Build me a Figma feature card with frame outline**
> White fill, 16px radius, 1px `#E5E5E5` border, 40px padding.
> Product screenshot wrapped in 1.5px dashed `#A259FF` frame with
> small "Frame 1" label top-left in `#A259FF` Mono 11px. H3 Inter
> Display 24px `#000` weight 600. Body Inter 16px `#6B6B6B`.
