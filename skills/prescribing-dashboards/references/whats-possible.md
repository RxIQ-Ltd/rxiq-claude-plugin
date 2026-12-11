# What an RxIQ dashboard can show

Open this when you build a dashboard without a starter, add widgets to one, or someone asks what a dashboard can show. `list_dashboard_widgets` is the authority on widget types, settings and allowed values. This file says what the listing doesn't: how the page draws a spec, which widgets fit which job, and which choices draw empty.

## The dashboard's own fields

| Field | What it does on the page |
|---|---|
| `name` | The dashboard's title, in the page's top line and the browser tab. Name the subject and the area. |
| `description` | One line under the headline. Say what the dashboard is for and what it counts. |
| `line.area` | The area every widget reads: England, an ICB or a sub-ICB location. For a PCN or practice use its ICB with `line.focus`. |
| `line.focus` | A PCN or practice code inside the area. Widgets whose `follows_focus` is `yes` show that PCN or practice, usually with the ICB and England beside it. The viewer can change the focus on the page, so one dashboard serves every practice. A sub-ICB location can't be a focus. |
| `line.highlight` | An ICB to pick out on an England dashboard that compares the 36 ICBs. |
| `line.medicines` | Up to 4 named selections. Their labels make the headline ("Show me Edoxaban and Rivaroxaban for ..."). With none, the headline reads "a mix of things". |
| `line.period.bar` | The months that trends run over and the viewer can step through: 12, 24 or 36 months, or `{from, to}`. Use 36 months for a long-running measure, or a range that starts before a project did. |
| `line.period.window` | What single-figure widgets total over. See the main file, section 5. |
| `line.period.open`, `play` | The month the page opens at, and whether it plays through the months. Leave both out unless asked: `play` is for a wall screen. |
| `line.prescribers` | `gp` unless the dashboard is about hospitals and community services. |
| `theme` | Accepted, with no effect on the page. |
| A widget's `override` | Its own area, period, medicines or prescribers in place of the line's. Use it for one widget that needs a different period or a comparison area, not to build a dashboard of unrelated parts. |

## How the page draws a spec

- One scrolling page. Each screen is a section with its name as a heading, and the section names form a row of links at the top.
- Inside a section, widgets run in reading order (by row, then column). The page packs them by width and sets each height from its content. A table of 20 rows at a third of the width is very tall: give tables and ranked lists 8 or 12 columns.
- Widths: 4 is a third, 6 half, 8 two thirds, 12 full. On a very wide window the same fractions apply, so a third is still readable.
- The checker still holds each screen to a grid of 12 columns and 4 rows. Widgets at `h: 2` fill it in two rows. A draft refused for "no free space" needs another screen, not smaller widgets.
- A widget placed with `{w, h}` only goes in the first free space. If a row's widths don't add up to 12, a later narrow widget is pulled up into the gap and the order changes.
- Each widget writes its own title and a line under it naming the area and period. A widget converted from an older type may say "Changed when converted": it still draws.
- The page says "Drawn by an AI assistant" and when the link expires.

## Widgets by job

Names are as the catalogue gave them in December 2026. If the index lists different names, or a category comes back empty, the catalogue has changed: follow it. The rule that survives any change is in the main file: a widget shows a measure or a switch's saving only when its own `measure` or `switch` setting is filled.

### One measure (category `measure`)

Each takes a `measure` id from `list_measures`. These are the dependable way to show a measure.

| Widget | Use it for |
|---|---|
| Measure tile | The headline: value, England, rank of 36, change, a small trend. With a focus its large figure is the PCN's or practice's, but its trend line is the ICB's under the focus's name: use the measures overview instead. |
| A measure each month | The ICB's trend against England. `icbs: true` adds the other ICBs. 24 or 36 months. With a focus it is headed with the PCN's or practice's name but draws the ICB's line: use the tile instead. |
| Rank over time | The ICB's place among the 36 each month. ICB only. |
| The 36 ICBs on a measure | Where the ICB sits: a strip, cells, bars or a table. |
| PCNs ranked on a measure | Which PCNs to work with. With a focus, that PCN is picked out. |
| Practices on a measure | Every practice: `dots`, `lanes` by PCN, `ranked` or `table`. It shows the whole ICB's practices, with a focus picked out. Give it 8 or 12 columns. |
| Practices beyond a line | How many practices are on the wrong side of England, a target or a value you set. |
| What a measure counts, by medicine | Which medicines make up the value. ICB only. |
| Spend on what a measure counts | The cost behind the measure. In its bars view it repeats the widget above: use one. |

### Many measures (categories `measures`, `overview`)

- Measures overview: a theme (`which: theme` with `theme`), chosen measures (`which: measures` with `measures`), every measure, or those the intelligence report cites. Shapes: a plate of small trends, a table, stand-outs, the ones moving most. With a focus it is the dependable way to show a PCN's or practice's measures: the table gives each value and its rank within the ICB, and the plate draws each trend with the PCN, the ICB and England beside it.
- For a practice or PCN, the practice's measures "area by area" widget (category `practice`) shows where it stands out across all ten themes on one card. It saves calling `get_measures` theme by theme.

### A switch (categories `switching`, `overview`, `spend`, `practices`, `tracking`)

