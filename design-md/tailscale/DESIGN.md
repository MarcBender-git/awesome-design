# Tailscale — DESIGN.md

**URL:** https://tailscale.com
**Category:** Infrastructure & Observability
**Tagline:** The best secure connectivity platform for the AI era
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Soft-lime zero-config. Tailscale's site is rare in the VPN/networking
category for being genuinely approachable — a white canvas paired with a
signature soft-lime (#A7FFBB, inferred) that feels more "sticky note" than
"enterprise firewall." The primary motif is mesh-network imagery: devices
(laptops, phones, infrastructure) connected by curved line diagrams
rendered in lime and dark gray. Product UI previews show the Tailscale
admin console in clean neutral tones. The mood is "networking that
doesn't require a handbook" — friendly-technical, confident without
intimidation. Voice: direct and generous ("Get started — it's free!").

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FFFFFF      | Page background                         |
| --surface-secondary   | #FAFAFA      | Secondary light sections                |
| --surface-tint        | #EAFFF0      | Soft-lime tinted feature bands          |
| --surface-dark        | #1D1E20      | Dark-mode / footer                      |
| --text-primary        | #1D1E20      | Body text                               |
| --text-secondary      | #5D6066      | Supporting copy                         |
| --text-on-dark        | #FAFAFA      | Text on dark                            |
| --accent-primary      | #A7FFBB      | Signature Tailscale soft-lime (inferred)|
| --accent-deep         | #6BE587      | Deeper lime for hover/contrast          |
| --accent-dark-green   | #1E5C33      | Dark green for text on lime             |
| --border-subtle       | #E5E5E7      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Inter or GT Walsheim — self-host
- Body: Inter — next/font/google
- Mono: JetBrains Mono — for CLI commands (`tailscale up`)

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking  |
| ----- | ------------- | ------- | ----------- | ------ | --------- |
| H1    | Inter         | 52–76px | 1.1         | 700    | -0.025em  |
| H2    | Inter         | 32–40px | 1.15        | 700    | -0.02em   |
| H3    | Inter         | 20–22px | 1.3         | 600    | -0.015em  |
| Body  | Inter         | 16–18px | 1.55        | 400    | normal    |
| Mono  | JetBrains Mono| 13–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 44px height, 8px radius, 12/22px padding, Inter 600, soft-lime (#A7FFBB) fill, dark-green (#1E5C33) text. Hover: fill deepens to #6BE587.
- **Secondary button**: Same dimensions, white fill, 1px #1D1E20 border, dark text.
- **Card**: White fill, 12px radius, 1px #E5E5E7 border, `0 1px 3px rgba(29,30,32,0.04)` subtle shadow, 24px padding.
- **Mesh-network diagram**: SVG showing 5–7 device icons (laptop 40px, phone 32px, server 48px, cloud 44px) connected by curved 1.5px lime (#A7FFBB) lines with subtle flow animation (dashes moving 10s linear infinite).
- **Device icon**: Rounded-square 48px card in white fill, 8px radius, 1px #E5E5E7 border, icon 24px centered dark gray, label Inter 11px below.
- **Testimonial card**: 40px avatar circle + handle + @twitter + quote. Clean layout in card style; no decorative chrome.
- **Navigation**: 64px height, sticky, white backdrop blur on scroll. Lime "Get started, it's free" pill CTA right-aligned.

## 5. Layout Principles
- Grid: 1240px max container, 12 columns, 24px gutter.
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96).
- Whitespace philosophy: generous-friendly. Sections breathe; hero is bright and uncluttered.
- Section rhythm: headline + mesh-diagram hero → use-case cards (Devs / IT / AI) → admin-console screenshot → testimonial carousel → customer logo wall → CTA band with lime.

## 6. Depth & Elevation
Soft-shadow with lime accent:
- L0: page (#FFFFFF)
- L1: card `0 1px 3px rgba(29,30,32,0.04)` + 1px border
- L2: hovered card `0 8px 24px rgba(29,30,32,0.08)` + border #CCC
- L3: modal `0 24px 48px rgba(29,30,32,0.16)` + scrim
Lime-tint bands (#EAFFF0) replace shadow for highlighted sections — a friendly visual hug.

## 7. Do's and Don'ts
**Do**
- Use the exact soft-lime (#A7FFBB) — not neon green, not sage.
- Feature a mesh-network diagram with animated flow lines (dashed, 10s loop).
- Pair lime CTAs with dark-green text (#1E5C33) for accessible contrast.
- Use lime-tinted bands (#EAFFF0) as section backgrounds for feature highlights.
- Keep the voice friendly-direct ("it's free!", "no config needed").

**Don't**
- Don't use neon-bright green; Tailscale's green is soft and approachable.
- Don't darken the canvas by default — lime on dark feels generic.
- Don't use firewall/fortress imagery; mesh-diagram is the visual language.
- Don't use enterprise-speak ("leverage", "empower"); direct is the voice.
- Don't skip the device icons in the network diagram — devices ARE the story.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1440px.
- Touch targets: 44px minimum.
- Mobile nav: Drawer from right, white fill, stacked Inter 600 16px links, lime CTA pill at bottom.
- Content collapse: Mesh diagram simplifies to 3 devices + 2 connections at mobile; use-case card grid 3-col → 1-col at 640px; admin-console screenshot scales proportionally.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Tailscale's**
> Background #FFFFFF. Two-column at 1024px+. Left 50%: H1 Inter 68px
> weight 700 line-height 1.1 color #1D1E20 tracking -0.025em "The
> best secure connectivity platform for the AI era". Subhead Inter
> 18px color #5D6066 max-width 480px. Primary CTA: lime (#A7FFBB)
> fill, dark-green (#1E5C33) text, 44px 8px radius "Get started —
> it's free!". Secondary ghost "Contact sales". Right 50%: a mesh-
> network diagram — 5 device icons (laptop / phone / server / cloud
> / user) arranged in loose constellation, connected by 1.5px lime
> curved lines with dashed flow animation (dashes travel 10s linear
> infinite).

**Build me a device-icon grid**
> 5-column grid at 1240px, 24px gap. Each device card: white fill,
> 12px radius, 1px #E5E5E7 border, 80px square, centered 32px
> icon in dark gray (#1D1E20). Label below icon in Inter 13px 500
> color #1D1E20. Hover: background becomes lime tint (#EAFFF0),
> border becomes #A7FFBB. Used to illustrate "Works with everything
> you use".

**Build me a Tailscale CTA band with lime**
> Full-width section, #EAFFF0 fill, 96px vertical padding, centered.
> H2 Inter 44px 700 color #1D1E20 tracking -0.02em "Stop managing
> VPN configs". Subhead Inter 17px color #5D6066 max-width 480px.
> Primary button: lime (#A7FFBB) fill, dark-green (#1E5C33) text,
> 44px 8px radius "Get started — it's free!". Subtext below in
> Inter 13px color #5D6066 "No credit card required".
