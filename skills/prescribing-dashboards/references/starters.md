# Choosing and adapting a starter

Open this once you know what the person wants. `list_dashboard_widgets` with nothing lists every starter with its summary, and is the authority on which exist. This file says which to pick and what each holds that isn't the person's.

## How a starter is set up

- Ask with `starter` (its id) and `area`. `area` must be an ICB code. A sub-ICB location, PCN or practice code is refused, and so is `ENG`. The two England starters need no area, and use an ICB code as the one to pick out.
- The answer is a ready spec with the ICB as `line.area`. It also gives the starter's `project` and `why`: read them, because they say what the starter assumes.
- For a PCN or practice, add `line.focus` with its code. Nothing sets it for you.
- The connector fills each choice with a fixed stand-in, the same for every area. Where a starter's `why` says a widget shows "the area's largest" switch or contractor, it does not: it shows the stand-in.

## Which starter for which request

| The request | Starter | Change before drafting |
|---|---|---|
| Track a switch between two medicines | DOAC best-value switch | Both `line.medicines` selections, every `switch` setting and the measure tile, unless the switch is edoxaban to rivaroxaban. Remove the progress widget, or set the person's aim |
| Track one brand to its generic | Brand-to-generic switch: one product | The brand and generic selections, the `switch` and the product in the brands widget, unless it is Forxiga |
| The same switch for one PCN or practice | PCN or practice switch scorecard | As the first row, plus `line.focus`. It holds two stand-in targets |
| Which switches are worth doing | Switching programme | Five of its six widgets show one fixed switch. Keep the top opportunities widget, and set the others to the switch the person picks, or remove them |
| All branded prescribing where a generic exists | Brand-to-generic programme | Its one-brand widget holds Forxiga as an example: set the brand the person cares about, or remove it |
| A measure to improve, as a project | Quality improvement project | The measure in four widgets, the baseline months, the change month, the aim and the three stand-in actions. Without the person's own dates, use the measure widgets instead |
| A local scheme with indicators and thresholds | Local prescribing quality scheme | Every indicator, threshold, target and the note |
| Antibiotics | Antimicrobial stewardship | Nothing for an ICB. For a PCN or practice add `line.focus`; the by-medicine widget still shows the ICB |
| A PCN's quality on one theme | PCN prescribing quality | `line.focus`. The theme and two measures if the topic isn't antibiotics |
| Opioids, pain, dependence-forming medicines, safety, low-priority items, infant formula | The starter named for it | Nothing for an ICB |
| Every measure for an ICB | Prescribing quality scorecard | Nothing |
| One measure across the 36 ICBs | How the ICBs compare on a measure | The measure, in each widget |
| This year's budget position | Prescribing budget monitor | Nothing. ICB only |
| A finance summary for a board or committee | Board finance summary | Nothing. It overlaps the budget monitor: use one, not both |
| Next year's budget, or a savings plan | Next year's prescribing budget, Savings plan | Remove the target saving and forecast-growth-by-section widgets, which the page can't draw yet. Check `get_finance_position` first: an ICB at or below the national average has a target saving of zero |
| Where the ICB stands on cost | Where we stand among the ICBs | Nothing |
| A practice visit | Practice visit pack | `line.focus`. Its switch widget is a stand-in: set it to a switch that matters at this practice, or remove it. Its BNF sections widget shows the ICB, not the practice: swap it for the practice's BNF chapters widget |
| Why one practice costs what it does | Practice deep dive | `line.focus` |
| A PCN's monthly review | PCN monthly review | `line.focus` |
| A budget conversation with a PCN or practice | PCN or practice budget meeting | `line.focus`, and the stand-in switch |
| Variation between practices | Practice variation review, Practice quality, Spend growth watch, Volume or price | Nothing for an ICB |
| One medicine | One medicine: profile and safety watch | The medicine, in the line and in each widget's `medicine` setting |
| A new medicine's uptake | New medicine uptake and its cost | The medicine, and the comparison medicines in the mix widget's override |
| A class or BNF area | Therapeutic class review | The class in the line, in the `node` setting and in three overrides |
| Diabetes, inhalers, lipids, HRT, mental health, wound care, glucose monitoring, ADHD, appliances, self-care | The starter named for it | Each holds example medicines. Keep them only if they are what the person means |
| Non-GP prescribing | Non-GP services watch | Nothing. ICB only |
| England with one ICB picked out | England and the ICBs | Nothing |
| The new month's data, or a year in review | This month, Year in review | Nothing |
| A screen for the office wall | Office wall screen | Its three measures |

## When no starter fits

Build from the categories: see `whats-possible.md`. A request that mixes two starters (a practice visit about antibiotics) is usually better as one starter's core with two or three widgets from the other topic than as both starters joined.

## After adapting

- Count what is left. Four to eight widgets, each answering part of the question.
- Give each widget `place: {w, h}` only, in reading order, with each row's widths adding up to 12. A starter's own places are laid out for a grid the page no longer follows, and leave gaps once widgets are removed.
