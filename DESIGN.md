# Design System: FIRECRAFT

## Visual Theme & Atmosphere

Dark. A charcoal wall at 620°C seen from a Yerevan street at 23:00: near-black soot ground, one ember accent, ash-white text, tuff-stone rose for Armenian lines. Light comes from the fire (radial ember glows), never from a bright surface. Product surfaces are matte, one step lighter than the ground; glass and blur only where content genuinely scrolls beneath (sticky header, bottom bar).

## Color Palette & Roles

Locked brand: charcoal `#4C5257`, ember `#F0832F`.

| Token | Value | Role |
|---|---|---|
| `--soot` | `#101214` | app ground |
| `--void` | `#08090A` | page ground behind the app column, overlays' scrim base |
| `--char` | `#191C1F` | raised surface (cards, sheets, chips) |
| `--char-2` | `#17191C` | sheet / drawer surface |
| `--slate` | `#4C5257` | brand charcoal, disabled ink, dividers on brand marks |
| `--ash` | `#8A9196` | secondary ink on dark |
| `--ember` | `#F0832F` | primary action, selection, live state, prices in cards |
| `--ember-hot` | `#FFB761` | totals, emphasised prices, hover of ember |
| `--coal` | `#C1360F` | deep heat, "very hot" badges, gradients' dark stop |
| `--stone` | `#EFE8E0` | primary ink |
| `--tuff` | `#D8A48F` | Armenian display lines |
| `--ink-on-ember` | `#17110B` | text on ember buttons |
| `--line` | `rgba(255,255,255,.08)` | hairlines on dark |
| `--line-ember` | `rgba(240,131,47,.35)` | selected outlines |

Semantic: success = ember (the fire is the good state), warning = `--ember-hot`, error = `#FF6B57`, info = `--ash`.

## Typography

- Display: Big Shoulders Display 900 (700 for sub-heads). Uppercase, line-height .86 to .95, letter-spacing -.01em. Used for section titles, sheet titles, totals. Never in buttons or labels.
- Body: Manrope 400 / 600 / 700. 13 to 15px in the app; 16px+ prose on the site.
- Mono: Space Mono 400 / 700. Every price, time, temperature, order number, kicker and button label. Tracking .12 to .2em on uppercase labels, 9 to 12px.
- Armenian: Noto Sans Armenian 500 / 700 (display lines in `--tuff`), swapped in as the display face when `lang=hy` where Big Shoulders lacks glyphs.

Scale (app): 9 / 10 / 11 / 12.5 / 13.5 / 14.5 / 17 / 22 / 26 / 29 / 31 / 33 / 42 px.

## Components

- Buttons: pill (radius = height/2) or 16px radius for full-width primaries. Primary = ember fill, ink-on-ember mono uppercase label. Secondary = 1px `--line` outline, stone text. Press = scale(.96). Height 44 to 58px. Ghost icon buttons are 32 to 42px circles.
- Chips: 38px pill, `--char` fill, `--line` border; selected = ember fill with ink-on-ember text.
- Cards: `--char` fill, 1px `--line`, radius 16 to 20px, no drop shadow. Hover lifts 3px only on pointer devices.
- Steppers: pill container, two 24px round buttons, mono quantity.
- Sheets / drawers: `--char-2`, top radius 30px, drag handle 44x4, sticky footer with the primary action, scrim `rgba(6,7,8,.72)`. Sheet and scrim share `cubic-bezier(.16,1,.3,1)`.
- Progress: 8px track `rgba(239,232,224,.10)`, fill gradient coal → ember → ember-hot.
- Maps: Leaflet + OSM tiles, filtered `grayscale(1) invert(1) brightness(.82) contrast(1.06)`; ember pin; fallback 34px grid.
- Generated art: every food image is painted in-canvas from a seeded PRNG (coal bed, layered stack, ember glow, grain). No photographs.

## Layout & Spacing

App column max-width 480px, centred on `--void` with hairline sides. Horizontal padding 18px. Vertical rhythm 12 / 16 / 22 / 32px. Sticky header collapses (logo 34 → 26px, stories rail hides) on scroll. Fixed bottom tab bar (4 tabs) with a floating cart bar 98px above it. Section headers are sticky under the collapsed header.

## Motion

Entrances ease-out `cubic-bezier(.16,1,.3,1)`; UI 180 to 320ms; hover 100 to 150ms; hard ceiling 1s. Only transform and opacity animate (plus height/opacity on the collapsing header, which is the one layout exception). Press feedback scale(.96). Stagger 30 to 50ms. The wheel spins 3.4s on `cubic-bezier(.15,.9,.1,1)`, the single long easing. `prefers-reduced-motion`: crossfades, no floating, no pulse, wheel jumps to result.

## Z-index scale

`--z-sticky: 40` header, `--z-bar: 44` tabs, `--z-cart: 45`, `--z-drawer: 60`, `--z-upsell: 65`, `--z-story: 70`, `--z-wheel: 75`, `--z-toast: 80`.
