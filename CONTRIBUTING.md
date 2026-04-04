# Contributing to Civic Skills

Thank you for your interest in contributing. This project welcomes contributions from journalists, researchers, developers, advocates, and anyone who works with public data.

## Ways to contribute

| Type | Process |
|------|---------|
| Fix a broken endpoint or outdated URL | Open an issue or submit a PR directly |
| Add a new API to an existing skill | Submit a PR with a new reference file + router update |
| Propose a new skill | Open an issue first for discussion |
| Improve documentation or examples | PR welcome — no issue needed |
| Report inaccurate data or gotchas | Open an issue |

---

## Adding a new API to an existing skill

1. Create a new file in the relevant `references/` directory (e.g., `canadian-civic-data/references/new-source.md`)
2. Follow the reference file conventions below
3. Add a row to the Operation Router table in `SKILL.md`
4. Update the skill's `README.md` data sources table
5. Bump the `version` field in `SKILL.md` frontmatter (e.g., `"1.0"` → `"1.1"`)

---

## Proposing a new skill

Open an issue before writing code. Include:
- The data source(s) the skill would cover
- Who the intended audience is
- Whether any API keys are required
- A few example prompts it would handle

New skills must follow the [Agent Skills open format](https://agentskills.io/specification).

---

## Skill format reference

### SKILL.md frontmatter

```yaml
---
name: skill-name               # Lowercase, hyphens only. Must match directory name.
description: |                 # Max 1024 characters. Include trigger keywords.
  What it does and when to use it.
license: MIT
compatibility: Works with any agentskills-compatible agent. [Auth notes if applicable.]
model: sonnet                  # Claude-specific; ignored by other agents.
color: green                   # Claude-specific; ignored by other agents.
metadata:
  author: your-github-handle
  version: "1.0"
  tags: comma, separated, tags
---
```

Required fields: `name`, `description`
Optional but expected: `license`, `compatibility`, `metadata`

### Reference files

- Keep each reference file focused on one source
- Use `##` headers for major sections — these are grep targets for progressive disclosure
- Include: base URL, auth requirements, key endpoints, common patterns, gotchas
- Tables for parameters and response fields are preferred over prose lists

### SKILL.md body

- Keep under 500 lines / 5,000 tokens
- The Operation Router table must list every reference file the skill uses
- Gotchas section should capture non-obvious behaviour specific to this environment
- Do not explain general concepts the agent already knows (what an API is, how HTTP works, etc.)

---

## Style guide

This project uses **Canadian English** following general CP Style conventions:

| Rule | Example |
|------|---------|
| `-our` endings | colour, honour, behaviour |
| `-re` endings | centre, theatre |
| `analyse` not `analyze` | use `analyse` as a verb |
| `licence` (noun), `license` (verb) | a driver's licence; to license software |
| `programme` → `program` | use `program` for software and government programs |
| Oxford comma | yes |
| Government and organisation names | spell out in full on first reference |

When in doubt, use the form preferred by the Government of Canada's _Writing for the Web_ style guidelines.

---

## Pull request checklist

Before submitting:

- [ ] Canadian spelling throughout (see style guide above)
- [ ] New reference files added to the Operation Router in `SKILL.md`
- [ ] Skill `README.md` data sources table updated if applicable
- [ ] `version` field bumped in `SKILL.md` frontmatter
- [ ] No placeholder text left in (`your-github-handle`, `YOUR_KEY_HERE`, etc.)
- [ ] Tested against at least one agentskills-compatible agent
- [ ] API endpoints verified as current (check the source's documentation)

---

## Keeping data current

These skills reference open data sources that change over time — datasets get new UUIDs, APIs add or deprecate endpoints, RSS feed slugs change. If you notice something outdated, please open an issue even if you can't fix it yourself. Timeliness is important for a civic resource.
