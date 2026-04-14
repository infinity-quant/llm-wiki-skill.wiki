# {kb-name} Knowledge Base

## Overview
{kb-description}

This knowledge base follows the LLM Wiki pattern. It is a persistent, compounding artifact maintained by LLM agents and viewed through Obsidian.

## Structure

- `raw/` — Immutable source documents. Read but never modify.
- `wiki/` — LLM-maintained pages. You create and update these.
- `.schema/` — Configuration and conventions. Co-evolve with user.
- `log.md` — Append-only activity log.

## Navigation

1. Start with `wiki/index.md` to find relevant pages
2. For large KBs, use qmd: `qmd query "{question}" -c {kb-name}`
3. Drill into specific pages as needed
4. Check `log.md` for recent activity

## Conventions

### Page Naming
- Use kebab-case for file names: `payment-gateway.md`
- Entities: `wiki/entities/{name}.md`
- Concepts: `wiki/concepts/{name}.md`
- Topics: `wiki/topics/{name}.md`
- Source summaries: `wiki/sources/{source-slug}.md`
- Analyses: `wiki/analyses/{date}-{topic}.md`
- Architecture: `wiki/architecture/{name}.md`
- Contracts: `wiki/contracts/{name}.md`

### Frontmatter (Required on every wiki page)

Every wiki page MUST begin with YAML frontmatter in this format:

```yaml
---
title: "Page Title"
type: entity | concept | topic | source | analysis | architecture | contract | overview | index
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags:
  - tag1
  - tag2
sources:
  - "[[source-page]]"
confidence: high | medium | low
status: active | draft | stale | deprecated
aliases:
  - "Alternate Name"
related:
  - "[[related-page]]"
---
```

Field descriptions:
- `title`: Human-readable page title
- `type`: Page classification (determines directory placement)
- `created` / `updated`: ISO date strings
- `tags`: Freeform tags for discovery and filtering
- `sources`: Wikilinks to source summary pages that back this content
- `confidence`: How reliable the information is (`high` = multiple corroborating sources, `medium` = single source, `low` = inferred or uncertain)
- `status`: Page lifecycle state (`active` = current, `draft` = incomplete, `stale` = may be outdated, `deprecated` = superseded)
- `aliases`: Alternate names for this entity/concept (used by Obsidian for link resolution)
- `related`: Wikilinks to related pages (bidirectional references)

### Wikilinks
- Use `[[Page Name]]` for cross-references
- Use `[[Page Name|Display Text]]` when display text differs
- Always add bidirectional links when creating references
- When referencing a specific section: `[[Page Name#Section]]`

### Writing Style
- Be concise and factual
- Cite sources using `[[source-page]]` references
- Flag contradictions with `> [!warning]` callouts
- Mark uncertain claims with confidence levels
- Use tables for structured comparisons
- Use Obsidian callout syntax for special notes:
  - `> [!info]` for informational notes
  - `> [!warning]` for contradictions or caveats
  - `> [!question]` for open questions requiring investigation
  - `> [!tip]` for best practices or recommendations

### Tables
- Use markdown tables for structured data
- Keep tables under 8 columns for readability
- Add a brief description above each table

## Workflows

### Ingesting a New Source
1. Save source to `raw/` (preserve original format)
2. Read and extract key information
3. Create summary page in `wiki/sources/{source-slug}.md`
4. Update relevant entity/concept/topic pages with new information
5. Add cross-references (`[[wikilinks]]`) between new and existing pages
6. Update `wiki/index.md` with new page entries
7. Append entry to `log.md` with timestamp and summary
8. Run `qmd embed` to update search index (if qmd is configured)

### Answering a Query
1. Read `wiki/index.md` for relevant pages
2. Optionally use `qmd query "{question}" -c {kb-name}` for semantic search
3. Read relevant wiki pages, following wikilinks for deeper context
4. Synthesize answer with citations to wiki pages
5. If answer reveals a gap, create a new page or update existing ones
6. If answer is valuable, file it as `wiki/analyses/{date}-{topic}.md`
7. Update index and log

### Updating a Page
1. Read existing page completely before editing
2. Preserve existing frontmatter structure
3. Update `updated` date field to today
4. Maintain all existing wikilinks (do not remove unless content is deleted)
5. Add new cross-references as appropriate
6. If contradicting existing content, use `> [!warning]` callout to flag
7. Append update note to `log.md`

### Creating a New Page
1. Determine page type and target directory
2. Generate frontmatter using the appropriate template (see `wiki-page-frontmatter.md`)
3. Write content following the writing style guide
4. Add wikilinks to related existing pages
5. Update those related pages with back-links to the new page
6. Add entry to `wiki/index.md`
7. Append creation note to `log.md`

### Periodic Maintenance (Lint)
1. Check for orphan pages (no incoming links)
2. Check for broken wikilinks
3. Identify stale pages (not updated in 90+ days with active sources)
4. Flag potential contradictions across pages
5. Update `log.md` with lint results

## Associated Code Repositories
{code-repos-section}

## qmd Search
{qmd-section}

## Domain Context
{domain-context}

