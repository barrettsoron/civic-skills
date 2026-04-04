# Canadian RSS Feeds Reference

Two trusted Canadian news sources with open RSS feeds. No authentication required.

---

## CBC News

**Base URL:** `https://www.cbc.ca/rss/`
**Format:** RSS 2.0 (XML)
**Freshness:** Real-time as stories publish
**Auth:** None

### Key feeds

| Feed | URL |
|------|-----|
| Top Stories | `https://www.cbc.ca/cmlink/rss-topstories` |
| Canada | `https://www.cbc.ca/cmlink/rss-canada` |
| Politics | `https://www.cbc.ca/cmlink/rss-politics` |
| World | `https://www.cbc.ca/cmlink/rss-world` |
| Business | `https://www.cbc.ca/cmlink/rss-business` |
| Health | `https://www.cbc.ca/cmlink/rss-health` |
| Technology | `https://www.cbc.ca/cmlink/rss-technology` |
| Environment | `https://www.cbc.ca/cmlink/rss-environment` |
| Indigenous | `https://www.cbc.ca/cmlink/rss-indigenous` |

Full list at: `https://www.cbc.ca/rss/`

### Response fields

Standard RSS 2.0 fields per item:
- `title` — Headline
- `link` — Full article URL
- `description` — Article summary or lede
- `pubDate` — Publication date/time (RFC 822 format)
- `author` — Byline (not always present)
- `category` — Section tag(s)

### Fetching

Fetch the XML and parse it. CBC's RSS feeds do not require any special headers.

```
GET https://www.cbc.ca/cmlink/rss-politics
```

Returns a standard RSS XML document. Parse `<item>` elements for stories.

---

## The Tyee

**Base URL:** `https://thetyee.ca/`
**Format:** RSS 2.0 (XML)
**Freshness:** Real-time as stories publish
**Auth:** None
**Focus:** Independent journalism, primarily British Columbia and national progressive politics

### Feed URL

```
https://thetyee.ca/rss2.xml
```

A single feed covering all published stories. The Tyee does not publish per-section feeds.

### Response fields

Standard RSS 2.0:
- `title` — Headline
- `link` — Full article URL
- `description` — Article summary
- `pubDate` — Publication date/time
- `author` — Byline
- `category` — Section/tag

---

## Common patterns

**"What are CBC's top political stories today?"**

Fetch `https://www.cbc.ca/cmlink/rss-politics`, parse `<item>` elements, return `title`, `description`, and `link` for each.

**"What is The Tyee reporting on this week?"**

Fetch `https://thetyee.ca/rss2.xml`, filter items where `pubDate` is within the last seven days.

**"Find Canadian news coverage of [topic]"**

Fetch both feeds, filter item `title` and `description` for the topic keyword, return matching items with source attribution.

## Combining with other sources

For richer analysis, combine these RSS feeds with The Guardian API (for international context) or GDELT (for volume and tone trends). CBC and The Tyee give you Canadian editorial judgement; Guardian and GDELT give you scale and comparison.

## Gotchas

- RSS feeds return headlines and summaries only — they do not include full article text. To get the full text, you would need to fetch the linked article URL and parse the HTML, which may be subject to CBC's or The Tyee's terms of service.
- `pubDate` is in RFC 822 format (`Mon, 01 Jan 2024 12:00:00 +0000`). Parse it before comparing dates.
- CBC RSS feeds occasionally change their `cmlink` slugs — if a feed stops working, check `https://www.cbc.ca/rss/` for the current URL.
- The Tyee publishes less frequently than CBC (typically a handful of stories per day). For high-volume monitoring, weight CBC more heavily.
