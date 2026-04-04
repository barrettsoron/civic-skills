# canadian-civic-data

Query Canadian public data using plain language. No API keys required.

This skill connects your AI agent to five open Canadian data sources — letting you find your MP, look up parliamentary votes, track lobbying activity, and access election results without writing a single line of code.

**Audience:** Journalists, researchers, advocates, public servants, and anyone interested in how Canadian democracy works.

## Install

Copy this folder into your agent's skills directory. For most agents:

```bash
cp -r canadian-civic-data ~/.claude/skills/
```

Check [agentskills.io/clients](https://agentskills.io/clients) for the correct path for your agent.

## Example prompts

- "Who is my MP for postal code M5H 2N2?"
- "How did the Bloc Québécois vote on Bill C-21?"
- "Which companies are registered to lobby the federal government on oil and gas?"
- "What were the NDP's total campaign expenses in the 2021 federal election?"
- "Find the committee transcript where the Minister of Health testified about pharmacare."

## Data sources

| Source | What it covers | Auth |
|--------|---------------|------|
| [Represent API](https://represent.opennorth.ca/) | Elected officials by postal code, electoral districts | None |
| [openparliament.ca](https://openparliament.ca/api/) | MPs, votes, bills, Hansard debates (1994–) | None |
| [LEGISinfo](https://www.parl.ca/legisinfo/) | Bills, committee proceedings, Senate + House (2001–) | None |
| [Lobbying Registry](https://lobbycanada.gc.ca/en/open-data/) | Lobbyist registrations, DPOH communications | None |
| [Elections Canada](https://open.canada.ca/data/en/organization/elections) | Candidate lists, results, campaign finances | None |

---

Part of [civic-skills](https://github.com/barrettsoron/civic-skills) — built on the [Agent Skills open format](https://agentskills.io/home).
