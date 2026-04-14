# Obsidian Conventions

## YAML Frontmatter Schema

Every wiki page MUST have YAML frontmatter. Standard schema:

```yaml
---
title: "Page Title"
type: entity | concept | topic | source | analysis | architecture | contract
tags:
  - domain/payment
  - type/api
created: 2026-04-05
updated: 2026-04-05
sources:
  - "[[Source Page Name]]"
aliases:
  - "Alternative Name"
status: active | draft | stale | archived
confidence: high | medium | low
---
```

**Field Rules**:
| Field | Required | Notes |
|---|---|---|
| title | Yes | Human-readable page title |
| type | Yes | One of: `entity`, `concept`, `topic`, `source`, `analysis`, `architecture`, `contract` |
| tags | Yes | At least one tag from the taxonomy |
| created | Yes | ISO date (`YYYY-MM-DD`) |
| updated | Yes | ISO date, refreshed on every edit |
| sources | No | Wikilinks to source summary pages that informed this page |
| aliases | No | Alternative names for Obsidian alias resolution |
| status | Yes | `active` (current), `draft` (incomplete), `stale` (needs refresh), `archived` (superseded) |
| confidence | No | `high` (verified), `medium` (likely correct), `low` (uncertain/conflicting sources) |

**Type-Specific Frontmatter**:
- `source` pages add: `source_url`, `source_type`, `ingested_at`
- `analysis` pages add: `query` (the original question)
- `architecture` pages add: `repo` (wikilink to code repo entity)
- `contract` pages add: `affected_systems`, `change_date`

---

## Wikilink Conventions

**Basic Rules**:
- Use `[[Page Name]]` for all cross-references within the KB
- Do NOT use `[text](path)` markdown links for internal references
- Markdown links are only for external URLs

**Syntax Variants**:
| Syntax | Use Case | Example |
|---|---|---|
| `[[Page Name]]` | Standard cross-reference | `[[PaymentGateway]]` |
| `[[Page Name\|Display Text]]` | Custom display text | `[[PaymentGateway\|the gateway]]` |
| `[[Page Name#Section]]` | Link to specific section | `[[PaymentGateway#API Endpoints]]` |
| `[[Page Name#Section\|text]]` | Section link with display text | `[[PaymentGateway#API Endpoints\|endpoints]]` |
| `[[entities/Entity Name]]` | Explicit path reference | `[[entities/Alipay]]` |

**When Creating New Pages**:
1. Always add wikilinks FROM related existing pages TO the new page
2. Ensure the new page links back to at least 2 existing pages
3. Use aliases in frontmatter for common abbreviations

**Naming Conventions**:
- Entity pages: PascalCase (`PaymentGateway.md`, `AlipayHK.md`)
- Concept pages: kebab-case (`idempotency-pattern.md`, `settlement-cycle.md`)
- Topic pages: kebab-case (`payment-methods.md`, `risk-control.md`)
- Source pages: prefixed with source type (`yuque-{slug}.md`, `web-{slug}.md`)

---

## Tag Taxonomy

Hierarchical tags using `/` separator:

**Domain Tags**:
- `#domain/payment` — Payment processing, methods, flows
- `#domain/risk` — Risk control, fraud detection
- `#domain/clearing` — Clearing and settlement
- `#domain/billing` — Billing, pricing, fees
- `#domain/fund` — Fund management, treasury
- `#domain/fx` — Foreign exchange
- `#domain/merchant` — Merchant management
- `#domain/channel` — Channel integration

**Type Tags**:
- `#type/entity` — Organizations, systems, APIs
- `#type/concept` — Patterns, principles, protocols
- `#type/api` — API endpoints, contracts
- `#type/config` — Configuration items, settings
- `#type/flow` — Process flows, sequences
- `#type/decision` — Design decisions, ADRs

**Status Tags**:
- `#status/active` — Current and maintained
- `#status/draft` — Incomplete, being written
- `#status/stale` — Needs refresh (>90 days without update)
- `#status/archived` — Superseded, kept for history

**Source Type Tags**:
- `#source/yuque` — Ingested from Yuque
- `#source/web` — Ingested from web article
- `#source/code` — Derived from code analysis
- `#source/pdf` — Ingested from PDF
- `#source/docx` — Ingested from DOCX
- `#source/manual` — Manually authored

---

## Dataview Compatibility

All queryable metadata MUST be in YAML frontmatter (not inline). This enables Dataview queries in Obsidian.

**Example Queries**:

List all entities sorted by last update:
```dataview
TABLE type, updated, confidence
FROM "wiki"
WHERE type = "entity"
SORT updated DESC
```

Find stale pages needing refresh:
```dataview
LIST
FROM #status/stale
```

Show all sources for a domain:
```dataview
TABLE source_url, ingested_at
FROM "wiki"
WHERE type = "source" AND contains(tags, "domain/payment")
SORT ingested_at DESC
```

Count pages by type:
```dataview
TABLE length(rows) AS Count
FROM "wiki"
GROUP BY type
```

Find low-confidence pages:
```dataview
LIST
FROM "wiki"
WHERE confidence = "low"
SORT updated ASC
```

---

## Marp Integration

Analysis and architecture pages can include Marp headers for slide deck generation:

```markdown
---
marp: true
theme: default
paginate: true
---

# Slide Title

Content here

---

# Next Slide

More content
```

**Rules**:
- Add `<!-- marp -->` comment at the top of pages intended for presentation
- Use `---` (horizontal rule) as slide separators
- Keep slides focused — one key point per slide
- Useful for generating executive summaries from wiki content

---

## Graph View Optimization

**Connectivity Rules**:
- Every page MUST link to at least 2 other pages via wikilinks
- Hub pages (topic overviews) should link to 5+ related pages
- Avoid orphan pages (no incoming or outgoing links)

**Orphan Detection**:
- During `lint` operation, scan for pages with zero incoming wikilinks
- Report orphans for manual linking or removal

**Graph Structure Goals**:
- Topic pages act as hubs connecting entities and concepts
- Source pages link to all entities/concepts they informed
- Analysis pages link to all consulted sources and resulting entities

---

## Callout Blocks

Use Obsidian callout syntax for structured annotations:

**Informational**:
```markdown
> [!info] Context
> This API was introduced in v2.3 and replaces the legacy endpoint.
```

**Warnings** (contradictions, stale data):
```markdown
> [!warning] Conflicting Sources
> The Yuque doc states 3-day settlement, but the API contract shows T+1.
> See [[settlement-cycle]] for investigation.
```

**Tips** (best practices):
```markdown
> [!tip] Best Practice
> Always configure idempotency keys when integrating payment callbacks.
```

**Open Questions**:
```markdown
> [!question] Open Question
> Does the new channel support partial refunds? No documentation found.
> Assigned to: @ops-team
```

**Success / Verification**:
```markdown
> [!success] Verified
> Confirmed via sandbox testing on 2026-04-01.
```

**Failure / Known Issues**:
```markdown
> [!danger] Known Issue
> Rate limiting on this endpoint is undocumented. Observed 429 errors above 100 req/min.
```

