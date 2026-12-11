---
name: prescribing-questions
description: Use this skill when someone asks about NHS prescribing in England, whether or not they name RxIQ. That includes what a medicine costs the NHS and how its use is changing, how ICBs, sub-ICB locations, PCNs or GP practices compare on a medicine, which practices prescribe most of something, Drug Tariff prices, price rises and price concessions, prescribing quality measures and where a place ranks, an ICB's prescribing budget, forecast or savings target, and what an ICB's prescribing intelligence report says. It covers finding the right codes, choosing the RxIQ tool, comparing places fairly and passing on the caveats. For a dashboard or tracker to keep watching, use the prescribing-dashboards skill.
---

# Answering prescribing questions with RxIQ

RxIQ holds the NHS Business Services Authority's monthly prescribing data for primary care in England: what was prescribed by each GP practice, PCN, sub-ICB location and ICB, with Drug Tariff prices, clinical measures, finance positions and RxIQ's published intelligence reports. The data is aggregate. It holds nothing about individual patients, and nothing on diagnoses, admissions or outcomes.

## Find the codes first

The other tools take medicine and place codes, and `search` is where they come from.

- Search for each medicine and place the question names. Choose the level the person means: a class (DOACs, statins), a BNF chapter, section or paragraph, a chemical, a generic product (VMP) or a brand (AMP). A medicine named without a strength or form, such as "apixaban", usually means the chemical, which covers all its products.
- A place's match gives its parents, nearest first, ending with its ICB. Keep the ICB's code: the finance and report tools take ICBs only.
- If a place name matches more than one place, or a town returns the practices addressed there, ask which one the person means, or say which you chose. Search reads names and codes, not addresses.
- If the result comes with `did_you_mean`, say what the search was corrected to.
- A condition, such as "eczema" or "high blood pressure", returns the medicines commonly used for it. Prescribing data records no indication, so a medicine's figures cover all its uses. Say so when you answer about a condition.

## Choose the tool

| The question | Tool |
|---|---|
| How current the data is, and the caveats behind every figure | `data_status` |
| One medicine across England: use, spend, trend, the ICBs prescribing most per 1,000 patients, pack prices | `get_medicine` |
| Comparisons and rankings between places or products, splits, trends over chosen months | `query_prescribing` |
| A place's size and its overall prescribing | `get_place_profile` |
| A pack's Drug Tariff price over time, its price concessions and what they cost England | `get_tariff_and_concessions` |
| Which measures exist for a topic or a medicine | `list_measures` |
| A place's figures and rank on one measure or one theme | `get_measures` |
| An ICB's prescribing spend against benchmarks, its forecast and savings targets | `get_finance_position` |
| What an ICB's latest intelligence report covers | `get_intelligence_report` |

Before answering about the "latest", "current" or "this year", call `data_status` so you name the right months.

## Getting the most from `query_prescribing`

- It ranks rows by totals (cost by default, or items, NIC, quantity or ADQ). It covers the last 12 months and GP practices unless you ask otherwise.
- To rank places per 1,000 patients, ask for all of them (a limit of 50 covers the 36 ICBs) and order them by the per-1,000 figure yourself. For one medicine, `get_medicine` already gives the 10 ICBs with the most items per 1,000 patients.
- Two levels answer "who, and what within each": `["pcn", "chemical"]` gives each PCN its top medicines. The answer is capped, so with two levels you get about 10 first-level rows with 5 under each.
- `include_monthly` gives each row's months, for a trend or a before and after. `first_month` and `last_month` set exact months.
- To see where one medicine's prescribing is going, ask for its whole class by chemical with months. A fall in one medicine is often a rise in another.
- `areas` holds the places to count, `group_by` the level to split them into. An ICB's practices are `areas: [the ICB]` with `group_by: ["practice"]`.
- Non-GP prescribing (`prescribers: "nongp"`) goes down to ICBs and to each hospital or service, not to sub-ICB locations or PCNs.

## Compare fairly

