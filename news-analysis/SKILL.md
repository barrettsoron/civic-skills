---
name: news-analysis
description: Search and analyse news coverage using The Guardian API, the GDELT
  global events database, and Canadian RSS feeds from CBC and The Tyee. Find articles
  by topic, track how a story has evolved over time, or analyse coverage patterns
  across sources and languages. Use when asked to find news, track a story, analyse
  coverage, or monitor a topic in the media. Guardian requires a free API key
  (60-second signup at open-platform.theguardian.com). GDELT and RSS feeds need
  no authentication.
license: MIT
compatibility: Works with any agentskills-compatible agent. Requires internet access.
  Guardian API key needed (free tier available). GDELT and RSS feeds are fully open.
model: sonnet
color: blue
metadata:
  author: barrettsoron
  version: "1.0"
  tags: news, journalism, research, media, guardian, gdelt, canada
---

# News Analysis

Search and analyse news coverage across four sources. Start with The Guardian for most research tasks — its full-text access is rare among news APIs. Use GDELT for cross-language or longitudinal analysis.

## Operation Router

| What the user wants | Source | Load |
|---------------------|--------|------|
| Find / search articles (full text) | The Guardian | [references/guardian.md](references/guardian.md) |
| Global event tracking / cross-language analysis | GDELT | [references/gdelt.md](references/gdelt.md) |
| Canadian headlines (CBC, The Tyee) | RSS feeds | [references/canadian-rss.md](references/canadian-rss.md) |

Load only the reference file you need. Read it before making any API calls.

## Gotchas

- The Guardian's free tier allows 500 calls/day. For bulk research, use date ranges and specific section filters to stay within limits.
- GDELT is powerful but complex — it encodes events using a classification system (CAMEO codes). Read references/gdelt.md carefully before querying.
- CBC and The Tyee offer RSS only — there is no JSON API. Parse the XML feed directly or use a feed reader library.
- GDELT updates every 15 minutes but its DOC 2.0 API searches article text, not the raw event database. These are two distinct interfaces; the reference file covers both.
- The Guardian's `show-fields=body` parameter returns full article text — this is unusual and valuable. Always include it for research tasks.
