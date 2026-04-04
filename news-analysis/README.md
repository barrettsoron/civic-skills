# news-analysis

Search and analyse news coverage using The Guardian, GDELT, CBC, and The Tyee.

This skill gives your AI agent access to four news sources — from full-text article search to global event tracking to Canadian independent journalism — for research, advocacy monitoring, and media analysis.

**Audience:** Journalists, researchers, communications professionals, and advocates tracking how issues are covered.

## Install

Copy this folder into your agent's skills directory. For most agents:

```bash
cp -r news-analysis ~/.claude/skills/
```

Check [agentskills.io/clients](https://agentskills.io/clients) for the correct path for your agent.

## API key (Guardian only)

The Guardian API requires a free key. Sign up at [open-platform.theguardian.com](https://open-platform.theguardian.com) — takes about 60 seconds. All other sources in this skill are fully open.

## Example prompts

- "Find Guardian articles about the opioid crisis from the last six months."
- "How has media coverage of housing affordability changed over the past year?"
- "What are CBC's top political stories today?"
- "Track international news coverage of the BC wildfire season using GDELT."
- "What is The Tyee reporting on this week?"

## Data sources

| Source | What it covers | Auth |
|--------|---------------|------|
| [The Guardian](https://open-platform.theguardian.com/) | Full-text articles, 2.7M+ pieces, searchable by topic/date/section | Free key |
| [GDELT](https://www.gdeltproject.org/) | Global events database, 65 languages, updates every 15 min (1979–) | None |
| [CBC News](https://www.cbc.ca/rss/) | Canadian headlines across sections (Politics, National, etc.) | None (RSS) |
| [The Tyee](https://thetyee.ca/RSS/) | Independent Canadian journalism, BC-focused | None (RSS) |

---

Part of [civic-skills](https://github.com/barrettsoron/civic-skills) — built on the [Agent Skills open format](https://agentskills.io/home).
