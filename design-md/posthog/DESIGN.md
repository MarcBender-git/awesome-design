# PostHog — DESIGN.md

**URL:** https://posthog.com
**Category:** SaaS & Productivity
**Tagline:** How developers build successful products
**Last extracted:** 2026-04-24

## 1. Visual Theme & Atmosphere
The anti-corporate product-analytics site. PostHog's marketing is a
deliberately unpolished, personality-forward riot — cream canvas, hedgehog
mascots, handwritten annotations, warm yellow and coral accents, serif
headings that feel like a zine more than a SaaS. The mood is "open-source
devtools with a sense of humor." Playful but premium. Every page has
the visual texture of a risograph print: slight grain, layered colors,
mascots poking out from behind elements. Rare example of B2B with
actual voice.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #EEEFE9      | Cream canvas (signature)                |
| --surface-secondary   | #FFFFFF      | Card / white sections                   |
| --surface-dark        | #1D1F27      | Dark sections, code blocks              |
| --surface-accent-warm | #F9BD2B      | Signature warm yellow                   |
| --surface-accent-coral| #F54E00      | Coral / hot orange accent               |
| --text-primary        | #1D1F27      | Body text                               |
| --text-secondary      | #696E7C      | Supporting copy                         |
| --text-on-dark        | #FFFFFF      | Body on dark                            |
| --accent-primary      | #F54E00      | CTAs, links                             |
| --accent-blue         | #1D4AFF      | Secondary "PostHog blue"                |
| --accent-teal         | #29DBBB      | Success / "new" highlights              |
| --border-subtle       | #D0D1C9      | Dividers on cream                       |

## 3. Typography Rules
**Font families**
- Display / Headings: Matter SQ (custom geometric sans with a serif-like Q) — self-host
- Body: Matter — self-host (or Inter as substitute)
- Mono: JetBrains Mono — for code

**Hierarchy**
| Level | Font         | Size    | Line-height | Weight | Tracking  |
| ----- | ------------ | ------- | ----------- | ------ | --------- |
| H1    | Matter SQ    | 56–96px | 1.02        | 700    | -0.02em   |
| H2    | Matter SQ    | 32–48px | 1.1         | 700    | -0.015em  |
| H3    | Matter SQ    | 20–26px | 1.25        | 600    | -0.01em   |
| Body  | Matter       | 16–18px | 1.6         | 400    | normal    |
| Mono  | JetBrains M. | 13–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 44px height, 6px radius, 0/20px padding, Matter 600 15px, `#1D1F27` fill, white text. Signature detail: 3px offset drop-shadow (`3px 3px 0 #F54E00`) — the "sticker" effect.
- **Secondary button**: Same dimensions, white fill, 2px `#1D1F27` border, dark text, with the same 3px coral drop-shadow.
- **Product card**: White fill, 8px radius, 2px `#1D1F27` border (yes, heavy black border — brand move), `4px 4px 0 #1D1F27` sticker shadow.
- **Hedgehog mascot**: Illustrated cartoon hedgehog in various poses, tucked behind/beside cards at ~200–400px. Never grayscale.
- **Code block**: `#1D1F27` fill, 6px radius, Matter-body label row on top (`"docker-compose.yml"`), JetBrains Mono 13px content, handwritten-style yellow highlighter marker on hot lines.
- **Navigation**: 68px height, cream fill `#EEEFE9`, non-sticky (scrolls away). Matter 600 15px nav items with dropdown chevrons, right-side "Get started" button with the 3px shadow.

## 5. Layout Principles
- Grid: 1280px max container, 12 columns, 24px gutter.
- Spacing scale: 8px base (8, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: busy but organized — sections are dense with content, but each element has clear visual weight via the heavy borders.
- Section rhythm: hero with mascot + massive serif headline → product pillar cards with sticker-shadow → "how it works" flowchart → pricing (open-source hat-tip) → community/Slack CTA → massive footer with navigation sitemap and more mascots.

## 6. Depth & Elevation
"Sticker shadow" style — hard offset shadows, no soft Gaussian blur:
- L0: page (`#EEEFE9` cream)
- L1: card (white + 2px black border)
- L2: sticker-shadow (`4px 4px 0 #1D1F27` or `3px 3px 0 #F54E00`)
- L3: modal — slight soft shadow `0 24px 48px rgba(29,31,39,0.2)` (rare)
PostHog avoids soft shadows — everything uses the hard offset "sticker" language.

## 7. Do's and Don'ts
**Do**
- Use the cream canvas `#EEEFE9` — white feels wrong for PostHog.
- Apply 2px hard black borders + hard offset shadows (`3px 3px 0 #F54E00`) — it's the brand.
- Include a hedgehog mascot illustration somewhere on every major section.
- Use the warm yellow `#F9BD2B` for highlighter marks on copy.
- Write copy with actual voice — swear words, jokes, PG humor. It's the brand.

**Don't**
- Don't use soft shadows — they feel off-brand.
- Don't use sans-serif for headings; Matter SQ's geometric-with-quirks serif feel is distinctive.
- Don't overuse any one accent color — the palette works because yellow/coral/blue/teal rotate.
- Don't make CTAs subtle — PostHog wants you to click.
- Don't sanitize the voice; generic B2B copy betrays the brand.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280px.
- Touch targets: 44px minimum.
- Mobile nav: sheet from right, `#EEEFE9` fill, stacked Matter 600 18px links, coral CTA pill at bottom with sticker shadow intact.
- Content collapse: mascots shrink and reposition rather than hide; sticker shadows shrink to 2px on mobile; 3-col product grids stack to 1; code blocks scroll horizontally.

## 9. Agent Prompt Guide

**Build me a hero that looks like PostHog's**
> Background `#EEEFE9` cream. Container max-width 1280px centered,
> 96px top padding. H1 Matter SQ 88px weight 700 line-height 1.02
> color `#1D1F27` tracking -0.02em "How developers build successful
> products". Subhead Matter 19px color `#696E7C` max-width 520px.
> Primary CTA `#1D1F27` fill white text 44px 6px radius with
> `3px 3px 0 #F54E00` shadow "Get started - free". Secondary: white
> fill 2px dark border "Talk to a human" with same coral shadow.
> Right side: hedgehog mascot illustration peeking from behind a
> tilted product-analytics screenshot card.

**Build me a PostHog sticker-shadow product card**
> White fill, 8px radius, 2px `#1D1F27` border, `4px 4px 0 #1D1F27`
> hard offset shadow. 32px padding. Top: a small yellow `#F9BD2B`
> label tag rotated -4deg. H3 Matter SQ 24px weight 700 dark. Body
> Matter 16px `#696E7C`. Bottom: "Learn more →" link in coral
> `#F54E00` Matter 600. Hover: card lifts 2px, shadow offset grows
> to 6px.

**Build me a "highlighter marker" copy treatment**
> Any body paragraph where you want to emphasize words: wrap the
> word in a `<mark>` styled `background: linear-gradient(120deg,
> transparent 0%, #F9BD2B 10%, #F9BD2B 90%, transparent 100%);
> padding: 0 2px; -webkit-box-decoration-break: clone;` — it
> looks like an actual highlighter stroke, not a highlight fill.
