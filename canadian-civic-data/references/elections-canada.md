# Elections Canada Open Data Reference

**Source:** Elections Canada via the Open Government Portal
**Auth:** None
**Format:** CSV and ZIP downloads
**Freshness:** Financial data updated weekly; election results posted within days of an election

## Access

All datasets: `https://open.canada.ca/data/en/organization/elections`

Key datasets are listed below with their direct portal links.

## Datasets

### Election results (by candidate and polling station)

**Most recent general election results:**

Find the current dataset at the Elections Canada organisation page on the Open Government Portal:
`https://open.canada.ca/data/en/organization/elections`

Search for "election results" and select the most recent general election. The 44th General Election dataset UUID is `065439a9-c194-4259-9c95-245a852be4a1` — the 45th General Election (April 2025) dataset will be published at a similar URL once returns are certified.

Each results dataset includes:
- Votes by candidate per electoral district
- Votes by polling station (granular geographic level)
- Candidate names, parties, and final vote totals

### Candidate lists

**Confirmed candidates (most recent general election):**
Available through the election results dataset above. Candidate name, party, and electoral district are included.

For by-elections, check the Elections Canada main site:
`https://www.elections.ca/content.aspx?section=res&dir=rep/off&document=index&lang=e`

### Campaign financial returns

**Electoral campaign returns (parties and candidates):**
`https://www.elections.ca/WPAPPS/WPF/EN/PP/Index?act=C76&reportOption=2&selectedReportType=3`

Returns filed under the Canada Elections Act. Includes:
- Total contributions received
- Contributions by type (individual, corporate, union)
- Total expenses
- Election advertising expenses

**Quarterly financial returns (registered parties):**
`https://www.elections.ca/WPAPPS/WPF/EN/PP/Index`

Filed by registered political parties every quarter, showing ongoing fundraising.

### Registered political parties

Current registered parties with contact information are listed on the Elections Canada website:
`https://www.elections.ca/content.aspx?section=pol&dir=par&document=index&lang=e`

The Open Government Portal also publishes this data — search for "registered political parties" at `https://open.canada.ca/data/en/organization/elections` to find the current dataset UUID.

## Key fields (election results CSV)

| Field | Description |
|-------|-------------|
| `Electoral District Name` | Riding name (English) |
| `Electoral District Number` | Numeric riding ID (links to boundary data) |
| `Candidate's Family Name` | Last name |
| `Candidate's First Name` | First name |
| `Political Affiliation` | Party name |
| `Votes Obtained` | Total votes for this candidate |
| `% Votes Obtained` | Share of votes |
| `Majority` | Winner's margin (blank for non-winners) |

## Common patterns

**"What were the results in [riding]?"**

Download the election results CSV and filter by `Electoral District Name`.

**"How much did the NDP spend in the last election?"**

Access the campaign financial returns portal, select "New Democratic Party", download the return.

**"Which ridings had the closest results?"**

Download results CSV, calculate `Majority` as a percentage of total votes, sort ascending.

**"What is [party]'s total fundraising for the year?"**

Aggregate quarterly financial returns for that party across all four quarters.

## Gotchas

- Electoral district numbers changed after the 2022 redistribution. The 2021 election used the old boundaries; the next election will use new ones. Joining across elections requires mapping old to new riding numbers.
- Financial returns are filed at different times — campaign returns come in months after an election, not immediately.
- The financial returns portal (`WPAPPS`) is not a REST API — it is a web interface with structured URLs. Downloading the returns requires navigating the form or using the direct dataset links above.
- Campaign contributions from individuals are capped under the Canada Elections Act; corporate and union donations are prohibited. Returns reflect these rules.
