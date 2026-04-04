# Lobbying Registry Reference

**Source:** Office of the Commissioner of Lobbying of Canada
**Auth:** None (open data)
**Format:** CSV download via the Open Government Portal
**Freshness:** Communication reports updated monthly; registrations updated on filing

## Access methods

### Open Government Portal (bulk download)

**Registrations dataset:**
`https://open.canada.ca/data/en/dataset/70ef2117-1095-4d77-80eb-b87f2bada2a4`

Download the CSV for all active and historical registrations.

**Communication reports dataset:**
`https://open.canada.ca/data/en/dataset/4e4fe3c6-3f2e-4f42-a893-e4da4e8e7edb`

Records of oral and arranged communications between lobbyists and Designated Public Office Holders (DPOHs).

### Registry search interface

For targeted lookups, the web interface is faster:
`https://lobbycanada.gc.ca/app/secure/ocl/lrs/do/guest`

Searchable by: lobbyist name, organisation, subject matter, DPOH, government institution, date range.

## Key fields (registration CSV)

| Field | Description |
|-------|-------------|
| `RegistrationId` | Unique registration ID |
| `RegistrantLastName` / `RegistrantFirstName` | Lobbyist name |
| `OrganisationName` | The organisation the lobbyist represents |
| `RegistrationType` | `consultant` or `in-house` |
| `SubjectMatter` | Topics the lobbying covers |
| `GovernmentInstitution` | Which departments/agencies are being lobbied |
| `RegistrationStatus` | `Active` or `Inactive` |
| `EffectiveDate` / `EndDate` | Registration period |

## Key fields (communication reports CSV)

| Field | Description |
|-------|-------------|
| `CommunicationId` | Unique report ID |
| `RegistrationId` | Links back to the registration |
| `LobbyistFullName` | Who communicated |
| `DPOHFullName` | The public office holder contacted |
| `DPOHTitle` | Their title (e.g., "Minister of Finance") |
| `GovernmentInstitution` | Which department |
| `CommunicationDate` | When the communication occurred |
| `SubjectMatter` | Topics discussed |

## Common patterns

**"Who is lobbying on climate change?"**

Download the registrations CSV and filter `SubjectMatter` for rows containing "environment", "climate", or "carbon".

**"Which companies are lobbying the Minister of Finance?"**

Download communication reports CSV and filter `DPOHTitle` for "Minister of Finance".

**"Is [company] registered to lobby the federal government?"**

Filter the registrations CSV by `OrganisationName`. Check `RegistrationStatus` for `Active`.

**"What has [lobbyist] been doing?"**

Filter communication reports by `LobbyistFullName` and sort by `CommunicationDate`.

## Gotchas

- Communication reports reflect oral and arranged communications — written submissions are not captured here.
- The registry covers federal lobbying only. Provincial registries are separate and vary by province.
- "Consultant" lobbyists are hired guns working for multiple clients; "in-house" lobbyists are employees of an organisation.
- A single registration can cover multiple subject matters and government institutions — read the full record.
- Monthly updates mean recent communications (within the past 30 days) may not yet appear.
