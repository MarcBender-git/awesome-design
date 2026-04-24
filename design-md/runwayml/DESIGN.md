# Runway — DESIGN.md

**URL:** https://runwayml.com
**Category:** Design & Creative
**Tagline:** Building AI to simulate the world
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Cinematic. Runway's site is a film studio masquerading as a landing page —
full-bleed video heroes, enormous serif display type set at editorial scale,
and a palette that shifts from deep black to paper-warm beige depending on
the section. Between every module, a short generative video plays behind
large silent type. The mood: auteur, ambitious, slightly unreadable on
purpose. Made for filmmakers, not product managers.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #0B0B0B      | Near-black cinematic background         |
| --surface-secondary   | #1A1A1A      | Secondary dark sections                 |
| --surface-paper       | #EDE6D3      | Warm beige "film negative" sections     |
| --text-primary        | #F5F1E8      | Light text on dark                      |
| --text-secondary      | #A8A39B      | Supporting copy on dark                 |
| --text-paper          | #1A1A1A      | Text on beige surfaces                  |
| --accent-primary      | #F5F1E8      | CTA on dark (off-white, not pure)       |
| --accent-secondary    | #1A1A1A      | CTA on paper (dark-on-beige)            |
| --border-subtle       | #2A2A2A      | Dividers on dark, nearly invisible      |

## 3. Typography Rules
**Font families**
- Display / Headings: GT Sectra or Tiempos Headline (editorial serif) — self-host
- Body: GT America Mono or Söhne — self-host
- Secondary: Custom Runway mono for captions (inferred)

**Hierarchy**
| Level | Font            | Size      | Line-height | Weight | Tracking  |
| ----- | --------------- | --------- | ----------- | ------ | --------- |
| H1    | GT Sectra       | 100–144px | 0.95        | 400    | -0.04em   |
| H2    | GT Sectra       | 56–80px   | 1.0         | 400    | -0.03em   |
| H3    | GT America Mono | 14–16px   | 1.4         | 500    | 0.08em    |
| Body  | Söhne           | 16–18px   | 1.55        | 400    | normal    |
| Small | GT America Mono | 11–12px   | 1.4         | 500    | 0.12em    |

## 4. Component Stylings
- **Primary button**: 44px height, zero radius (hard rectangle), 12/24px padding, GT America Mono 500 13px uppercase tracked 0.1em, off-white (#F5F1E8) fill, black text. Hover darkens to #DDD7C8.
- **Secondary button**: Same sharp-edged shape, 1px #F5F1E8 border, transparent fill, off-white text.
- **Card**: Video preview covers card top, zero radius, overlay caption in GT Sectra + GT America Mono timestamp. Cards have no borders — the cinematic black is the edge.
- **Video thumbnail**: 16:9, autoplay-muted on viewport enter, pauses on leave.
- **Navigation**: 72px height, transparent over hero video, solidifies to #0B0B0B on scroll. Links in GT America Mono uppercase 13px.
- **Chapter / section label**: Uppercase GT America Mono 12px tracked 0.15em + a short number "01 / 08" counter.

## 5. Layout Principles
- Grid: 1440px max container, asymmetric — no consistent column grid, sections use bespoke layouts.
- Spacing scale: 4px base (4, 8, 16, 24, 40, 64, 96, 144, 200).
- Whitespace philosophy: cinematic. Sections consume 100vh routinely; the scroll is slow and intentional.
- Section rhythm: video hero → paper-warm interlude → video case study → big-type quote → CTA. Color swaps between dark and paper create chapter breaks.

## 6. Depth & Elevation
Video replaces shadow:
- L0: page (black or paper)
- L1: content on surface — no shadow, just typography weight
- L2: video-in-video overlays — scaled down, zero border, zero shadow
- L3: modal rarely — `0 40px 80px rgba(0,0,0,0.6)` + full black scrim
The video motion itself IS the depth.

## 7. Do's and Don'ts
**Do**
- Use enormous serif display type — 120px+ H1 on desktop.
- Run autoplaying silent video behind hero copy.
- Mix dark-mode and paper-warm-mode sections for chapter-style rhythm.
- Caption everything in uppercase mono with wide tracking.
- Use asymmetric bespoke layouts per section, not a strict grid.

**Don't**
- Don't use Inter, Roboto, or Geist — editorial serif is the voice.
- Don't round button corners; sharp rectangles only.
- Don't use saturated color — the palette is black, beige, and off-white.
- Don't autoplay video with sound.
- Don't use generic "Get Started" CTAs without strong typographic treatment.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1440px.
- Touch targets: 44px minimum.
- Mobile nav: Full-screen takeover, #0B0B0B background, serif links in stacked column.
- Content collapse: H1 scales from 144px → 56px at 640px; video heroes maintain 16:9 but crop safely.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Runway's**
> Full-viewport (100vh) section with background video loop autoplay-
> muted, playsinline, filling the container with object-fit: cover. Dark
> overlay rgba(0,0,0,0.25) on top. Centered or bottom-left anchored H1
> in an editorial serif (GT Sectra or Fraunces) at 120px weight 400
> line-height 0.95 color #F5F1E8 tracking -0.04em. Above the H1: a mono
> uppercase label "01 / INTRODUCTION" in 12px tracked 0.15em. Below: two
> sharp-cornered buttons (zero radius) — primary is off-white fill, black
> mono text; secondary is 1px white border, transparent fill.

**Build me a paper-warm case-study section like Runway's**
> Full-width section with #EDE6D3 background. Asymmetric two-column:
> 70% left is H2 in GT Sectra 80px weight 400 color #1A1A1A. 30% right
> is a body paragraph in Söhne 18px color #1A1A1A + mono uppercase
> caption "CASE STUDY 02" 12px tracked 0.12em. Below: 16:9 video
> embed, zero radius, no shadow.

**Build me a chapter-divider CTA band like Runway's**
> Full-width #0B0B0B. 200px vertical padding. Centered H2 in GT Sectra
> 80px weight 400 color #F5F1E8. Single mono button "CONTINUE →" in
> uppercase 13px tracked 0.1em, 1px #F5F1E8 border, transparent fill.
> Above H2: mono label "CHAPTER END 03 / 08".
