# grid-of-squares

A GitHub-contribution-style grid: one column per day, squares stacked
bottom-up, today about 80% of the way across, as many columns as fit the
container. Squares have **types** (color, rank, whether they bulldoze);
what doesn't fit a day's column is hidden or shoved into the next day.
**Holidays** top chosen days up, and turn what you earned on them into
rainbow bonus squares.

```html
<link rel="stylesheet" href="grid-of-squares.css">
<script src="grid-of-squares.js"></script>
<div id="effort"></div>
<script>
  const grid = Tuft.GridOfSquares.mount(document.getElementById('effort'), {
    schema: [
      { type: 'daily', color: 'green', rank: 1, bulldoze: true },
      { type: 'other', color: 'yellow', bulldoze: true },
    ],
    height: 14,
  });
  grid.add('2026-10-26', 'daily', 5).add('2026-10-26', 'other', 2).render();
</script>
```

## API

| Call | Does |
|---|---|
| `mount(el, settings)` | Renders into `el`, refits on resize, returns the grid |
| `grid.add(date, type, count = 1)` | Adds squares (`date` is `'YYYY-MM-DD'`); chainable |
| `grid.clear()` | Removes all squares |
| `grid.render()` | Re-renders — call after a batch of `add`s |
| `grid.destroy()` | Stops listening and empties `el` |

Pure functions, for tests and non-DOM uses: `layout(settings, entries,
columns)` → view model, `renderHTML(viewModel, settings)` → HTML string,
`renderKeyHTML(settings)` → the key as HTML (to drop in a card header),
`createModel(settings)`, `normalizeSettings`, `fitColumns(width,
settings)`, `heightOn(settings, date)`, `maxOn(settings, type, date)`,
`resolveColor`, `PALETTE`, `BLOCKS`, `DEFAULTS`. In Node: `require('…/grid-of-squares.js')`; in a page:
`window.Tuft.GridOfSquares`.

## Settings

| Setting | Default | Meaning |
|---|---|---|
| `schema` | required | `[{type, color, rank = 0, bulldoze = false, max, maxChanges, block, dance, label = type}]` — `max`: at most this many of the type's squares per day, before bulldozing (the extra never exists); `maxChanges`, `block`, `dance`: below |
| `key` | `false` | A key icon in the grid's top-right corner; hover or focus shows swatch → label, top of a column first (`renderKeyHTML` puts the same anywhere) |
| `blocks` | `[]` | More block names the page's stylesheet paints (`kitty` is built in) |
| `height` | `10` | Column height, in squares |
| `heightChanges` | `[]` | `[{from: 'YYYY-MM-DD', height}]` — from that date on, columns are that tall. The grid grows from the bottom: columns share a baseline |
| `weekendHeight` | `null` | Column height on Saturdays and Sundays; `null` means the same as weekdays |
| `weekendHeightChanges` | `[]` | `[{from, height}]` — from that date on, weekends are that tall; `null` turns the weekend height off again. Overflow bulldozes as usual, so a short Saturday spills into Sunday, then Monday |
| `bulldozeMode` | `'skim'` | How overflow leaves a column — below |
| `lookahead` | `0.2` | Fraction of the columns after today (`0` ≤ x < `1`) |
| `cellSize`, `gap` | `10`, `2` | Pixels |
| `minColumns` | `10` | Fewest columns, however narrow the container |
| `today` | viewer's local date | `'YYYY-MM-DD'` |
| `start` | `null` | `'YYYY-MM-DD'` — squares dated before it don't exist (not shown, not bulldozed in) |
| `emptyColor` | `'empty'` | Background squares |
| `todayMarker` | `true` | A triangle + "TODAY" under today's column |
| `legend` | `false` | A swatch + label per type, in rank order |
| `tooltip` | `'counts'` | Each column's `title`: `'counts'` (date + counts per type), `'date'`, or `'none'` |
| `holidays` | `[]` | `[{date, fill = 1, bonus}]` or `[{from, to, fill = 1, bonus}]` (inclusive) — below |

**Colors** are palette words — `green yellow orange red pink purple blue
brown gray black white empty` — or `#rgb`, `#rrggbb`, `rgb()`, `rgba()`.
Near-white colors get a hairline outline.

**Stack order** (bottom → top): higher `rank` first; within a rank, a day's
own squares, then squares carried in from the day before; then the order
they were added. Equal ranks therefore band or alternate as added.

**Bulldozing.** When a day has more squares than its height:
- `skim` — the squares on top leave. Types with `bulldoze: true` move to
  the top of the next day's stack (then re-sorted by rank, so a carried
  low-rank square still sits above the next day's high-rank ones);
  other types' overflow is hidden.
- `proportional` — each type gives up a share of the excess proportional
  to its count (largest remainder; ties go to the bigger group, then the
  lower rank, so small groups tend to stay). Example: height 25 with 18
  green, 9 red, 3 yellow → 3 green and 2 red leave.

Overflow cascades day by day, through history left of the window and into
the future. Days before the window are simulated, so a big day long ago can
still spill into view.

**Holidays** forgive a day. With `fill` (0 < fill ≤ 1), the day counts as
filled up to `round(fill × its height)` squares: whatever its real squares
(its own and any bulldozed in) don't reach, holiday squares make up — a
darker grey than empty, stacked on top of the real ones. On a full
holiday (`fill: 1`) the real squares are a bonus: each is drawn as a
rainbow (their types stay in `counts` and the tooltip); on a partial one
they keep their colors. `bonus: true | false` overrides that per holiday. A day that earns its share anyway gets no
holiday squares. Holiday squares are drawn after the overflow simulation:
they never push real squares out, never carry into the next day, and don't
appear in `counts` (a column's `holiday` has their number; `isHoliday`
marks the day). Upcoming holidays show ahead of today; days before `start`
get none.

```js
holidays: [
  { date: '2026-10-31' },                              // 100%
  { date: '2026-11-01', fill: 0.5 },                   // half the height
  { from: '2026-11-03', to: '2026-11-08', fill: 1 },   // a week away
]
```

**Dated caps.** `maxChanges: [{from: 'YYYY-MM-DD', max}]` on a type — from
that date on, its daily cap is `max`; `null` lifts it. Earlier days keep
the schema `max`, so history doesn't move.

**Blocks.** `block: 'kitty'` on a type paints its squares (and swatch)
with the stylesheet's `.gos-block-kitty` instead of a color — half black,
half white on a diagonal, with two ears on the top square of each run of
the type (`.is-top`), overlapping the square above. `color` is optional
for a block type. Register more names with `blocks: ['fish']` and style
`.gos-block-fish` yourself.

**Dance.** `dance: {squares, days}` on a type: when fewer than `squares` of
it were earned in the last `days` days (today included, after caps), every
square of that type on the grid gets `.is-dancing` and wiggles — old
columns too. None earned, nothing to wiggle. Off under
`prefers-reduced-motion`.

## Styling

Everything is under `.gos`. Override the custom properties to theme it:
`--gos-cell`, `--gos-gap`, `--gos-radius`, `--gos-empty`,
`--gos-light-edge`, `--gos-ink`, `--gos-muted`, `--gos-holiday` (holiday
squares; a darker grey), `--gos-bonus` (real squares on a holiday; any CSS
background — a spectrum gradient by default). Hooks: `.gos-col.is-today`,
`.is-future`, `.gos-cell.is-lit`, `.is-carried`, `.is-light`, `.is-holiday`,
`.is-bonus`, `[data-type="…"]`. Each column's `title` follows the `tooltip` setting.

Tests: `node tests/ui/test-grid-of-squares.js`.
