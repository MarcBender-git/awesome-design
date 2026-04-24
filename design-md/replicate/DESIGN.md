# Replicate — DESIGN.md

**URL:** https://replicate.com
**Category:** AI & ML Platforms
**Tagline:** Run AI with an API
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Developer-editorial. Replicate's site sits between a Vercel-style developer
landing and a Tumblr image grid: white canvas, mono type for code, huge
auto-playing model demo grids (sunsets, chairs, robots) that function as
feature content rather than marketing decoration. The voice is honest
technical prose with visual evidence — you can see what the models produce
without having to sign up. Plainspoken, visually rich, developer-first.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FFFFFF      | Page background                         |
| --surface-secondary   | #FAFAFA      | Code block backgrounds                  |
| --surface-inverse     | #000000      | Dark sections, CTA                      |
| --text-primary        | #000000      | Body text                               |
| --text-secondary      | #6B6B6B      | Supporting copy, metadata               |
| --text-on-dark        | #FFFFFF      | Text on dark surfaces                   |
| --accent-primary      | #000000      | CTA — black on white                    |
| --accent-link         | #1E56E0      | Links (inferred)                        |
| --accent-badge        | #DCFB71      | "Official" lime green badge (inferred)  |
| --border-subtle       | #E5E5E5      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: GT America or Inter — next/font/google
- Body: Same as display
- Mono: IBM Plex Mono or Menlo — code samples everywhere

**Hierarchy**
| Level | Font           | Size    | Line-height | Weight | Tracking  |
| ----- | -------------- | ------- | ----------- | ------ | --------- |
| H1    | GT America     | 56–72px | 1.05        | 600    | -0.02em   |
| H2    | GT America     | 32–40px | 1.15        | 600    | -0.015em  |
| H3    | GT America     | 20–24px | 1.3         | 600    | normal    |
| Body  | GT America     | 16px    | 1.5         | 400    | normal    |
| Mono  | IBM Plex Mono  | 14px    | 1.6         | 400    | normal    |

## 4. Component Stylings
- **Primary button**: 40px height, 6px radius, 10/18px padding, GT America 500, black fill white text. Hover brightens to #222.
- **Secondary button**: 40px height, 6px radius, white fill, 1px #E5E5E5 border, black text.
- **Card (model)**: 1:1 square preview image at top, 12px radius container, white fill, 1px #E5E5E5 border, zero shadow, 16px padding below image. Model name in GT America 500 15px, description in 13px color #6B6B6B, run count in Plex Mono 12px.
- **"Official" badge**: Pill, 20px height, 4/8px padding, lime (#DCFB71) fill, black Plex Mono 11px text uppercase.
- **Code block**: #FAFAFA fill, 8px radius, 16px padding, Plex Mono 14px with syntax highlighting (keywords in #B91C57 magenta, strings in #0D7D44 green — inferred).
- **Navigation**: 56px height, sticky, white with 1px #E5E5E5 bottom border. Tab-style links at page-level (Explore, Docs, Pricing).

## 5. Layout Principles
- Grid: 1280px max container, 12 columns, 16px gutter (tight).
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96).
- Whitespace philosophy: dense with images, airy with type. Model grids pack tight; text sections breathe.
- Section rhythm: headline + code block → showcase image grid (4-col) → featured models row → contributor logo strip → CTA. Code and imagery alternate as content anchors.

## 6. Depth & Elevation
Mostly flat:
- L0: page (#FFFFFF)
- L1: card with 1px #E5E5E5 border, no shadow
- L2: dropdown / popover `0 4px 16px rgba(0,0,0,0.08)`
- L3: modal `0 20px 48px rgba(0,0,0,0.15)` + scrim
The image grid is the depth — photography carries visual weight.

## 7. Do's and Don'ts
**Do**
- Show actual model output in the hero (images, audio waveforms, video thumbs).
- Use Plex Mono for every code snippet — never Courier New.
- Keep cards sharp-ish (6–12px radius max).
- Badge "Official" models with the lime pill — it's Replicate's signature flourish.
- Present pricing and run-counts as monospace numerals.

**Don't**
- Don't hide the API — code samples are the hero, not secondary.
- Don't use gradients; grayscale plus one lime badge is the system.
- Don't animate cards on hover — the site is static and confident.
- Don't add "trusted by" logo carousels with animations; static grid is fine.
- Don't pill-shape primary buttons.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280px.
- Touch targets: 40px (dev audience).
- Mobile nav: Drawer from right, white background, stacked links. No animations beyond slide.
- Content collapse: 4-col model grid → 2-col at 768px → 1-col at 480px. Code blocks full-bleed on mobile.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Replicate's**
> White background. Two-column layout at 1024px+ (stacks at 768px): left
> column contains H1 in GT America 64px weight 600 line-height 1.05 color
> #000, subhead in 18px color #6B6B6B, and a primary button (black fill,
> white text, 40px height, 6px radius) + "View on GitHub" secondary link.
> Right column: a code block, #FAFAFA fill, 8px radius, 20px padding,
> IBM Plex Mono 14px, 3-tab interface (Python / Node / cURL) showing an
> API call to a model.

**Build me a model showcase grid like Replicate's**
> 4-column grid on desktop, 2-col at 768px. Each card: square image top
> (1:1 aspect), 12px radius container, 1px #E5E5E5 border. Below image:
> model name in GT America 500 15px, one-line description in 13px color
> #6B6B6B, run count in Plex Mono 12px "2.1M runs". Optional lime pill
> "Official" badge in top-right corner of image (#DCFB71 fill, black
> Plex Mono 11px uppercase).

**Build me a CTA band like Replicate's**
> Full-width black band, 96px vertical padding, centered. H2 in GT
> America 40px weight 600 color #FFFFFF. Single primary button — white
> fill, black text, 40px height, 6px radius. "Get started for free".
