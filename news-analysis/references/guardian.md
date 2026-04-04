# The Guardian API Reference

**Base URL:** `https://content.guardianapis.com`
**Auth:** Free API key — sign up at https://open-platform.theguardian.com
**Rate limit:** 12 calls/second, 500 calls/day (free tier)
**Coverage:** Full Guardian archive, 2.7M+ articles

## Authentication

Pass your key as a query parameter on every request:
```
?api-key=YOUR_KEY_HERE
```

## Key endpoints

### Search articles

```
GET /search?q={query}&api-key={key}
```

Returns articles matching the query. This is the primary endpoint for research.

**Essential parameters:**

| Parameter | Description | Example |
|-----------|-------------|---------|
| `q` | Search query (AND/OR/NOT supported) | `q=opioid+AND+canada` |
| `section` | Limit to a section | `section=world` |
| `from-date` | Start date (YYYY-MM-DD) | `from-date=2024-01-01` |
| `to-date` | End date (YYYY-MM-DD) | `to-date=2024-12-31` |
| `order-by` | `relevance` or `newest` or `oldest` | `order-by=newest` |
| `show-fields` | Comma-separated fields to include | `show-fields=body,byline,wordcount` |
| `page-size` | Results per page (max 200) | `page-size=50` |
| `page` | Page number for pagination | `page=2` |

**Always include `show-fields=body` for research** — this returns the full article text, which is rare among news APIs.

```
GET /search?q=housing+affordability+canada&from-date=2023-01-01&show-fields=body,byline,headline&order-by=newest&api-key={key}
```

### Browse sections

```
GET /sections?api-key={key}
```

Returns all section slugs. Useful for scoping searches. Key sections:
- `world` — international news
- `politics` — UK politics (note: Guardian is UK-based)
- `us-news` — US coverage
- `environment` — climate, nature
- `society` — social policy
- `business` — economics, finance

### Browse tags

```
GET /tags?q={keyword}&api-key={key}
```

Tags are more precise than sections. Find the right tag, then filter by it:

```
GET /search?tag=world/canada&show-fields=body&api-key={key}
```

```
GET /search?tag=society/housing&from-date=2023-01-01&api-key={key}
```

### Get a single article

```
GET /{article-path}?show-fields=body&api-key={key}
```

The article path comes from the `id` field in search results (e.g., `world/2024/mar/15/canada-housing`).

## Response structure

```json
{
  "response": {
    "status": "ok",
    "total": 1234,
    "pageSize": 10,
    "currentPage": 1,
    "pages": 124,
    "results": [
      {
        "id": "world/2024/mar/15/canada-housing",
        "type": "article",
        "sectionId": "world",
        "webTitle": "Article headline here",
        "webPublicationDate": "2024-03-15T12:00:00Z",
        "webUrl": "https://www.theguardian.com/...",
        "fields": {
          "headline": "Article headline here",
          "body": "<full article HTML>",
          "byline": "Author Name"
        }
      }
    ]
  }
}
```

## Common patterns

**"Find articles about [topic] from the last six months"**
```
/search?q={topic}&from-date={six months ago}&show-fields=body,headline,byline&order-by=newest
```

**"How has coverage of [topic] changed over time?"**

Run the same query with different date ranges and compare article counts (use `total` from the response) or analyse the body text for tone and framing.

**"Find all articles in the [section] section about [topic]"**
```
/search?q={topic}&section={section}&show-fields=body
```

## Gotchas

- The Guardian is a UK-based publication. Its "politics" section covers UK politics. Use `tag=world/canada` or include "canada" in your query for Canadian stories.
- `body` is returned as HTML, not plain text. Strip tags before analysing or presenting.
- The 500 calls/day limit resets at midnight UTC.
- `show-fields=all` returns every available field, which includes body text — useful for exploration but verbose.
- Queries with special characters should be URL-encoded.
