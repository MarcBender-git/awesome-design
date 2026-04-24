# Modal — DESIGN.md

**URL:** https://modal.com
**Category:** Infrastructure & Observability
**Tagline:** AI infrastructure that developers love
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Python-first serverless, neon-lime mark. Modal's site is refreshingly
light where most infra is dark — a white canvas anchored by their
angular gradient M-logo (#62DE61 → #09AF58) and sparing use of bright
green (#62DE61) on CTAs. Copy leans deeply technical-playful: "just
Python", "no YAML", "sub-second cold starts". Hero layouts split text
left / logo-render right, and case studies appear as developer-tweet
carousels emphasizing DX. The mood is "serious compute, light
marketing" — no gradients, no skeuomorphic cloud imagery, just clean
type and a signature logo mark. Voice is engineer-to-engineer, never
marketerese.

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FFFFFF      | Page background (day)                   |
| --surface-secondary   | #FAFAFA      | Secondary light sections                |
| --surface-tint        | #DDFFDC      | Very light green highlight band         |
| --surface-dark        | #0A0A0A      | Dark mode / code blocks                 |
| --text-primary        | #0A0A0A      | Body text (day)                         |
| --text-secondary      | #5A5A5A      | Supporting copy                         |
| --text-on-dark        | #FFFFFF      | Text on dark                            |
| --accent-primary      | #62DE61      | Signature Modal bright green            |
| --accent-deep         | #09AF58      | Gradient stop deep-green                |
| --accent-medium       | #80EE64      | Gradient stop medium                    |
| --accent-soft         | #BFF9B4      | Soft-highlight tint                     |
| --border-subtle       | #E8E8E8      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: Inter or Neue Haas Grotesk — self-host
- Body: Inter — next/font/google
- Mono: JetBrains Mono or SF Mono — critical for Python snippets

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking  |
| ----- | ------------- | ------- | ----------- | ------ | --------- |
| H1    | Inter         | 52–76px | 1.05        | 700    | -0.025em  |
| H2    | Inter         | 32–42px | 1.15        | 700    | -0.02em   |
| H3    | Inter         | 20–24px | 1.3         | 600    | -0.015em  |
| Body  | Inter         | 16–18px | 1.55        | 400    | normal    |
| Mono  | JetBrains Mono| 13–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 40px height, 6px radius, 10/20px padding, Inter 600, green (#62DE61) fill, #0A0A0A text. Hover deepens to #09AF58.
- **Secondary button**: Same dimensions, white fill, 1px #0A0A0A border, dark text.
- **Card**: White fill, 10px radius, 1px #E8E8E8 border, zero shadow, 24px padding. Hover: border deepens to #9A9A9A.
- **M-logo (hero)**: 400px SVG angular M-shape with `linear-gradient(135deg, #80EE64, #62DE61, #09AF58)` fill. Rotates subtly on cursor proximity (max 8° rotate-Y).
- **Python code block**: #0A0A0A fill, 8px radius, 20/24px padding, JetBrains Mono 13px color #FFFFFF with syntax highlighting — keywords #62DE61, strings #BFF9B4, decorators (`@app.function`) emphasized in bright green. Copy button top-right.
- **Developer-tweet card**: White fill, 10px radius, 1px #E8E8E8 border, 20px padding. Avatar 40px circle top-left, handle + date Inter 13px color #5A5A5A, body Inter 15px color #0A0A0A, "posted on X" footer.
- **Navigation**: 56px height, sticky, transparent white backdrop blur. Green "Start for free" pill CTA right.

## 5. Layout Principles
- Grid: 1200px max container, 12 columns, 24px gutter.
- Spacing scale: 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: aggressive-light. White space is the primary decoration; every section breathes.
- Section rhythm: text+logo hero → Python decorator code example → 3-col feature card strip (GPUs / Cold starts / Autoscaling) → developer-tweet carousel → customer logos → pricing band → CTA.

## 6. Depth & Elevation
Flat-white ladder:
- L0: page (#FFFFFF)
- L1: card (1px #E8E8E8 border, zero shadow)
- L2: hovered card (border deepens to #9A9A9A, no glow)
- L3: modal `0 24px 48px rgba(10,10,10,0.12)` + scrim
Modal refuses shadows and glows — borders alone carry the depth. The only "glow" exists inside the M-logo gradient.

## 7. Do's and Don'ts
**Do**
- Use the Modal M-mark as hero art — angular, multi-stop green gradient (#80EE64 / #62DE61 / #09AF58).
- Include real Python decorator code (`@app.function`) in the hero or near-hero.
- Feature developer-tweet carousels for social proof — Modal leans heavily on DX testimonials.
- Keep the canvas aggressively white; #FAFAFA is already a secondary.
- Use the lime-green #DDFFDC as a soft highlight band under a single headline ("just Python").

**Don't**
- Don't use dark canvas as default; Modal is day-first.
- Don't add gradient backgrounds behind content; gradients live only inside the logo.
- Don't soften the bright green to a pastel; #62DE61 is the exact signature.
- Don't use YAML or cloud-vendor imagery — Modal's whole positioning is against both.
- Don't use marketing-speak ("empower", "unlock"); engineer-direct is the voice.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280px.
- Touch targets: 40px minimum.
- Mobile nav: Drawer from right, white fill, stacked Inter 600 16px links, green CTA pill at bottom.
- Content collapse: Hero stacks (text top, M-logo below at 280px); tweet carousel becomes horizontal scroll; 3-col feature strip → 1-col at 640px.

## 9. Agent Prompt Guide

**Build me a hero section that looks like Modal's**
> Background #FFFFFF. Two-column at 1024px+. Left 55%: H1 Inter
> 68px weight 700 line-height 1.05 color #0A0A0A tracking -0.025em
> "AI infrastructure that developers love". Subhead Inter 18px
> color #5A5A5A max-width 480px "Run serverless Python functions
> in the cloud — just add an @app.function decorator." Primary CTA:
> green (#62DE61) fill, #0A0A0A text, 40px 6px radius "Start for
> free". Secondary ghost "Read the docs". Right 45%: the Modal
> M-mark at 400px SVG with `linear-gradient(135deg, #80EE64
> #62DE61, #09AF58)` fill, subtle on-cursor-proximity rotate up to
> 8°.

**Build me a Modal Python code block**
> Full-width card, #0A0A0A fill, 8px radius, 24px padding. Top-row
> label "main.py" Inter 13px color rgba(255,255,255,0.5), ghost
> copy button top-right. Main content JetBrains Mono 13px white
> with syntax highlighting — keywords and decorators in green
> (#62DE61), strings soft-green (#BFF9B4), comments muted gray.
> Sample: `@app.function(gpu="A100")` + def body. 8-10 lines max.

**Build me a developer-tweet carousel card**
> Card: white fill, 10px radius, 1px #E8E8E8 border, 20px padding,
> 380px wide. Top row: 40px circular avatar + handle + date Inter
> 13px color #5A5A5A. Quote body Inter 15px color #0A0A0A, 3-4
> lines. Bottom row: tiny "X" logo + "posted on X" Inter 12px color
> #5A5A5A. Hover: border deepens to #9A9A9A.