| To show | Widget and settings |
|---|---|
| The share still on the "from" medicine | Share of a switch pair, or At a glance with `what: medicines`, `reading: share`, `of` the first selection's key |
| Both shares over time | Each month with `what: medicines`, `shape: shares` |
| Which PCNs have furthest to go | PCNs by share or rate, or Practices and PCNs with `reading: share`, `rows: pcns`, `shape: bars` |
| Which practices have moved | Practices by change in share (give it 8 or 12 columns) |
| Where every practice sits | Where practices sit on a share (`funnel` allows for small practices) |
| The potential saving, and the practices with most left | Potential saving from one switch, and Practices with most left to switch, each with `switch: {medicine, target}` |
| The area's largest switches | Top switch opportunities (no settings needed) |
| Progress to the person's aim | Progress to a target the owner sets, `figure: share`, `target: {value, by, from, direction}` |

Notes on switches:

- `switch` takes medicine names, not products. Brand to generic is `{medicine: "Dapagliflozin", target: "Dapagliflozin 10mg tablets"}`: the medicine, and a generic product of it.
- A saving is a ceiling at today's prices if every item moved. Say so.
- The One switch widget draws its `groups` view from the dashboard's selections. Its saving, most-left and products views ask the viewer to choose a switch: use the widgets in the table instead.
- The Progress widget's "items moved since a start month" view draws the plain share again.
- There is no tool that lists an area's switches. Top switch opportunities shows them on the page.

### Spend, change and standing (categories `overview`, `spend`, `benchmarks`, `medicines`)

- At a glance: one figure for all prescribing (`what: all`) or the dashboard's medicines: spend, items, cost per patient, cost per item, cost above expected, with England, the rank and a trend. `shape: rank_strip` places an ICB among the 36.
- Each month: a figure by month, as lines, financial years overlaid, or shares.
- What changed: the medicines whose spend moved most (`risers`), or the change split into volume and price (`volume_price`). Set `within: everything` on a dashboard with no medicines.
- How we compare: the area among its peers. `shape: volume_price` shows whether a high cost per patient comes from volume or price.
- What's in it: the BNF sections, medicines, products or brands under a subject. On a focus dashboard it shows the ICB, not the practice.
- Areas side by side: a table of 2 to 8 named areas, or every PCN, on several figures.
- Cost figures per patient are need-adjusted on the page and say so. Measures never are.

### Budget (category `budget`), ICB or England only

The Prescribing budget widget's `shape` picks the view: `projection` (where the year will land against its baseline), `required` (what the rest of the year must average), `month`, `so_far`, `each_month` (give it 8 columns), `next_year`, `track_record`. `target_saving` and `sections` aren't drawn yet. `each_year` draws the monthly view again.

The baseline these widgets compare with is RxIQ's forecast for the year, fixed before the year began. It isn't the ICB's agreed budget, and a dashboard can't hold the ICB's own figure. Say so in the reply.

A good budget page: projection, required and month across the top; each month at 8 with What changed (`risers`) at 4; then the standing among the 36 ICBs and volume against price.

### One practice or PCN (categories `practice`, `practices`)

All of these need `line.focus` (or the widget's own `unit`).

- Practice or PCN profile: `card` (list size, cost per patient, above expected, change, branded), `quartile` (the cost to reach the next quartile), `similar_need`, `mix`.
- One figure at every level: the practice, its PCN, its sub-ICB location, the ICB and England on cost per patient, cost per item, or a measure (`figure: measure` with `measure`).
- A practice's BNF chapters: where its spending differs from expected.
- A practice's measures, area by area.
- Practices and PCNs with `shape: lanes`: the practice picked out among the ICB's practices.
- The practices-across-indicators grid lists the whole ICB's practices under the focus's name, not the PCN's own. For a PCN's practices use Practices on a measure, which picks them out.

### Non-GP prescribing (category `nongp`), ICB only

Hospitals' and community services' prescribing counted to the ICB: by service type, each month with a forecast, by cost centre, against GP prescribing by medicine group. Figures are estimates.

### Words, plans and links (categories `tracking`, `analyse`, `report`)

- Note: the person's own text and up to 10 links (a formulary page, a guideline).
- Actions and milestones: a list of actions with a lead, a due date and a status. Only with the person's own actions.
- Run chart for an improvement project: a monthly series with a baseline median and a change month. The baseline and the change month are the person's.
- Intelligence report: the ICB's report headline with a link to the report. Nothing more of a report belongs on a dashboard.
- Analyse view: any Analyse chart. Its `search` setting takes the part after `/analyse?` of the `rxiq_url` that `query_prescribing` returns. Use it for a view no widget gives, such as two brands' items by practice.

## What makes a good one

- It answers its question in the first row: one figure, its trend, and a comparison.
- Every figure appears once. A tile with a trend beside a chart of the same trend wastes the row.
- It shows where to act: PCNs for an ICB lead, practices for a PCN lead, the practice against its peers for a visit.
- Nothing on it was made up: no aim, date or action the person didn't give.
- Its period fits: months for monitoring, 12 months for size, the financial year for money.
- It is short. A second section is better than a ninth widget in the first.
