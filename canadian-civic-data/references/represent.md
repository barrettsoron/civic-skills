# Represent API Reference

**Base URL:** `https://represent.opennorth.ca`
**Auth:** None
**Rate limit:** 60 requests/minute (86,400/day)
**Format:** JSON

## Key endpoints

### Find representatives by postal code

**Use the `/postcodes/` endpoint** — it reliably returns all representatives, boundaries, and coordinates for a postal code in a single call. The `/representatives/?postal_code=` endpoint has known pagination issues that can return unrelated results.

```
GET /postcodes/V6G2A6/
```

Returns federal MP, provincial MLA, municipal councillors and mayor, riding names, and lat/long — all in one response. Postal code must be 6 characters, no space.

**Important:** The `sets` parameter on the `/representatives/` endpoint filters by government level, but should not be relied on for postal code lookups:
- `sets=house-of-commons` — federal MPs only
- `sets=bc-legislature` — BC MLAs
- Omit `sets` to get all levels

Use `sets` only when querying `/representatives/` by name or boundary, not by postal code.

### Find electoral boundaries

```
GET /boundaries/?contains=45.4215,-75.6972
```

Returns all boundaries (federal, provincial, municipal) that contain a given latitude/longitude.

```
GET /boundaries/federal-electoral-districts/
```

Returns all federal ridings with geometry.

```
GET /boundaries/federal-electoral-districts/ottawa-centre/
```

Returns a single riding by slug.

### Search candidates

```
GET /candidates/?election=federal-2021&riding=ottawa-centre
```

**Note:** Candidate data may be incomplete during electoral transitions. Verify against Elections Canada if precision matters.

### Search by name

```
GET /representatives/?last_name=Singh&sets=house-of-commons
```

## Response fields (representatives)

| Field | Description |
|-------|-------------|
| `name` | Full name |
| `elected_office` | E.g., "MP", "MLA", "Councillor" |
| `party_name` | Political party |
| `email` | Contact email |
| `phone` | Primary phone |
| `district_name` | Riding or ward name |
| `boundary_url` | Link to boundary geometry |
| `photo_url` | Headshot (if available) |
| `offices` | Array of office locations |

## Common patterns

**"Who is my MP?" / "Who are all my elected representatives?"**
```
GET /postcodes/{POSTAL_CODE}/
```
Returns MP, MLA, mayor, and councillors in one call. Parse the response for `elected_office: "MP"` to isolate the federal representative.

**"What riding am I in?"**
```
GET /boundaries/federal-electoral-districts/?contains={LAT},{LNG}
```

## Gotchas

- Always use the `/postcodes/{CODE}/` endpoint for postal code lookups — no space in the code (e.g., `V6G2A6` not `V6G 2A6`). The `/representatives/?postal_code=` endpoint has pagination issues and may return unrelated results.
- Postal codes must be 6 characters — FSAs (3-character codes like `V6A`) will not return useful results.
- Some municipalities are not covered — coverage is best for federal and major provincial bodies
- The `sets` slug for provincial bodies uses the province name (e.g., `bc-legislature`, `alberta-legislature`)
- Data for new boundaries after redistribution may lag a few months

## Data download

Full boundary shapefiles and representative lists are available at:
`https://represent.opennorth.ca/data/`
