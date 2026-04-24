# v0 — DESIGN.md

**URL:** https://v0.app
**Category:** AI & ML Platforms
**Tagline:** What do you want to create?
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Vercel's AI fork. v0 inherits Vercel's pure black-and-white design DNA but
recenters the site around a single conversational UI element: a massive
chat input that reads "What do you want to create?" The mood is "type a
sentence, ship an app" — quiet, confident, agentic. Below the hero, a
template gallery of community-built apps provides social proof; each
template displays view counts and fork counts in the minimal Vercel-
adjacent style. The site deliberately de-emphasizes marketing chrome — no
hero illustrations, no gradient pyrotechnics, just the prompt and the
gallery.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FAFAFA      | Off-white page background (day)         |
| --surface-dark        | #0A0A0A      | Dark mode background                    |
| --surface-secondary   | #FFFFFF      | Card surface (day)                      |
| --surface-elevated    | #111111      | Card surface (dark)                     |
| --text-primary        | #000000      | Body text (day)                         |
| --text-secondary      | #707070      | Supporting copy                         |
| --text-on-dark        | #FAFAFA      | Text on dark                            |
| --accent-primary      | #000000      | Primary accent (black — agentic voice)  |
| --accent-tint         | #F5F5F5      | Pill / chip background                  |
| --border-subtle       | #EAEAEA      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Geist Sans — self-host (Vercel family)
- Body: Geist Sans
- Mono: Geist Mono — for generated code previews and metadata

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking  |
| ----- | ------------- | ------- | ----------- | ------ | --------- |
| H1    | Geist Sans    | 48–72px | 1.05        | 500    | -0.035em  |
| H2    | Geist Sans    | 28–36px | 1.15        | 500    | -0.025em  |
| H3    | Geist Sans    | 18–22px | 1.3         | 500    | -0.015em  |
| Body  | Geist Sans    | 15–17px | 1.55        | 400    | -0.01em   |
| Mono  | Geist Mono    | 13–14px | 1.5         | 400    | normal    |

## 4. Component Stylings
- **Primary button**: 40px height, 8px radius, 0/16px padding, Geist Sans 500, black (#000) fill, white text. Hover inverts.
- **Secondary button**: Same dimensions, white fill, 1px #EAEAEA border.
- **Chat input (hero)**: Massive — 120px height, 16px radius, white fill, 1px #EAEAEA border, 24px internal padding. Placeholder Geist Sans 22px color #707070 "What do you want to create?". Right edge: 40px black circle with white ↵ glyph.
- **Template card**: White fill, 12px radius, 1px #EAEAEA border, zero padding on thumbnail (aspect 16:10). Below: 16px padding, Geist Sans 14px 500 title, 13px author row with 20px avatar, inline Geist Mono 12px metadata "1.2k views · 48 forks".
- **Tag chip**: 24px height, 10px padding, 12px radius, #F5F5F5 fill, Geist Sans 12px 500 color #000.
- **Navigation**: 56px height, sticky, transparent backdrop blur. Minimal links: Templates, Resources, Enterprise, Pricing. "Sign in" + "Sign up" CTA right.

## 5. Layout Principles
- Grid: 1200px max container, 12 columns, 24px gutter.
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96).
- Whitespace philosophy: hero-dominant. The chat input occupies 30–40% of viewport; below is a tight gallery grid.
- Section rhythm: massive chat-input hero → example prompt pill row → 3-col template gallery → "Explore" link → CTA footer. Deliberately short — v0 wants you to start typing within seconds.

## 6. Depth & Elevation
Minimal, Vercel-adjacent:
- L0: page (#FAFAFA)
- L1: card (1px #EAEAEA border)
- L2: chat input — `0 4px 16px rgba(0,0,0,0.04)` subtle lift
- L3: modal `0 24px 48px rgba(0,0,0,0.16)` + scrim
Shadows are almost absent; the chat-input hero is the exception — it gets a subtle lift to signal primary interaction.

## 7. Do's and Don'ts
**Do**
- Make the chat input the hero — bigger than any logo, bigger than any headline.
- Use Geist Sans and Geist Mono — inherit Vercel's type system.
- Include example prompts as clickable pills below the chat input.
- Feature a community template gallery with view and fork counts.
- Keep the page short — v0 users should type within 3 seconds of arrival.

**Don't**
- Don't add marketing decoration in the hero — no illustrations, no feature bullets.
- Don't crowd the chat input with suggestions above it; suggestions sit below.
- Don't use colored gradients — v0 is quiet black-and-white.
- Don't substitute Inter for Geist — the Vercel type system is part of the brand.
- Don't use a dark canvas by default; v0 is light-first (dark mode opt-in).

## 8. Responsive Behavior
- Breakpoints: 640, 960, 1200px.
- Touch targets: 40px minimum.
- Mobile nav: Drawer overlay, stacked Geist Sans 16px links, black pill CTA at bottom.
- Content collapse: Chat input scales from 120px → 80px height at mobile; template gallery 3-col → 1-col at 640px; example prompts become a horizontal scroll row.

## 9. Agent Prompt Guide

**Build me a hero section that looks like v0's**
> Background #FAFAFA. Centered layout, max-width 960px, 128px top
> padding. H1 in Geist Sans 56px weight 500 line-height 1.05 color
> #000 tracking -0.035em "What do you want to create?" (small,
> subordinate to the input). Below: a massive chat input — 120px
> height, 16px radius, white fill, 1px #EAEAEA border, `0 4px 16px
> rgba(0,0,0,0.04)` shadow, 24px padding. Placeholder Geist Sans
> 22px color #707070 "Describe the app you want to build...". Right
> edge: 40px black circle with white ↵ glyph. Below the input: a
> row of 4–5 example prompt pills (24px tall, 12px radius, #F5F5F5
> fill, Geist Sans 13px 500).

**Build me a template gallery card like v0's**
> 3-column grid at 1200px, 20px gap. Each card: white fill, 12px
> radius, 1px #EAEAEA border. Thumbnail (aspect 16:10) fills top
> half. Below: 16px padding. Title Geist Sans 14px 500 color #000.
> Author row: 20px avatar circle + name in #707070 Geist Sans 13px.
> Bottom row in Geist Mono 12px color #707070: "1.2k views · 48
> forks". Hover: border deepens to #999, subtle lift.

**Build me a v0 example-prompt row**
> Horizontal scroll row below a chat input, 8px gap. Each pill: 24px
> height, 12px padding, 12px radius, #F5F5F5 fill, Geist Sans 13px
> 500 color #000, hover fill darkens to #EAEAEA. Sample contents:
> "A landing page for a fitness app", "A SaaS pricing table", "A
> Kanban board", "A blog with dark mode". Scrollbar hidden.
