# Civic Skills

> **Early days.** This project is new and actively looking for contributors. Most API endpoints haven't been tested against real use cases yet, several integrations are still being built, and the scope is wide open. If you work with civic data and want to help build something useful — this is the right moment to get involved.

Agent skills for public data, news, and Canadian civic information — built on the [Agent Skills open format](https://agentskills.io/home).

Public data is a civic right. These skills make it accessible through plain language, without needing to know SQL, APIs, or data science. The intended audience is journalists, researchers, advocates, public servants, students, and anyone curious about how power works.

## Who this is for

- Journalists tracking legislation, lobbying, or election finances
- Researchers analysing political discourse or electoral data
- Advocates monitoring how their representatives vote
- Public servants looking for quick access to open government data
- Students learning to engage with civic information

## What this is not

These skills use only open, publicly available data sources and honour their terms of service. They are not tools for surveillance, mass scraping, or circumventing access controls.

## Compatible agents

These skills follow the [agentskills.io open format](https://agentskills.io/home) and work with any compatible agent — including Claude Code, Gemini CLI, Cursor, GitHub Copilot, Goose, Roo Code, and [30+ others](https://agentskills.io/clients).

## Install

Clone this repository, then copy the skill folder(s) you want into your agent's skills directory. For most agents, that's `~/.claude/skills/` — check your agent's documentation at [agentskills.io/clients](https://agentskills.io/clients) for the exact path.

```bash
git clone https://github.com/barrettsoron/civic-skills.git
cp -r civic-skills/canadian-civic-data ~/.claude/skills/
cp -r civic-skills/news-analysis ~/.claude/skills/
```

## Skills

### canadian-civic-data

Query Canadian public data using plain language. No API keys required.

**Example prompts:**
- "Who is my MP for postal code V5K 1A1?"
- "How did the NDP vote on Bill C-59?"
- "Who is lobbying the federal government on climate policy?"
- "What were the campaign finance totals in the last federal election?"

[Read more →](canadian-civic-data/README.md)

### news-analysis

Search and analyse news coverage across The Guardian, GDELT, CBC, and The Tyee.

**Example prompts:**
- "Find Guardian articles about the opioid crisis from the last six months."
- "How has coverage of housing affordability changed over the past year?"
- "What are CBC's top political stories today?"
- "Track international coverage of the BC wildfire season."

[Read more →](news-analysis/README.md)

## Get involved

This project is just getting started and the most useful thing you can do right now is use it and tell us what breaks. The codebase is small and the structure is straightforward — it's a good time to contribute before conventions calcify.

**What's most needed right now:**

- **Test a skill against a real use case** — most API endpoints haven't been verified in the wild. If something works (or doesn't), open an issue.
- **Add a reference file** — if you know a Canadian public data source that belongs here, add it under `references/` and update the operation router in `SKILL.md`.
- **Propose a new skill** — open an issue with the data source, intended audience, and a few example prompts before writing code.
- **Fix documentation** — unclear install steps, missing examples, outdated endpoints. PRs welcome without an issue.

Read [CONTRIBUTING.md](CONTRIBUTING.md) for format conventions and the PR checklist. If you're not sure where to start, check the [open issues](https://github.com/barrettsoron/civic-skills/issues) or open one describing what you'd like to work on.

This project has a [Code of Conduct](CODE_OF_CONDUCT.md). The short version: good faith, plain language, no surveillance tools.

---

Built on the [Agent Skills open format](https://agentskills.io/home) — a simple, open standard for giving AI agents new capabilities.
