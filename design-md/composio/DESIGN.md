# Composio — DESIGN.md

**URL:** https://composio.dev
**Category:** AI & ML Platforms
**Tagline:** Your agent decides what to do
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Dark agent-ops with holographic violet. Composio positions itself as the
tool-layer beneath every AI agent framework (LangChain, CrewAI, AutoGen),
and the site reflects that: a deep near-black canvas, a signature violet-
to-pink gradient used on primary CTAs and diagram edges, and a recurring
motif of ASCII art callouts ("CLAUDE CODE", "COMPOSIO SDK") rendered in
monospace as section headers. Feature cards visualize agent workflows
with a "Plan → Execute → Warnings" diagram flow. The voice is technical-
agentic ("200 OK · page created"), and the illustration language leans
into holographic layered gradients rather than skeuomorphic UI.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #08080C      | Deep near-black canvas                  |
| --surface-secondary   | #0F0F15      | Secondary dark sections                 |
| --surface-elevated    | #17171F      | Cards, panels                           |
| --surface-light       | #FFFFFF      | Docs / pricing light mode               |
| --text-primary        | #F5F5F7      | Body text on dark                       |
| --text-secondary      | #8A8A92      | Supporting copy                         |
| --accent-primary      | #8B5CF6      | Signature violet                        |
| --accent-pink         | #EC4899      | Gradient co-star                        |
| --accent-gradient-a   | #8B5CF6      | Gradient stop A (violet)                |
| --accent-gradient-b   | #EC4899      | Gradient stop B (pink)                  |
| --accent-success      | #10B981      | Success state green (200 OK)            |
| --border-subtle       | #23232C      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Inter Display or Satoshi — self-host
- Body: Inter — next/font/google
- Mono: JetBrains Mono or Geist Mono — heavy use for ASCII, Python SDK samples

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking  |
| ----- | ------------- | ------- | ----------- | ------ | --------- |
| H1    | Inter Display | 56–88px | 1.05        | 600    | -0.03em   |
| H2    | Inter Display | 36–48px | 1.1         | 600    | -0.025em  |
| H3    | Inter Display | 20–24px | 1.3         | 600    | -0.015em  |
| Body  | Inter         | 15–17px | 1.55        | 400    | -0.01em   |
| Mono  | JetBrains Mono| 13–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 44px height, 8px radius, 12/20px padding, Inter 600, violet-to-pink gradient fill (`linear-gradient(135deg, #8B5CF6, #EC4899)`), white text, uppercase tracked 0.04em "GET STARTED".
- **Secondary button**: Same dimensions, transparent fill, 1px #23232C border, white text uppercase. Hover: border turns violet at 50%.
- **Card**: #17171F fill, 10px radius, 1px #23232C border, zero shadow, 24–32px padding. Hover: border becomes violet (#8B5CF6) at 40% opacity + subtle glow.
- **ASCII callout**: Full-width block, transparent fill, JetBrains Mono 12–16px color #F5F5F7, centered, bordered by angle brackets `[ CLAUDE CODE ]` or `<COMPOSIO SDK/>`. Used as eyebrow section labels.
- **Workflow diagram node**: 120px rounded pill (24px radius), violet gradient fill at 15% opacity, 1px gradient border. Connected by 2px gradient lines with arrowheads.
- **Navigation**: 56px height, sticky, transparent backdrop blur. Gradient "GET STARTED" pill CTA right, uppercase nav items Inter 500 13px tracked 0.05em.

## 5. Layout Principles
- Grid: 1200px max container, 12 columns, 24px gutter.
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: technical-airy. Hero breathes; feature sections show diagrams densely.
- Section rhythm: hero with agent prompt → 3-col "smart tools" grid → workflow diagram (Plan / Execute / Warnings) → integration logo wall → code SDK preview → CTA band.

## 6. Depth & Elevation
Violet-glow on dark:
- L0: page (#08080C)
- L1: card (#17171F + 1px #23232C border)
- L2: hovered — border violet at 40%, `0 0 32px rgba(139,92,246,0.12)` glow
- L3: modal `0 32px 64px rgba(0,0,0,0.7)` + scrim
Gradient glow replaces shadow; ASCII borders replace decoration.

## 7. Do's and Don'ts
**Do**
- Use the violet-to-pink gradient on one primary CTA per section.
- Render section labels as ASCII art callouts (`[ CONCEPT ]`, `<MODULE/>`).
- Show real Python SDK code with syntax highlighting.
- Include a workflow diagram with violet gradient edges between nodes.
- Use uppercase tracked Inter 500 for nav links and button text.

**Don't**
- Don't use blue accents — the gradient violet-to-pink is the identity.
- Don't lighten the canvas above #17171F — Composio lives deep-dark.
- Don't use playful illustrations; the visual language is technical-holographic.
- Don't substitute the gradient with solid violet on primary CTAs — the gradient is the signature.
- Don't use emojis in headlines; monospace ASCII is the vibe.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280px.
- Touch targets: 44px minimum.
- Mobile nav: Drawer overlay, #08080C fill, stacked Inter 500 16px uppercase links, gradient CTA pill at bottom.
- Content collapse: Workflow diagram rotates horizontal → vertical; 3-col feature grid → 1-col at 640px; ASCII callouts shrink from 16px → 12px mono.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Composio's**
> Background #08080C with a holographic backdrop — `radial-gradient(
> ellipse at 70% 30%, rgba(139,92,246,0.2) 0%, transparent 50%)`
> layered with `radial-gradient(ellipse at 30% 70%, rgba(236,72,
> 153,0.15) 0%, transparent 50%)`. H1 in Inter Display 80px weight
> 600 line-height 1.05 color #F5F5F7 tracking -0.03em "Your agent
> decides what to do". Eyebrow above H1: ASCII callout "[ COMPOSIO
> SDK ]" in JetBrains Mono 13px color #8A8A92. Subhead Inter 18px
> color #8A8A92 max-width 540px. Primary CTA gradient fill, white
> uppercase "GET STARTED". Secondary ghost "LEARN MORE".

**Build me an agent workflow diagram**
> Horizontal row of 3 nodes: "PLAN", "EXECUTE", "WARNINGS". Each
> node: 120px rounded pill (24px radius), violet gradient fill at
> 15% opacity, 1px violet (#8B5CF6) border, Inter Display 15px 600
> white uppercase label. Connected by 2px lines `linear-gradient(
> 90deg, #8B5CF6, #EC4899)` with 8x8px triangle arrowheads pointing
> right. 48px gap between nodes.

**Build me a Composio ASCII section divider**
> Full-width block, transparent fill, 64px vertical padding, centered.
> JetBrains Mono 16px color #F5F5F7 with the text wrapped in angle
> brackets "<INTEGRATIONS/>". Below: H2 Inter Display 44px 600 color
> #F5F5F7 tracking -0.025em "Connect to 200+ tools". Body Inter 16px
> color #8A8A92 max-width 540px.
