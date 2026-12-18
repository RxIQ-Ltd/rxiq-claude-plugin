---
name: prescribing-dashboards
description: Use this skill when someone wants a dashboard, tracker, scorecard, visit pack or monitoring page for NHS prescribing in England. That includes following a switch from one medicine to another, a prescribing measure to improve, an ICB's prescribing budget or savings position, a pack for a practice visit or a PCN review, a medicine or class to watch, or an overview of an ICB's, PCN's or practice's prescribing. Use it too when they want to change, extend or mend a dashboard already drafted in the conversation. It sends Claude to RxIQ's own guide for building dashboards, and covers what the guide leaves to the conversation: aims and dates the person never set, figures that undercut the request, and the figures in the reply.
---

# Building prescribing dashboards with RxIQ

RxIQ makes a draft dashboard and gives back a view link and an edit key. Nobody needs to sign in.

## Read the guide first

Before you draft, call `list_dashboard_widgets` with nothing. It answers with RxIQ's guide to building a dashboard, the guidance RxIQ's own typed box drafts with: how to work with the tools, the area, period and prescribers, looking at the figures first, what to draw, the medicine groups, the charts and ready-made questions with their settings, how to lay out and colour the page, what to check in the look, and how to reply.

- Call it once in each conversation before the first draft, and follow it. It changes as RxIQ does, so never build from memory of an earlier one.
- Where this skill and the guide differ, the guide wins.
- Every answer that changes a draft ends with the look: a picture of the draft as the person will see it, and its rows as measured. Look at the picture and fix what it shows, as the guide says.

## What the guide leaves to you

- **Aims, dates and plans are the person's.** An aim, a start date, a baseline and a list of actions belong to the person. Use theirs if they gave them. Never make one up: leave out are-we-getting-to-our-aim, an `aim` comparison and the actions list until they give one, and offer to add it.
- **When the figures undercut the request.** If `look_at_figures`, `list_switches` or `get_measures` show the request rests on something that isn't so (the medicine is moving to a third option, the area is already among the most favourable, the switch is nearly done), build what was asked, draw the other thing too if a widget can, and say so plainly in your reply.
- **Figures in the reply follow the prescribing-questions skill.** Name the months they cover. A measure's rank among ICBs is "12th of 36", never a percentile, and measures aren't adjusted for need. A budget's baseline is RxIQ's forecast for the year, not the ICB's agreed budget. Non-GP figures are estimates.
- **A draft read back can go straight back.** `get_draft` gives each ready-made widget by its question, so a draft read back can be sent to `replace_draft` as it is, and a widget changed by giving its question again.

## Example

"We're moving patients from edoxaban to rivaroxaban in Cheshire and Merseyside. Can I have a dashboard to track it?"

1. `list_dashboard_widgets`, then work through its steps: `search` for the ICB and both medicines, `list_measures` for edoxaban, `list_switches` for the pair in the ICB, then `look_at_figures` on the charts you have in mind. Is edoxaban's fall going to rivaroxaban, or to another anticoagulant?
2. No aim was given, so no aim widget and no aim line.
3. `draft_dashboard` with the whole spec, read the notes and the look, and fix what they show.
4. Reply as the guide says, with what the anticoagulant figures showed, and offer to add their aim and date.
