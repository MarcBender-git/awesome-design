# Resend — DESIGN.md

**URL:** https://resend.com
**Category:** SaaS & Productivity
**Tagline:** Email for developers
**Last extracted:** 2026-04-24

## 1. Visual Theme & Atmosphere
Dev-native premium. Resend's marketing page reads like a well-engineered
CLI for email — near-black canvas, code-as-content, real rendered email
artifacts floating in the hero, and a font-handling obsession that matches
Vercel's standards. The mood is "email infrastructure written by people
who also care what the homepage looks like." Restrained, confident,
inviting to engineers. Signature move: multi-layered email cards
dimensionalized at a slight tilt, partially overlapping a blurred
indigo-to-pink gradient cone.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #000000      | Main page background                    |
| --surface-secondary   | #0A0A0A      | Secondary dark sections                 |
| --surface-elevated    | #111111      | Cards, email previews                   |
| --text-primary        | #FAFAFA      | Body text                               |
| --text-secondary      | #888888      | Supporting copy                         |
| --text-tertiary       | #555555      | Deep-mute captions                      |
| --accent-primary      | #FFFFFF      | White-on-black primary CTA              |
| --accent-gradient-a   | #8A5CF6      | Violet gradient stop                    |
| --accent-gradient-b   | #F472B6      | Pink gradient stop                      |
| --border-subtle       | #1F1F1F      | Dividers, card borders                  |
| --success             | #34D399      | Delivered / success states              |

## 3. Typography Rules
**Font families**
- Display / Headings: GT Eesti Display (or Inter Display as substitute) — self-host
- Body: Inter — next/font/google
- Mono: Geist Mono or IBM Plex Mono — for API / email-HTML snippets

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking  |
| ----- | ------------- | ------- | ----------- | ------ | --------- |
| H1    | GT Eesti Disp | 56–80px | 1.05        | 500    | -0.025em  |
| H2    | GT Eesti Disp | 32–42px | 1.1         | 500    | -0.02em   |
| H3    | GT Eesti Disp | 18–22px | 1.3         | 500    | -0.01em   |
| Body  | Inter         | 15–17px | 1.6         | 400    | -0.005em  |
| Mono  | Geist Mono    | 13–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 40px height, 6px radius, 0/16px padding, Inter 500 14px, white fill, `#000` text, subtle `0 1px 0 rgba(255,255,255,0.08)` inner highlight. Hover: 95% opacity.
- **Secondary button**: 40px height, transparent fill, 1px `rgba(255,255,255,0.12)` border, white text, ghost hover.
- **Email-preview card**: `#111111` fill, 12px radius, 1px `#1F1F1F` border, `0 24px 48px rgba(0,0,0,0.6)` shadow, ~360px wide, mimics a real mail client header (avatar + subject line + timestamp) above a short rendered email body.
- **Gradient cone**: `radial-gradient(600px circle at 50% 0%, rgba(138,92,246,0.35), transparent 70%)` blended with `rgba(244,114,182,0.2)` — sits behind the hero card stack.
- **Code block**: `#0A0A0A` fill, 10px radius, 1px `#1F1F1F` border, Geist Mono 13px, pastel syntax coloring (violet keywords, emerald strings).
- **Navigation**: 56px height, sticky, transparent until scroll → `rgba(0,0,0,0.6)` backdrop blur. Slim Inter 500 14px links, right-aligned "Sign in" ghost + white "Get started" pill.

## 5. Layout Principles
- Grid: 1120px max container, 12 columns, 24px gutter.
- Spacing scale: 4px base (4, 8, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: disciplined — generous vertical breathing, copy columns rarely wider than 56ch.
- Section rhythm: hero with tilted email-card stack → feature grid with real API snippets → "Built for React Email" showcase with component thumbnails → metrics band → CTA.

## 6. Depth & Elevation
Border-forward with big diffuse shadows only on the email-card hero:
- L0: page (`#000000`)
- L1: card (`#111111` + 1px `#1F1F1F`)
- L2: hovered — border brightens to `#2A2A2A`
- L3: hero email stack `0 40px 80px rgba(0,0,0,0.8)` with subtle violet spill
Flat elsewhere — depth is reserved for the hero moment.

## 7. Do's and Don'ts
**Do**
- Put a real rendered email in the hero — not a screenshot of an inbox.
- Use the violet-to-pink gradient cone behind the hero card stack, nowhere else.
- Keep the canvas pure black (`#000`) — not `#0A0A0A` for the outermost surface.
- Use mono font for any `from`, `to`, `subject` metadata.
- Tilt the hero email card 4–6deg for the signature "floating" feel.

**Don't**
- Don't use gradients outside the hero — they lose meaning.
- Don't use colored CTAs; white-on-black is the rule.
- Don't show fake Lorem copy in email previews — write real transactional copy ("Your order has shipped").
- Don't use rounded-full avatars in email cards; squircle at 6–8px.
- Don't shadow every card — depth is a hero-only move.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280px.
- Touch targets: 44px minimum (buttons grow from 40 → 44 on mobile).
- Mobile nav: sheet from top, `rgba(0,0,0,0.95)` fill, stacked Inter 500 18px links, white CTA pill at bottom.
- Content collapse: tilted email stack flattens to single card at 768px; gradient cone stays but dims to 60% opacity; code blocks scroll horizontally.

## 9. Agent Prompt Guide

**Build me a hero that looks like Resend's**
> Background `#000`. 600px radial gradient from top-center using
> `rgba(138,92,246,0.35)` to transparent, blended with a soft pink
> `rgba(244,114,182,0.2)`. Container max-width 1120px centered. H1 GT
> Eesti Display 72px weight 500 line-height 1.05 color `#FAFAFA`
> tracking -0.025em "Email for developers". Subhead Inter 18px color
> `#888` max-width 480px. Primary CTA white fill `#000` text 40px 6px
> radius "Get started". Secondary: ghost "Read the docs". Below CTAs:
> a tilted (6deg) stack of 3 rendered email-preview cards in `#111`
> with real subject lines, mono metadata, `0 40px 80px rgba(0,0,0,0.8)`
> shadow.

**Build me a Resend API code block**
> `#0A0A0A` fill, 10px radius, 1px `#1F1F1F` border, 24px padding.
> Top: tab row "Node.js | Python | Ruby" Inter 500 13px, active tab
> with a subtle white underline. Main: Geist Mono 13px `#FAFAFA`,
> violet keywords (`const`, `await`), emerald strings, muted `#555`
> comments. Ghost copy icon top-right.

**Build me a "Built for React Email" feature band**
> Full-width `#000`. H2 GT Eesti Display 38px white "Built with React
> Email". 3-column grid at 1024px: each card `#111` fill, 12px radius,
> 1px `#1F1F1F` border, 32px padding, component thumbnail on top,
> H3 GT Eesti 18px, Inter 14px `#888` description. Hover: border
> brightens to `#2A2A2A`.
