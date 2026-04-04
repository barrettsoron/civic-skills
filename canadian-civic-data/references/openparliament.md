# openparliament.ca API Reference

**Base URL:** `https://api.openparliament.ca`
**Auth:** None (set `User-Agent` header with your app name as courtesy)
**Format:** JSON
**Coverage:** 35th Parliament (1994) to present

## Key endpoints

### Politicians

```
GET /politicians/
```

Returns all current and historical MPs. Filterable by `current=true`.

```
GET /politicians/jagmeet-singh/
```

Returns full profile for a single MP by slug (hyphenated name).

**Fields:** name, party, riding, province, current, image, roles, links

### Votes

```
GET /votes/
```

Returns all recorded votes. Supports filtering:
- `?session=44-1` — votes in a specific session
- `?politician_url=/politicians/jagmeet-singh/` — votes by a specific MP

```
GET /votes/44-1/123/
```

A single vote (session/number). Includes bill reference, description, and result.

```
GET /votes/44-1/123/ballots/
```

How each MP voted on a specific vote. Returns array with `politician`, `ballot` (Yes/No/Paired/Didn't vote).

### Bills

```
GET /bills/
```

Returns bills. Filterable by `?session=44-1`.

```
GET /bills/44-1/C-59/
```

A single bill by session and number.

### Debates (Hansard)

```
GET /debates/
```

Returns debate records (full House sitting days).

```
GET /debates/2024-03-15/
```

Debate for a specific date. Returns structured text with speaker attribution.

### Search

```
GET /search/?q=pharmacare&type=debate
```

Full-text search across debates. `type` can be `debate`, `bill`, `politician`.

## Common patterns

**"How did [MP] vote on [bill]?"**

1. Find the bill: `GET /bills/?session=44-1` — search for bill number
2. Find the vote associated with the bill via the bill's `votes` field
3. Get ballots: `GET /votes/{session}/{number}/ballots/?politician_url=/politicians/{slug}/`

**"What did [MP] say about [topic]?"**

```
GET /search/?q={topic}&politician=/politicians/{slug}/&type=debate
```

**"How did the NDP vote on a bill?"**

Get all ballots for the vote, filter `ballot` by MPs whose `party_name` is `NDP`.

## Session codes

Format is `{parliament}-{session}`. Current (as of April 2026): `45-1` (45th Parliament, formed after the April 2025 federal election)

Previous: `44-1`, `43-2`, `43-1`, `42-1`, etc.

## Pagination

All list endpoints support `?limit=` and `?offset=`. Default limit is 20. Check the `pagination` object in the response for `next` and `previous` URLs.

## Bulk data

A full PostgreSQL database dump is available at:
`https://openparliament.ca/data-download/`

Useful for large-scale research that would exceed reasonable API usage.
