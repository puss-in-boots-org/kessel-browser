# Arcade: Kessel's look, with some charm

## Why
Kessel "needs some spice": a look with Platter's kind of charm. Szabo picked
the Arcade concept from three mockups, asking to keep it **subtle in colours
and font**. Kessel's focus stays: the lightest browser with Opera GX's
features, fast and fluid.

## Keep
- The address bar in the tab row (one row, as Instrument does now).
- The Home page's layout; it only takes on the new colours.
- His wallpaper colours: he uses Instrument with `mode: wallpaper`,
  `wallTheme`, `wallSource: desktop` and `accentFollow`. These move to Arcade
  with him.
- Compact density and everything else in his settings.

## Goals, non-goals
- Goals: every surface redesigned (window, Kessel's pages, menus and popups)
  around a few arcade touches that each do a job; quiet colours, one UI
  font.
- Non-goals: neon, glow, pixel or bitmap fonts, scanlines, sounds, anything
  that animates on its own.
- Anti-goal: kitsch, or crowding (Instrument was decluttered for exactly
  that reason).

## The touches
| Where | Arcade touch | The job it does |
|---|---|---|
| Tabs | Cartridges: flat, with a thin label strip on top in the site's colour; the tab you're on is "inserted" (raised, label lit). | Tells sites apart at a glance. |
| Tabs | A tiny `1P`…`8P` player number. | Shows the Ctrl+1–8 shortcut. |
| Tabs | A sleeping tab shows ❚❚ (pause); a loading one shows a coin, not a spinner. | Status with nothing spinning. |
| Address | A marquee: the site in the UI font, the rest of the address dim mono. | Readable at a glance. |
| Shields | The blocked count as a zero-padded score (`012`). | Same number, with charm. |
| Toolbar and rail | Round arcade buttons, shown as a ring only under the mouse; the open side panel's button lit. | Calm until used. |
| Kessel's pages | An options screen: a `▶` cursor on the page you're on; score read-outs for counts (privacy, Shields, task manager). | Shows where you are. |
| Menus and popups | A `▶` cursor on the row under the mouse or keyboard; shortcuts as small key labels. | Shows the pick. |

## Colours and type
- Default "Cabinet" (dark): deep violet-grey, soft coin-gold accent `#d6b25e`
  with a muted teal second colour. "Cocktail" is a light preset; "Wallpaper"
  keeps his desktop colours.
- Segoe UI Variable throughout; Cascadia Mono only for numbers, scores and
  the address's small print.

## Approaches
- **A new Arcade style, Kessel's own look, in `shared/arcade.css`** (picked):
  the Instrument mechanism. Everything is scoped to
  `html[data-ui-style="arcade"]`, Instrument moves to Classic looks, and a
  one-time move (`ui_gen` 4) applies. Classic looks stay pixel-identical.
- Restyle Instrument in place: loses Instrument, and its tests would be
  rewritten.
- Change each page's HTML: more reach, more risk to functionality.

## Builder's calls
Exact shades, sizes and spacing. Whether the coin and pause marks are
glyphs or CSS shapes. How the one-time move copies his wallpaper options.