- Places differ in size. Compare them per 1,000 registered patients unless the person asks for totals.
- Per-1,000 figures count only the months that have registered patient counts. When that is fewer months than the period, the answer names them in `period.per_1000`: pass it on.
- Say whether a rate is for the whole period (`_in_period`) or the average month (`_per_month`). A one-month period has only the first.
- Say which cost a figure is. Actual cost is the closer measure of what the NHS paid. Net ingredient cost (NIC) is the list price before discounts. Price concessions are already inside NIC: don't add them on top.
- Compare quantities only within one unit group: tablets with tablets, millilitres with millilitres.
- ADQ (NHSBSA's average daily quantity) exists for some medicines only. When `adq_coverage` is below 100%, say the ADQ figures leave out the chemicals it names.
- Non-GP prescribing (hospitals and community services) is estimated, so its items can be fractions.
- When a list was cut (`truncated` or `children_truncated`), say it shows the top rows only.
- A row named "(X only)" or "(2 of its 9 practices)" holds only the areas you asked for, not the whole PCN or location. Say so.

## Clinical measures

- `get_measures` takes one measure or one theme, never both and never all. There are ten themes, and `list_measures` names them. For "how is this place doing overall", ask which topics matter, or take the two or three themes the question points to.
- Check which direction is better on a measure before calling a value good or poor. Some measures have no better direction.
- An ICB is ranked among the 36 ICBs on the latest month, most favourable first. Give the rank as the tool gives it, such as "12th of 36". Don't turn it into a percentile.
- A sub-ICB location, PCN or practice is ranked within its own ICB on its pooled 12 months, and there 1st is the lowest value, whichever way is better. On a measure where higher is better, 1st is the least favourable. Use `outer_group` to say which end it is at.
- Below an ICB, quote the 12-month value the rank is based on. One month of a practice's figure can sit far from it.
- A small or newly listed practice has a value and no rank. Say it isn't ranked, not that it ranks last.
- Measures aren't adjusted for population need, and few have a national target. Don't present them as either.

## Finance

- `get_finance_position` takes an ICB or England. Its spend is GP prescribing at actual cost over the latest 12 months.
- The benchmarks compare cost per need-weighted patient. Cost per registered patient is the figure the intelligence report calls Cost per patient. Say which one you mean.
- A gap of zero means the ICB is at or below that benchmark, not that it matches it. Its savings target is then zero as well.
- The gap to the lowest-cost quarter is labelled an outer limit. Don't present it as a target.
- A year's budget baseline is RxIQ's forecast for that year, fixed before it began. It isn't the ICB's agreed budget. Say so when you give a variance.
- Savings targets close half the gap to the national average over two years from the next financial year. Each year's figure already includes the earlier year's saving, so don't add the years together.
- Forecast years come with a range. Give the range with the figure.

## Prices and concessions

- `get_tariff_and_concessions` finds packs by name and details the first three. Name the pack size with a price.
- A concession month later than the latest prescribing data is an estimate from earlier months' volume. Say so.
- When an answer carries `price_notes` (a list price that misstates what the NHS pays), pass the note on.

## Intelligence reports

`get_intelligence_report` gives only the summary of a published report: its headline, standfirst, section titles and how many decisions it puts to the ICB. Give those with the link, and point the person to the link for the analysis, tables, actions and practice detail. Don't work out or guess what the full report says.

## Write the answer

- Name the months the figures cover. NHSBSA publishes about two months after the month prescribed.
- Link to the RxIQ page each tool returns: the Analyse view, the medicine or measure page, or the report.
- Keep the caveats the tools attach, briefly. Don't drop them to make the answer tidier.
- Use the figures the tools give. If you work something out from them, such as a difference or a share, show how.
- Don't guess what a field means. If the tool doesn't say which cost or which period a figure is, say that it doesn't.
- RxIQ is for reviewing prescribing across practices and areas. It isn't clinical advice and isn't for decisions about individual patients.
- RxIQ logs each tool request. Never put a patient's details, or anyone's personal information, into a tool call.

## Example

"Which ICBs prescribe the most apixaban for their size?"

1. `search` for "apixaban" and take the chemical's code.
2. `get_medicine` with that code: it lists the 10 ICBs with the most items per 1,000 patients over the latest 12 months.
3. Answer with those ICBs and their items per 1,000 patients, name the 12 months, note that the figures cover GP prescribing for all of apixaban's uses, and link to the medicine page.
