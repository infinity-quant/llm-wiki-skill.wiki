# Wiki Page Frontmatter Templates

Quick-reference for YAML frontmatter by page type. Copy the appropriate template when creating a new wiki page.

---

## Entity

For real-world objects: people, organizations, systems, services, APIs, channels, etc.

```yaml
---
title: "Entity Name"
type: entity
created: 2025-01-15
updated: 2025-01-15
tags:
  - domain-tag
  - category-tag
sources:
  - "[[source-page]]"
confidence: high
status: active
aliases:
  - "Alternate Name"
  - "Abbreviation"
related:
  - "[[related-entity]]"
  - "[[parent-concept]]"
entity_type: organization | system | service | api | channel | person | product
---
```

## Concept

For abstract ideas, patterns, principles, or domain concepts.

```yaml
---
title: "Concept Name"
type: concept
created: 2025-01-15
updated: 2025-01-15
tags:
  - domain-tag
sources:
  - "[[source-page]]"
confidence: high
status: active
aliases:
  - "Alternate Term"
related:
  - "[[related-concept]]"
  - "[[implementing-entity]]"
---
```

## Topic

For broader subject areas that aggregate multiple entities and concepts.

```yaml
---
title: "Topic Name"
type: topic
created: 2025-01-15
updated: 2025-01-15
tags:
  - broad-category
sources:
  - "[[source-page]]"
confidence: medium
status: active
related:
  - "[[sub-topic]]"
  - "[[related-entity]]"
scope: "Brief description of what this topic covers"
---
```

## Source

For summaries of ingested raw documents. One page per source document.

```yaml
---
title: "Source Document Title"
type: source
created: 2025-01-15
updated: 2025-01-15
tags:
  - source-type
source_type: web | pdf | docx | yuque | code | meeting_notes | spec
source_url: "https://example.com/original"
source_path: "raw/filename.pdf"
author: "Author Name"
source_date: 2025-01-10
ingested_at: 2025-01-15
content_hash: "sha256:abc123..."
confidence: high
status: active
key_topics:
  - "[[topic-1]]"
  - "[[entity-1]]"
---
```

## Analysis

For synthesized insights, comparisons, or answers to specific questions.

```yaml
---
title: "Analysis Title"
type: analysis
created: 2025-01-15
updated: 2025-01-15
tags:
  - analysis-category
sources:
  - "[[source-1]]"
  - "[[source-2]]"
confidence: medium
status: active
related:
  - "[[related-entity]]"
question: "What question does this analysis answer?"
methodology: "How was this analysis performed?"
---
```

## Architecture

For system architecture descriptions, diagrams, and technical design docs.

```yaml
---
title: "Architecture Component Name"
type: architecture
created: 2025-01-15
updated: 2025-01-15
tags:
  - architecture
  - system-component
sources:
  - "[[source-page]]"
confidence: high
status: active
related:
  - "[[parent-system]]"
  - "[[dependent-service]]"
layer: infrastructure | platform | application | integration
components:
  - "[[component-1]]"
  - "[[component-2]]"
---
```

## Contract

For API contracts, interface definitions, data schemas, and protocol specs.

```yaml
---
title: "Contract / API Name"
type: contract
created: 2025-01-15
updated: 2025-01-15
tags:
  - api
  - contract
sources:
  - "[[source-page]]"
confidence: high
status: active
related:
  - "[[implementing-entity]]"
  - "[[consuming-entity]]"
protocol: REST | gRPC | GraphQL | SOAP | WebSocket
version: "v1.0"
endpoints:
  - "POST /api/v1/resource"
  - "GET /api/v1/resource/{id}"
---
```

## Overview

For high-level summary pages that provide entry points into a domain or subsystem.

```yaml
---
title: "Domain Overview"
type: overview
created: 2025-01-15
updated: 2025-01-15
tags:
  - overview
  - domain-tag
sources:
  - "[[source-page]]"
confidence: high
status: active
related:
  - "[[key-entity-1]]"
  - "[[key-concept-1]]"
scope: "What this overview covers"
---
```

## Index

For the main `wiki/index.md` and any section index pages.

```yaml
---
title: "Knowledge Base Index"
type: index
created: 2025-01-15
updated: 2025-01-15
tags:
  - index
  - navigation
status: active
---
```

