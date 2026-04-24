# {{Company}} — DESIGN.md

**URL:** {{url}}
**Category:** {{category}}
**Tagline:** {{one-line positioning}}
**Last extracted:** {{YYYY-MM-DD}}

## 1. Visual Theme & Atmosphere
3-5 sentences capturing mood, density, design philosophy. Describe what kind of
room this site feels like. What emotions does it evoke? Is it confident, warm,
clinical, playful? What metaphor would you apply?

## 2. Color Palette & Roles
| Token name            | Hex        | Role                                    |
| --------------------- | ---------- | --------------------------------------- |
| --surface-primary     | #...       | Main page background                    |
| --surface-secondary   | #...       | Cards, elevated surfaces                |
| --text-primary        | #...       | Body text                               |
| --text-secondary      | #...       | Supporting text                         |
| --accent-primary      | #...       | CTAs, active links                      |
| --accent-secondary    | #...       | Hover states, accents                   |
| --border-subtle       | #...       | Dividers, card borders                  |
| --success / --warn / --danger | #... | Status colors (only if used)           |

Minimum 6 rows, maximum 12 rows. Use semantic names, not slate-900.

## 3. Typography Rules
**Font families**
- Display / Headings: {{font}} — source ({{next/font/google}} or self-host)
- Body: {{font}}
- Mono (if used): {{font}}

**Hierarchy**
| Level | Font    | Size  | Line-height | Weight | Tracking  |
| ----- | ------- | ----- | ----------- | ------ | --------- |
| H1    | {{}}    | {{}}  | {{}}        | {{}}   | {{}}      |
| H2    | {{}}    | {{}}  | {{}}        | {{}}   | {{}}      |
| H3    | {{}}    | {{}}  | {{}}        | {{}}   | {{}}      |
| Body  | {{}}    | {{}}  | {{}}        | {{}}   | {{}}      |
| Small | {{}}    | {{}}  | {{}}        | {{}}   | {{}}      |

## 4. Component Stylings
**Primary button**: height, radius, padding, weight, color-on-hover.
**Secondary button**: same schema.
**Card**: background, border, radius, shadow, padding.
**Input**: height, radius, border, focus-ring color.
**Navigation**: structure, height, sticky behavior.
Bullet each; 6-8 bullets total.

## 5. Layout Principles
- Grid: {{container max-width}}, {{column count}}, {{gutter}}.
- Spacing scale: {{base unit}}, how it increments.
- Whitespace philosophy: dense / airy / dramatic.
- Section rhythm: how sections are separated (color change, divider, gap).

## 6. Depth & Elevation
Shadow system (3-5 tiers), surface hierarchy (background → card → elevated
card → modal), elevation philosophy (does the site use shadow at all, or
border-only?).

## 7. Do's and Don'ts
**Do**: 4-6 concrete rules that characterize this site's design discipline.
**Don't**: 4-6 anti-patterns this site actively avoids.

## 8. Responsive Behavior
- Breakpoints: {{specific px values if detectable}}
- Touch targets: {{minimum px}}
- Mobile nav pattern: {{sheet, drawer, menu, etc.}}
- Content collapse strategy: columns → rows, or content hides.

## 9. Agent Prompt Guide
Quick reference an AI agent can lift directly:

**Build me a section that looks like {{Company}}'s hero**
> Use {{surface-primary}} as the background. H1 in {{display-font}} at
> {{size}}, line-height {{lh}}. Subhead in {{body-font}} at {{size}}.
> Primary CTA: {{button-spec}}. No imagery in the hero — {{if applicable}}.
> Add {{any signature motif like mesh gradient, code snippet, etc.}}.

Include 2-3 such prompts covering hero, feature section, and CTA.
