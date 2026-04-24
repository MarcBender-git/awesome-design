# Sentry — DESIGN.md

**URL:** https://sentry.io
**Category:** Infrastructure & Observability
**Tagline:** Application monitoring and error tracking for developers
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Deep-purple operator's console. Sentry's site is one of the most
recognizable in dev-infra: a rich purple-black canvas with a pink-red
accent gradient, ghostly stack traces rendered as hero art, and a brand
voice that's part sysadmin, part goth. Where most observability tools
default to the Datadog-blue spectrum, Sentry chose violet — and stuck
with it for a decade. The mood is "things are on fire and we're calm
about it," with a dash of early-2010s programmer humor.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #181225      | Deep purple-black (Sentry "Raisin")     |
| --surface-secondary   | #231937      | Secondary dark sections                 |
| --surface-elevated    | #2B1F4D      | Cards, panels                           |
| --surface-light       | #F6F6F8      | Light mode pricing / docs               |
| --text-primary        | #F6F6F8      | Body text on dark                       |
| --text-secondary      | #B3ACBF      | Supporting copy                         |
| --text-on-light       | #181225      | Text on light                           |
| --accent-primary      | #FF45A8      | Signature Sentry pink                   |
| --accent-secondary    | #7553FF      | Brand violet                            |
| --accent-gradient-a   | #FF70B5      | Gradient stop A                         |
| --accent-gradient-b   | #F1B71C      | Warm amber gradient stop                |
| --accent-error        | #E03E2F      | Error state red                         |
| --border-subtle       | #382B5C      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Rubik or IBM Plex Sans — self-host; Sentry uses Rubik for a subtle friendly-geometric feel
- Body: Rubik or Inter — next/font/google
- Mono: IBM Plex Mono — critical for stack traces and code

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking  |
| ----- | ------------- | ------- | ----------- | ------ | --------- |
| H1    | Rubik         | 56–72px | 1.1         | 700    | -0.015em  |
| H2    | Rubik         | 36–44px | 1.15        | 700    | -0.01em   |
| H3    | Rubik         | 20–24px | 1.3         | 600    | normal    |
| Body  | Rubik         | 16–18px | 1.55        | 400    | normal    |
| Mono  | Plex Mono     | 13–14px | 1.5         | 400    | normal    |

## 4. Component Stylings
- **Primary button**: 44px height, 8px radius, 12/22px padding, Rubik 500, pink (#FF45A8) fill, white text. Hover darkens to #E03A96.
- **Secondary button**: Same dimensions, transparent fill, 1px rgba(255,255,255,0.25) border, white text.
- **Card**: #2B1F4D fill, 12px radius, 1px #382B5C border, zero shadow, 24–32px padding. Hover: border brightens to #FF45A8 at 50% opacity.
- **Stack trace display**: Plex Mono 13px, dark #181225 block, line numbers in #7553FF violet, error line highlighted with `rgba(255,69,168,0.12)` pink background. Function names in #F1B71C amber, string literals in #FF70B5.
- **Breadcrumb pill**: 24px height, 4/10px padding, 4px radius, color-coded background (nav=violet, console=amber, click=pink), Plex Mono 11px uppercase.
- **Navigation**: 64px height, sticky, deep purple backdrop blur on scroll, pink "Get started" pill right-aligned.

## 5. Layout Principles
- Grid: 1320px max container, 12 columns, 24px gutter.
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96).
- Whitespace philosophy: dense-technical with hero breathing room. The hero is airy; below the fold packs real product screenshots tight.
- Section rhythm: purple hero with stack trace → issue list screenshot → 3-col feature cards → integrations grid → pricing → CTA. Product screenshots dominate the mid-funnel.

## 6. Depth & Elevation
Purple-gradient depth:
- L0: page (#181225)
- L1: card (#2B1F4D + 1px #382B5C)
- L2: hovered panel — border becomes pink `#FF45A8` at 50% opacity with faint `0 0 24px rgba(255,69,168,0.15)` glow
- L3: modal `0 24px 64px rgba(0,0,0,0.6)` + dark scrim
Gradient rims on panels replace shadow as depth cue.

## 7. Do's and Don'ts
**Do**
- Use pink (#FF45A8) as the primary action color — it's Sentry's whole identity.
- Show real stack traces in the hero, syntax-colored with violet line numbers and pink error-line highlights.
- Render breadcrumb pills in category colors (violet / amber / pink).
- Use Plex Mono for all identifiers, error messages, and code — never Courier.
- Embrace the deep purple; never dilute to generic navy.

**Don't**
- Don't use blue as a primary accent — it kills Sentry's identity.
- Don't use light mode as the default; purple-dark is the brand.
- Don't flatten the palette to 2 colors — the pink+violet+amber triad is the system.
- Don't hide error UI behind polish; real stack traces ARE the marketing.
- Don't round too softly — 8–12px radius is the right amount.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1440px.
- Touch targets: 44px minimum.
- Mobile nav: Drawer from right, #181225 fill, stacked Rubik 500 16px links, pink CTA pill at bottom.
- Content collapse: Stack trace preview scrolls horizontally at mobile rather than wrapping; product screenshots maintain aspect and scale proportionally.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Sentry's**
> Background #181225 with a subtle radial gradient `radial-gradient(ellipse
> at top-right, rgba(117,83,255,0.15) 0%, transparent 50%)`. Two-column
> at 1024px+. Left 50%: H1 in Rubik 68px weight 700 line-height 1.1
> color #F6F6F8 tracking -0.015em. Subhead in Rubik 18px color #B3ACBF
> max-width 520px. Primary CTA: pink (#FF45A8) fill, white text, 44px
> height 8px radius "Start free trial". Secondary ghost "Request demo".
> Right 50%: a stack-trace mockup in #181225, Plex Mono 13px, line
> numbers in violet (#7553FF), the error line has `rgba(255,69,168,
> 0.12)` background, function name highlighted in amber (#F1B71C).

**Build me a feature card grid like Sentry's**
> 3-column grid, 24px gap. Each card: #2B1F4D fill, 12px radius, 1px
> #382B5C border, 24px padding. Icon top-left in 44px rounded square
> with pink-to-violet gradient (`linear-gradient(135deg, #FF45A8,
> #7553FF)`). Title Rubik 22px 600 color #F6F6F8. Body Rubik 15px color
> #B3ACBF. Hover: card border becomes pink at 50% opacity, subtle pink
> glow `0 0 24px rgba(255,69,168,0.12)`.

**Build me a breadcrumb UI like Sentry's**
> Horizontal row of small pills (category tags): violet "NAVIGATION",
> amber "CONSOLE", pink "CLICK", etc. Each pill: 24px height, 10px
> padding, 4px radius, Plex Mono 11px uppercase tracked 0.06em white
> text, category-colored fill at 80% opacity. Timestamp right-aligned
> in Plex Mono 11px rgba(255,255,255,0.5).
