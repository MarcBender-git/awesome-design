# Ollama — DESIGN.md

**URL:** https://ollama.com
**Category:** Developer Tools
**Tagline:** Get up and running with large language models, locally
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
The homepage of a tool, not a product. Ollama's site looks like a man page
turned into a landing page: a big headline, a single copy-paste install
command in a dark terminal block, and the llama mascot smirking nearby.
Near-total absence of marketing furniture — no testimonials, no feature
grids, no gradient heroes. The aesthetic says "this software is good enough
that we don't have to decorate it." Confident, dry, CLI-native.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FFFFFF      | Page background                         |
| --surface-secondary   | #F7F7F7      | Secondary light sections                |
| --surface-terminal    | #1A1A1A      | Terminal / code block background        |
| --text-primary        | #111111      | Body text                               |
| --text-secondary      | #555555      | Supporting copy                         |
| --text-terminal       | #F5F5F5      | Text on terminal surface                |
| --accent-primary      | #111111      | CTA — black-on-white, no color accent   |
| --accent-syntax       | #7CDAC5      | Terminal prompt cyan (inferred)         |
| --border-subtle       | #E5E5E5      | Dividers, form borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: System UI stack — `-apple-system, BlinkMacSystemFont, "Segoe UI"` (yes, really; Ollama uses defaults)
- Body: Same as display
- Mono: SF Mono / Menlo / Monaco / Consolas — code blocks and install commands

**Hierarchy**
| Level | Font    | Size    | Line-height | Weight | Tracking |
| ----- | ------- | ------- | ----------- | ------ | -------- |
| H1    | System  | 48–64px | 1.1         | 700    | -0.02em  |
| H2    | System  | 32–40px | 1.2         | 600    | -0.01em  |
| H3    | System  | 20–24px | 1.3         | 600    | normal   |
| Body  | System  | 16px    | 1.6         | 400    | normal   |
| Small | System  | 13px    | 1.5         | 400    | normal   |

## 4. Component Stylings
- **Primary button**: 40px height, 6px radius, 10/20px padding, system sans 500, black (#111111) fill white text. Hover brightens slightly (#2A2A2A). The entire site has maybe two primary buttons — "Download" and "GitHub".
- **Secondary button**: Link-style only — underlined text, no chrome.
- **Card**: White background, 1px #E5E5E5 border, 6px radius, zero shadow, 20px padding. Used sparsely — for model cards only.
- **Install command block**: Dark (#1A1A1A) fill, 8px radius, SF Mono 14px, #F5F5F5 text with a cyan prompt ($) and copy-to-clipboard button top-right.
- **Model card**: White, 6px radius, 1px #E5E5E5 border, model name in mono, download count + tags in small text.
- **Navigation**: 56px height, white with 1px #E5E5E5 bottom border, links in system 500 14px.

## 5. Layout Principles
- Grid: 1100px max container (narrow by design), single column dominant.
- Spacing scale: 8px base (8, 16, 24, 32, 48, 64, 96).
- Whitespace philosophy: calm, utilitarian. Content is narrow and center-aligned; the page scrolls short.
- Section rhythm: headline + install command → platform download row → model catalog list → nothing else. The whole homepage is ~4 sections.

## 6. Depth & Elevation
Zero shadows. Entirely border-first:
- L0: page (#FFFFFF)
- L1: card with 1px #E5E5E5 border, nothing else
- L2: terminal block — different surface color (#1A1A1A) IS the elevation
- L3: rare — popover gets `0 2px 8px rgba(0,0,0,0.08)`
The terminal's dark surface is doing all the visual work.

## 7. Do's and Don'ts
**Do**
- Keep the homepage short. Four sections max.
- Feature a copy-paste install command as the primary conversion event.
- Use system fonts — custom fonts would betray the dev-tool spirit.
- Let the mono font and dark terminal block do the visual work.
- Show the mascot (llama) once, in the corner, not as a hero element.

**Don't**
- Don't add testimonials, logo strips, or "trusted by" sections.
- Don't use color accents — black-on-white with one dark terminal is enough.
- Don't pill-shape the buttons; 6px radius only.
- Don't add gradient heroes or marketing polish.
- Don't use hover animations on cards; static is the aesthetic.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1100px (narrow max).
- Touch targets: 40px (slightly tight but dev-audience appropriate).
- Mobile nav: Collapses to a hamburger → dropdown menu; no drawer.
- Content collapse: Install command block stays full-width, scrolls horizontally if the command overflows. Model list goes from 2-col to 1-col.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Ollama's**
> White background. Max-width 1100px centered container. H1 in system
> sans 56px weight 700 color #111111. One-line subhead in system 18px
> color #555555. Below: a dark terminal block — #1A1A1A fill, 8px radius,
> 24px padding, SF Mono 14px, containing `curl -fsSL https://ollama.com/
> install.sh | sh` with a copy icon top-right. Below the terminal: two
> download buttons (macOS, Windows, Linux) with platform logos, each
> 40px height 6px radius white fill with 1px #E5E5E5 border.

**Build me a model catalog row like Ollama's**
> Horizontal list of cards, 1-col mobile / 2-col desktop, 16px gap. Each
> card: white fill, 1px #E5E5E5 border, 6px radius, 20px padding. Card
> contents: model name in SF Mono 16px weight 500 (top), one-line
> description in system 14px color #555555 (middle), download count and
> tag chips in 12px mono color #555555 (bottom).

**Build me an install-command block like Ollama's**
> Dark block (#1A1A1A), 8px radius, 24px padding, full container width.
> Inside: SF Mono 14px. Prompt character `$ ` in cyan (#7CDAC5), command
> text in white. Floating copy icon button top-right (24px square, white
> at 60% opacity, 100% on hover).
