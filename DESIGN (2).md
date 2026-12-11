# Design

Calm, grown-up café site with a light fairy-tale touch ("Rozprávka" = fairy tale).

## Palette
| Token | Hex | Use |
|---|---|---|
| `--paper` | `#f6f0e5` | page background |
| `--paper2` | `#efe6d6` | menu section |
| `--card` | `#fbf8f2` | cards, menu page |
| `--ink` | `#2a211b` | text, dark bands, buttons |
| `--mute` | `#6f6256` | secondary text |
| `--wood` | `#7a5236` | accents, chapter numbers (the wooden tables) |
| `--sage` | `#5e6d50` | vegetarian / vegan tags |
| `--daisy` | `#e8b528` | stars, stamp, small highlights (the yellow daisies) |

Change them in the `:root` block at the top of `index.html`.

## Typography
- Headings: **Fraunces** (soft serif, italic for the storybook feel)
- Body: **Inter**

## Sections
1. Hero — typewriter "Once upon a morning…", live open/closed status with minutes left until 13:00 (Bratislava time), photo collage, rating 4,3 / 760
2. Facts band — fresh bread, Zrnko kávy coffee, books & kids' corner, courtyard garden
3. Menu as a storybook — 4 chapters, photo page + menu page with dotted price leaders, hover a dish to change the photo
4. "Today's tale" — playful fairy-tale one-liners
5. The place — Street of Crafts, interior, kids' corner, Wi-Fi, takeaway/delivery
6. Reviews — 3 real Google reviews (original English)
7. Visit — hours with today highlighted, address, phone, Facebook, Google map
8. Footer + mobile bottom bar (Call / Directions)

## Languages
9 languages in `LANG` (inside `index.html`): sk, en, cs, hu, pl, de, uk, ru, ro (shown as Moldovenească, code MD).
Auto-detected from the browser, saved after a manual choice.

## Logo
Temporary wordmark: open book with a rising sun + "Rozprávka" in Fraunces italic. Replace with the real logo when available.
