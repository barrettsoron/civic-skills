---
name: canadian-civic-data
description: Query Canadian public data sources using plain language. Find your MP,
  look up how Parliament voted on a bill, track lobbying activity, or get election
  results and campaign finance data. No API keys required. Use when asked about
  Canadian MPs, ridings, bills, votes, Hansard, lobbyists, election results, or
  electoral districts.
license: MIT
compatibility: Works with any agentskills-compatible agent. Requires internet access.
  No API keys needed.
model: sonnet
color: green
metadata:
  author: barrettsoron
  version: "1.0"
  tags: canada, civic, open-data, politics, research
---

# Canadian Civic Data

Query five open Canadian data sources using plain language. All sources are freely accessible — no API keys required.

## Operation Router

| What the user wants | Source | Load |
|---------------------|--------|------|
| Who is my MP / local elected officials | Represent API | [references/represent.md](references/represent.md) |
| How an MP voted / Hansard debates | openparliament.ca | [references/openparliament.md](references/openparliament.md) |
| A specific bill / committee evidence | LEGISinfo | [references/legisinfo.md](references/legisinfo.md) |
| Who is lobbying on a topic | Lobbying Registry | [references/lobbying.md](references/lobbying.md) |
| Election results / campaign finance | Elections Canada | [references/elections-canada.md](references/elections-canada.md) |

Load only the reference file you need. Read it before making any API calls.

## Gotchas

- Represent API returns officials at all levels of government (federal, provincial, municipal) — clarify with the user which level they want if ambiguous.
- openparliament.ca covers debates from 1994 onward; LEGISinfo covers bills from the 37th Parliament (2001) onward. For earlier records, direct the user to the Library of Parliament.
- Elections Canada data is updated weekly for financial reporting; candidate lists may lag during transitions between elections.
- Lobbying Registry data is updated monthly — it reflects registrations and communication reports, not real-time activity.
- Postal codes in Canada use the format `A1A 1A1` (with space). The Represent API accepts both formats.
