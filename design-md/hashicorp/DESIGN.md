# HashiCorp — DESIGN.md

**URL:** https://hashicorp.com
**Category:** Infrastructure & Observability
**Tagline:** The Infrastructure Cloud
**Last extracted:** 2026-04-23

## 1. Visual Theme & Atmosphere
Corporate multi-product enterprise. HashiCorp's site reads like an
infrastructure vendor that signs eight-figure contracts — disciplined
white-and-black canvas, product-specific accent colors (Terraform purple,
Vault yellow, Consul pink, Nomad mint, Boundary red), and large
architectural illustrations showing cloud-to-on-prem topologies. The
mood is "institutional trust": icons lean geometric, layouts lean
tabular, and every product card carries its own identifying accent
stripe. Where indie dev-tool sites perform warmth, HashiCorp performs
rigor. Voice is professional-authoritative ("Do cloud right").

## 2. Color Palette & Roles
| Token name            | Hex          | Role                                    |
| --------------------- | ------------ | --------------------------------------- |
| --surface-primary     | #FFFFFF      | Page background                         |
| --surface-secondary   | #F8F8F9      | Secondary light sections                |
| --surface-dark        | #0A0A0A      | Dark hero / footer                      |
| --surface-elevated    | #FFFFFF      | Card (day)                              |
| --text-primary        | #0A0A0A      | Body text (day)                         |
| --text-secondary      | #6E6E76      | Supporting copy                         |
| --text-on-dark        | #FFFFFF      | Text on dark                            |
| --brand-terraform     | #7B42BC      | Terraform purple                        |
| --brand-vault         | #FFCC2F      | Vault yellow                            |
| --brand-consul        | #E03875      | Consul pink                             |
| --brand-nomad         | #60DEA9      | Nomad mint                              |
| --brand-boundary      | #F24C53      | Boundary red                            |
| --border-subtle       | #EAEAEC      | Dividers, card borders                  |

## 3. Typography Rules
**Font families**
- Display / Headings: HashiCorp Sans or Inter — self-host
- Body: HashiCorp Sans or Inter — next/font/google
- Mono: JetBrains Mono — for Terraform HCL, CLI outputs

**Hierarchy**
| Level | Font          | Size    | Line-height | Weight | Tracking  |
| ----- | ------------- | ------- | ----------- | ------ | --------- |
| H1    | HashiCorp Sans| 48–72px | 1.1         | 700    | -0.02em   |
| H2    | HashiCorp Sans| 32–40px | 1.15        | 700    | -0.015em  |
| H3    | HashiCorp Sans| 20–24px | 1.3         | 600    | -0.01em   |
| Body  | HashiCorp Sans| 16–18px | 1.55        | 400    | normal    |
| Mono  | JetBrains Mono| 13–14px | 1.5         | 500    | normal    |

## 4. Component Stylings
- **Primary button**: 40px height, 4px radius (sharp), 0/20px padding, HashiCorp Sans 600, black (#0A0A0A) fill, white text. Hover: white fill, black text, 1px black border.
- **Secondary button**: Same dimensions, white fill, 1px #EAEAEC border, dark text.
- **Product card (Terraform example)**: White fill, 6px radius, 1px #EAEAEC border, 4px top border in product color (e.g., #7B42BC for Terraform), 24px padding. Product icon 32px top-left with matching tint.
- **Icon system**: Geometric 24px SVG icons — layers, shields, cloud, zap. Line-weight 1.5, matching product accent on hover.
- **Architecture diagram**: SVG multi-tier diagram with cloud-provider logos, HashiCorp product logos in their brand colors, dashed connection lines.
- **Navigation**: 72px height, sticky, white backdrop blur. Multi-column mega-menu grouped by solution (ILM/SLM). Logo left, "Try Cloud" CTA right.

## 5. Layout Principles
- Grid: 1280px max container, 12 columns, 24px gutter.
- Spacing scale: 8px base (8, 16, 24, 32, 48, 64, 96, 128).
- Whitespace philosophy: structured-enterprise. Dense information packed into disciplined grids; hero is big but not decorative.
- Section rhythm: hero with architecture render → product category tabs (ILM / SLM) → per-product card grids with accent stripes → customer case studies → compliance badges → CTA.

## 6. Depth & Elevation
Flat + accent stripes:
- L0: page (#FFFFFF)
- L1: card (1px #EAEAEC border + 4px colored top border per product)
- L2: hovered card (`0 4px 16px rgba(10,10,10,0.06)` + border deepens)
- L3: modal `0 24px 48px rgba(10,10,10,0.16)` + scrim
Product accent stripes (4px colored top-border) are the primary identity system — they let a Terraform card look different from a Vault card without different layout.

## 7. Do's and Don'ts
**Do**
- Use each product's official accent color — Terraform purple, Vault yellow, Consul pink, etc.
- Include a 4px colored top-stripe on every product card to identify it.
- Render architecture diagrams with real cloud provider logos (AWS, Azure, GCP).
- Use sharp 4–6px radius — enterprise ≠ rounded 16px cards.
- Keep copy professional-authoritative; avoid slang or emoji.

**Don't**
- Don't use one accent color for the whole site — the multi-product palette is the system.
- Don't soften the canvas from pure white; HashiCorp is day-first.
- Don't use playful illustrations — architecture diagrams are the visual language.
- Don't hide product accents behind polish; the stripes are functional navigation.
- Don't use gradients; HashiCorp's depth is flat-with-border.

## 8. Responsive Behavior
- Breakpoints: 640, 768, 1024, 1280, 1440px.
- Touch targets: 40px minimum.
- Mobile nav: Drawer from right, white fill, stacked HashiCorp Sans 600 16px links, black CTA pill at bottom.
- Content collapse: Architecture diagrams scale down with reduced detail (fewer labels); product card grid 4-col → 2-col → 1-col; mega-menu collapses to accordion.

## 9. Agent Prompt Guide

**Build me a hero section that looks like HashiCorp's**
> Background #0A0A0A (or #FFF for day). Two-column at 1024px+. Left
> 50%: H1 HashiCorp Sans 64px weight 700 line-height 1.1 color
> #FFFFFF tracking -0.02em "The Infrastructure Cloud". Subhead
> HashiCorp Sans 18px color rgba(255,255,255,0.7) max-width 520px.
> Primary CTA: white fill, black text, 40px 4px radius "Try Cloud".
> Secondary: 1px white border ghost "Contact sales". Right 50%: an
> architecture diagram SVG — cloud provider logos (AWS, Azure, GCP)
> connected to HashiCorp product logos (Terraform purple, Vault
> yellow, Consul pink) via dashed 1.5px lines.

**Build me a product card grid with accent stripes**
> 4-column grid at 1280px, 24px gap. Each card: white fill, 6px
> radius, 1px #EAEAEC border, 4px solid top-border in product color
> (#7B42BC Terraform / #FFCC2F Vault / #E03875 Consul / #60DEA9
> Nomad). 24px padding. 32px product icon top-left tinted with
> matching color. Product name HashiCorp Sans 20px 700. Tagline
> 15px color #6E6E76. "Learn more →" link at bottom in matching
> product color.

**Build me a HashiCorp architecture diagram band**
> Full-width section, #F8F8F9 fill, 96px vertical padding. Centered
> SVG diagram, max 960px wide. Cloud provider 48px logos (AWS
> orange, Azure blue, GCP multi-color) arranged top. Middle layer:
> HashiCorp product logos 40px in their brand colors. Bottom:
> services layer with 32px icons. Connecting lines 1.5px dashed
> #0A0A0A at 30% opacity.
