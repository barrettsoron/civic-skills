# Represent API Reference

**Base URL:** `https://represent.opennorth.ca`
**Auth:** None
**Rate limit:** 60 requests/minute (86,400/day)
**Format:** JSON

## Key endpoints

### Find representatives by postal code

```
GET /representatives/?postal_code=V5K1A1
```

Returns elected officials at all levels of government for that postal code. The response includes name, party, email, phone, and the boundary they represent.

**Important:** The `sets` parameter filters by government level:
- `sets=house-of-commons` — federal MPs only
- `sets=ontario-legislature` — Ontario MPPs
- `sets=toronto-city-council` — Toronto councillors
- Omit `sets` to get all levels

```
GET /representatives/?postal_code=V5K1A1&sets=house-of-commons
```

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

**"Who is my MP?"**
```
GET /representatives/?postal_code={POSTAL_CODE}&sets=house-of-commons
```

**"Who are all my elected representatives?"**
```
GET /representatives/?postal_code={POSTAL_CODE}
```

**"What riding am I in?"**
```
GET /boundaries/federal-electoral-districts/?contains={LAT},{LNG}
```

## Gotchas

- Postal codes should have no space, or with a space — both work: `V5K1A1` or `V5K 1A1`
- Some municipalities are not covered — coverage is best for federal and major provincial bodies
- The `sets` slug for provincial bodies uses the province name (e.g., `bc-legislature`, `alberta-legislature`)
- Data for new boundaries after redistribution may lag a few months

## Data download

Full boundary shapefiles and representative lists are available at:
`https://represent.opennorth.ca/data/`
