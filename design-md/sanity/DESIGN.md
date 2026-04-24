# Sanity — DESIGN.md

**URL:** https://sanity.io
**Category:** SaaS & Productivity
**Tagline:** The content operating system for the AI era
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Red-dot structured content. Sanity's site is one of the few headless-CMS
marketing pages that doesn't look like a conference-landing template — a
stark white canvas accented by a signature vermilion red (#F03E2F) and
a recurring motif of orange-and-black dot patterns (representing
structured data nodes). The voice is developer-first with editorial
precision ("Your content, in structure you design"), and the visual
language skews toward code-preview splits: TypeScript schemas beside
rendered front-end output. The mood is "CMS that doesn't apologize for
being technical."

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FFFFFF      | Page background                         |
| --surface-secondary   | #F6F6F6      | Secondary neutral sections              |
| --surface-dark        | #0D0D0D      | Dark mode / code blocks                 |
| --surface-elevated    | #FFFFFF      | Cards (day)                             |
| --text-primary        | #0D0D0D      | Body text (day)                         |
| --text-secondary      | #666666      | Supporting copy                         |
| --text-on-dark        | #FAFAFA      | Text on dark                            |
| --accent-primary      | #F03E2F      | Signature Sanity vermilion red          |
| --accent-hover        | #D62C1F      | Hover deeper red                        |
| --accent-orange       | #FF8200      | Orange dot-pattern stop                 |
| --border-subtle       | #E5E5E5      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: PP Neue Montreal or Inter — self-host
- Body: Inter — next/font/google
- Mono: JetBrains Mono — for TypeScript schemas and GROQ queries

**Hierarchy**
| Level | Font             | Size    | Line-height | Weight | Tracking  |
| ----- | ---------------- | ------- | ----------- | ------ | --------- |
| H1    | PP Neue Montreal | 56–80px | 1.05        | 500    | -0.03em   |
| H2    | PP Neue Montreal | 32–44px | 1.1         | 500    | -0.02em   |
| H3    | PP Neue Montreal | 20–24px | 1.3         | 500    | -0.015em  |
| Body  | Inter            | 16–18px | 1.55        | 400    | normal    |
| Mono  | JetBrains Mono   | 13–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 44px height, 6px radius, 12/20px padding, Inter 600, red (#F03E2F) fill, white text. Hover deepens to #D62C1F.
- **Secondary button**: Same dimensions, white fill, 1px #0D0D0D border, dark text. Hover: fill #F6F6F6.
- **Card**: White fill, 8px radius, 1px #E5E5E5 border, zero shadow, 24–32px padding. Hover: border deepens to #999.
- **Dot-pattern background**: SVG tile of alternating black + orange (#FF8200) dots on 24px grid. Used as decorative background behind content cards and hero subsections.
- **Code/schema split**: Side-by-side 2-col layout — left: TypeScript schema in dark code block (#0D0D0D fill, JetBrains Mono 13px, red keywords, orange identifiers); right: rendered preview in white-bordered frame.
- **Navigation**: 72px height, sticky, white backdrop blur on scroll. Inter 500 15px links, red "Start building" pill CTA right-aligned.

## 5. Layout Principles
- Grid: 1280px max container, 12 columns, 24px gutter.
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: editorial-technical. Hero uses generous white space; below-fold packs code/UI splits tight.
- Section rhythm: bold-type hero → dot-pattern band with positioning → code/UI split panel → customer logo grid → testimonial cards → pricing tier table → CTA band.

## 6. Depth & Elevation
Flat with dot-pattern texture:
- L0: page (#FFFFFF)
- L1: card (1px #E5E5E5 border)
- L2: hovered card (border deepens to #999, no shadow)
- L3: modal `0 24px 48px rgba(13,13,13,0.16)` + scrim
Dot-patterns provide visual texture in lieu of gradients or shadows.

## 7. Do's and Don'ts
**Do**
- Use the exact vermilion red (#F03E2F) — not crimson, not scarlet.
- Include dot-pattern backgrounds (orange + black on 24px grid) as texture.
- Show TypeScript schemas beside rendered front-end previews in split views.
- Keep the canvas white; Sanity is aggressively light-first.
- Use PP Neue Montreal or similar geometric display type; avoid humanist serifs.

**Don't**
- Don't use gradients or glows; Sanity's depth is flat-with-border.
- Don't use photography as the hero — the hero is type + dot pattern.
- Don't soften the red to coral; the vermilion is deliberate.
- Don't crowd the canvas with decoration — dot patterns are the ONLY decoration.
- Don't skip code previews; the TypeScript schema is part of the marketing.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1440px.
- Touch targets: 44px minimum.
- Mobile nav: Drawer from right, white fill, stacked Inter 600 16px links, red CTA pill at bottom.
- Content collapse: Code/UI splits stack vertically (code top, preview below); dot-pattern backgrounds simplify to smaller 16px grid; pricing table scrolls horizontally.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Sanity's**
> White background with a dot-pattern SVG layer — 24px grid of
> alternating 4px circles in orange (#FF8200) and black (#0D0D0D)
> at 40% opacity, positioned top-right 60% of viewport. Two-column
> at 1024px+. Left 55%: H1 PP Neue Montreal 72px weight 500 line-
> height 1.05 color #0D0D0D tracking -0.03em "Your content, in
> structure you design." Subhead Inter 18px color #666666 max-width
> 520px. Primary CTA: red (#F03E2F) fill, white text, 44px 6px
> radius "Start building". Secondary ghost with #0D0D0D border
> "Get a demo".

**Build me a Sanity schema-preview split**
> 2-column layout, 60/40 split. Left column (60%): dark code block
> #0D0D0D fill, 8px radius, 24px padding. JetBrains Mono 13px
> TypeScript schema with syntax highlighting — keywords red
> (#F03E2F), identifiers orange (#FF8200), strings muted green,
> comments #666. File label top "schemas/post.ts" in #666 13px
> Inter. Right column (40%): white-bordered frame containing the
> rendered preview (headline, hero image, body text) exactly as the
> schema produces.

**Build me a dot-pattern section divider**
> Full-width band, 240px tall. Background: SVG tile of 4px circles
> on 24px grid, alternating black (#0D0D0D) and orange (#FF8200) at
> 50% opacity. Centered H2 PP Neue Montreal 48px weight 500 color
> #0D0D0D tracking -0.025em "Structured by you, agentic by default."
> Small subhead below in Inter 16px color #666666 max-width 480px.
