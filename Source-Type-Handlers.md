# Source Type Handlers

## Handler Details

### Web Article URL Handler

**Trigger**: URL starting with `http://` or `https://` that is NOT a Yuque domain (`yuque.com`, `yuque.antfin.com`)

**Process**:
1. Validate URL format and accessibility
2. Fetch content:
   ```
   fetch_content(url="{url}", query="Extract main article content")
   ```
3. Convert fetched content to clean markdown:
   - Strip navigation, ads, sidebars, footers
   - Preserve headings, lists, tables, code blocks
   - Convert relative links to absolute URLs
4. Extract metadata:
   | Field | Extraction Method |
   |---|---|
   | title | `<title>` tag or first `# heading` |
   | author | `<meta name="author">` or byline detection |
   | date | `<meta name="date">` or published date in content |
   | url | Original URL |
5. Handle images:
   - Download referenced images to `raw/assets/{slugified-title}/`
   - Rewrite image paths in markdown: `![alt](raw/assets/{slug}/image.png)`
   - Skip external CDN images that are decorative (icons, avatars)
6. Save as `raw/{slugified-title}.md` with YAML frontmatter

**Storage**: `raw/{slugified-title}.md`

**Error Scenarios**:
- 404 / unreachable: Report error, skip ingestion
- Paywall / login required: Warn user, save whatever partial content was fetched
- Heavy JS rendering: Suggest user use Obsidian Web Clipper to pre-process

**Tips**: Obsidian Web Clipper can pre-process articles into clean markdown before ingestion. If user provides a `.md` file clipped from the web, use the Local Markdown handler instead.

---

### Local Markdown File Handler

**Trigger**: Local file path ending in `.md`

**Process**:
1. Validate file exists and is readable:
   ```
   read_file(file_path="{path}")
   ```
2. Copy content to `raw/` preserving original filename
3. Scan for image references (`![...](...)`)
4. For each referenced image:
   - Resolve relative path from source file location
   - Copy image to `raw/assets/`
   - Rewrite image path in the copied markdown
5. Preserve existing YAML frontmatter if present

**Storage**: `raw/{original-filename}.md`

**Metadata Extraction**:
| Field | Source |
|---|---|
| title | Frontmatter `title` or first `# heading` |
| created | Frontmatter `date` or file creation date |
| source_type | `local-markdown` |

**Error Scenarios**:
- File not found: Report error with exact path attempted
- Binary file with .md extension: Detect and reject
- Encoding issues: Attempt UTF-8, fall back to Latin-1

---

### Local PDF Handler

**Trigger**: Local file path ending in `.pdf`

**Process**:
1. Validate file exists
2. Keep original PDF in `raw/{filename}.pdf`
3. Extract text content:
   ```
   Skill(skill="pdf")
   ```
   Provide the PDF path and instruct extraction of all text content
4. Save extracted markdown alongside: `raw/{filename}.md`
5. Extract metadata from PDF properties (title, author, creation date)

**Storage**:
- Original: `raw/{filename}.pdf`
- Extraction: `raw/{filename}.md`

**Metadata Extraction**:
| Field | Source |
|---|---|
| title | PDF metadata title or first heading in extracted text |
| author | PDF metadata author |
| date | PDF metadata creation date |
| source_type | `pdf` |

**Limitations**:
- Tables may lose structure — flag for manual review
- Scanned PDFs (image-based) may have OCR errors
- Complex layouts (multi-column) may interleave text incorrectly
- Embedded images are not extracted

**Error Scenarios**:
- Encrypted/password-protected PDF: Report to user, cannot extract
- Corrupted file: Report error, skip

---

### Local DOCX Handler

**Trigger**: Local file path ending in `.docx`

**Process**:
1. Validate file exists
2. Keep original DOCX in `raw/{filename}.docx`
3. Extract content:
   ```
   Skill(skill="docx")
   ```
   Provide the DOCX path and instruct full content extraction
4. Save extracted markdown: `raw/{filename}.md`
5. Extract images embedded in DOCX to `raw/assets/{filename}/`

**Storage**:
- Original: `raw/{filename}.docx`
- Extraction: `raw/{filename}.md`

**Metadata Extraction**:
| Field | Source |
|---|---|
| title | DOCX properties title or first heading |
| author | DOCX properties author |
| date | DOCX properties last modified date |
| source_type | `docx` |

**Error Scenarios**:
- Legacy `.doc` format: Warn user, suggest converting to `.docx`
- Corrupted file: Report error, skip

---

