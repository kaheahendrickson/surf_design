# Tideline

A design language and prototype for surf apps — forecasts, spot discovery,
and session logging. Ocean-inspired, data-dense, built for outdoor legibility.

## Files

- `index.html` — design language overview (principles, palette, type, components)
- `app.html` — interactive prototype of a surf forecast app
- `tokens.css` — design tokens (color, type, spacing, radius, elevation, motion)
- `styles.css` — component library (cards, buttons, badges, tide chart, compass, timeline)

## Getting started

Open `index.html` in a browser — no build step required. Fonts load from
Google Fonts (Fraunces, Inter, JetBrains Mono). Toggle dawn-patrol (dark)
mode from the nav bar in `app.html`.

## Principles

1. **Data is the hero** — numerics in display type, chrome recedes.
2. **Legible in the sun** — high-contrast neutrals, weight 500+ for UI.
3. **Atmosphere over ornament** — color drawn from sea and sky at specific hours.
4. **Honest about uncertainty** — ranges and freshness shown, not hidden.

## Palette

Sea (Abyss → Shallow) for structure. Shore (Foam, Sand, Driftwood) for
warmth. Signals (Coral, Kelp, Amber, Storm) for status — firing / good /
fair / poor.

## Type

- **Fraunces** — serif display for metrics and headings (editorial, almanac-like)
- **Inter** — UI and body (high legibility at small sizes)
- **JetBrains Mono** — tabular data where columns need to align
