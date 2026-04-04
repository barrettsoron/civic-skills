# LEGISinfo Reference

**Source:** Official Parliament of Canada legislative database
**Auth:** None
**Coverage:** 37th Parliament (2001) to present — Senate and House of Commons
**Format:** JSON and XML via ourcommons.ca open data

## Access methods

LEGISinfo does not expose a REST API directly. Data is accessed through two routes:

### 1. ourcommons.ca Open Data (preferred for structured data)

**Base URL:** `https://www.ourcommons.ca/en/open-data`

Download datasets directly:
- Members of Parliament (current and historical)
- Bills and their status
- Committee memberships and reports
- Hansard (House debates) in XML

Available formats: CSV, XML, JSON

**Bills dataset:**
`https://www.ourcommons.ca/en/open-data` → navigate to "Bills" → download JSON or XML

### 2. LEGISinfo website with structured URLs

```
https://www.parl.ca/legisinfo/en/bill/{session}/{bill-number}
```

Example:
```
https://www.parl.ca/legisinfo/en/bill/44-1/c-59
```

Returns full bill details: sponsor, status, timeline, text links, committee referrals.

### 3. Committee evidence (Hansard)

Committee transcripts are available through:
```
https://www.ourcommons.ca/en/parliamentary-business/committees
```

And as structured XML at:
```
https://www.ourcommons.ca/Content/Committee/441/{committee-acronym}/Evidence/
```

Replace `{committee-acronym}` with e.g. `HESA` (Health), `FINA` (Finance), `JUST` (Justice).

## Bill status codes

| Status | Meaning |
|--------|---------|
| At first reading | Introduced |
| At second reading | Debate on principle |
| In committee | Clause-by-clause review |
| At report stage | Amendments from committee |
| At third reading | Final vote in originating chamber |
| At Senate / At House | In second chamber |
| Royal Assent | Passed into law |
| Defeated / Withdrawn | Did not pass |

## Session codes

Format: `{parliament}-{session}` e.g. `44-1`

## Common patterns

**"Find Bill C-59 from the 44th Parliament"**

```
https://www.parl.ca/legisinfo/en/bill/44-1/c-59
```

**"Get the current status of all bills in a session"**

Download from ourcommons.ca open data, filter by `ParliamentNumber` and `SessionNumber`.

**"Find committee evidence on pharmacare"**

Navigate to HESA (Health committee) evidence: 
```
https://www.ourcommons.ca/Content/Committee/441/HESA/Evidence/
```

Then search within the XML files for relevant keywords.

## Gotchas

- Bill numbers reset each Parliament. Bill C-48 in the 44th Parliament is a different bill than C-48 in the 43rd.
- Senate bills begin with `S-` (e.g., `S-4`); House bills begin with `C-` (e.g., `C-59`).
- Private Members' Bills are numbered C-200 and above (House) and S-200 and above (Senate). There is no upper cap — bills can reach C-350, C-400, etc.
- Government bills are C-1 to C-99 (House) and S-1 to S-99 (Senate).
- Committee acronyms are standardized but differ by parliament — always verify the current acronym before querying.
