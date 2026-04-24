# Together AI — DESIGN.md

**URL:** https://together.ai
**Category:** AI & ML Platforms
**Tagline:** Build what's next on the AI Native Cloud
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Research-lab polish. Together's site feels like a Stanford AI paper rendered
as a product landing: white canvas, navy-to-purple accent palette, and a
rotating cast of 3D geometric objects (translucent blue discs, orange
hexagons, abstract propellers) that float through the sections like diagrams
from a physics textbook. The mood is "serious infra, tasteful art direction"
— confident without being austere.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FFFFFF      | Page background                         |
| --surface-secondary   | #F5F6F8      | Secondary light sections                |
| --surface-inverse     | #0E1629      | Deep navy dark sections                 |
| --text-primary        | #0E1629      | Body text                               |
| --text-secondary      | #525767      | Supporting copy                         |
| --text-on-dark        | #FFFFFF      | Text on dark surfaces                   |
| --accent-primary      | #0F62FE      | Primary interaction blue (inferred)     |
| --accent-secondary    | #6F4BFF      | Purple arrow accent (inferred)          |
| --accent-warm         | #FF6B35      | Hexagon orange (inferred)               |
| --border-subtle       | #E0E3EA      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Söhne or GT Walsheim — self-host
- Body: Inter or Söhne — next/font/google fallback
- Mono: JetBrains Mono — for code samples in docs

**Hierarchy**
| Level | Font        | Size    | Line-height | Weight | Tracking  |
| ----- | ----------- | ------- | ----------- | ------ | --------- |
| H1    | Söhne       | 60–80px | 1.05        | 600    | -0.02em   |
| H2    | Söhne       | 40–52px | 1.1         | 600    | -0.015em  |
| H3    | Söhne       | 22–26px | 1.25        | 600    | -0.01em   |
| Body  | Inter       | 16–18px | 1.55        | 400    | normal    |
| Small | Inter       | 13–14px | 1.5         | 500    | 0.02em    |

## 4. Component Stylings
- **Primary button**: 44px height, 8px radius, 12/22px padding, Söhne 600, blue (#0F62FE) fill white text. Hover darkens to #0047C2.
- **Secondary button**: Same dimensions, white fill, 1px #E0E3EA border, navy text.
- **Card**: White background, 12px radius, 1px #E0E3EA border, subtle shadow `0 2px 8px rgba(14,22,41,0.04)`, 24–32px padding.
- **3D object callout**: Floating translucent shape (blue disc, orange hexagon) positioned absolutely in section background — scale 200–400px.
- **Input**: 44px height, 8px radius, 1px #E0E3EA border, focus ring 2px #0F62FE at 30% opacity.
- **Navigation**: 72px height, sticky, white with bottom 1px #E0E3EA. Dropdown mega-menu on "Products".

## 5. Layout Principles
- Grid: 1280px max container, 12 columns, 32px gutter.
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96).
- Whitespace philosophy: airy, research-paper disciplined. Headlines get big top-padding; float objects fill the negative space.
- Section rhythm: hero with 3D object → product cards grid → research card dark band → logo strip → CTA. 3D objects serve as visual breadcrumbs.

## 6. Depth & Elevation
Subtle shadow system, 3D objects as primary depth:
- L0: page surface
- L1: card `0 2px 8px rgba(14,22,41,0.04)`
- L2: popover `0 8px 24px rgba(14,22,41,0.1)`
- L3: modal `0 24px 48px rgba(14,22,41,0.2)` + rgba(14,22,41,0.4) scrim
3D geometric objects float at z-0 through sections, giving implied dimensional depth.

## 7. Do's and Don'ts
**Do**
- Use one or two floating 3D objects per section as signature decoration.
- Keep the palette restrained: navy + blue + one warm accent.
- Buttons stay rectangular with 8px radius — never pill.
- Section dark bands use navy (#0E1629), not black — it keeps the research tone.
- Reserve the orange hexagon for "production / inference" moments — it's a narrative flag.

**Don't**
- Don't overload a section with multiple 3D objects; one hero piece per section max.
- Don't use neon gradients; the warmth is muted and intentional.
- Don't go full dark-mode; the site is white-first with occasional navy bands.
- Don't put 3D objects behind text without opacity — they must not compete with copy.
- Don't use Inter or Roboto for display — Söhne-like geometric is the register.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1440px.
- Touch targets: 44px minimum.
- Mobile nav: Drawer from right, white, stacked Söhne 600 16px links, blue CTA pill at bottom.
- Content collapse: 3D objects shrink and anchor to corners; 3-col card grids stack to 1-col at 640px.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Together's**
> White background. Container max-width 1280px, 96px top padding. Two-
> column at 1024px+: left 60% = H1 in Söhne 72px weight 600 line-height
> 1.05 color #0E1629 tracking -0.02em, subhead in Inter 20px color
> #525767 max-width 560px, two CTAs below (primary #0F62FE pill-less,
> secondary white with 1px border). Right 40% = a translucent 3D blue
> disc (SVG or PNG at 40% opacity) floating at 320px scale, casting a
> soft `0 20px 60px rgba(15,98,254,0.15)` shadow.

**Build me a product card grid like Together's**
> 3-column grid on desktop, 1-col mobile, 32px gap. Each card: white
> fill, 12px radius, 1px #E0E3EA border, `0 2px 8px rgba(14,22,41,0.04)`
> shadow, 32px padding. Top-left icon in a 56px rounded-square tile
> (blue/purple/orange fill at 10% opacity). Card title in Söhne 24px
> 600 color #0E1629, body in Inter 16px color #525767. Small arrow
> link bottom-left.

**Build me a navy research band like Together's**
> Full-width section, #0E1629 background, 128px vertical padding. 3-col
> grid of research cards on dark: each has a 1px rgba(255,255,255,0.1)
> border, 12px radius, transparent fill, 24px padding. Title in Söhne
> 22px 600 #FFFFFF, body in Inter 15px rgba(255,255,255,0.7). Purple
> (#6F4BFF) arrow on hover bottom-right.
