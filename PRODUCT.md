# Product

## Register

product

## Users

Yerevan locals aged 20 to 40, on a phone, usually late (23:00), often walking or in a taxi. Visitors searching "best doner Yerevan". Both want to order in under 90 seconds: pick a doner, confirm the address, pay, watch it arrive. Repeat customers reorder from history and chase the free-delivery threshold.

## Product Purpose

FIRECRAFT is a fire-cooked doner restaurant in Kentron, Yerevan (open 11:00 to 02:00, 25-minute delivery across Kentron). This is its ordering app: browse the menu, build a doner off the spit, set a delivery address on a map, pay, track the rider live, reorder from history. Success is a completed order with as few taps as possible, and a customer who believes this is not another shawarma counter.

Two surfaces live in this folder:
- `firecraft.html`: the launch site (brand register, already built).
- `firecraft-app.html`: the mobile web ordering app (this register). `firecraft-app-screens.html` is the native-app concept board (four iOS screens).

## Brand Personality

Plain, confident, specific. Numbers over adjectives. Never "delicious", "experience", or "journey". Active voice, sentence case in UI, no exclamation marks. Three words: charcoal, exact, unhurried. Emotional goal: hunger plus trust. The mono face is the kitchen-ticket voice: every price, time, temperature and label lives in it.

## Anti-references

- Generic food-delivery template (Glovo / Wolt card soup, rainbow category icons, emoji, stock burger photos).
- Generic restaurant landing page. If a section could be any restaurant, it fails.
- Stock photography of any kind. All imagery is generated in-browser.
- Marketing buzzwords, exclamation marks, "delicious", "experience".
- Centred hero blobs, gradient text, glass cards as default decoration, giant rounded corners.

## Design Principles

1. Order in 90 seconds: every screen has one primary action, reachable with a thumb.
2. Kitchen-ticket precision: numbers, times, prices and states are exact, monospaced, and never vague.
3. Coal light, not neon: warmth comes from ember accents and generated art on a near-black ground, never from saturated backgrounds.
4. State is visible: cart, delivery threshold, order stage and rider position are always readable without opening anything.
5. Nothing that could not be FIRECRAFT: remove the logo and the app is still recognisable.

## Accessibility & Inclusion

WCAG 2.2 AA. Visible focus rings, focus trapped in sheets and restored on close, Escape closes overlays, body scroll locks. Body contrast >= 4.5:1, touch targets >= 44px. `prefers-reduced-motion` honoured on every animation (crossfade or instant). Three languages (hy / ru / en) from one string table; Armenian display face swap. Works with JavaScript disabled for reading; the map degrades to a static grid when tiles are unavailable.
