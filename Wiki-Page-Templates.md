# Wiki Page Templates

## Overview

Each wiki page type has a defined structure. Use these templates when creating new pages during the `synthesize` operation. All templates include YAML frontmatter compatible with Obsidian and Dataview.

---

## Entity Page

For organizations, systems, APIs, channels, products.

```markdown
---
title: "{Entity Name}"
type: entity
tags:
  - domain/{domain}
  - type/entity
created: {YYYY-MM-DD}
updated: {YYYY-MM-DD}
sources:
  - "[[source-page-1]]"
  - "[[source-page-2]]"
aliases:
  - "{Alternative Name}"
status: active
confidence: high
---

# {Entity Name}

## Overview

Brief description of what this entity is, its role, and significance.

## Key Attributes

| Attribute | Value |
|---|---|
| Full Name | {full official name} |
| Type | {organization / system / API / channel} |
| Region | {operating region} |
| Status | {active / deprecated / planned} |
| Website | {url} |

## Relationships

- **Parent**: [[{Parent Entity}]]
- **Subsidiaries**: [[{Child Entity 1}]], [[{Child Entity 2}]]
- **Integrates with**: [[{Related System}]]
- **Depends on**: [[{Dependency}]]

## Technical Details

### API Information

- Base URL: `{base_url}`
- Auth method: {OAuth2 / API Key / mTLS}
- Documentation: [{doc link}]({url})

### Supported Features

- [ ] Payment
- [ ] Refund
- [ ] Partial refund
- [ ] Query
- [ ] Notification callback

## Constraints & Compliance

<!-- REQUIRED -->
<!-- Document all regulatory requirements, licensing needs, compliance obligations, and operational limits for this entity. -->

- **Licensing requirements**: {required licenses or certifications}
- **Regulatory obligations**: {applicable regulations, reporting requirements}
- **Operational limits**: {transaction limits, geographic restrictions, volume caps}

## History / Timeline

<!-- Include temporal markers (specific dates or periods), version transitions (v1.0 → v2.0), and the business reasons behind major changes. Don't just list dates — explain what changed and why. -->

| Date | Event | Business Reason |
|---|---|---|
| {YYYY-MM-DD} | {event description} | {why this change happened} |
| {YYYY-MM-DD} | {event description} | {why this change happened} |

## Related Pages

- [[{related-concept}]]
- [[{related-topic}]]
- [[{related-entity}]]

## Sources

- [[{source-summary-page-1}]]
- [[{source-summary-page-2}]]
```

---

## Concept Page

For patterns, principles, protocols, methodologies.

```markdown
---
title: "{Concept Name}"
type: concept
tags:
  - domain/{domain}
  - type/concept
created: {YYYY-MM-DD}
updated: {YYYY-MM-DD}
sources:
  - "[[source-page-1]]"
aliases:
  - "{Alternative Term}"
status: active
confidence: medium
---

# {Concept Name}

## Definition

A clear, concise definition of this concept in 1-3 sentences.

## Context

Where this concept applies, why it matters, and what problem it solves. Include the domain context and any prerequisites for understanding.

## Why This Exists

<!-- REQUIRED -->
<!-- Preserve the 'why' narrative from sources — what business pressure, historical need, or strategic goal led to this concept's existence. -->

Business rationale for this concept's existence: what problem it solves, what drove its creation, and why it matters to the organization.

## How It Works

Step-by-step explanation of the concept's mechanism:

1. **Step 1**: {description}
2. **Step 2**: {description}
3. **Step 3**: {description}

> [!info] Key Insight
> {Important nuance or frequently misunderstood aspect}

## Constraints & Edge Cases

<!-- REQUIRED -->
<!-- Document ALL constraints, limits, and restrictions mentioned in sources. Include specific numerical thresholds (e.g., '$1M USD annual volume'). Note failure modes and under what conditions this concept breaks down. -->

- **Regulatory limits**: {applicable regulations or compliance requirements}
- **Operational restrictions**: {throughput limits, geographic restrictions, etc.}
- **Failure modes**: {conditions under which this concept breaks down}
- **Numerical thresholds**: {specific limits, e.g., transaction caps, volume limits}

## Evolution

<!-- OPTIONAL -->
<!-- If sources describe how this concept evolved from predecessors or will evolve into successors, capture the full chain with temporal markers. -->

{How this concept has changed over time, version history, predecessor/successor relationships}

## Examples

<!-- REQUIRED -->
<!-- Include at least one concrete real-world scenario with specific names, numbers, or identifiers from the source material. Generic or hypothetical examples are insufficient when the source provides real ones. -->

### Example 1: {scenario name}

{Concrete example demonstrating the concept in practice}

### Example 2: {scenario name}

{Another example, ideally from a different context}

## Related Concepts

- [[{related-concept-1}]] — {how it relates}
- [[{related-concept-2}]] — {how it relates}
- [[{contrasting-concept}]] — {how it differs}

## Sources

- [[{source-summary-page-1}]]
- [[{source-summary-page-2}]]
```

---

## Topic Page

For domain area summaries that act as hub pages.

