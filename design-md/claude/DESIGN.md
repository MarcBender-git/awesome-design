# Claude — DESIGN.md

**URL:** https://claude.com
**Category:** AI & ML Platforms
**Tagline:** Think fast, build faster — Anthropic's consumer and developer AI
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Warm, humane, paper-like. Claude's site reads like a well-designed book cover:
cream-toned backgrounds, restrained coral accents, and generous breathing
room. It deliberately rejects the cold blue-neon of most AI products. The
feeling is confident without being loud — a senior collaborator, not a demo.
Think "writer's studio at dawn" more than "mission control."

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #F5F1EB      | Cream page background                   |
| --surface-secondary   | #FFFFFF      | Cards, elevated panels                  |
| --surface-inverse     | #141413      | Dark section background (footer, CTAs)  |
| --text-primary        | #141413      | Body text on light surfaces             |
| --text-secondary      | #6F6E67      | Captions, supporting copy               |
| --text-on-dark        | #F5F1EB      | Text on dark surfaces                   |
| --accent-primary      | #D97757      | Coral CTA / link color                  |
| --accent-secondary    | #C95A3B      | Hover coral (inferred)                  |
| --border-subtle       | #E5E0D6      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Styrene A (custom, self-host) — falls back to serif-paired sans
- Body: Tiempos Text (self-host) — editorial serif for long-form; Styrene B for UI copy
- Mono: Söhne Mono (inferred, used in code blocks)

**Hierarchy**
| Level | Font         | Size    | Line-height | Weight | Tracking   |
| ----- | ------------ | ------- | ----------- | ------ | ---------- |
| H1    | Styrene A    | 64–88px | 1.05        | 500    | -0.02em    |
| H2    | Styrene A    | 40–48px | 1.1         | 500    | -0.015em   |
| H3    | Styrene A    | 24–28px | 1.2         | 500    | -0.01em    |
| Body  | Tiempos Text | 18–20px | 1.55        | 400    | normal     |
| Small | Styrene B    | 14px    | 1.45        | 400    | 0.01em     |

## 4. Component Stylings
- **Primary button**: 48px height, 8px radius, 16px vertical / 24px horizontal padding, Styrene B 500, coral background (#D97757), cream text. Hover darkens to #C95A3B with no transform.
- **Secondary button**: Same dimensions, transparent fill, 1px #141413 border, dark text. Hover fills with #141413.
- **Card**: White background, 12px radius, 1px #E5E0D6 border, zero shadow, 32px padding. Calm — no hover lift.
- **Input**: 48px height, 8px radius, #E5E0D6 border, focus ring is 2px coral at 30% opacity.
- **Navigation**: Sticky top bar, 72px height, cream-to-white backdrop blur on scroll, Styrene B 500 links with 16px gap.
- **Code block**: Dark (#141413) surface, Söhne Mono at 14px, 8px radius.

## 5. Layout Principles
- Grid: 1200px max-width container, 12 columns, 24px gutter.
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: airy. Hero sections ship at ~80vh with content pinned
  to the upper third — the empty lower half is the point.
- Section rhythm: alternate cream → white → dark-inverse, never two adjacent
  light sections identical. Sections divided by whitespace, not rules.

## 6. Depth & Elevation
Claude is almost entirely flat. The elevation system is border-first:
- L0: page surface (cream or white)
- L1: card with 1px border, no shadow
- L2: popover / menu — single soft shadow `0 4px 12px rgba(20,20,19,0.08)`
- L3: modal overlay — `0 20px 48px rgba(20,20,19,0.2)` + scrim
No neumorphism, no glassmorphism. Shadows are a last-resort tool.

## 7. Do's and Don'ts
**Do**
- Use the cream (#F5F1EB) as your default, not white.
- Pair Styrene-style display with a serif body for editorial warmth.
- Leave the bottom half of the hero mostly empty.
- Let the coral accent do the emotional work — one accent color, everywhere.
- Write headlines like a human ("Think fast, build faster"), not a product spec.

**Don't**
- Don't use blue as an accent — it kills the whole palette.
- Don't add neon gradients, glass panels, or "AI-looking" decoration.
- Don't pair Styrene with Inter or Geist — the whole point is custom feel.
- Don't use shadows on buttons or cards by default.
- Don't center every section; mix left-aligned editorial with centered CTAs.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1536px (Tailwind defaults, inferred).
- Touch targets: 44px minimum.
- Mobile nav: Full-screen sheet from the right on menu tap; cream background, Styrene B 500 links stacked at 24px gap, close button top-right.
- Content collapse: Two-column editorial stacks to single column; H1 drops from 80px → 40px at 768px.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Claude's**
> Background #F5F1EB (cream). Centered container max-width 1200px. H1 in a
> Styrene-like sans (or Söhne) at 80px desktop / 40px mobile, line-height
> 1.05, weight 500, color #141413. Subhead in Tiempos Text (serif) at 20px,
> line-height 1.55, color #6F6E67, 600px max-width. Single primary CTA:
> coral background (#D97757), cream text (#F5F1EB), 48px height, 8px radius,
> 24px horizontal padding. No imagery in the hero — leave the lower half
> empty for visual breathing room.

**Build me a feature card grid like Claude's**
> 3-column grid at 1024px+, stacking to 1 column at 640px. Each card: white
> background, 1px #E5E0D6 border, 12px radius, 32px padding, zero shadow.
> Card title in Styrene 24px / weight 500, body in Tiempos 16px / color
> #6F6E67. No hover transform — cards stay still.

**Build me a CTA banner like Claude's**
> Full-width dark band, #141413 background, 128px vertical padding. Centered
> H2 in Styrene 48px weight 500, color #F5F1EB. Single coral button
> (#D97757, cream text, 48px height, 8px radius). Nothing else in the band.
