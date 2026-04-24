# Notion — DESIGN.md

**URL:** https://notion.so
**Category:** Design & Creative
**Tagline:** The AI workspace that works for you
**Last extracted:** 2026-04-24

## 1. Visual Theme & Atmosphere
Warm-minimalism. Notion's marketing is the gold-standard reference for
"editorial SaaS" — a soft cream-white canvas, a gentle serif display
with Charter-like character, playful illustrated vignettes in muted
pastels, and copious emoji used as brand-native decoration. The mood
is "a notebook you love going back to." Calm, organized, human. The
product itself is rendered as pages-in-perspective with illustrations,
emoji cover art, and database views. A single faint blue accent anchors
links; the overall warmth comes from the paper-cream canvas and serif
type pairing.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #F7F6F3      | Notion paper-cream canvas (signature)   |
| --surface-secondary   | #FFFFFF      | White sections                          |
| --surface-dark        | #191918      | Dark sections                           |
| --surface-elevated    | #FFFFFF      | Cards                                   |
| --text-primary        | #191918      | Body text                               |
| --text-secondary      | #787774      | Supporting copy                         |
| --text-on-dark        | #F7F6F3      | Body on dark                            |
| --accent-primary      | #191918      | Black CTAs                              |
| --accent-blue         | #2E7BCB      | Link blue                               |
| --accent-peach        | #FAEBDD      | Soft peach illustration wash            |
| --accent-sage         | #DBEDDB      | Soft sage illustration wash             |
| --accent-sky          | #D3E5EF      | Soft sky illustration wash              |
| --border-subtle       | #E8E4D9      | Dividers on cream                       |

## 3. Typography Rules
**Font families**
- Display / Headings: Lyon Display (Commercial Type) — self-host (editorial serif)
- Body: Inter or Söhne — next/font/google / self-host
- Mono: iA Writer Mono or JetBrains Mono — for code
- Emoji: native system emoji used throughout as brand elements

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking  |
| ----- | ------------- | ------- | ----------- | ------ | --------- |
| H1    | Lyon Display  | 56–96px | 1.05        | 500    | -0.02em   |
| H2    | Lyon Display  | 32–48px | 1.1         | 500    | -0.015em  |
| H3    | Inter / Söhne | 20–24px | 1.3         | 600    | -0.01em   |
| Body  | Inter / Söhne | 16–18px | 1.6         | 400    | -0.005em  |
| Mono  | iA Writer M.  | 13–14px | 1.5         | 400    | normal    |

## 4. Component Stylings
- **Primary button**: 40px height, 6px radius, 0/16px padding, Inter 600 14px, `#191918` fill, `#F7F6F3` text. Hover: `#000`. Subtle shadow.
- **Secondary button**: 40px height, white fill, 1px `#E8E4D9` border, dark text.
- **Page preview card** (hero artifact): white fill, 12px radius, 1px `#E8E4D9` border, `0 24px 48px rgba(0,0,0,0.08)` shadow, renders a Notion page with an emoji cover 🌿/📓/☕, H1, body text, a database table block, and a linked-page callout.
- **Emoji cover block**: 40px emoji positioned top-left of page mocks, acting as the visual "hero" of the page — this is Notion-native branding.
- **Illustrated vignette**: soft watercolor-style illustrations in muted pastels (peach, sage, sky), drawn lightly, featuring plants, stationery, birds.
- **Navigation**: 60px height, sticky with cream backdrop blur. Inter 500 14px nav links, right: "Log in" ghost + dark pill "Get Notion free".

## 5. Layout Principles
- Grid: 1200px max container, 12 columns, 32px gutter.
- Spacing scale: 4px base (4, 8, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: editorial-generous. Sections clock 96–128px padding; copy columns cap at 56ch for reading comfort.
- Section rhythm: hero with serif H1 + emoji + page preview → "all-in-one workspace" feature cards → customer logos → templates showcase (Notion templates grid) → AI feature deep-dive → pricing → warm CTA band.

## 6. Depth & Elevation
Soft shadows, illustrative depth:
- L0: page (`#F7F6F3` cream)
- L1: card (white + 1px `#E8E4D9`)
- L2: page-preview `0 24px 48px rgba(0,0,0,0.08)` — cinematic lift
- L3: modal `0 48px 96px rgba(0,0,0,0.15)` + warm scrim
Illustrations are unshadowed; Notion pages have the signature floating paper feel.

## 7. Do's and Don'ts
**Do**
- Use cream `#F7F6F3` as page canvas — the brand warmth depends on it.
- Pair Lyon Display (or similar editorial serif) with clean sans body.
- Use emoji as first-class design elements — page covers, section markers, bullet decoration.
- Include soft pastel illustrations (peach/sage/sky) as quiet decoration.
- Write copy in warm second-person voice — "You'll feel at home."

**Don't**
- Don't use pure white canvas — warmth is the signature.
- Don't use sans-serif for H1 — Lyon Display's slight character is load-bearing.
- Don't use vibrant saturated colors — illustrations stay muted.
- Don't over-illustrate; vignettes are quiet, not decorative in a busy way.
- Don't skip emoji — it's the Notion-native typographic element.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1440px.
- Touch targets: 44px minimum.
- Mobile nav: sheet from top, cream fill, stacked Inter 500 18px links, dark pill CTA at bottom.
- Content collapse: page-preview scales to 92% width; H1 scales 96 → 48px; illustrations reposition below copy rather than beside.

## 9. Agent Prompt Guide

**Build me a hero that looks like Notion's**
> Background `#F7F6F3` cream. Container max-width 1200px centered.
> H1 Lyon Display 80px weight 500 line-height 1.05 color `#191918`
> tracking -0.02em, max 2 lines. Prefix the H1 with an emoji at
> 56px inline ("🪴" or "📓"). Subhead Inter 18px `#787774` max-width
> 56ch. Primary CTA `#191918` fill cream text 40px 6px radius "Get
> Notion free". Secondary: white fill 1px `#E8E4D9` border.
> Below: page-preview card with emoji cover block (40px emoji top-
> left), page title in Lyon Display 32px, body text in Inter 16px,
> a database table block (columns: Name, Status, Assignee), and a
> linked-page callout with emoji icon.

**Build me a Notion feature-tile**
> White fill, 16px radius, 1px `#E8E4D9` border, 40px padding.
> Top-left: emoji icon at 32px ("📝" / "📅" / "🗂️"). H3 Lyon
> Display 28px weight 500 `#191918`. Body Inter 16px `#787774`
> max 44ch. Soft pastel wash behind emoji (`#FAEBDD` circle, 48px).

**Build me a Notion template-showcase grid**
> Full-width cream. H2 Lyon Display 44px weight 500 `#191918`
> "Start with a template". 4-col grid at 1280px, 24px gutter.
> Each tile: white fill, 8px radius, 1px `#E8E4D9` border, Notion
> page preview inside (emoji cover + title + truncated content).
> Hover: `0 16px 32px rgba(0,0,0,0.08)` lift + slight scale(1.02).
