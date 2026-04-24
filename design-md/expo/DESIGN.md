# Expo — DESIGN.md

**URL:** https://expo.dev
**Category:** Developer Tools
**Tagline:** Everything you need to build apps
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Friendly-technical, mobile-first. Expo's site walks a line between marketing
polish and developer transparency: clean white canvas with mobile device
mockups in the hero (showing Expo Go with QR codes), build-timing dashboards
screenshotted mid-run, and a warm-but-restrained blue-black palette. It
reads like "the React Native version of Vercel" — the visual grammar is
modern SaaS, but every module demonstrates the product in action. Photos
of phones replace abstract illustrations.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FFFFFF      | Page background                         |
| --surface-secondary   | #F6F8FA      | Secondary light sections                |
| --surface-inverse     | #111111      | Dark sections, footer                   |
| --text-primary        | #020617      | Body text (near-black)                  |
| --text-secondary      | #475569      | Supporting copy                         |
| --text-on-dark        | #F5F5F5      | Text on dark surfaces                   |
| --accent-primary      | #4630EB      | Expo signature indigo (inferred)        |
| --accent-secondary    | #1A73E8      | Links, interactive blue                 |
| --accent-success      | #16A34A      | Build success green                     |
| --border-subtle       | #E2E8F0      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Inter — next/font/google
- Body: Inter (single-family)
- Mono: JetBrains Mono or IBM Plex Mono — for build logs, commands

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking  |
| ----- | ------------- | ------- | ----------- | ------ | --------- |
| H1    | Inter         | 56–72px | 1.1         | 700    | -0.02em   |
| H2    | Inter         | 36–44px | 1.15        | 700    | -0.015em  |
| H3    | Inter         | 20–24px | 1.3         | 600    | -0.01em   |
| Body  | Inter         | 15–17px | 1.55        | 400    | normal    |
| Mono  | JetBrains Mono| 13–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 40px height, 8px radius, 10/18px padding, Inter 600, indigo (#4630EB) fill, white text. Hover darkens to #3622B5.
- **Secondary button**: Same dimensions, white fill, 1px #E2E8F0 border, dark text.
- **Card**: White fill, 12px radius, 1px #E2E8F0 border, soft shadow `0 1px 3px rgba(0,0,0,0.04)`, 24px padding. Hover lifts shadow to `0 4px 12px rgba(0,0,0,0.08)`.
- **Device mockup**: iPhone/Android frame (realistic, not abstract), at 280–360px tall, often showing an Expo Go QR code or a live app screen.
- **Build log block**: Dark panel (#0F172A), monospace, with ANSI-colored tokens (green ✔ for success, yellow ⚠ for warn). Wall-clock timings shown in Plex Mono 12px.
- **Navigation**: 56px height, sticky, white backdrop-blur on scroll, indigo active underline on current section.

## 5. Layout Principles
- Grid: 1280px max container, 12 columns, 24px gutter.
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96).
- Whitespace philosophy: SaaS-airy. Sections rhythm-changes between product screenshots and textual explanation.
- Section rhythm: hero with device mockup → feature cards (3-col) → build timeline screenshot → app showcase gallery → testimonial → CTA. The product screenshots are the proof; copy stays brief.

## 6. Depth & Elevation
Subtle shadow ladder:
- L0: page (#FFFFFF)
- L1: card `0 1px 3px rgba(0,0,0,0.04)` (soft)
- L2: device mockup `0 24px 48px rgba(70,48,235,0.1)` — indigo-tinted to match brand
- L3: modal `0 24px 48px rgba(0,0,0,0.15)` + scrim
Device mockup shadows are the hero depth cue; everything else stays flat-ish.

## 7. Do's and Don'ts
**Do**
- Show realistic device mockups — iPhone and Android, not abstract "phone shapes".
- Include QR codes for Expo Go as a visual flourish (it's the product).
- Use indigo (#4630EB) sparingly as the action color.
- Present build logs and dashboards as actual screenshots, not mockups.
- Badge status prominently: ✔ success green, ⚠ warn amber.

**Don't**
- Don't fake the device previews; use actual iPhone/Android bezels at correct proportions.
- Don't use neon indigo — Expo's indigo is deep and saturated, not electric.
- Don't hide the CLI — developers want to see `npx create-expo-app` in the hero.
- Don't over-pill the buttons; 8px radius, always.
- Don't center screenshots; left-align them with real chrome.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1440px.
- Touch targets: 40px (dev-tool audience).
- Mobile nav: Drawer from right, white fill, stacked Inter 600 16px links, indigo CTA pill at bottom.
- Content collapse: Hero device mockup centers and scales from 360px → 240px tall at 640px. 3-col feature grids stack to 1-col at 640px.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Expo's**
> White background. Two-column at 1024px+, stacks at 768px. Left 55%: H1
> in Inter 64px weight 700 line-height 1.1 color #020617 tracking -0.02em.
> Subhead in Inter 18px color #475569 max-width 520px. Primary CTA
> #4630EB indigo fill white text 40px 8px radius "Get started for free".
> Secondary ghost "Read docs →". Right 45%: iPhone mockup at 360px tall,
> screen showing the Expo Go app with a QR code placeholder at center.
> Shadow on the phone: `0 24px 48px rgba(70,48,235,0.15)`.

**Build me a feature card grid like Expo's**
> 3-column grid, #F6F8FA section background, 24px gap. Each card: white
> fill, 12px radius, 1px #E2E8F0 border, 24px padding, subtle shadow.
> Icon top-left in a 40px indigo-tinted rounded square (bg rgba(70,48,
> 235,0.1), indigo SVG inside). Title Inter 20px 600 #020617. Body Inter
> 15px #475569. Hover: shadow lifts to `0 4px 12px rgba(0,0,0,0.08)`.

**Build me a build-log pane like Expo's**
> Container 1000px max-width. Dark block #0F172A, 12px radius, 24px
> padding, Plex Mono 14px color #F5F5F5. Build lines prefixed with
> green ✔ (success) or amber ⚠ (warn) characters. Timing column right-
> aligned in mono 12px color #94A3B8. Header row with build ID in
> Plex Mono 13px + status pill "passing" in green (#16A34A, 20px
> height, 6px radius).
