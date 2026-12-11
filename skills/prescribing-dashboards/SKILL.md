---
name: prescribing-dashboards
description: Use this skill when someone wants a dashboard, tracker or monitoring page for NHS prescribing in England, such as following a switch from one medicine to another, a prescribing measure to improve, or an overview of an ICB's, PCN's or practice's prescribing, or wants to change a dashboard already drafted in the conversation. It covers planning the dashboard from RxIQ's widgets, drafting it with the RxIQ tools, sharing its link and making changes.
---

# Building prescribing dashboards with RxIQ

RxIQ can make a draft dashboard from its own widgets and give back a link to it. Nobody needs to sign in. Anyone with the link can view the dashboard, and someone signed in to RxIQ can save a copy to their account. A draft expires 7 days after its last edit.

## Plan it

1. Find the area and the medicines with `search`, as for any RxIQ question. A dashboard has one area and its own medicine selections.
2. Call `list_dashboard_widgets` with nothing for the index: the dashboard's own fields, each category with its widgets' names, and the starter dashboards with what each is for.
3. If a starter fits the request, ask for that starter with the area. It comes back as a ready spec to change as needed. Otherwise ask for the categories you need, to see their widgets in full: what each shows, its sizes, and each setting's allowed values and default.
4. Lay the widgets out on each screen's grid of 12 columns and 4 rows, counted from 1.

## Draft it

- Send the whole spec to `draft_dashboard`. If the check refuses it, the reply names every problem at once, each with its fix. Fix them all, then send it again.
- A note that a widget "needs a choice" names the setting to fill. Fill it, or ask the person.
- Give the person the view link, and tell them in a sentence that anyone with the link can view it, that signing in to RxIQ lets them save a copy, and that the draft expires 7 days after its last edit.
- Keep the edit key for changes in this conversation. Don't put it in anything meant for sharing, because it lets whoever holds it change the draft.

## Change it

- `edit_draft` adds widgets and screens and changes settings, titles, sizes, places and the dashboard's own fields. It never removes anything.
- `remove_from_draft` takes widgets or whole screens off by id. A draft keeps at least one screen.
- `replace_draft` swaps the whole layout for a new spec and keeps the same link and edit key.
- If you're unsure of the ids, or the draft came from earlier in the conversation, read it with `get_draft` first.
- A copy someone has already saved to their account doesn't change when the draft does. Say so if the person seems to expect it to.

## Example

"Make me a dashboard for tracking the switch from edoxaban to rivaroxaban in Norfolk and Suffolk ICB."

1. `search` for the ICB and both medicines.
2. `list_dashboard_widgets` with nothing, then the starter for that switch with the ICB as its area.
3. `draft_dashboard` with that spec, changed only where the request differs from the starter.
4. Reply with the view link, what the dashboard shows, and the sentence on sharing and expiry.
