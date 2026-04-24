# VoltAgent — DESIGN.md

**URL:** https://voltagent.dev
**Category:** Developer Tools
**Tagline:** The end-to-end AI Agent Engineering Platform
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Electric-dark, framework-native developer tool. VoltAgent leans hard into
the "voltage" namesake — dot-grid dark backgrounds, teal/cyan electric
accents, and agent-workflow diagrams rendered as interactive node graphs
right in the hero. The mood is Vercel-for-agents: sharp, technical,
observability-forward. Less marketing polish than AI-infra contemporaries,
more "this is how the system looks when you use it."

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #0A0A0A      | Near-black page background              |
| --surface-secondary   | #111111      | Secondary dark sections                 |
| --surface-elevated    | #1A1A1A      | Cards, panels                           |
| --text-primary        | #FAFAFA      | Body text on dark                       |
| --text-secondary      | #8B8B8B      | Supporting copy                         |
| --accent-primary      | #14B8A6      | Signature electric teal (inferred)      |
| --accent-secondary    | #2DD4BF      | Brighter teal for hover states          |
| --accent-warn         | #EAB308      | Star / star-badge yellow                |
| --border-subtle       | #262626      | Dividers, card borders                  |
| --border-accent       | #134E4A      | Teal-dimmed borders on active panels    |

## 3. Typography Rules
**Font families**
- Display / Headings: Geist Sans or Inter — next/font/google
- Body: Same as display
- Mono: Geist Mono or JetBrains Mono — for code and CLI

**Hierarchy**
| Level | Font        | Size    | Line-height | Weight | Tracking  |
| ----- | ----------- | ------- | ----------- | ------ | --------- |
| H1    | Geist Sans  | 56–72px | 1.1         | 700    | -0.02em   |
| H2    | Geist Sans  | 36–44px | 1.15        | 600    | -0.015em  |
| H3    | Geist Sans  | 20–24px | 1.3         | 600    | -0.01em   |
| Body  | Geist Sans  | 15–16px | 1.55        | 400    | normal    |
| Mono  | Geist Mono  | 13–14px | 1.6         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 40px height, 6px radius, 10/18px padding, Geist 500, teal (#14B8A6) fill, dark (#0A0A0A) text. Hover brightens to #2DD4BF with subtle glow `0 0 20px rgba(20,184,166,0.3)`.
- **Secondary button**: Same dimensions, transparent fill, 1px #262626 border, white text. Hover brightens border to #14B8A6.
- **Card**: #1A1A1A fill, 8px radius, 1px #262626 border, zero shadow, 24px padding. Hover brightens border to #14B8A6 and background to #1F1F1F.
- **Agent node (diagram)**: Rounded rectangle 120px wide, 8px radius, #111111 fill with 1px teal border, small icon + label inside. Connected by animated edges.
- **Install command**: `npm create voltagent-app@latest` in Geist Mono 14px, #111111 block, teal prompt character.
- **Navigation**: 60px height, sticky with backdrop blur, semi-transparent black. GitHub star count badge in yellow (#EAB308) pill.

## 5. Layout Principles
- Grid: 1280px max container, 12 columns, 24px gutter.
- Spacing scale: 4px base (4, 8, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: developer-dense. Diagrams and code pack tight; marketing copy stays concise.
- Section rhythm: dot-grid hero with node diagram → feature cards (3-col) → integration grid (6-col icons) → code sample → OSS CTA. Every section uses a different density pattern.
- **Background treatment**: faint dot pattern `radial-gradient(rgba(255,255,255,0.04) 1px, transparent 1px)` at 24px tile across all dark surfaces.

## 6. Depth & Elevation
Border + glow system:
- L0: page (#0A0A0A) with dot pattern overlay
- L1: card `#1A1A1A` fill with 1px #262626 border
- L2: active card — border lifts to teal (#14B8A6) with `0 0 24px rgba(20,184,166,0.15)` glow
- L3: modal `0 24px 64px rgba(0,0,0,0.6)` + dark scrim
Teal glow is the primary "active" signal; flat shadows are rare.

## 7. Do's and Don'ts
**Do**
- Use the dot-grid background across all dark surfaces — it's the visual signature.
- Show an agent workflow diagram in the hero (nodes + edges).
- Use teal (#14B8A6) for all active states — links, hovers, focus rings.
- Badge the GitHub star count prominently (yellow pill in nav).
- Include the `npm create` command in the hero — OSS-first positioning.

**Don't**
- Don't use colored gradients; teal + dot-pattern + charcoal is the system.
- Don't go light-mode; VoltAgent is dark-first by identity.
- Don't pill-shape primary buttons — rectangular with slight radius.
- Don't animate cards with scale/rotation — a subtle glow only.
- Don't mix teal with blue/purple accents; one accent color.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280px.
- Touch targets: 40px (dev audience).
- Mobile nav: Dropdown from top, #0A0A0A fill, stacked links with teal active indicator.
- Content collapse: Node diagrams become vertical stacks at 768px; integration grid 6-col → 3-col → 2-col.

## 9. Agent Prompt Guide

**Build me a hero section that looks like VoltAgent's**
> Background #0A0A0A with dot-grid overlay: `background-image:
> radial-gradient(rgba(255,255,255,0.04) 1px, transparent 1px);
> background-size: 24px 24px`. Container max-width 1280px. H1 in Geist
> 72px weight 700 line-height 1.1 color #FAFAFA tracking -0.02em.
> Subhead in Geist 18px color #8B8B8B max-width 560px. Primary CTA:
> teal (#14B8A6) fill, dark text, 40px height 6px radius, with hover
> glow. Secondary link: `npm create voltagent-app@latest` in Geist Mono
> 14px with a teal prompt character. Right side: an agent node-graph
> SVG (supervisor node connected by animated teal edges to 3 child
> agent nodes).

**Build me a feature card grid like VoltAgent's**
> 3-column grid, 24px gap, dot-grid background (same as hero). Each
> card: #1A1A1A fill, 8px radius, 1px #262626 border, 24px padding.
> Icon tile top-left (40px teal-tinted square). Card title Geist 20px
> 600 #FAFAFA. Body Geist 15px #8B8B8B. Hover: border becomes #14B8A6
> and subtle `0 0 24px rgba(20,184,166,0.12)` glow.

**Build me an integration logo grid like VoltAgent's**
> 6-column grid on desktop (3-col at 768px, 2-col at 480px). Each cell:
> 80px square, #111111 fill, 6px radius, 1px #262626 border, logo
> centered at 40% opacity in grayscale. Hover: brighten logo to 100%
> and border to teal. No labels.
