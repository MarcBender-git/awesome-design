# Warp — DESIGN.md

**URL:** https://warp.dev
**Category:** Developer Tools
**Tagline:** The agentic development environment, built for coding with multiple AI agents.
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Pink-gradient terminal. Warp reinvents the terminal as a consumer product,
and the site performs the same trick on dev-tool marketing: a deep near-
black canvas with warm pink → magenta → orange gradients animating behind
the hero, and a signature hot-pink (#FD4482, inferred) used on CTAs and
prompt glyphs. The terminal is rendered as the hero object itself — a
stylized window chrome with inline AI chat bubbles floating above command
outputs. The mood is "terminal, but if Apple shipped it." Voice is
confident-technical ("Your terminal, reimagined").

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #0B0D14      | Deep warm-black canvas                  |
| --surface-secondary   | #12141C      | Secondary dark sections                 |
| --surface-elevated    | #1A1C26      | Cards, panels                           |
| --surface-terminal    | #0F1117      | Terminal window chrome                  |
| --text-primary        | #F8F8F8      | Body text on dark                       |
| --text-secondary      | #A0A4B0      | Supporting copy                         |
| --accent-primary      | #FD4482      | Signature Warp hot-pink (inferred)      |
| --accent-gradient-a   | #FD4482      | Gradient stop A (pink)                  |
| --accent-gradient-b   | #FF6B3D      | Gradient stop B (orange)                |
| --accent-gradient-c   | #9B45FF      | Gradient stop C (magenta)               |
| --border-subtle       | #242734      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Inter Display or Söhne — self-host
- Body: Inter — next/font/google
- Mono: Hack or JetBrains Mono — for terminal output (Warp ships Hack as a default)

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking  |
| ----- | ------------- | ------- | ----------- | ------ | --------- |
| H1    | Inter Display | 64–96px | 1.05        | 600    | -0.03em   |
| H2    | Inter Display | 36–48px | 1.1         | 600    | -0.02em   |
| H3    | Inter Display | 20–24px | 1.3         | 600    | -0.015em  |
| Body  | Inter         | 16–18px | 1.55        | 400    | -0.01em   |
| Mono  | Hack          | 13–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 44px height, 10px radius, 12/22px padding, Inter 500, pink-to-magenta gradient fill (`linear-gradient(135deg, #FD4482, #9B45FF)`), white text. Hover brightens gradient 10%.
- **Secondary button**: Same dimensions, transparent fill, 1px rgba(255,255,255,0.12) border, white text.
- **Card**: #1A1C26 fill, 12px radius, 1px #242734 border, `0 4px 24px rgba(0,0,0,0.4)` shadow, 24–32px padding.
- **Terminal window (hero)**: #0F1117 fill, 12px radius, 1px #242734 border, top bar with three traffic-light dots, Hack 13px output lines. Gradient pink glow `rgba(253,68,130,0.2)` 80px-blur beneath the window.
- **AI chat bubble (floats over terminal)**: 16px radius, backdrop-filter blur(32px), rgba(255,255,255,0.05) fill, 1px rgba(253,68,130,0.2) border-tinted, Inter 14px white text.
- **Navigation**: 56px height, sticky, transparent backdrop blur. Slim links, gradient "Download" pill CTA right-aligned.

## 5. Layout Principles
- Grid: 1200px max container, 12 columns, 24px gutter.
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: cinematic-dense. Hero is airy and centered on the terminal chrome; feature bands tighten with screen recordings.
- Section rhythm: gradient-glow hero with terminal → feature band (Agent / Blocks / Workflows) → customer quotes → install command → CTA.

## 6. Depth & Elevation
Gradient glow + glass:
- L0: page (#0B0D14)
- L1: card (#1A1C26 + 1px #242734 border + soft shadow)
- L2: hero terminal — `0 40px 120px rgba(253,68,130,0.18)` gradient glow
- L3: modal `0 32px 64px rgba(0,0,0,0.7)` + 20px blurred scrim
Glow replaces shadow as the primary depth cue — the warm pink halo is the brand.

## 7. Do's and Don'ts
**Do**
- Use the pink-to-magenta gradient on primary CTAs — one CTA, maximum impact.
- Render the terminal as the hero object with traffic-light chrome and real output.
- Include a pink glow (rgba(253,68,130,0.18) at 80px blur) beneath the terminal.
- Use Hack or a similar programmer-friendly mono for all terminal output.
- Float AI chat bubbles over terminal output to sell the "agentic" positioning.

**Don't**
- Don't use cyan or green accents — those belong to iTerm2 and classic terminals.
- Don't use pure black (#000) — Warp's canvas is warm (#0B0D14).
- Don't render terminal output on a light background — it's terminal on dark, always.
- Don't over-animate the gradient — slow 12s ease-in-out cycles maximum.
- Don't substitute Geist Mono — Hack is what ships with Warp.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280px.
- Touch targets: 44px minimum.
- Mobile nav: Drawer from right, #0B0D14 fill, stacked Inter 500 16px links, gradient CTA pill at bottom.
- Content collapse: Terminal hero shrinks proportionally; AI chat bubbles stack vertically below terminal instead of floating.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Warp's**
> Background #0B0D14. Centered 100vh layout. Backdrop: animated
> gradient mesh cycling pink (#FD4482) → magenta (#9B45FF) → orange
> (#FF6B3D), 12s ease-in-out infinite, opacity 0.18 behind content.
> H1 in Inter Display 84px weight 600 line-height 1.05 color #F8F8F8
> tracking -0.03em "Your terminal, reimagined". Subhead Inter 18px
> color #A0A4B0 max-width 520px. Primary CTA: gradient fill
> `linear-gradient(135deg, #FD4482, #9B45FF)`, white text, 44px
> height, 10px radius "Download for Mac". Below: a terminal window
> — #0F1117 fill, 12px radius, traffic lights top-left, Hack 13px
> command output. Pink glow beneath: `0 40px 120px rgba(253,68,
> 130,0.18)`.

**Build me an AI chat bubble over a terminal**
> Absolutely positioned floating bubble, 16px radius, backdrop-
> filter blur(32px), rgba(255,255,255,0.05) fill, 1px rgba(253,68,
> 130,0.25) border. Inter 14px white text inside, 12/16px padding.
> Small "AI" pill top-left — 16px height, 4/6px padding, gradient
> pink-magenta fill. Chat text sample: "Fix the failing test and
> commit with conventional message." 4px tail pointing down-right
> into the terminal.

**Build me a Warp-style install command**
> Inline card, 8px radius, #0F1117 fill, 1px #242734 border, 12/16px
> padding. Hack 14px text "$ curl https://app.warp.dev/download | sh"
> in color #F8F8F8. Ghost copy button right-aligned, 24px icon in
> #A0A4B0, hover fills to rgba(253,68,130,0.2).
