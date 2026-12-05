# TermRadar design system

Clean, neutral working tool. **Color is reserved for workload heat**; everything else is zinc neutrals and ink.

## Tokens (see `css/styles.css` `:root`)
| Role | Light | Dark |
|---|---|---|
| Ground `--bg` | `#fafafa` | `#0e0e10` |
| Panel `--surface` | `#ffffff` | `#151517` |
| Inset `--surface-2` | `#f4f4f5` | `#1c1c1f` |
| Hairline `--line` / `--line-strong` | `#e4e4e7` / `#d4d4d8` | `#27272a` / `#3a3a3f` |
| Text `--ink` / `--ink-2` / `--ink-3` | `#18181b` / `#52525b` / `#6b6b74` | `#f4f4f5` / `#b4b4bb` / `#8e8e97` |
| Heat `--h0`…`--h4` | `#f0f0f2` `#fdecc6` `#f8c777` `#ee8a4a` `#c93a22` | `#1f1f23` `#46301a` `#85521c` `#b55f27` `#e2492e` |
| Hot text `--hot-ink` | `#b42f19` | `#ff7a5c` |

- **Heat** is a single sequential scale (empty → pale amber → red). Use it only for workload, collisions, and "heaviest" callouts. Break weeks use a diagonal hatch of `--h0`/`--line-strong`.
- **Course identity** uses small muted, cool dots (`COLORS` in `js/app.js`), never fills, so they don't compete with heat.
- **Grading breakdowns** are drawn in ink tints (100% → 9%), not hues.
- Status: `--good` (green) for verified/on-track, `--ai` (violet) only for the "ai" source badge.

## Type
Geist (self-hosted variable font, `assets/fonts/`), weights 400/500/600. Tabular numerals on all dates, weights and counts.
Scale: hero 54px/-0.035em, section 24px, panel titles 15px, body 14px, meta 12.5px.

## Shape & depth
Panels: 1px hairline, 10px radius, no shadow (the intake panel and popovers get a soft offset shadow). Controls 7px radius, 34px tall (28 small, 40 large). Heat cells 4px radius, 3px gaps.
Buttons: primary = ink fill; secondary = surface with `--line-strong` border; quiet = text only.

## Icons
Inline SVG sprite in `index.html` (`#i-*`), 24-grid, 1.75 stroke, round caps. Use `ic('name')` in JS. No emoji or unicode glyph icons.

## Motion
One moment: heat cells sweep in left to right (`--col`/`--row` stagger, expo ease-out) on first render and on the landing preview. Everything else is 150–200ms state transitions. `prefers-reduced-motion` disables all of it.
