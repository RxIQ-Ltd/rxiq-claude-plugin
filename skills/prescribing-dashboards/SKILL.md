---
name: prescribing-dashboards
description: Use this skill when someone wants a dashboard, tracker, scorecard, visit pack or monitoring page for NHS prescribing in England. That includes following a switch from one medicine to another, a prescribing measure to improve, an ICB's prescribing budget or savings position, a pack for a practice visit or a PCN review, a medicine or class to watch, or an overview of an ICB's, PCN's or practice's prescribing. Use it too when they want to change, extend or mend a dashboard already drafted in the conversation. It covers checking the figures first so the dashboard shows what matters for that area, choosing a starter or widgets, keeping out aims and dates the person never set, laying the page out, drafting it with the RxIQ tools, sharing its link and making changes.
---

# Building prescribing dashboards with RxIQ

RxIQ makes a draft dashboard from its own widgets and gives back a link. Nobody needs to sign in. Anyone with the link can view the draft, and someone signed in to RxIQ can save a copy to their account. A draft expires 7 days after its last edit.

You can't see the page, and the tools don't warn about everything that draws badly. The rules below come from drafts checked on the page. Follow them even when a draft is accepted with no notes.

Two reference files sit beside this one:

- `references/whats-possible.md`: the dashboard's own fields, how the page draws a spec, and what each widget category can show. Open it when you build without a starter, add widgets to one, or the person asks what a dashboard can show.
- `references/starters.md`: which starter fits which request, and what each holds that you must change. Open it once you know what the person wants.

## 1. Settle what it is for

A good dashboard answers one question for one area: is this switch happening, is this measure improving, will we land on budget, what should I raise at this practice.

- Take the area, the subject and the use from the request. If one is missing and the answer would change the dashboard (which PCN, which of two switches), ask one short question. Otherwise choose, and say what you chose.
- An aim, a start date, a baseline and a list of actions belong to the person. Use theirs if they gave them. Never make them up, and never leave a starter's in.

## 2. Find the codes

Use `search` for every place and medicine, as for any RxIQ question.

- A PCN's or practice's search match names its parents, ending with its ICB. You need the ICB's code as well as its own.
- For a switch or a share, find each side at the level the person means: the medicine (chemical) for edoxaban to rivaroxaban, the brand and the generic product for a brand-to-generic switch.

## 3. Look at the figures before you choose widgets

One to three calls. They decide what the dashboard leads with, and often change it.

| The request | Look first | What it settles |
|---|---|---|
| A switch | `query_prescribing` for the whole class in the area, by chemical, with `include_monthly` | Whether the "from" medicine is moving to the "to" medicine or somewhere else, and how much is left |
| A switch, where to act | `query_prescribing` for the "from" medicine by PCN or practice, over the last 3 months | Whether the work sits in a few practices or is spread out |
| A measure or a topic | `list_measures` with the theme or the medicine, then `get_measures` for that theme at the place | Which measure to lead with: the one in the least favourable group, or the one the person named. Which direction is better |
| A budget or savings dashboard | `get_finance_position` | Whether the ICB is over its baseline, and whether it is above the national average at all. If its gap is zero, its target saving is zero too, so don't lead with either |
| A practice or PCN | `get_place_profile`, then `get_measures` for the one or two themes the visit is about | Its size and growth, and where it stands out |
| Anything with dates | `data_status` | The latest month, so an aim's months and a baseline fall in the right place |

If the figures show the request rests on something that isn't so (the medicine is moving to a third option; the area is already among the most favourable), build what was asked, show the other thing too if a widget can, and say so plainly in your reply.

## 4. Start from a starter when one fits

1. Call `list_dashboard_widgets` with nothing. It returns the dashboard's fields, the categories with their widgets' names, and the starters with what each is for. Read it each time: widget types and names change, so never write a widget type from memory.
2. If a starter fits, ask for it with `starter` and `area`. `area` takes an ICB code only, even for a PCN or practice dashboard.
3. Otherwise ask for the categories you need. A category lists more widgets than the index names, with each setting's allowed values.

A starter is an example, not the answer. Before you draft from it:

- **Make every subject the person's.** Go through each setting that holds a medicine, a measure, a switch, a target, a month or an action, and the `line`'s medicines. Change each to the person's own, or remove the widget. A starter's switch, measure and aim are stand-ins, the same for every area.
- **Take out a target the person didn't give.** A progress widget with a stand-in aim draws a planned path and says the area is "behind" it. Remove the widget and offer to add it when they have an aim. If they gave one, set its value, its direction and its months (`from` no later than the latest month, `by` their date).
- **Take out stand-in actions and notes** unless the person asked for a plan. Use their own words if they did.
- **Cut to the question.** Remove widgets that repeat a figure another widget shows, or that answer something nobody asked.

## 5. Rules that keep widgets from drawing empty or wrong

