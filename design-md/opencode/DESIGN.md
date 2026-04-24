# OpenCode — DESIGN.md

**URL:** https://opencode.ai
**Category:** Developer Tools
**Tagline:** The open source AI coding agent
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Brutalist-minimal developer tool. OpenCode's site reads like `curl https://...`
put through a typesetter — stark grayscale canvas, uppercase mono headlines,
and a single install command as the hero conversion. The feeling is
"technical dignity": this is a tool for engineers, priced at free, presented
without apology. The palette refuses to choose a brand color; the whole site
lives between charcoal and linen.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #F1ECEC      | Warm off-white page background          |
| --surface-secondary   | #FFFFFF      | Cards, panels                           |
| --surface-terminal    | #211E1E      | Terminal / dark code block              |
| --text-primary        | #211E1E      | Body text                               |
| --text-secondary      | #656363      | Supporting copy                         |
| --text-muted          | #B7B1B1      | Captions, metadata                      |
| --text-terminal       | #F1ECEC      | Text on terminal surface                |
| --accent-primary      | #211E1E      | CTA — no color, just dark-on-light      |
| --border-subtle       | #CFCECD      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: JetBrains Mono or IBM Plex Mono — uppercase for impact
- Body: Inter or system sans — next/font/google
- Mono (code): Same as display (mono everywhere)

**Hierarchy**
| Level | Font           | Size    | Line-height | Weight | Tracking  |
| ----- | -------------- | ------- | ----------- | ------ | --------- |
| H1    | JetBrains Mono | 56–72px | 1.1         | 700    | -0.02em   |
| H2    | JetBrains Mono | 32–40px | 1.15        | 700    | normal    |
| H3    | JetBrains Mono | 18–22px | 1.3         | 600    | 0.02em    |
| Body  | Inter          | 16–18px | 1.55        | 400    | normal    |
| Small | JetBrains Mono | 12–13px | 1.5         | 500    | 0.04em    |

## 4. Component Stylings
- **Primary button**: 44px height, 4px radius (sharp), 12/20px padding, JetBrains Mono 600 14px uppercase, charcoal (#211E1E) fill, linen text. Hover brightens to #3A3636.
- **Secondary button**: Link-style only — JetBrains Mono with underline, no chrome.
- **Card**: White fill, 1px #CFCECD border, 6px radius, zero shadow, 24px padding.
- **Install block**: Full-width dark block (#211E1E), 6px radius, JetBrains Mono 14px, #F1ECEC text with a copy icon top-right. A leading `$ ` prompt in muted gray.
- **Navigation**: 56px height, #F1ECEC background, sticky, 1px #CFCECD bottom border on scroll. All-mono nav links.
- **Logo**: Stacked-block glyph in #211E1E / #656363, vaguely suggesting source code layers.

## 5. Layout Principles
- Grid: 1200px max container, 12 columns, 24px gutter.
- Spacing scale: 8px base (8, 16, 24, 32, 48, 64, 96).
- Whitespace philosophy: airy-utilitarian. The install command sits in negative space; sections don't fight for attention.
- Section rhythm: mono hero → install block → feature grid (3 cols) → provider logos → footer. Pages feel like README files with better kerning.

## 6. Depth & Elevation
Flat, border-first:
- L0: page (#F1ECEC)
- L1: card with 1px #CFCECD border, zero shadow
- L2: terminal — surface color is the elevation
- L3: popover / modal only, `0 8px 24px rgba(33,30,30,0.12)`
The type does the visual lifting; shadows are rare.

## 7. Do's and Don'ts
**Do**
- Use JetBrains Mono (or IBM Plex Mono) for all headlines.
- Lead with the install command in a dark terminal block.
- Keep buttons sharp (4px radius) and uppercase.
- Use warm off-white (#F1ECEC) instead of pure white — it softens the mono.
- Pair mono display with sans body; don't go full mono.

**Don't**
- Don't introduce color accents; grayscale is the identity.
- Don't use Geist or Inter for headlines — mono is the voice.
- Don't pill-shape buttons.
- Don't add testimonials, logo carousels, or polished marketing patterns.
- Don't lowercase the primary CTA — uppercase or sentence case.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280px.
- Touch targets: 44px minimum.
- Mobile nav: Inline hamburger → dropdown list, not a full drawer.
- Content collapse: Feature grid stacks 3 → 1 at 768px; install block stays full-width and horizontally scrolls if needed.

## 9. Agent Prompt Guide

**Build me a hero section that looks like OpenCode's**
> Background #F1ECEC. Centered container max-width 1200px, 96px top
> padding. H1 in JetBrains Mono 64px weight 700 color #211E1E,
> uppercase or sentence-case, max 7 words. Subhead in Inter 18px color
> #656363 max-width 600px. Below both: an install block — #211E1E fill,
> 6px radius, 20px padding, JetBrains Mono 14px #F1ECEC text showing
> `curl -fsSL https://opencode.ai/install | bash` with copy icon top-right.
> Two buttons below the install block: primary charcoal pill-less button
> "Download now", secondary link "Read docs →".

**Build me a feature grid like OpenCode's**
> 3-column grid on desktop, 1-col at 640px, 32px gap. Each card: white
> fill, 1px #CFCECD border, 6px radius, 24px padding. Card header in
> JetBrains Mono 16px 700 uppercase color #211E1E. Body in Inter 15px
> color #656363. No hover effect — static is intentional.

**Build me a provider-logo row like OpenCode's**
> Row of provider logos (Claude, GPT, Gemini, etc.) at 32px height, in
> grayscale (#656363 tone), 64px horizontal gap, centered in 1000px
> container. Label above in JetBrains Mono 12px uppercase tracked
> 0.08em color #B7B1B1: "Connect any model".
