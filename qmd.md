# qmd Integration

## Overview

qmd provides semantic search, keyword search, and hybrid search over the knowledge base markdown files. It enables fast retrieval during query operations and powers the MCP server for tool-based access.

---

## Installation

```bash
# Install via npm
npm install -g @tobilu/qmd

# Or via bun (faster)
bun install -g @tobilu/qmd
```

**Verify installation**:
```bash
qmd --version
```

---

## Collection Management

### Register Collections

```bash
# Register wiki as primary collection
qmd collection add {kb-root}/wiki --name {kb-name}

# Register raw sources for reference searches
qmd collection add {kb-root}/raw --name {kb-name}-raw
```

### Add Context Descriptions

Context descriptions help qmd understand collection content for better search relevance:

```bash
# Collection-level context
qmd context add qmd://{kb-name} "Knowledge base wiki pages - entities, concepts, topics, analyses"
qmd context add qmd://{kb-name}-raw "Raw source documents - articles, papers, Yuque docs"

# Path-level context for sub-directories
qmd context add qmd://{kb-name}/entities "Entity pages for organizations, systems, APIs, channels"
qmd context add qmd://{kb-name}/concepts "Concept pages for patterns, principles, protocols"
qmd context add qmd://{kb-name}/topics "Topic overview pages for domain area summaries"
qmd context add qmd://{kb-name}/architecture "System architecture documentation and diagrams"
qmd context add qmd://{kb-name}/contracts "API contracts and configuration change records"
qmd context add qmd://{kb-name}/analysis "Filed query results and research findings"
```

### List Collections

```bash
qmd collection list
qmd collection info {kb-name}
```

---

## Indexing and Embedding

### Update Index

Run after ingesting new sources or updating wiki pages:

```bash
# Incremental index update (only changed files)
qmd collection update

# Update specific collection
qmd collection update {kb-name}
```

### Generate Embeddings

```bash
# Generate/update vector embeddings (incremental)
qmd embed

# Force re-embed everything (after model change or corruption)
qmd embed --force
```

> [!tip] Run `qmd collection update` followed by `qmd embed` after every ingest
> or synthesize operation to keep search results current.

---

## Search Strategies

| Strategy | Command | Use When | Speed | Quality |
|---|---|---|---|---|
| Keyword | `qmd search "exact term"` | Known term lookup, exact matches | Fast | Good for specific terms |
| Semantic | `qmd vsearch "conceptual question"` | Conceptual/meaning-based search | Medium | Good for fuzzy concepts |
| Hybrid | `qmd query "complex question"` | Best overall quality, combines all | Slower | Best quality with reranking |

**Decision Flow**:
1. Looking for a specific term or name? → `qmd search`
2. Asking a conceptual "how/why" question? → `qmd vsearch`
3. Complex question needing best results? → `qmd query`
4. Not sure? → Default to `qmd query` (hybrid)

---

## Search Examples

### Keyword Search

```bash
# Basic keyword search
qmd search "payment method configuration" -c {kb-name}

# Limit results
qmd search "settlement" -c {kb-name} -n 5

# JSON output for programmatic use
qmd search "authentication" --json -n 10
```

### Semantic Search

```bash
# Conceptual search
qmd vsearch "how does settlement work" -c {kb-name}

# Search across all collections
qmd vsearch "risk control policies for cross-border payments"

# With score threshold
qmd vsearch "channel onboarding process" --min-score 0.3
```

### Hybrid Search (Recommended Default)

```bash
# Best quality — combines keyword + semantic + reranking
qmd query "relationship between billing and clearing" -c {kb-name}

# Get all files above score threshold
qmd query "risk control" --all --files --min-score 0.3

# Scoped to specific collection
qmd query "API authentication flow" -c {kb-name}
```

### Document Retrieval

```bash
# Retrieve a specific document by path
qmd get "wiki/entities/PaymentGateway.md" --full

# Retrieve multiple documents
qmd multi_get "wiki/entities/Alipay.md" "wiki/concepts/settlement-cycle.md"
```

---

## MCP Server Setup

### Claude Code Integration

Add to `~/.claude/settings.json`:

```json
{
  "mcpServers": {
    "qmd": {
      "command": "qmd",
      "args": ["mcp"]
    }
  }
}
```

**MCP Tools Exposed**:
| Tool | Description |
|---|---|
| `query` | Hybrid search with reranking |
| `get` | Retrieve single document by path |
| `multi_get` | Retrieve multiple documents by path |
| `status` | Check qmd server and collection status |

### HTTP Transport (Shared Server)

For shared/remote access:

```bash
# Start background server on port 8181
qmd mcp --http --daemon

# Check server status
qmd status

# Stop server
qmd mcp stop
```

**HTTP Endpoint**: `http://localhost:8181`

---

## Integration with KB Operations

### After Ingest

```bash
# 1. Update index for new raw files
qmd collection update {kb-name}-raw

# 2. Update embeddings
qmd embed
```

### After Synthesize

```bash
# 1. Update index for new/modified wiki pages
qmd collection update {kb-name}

# 2. Update embeddings
qmd embed
```

### During Query

The skill uses qmd search to find relevant wiki pages:

1. Parse user question into search terms
2. Run `qmd query "{question}" -c {kb-name}` for hybrid search
3. Retrieve top-N results with `qmd get` for full content
4. If results insufficient, broaden to `{kb-name}-raw` collection
5. Synthesize answer from retrieved content

---

## Fallback (qmd Not Installed)

If qmd is not available, the skill degrades gracefully:

**Detection**:
```bash
which qmd  # Check if installed
```

**Fallback Behavior**:
1. Warn the user:
   > qmd is not installed. Search will use index-based navigation which is slower
   > and less accurate. Install with: `npm install -g @tobilu/qmd`
2. Use `index.md` for manual navigation of wiki structure
3. Use `grep_code` on wiki files for keyword-based search as last resort
4. Semantic and hybrid search are NOT available without qmd

**Limitations Without qmd**:
- No semantic search (meaning-based queries fail)
- No vector embeddings or reranking
- Search limited to exact keyword matches via grep
- MCP server not available