- **A measure.** A widget shows a measure only when its own `measure` setting holds a measure id (or its `theme` or `measures` setting for a set). The dashboard itself can't hold a measure. A widget that offers "measure" under a `what` setting but has no `measure` setting shows "Choose a measure" to the viewer, and the tool gives no note. Use the widgets in the "One measure" category.
- **A switch's saving.** A potential saving draws only on a widget with a `switch` setting, given as `{medicine, target}`: two medicines by name, or a medicine and a generic product of it for brand to generic. A view that reads the switch "from the dashboard" shows "Choose a switch". Two brands of one medicine have no saving widget: track their shares, and give your own estimate from `query_prescribing` in the reply.
- **A share.** Share and progress widgets read `line.medicines`: the first selection is the one moved from, the second the one moved to. The two must not share products. Put only what can move in the first (the pressurised inhaler, not the dry powder one). Label each as people say it, because the labels become the page's headline.
- **A PCN or practice.** Set `line.area` to its ICB and `line.focus` to its code. Without a focus, a practice or PCN starter draws the whole ICB and looks finished. Budget, non-GP and intelligence report widgets are for the ICB only: leave them off a dashboard with a focus, where the page heads them with the practice's name over the ICB's figures. Single-measure trends do the same: the measure-each-month widget, and the trend line inside a measure tile, draw the ICB's line under the PCN's or practice's name (the tile's large figure is right). For a PCN's or practice's measures use the measures overview: its table for values and ranks, its plate for trends.
- **Not drawn yet.** The budget widget's target saving and forecast-growth-by-section views show "can't be shown here". Leave them out.
- **Period.** `period.window` is what single-figure widgets total over. Use `latest_month` to monitor an ICB month by month, `last_3_months` when PCNs or practices are compared (one month of a practice swings widely), `last_12_months` for size and spend, and `fy_to_date` for a budget.

## 6. Lay it out

The page is one scrolling page. Each screen is a section under its name. Widgets run in order, and `w` sets the width: 4 a third, 6 half, 8 two thirds, 12 full. The page sets heights itself.

- Give each widget `place` as `{w, h}` only, in the order you want them read. Use `h: 2` unless the widget's least size needs more.
- Make each row's widths add up to 12 (4+4+4, 8+4, 6+6). If a row falls short, the next narrow widget jumps up into the gap or the row is left with a hole.
- A screen's grid holds two such rows. Put more on a second screen and name it for what it answers ("Where to act").
- Put widgets of like height in a row: tiles with tiles, lists and tables with each other. A ranked list beside a tile leaves a hole under the tile.
- Order: the headline figure and its trend first, then where it differs (PCNs, practices), then what it is made of, then anything for action. Four to eight widgets is usually right. Tables and ranked lists of practices need 8 or 12.
- Leave `title` out. The page writes each title from the widget's settings, with the area and period. Use `description` for one sentence on what the dashboard is for and what it counts.
- `theme` changes nothing on the page.
- Don't type figures into titles, notes or the description. The dashboard moves on each month and they won't.

## 7. Draft it and read the answer

- Send the whole spec to `draft_dashboard`. A refusal names every problem with its fix. Fix them all and send it again.
- Read every note. "Needs a choice" or "shows nothing until" names a setting to fill: fill it or remove the widget. "RxIQ's switch list doesn't hold this pair" means the saving is a rough estimate: tell the person. "Read ... as ..." tells you how a value was taken: check it is what you meant.
- A draft with no notes can still hold the faults in section 5. Check your spec against that list before you reply.

## 8. Reply

- Give the view link. Say in a sentence that anyone with the link can view it, that signing in to RxIQ lets them save a copy, and that the draft expires 7 days after its last edit.
- Say what the dashboard shows in two or three lines, what you assumed, and what you left out and why (no aim given, no widget for it).
- Give what the figures in step 3 showed, with their months, if it bears on the project.
- Say you haven't seen the page. Offer the obvious next change: an aim, a focus on one PCN, a second section.
- Keep the edit key for changes in this conversation. Don't put it in anything meant for sharing: whoever holds it can change the draft.

## Change it

- `edit_draft` adds widgets and screens and changes settings, titles, sizes, places and the dashboard's own fields. It never removes anything. A setting sent as `null` goes back to its default.
- `remove_from_draft` takes widgets or whole screens off by id. A draft keeps at least one screen.
- `replace_draft` swaps the whole layout for a new spec and keeps the same link and edit key. Use it when the subject changes, not for small edits.
- If you're unsure of the ids, or the draft came from earlier in the conversation, read it with `get_draft` first.
- A copy someone has already saved to their account doesn't change when the draft does. Say so if the person seems to expect it to.

## What a dashboard must not do

- No patient's details, and nobody's personal information, in a name, note, action or tool call.
- The intelligence report widget shows the report's headline and links to it. Don't rebuild a report's contents in notes or widgets.
- A measure's rank among ICBs is "12th of 36", never a percentile. Measures aren't adjusted for need, and few have a national target.
- Spend is GP prescribing unless the dashboard's `prescribers` is `nongp`. Non-GP figures are estimates, for ICBs only.
- A budget widget's baseline is RxIQ's forecast for the year, fixed before it began. Don't call it the ICB's budget.

## Example

"We're moving patients from edoxaban to rivaroxaban in Cheshire and Merseyside. Can I have a dashboard to track it?"

1. `search` for the ICB and both medicines. `data_status` for the latest month.
2. `query_prescribing` for the oral anticoagulants in the ICB by chemical, with months: is edoxaban's fall going to rivaroxaban, or to another anticoagulant? `list_measures` for edoxaban finds the measure that counts it.
3. `list_dashboard_widgets` with nothing, then the edoxaban to rivaroxaban starter with the ICB's code.
4. From the starter: keep the share, the PCNs, the practices by change and the practices with most left. Remove the progress widget, because no aim was given. Re-flow the rows so each adds up to 12. Write a one-sentence `description`.
5. `draft_dashboard`, read the notes, check section 5.
6. Reply with the link and the sharing sentence, what it shows, what the anticoagulant figures showed, and an offer to add their aim and date.
