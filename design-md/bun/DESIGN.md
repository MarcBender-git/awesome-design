# Bun — DESIGN.md

**URL:** https://bun.sh
**Category:** Developer Tools
**Tagline:** Bun is a fast JavaScript all-in-one toolkit
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Peach-cream with a mascot. Bun's site is the anti-dev-infra page — a warm
peach-cream background (#FBF0DF), rounded soft shapes, and the unmissable
Bun mascot (a chubby white bread-bun with expressive pink cheeks) sitting
right of the hero headline. Benchmark tables dominate below the fold, with
Bun's rows highlighted and competitors listed plain. The voice is sharply
opinionated ("Test runner that makes the rest look like test walkers"),
and the design leans into playful warmth instead of the default terminal-
goth of its peers. Where Node's site feels corporate and Deno's feels
institutional, Bun feels like a beloved zine.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FBF0DF      | Peach-cream page background             |
| --surface-secondary   | #F6DECE      | Warmer sections, card depth             |
| --surface-dark        | #1B1F23      | Code block background                   |
| --surface-light       | #FFFEFC      | Lightest highlight fill                 |
| --text-primary        | #1B1F23      | Body text on cream                      |
| --text-secondary      | #5A5F66      | Supporting copy                         |
| --accent-primary      | #B71422      | Bun-red (mascot mouth, CTAs)            |
| --accent-pink         | #FF6164      | Bun's tongue, interactive highlights    |
| --accent-blush        | #FEBBD0      | Mascot cheeks, soft accents             |
| --border-subtle       | #E8D9C3      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: system-ui, -apple-system, 'Segoe UI', sans-serif (Bun uses native platform fonts)
- Body: Same system stack
- Mono: 'Menlo', 'Monaco', 'Courier New' — code block mono; also platform default

**Hierarchy**
| Level | Font      | Size    | Line-height | Weight | Tracking  |
| ----- | --------- | ------- | ----------- | ------ | --------- |
| H1    | system-ui | 56–80px | 1.1         | 700    | -0.02em   |
| H2    | system-ui | 32–40px | 1.15        | 700    | -0.015em  |
| H3    | system-ui | 20–22px | 1.3         | 600    | -0.01em   |
| Body  | system-ui | 16–18px | 1.55        | 400    | normal    |
| Mono  | Menlo     | 13–14px | 1.55        | 400    | normal    |

## 4. Component Stylings
- **Primary button**: 40px height, 8px radius, 10/18px padding, system 600, red (#B71422) fill, white text. Hover darkens 8%.
- **Secondary button**: Same dimensions, transparent fill, 1px #B71422 border, red text.
- **Install card**: Full-width, #1B1F23 fill, 8px radius, 16/20px padding, Menlo 14px white text. Showing `curl -fsSL https://bun.sh/install | bash`. Copy button top-right in warm peach.
- **Card**: #FBF0DF fill, 12px radius, 1px #E8D9C3 border, soft `0 2px 12px rgba(27,31,35,0.04)` shadow, 20–24px padding.
- **Benchmark table row (Bun)**: #F6DECE fill with 1px #B71422 left-border (4px wide), winning time in bold.
- **Navigation**: 60px height, sticky, cream backdrop blur. Mascot icon left, red "Install Bun" CTA right.

## 5. Layout Principles
- Grid: 1200px max container, 12 columns, 24px gutter.
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96).
- Whitespace philosophy: generous-warm. The mascot gets room to breathe in the hero; benchmark tables pack tight.
- Section rhythm: 2-col hero (headline + install card left, mascot right) → "Four tools, one toolkit" feature quad → benchmark tables → feature comparison matrix → "Baked with ❤️ in SF" footer.

## 6. Depth & Elevation
Soft-shadow on cream:
- L0: page (#FBF0DF)
- L1: card `0 2px 12px rgba(27,31,35,0.04)` + 1px border
- L2: hovered card `0 8px 24px rgba(27,31,35,0.08)`
- L3: modal `0 24px 48px rgba(27,31,35,0.16)` + scrim
No gradients, no glows — Bun's depth is soft-shadow warmth.

## 7. Do's and Don'ts
**Do**
- Feature the Bun mascot in the hero — it IS the brand.
- Use system-ui font stack — platform-native is the voice, not web-safe elegance.
- Include benchmark tables with Bun's row highlighted in #F6DECE and a 4px red left-border.
- Use the exact peach-cream (#FBF0DF) — not generic off-white.
- Write copy with personality ("Baked with ❤️ in SF", "runs tests 3x faster").

**Don't**
- Don't use Inter or Geist — system-ui is Bun's choice and it matters.
- Don't darken the canvas — Bun lives in the warmth of peach-cream.
- Don't replace the mascot with abstract geometry — the bun is the emotional core.
- Don't use neon green or cyan accents — Bun's palette is warm-red.
- Don't sanitize the voice — Bun is opinionated on purpose.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280px.
- Touch targets: 40px minimum.
- Mobile nav: Drawer from right, #FBF0DF fill, stacked system-ui 600 16px links, red CTA pill at bottom.
- Content collapse: Hero stacks (headline top, mascot shrinks to 200px below); benchmark tables scroll horizontally; feature quad → 2x2 at 768px → 1-col at 640px.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Bun's**
> Background #FBF0DF. Two-column at 1024px+. Left 55%: H1 in system-ui
> 72px weight 700 line-height 1.1 color #1B1F23 tracking -0.02em
> "Develop, test, run, and bundle JavaScript & TypeScript projects
> — all with Bun." Subhead system 18px color #5A5F66 max-width
> 520px. Install card below: #1B1F23 fill, 8px radius, 16/20px
> padding, Menlo 14px white "$ curl -fsSL https://bun.sh/install |
> bash" with peach-tinted copy button. Right 45%: Bun mascot SVG
> (450x450px), chubby round body with pink cheeks (#FEBBD0), red
> mouth (#B71422), pink tongue (#FF6164).

**Build me a benchmark table like Bun's**
> Centered container, max-width 960px. Table with header row: system
> 14px 600 color #1B1F23. Body rows: system 15px 400, 14px vertical
> padding. Winning row (Bun): #F6DECE fill, 4px solid #B71422 left-
> border inset, row time in bold. Loser rows: white fill, normal
> weight. Company logo 20px left of name. Alternating row backgrounds
> not used — only the Bun row is highlighted.

**Build me a Bun feature quad card**
> 2x2 grid at 768px+, 1-col at 640px, 24px gap. Each card: #FBF0DF
> fill, 12px radius, 1px #E8D9C3 border, 24px padding, soft shadow.
> Top: 48px icon in warm red (#B71422). Title in system 22px 600.
> Body system 15px color #5A5F66. Bottom: text link "Learn more →"
> in red. Four cards labeled Runtime, Package Manager, Test Runner,
> Bundler.
