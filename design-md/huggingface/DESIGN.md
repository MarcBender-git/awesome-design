# Hugging Face — DESIGN.md

**URL:** https://huggingface.co
**Category:** AI & ML Platforms
**Tagline:** The AI community building the future
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Warm, earnest, community-run. Hugging Face's site feels like GitHub's more
emotional cousin: warm yellow (#FFD21E) as the brand anchor, emoji
decoration everywhere (🤗 🌍 🐌 🚀), and dense lists of models/datasets/spaces
packed into the page like a library card catalog. Where most AI sites
aspire to "serious infra," HF leans the other way — friendly, open-source-
native, a little goofy. The design says "we're nerds, and we're glad you're
here."

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FFFFFF      | Page background (day)                   |
| --surface-secondary   | #F8F9FB      | Secondary light sections                |
| --surface-dark        | #0F1419      | Dark mode background                    |
| --surface-elevated    | #1A1F26      | Cards on dark                           |
| --text-primary        | #1F2937      | Body text on light                      |
| --text-secondary      | #6B7280      | Supporting copy                         |
| --text-on-dark        | #E5E7EB      | Text on dark                            |
| --accent-primary      | #FFD21E      | Signature warm yellow                   |
| --accent-hover        | #FFB800      | Hover deeper amber                      |
| --accent-link         | #0066CC      | Link blue                               |
| --border-subtle       | #E5E7EB      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Source Sans 3 or system sans — unfussy, readable
- Body: Same as display
- Mono: IBM Plex Mono or JetBrains Mono — for model IDs, code

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking  |
| ----- | ------------- | ------- | ----------- | ------ | --------- |
| H1    | Source Sans 3 | 40–52px | 1.15        | 700    | -0.01em   |
| H2    | Source Sans 3 | 28–32px | 1.2         | 700    | -0.01em   |
| H3    | Source Sans 3 | 18–20px | 1.3         | 600    | normal    |
| Body  | Source Sans 3 | 15–16px | 1.55        | 400    | normal    |
| Mono  | Plex Mono     | 13–14px | 1.5         | 400    | normal    |

## 4. Component Stylings
- **Primary button**: 36px height, 6px radius, 8/14px padding, Source Sans 3 600, yellow (#FFD21E) fill, dark (#1F2937) text. Hover deepens to #FFB800.
- **Secondary button**: Same dimensions, white fill, 1px #E5E7EB border, dark text.
- **Card (model / dataset)**: White fill, 8px radius, 1px #E5E7EB border, zero shadow, 16px padding. Hover: border darkens to #9CA3AF, no transform.
- **Emoji indicator**: 16–20px inline emoji to the left of the title (model mascots, Space icons).
- **Tag chip**: 22px height, 4/8px padding, 4px radius, pastel fill (pink/blue/green/yellow at 20% opacity) + dark text. Used for task categories.
- **Navigation**: 52px height, white, 1px bottom border. Logo (🤗) left, search center, user menu right.
- **Trending / activity row**: Author avatar + mono model name + tag chips + download count in small mono.

## 5. Layout Principles
- Grid: 1440px max container, 12 columns, 16px gutter (tight to support dense lists).
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64).
- Whitespace philosophy: dense-friendly. The homepage packs thousands of entities; breathing room is at the top, crowd below.
- Section rhythm: branded hero with emoji → trending row (horizontal scroll) → model/dataset/space sections (3-col or list) → community spotlight. List density is intentional; HF is a catalog.

## 6. Depth & Elevation
Border-first, minimal shadow:
- L0: page (#FFFFFF)
- L1: card with 1px #E5E7EB border, no shadow
- L2: dropdown / popover `0 4px 12px rgba(0,0,0,0.08)`
- L3: modal `0 20px 48px rgba(0,0,0,0.15)` + scrim
The emoji + yellow accent creates more visual depth than any shadow would.

## 7. Do's and Don'ts
**Do**
- Use emoji freely — 🤗 is the mascot, but other emoji decorate Space cards naturally.
- Lead with the warm yellow (#FFD21E) as a reassuring anchor.
- Keep type sizes modest — HF pages ship lots of content, not one big hero.
- Use mono for every identifier (model names, org slugs, tags).
- Show activity (download counts, likes, last-updated) — the community IS the product.

**Don't**
- Don't make the hero dominate — the listings below are the real content.
- Don't use corporate blue as the primary accent; yellow is the identity.
- Don't hide tags/chips behind hover — surface categorization always.
- Don't use gradient decoration; HF is flat and friendly.
- Don't omit emoji — removing them strips the voice.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1440px.
- Touch targets: 36px minimum (list-heavy UI tolerates tighter).
- Mobile nav: Hamburger → dropdown, white fill, stacked links.
- Content collapse: Model/dataset 3-col grid → 1-col at 640px with vertical-list layout. Horizontal-scroll activity rows stay horizontal on mobile.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Hugging Face's**
> Background #FFFFFF. Container max-width 1280px, 64px top padding,
> center-left aligned. H1 in Source Sans 3 or Inter 48px weight 700
> line-height 1.15 color #1F2937: add a mascot emoji 🤗 as the first
> character at equal size. Subhead in Source Sans 3 18px color #6B7280
> max-width 680px. Primary CTA: #FFD21E yellow fill, dark text, 36px
> height 6px radius. Secondary CTA: white fill 1px border.

**Build me a model card grid like Hugging Face's**
> 3-column grid at 1280px, 1-col at 640px, 16px gap. Each card: white
> fill, 8px radius, 1px #E5E7EB border, 16px padding. Top row: optional
> emoji + model name in IBM Plex Mono 14px 500 color #1F2937 + small
> author slug in mono 12px color #6B7280. Middle: task tag chips
> (pastel pink / blue / green fills at 20% opacity, dark text, 22px
> height). Bottom row: download count in Plex Mono 12px + "↓ 2.1k" +
> heart count "♡ 340" in mono 12px color #6B7280.

**Build me a trending Spaces row like Hugging Face's**
> Horizontal-scroll row, 16px gap between cards, scroll snap. Each
> Space card: 280px wide, 160px tall, 8px radius, 1px border, emoji
> thumbnail area (40% height, #F8F9FB fill) + title in Source Sans 3
> 15px 600 + author line in mono 12px. Activity indicator bottom-right:
> "🌍 Running" in 12px with green dot.
