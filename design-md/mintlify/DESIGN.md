# Mintlify — DESIGN.md

**URL:** https://mintlify.com
**Category:** Developer Tools
**Tagline:** The intelligent knowledge platform — docs for humans and AI
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Fresh-clean, docs-first. Mintlify's site leans into its namesake: a crisp
white-and-mint palette that feels like a well-organized Notion page
crossbred with a Vercel landing. The mood is reassuring technical clarity —
"your docs will look like ours, and ours look great." Restrained animation,
big clear screenshots of docs pages, and a soft mint accent (#0D9373) that
shows up on CTAs, links, and occasional highlight chips.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FFFFFF      | Page background (day)                   |
| --surface-secondary   | #FAFBFB      | Secondary light sections                |
| --surface-mint-tint   | #F0FAF6      | Mint-tinted feature panels              |
| --surface-dark        | #0B0C0E      | Dark mode background                    |
| --surface-elevated    | #15161A      | Cards on dark                           |
| --text-primary        | #0B0C0E      | Body text (day)                         |
| --text-secondary      | #5A6170      | Supporting copy                         |
| --text-on-dark        | #F5F7F8      | Text on dark                            |
| --accent-primary      | #0D9373      | Signature Mintlify mint                 |
| --accent-hover        | #0B7E63      | Hover deeper mint                       |
| --border-subtle       | #E5E8EB      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Inter or GT Walsheim — next/font/google
- Body: Inter
- Mono: JetBrains Mono — for code samples in docs previews

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking  |
| ----- | ------------- | ------- | ----------- | ------ | --------- |
| H1    | Inter         | 52–68px | 1.1         | 700    | -0.02em   |
| H2    | Inter         | 32–40px | 1.15        | 700    | -0.015em  |
| H3    | Inter         | 20–24px | 1.3         | 600    | -0.01em   |
| Body  | Inter         | 16–18px | 1.6         | 400    | normal    |
| Mono  | JetBrains Mono| 13–14px | 1.55        | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 40px height, 8px radius, 10/18px padding, Inter 600, mint (#0D9373) fill, white text. Hover darkens to #0B7E63.
- **Secondary button**: Same dimensions, white fill, 1px #E5E8EB border, dark text.
- **Card**: White fill, 12px radius, 1px #E5E8EB border, subtle `0 1px 2px rgba(0,0,0,0.03)` shadow, 24–32px padding.
- **Docs preview pane**: Browser-chrome frame (URL bar + traffic-light dots) wrapping a real docs page screenshot. Left sidebar visible with nested navigation; content area with mint-colored callout boxes.
- **Callout (mint tint)**: 8px radius, #F0FAF6 fill, 1px #D1F0E4 border, 16px padding, small mint ✓ icon at start of text.
- **Navigation**: 60px height, sticky, white backdrop-blur on scroll, mint underline on active. "Open dashboard" CTA right.

## 5. Layout Principles
- Grid: 1280px max container, 12 columns, 24px gutter.
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96).
- Whitespace philosophy: documentation-airy. Sections have clear hierarchy with generous top-padding.
- Section rhythm: hero with docs preview → 3-col feature grid → dark mode preview band → testimonial carousel → compliance badges → CTA. Docs screenshots as primary visual evidence.

## 6. Depth & Elevation
Subtle shadow ladder, mint-tinted accents:
- L0: page (#FFFFFF)
- L1: card `0 1px 2px rgba(0,0,0,0.03)` + 1px border
- L2: docs preview pane `0 16px 48px rgba(11,12,14,0.08)` — the hero lift
- L3: modal `0 24px 48px rgba(11,12,14,0.15)` + scrim
Mint-tinted callouts replace shadow as the "call attention" signal.

## 7. Do's and Don'ts
**Do**
- Show a real docs preview in the hero — the product must be visible.
- Use mint (#0D9373) sparingly; it should feel like a fresh accent, not a brand bath.
- Include both day and night mode previews — Mintlify ships both.
- Use mint-tinted callout boxes to highlight important doc passages.
- Frame docs previews in a browser chrome — it sells "your docs will look like this."

**Don't**
- Don't oversaturate with mint — keep it under 10% of visible viewport.
- Don't use teal or emerald substitutes; the specific Mintlify mint is #0D9373.
- Don't crowd the hero — one docs screenshot, one headline, one CTA.
- Don't use a dark canvas by default; the product is light-first with dark-mode opt-in.
- Don't add cutesy emoji; Mintlify's tone is clean-professional.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280px.
- Touch targets: 40px minimum.
- Mobile nav: Drawer from right, white fill, stacked Inter 600 16px links, mint CTA pill at bottom.
- Content collapse: Docs preview scales proportionally; 3-col feature grid stacks to 1-col at 640px.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Mintlify's**
> White background. Two-column at 1024px+ (stacks at 768px). Left 45%:
> H1 in Inter 60px weight 700 line-height 1.1 color #0B0C0E tracking
> -0.02em. Subhead in Inter 18px color #5A6170 max-width 480px. Primary
> CTA: mint (#0D9373) fill white text 40px 8px radius "Start for free".
> Secondary: ghost "Talk to sales →". Right 55%: a docs-preview pane
> wrapped in browser chrome (gray URL bar + 3 traffic-light dots), 12px
> radius container with 1px #E5E8EB border and `0 16px 48px rgba(11,12,
> 14,0.08)` shadow. Inside: mock docs page with left sidebar + content
> showing a mint-tinted callout box.

**Build me a feature card grid like Mintlify's**
> 3-column grid at 1024px+, 1-col at 640px, 24px gap. Each card: white
> fill, 12px radius, 1px #E5E8EB border, 32px padding, soft shadow
> `0 1px 2px rgba(0,0,0,0.03)`. Icon top-left in 40px rounded-square,
> mint-tinted background (#F0FAF6), mint SVG inside. Title Inter 20px
> 600 color #0B0C0E. Body Inter 15px color #5A6170. Small "Learn more"
> link at bottom in mint text, no button chrome.

**Build me a mint callout like Mintlify's**
> Inline block, full-width of content column. 8px radius, #F0FAF6 fill,
> 1px #D1F0E4 border, 16px padding. First inline element: a 16px mint
> ✓ check icon. Text in Inter 15px color #0B0C0E with `<strong>`
> headers at weight 600. Used for "Tip:", "Note:", "Success:" inline
> messages inside docs previews.
