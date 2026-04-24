# Upstash — DESIGN.md

**URL:** https://upstash.com
**Category:** Infrastructure & Observability
**Tagline:** Serverless Data Platform
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Serverless-green global. Upstash markets per-request pricing and global
replication, and the site reflects that with a bright green signature
(#00E591, inferred) set against a neutral dark-or-light canvas (theme-
toggleable) and recurring globe imagery that rotates slowly to show
multi-region distribution. Feature sections emphasize pricing transparency
("Price scales to zero") with real cost calculators and SDK snippets.
The mood is "serverless primitives without the AWS tax" — pragmatic,
developer-first, and a little playful. Voice: direct and utility-led
("Redis. Kafka. Vector. Serverless.").

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #0A0A0A      | Dark canvas                             |
| --surface-secondary   | #131313      | Secondary dark sections                 |
| --surface-elevated    | #1C1C1C      | Cards, panels                           |
| --surface-light       | #FFFFFF      | Light-mode background                   |
| --text-primary        | #F5F5F5      | Body text on dark                       |
| --text-secondary      | #A3A3A3      | Supporting copy                         |
| --text-on-light       | #0A0A0A      | Text on light                           |
| --accent-primary      | #00E591      | Signature Upstash green (inferred)      |
| --accent-hover        | #00C77D      | Hover deeper green                      |
| --accent-glow         | rgba(0,229,145,0.15) | Button / card glow              |
| --border-subtle       | #262626      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Inter Display or Geist Sans — self-host
- Body: Inter — next/font/google
- Mono: JetBrains Mono — for SDK code, Redis CLI snippets

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking  |
| ----- | ------------- | ------- | ----------- | ------ | --------- |
| H1    | Inter Display | 56–80px | 1.05        | 700    | -0.03em   |
| H2    | Inter Display | 36–44px | 1.1         | 700    | -0.02em   |
| H3    | Inter Display | 20–24px | 1.3         | 600    | -0.015em  |
| Body  | Inter         | 15–17px | 1.55        | 400    | -0.01em   |
| Mono  | JetBrains Mono| 13–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 44px height, 8px radius, 12/22px padding, Inter 600, green (#00E591) fill, #0A0A0A text. Hover deepens to #00C77D + `0 0 24px rgba(0,229,145,0.2)` glow.
- **Secondary button**: Same dimensions, transparent fill, 1px #262626 border, white text. Hover: border green at 50%.
- **Card**: #1C1C1C fill, 10px radius, 1px #262626 border, zero shadow, 24–32px padding. Hover: border green at 40%, subtle green glow.
- **Metric card (hero stat)**: Large number in Inter Display 64px 700 color #00E591; label Inter 13px uppercase tracked 0.08em color #A3A3A3 "REQUESTS/MONTH". Used for "160B", "210M", "15M" stat displays.
- **Globe illustration**: SVG world map with animated dots pulsing at regional data centers (green pulse, 3s infinite). Dot size 6–8px.
- **Navigation**: 56px height, sticky, transparent backdrop blur. Green "Start for Free" pill CTA right-aligned.

## 5. Layout Principles
- Grid: 1240px max container, 12 columns, 24px gutter.
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: balanced-pragmatic. Hero uses generous vertical space but mid-funnel shows dense cost-calculator tables.
- Section rhythm: headline hero with globe → 3-col product card strip (Redis / Kafka / Vector) → metric stat band (160B, 210M, 15M) → cost calculator → customer testimonials → CTA.

## 6. Depth & Elevation
Green glow on dark:
- L0: page (#0A0A0A)
- L1: card (#1C1C1C + 1px #262626 border)
- L2: hovered — border green at 40%, `0 0 24px rgba(0,229,145,0.08)` glow
- L3: modal `0 32px 64px rgba(0,0,0,0.7)` + scrim
Green glow is the signature on hover; static cards stay flat.

## 7. Do's and Don'ts
**Do**
- Use the exact bright green (#00E591) — not Supabase green, not mint.
- Render a globe with pulsing region dots in the hero.
- Include huge metric stats (160B, 210M) in Inter Display 64px green.
- Show pricing transparency — real cost calculators, not "contact sales".
- Use JetBrains Mono for all SDK samples and CLI commands.

**Don't**
- Don't use blue accents — Upstash's identity is green.
- Don't use teal or mint as substitutes for the signature green; brightness matters.
- Don't hide pricing; the "scales to zero" messaging is a product differentiator.
- Don't default to light mode; the dark canvas + green glow is the primary aesthetic.
- Don't over-animate; one globe rotation + pulsing dots is the ceiling.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1440px.
- Touch targets: 44px minimum.
- Mobile nav: Drawer from right, #0A0A0A fill, stacked Inter 600 16px links, green CTA pill at bottom.
- Content collapse: Globe illustration scales proportionally; 3-col product strip → 1-col at 640px; cost calculator table scrolls horizontally.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Upstash's**
> Background #0A0A0A with `radial-gradient(ellipse at 70% 30%,
> rgba(0,229,145,0.1) 0%, transparent 50%)` backdrop. Two-column
> at 1024px+. Left 50%: H1 Inter Display 72px weight 700 line-height
> 1.05 color #F5F5F5 tracking -0.03em "Serverless Data Platform".
> Subhead Inter 18px color #A3A3A3 max-width 480px. Primary CTA:
> green (#00E591) fill, #0A0A0A text, 44px 8px radius "Start for
> Free". Secondary ghost "Request demo". Right 50%: animated world
> map SVG with 6px green pulsing dots at 30+ data center locations
> (3s ease-in-out infinite pulse).

**Build me an Upstash metric stat band**
> Full-width section, #131313 fill, 96px vertical padding. 3-column
> grid at 1024px+, 48px gap. Each stat: centered text block. Large
> number Inter Display 64px weight 700 color #00E591 like "160B".
> Tiny label below Inter 13px uppercase tracked 0.08em color #A3A3A3
> "REQUESTS/MONTH". 1px top-border #262626 on each column on
> desktop.

**Build me an Upstash product card**
> 3-column grid at 1240px, 24px gap. Each card: #1C1C1C fill, 10px
> radius, 1px #262626 border, 32px padding. Top: 44px icon in green
> (#00E591). Product name Inter Display 24px 700 color #F5F5F5
> "Redis". Body Inter 15px color #A3A3A3 "Serverless, global, per-
> request." Bottom: code snippet in JetBrains Mono 12px
> `const redis = new Redis(...)`. Hover: border green at 40%,
> subtle glow.
