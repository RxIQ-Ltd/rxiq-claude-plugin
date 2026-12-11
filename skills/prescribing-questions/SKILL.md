---
name: prescribing-questions
description: Use this skill when someone asks about NHS prescribing in England, whether or not they name RxIQ. That includes what a medicine costs the NHS and how its use is changing, how ICBs, sub-ICB locations, PCNs or GP practices compare on a medicine, Drug Tariff prices, price rises and price concessions, prescribing quality measures and where a place ranks, an ICB's prescribing budget, forecast or savings target, and what an ICB's prescribing intelligence report says. It covers finding the right codes, choosing the RxIQ tool, comparing places fairly and passing on the caveats.
---

# Answering prescribing questions with RxIQ

RxIQ holds the NHS Business Services Authority's monthly prescribing data for primary care in England: what was prescribed by each GP practice, PCN, sub-ICB location and ICB, with Drug Tariff prices, clinical measures, finance positions and RxIQ's published intelligence reports. The data is aggregate. It holds nothing about individual patients.

## Find the codes first

The other tools take medicine and place codes, and `search` is where they come from.

- Search for each medicine and place the question names. Choose the level the person means: a class (DOACs, statins), a BNF chapter, section or paragraph, a chemical, a generic product (VMP) or a brand (AMP). A medicine named without a strength or form, such as "apixaban", usually means the chemical, which covers all its products.
- If a place name matches more than one place, or a town returns the practices addressed there, ask which one the person means, or say which you chose.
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
| A place's figures and rank on one measure or a whole theme | `get_measures` |
| An ICB's prescribing spend against benchmarks, its forecast and savings targets | `get_finance_position` |
| What an ICB's latest intelligence report covers | `get_intelligence_report` |

Before answering about the "latest", "current" or "this year", call `data_status` so you name the right months.

`query_prescribing` ranks rows by totals (cost by default, or items, NIC, quantity or ADQ). It covers the last 12 months and GP practices unless you ask otherwise. To rank places per 1,000 patients, ask for all of them (a limit of 50 covers the 36 ICBs) and order them by the per-1,000 figure yourself. For one medicine, `get_medicine` already gives the 10 ICBs with the most items per 1,000 patients.

## Compare fairly

- Places differ in size. Compare them per 1,000 registered patients unless the person asks for totals. Registered patient counts start in November 2024, so per-1,000 figures cover only the months since. Pass this on when the tool says so.
- Say whether a rate is for the whole period (`_in_period`) or the average month (`_per_month`).
- Say which cost a figure is. Actual cost is the closer measure of what the NHS paid. Net ingredient cost (NIC) is the list price before discounts.
- Compare quantities only within one unit group: tablets with tablets, millilitres with millilitres.
- ADQ (NHSBSA's average daily quantity) exists for some medicines only. When `adq_coverage` is below 100%, say the ADQ figures leave out the chemicals it names.
- Non-GP prescribing (hospitals and community services) is estimated, so its items can be fractions.
- When a list was cut (`truncated` or `children_truncated`), say it shows the top rows only.

## Clinical measures

- Check which direction is better on a measure before calling a value good or poor. Some measures have no better direction.
- An ICB is ranked among the 36 ICBs on the latest month. A sub-ICB location, PCN or practice is ranked within its own ICB on its pooled 12 months. Give the rank as the tool gives it, such as "12th of 36". Don't turn it into a percentile.
- Measures aren't adjusted for population need, and few have a national target. Don't present them as either.

## Finance

- The benchmarks compare cost per need-weighted patient. Cost per registered patient is the figure the intelligence report calls Cost per patient. Say which one you mean.
- Savings targets close half the gap to the national average over two years from the next financial year. Each year's figure already includes the earlier year's saving, so don't add the years together.

## Intelligence reports

`get_intelligence_report` gives only the summary of a published report: its headline, standfirst, section titles and how many decisions it puts to the ICB. Give those with the link, and point the person to the link for the analysis, tables, actions and practice detail. Don't work out or guess what the full report says.

## Write the answer

- Name the months the figures cover. NHSBSA publishes about two months after the month prescribed.
- Link to the RxIQ page each tool returns: the Analyse view, the medicine or measure page, or the report.
- Keep the caveats the tools attach, briefly. Don't drop them to make the answer tidier.
- Use the figures the tools give. If you work something out from them, such as a difference or a share, show how.
- RxIQ is for reviewing prescribing across practices and areas. It isn't clinical advice and isn't for decisions about individual patients.
- RxIQ logs each tool request. Never put a patient's details, or anyone's personal information, into a tool call.

## Example

"Which ICBs prescribe the most apixaban for their size?"

1. `search` for "apixaban" and take the chemical's code.
2. `get_medicine` with that code: it lists the 10 ICBs with the most items per 1,000 patients over the latest 12 months.
3. Answer with those ICBs and their items per 1,000 patients, name the 12 months, note that the figures cover GP prescribing for all of apixaban's uses, and link to the medicine page.
