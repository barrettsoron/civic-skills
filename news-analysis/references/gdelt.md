# GDELT Reference

**Source:** The GDELT Project — Global Database of Events, Language, and Tone
**Auth:** None
**Freshness:** Updates every 15 minutes
**Coverage:** January 1979 to present; 65+ languages

GDELT has two distinct interfaces. Use the **DOC 2.0 API** for searching news article text. Use the **Event Database** for structured event data and long-term trend analysis.

---

## Interface 1: GDELT DOC 2.0 API (article search)

**Base URL:** `https://api.gdeltproject.org/api/v2/doc/doc`

Searches across the global news media monitored by GDELT. Returns articles, images, and TV clips.

### Parameters

| Parameter | Description | Example |
|-----------|-------------|---------|
| `query` | Search terms (AND/OR/NOT supported) | `query=housing+canada` |
| `mode` | Output type | `mode=artlist` (article list) |
| `maxrecords` | Max results (max 250) | `maxrecords=50` |
| `startdatetime` | Start (YYYYMMDDHHMMSS) | `startdatetime=20240101000000` |
| `enddatetime` | End (YYYYMMDDHHMMSS) | `enddatetime=20241231235959` |
| `sourcelang` | Filter by language | `sourcelang=english` |
| `sourcecountry` | Filter by source country | `sourcecountry=canada` |
| `format` | Response format | `format=json` |

### Example: find English-language Canadian articles on housing

```
https://api.gdeltproject.org/api/v2/doc/doc?query=housing%20affordability&mode=artlist&maxrecords=50&sourcelang=english&sourcecountry=canada&format=json&startdatetime=20240101000000&enddatetime=20241231235959
```

### Mode options

| Mode | Returns |
|------|---------|
| `artlist` | List of matching articles with URLs, titles, dates |
| `timelinevolume` | Article volume over time (good for trend analysis) |
| `timelinetone` | Average tone over time |
| `tonechart` | Tone distribution |

### Tone values

GDELT assigns a tone score to each article:
- Positive values = more positive tone
- Negative values = more negative/critical tone
- Range is roughly -10 to +10

Useful for comparing how different countries or sources cover the same topic.

---

## Interface 2: GDELT Event Database

**CSV files:** `http://data.gdeltproject.org/events/`

Updated every 15 minutes. Each file covers one 15-minute window.

Daily exports:
`http://data.gdeltproject.org/events/{YYYYMMDD}.export.CSV.zip`

**Note:** GDELT's data files are served over HTTP, not HTTPS. This is a known infrastructure limitation of the project. Some agents or HTTP libraries may require explicit configuration to allow HTTP requests — plan for this if you encounter connection errors.

### Event encoding: CAMEO codes

GDELT encodes events using the Conflict and Mediation Event Observations (CAMEO) taxonomy. Key categories:

| Code range | Category |
|------------|----------|
| 01 | Make public statement |
| 02 | Appeal |
| 03 | Express intent to cooperate |
| 04 | Consult |
| 05 | Engage in diplomatic cooperation |
| 10 | Demand |
| 11 | Disapprove |
| 13 | Threaten |
| 14 | Protest |
| 18 | Assault |
| 19 | Fight |
| 20 | Use unconventional mass violence |

Full codebook: `http://data.gdeltproject.org/documentation/GDELT-Event_Codebook-V2.0.pdf`

### Key fields (Event Database CSV)

| Field | Description |
|-------|-------------|
| `GLOBALEVENTID` | Unique event ID |
| `SQLDATE` | Date (YYYYMMDD) |
| `Actor1Name` | First actor (country, organisation, or person) |
| `Actor2Name` | Second actor |
| `EventCode` | CAMEO event code |
| `GoldsteinScale` | Conflict/cooperation score (-10 to +10) |
| `AvgTone` | Average tone of source articles |
| `ActionGeo_CountryCode` | Where the event occurred |
| `SOURCEURL` | URL of the source article |

---

## Common patterns

**"Track coverage of [topic] over the past year"**

Use DOC 2.0 API with `mode=timelinevolume`:
```
?query={topic}&mode=timelinevolume&format=json&startdatetime=20230101000000&enddatetime=20231231235959
```

**"Compare how Canadian vs. US media covers [topic]"**

Run two DOC 2.0 queries: one with `sourcecountry=canada`, one with `sourcecountry=unitedstates`. Compare `timelinetone` results.

**"Find international news coverage of a Canadian political event"**

```
?query={event+keywords}&mode=artlist&sourcelang=english&format=json
```

Remove `sourcecountry` to get all English-language sources globally.

## Gotchas

- GDELT monitors a very large number of sources but is not exhaustive — it over-represents English-language and web-accessible media.
- CAMEO codes require careful interpretation; the same underlying event can be coded differently by different analysts.
- The DOC 2.0 API has no formal rate limit but should not be hammered. Build in pauses between requests for large queries.
- `timelinevolume` is useful for spotting when a story spiked — combine with `artlist` to find what was being published at that moment.
- Tone scores are algorithmic and imperfect — treat them as a signal, not a verdict.