### Yuque Single Article Handler

**Trigger**: URL containing `yuque.com` with a full document path (e.g. `yuque.com/{group}/{repo}/{slug}` — 3+ path segments after domain)

**Process**:
1. Resolve URL to document ID:
   ```
   MCP: skylark_resolve_url(url="{yuque_url}")
   ```
2. Fetch full document content:
   ```
   MCP: skylark_doc_detail(doc_id={resolved_doc_id})
   ```
3. Convert Yuque lake format to standard markdown:
   - Transform lake-specific card blocks to markdown equivalents
   - Convert Yuque internal links to plain text or wikilinks
   - Handle embedded attachments references
4. Extract metadata from API response:
   | Field | API Field |
   |---|---|
   | title | `title` |
   | author | `creator.name` |
   | updated | `content_updated_at` |
   | url | Original Yuque URL |
   | source_type | `yuque` |
5. Save processed markdown

**Storage**: `raw/yuque-{slug}.md`

**Error Scenarios**:
- Document not found (deleted/moved): Report error with URL
- Permission denied: Inform user, suggest checking Yuque access
- Lake format parsing failure: Save raw content, flag for manual cleanup

---

### Yuque Knowledge Base Directory Handler

**Trigger**: URL pointing to a Yuque repo/knowledge base (e.g. `yuque.com/{group}/{repo}` — exactly 2 path segments, no document slug)

**Process**:
1. Resolve URL to repo info:
   ```
   MCP: skylark_resolve_url(url="{repo_url}")
   ```
2. List all documents in the knowledge base:
   ```
   MCP: skylark_repo_docs_list(repo_id={repo_id}, namespace="{namespace}")
   ```
3. For each document in the listing:
   a. Fetch full content:
      ```
      MCP: skylark_doc_detail(doc_id={doc_id})
      ```
   b. Convert lake format to standard markdown
   c. Save as `raw/yuque-{slug}.md`
   d. Add small delay (1-2 seconds) between API calls
   e. Update progress in `.kb-state.json`:
      ```json
      {
        "yuque_batch": {
          "repo_url": "...",
          "total_docs": 42,
          "completed": 15,
          "last_doc_id": "...",
          "status": "in_progress"
        }
      }
      ```

**Batch Processing Rules**:
- Process documents sequentially (not in parallel)
- Preserve Yuque's document hierarchy in naming: `raw/yuque-{parent-slug}-{child-slug}.md`
- Track progress in `.kb-state.json` so interrupted batches can resume
- On resume: read `.kb-state.json`, skip already-completed documents

**Rate Limiting**:
- 1-2 second delay between `skylark_doc_detail` calls
- If rate-limited (429 response), back off exponentially

**Error Scenarios**:
- Repo not found: Report error
- Partial failure (some docs fail): Continue with remaining, report failures at end
- Interrupted: Resume from `.kb-state.json` on next invocation

---

### Code Repository Handler

**Trigger**: Git URL (ending in `.git`) or user explicitly states "code repo" / provides a local repository path

**Process**:
1. Obtain local clone:
   - If Git URL: `git clone {url} {local-path}`
   - If local path: Validate it is a Git repository (`git -C {path} status`)
2. Analyze repository structure:
   - Read `README.md` if present
   - Generate directory tree (depth 3)
   - Identify key config files (`package.json`, `pom.xml`, `go.mod`, etc.)
   - Identify primary language and framework
3. Register in `.schema/code-repos.md`:
   ```markdown
   ## {repo-name}
   - URL: {clone-url}
   - Branch: {default-branch}
   - Local path: {absolute-path}
   - Language: {primary-language}
   - Last analyzed: {date}
   ```
4. Generate analysis outputs:
   - Architecture overview → `wiki/architecture/{repo-name}.md`
   - API contracts (if detected) → `wiki/contracts/{repo-name}-api.md`

**Important**: Do NOT copy source code files into `raw/`. Code stays in its repository. Only metadata and analysis outputs go into the KB.

**Storage**:
- Registration: `.schema/code-repos.md`
- Analysis: `wiki/architecture/` and `wiki/contracts/`

**Ongoing Usage**:
- During queries, source code can be read on-demand via `read_file` for deep analysis
- Code changes can trigger wiki page updates (architecture, contracts)

**Error Scenarios**:
- Clone fails (auth, network): Report error, suggest SSH keys or token
- Not a Git repo: Report error, suggest correct path
- Very large repo: Warn user about analysis time, proceed with shallow clone (`--depth 1`)

