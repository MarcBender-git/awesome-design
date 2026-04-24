# Zapier — DESIGN.md

**URL:** https://zapier.com
**Category:** SaaS & Productivity
**Tagline:** The most connected AI orchestration platform
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Friendly-enterprise orange. Zapier's site is "no-code meets IT approval" —
a bright white canvas anchored by the signature red-orange (#FF4A00) used
on CTAs, workflow arrows, and bold section headers. Repeating motif:
32–40px square app-icon chips forming integration matrices, and
connector-line illustrations showing triggers flowing into actions. The
mood is "your grandma could set this up, but also your CISO signed off."
Copy is practical and benefit-led ("Automate anything"), never cutesy or
playful.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FFFFFF      | Page background                         |
| --surface-secondary   | #FAFAF6      | Warm off-white sections                 |
| --surface-tint        | #FFF2E8      | Orange-tinted feature bands             |
| --surface-dark        | #201515      | Dark mode / footer                      |
| --text-primary        | #201515      | Body text                               |
| --text-secondary      | #5C524F      | Supporting copy                         |
| --accent-primary      | #FF4A00      | Signature Zapier red-orange             |
| --accent-hover        | #D93B00      | Hover deeper orange                     |
| --accent-peach        | #FFC5A9      | Soft complement tint                    |
| --border-subtle       | #E8E3E0      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Degular or Inter — self-host
- Body: Inter — next/font/google
- Mono: JetBrains Mono — rare, for workflow JSON payloads

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking  |
| ----- | ------------- | ------- | ----------- | ------ | --------- |
| H1    | Degular       | 48–72px | 1.1         | 700    | -0.02em   |
| H2    | Degular       | 32–40px | 1.15        | 700    | -0.015em  |
| H3    | Degular       | 20–24px | 1.3         | 600    | -0.01em   |
| Body  | Inter         | 16–18px | 1.55        | 400    | normal    |
| Mono  | JetBrains Mono| 13–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 44px height, 6px radius, 12/20px padding, Inter 600, orange (#FF4A00) fill, white text. Hover darkens to #D93B00.
- **Secondary button**: Same dimensions, white fill, 1px #201515 border, dark text. Hover: fill becomes #FAFAF6.
- **Card**: White fill, 12px radius, 1px #E8E3E0 border, `0 1px 3px rgba(0,0,0,0.04)` shadow, 24px padding.
- **App-icon chip**: 40px rounded-square, 8px radius, soft shadow `0 2px 8px rgba(0,0,0,0.06)`, logo filling 70% of area. Used in integration matrices (200+ apps shown in 12-col grid).
- **Workflow connector**: 2px solid orange (#FF4A00), curved bezier with 1 control point, terminated by a 10x10px filled arrowhead triangle.
- **Navigation**: 68px height, sticky, white backdrop blur on scroll. Mega-menu on hover (columns by use case). Orange "Start free" pill right-aligned.

## 5. Layout Principles
- Grid: 1260px max container, 12 columns, 24px gutter.
- Spacing scale: 8px base (8, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: open-but-informative. Feature sections are wide and spacious, balanced by dense logo walls.
- Section rhythm: hero with workflow animation → 3-step "Zap" illustration → 8,000+ apps integration wall → customer quote → use-case cards → CTA band.

## 6. Depth & Elevation
Soft-shadow ladder:
- L0: page (#FFFFFF)
- L1: card `0 1px 3px rgba(0,0,0,0.04)` + 1px border
- L2: hovered card `0 8px 24px rgba(32,21,21,0.08)`
- L3: modal `0 24px 64px rgba(32,21,21,0.16)` + scrim
Orange accents replace shadow for CTAs — a #FF4A00 button casts no shadow; the color itself is the affordance.

## 7. Do's and Don'ts
**Do**
- Use the exact orange (#FF4A00) — not HubSpot orange, not Mailchimp orange.
- Show a workflow diagram in the hero (trigger → action) with connector arrows in orange.
- Feature an integration grid with 30+ recognizable app icons at 40px.
- Keep copy benefit-led and practical ("Automate anything", "Save 5 hours a week").
- Use rounded 40px app-icon chips with soft shadows for integration displays.

**Don't**
- Don't darken the canvas by default — Zapier is light-first.
- Don't use cyan or blue accents; orange is the whole brand.
- Don't show complex workflows in the hero — the 3-step trigger-action-result model is the simplification.
- Don't crowd apps above 12-per-row on desktop — it becomes a wall.
- Don't use playful emoji or illustrations that feel childish; Zapier serves IT buyers too.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280px.
- Touch targets: 44px minimum.
- Mobile nav: Drawer from right, white fill, stacked Degular 600 16px links, orange CTA pill at bottom.
- Content collapse: Integration grid 12-col → 4-col at 640px; workflow diagram rotates from horizontal to vertical arrangement.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Zapier's**
> White background. Two-column at 1024px+. Left 50%: H1 in Degular
> 60px weight 700 line-height 1.1 color #201515 tracking -0.02em
> "Automate anything, in minutes". Subhead Inter 18px color #5C524F
> max-width 480px. Primary CTA: orange (#FF4A00) fill, white text,
> 44px height, 6px radius "Start free". Secondary ghost "Book a
> demo". Right 50%: a 3-step workflow illustration — three 80px
> rounded-square app icons (Gmail, Sheets, Slack) connected by
> curved 2px orange lines with arrowheads; labels below each icon
> ("When email arrives", "Log to sheet", "Post to Slack").

**Build me an integrations grid like Zapier's**
> Full-width section, #FAFAF6 fill, 96px vertical padding. Centered
> H2 in Degular 40px 700 color #201515 "Connect your stack". Below:
> a 12-column grid of 40px app-icon chips — each chip rounded-square
> 8px radius with `0 2px 8px rgba(0,0,0,0.06)` shadow, icon at 70%
> size inside. 32px gap. Below the grid: a pill link "See all 8,000+
> apps →" in orange text.

**Build me a Zapier CTA band**
> Full-width section, #FFF2E8 fill, 128px vertical padding. Centered
> H2 Degular 44px 700 color #201515 "Start automating today".
> Subhead Inter 17px color #5C524F max-width 520px. Primary button
> orange (#FF4A00), 44px, 6px radius "Get started free". Subtext in
> Inter 13px "No credit card required" beneath button.
