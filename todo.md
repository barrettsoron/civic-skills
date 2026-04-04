# civic-skills — Work in Progress

This project is under active development and should not be considered a final release. Features may be incomplete, endpoints may change, and some functionality has been intentionally withheld until it can be properly tested.

## Known gaps / to-do

### Lobbying Registry integration
The `canadian-civic-data` skill does not yet support querying the Lobbying Registry (lobbycanada.gc.ca). The registry's search interface is a dynamic JavaScript app that is not queryable via standard HTTP fetch tools available to most agents.

**Goal:** Find a reliable, tool-agnostic access pattern — either:
- A CKAN API endpoint on open.canada.ca that supports filtered queries on the registrations dataset
- A direct CSV download approach with instructions for local filtering
- A pre-filtered export from the Open Government Portal

Reference file is at `canadian-civic-data/references/lobbying.md` and is ready to be re-integrated once access is resolved.

### Testing coverage
- Represent API `/postcodes/` endpoint — tested ✓
- openparliament.ca — not yet tested
- LEGISinfo — not yet tested
- Elections Canada — not yet tested
- Guardian API — not yet tested
- GDELT — not yet tested
- CBC / Tyee RSS — not yet tested

### Maintenance infrastructure
- [ ] Symlinks set up locally (blocked on `~/projects/` permissions)
- [ ] README install section updated
- [ ] Versioning convention documented in CONTRIBUTING.md
- [ ] GitHub releases guidance documented
- [ ] Quarterly data audit issue template created
- [ ] First quarterly audit issue opened on GitHub
