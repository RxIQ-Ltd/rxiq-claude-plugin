# RxIQ plugin for Claude

[RxIQ](https://rxiq.co.uk) analyses NHS England's primary care prescribing for medicines optimisation teams. This plugin connects Claude to RxIQ and gives it skills for using it.

## What it contains

- **The RxIQ connector** (`.mcp.json`): RxIQ's remote MCP server at `https://rxiq.co.uk/mcp`. It needs no account and no sign-in. It gives Claude nineteen tools: fourteen that read RxIQ's data, its guide to building dashboards or a draft, and five that make and change anonymous dashboard drafts on rxiq.co.uk.
- **Two skills** (`skills/`):
  - `prescribing-questions`: finding medicine and place codes, choosing the right tool, comparing places fairly per 1,000 patients, and passing on the caveats behind each figure.
  - `prescribing-dashboards`: drafting a dashboard by RxIQ's own guide, which the connector gives, with what the guide leaves to the conversation: the person's own aims and dates, and the figures in the reply.

## Install

In Claude Code:

```
/plugin install rxiq --marketplace rxiq-ltd/rxiq-claude-plugin
```

On older versions of Claude Code, add the marketplace first, then install from it:

```
/plugin marketplace add rxiq-ltd/rxiq-claude-plugin
/plugin install rxiq@rxiq
```

In claude.ai or the Claude desktop app, go to Customize, then Plugins, choose Add, then Add marketplace, and enter `rxiq-ltd/rxiq-claude-plugin`. The plugin's page lists the RxIQ connector under Connectors: add it there if Claude doesn't connect it for you.

## What it runs, sends and fetches

The plugin runs nothing on your computer. The skills are written instructions only.

When Claude uses a tool, it sends RxIQ the request it needs answered, such as a medicine name, a practice code or a month, or a dashboard layout when you ask for a dashboard. RxIQ answers with figures and links to the pages they come from, and with a picture of a dashboard draft each time it changes. RxIQ doesn't receive your conversation, your name or your Claude account. RxIQ logs each request, with the name and version Claude reports, for up to 400 days, and keeps a dashboard draft for 7 days after its last edit. Please don't put personal information in your questions. See the [privacy policy](https://rxiq.co.uk/privacy).

## The data

The figures are the NHS Business Services Authority's aggregate prescribing data, published under the Open Government Licence, with Drug Tariff prices, clinical measures, finance positions and RxIQ's intelligence reports. There is no patient-level data. RxIQ is for reviewing prescribing across practices and areas. It isn't clinical advice and isn't for decisions about individual patients. Assistants can misread or misstate figures, so check important ones against the RxIQ page each answer links to.

## More

- How the connector works, and questions to try: https://rxiq.co.uk/connect
- Terms: https://rxiq.co.uk/terms
- Support: contact@rxiq.co.uk

Licensed under the MIT License.
