# Apple — DESIGN.md

**URL:** https://apple.com
**Category:** Enterprise & Consumer
**Tagline:** Think different. (Implied by the site's refusal to tagline)
**Last extracted:** 2026-04-24

## 1. Visual Theme & Atmosphere
The premium-luxury consumer-tech reference. Apple's site is cinematic —
full-bleed hero photography (often the product against a pure black or
pure white void), massive sans-serif type with aggressive negative
tracking, scroll-pinned narrative sequences that reveal features one
at a time, and an almost total absence of visual decoration beyond the
product. The mood is "reverent product worship." Silent, confident,
museum-calm. Signature move: scroll through sections where each
section has a single massive headline, a hero product photograph or
video, and minimal descriptive copy — no logos, no cursors, no
illustration, no whimsy.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FFFFFF      | White canvas (section A)                |
| --surface-dark        | #000000      | True black canvas (section B)           |
| --surface-secondary   | #F5F5F7      | Soft gray sections                      |
| --surface-elevated    | #FFFFFF      | Cards (rare)                            |
| --text-primary        | #1D1D1F      | Body on light                           |
| --text-secondary      | #6E6E73      | Supporting copy                         |
| --text-on-dark        | #F5F5F7      | Body on dark                            |
| --accent-primary      | #0071E3      | Signature Apple blue CTAs               |
| --accent-hover        | #0077ED      | Hover blue                              |
| --border-subtle       | #D2D2D7      | Dividers (rare)                         |

## 3. Typography Rules
**Font families**
- Display / Headings: SF Pro Display — system / self-host
- Body: SF Pro Text — system / self-host
- Mono: SF Mono — for technical specs

**Hierarchy**
| Level | Font          | Size      | Line-height | Weight | Tracking  |
| ----- | ------------- | --------- | ----------- | ------ | --------- |
| H1    | SF Pro Disp   | 64–128px  | 1.05        | 600    | -0.03em   |
| H2    | SF Pro Disp   | 48–80px   | 1.08        | 600    | -0.025em  |
| H3    | SF Pro Disp   | 28–40px   | 1.2         | 600    | -0.015em  |
| Body  | SF Pro Text   | 17–21px   | 1.5         | 400    | -0.01em   |
| Caps  | SF Pro Text   | 11–12px   | 1.3         | 600    | +0.08em   |
| Mono  | SF Mono       | 14px      | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 44px height, 22px radius (pill), 0/20px padding, SF Pro Text 400 17px, `#0071E3` fill, white text. Hover: `#0077ED`. No shadow.
- **Secondary button**: Same dimensions, transparent fill, `#0071E3` text, no border — text-only link with pill hover state.
- **Product card** (uncommon): white fill, 18px radius, centered content, zero border. Full-bleed product photograph, H3 SF Pro Display 40px below, "Learn more" + "Buy" link row.
- **Pinned section**: Full-viewport-height section, product photograph or video auto-centered, H1 SF Pro Display 96–128px weight 600 centered above or overlapping the product.
- **Navigation**: 44px height, sticky, `rgba(22,22,23,0.8)` dark fill with backdrop blur. SF Pro Text 12px tracked +0.02em links, centered evenly spaced.

## 5. Layout Principles
- Grid: Full-bleed — Apple doesn't constrain content to a 1200px container. Many sections are 100vw.
- Spacing scale: 8px base (8, 16, 24, 32, 48, 64, 96, 128, 160, 240).
- Whitespace philosophy: reverent — sections are 800–1000px tall with a single product, a single headline, and a small CTA pair. The void is load-bearing.
- Section rhythm: each product section is a cinematic moment — big photo, big headline, tiny CTA. Sections alternate between white and black canvases for dramatic rhythm.

## 6. Depth & Elevation
Shadow-free, color-field compositions:
- L0: page (white or black)
- L1: product photography itself (no shadow — the photograph has its own lighting)
- L2: occasional card with zero border, tiny `0 1px 4px rgba(0,0,0,0.04)` shadow
Apple's site rarely uses CSS shadow; the product photography does all the depth work.

## 7. Do's and Don'ts
**Do**
- Use SF Pro Display with aggressive negative tracking (-0.03em at H1) for the signature typography feel.
- Alternate full-bleed white and black sections to create visual rhythm.
- Make the product the hero — full-bleed cinematic photography/video, minimal overlay copy.
- Use Apple blue `#0071E3` only for primary CTAs — nothing else gets blue.
- Use 44px pill-radius CTAs; this is the iOS-native button language.

**Don't**
- Don't constrain content to a traditional 1200px grid — Apple uses full-bleed.
- Don't use heavy shadows — Apple is shadow-minimal.
- Don't use multiple accent colors; blue is the only chromatic voice.
- Don't fill a section with dense copy; Apple's rule is one idea per section.
- Don't use illustrations — photography only.

## 8. Responsive Behavior
- Breakpoints: 734, 1068, 1440px (Apple-specific).
- Touch targets: 44px (Apple's own iOS HIG standard).
- Mobile nav: "hamburger" icon top-right, sheet from top with Apple navigation (Store, Mac, iPad, iPhone...), centered single-column.
- Content collapse: full-bleed sections stay full-bleed; H1 scales 128 → 48px; product photography stays center-anchored.

## 9. Agent Prompt Guide

**Build me an Apple-style hero section**
> Background `#000` (or alternate `#FFFFFF` for section B). Full-
> viewport-height section, content centered. H1 SF Pro Display
> 96px weight 600 line-height 1.05 color `#F5F5F7` tracking
> -0.03em, single line or 2 lines max. Subhead SF Pro Display 28px
> weight 400 color `#F5F5F7` centered. CTA row: blue `#0071E3`
> pill "Buy" + text-only "Learn more ›" link with arrow glyph.
> Hero image: full-bleed product photograph beneath or spanning
> the section width — no border, no shadow, just the product on
> void.

**Build me an Apple scroll-pinned feature section**
> Full-viewport-height section, position sticky. Background
> alternates between white and black. H2 SF Pro Display 80px
> weight 600 centered. Small tracked caps label above H2 "APPLE
> INTELLIGENCE" in SF Pro 11px +0.08em tracking `#6E6E73`. Below
> H2: a single product feature demonstrated via looping video or
> scroll-synced animation. CTA at bottom: ghost link only.

**Build me an Apple product card grid**
> Full-width `#F5F5F7` soft gray canvas. 2-col grid at 1068px,
> each card: white fill, 18px radius, zero border, 48px padding,
> `0 1px 4px rgba(0,0,0,0.04)` tiny shadow. H3 SF Pro Display
> 40px `#1D1D1F` weight 600. Subhead SF Pro Display 17px `#6E6E73`.
> CTA row: blue pill "Buy" + text-only "Learn more ›" link.
> Product image below text, centered, full-width of card.
