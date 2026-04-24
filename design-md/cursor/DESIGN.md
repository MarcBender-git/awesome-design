# Cursor — DESIGN.md

**URL:** https://cursor.com
**Category:** Developer Tools
**Tagline:** Built to make you extraordinarily productive
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
IDE-native, built-in-the-editor aesthetic. Cursor's site is essentially a
product screenshot with a thin marketing layer on top: near-black canvas
that matches the editor's theme, actual React code samples syntax-
highlighted in situ, and UI previews that look lifted straight from the
product. The feeling is "we are the product" — the homepage isn't selling
a vision, it's showing the artifact. Sharp, technical, confident.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #0E0E0F      | Deep editor-dark background             |
| --surface-secondary   | #151517      | Secondary dark sections                 |
| --surface-elevated    | #1C1C1F      | Cards, code panels                      |
| --surface-light       | #FFFFFF      | Light content sections (docs, pricing)  |
| --text-primary        | #F2F2F3      | Body text on dark                       |
| --text-secondary      | #8F8F96      | Supporting copy                         |
| --text-on-light       | #0E0E0F      | Text on light surfaces                  |
| --accent-primary      | #4B8EFF      | Editor-blue for cursors, selections     |
| --accent-syntax-key   | #C586C0      | Syntax: keywords (purple)               |
| --accent-syntax-str   | #CE9178      | Syntax: strings (salmon)                |
| --accent-syntax-fn    | #DCDCAA      | Syntax: functions (amber)               |
| --border-subtle       | #2A2A2E      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: GT Planar or Söhne — self-host, modern editorial sans
- Body: Inter or Söhne — next/font/google
- Mono: Geist Mono or JetBrains Mono — for code samples (critical)

**Hierarchy**
| Level | Font        | Size    | Line-height | Weight | Tracking  |
| ----- | ----------- | ------- | ----------- | ------ | --------- |
| H1    | GT Planar   | 64–88px | 1.0         | 500    | -0.03em   |
| H2    | GT Planar   | 40–52px | 1.1         | 500    | -0.02em   |
| H3    | GT Planar   | 20–24px | 1.3         | 500    | -0.01em   |
| Body  | Inter       | 16–18px | 1.55        | 400    | normal    |
| Mono  | Geist Mono  | 13–14px | 1.55        | 400    | normal    |

## 4. Component Stylings
- **Primary button**: 40px height, 8px radius, 10/20px padding, GT Planar 500, white fill, black text. Hover drops opacity to 0.9. Occasionally the reverse — black fill white text — depending on surface.
- **Secondary button**: Same dimensions, transparent fill, 1px rgba(255,255,255,0.15) border on dark, white text.
- **Card**: #1C1C1F fill, 12px radius, 1px #2A2A2E border, zero shadow, 24px padding.
- **Editor preview pane**: Authentic code editor UI — dark panel, syntax colors (purple/salmon/amber), file tabs on top, line numbers in mono 12px #5A5A5A.
- **Install command**: `curl https://cursor.com/install -fsS | bash` in Geist Mono 14px inside a dark block with copy icon.
- **Navigation**: 56px height, sticky, near-black with backdrop blur, 1px bottom border on scroll. Logo + slim nav + "Download" CTA right.

## 5. Layout Principles
- Grid: 1400px max container, 12 columns, 24px gutter.
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: focused-dense. Code previews pack tight with authentic density; marketing copy stays brief.
- Section rhythm: editor-preview hero → feature cards (3-col) → IDE screenshot with callouts → code sample block → pricing → CTA. Every other section is a different kind of product screenshot.

## 6. Depth & Elevation
Border-first with subtle lift:
- L0: page (#0E0E0F)
- L1: card #1C1C1F with 1px #2A2A2E border
- L2: elevated panel — adds a subtle `0 4px 24px rgba(0,0,0,0.4)` on hover or active state
- L3: modal `0 24px 64px rgba(0,0,0,0.6)` + rgba(0,0,0,0.6) scrim
The editor-dark surface itself creates depth via its authenticity.

## 7. Do's and Don'ts
**Do**
- Match the site's dark mode exactly to the product's editor theme.
- Show real code samples (TypeScript, React) with accurate syntax highlighting.
- Use Geist Mono (or JetBrains Mono) for every code block.
- Include CLI install commands and editor screenshots — show the artifact.
- Keep button radius modest (6–8px); never pill.

**Don't**
- Don't fake the code previews — use real, runnable code.
- Don't introduce colored gradients; the only color comes from syntax highlighting.
- Don't use serif fonts; modern geometric sans only.
- Don't center editor screenshots — they read better left-aligned with real file chrome.
- Don't add "AI-looking" decoration (mesh gradients, glow effects); the code IS the brand.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1440px.
- Touch targets: 40px (dev audience tolerates tighter).
- Mobile nav: Dropdown from top, #0E0E0F fill, stacked links with white active indicator.
- Content collapse: Editor previews maintain aspect ratio but crop horizontally; 3-col feature grids stack to 1-col at 640px.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Cursor's**
> Background #0E0E0F. Container max-width 1400px, two-column at 1024px+.
> Left 45%: H1 in GT Planar or Söhne 80px weight 500 line-height 1.0
> color #F2F2F3 tracking -0.03em. Subhead in Inter 18px color #8F8F96
> max-width 480px. Below: primary CTA white fill black text 40px 8px
> radius "Download for macOS ⤓" + secondary ghost "Try mobile agent →".
> Right 55%: an editor preview panel — #1C1C1F fill 12px radius 1px
> #2A2A2E border, file tabs on top, syntax-highlighted React/TypeScript
> code inside, tiny blue cursor indicator blinking.

**Build me a feature grid like Cursor's**
> 3-column grid, #0E0E0F background, 24px gap. Each card: #1C1C1F fill,
> 12px radius, 1px #2A2A2E border, 24px padding. Icon top-left in a
> 40px rounded square with white SVG at 80% opacity. Title GT Planar
> 22px 500 color #F2F2F3. Body Inter 15px color #8F8F96. Optional: a
> small code snippet at card bottom in Geist Mono 12px with syntax
> highlighting, inside a #0E0E0F block with 6px radius.

**Build me an install-command block like Cursor's**
> Centered 640px container, #1C1C1F fill, 8px radius, 1px #2A2A2E
> border, 16px padding. Inside: Geist Mono 14px color #F2F2F3 showing
> `curl https://cursor.com/install -fsS | bash`. Small copy icon top-
> right (16px, #8F8F96, 100% on hover). Above the block: tiny mono
> label "INSTALL VIA SHELL" in Geist Mono 11px tracked 0.08em color
> #8F8F96.