```markdown
---
title: "{Topic Name}"
type: topic
tags:
  - domain/{domain}
  - type/topic
created: {YYYY-MM-DD}
updated: {YYYY-MM-DD}
status: active
---

# {Topic Name}

## Overview

High-level summary of this domain area. What it covers, why it's important, and how it fits into the broader system.

## Key Concepts

- [[{concept-1}]] — {brief description}
- [[{concept-2}]] — {brief description}
- [[{concept-3}]] — {brief description}

## Key Entities

- [[{entity-1}]] — {brief description}
- [[{entity-2}]] — {brief description}

## Current State

Summary of the current state of this domain area:
- What's working well
- What's changing
- What's planned

## Open Questions

> [!question] {Question 1}
> {Details about what's unknown or under investigation}

> [!question] {Question 2}
> {Details}

## Related Topics

- [[{related-topic-1}]]
- [[{related-topic-2}]]
- [[{related-topic-3}]]

## Sources

- [[{source-summary-1}]]
- [[{source-summary-2}]]
```

---

## Source Summary Page

Created for each ingested source document during synthesis.

```markdown
---
title: "{Source Title}"
type: source
tags:
  - source/{source-type}
  - domain/{domain}
source_url: "{original URL or file path}"
source_type: "{web | yuque | pdf | docx | markdown | code}"
direct_link: "{relative path from KB root to raw source file, e.g., raw/vega-docs/06-业务模式详解.md}"
ingested_at: {YYYY-MM-DD}
created: {YYYY-MM-DD}
updated: {YYYY-MM-DD}
status: active
---

# {Source Title}

## Direct Link

<!-- REQUIRED -->
<!-- Provide the relative path from KB root to the raw source file for full-text retrieval, e.g., `raw/vega-docs/06-业务模式详解.md` -->

`{relative/path/to/raw/source/file}`

## Summary

<!-- REQUIRED -->
<!-- Comprehensive summary that preserves the source's narrative arc, argumentative structure, and key conclusions. Length should be proportional to source complexity — a 200-line source deserves more than 3 paragraphs. -->

Comprehensive summary of the source document's main content, purpose, narrative arc, and key conclusions.

## Narrative Thread

<!-- REQUIRED -->
<!-- In 3-5 sentences, describe the logical flow of the source document. E.g., 'This document argues that all five business models evolved as strategies for merchant acquisition, progressing from direct licensing (Acquirer) through delegation (PF, PSP) to large-merchant solutions (MOR).' -->

{3-5 sentences describing the source's main argument/story flow and logical progression}

## Key Takeaways

- {Takeaway 1: most important point}
- {Takeaway 2: second most important point}
- {Takeaway 3}
- {Takeaway 4}
- {Takeaway 5}

## Entities Mentioned

- [[{Entity 1}]] — {context in which it appears}
- [[{Entity 2}]] — {context}

## Concepts Introduced

- [[{Concept 1}]] — {how this source defines or uses it}
- [[{Concept 2}]] — {how this source defines or uses it}

## Notable Claims

| Claim | Confidence | Notes |
|---|---|---|
| {claim statement} | high / medium / low | {supporting evidence or caveats} |
| {claim statement} | high / medium / low | {notes} |

> [!warning] Unverified Claims
> {List any claims that could not be cross-referenced with other sources}

## Constraints & Risks Documented

<!-- REQUIRED -->
<!-- Extract ALL limitations, edge cases, numerical thresholds, regulatory restrictions, and risk allocations mentioned in this source. Present as a structured list or table. -->

| Constraint / Risk | Type | Details |
|---|---|---|
| {constraint or risk} | {regulatory / operational / technical / financial} | {specific details, thresholds, or conditions} |
| {constraint or risk} | {type} | {details} |

## Cross-references to Updated Pages

Pages created or updated based on this source:
- [[{entity-page}]] — added {what was added}
- [[{concept-page}]] — created from this source
- [[{topic-page}]] — updated {section} with new information
```

---

## Analysis Page — Query Archive

For filed query results and one-off research findings.

> **Note:** *Analysis Page (Query Archive)* is for filed query answers and one-off research. *Comparison / Analysis Page* (below) is for side-by-side comparisons triggered by comparative source content.

```markdown
---
title: "{Analysis Title}"
type: analysis
tags:
  - domain/{domain}
  - type/analysis
query: "{original user question}"
created: {YYYY-MM-DD}
updated: {YYYY-MM-DD}
status: active
confidence: medium
---

# {Analysis Title}

## Question

{The original question that prompted this analysis, quoted verbatim}

## Methodology

How this analysis was conducted:
1. **Sources consulted**: {number} wiki pages, {number} raw sources
2. **Search strategy**: {keyword / semantic / hybrid}
3. **Scope**: {what was included and excluded}

## Findings

### Finding 1: {title}

{Detailed finding with evidence and citations}

> Source: [[{source-page}]]

### Finding 2: {title}

{Detailed finding}

### Finding 3: {title}

{Detailed finding}

## Conclusion

{Synthesized answer to the original question, drawing from all findings}

## Recommendations

1. {Actionable recommendation based on findings}
2. {Actionable recommendation}
3. {Actionable recommendation}

> [!tip] Next Steps
> {Suggested follow-up actions or investigations}

## Sources Consulted

- [[{wiki-page-1}]] — {what it contributed}
- [[{wiki-page-2}]] — {what it contributed}
- [[{source-page-1}]] — {what it contributed}
```

