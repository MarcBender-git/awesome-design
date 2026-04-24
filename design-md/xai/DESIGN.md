# xAI — DESIGN.md

**URL:** https://x.ai
**Category:** AI & ML Platforms
**Tagline:** Understand the universe — home of Grok
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Stark, reductive, obsidian-black. xAI's site is the brutalist end of the AI
design spectrum — pure black canvas, white type, no gradient warmth, no
accent color. The only decoration is occasional lowercase typography and
the "𝕏" logomark. It reads like a NASA monograph or an early Bauhaus
manifesto: serious, unornamented, utterly confident in the absence of
marketing dressing. The opposite of Cohere's warmth or MiniMax's vibrance.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #000000      | Pure-black page background              |
| --surface-secondary   | #0A0A0A      | Secondary near-black sections           |
| --surface-elevated    | #111111      | Cards, panels                           |
| --text-primary        | #FFFFFF      | Body text on dark                       |
| --text-secondary      | #999999      | Supporting copy                         |
| --text-muted          | #666666      | Captions, metadata                      |
| --accent-primary      | #FFFFFF      | CTA — pure white-on-black, no color     |
| --border-subtle       | #222222      | Dividers, card borders                  |
| --border-strong       | #444444      | Active state borders                    |

## 3. Typography Rules
**Font families**
- Display / Headings: Söhne or Neue Haas Grotesk Display — self-host (inferred)
- Body: Same as display (single-family system)
- Mono: Söhne Mono or Berkeley Mono — for Grok code samples

**Hierarchy**
| Level | Font   | Size     | Line-height | Weight | Tracking  |
| ----- | ------ | -------- | ----------- | ------ | --------- |
| H1    | Söhne  | 80–128px | 0.9         | 500    | -0.04em   |
| H2    | Söhne  | 48–64px  | 1.0         | 500    | -0.03em   |
| H3    | Söhne  | 20–24px  | 1.3         | 500    | -0.01em   |
| Body  | Söhne  | 15–17px  | 1.55        | 400    | normal    |
| Small | Söhne  | 12–13px  | 1.5         | 500    | 0.04em    |

## 4. Component Stylings
- **Primary button**: 40px height, zero radius (sharp rectangle), 10/20px padding, Söhne 500, white (#FFFFFF) fill, black text. Hover drops to 85% white.
- **Secondary button**: Same sharp shape, transparent fill, 1px #444444 border, white text. Hover brightens border to #FFFFFF.
- **Card**: #111111 fill, zero radius, 1px #222222 border, zero shadow, 32px padding. Borders are the only delineation.
- **Input**: 40px height, zero radius, 1px #444444 border, transparent fill, focus ring 1px white.
- **Navigation**: 56px height, black, 1px #222222 bottom border. Text links in Söhne 14px 500, all lowercase.
- **Logomark**: The "𝕏" (math italic X) or a custom serif X, large and lone.

## 5. Layout Principles
- Grid: 1400px max container, 12 columns, 16px gutter (tight).
- Spacing scale: 8px base (8, 16, 32, 48, 80, 128, 200).
- Whitespace philosophy: sparse-monumental. Single H1 dominates a 100vh hero; nothing else competes.
- Section rhythm: massive headline hero → single paragraph → product announcement card → footer. The whole page is 3-4 sections.

## 6. Depth & Elevation
Zero shadow, border-only system:
- L0: page (#000000)
- L1: card — #111111 fill + 1px #222222 border
- L2: hovered card — border brightens to #444444
- L3: modal rare — `0 40px 80px rgba(0,0,0,0.8)` + full-black scrim
The absence of shadow is the depth language; darker surfaces feel "closer".

## 7. Do's and Don'ts
**Do**
- Go pure black (#000000), never near-black.
- Set headlines at 100px+ on desktop; restraint in count, excess in scale.
- Use lowercase in nav and minor copy; sentence-case in H1.
- Zero-radius everywhere — sharp rectangles only.
- Let one single statement dominate each section; no crowded grids.

**Don't**
- Don't introduce an accent color — ever.
- Don't round anything; rectilinear is the identity.
- Don't use shadows; border-only.
- Don't add illustrations, 3D objects, or photography.
- Don't use "friendly" sans like Inter; institutional geometric only.

## 8. Responsive Behavior
- Breakpoints: 768, 1024, 1280, 1440px (fewer, bigger steps).
- Touch targets: 40px (sparse-layout tolerates tight).
- Mobile nav: Full-screen takeover, black fill, lowercase links stacked at 28px spacing.
- Content collapse: H1 scales from 128px → 48px at 640px; everything else nearly unchanged — content is already sparse.

## 9. Agent Prompt Guide

**Build me a hero section that looks like xAI's**
> Pure black (#000000) 100vh section. Single centered H1 in Söhne or
> Neue Haas Grotesk Display 128px weight 500 line-height 0.9 color
> #FFFFFF tracking -0.04em. Max 6 words. No subhead. No CTA. Just type.
> Below the type, a single small caption in Söhne 13px tracked 0.04em
> color #666666 with current company status ("𝕏.ai  ·  Building Grok").

**Build me a product announcement card like xAI's**
> Container max-width 800px. #111111 fill, zero radius, 1px #222222
> border, 48px padding. H3 Söhne 22px weight 500 color #FFFFFF. Body
> 16px color #999999 max-width 65ch. Single link-style CTA bottom-
> aligned: "Read more →" in Söhne 14px white, no button chrome.

**Build me a minimalist footer like xAI's**
> Full-width, #000000, 1px top border #222222, 80px vertical padding.
> Single row: left column = 𝕏 logomark at 40px, right column = 5
> lowercase nav links ("careers", "grok", "team", "research", "x.com")
> separated by 24px gap, each in Söhne 13px color #999999. Copyright
> line below in 12px #666666.