---

## Comparison / Analysis Page (`wiki/analyses/`)

Analysis pages provide structured comparisons and deep dives. They are triggered when a source explicitly compares 2+ concepts, models, or approaches (e.g., "MOR vs PFac", "five business modes comparison").

```markdown
---
title: "{Topic A} vs {Topic B} Comparison"
type: analysis
tags: [domain/..., type/comparison]
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources:
  - "[[source-page]]"
confidence: high | medium | low
status: active | draft | stale
related:
  - "[[concept-a]]"
  - "[[concept-b]]"
---
```

#### Required Sections

**## Overview**
Why this comparison matters. What decision or understanding does it serve?

**## Comparison Matrix** (REQUIRED)
Structured table with all differentiating dimensions found in the source material. Include every dimension the source compares — do not cherry-pick.

**## When to Use Each** (REQUIRED)
Decision criteria and use-case mapping. Under what conditions would you choose one over the other?

**## Key Trade-offs** (REQUIRED)
What you gain vs. lose with each approach. Include risk, cost, complexity, regulatory, and operational trade-offs.

**## Related Pages** (REQUIRED)
Wikilinks to individual concept/entity pages for each item being compared.

#### Optional Sections

**## Evolution Path**
How these concepts relate historically. Which came first? What drove the evolution from one to another?

---

## Architecture Page

For system architecture documentation, often derived from code repository analysis.

```markdown
---
title: "{System Name} Architecture"
type: architecture
tags:
  - domain/{domain}
  - type/architecture
repo: "[[{code-repo-entity}]]"
created: {YYYY-MM-DD}
updated: {YYYY-MM-DD}
status: active
confidence: medium
---

# {System Name} Architecture

## System Overview

High-level description of the system, its purpose, and architectural style (monolith, microservices, event-driven, etc.).

## Components

| Component | Purpose | Technology | Location |
|---|---|---|---|
| {component-1} | {what it does} | {tech stack} | `{path or repo}` |
| {component-2} | {what it does} | {tech stack} | `{path or repo}` |
| {component-3} | {what it does} | {tech stack} | `{path or repo}` |

## Data Flow

```
{Component A} → {Component B} → {Component C}
     ↓                              ↓
{Data Store}                   {External API}
```

Describe the primary data flows through the system.

## Integration Points

| Integration | Protocol | Direction | Partner |
|---|---|---|---|
| {integration-1} | REST / gRPC / MQ | inbound / outbound | [[{partner-entity}]] |
| {integration-2} | {protocol} | {direction} | [[{partner-entity}]] |

## Dependencies

- **Internal**: [[{internal-service-1}]], [[{internal-service-2}]]
- **External**: [[{external-api-1}]], [[{external-api-2}]]
- **Infrastructure**: {database}, {message queue}, {cache}

## Configuration

Key configuration items and their purpose:

| Config | Purpose | Default | Notes |
|---|---|---|---|
| {config-key} | {what it controls} | {default value} | {notes} |

## Code References

- Repository: [[{code-repo-entity}]]
- Entry point: `{path/to/main}`
- Key modules:
  - `{path/to/module-1}` — {purpose}
  - `{path/to/module-2}` — {purpose}

## Related Pages

- [[{related-entity}]] — {relationship}
- [[{related-concept}]] — {relationship}
- [[{related-architecture}]] — {relationship}
```

---

## Contract / Config Change Page

For recording API contract changes or configuration changes.

```markdown
---
title: "{Change Summary}"
type: contract
tags:
  - domain/{domain}
  - type/contract
affected_systems:
  - "[[{System 1}]]"
  - "[[{System 2}]]"
change_date: {YYYY-MM-DD}
created: {YYYY-MM-DD}
updated: {YYYY-MM-DD}
status: active
---

# {Change Summary}

## Change Summary

Brief description of what changed and why.

## Affected Systems

- [[{System 1}]] — {how it's affected}
- [[{System 2}]] — {how it's affected}

## Before / After Comparison

| Aspect | Before | After |
|---|---|---|
| {field/setting} | {old value} | {new value} |
| {field/setting} | {old value} | {new value} |
| {field/setting} | {old value} | {new value} |

## Configuration Details

### New Configuration

```json
{
  "key": "new_value",
  "setting": "updated_setting"
}
```

### Previous Configuration

```json
{
  "key": "old_value",
  "setting": "previous_setting"
}
```

## Rollback Plan

1. {Step to revert change 1}
2. {Step to revert change 2}
3. {Verification after rollback}

> [!warning] Rollback Window
> {Time constraints or dependencies that affect rollback feasibility}

## Approval Status

| Approver | Status | Date |
|---|---|---|
| {name/role} | approved / pending / rejected | {date} |

## Related Changes

- [[{related-change-1}]] — {relationship}
- [[{related-change-2}]] — {relationship}
```

