---
name: knowledge-base-builder
version: 1.0.0
description: >
  LLM Wiki 知识库构建与维护 Skill。基于 Karpathy LLM Wiki 方法论，构建三层架构
  （Raw Sources / Wiki / Schema）的结构化 Markdown 知识库。支持多源摄入（语雀、PDF、
  网页、代码仓库）、语义查询（qmd）、健康检查、增量更新。知识库通过 Obsidian 浏览。
  关键词：知识库、LLM Wiki、Karpathy、Obsidian、qmd、知识管理。
description_zh: >
  基于 Karpathy LLM Wiki 方法论的知识库构建器。三层架构（原始源 / Wiki / Schema），
  支持多源摄入、语义检索、健康检查和增量更新，通过 Obsidian 浏览。
---

# 知识库构建器 -- Knowledge Base Builder (Karpathy LLM Wiki)

## 触发条件

Trigger this skill when:
- User requests to create a new knowledge base: `/knowledge-base-builder init`
- User wants to ingest sources into an existing KB: `/knowledge-base-builder ingest`
- User queries a knowledge base for information: `/knowledge-base-builder query`
- User requests a KB health check: `/knowledge-base-builder lint`
- User wants to update/refresh a KB with new or changed sources: `/knowledge-base-builder update`
- Keywords: 知识库, knowledge base, KB, wiki, ingest, 摄入, 知识管理

Do NOT trigger for:
- One-off web searches (use `fetch_content` or `search_web` directly)
- Simple file reading without KB context (use `read_file`)
- Code-only analysis without knowledge structuring (use `search_codebase`)
- Document format conversion only (use `pdf` / `docx` skill directly)

---

## 一、概述

本 Skill 基于 **[Karpathy LLM Wiki 方法论](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)**，构建和维护持久化、可复合增长的结构化 Markdown 知识库。
知识库采用三层架构，LLM 作为知识工人负责阅读原始材料、提炼结构化 Wiki 页面、维护导航索引，
用户通过 Obsidian 浏览、图谱可视化和 Dataview 查询进行知识消费。

### 核心理念

- **持久化**: 知识沉淀为文件，不随对话消失，跨会话持续积累
- **复合增长**: 每次摄入新源，不仅新增页面，还更新已有页面的交叉引用和综合分析
- **三层分离**: Raw（不可变原始材料）、Wiki（LLM 维护的结构化知识）、Schema（LLM 行为配置）
- **双导航文件**: `index.md`（内容目录）和 `log.md`（时间线活动记录）

### 三层架构

| 层 | 目录 | 所有者 | 说明 |
|----|------|--------|------|
| Layer 1: Raw Sources | `raw/` | 不可变 | 原始文档，LLM 只读不写 |
| Layer 2: Wiki | `wiki/` | LLM | LLM 生成维护的结构化 Markdown 页面 |
| Layer 3: Schema | `.schema/` | 用户 + LLM | 知识库配置，定义结构和约定规则 |

---

## 二、依赖

| 依赖 | 用途 | 必需 |
|------|------|------|
| 语雀 MCP (`skylark_*`) | 读取语雀文档和知识库目录 | 条件（语雀源时） |
| `pdf` skill | 解析 PDF 格式源文档 | 条件（PDF 源时） |
| `docx` skill | 解析 DOCX 格式源文档 | 条件（DOCX 源时） |
| qmd CLI / MCP | 向量嵌入、语义搜索、混合检索 | 推荐（大型 KB） |
| git | 版本管理、增量检测、协作 | 推荐 |
| `fetch_content` | 抓取网页内容 | 条件（URL 源时） |

---

## 三、知识库目录结构

```
{kb-root}/
  raw/                              # Layer 1: Raw Sources（不可变）
    assets/                         # 下载的图片/附件
    {source-name}.md                # 剪藏/转换后的源文档
    {source-name}.pdf               # 原始 PDF 文件
  wiki/                             # Layer 2: Wiki（LLM 维护）
    index.md                        # 内容目录：所有页面链接 + 摘要
    overview.md                     # 高层综合：KB 全局知识总结
    entities/                       # 实体页：组织、系统、API、渠道
    concepts/                       # 概念页：模式、原则、协议
    topics/                         # 主题摘要：领域分区
    sources/                        # 每源摘要页：source-{name}.md
    analyses/                       # 归档的查询结果、对比、深度分析
    architecture/                   # 系统架构文档
    contracts/                      # 合约/配置变更详情
    changelog/                      # 跨更新的变更追踪
  log.md                            # 时间线活动日志（全局）
  .schema/                          # Layer 3: Schema（LLM 配置）
    CLAUDE.md                       # Claude Code 的 Schema 指令
    AGENTS.md                       # OpenAI Codex 的 Schema 指令
    conventions.md                  # Wiki 约定：命名、链接、标签规则
    source-types.md                 # 已注册的源类型处理器
    code-repos.md                   # 关联的代码仓库引用
  .qmd/                             # qmd 配置
    qmd.yml                         # qmd collection 配置
  .kb-state.json                    # KB 状态文件（增量更新用）
```

---

## 四、执行流程

### Phase 1 -- 初始化 (kb-init)

**目标**: 创建新知识库，建立完整目录结构和 Schema 文件。

**步骤**:

1. 使用 `AskUserQuestion` 收集初始化参数：
   ```
   question: "请提供知识库初始化信息："
   fields:
     - label: "KB 名称"
       description: "知识库的名称，用于目录命名和 qmd 注册（如 channel-kb）"
       required: true
     - label: "根目录路径"
       description: "知识库本地存储路径（如 ~/knowledge-bases/channel-kb）"
       required: true
     - label: "Git 仓库 URL"
       description: "可选。提供 URL 则 clone，否则本地 git init"
       required: false
     - label: "领域/用途描述"
       description: "知识库的领域范围和用途（如：渠道接入技术知识库）"
       required: true
     - label: "关联代码仓库"
       description: "可选。关联的代码仓库 URL 列表（逗号分隔）"
       required: false
   ```

2. 创建目录结构：
   - 如果提供 Git URL：`git clone {url} {kb-root}`
   - 否则：`mkdir -p {kb-root}` + `git init`
   - 创建所有子目录：`raw/assets/`, `wiki/entities/`, `wiki/concepts/`, `wiki/topics/`,
     `wiki/sources/`, `wiki/analyses/`, `wiki/architecture/`, `wiki/contracts/`,
     `wiki/changelog/`, `.schema/`, `.qmd/`

3. 生成 `.gitignore`：
   ```
   .qmd/cache/
   .kb-state.json
   *.DS_Store
   ```

4. 生成初始 Schema 文件：

   **`.schema/CLAUDE.md`** -- Claude Code 的 KB 操作指令：
   - KB 结构说明、导航流程（先读 index.md）
   - 摄入流程（raw → wiki 提炼 → 更新索引）
   - 页面更新规则（保留 frontmatter、使用 wikilinks）
   - qmd 命令参考
   - 领域特定约定

   **`.schema/AGENTS.md`** -- OpenAI Codex 的等效指令

   **`.schema/conventions.md`** -- Wiki 约定规则：
   - 文件命名：kebab-case，无空格
   - 链接：统一使用 `[[Page Name]]` wikilinks
   - 标签：`#domain/subtopic` 层级标签
   - Frontmatter：必填字段列表
   - 页面类型定义

   **`.schema/source-types.md`** -- 已注册源类型及处理方式

   **`.schema/code-repos.md`** -- 关联代码仓库（如有）

5. 生成初始 `wiki/index.md`：
   ```markdown
   ---
   title: Index
   type: index
   updated: {date}
   ---
   # {KB Name} - 内容目录

   > 本文件是知识库的中央导航。所有 Wiki 页面均在此注册。

   ## Overview
   - [[overview]] — 知识库全局总结

   ## Entities
   （暂无，摄入后自动填充）

   ## Concepts
   （暂无）

   ## Topics
   （暂无）

   ## Sources
   （暂无）

   ## Analyses
   （暂无）
   ```

6. 生成初始 `log.md`：
   ```markdown
   # {KB Name} - Activity Log

   ## [{date}] init | Knowledge Base Created
   - Name: {kb-name}
   - Path: {kb-root}
   - Domain: {domain-description}
   - Associated repos: {repos or "none"}
   ```

7. 生成初始 `wiki/overview.md`：
   ```markdown
   ---
   title: Overview
   type: overview
   tags: []
   created: {date}
   updated: {date}
   sources: []
   ---
   # {KB Name} - Overview

   {domain-description}

   > 本页在每次摄入新源后自动更新，综合全库知识。
   ```

8. 注册 qmd collection（如 qmd 可用）：
   ```bash
   qmd collection add {kb-root}/wiki --name {kb-name}
   ```
   生成 `.qmd/qmd.yml` 配置文件。

9. 初始化 `.kb-state.json`：
   ```json
   {
     "kb_name": "{kb-name}",
     "created_at": "{timestamp}",
     "last_updated": "{timestamp}",
     "sources": [],
     "stats": { "total_pages": 1, "total_sources": 0 }
   }
   ```

10. 执行初始 git commit：`git add -A && git commit -m "init: {kb-name} knowledge base"`

---

### Phase 2 -- 摄入 (kb-ingest)

**目标**: 接受源材料，提炼为结构化 Wiki 页面，更新索引和日志。

**步骤**:

1. 接收源材料规格（URL、本地文件路径、语雀链接等），检测源类型：

   **源类型路由表：**

   | 源类型 | 检测规则 | 处理方式 |
   |--------|---------|----------|
   | Web 文章 URL | `http(s)://` 非语雀域名 | `fetch_content(url=...)` 获取内容 |
   | 本地 Markdown | 文件路径 `.md` | 复制到 `raw/`，直接读取 |
   | 本地 PDF | 文件路径 `.pdf` | 复制到 `raw/`，`Skill(skill="pdf")` 解析 |
   | 本地 DOCX | 文件路径 `.docx` | 复制到 `raw/`，`Skill(skill="docx")` 解析 |
   | 语雀单篇文章 | `yuque.com/` 或 `yuque.antfin.com/` URL | `skylark_resolve_url` + `skylark_doc_detail` |
   | 语雀知识库目录 | 语雀 repo URL 或用户指定为「整个知识库」 | `skylark_repo_docs_list` + 遍历全部文档 |
   | 代码仓库 | Git clone URL 或本地 repo 路径 | `git clone` + 结构分析 |

2. 获取源内容：
   - 按路由表调用对应工具获取原始内容
   - 将原始文件保存到 `raw/` 目录（对于 URL 源，保存为 `raw/{slugified-title}.md`）
   - 下载源中引用的图片到 `raw/assets/`（替换原文中的 URL 为本地路径）

3. **Narrative Analysis（叙事分析，预提取）**：

   Before extracting entities and concepts, analyze the source document for:

   1. **Main argument or story**: What is the source's central thesis or narrative arc? (e.g., "This document argues that all five business models evolved as strategies for merchant acquisition")
   2. **Evolution/progression**: Does the source describe how something changed over time, version history, or predecessor→successor chains?
   3. **Constraints and risks**: What limitations, regulatory requirements, numerical thresholds, failure modes, or risk allocations does the source document?
   4. **Concrete examples**: What specific real-world names, numbers, identifiers, or scenarios does the source provide?

   Record these findings as extraction metadata. They MUST be distributed into the appropriate wiki page sections:
   - Main argument → Source page's "Narrative Thread" section
   - Evolution → Concept "Evolution" sections, or entity "History / Timeline" sections
   - Constraints → Concept/entity "Constraints & Edge Cases" sections
   - Examples → Concept "Examples" sections
   - Risk allocations → Documented as structured party→responsibility mappings

4. 提炼 Wiki 页面（核心环节）：
   - 阅读源内容，提取 **关键实体**（组织、系统、API、人物等）
   - 提取 **核心概念**（模式、原则、协议、流程等）
   - 与用户讨论：哪些实体/概念值得独立建页？有无补充上下文？
   - 生成以下页面：

   **a) 源摘要页** `wiki/sources/source-{name}.md`：
   ```markdown
   ---
   title: "Source: {Source Title}"
   type: source
   tags: ["{domain-tag}"]
   created: {date}
   updated: {date}
   sources: ["raw/{filename-or-path}"]
   direct_link: "raw/{filename-or-path}"
   aliases: ["{short-name}"]
   ---
   # {Source Title}

   ## Direct Link
   `{relative/path/to/raw/source/file}`

   ## Summary
   {Comprehensive summary of the source document's main content, purpose, narrative arc, and key conclusions. Length proportional to source complexity.}

   ## Narrative Thread
   {3-5 sentences describing the source's main argument/story flow and logical progression.}

   ## Key Takeaways
   - {Takeaway 1}
   - {Takeaway 2}
   - ...

   ## Entities Mentioned
   - [[{Entity 1}]] — {context in which this entity appears}
   - ...

   ## Concepts Introduced
   - [[{Concept 1}]] — {how this source defines or uses it}
   - ...

   ## Constraints & Risks Documented
   | Constraint / Risk | Type | Details |
   |---|---|---|
   | {constraint} | regulatory / operational / technical | {details} |

   ## Cross-references to Updated Pages
   - [[{entity-page}]] — {what was added/updated}
   - [[{concept-page}]] — {created from this source}
   ```

   **b) 实体页** `wiki/entities/{entity-name}.md`（新建或追加）：
   - 如果实体页已存在：追加新源的信息，更新 sources 列表
   - 如果是新实体：创建页面，包含定义、属性、关联实体

   **c) 概念页** `wiki/concepts/{concept-name}.md`（新建或追加）

   **d) 主题页** `wiki/topics/{topic-name}.md`（按需新建或更新）

   #### Comparative Content Detection

   When a source document explicitly compares 2+ concepts, models, or approaches:
   - Create or update a dedicated `wiki/analyses/` page using the **Comparison / Analysis Page** template (with required sections: Overview, Comparison Matrix, When to Use Each, Key Trade-offs, Related Pages)
   - This is IN ADDITION to creating/updating individual concept pages
   - The analysis page should contain the full comparison matrix and trade-off analysis
   - Individual concept pages should link to the analysis page via their Related Concepts section
   - Examples of comparative content triggers: "X vs Y", side-by-side tables, "differences between", mode/model comparison sections

5. **Completeness Check（完整性检查，后生成）**：

   After generating or updating wiki pages from a source, perform a self-audit by comparing source content against generated pages:

   1. **Constraint coverage**: Does every constraint, threshold, or restriction mentioned in the raw source appear in at least one wiki page's appropriate constraints section ('Constraints & Edge Cases' on concept pages, 'Constraints & Compliance' on entity pages, or 'Constraints & Risks Documented' on source pages)?
   2. **Example coverage**: Does every concrete example (specific names, numbers, real-world scenarios) from the source appear in at least one wiki page?
   3. **Narrative arc**: Is the source's main argument or story represented across wiki pages (even if distributed)?
   4. **Risk allocations**: Are all liability/risk-sharing descriptions documented with explicit party→responsibility mappings?
   5. **Numerical thresholds**: Do all specific numbers/thresholds (e.g., "$1M USD", "100M USD") appear in wiki pages?

   If gaps are found:
   - Add missing content to the most appropriate existing wiki page
   - If no appropriate page exists, create one
   - If content truly cannot fit, add a `> [!warning] Information loss` callout in the source summary page, noting what was omitted and where readers can find it in the raw source

6. 更新导航文件：
   - **`wiki/index.md`**: 在对应分区添加新页面链接和单行摘要
   - **`log.md`**: 追加摄入记录
     ```
     ## [{date}] ingest | {Source Title}
     - Source type: {type}
     - Raw file: raw/{filename}
     - Pages created: {list}
     - Pages updated: {list}
     - Entities extracted: {count}
     - Concepts extracted: {count}
     ```

7. 更新 `wiki/overview.md`：将新源的知识整合到全局综合页

8. 更新 `.kb-state.json`：记录新源及其元数据

9. 运行 qmd 嵌入（如可用）：
   ```bash
   qmd embed --collection {kb-name}
   ```

10. **Quality Validation（质量验证，终检）**：

    After all pages are generated, updated, and navigation is refreshed, perform a final quality validation pass. This is an LLM self-check applied to all pages created or updated during this ingestion cycle.

    **Quality Checks:**

    | Check | Condition | Action if Failed |
    |-------|-----------|------------------|
    | **Examples present** | Every concept page with `confidence: high` or `medium` must have ≥1 concrete example in its Examples section | Add an example from the source material, or flag with `> [!question] Missing example — source may not provide concrete scenarios for this concept` |
    | **Constraints documented** | If the source mentions any constraint, limit, restriction, or threshold, the corresponding wiki page must have a populated Constraints & Edge Cases section | Add the missing constraints to the appropriate page |
    | **Narrative preserved** | If the source has a clear argumentative structure (problem → solution → trade-offs), at least one wiki page must capture the "why" in its Why This Exists section | Add the narrative to the most relevant concept or topic page |
    | **Risk allocation** | If the source describes liability, risk sharing, or responsibility distribution between parties, a wiki page must document this explicitly | Add a risk allocation table or list to the relevant page |
    | **Threshold values** | Any specific numerical thresholds in the source (e.g., "$1M USD", "100M USD", "90 days") must appear in at least one wiki page | Add to the Constraints & Edge Cases section of the relevant page |
    | **Evolution documented** | If the source describes version history, model evolution, or temporal progression, a wiki page must capture this in an Evolution section | Add the evolution chain to the most relevant concept or entity page |
    | **Analysis page triggered** | If the source compares 2+ concepts/models side-by-side, an analysis page must exist in `wiki/analyses/` | Create or update the appropriate analysis page |

    **Validation Output:**

    After running all checks, append a brief validation summary to `log.md`:

    ```
    [YYYY-MM-DD] Quality validation for {source-name}: {N} checks passed, {M} gaps found and remediated
    ```

    If any gaps could not be remediated (e.g., source provides no concrete examples for a concept), document this in the source summary page with a `> [!question]` callout.

11. Git commit：`git add -A && git commit -m "ingest: {source-title}"`

**批量摄入模式（语雀知识库目录）：**

当源为语雀整个知识库时：
1. 调用 `skylark_repo_docs_list` 获取全部文档列表
2. 展示文档清单，使用 `AskUserQuestion` 确认摄入范围（全部/部分/排除某些）
3. 按顺序逐篇摄入，每篇执行上述步骤 2-8
4. 每 5 篇展示进度：`[12/47] 已摄入 12 篇，创建 23 个实体页，8 个概念页`
5. 全部完成后统一执行 `qmd embed` 和 git commit

#### Enrichment Source Perspective（富化策略的源视角保留）

When using the enrichment strategy (high overlap detected), preserve each source's unique contribution:

- After enriching an existing wiki page with content from a new source, add a source perspective callout if the new source frames the topic differently:

  > [!info] Source perspective: {source-name}
  > This source emphasizes {unique framing/angle} compared to existing content.

- This ensures that even when factual content overlaps, unique perspectives, framings, or emphasis from each source are preserved.
- During enrichment, pay special attention to constraints, examples, and risk models that may be NEW even when the core concepts overlap.

---

### Phase 3 -- 查询 (kb-query)

**目标**: 利用知识库回答用户问题，必要时将查询结果归档为新页面。

**步骤**:

1. 读取 `wiki/index.md` 定位相关页面

2. 根据 KB 规模选择检索策略：

   | KB 规模 | 页面数 | 策略 |
   |---------|--------|------|
   | 小型 | < 50 | 直接读取 index.md 导航到相关页面 |
   | 中型 | 50-200 | index.md 导航 + `qmd search "{keyword}"` 辅助 |
   | 大型 | > 200 | `qmd vsearch "{semantic query}"` 语义搜索优先 |
   | 复杂查询 | 任意 | `qmd query "{question}"` 混合检索 + 重排序 |

3. 读取检索到的相关页面，综合信息回答用户问题

4. 如果 `.schema/code-repos.md` 中有关联代码仓库：
   - 对涉及代码实现的问题，补充代码库分析（使用 `search_codebase` / `grep_code`）
   - 代码分析结果综合到回答中，但 **不将代码复制到 KB**
   - 仅在 wiki 页面中以路径/URL 引用代码位置

5. 判断查询结果是否值得归档：
   - 如果是复杂分析、对比、深度研究 → 归档为 `wiki/analyses/{topic}.md`
   - 如果是简单事实查询 → 仅回答，不归档
   - 使用 `AskUserQuestion` 确认："此查询结果是否值得归档到知识库？"

6. 如归档：更新 `wiki/index.md`（Analyses 分区）和 `log.md`

---

### Phase 4 -- 健康检查 (kb-lint)

**目标**: 对知识库进行全面健康检查，输出问题报告和改进建议。

**检查项：**

| 检查类别 | 检查内容 | 严重级别 |
|----------|---------|----------|
| 矛盾检测 | 不同页面对同一事实的矛盾描述 | ERROR |
| 过时信息 | 旧源的声明被新源内容取代 | WARNING |
| 孤岛页面 | 无任何入站 `[[wikilink]]` 的页面 | WARNING |
| 概念缺页 | 被频繁提及但没有独立页面的概念/实体 | INFO |
| 缺失交叉引用 | 相关页面间缺少 wikilink 互链 | INFO |
| 数据空白 | 可通过 web 搜索补充的信息缺口 | INFO |
| 断链检测 | 指向不存在页面的 `[[wikilink]]` | ERROR |
| Frontmatter 一致性 | 页面缺少必填 YAML 字段 | WARNING |
| 源覆盖度 | raw/ 中已有但未摄入 wiki 的源文件 | INFO |

**步骤**:

1. 遍历 `wiki/` 下所有 `.md` 文件
2. 解析每个页面的 frontmatter 和 wikilinks
3. 构建页面引用图（谁链接了谁）
4. 逐项执行上述检查
5. 生成 lint 报告：

   ```markdown
   # KB Lint Report - {kb-name}
   > Date: {date} | Pages scanned: {count} | Issues found: {count}

   ## Summary
   | Severity | Count |
   |----------|-------|
   | ERROR    | {n}   |
   | WARNING  | {n}   |
   | INFO     | {n}   |

   ## Errors
   - [ ] **Broken wikilink**: [[NonExistent Page]] in wiki/entities/foo.md:15
   - [ ] **Contradiction**: Settlement cycle described as T+1 in source-a.md but T+2 in source-b.md

   ## Warnings
   - [ ] **Orphan page**: wiki/concepts/old-protocol.md has no inbound links
   - [ ] **Stale claim**: wiki/entities/channel-x.md references API v1, but source-new.md confirms v2
   - [ ] **Missing frontmatter**: wiki/topics/payments.md lacks 'tags' field

   ## Info
   - [ ] **Missing page**: "HMAC Authentication" mentioned 5 times but has no page
   - [ ] **Missing cross-ref**: wiki/entities/channel-a.md and wiki/entities/channel-b.md both discuss settlement but don't link each other
   - [ ] **Data gap**: No information about rate limits — consider web search

   ## Suggested Actions
   1. Create page: [[HMAC Authentication]]
   2. Add cross-references between Channel A and Channel B entity pages
   3. Search web for "{channel} API rate limits" to fill data gap
   4. Update Channel X entity page with API v2 information from source-new
   ```

6. 使用 `AskUserQuestion` 展示报告摘要，询问是否自动修复可修复项
7. 追加到 `log.md`：`## [{date}] lint | Health check completed ({n} issues)`

---

### Phase 5 -- 增量更新 (kb-update)

**目标**: 检测源变更，仅处理新增/修改的内容，保持 KB 同步。

**步骤**:

1. 读取 `.kb-state.json` 获取已知源列表和上次更新时间

2. 按源类型检测变更：

   | 源类型 | 变更检测方式 |
   |--------|------------|
   | 语雀知识库 | `skylark_repo_docs_list` 重新扫描，对比文档 updated_at 时间戳 |
   | Git 仓库源 | 在 raw/ 对应目录执行 `git pull` + `git diff HEAD@{last_update}` |
   | 本地文件 | 对比文件修改时间与 `.kb-state.json` 记录的时间 |
   | 代码仓库 | `git log --since="{last_update}"` 检查新 commit |

3. 生成变更摘要，展示给用户确认：
   ```
   question: "检测到以下变更，是否确认更新？"
   changes:
     - "[NEW] 语雀文档: 渠道接入规范 v3.2 (2026-04-01)"
     - "[MODIFIED] 语雀文档: 结算流程说明 (updated 2026-03-28)"
     - "[NEW] Code repo: 3 new commits in payment-gateway (feat: add CLP support)"
   options:
     - "全部更新"
     - "选择性更新"
     - "跳过本次"
   ```

4. 对确认更新的源，通过 Phase 2 摄入流程处理：
   - 新增源：完整摄入
   - 修改源：重新读取，对比旧版摘要，更新相关 Wiki 页面
   - 重要变更记录到 `wiki/changelog/{date}-{source}.md`

5. 代码仓库更新处理：
   - 分析新 commit 的 diff，识别架构/合约变更
   - 更新 `wiki/architecture/` 和 `wiki/contracts/` 相关页面
   - 不复制代码，以引用方式记录变更

6. 更新 `.kb-state.json`：刷新源时间戳和统计

7. 运行 `qmd embed` 更新向量嵌入

8. 追加到 `log.md`：
   ```
   ## [{date}] update | Incremental Update
   - New sources: {n}
   - Modified sources: {n}
   - Pages created: {list}
   - Pages updated: {list}
   - Changelog entries: {list}
   ```

9. Git commit：`git add -A && git commit -m "update: incremental sync {date}"`

---

## 五、Obsidian 兼容性

### YAML Frontmatter（每个 Wiki 页面必须包含）

```yaml
---
title: "Page Title"
type: entity | concept | topic | source | analysis | overview | index
tags:
  - "#domain/payment"
  - "#type/api"
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources:
  - "raw/source-file.md"
aliases:
  - "Alternative Name"
---
```

### Wikilinks

- 所有页面间交叉引用**必须**使用 `[[Page Name]]` 格式（NOT markdown `[text](url)` links）
- 支持 `[[Page Name|Display Text]]` 别名链接
- 支持 `[[Page Name#Section]]` 章节链接

### 标签

- 使用 `#tag` 格式，支持层级标签：`#domain/payment`, `#type/api`, `#status/active`
- 标准标签前缀：
  - `#domain/` — 业务领域
  - `#type/` — 页面子类型
  - `#status/` — 状态标记
  - `#source/` — 来源类型

### Dataview 兼容

Frontmatter 字段可被 Obsidian Dataview 插件查询，支持动态表格：
```dataview
TABLE type, updated, length(sources) as "Source Count"
FROM "wiki/entities"
SORT updated DESC
```

### Graph View 优化

- 通过丰富的 wikilink 互链提升图谱可视化效果
- 每个页面至少有 1 个入站链接（避免孤岛）
- 实体页之间建立关联链接（如：上下游系统、依赖关系）

### Marp 演示支持

Wiki 内容可导出为 Marp 格式用于演示（在 analyses/ 中生成 slide deck）

---

## 六、qmd 集成

### 初始化

```bash
# 创建 qmd collection
qmd collection add {kb-root}/wiki --name {kb-name}

# 添加上下文注解（可选）
qmd context add {kb-root}/.schema/CLAUDE.md --collection {kb-name}
```

生成 `.qmd/qmd.yml`：
```yaml
collections:
  - name: "{kb-name}"
    path: "{kb-root}/wiki"
    glob: "**/*.md"
    ignore:
      - "index.md"
```

### 摄入/更新后嵌入

每次摄入或更新后执行：
```bash
qmd embed --collection {kb-name}
```

### 查询策略

| 命令 | 适用场景 | 示例 |
|------|---------|------|
| `qmd search "{keyword}"` | 精确关键词搜索 | `qmd search "settlement cycle"` |
| `qmd vsearch "{query}"` | 语义相似搜索 | `qmd vsearch "how does refund work"` |
| `qmd query "{question}"` | 混合检索 + 重排序（最强） | `qmd query "compare settlement flows of channel A and B"` |

### MCP Server 集成

如使用 Claude Code，配置 qmd MCP server 以获得原生 qmd 工具支持：
```json
{
  "mcpServers": {
    "qmd": {
      "command": "qmd",
      "args": ["mcp-server"]
    }
  }
}
```

### 降级策略

如 qmd 未安装：
- 所有检索退化为 index.md 手动导航 + `grep_code` 全文搜索
- 跳过 `qmd embed` 步骤
- 在 `log.md` 中标注：`[WARN] qmd not available, using index-only navigation`

---

## 七、Schema 生成

### `.schema/CLAUDE.md` 内容结构

```markdown
# {KB Name} - Schema for Claude Code

## KB Structure
{三层架构说明，目录布局}

## Navigation Workflow
1. Always read wiki/index.md first
2. Follow [[wikilinks]] to relevant pages
3. For large KB: use qmd search/vsearch/query

## Ingest Workflow
1. Save raw source to raw/
2. Read and extract entities/concepts
3. Create/update wiki pages
4. Update index.md and log.md
5. Run qmd embed

## Page Update Rules
- Preserve YAML frontmatter
- Use [[wikilinks]] for cross-references
- Update 'updated' date field
- Add new sources to 'sources' list
- Maintain existing content, append new information

## Associated Code Repos
{from .schema/code-repos.md}

## qmd Commands
{常用命令参考}

## Domain Conventions
{领域特定约定，随 KB 增长演进}
```

### Schema 演进

- Schema 初始简洁，随 KB 增长逐步丰富
- 每次摄入后评估是否需要更新 Schema（新的源类型、新的领域约定）
- 用户可随时编辑 Schema 文件调整 LLM 行为

---

## 八、代码仓库集成

### `.schema/code-repos.md` 结构

```markdown
# Associated Code Repositories

| Repo Name | Clone URL | Branch | Local Path | Description |
|-----------|-----------|--------|------------|-------------|
| payment-gateway | git@github.com:org/payment-gateway.git | main | ~/repos/payment-gateway | 支付网关核心代码 |
| channel-adapter | git@github.com:org/channel-adapter.git | develop | ~/repos/channel-adapter | 渠道适配层 |
```

### 集成规则

- **查询时**: 对涉及代码实现的问题，补充代码库分析（read code, search symbols）
- **结果输出**: 综合到 `wiki/architecture/` 和 `wiki/contracts/` 页面
- **不复制代码**: 代码以路径/URL 引用，不复制到 KB 中
- **更新时**: 检测代码仓库新 commit，分析架构/合约变更，更新相关 Wiki 页面
- **与 change-impact-analysis Skill 联动**: 代码变更影响面可触发 KB 更新

---

## 输入

| 输入项 | 来源 | 必需 |
|--------|------|------|
| 操作类型 (init/ingest/query/lint/update) | 用户指令 | 是 |
| KB 名称 | 用户提供（init 时） | init 时必需 |
| KB 根目录路径 | 用户提供或从 .kb-state.json 读取 | 是 |
| 源 URL / 文件路径 | 用户提供（ingest 时） | ingest 时必需 |
| 查询问题 | 用户提供（query 时） | query 时必需 |
| Git 仓库 URL | 用户提供（init 时可选） | 否 |
| 关联代码仓库 | 用户提供（init 时可选） | 否 |
| 领域/用途描述 | 用户提供（init 时） | init 时必需 |

## 输出

| 输出 | 路径 | 说明 |
|------|------|------|
| KB 完整目录结构 | `{kb-root}/` | 三层架构全部文件 |
| Wiki 页面 | `{kb-root}/wiki/**/*.md` | 实体/概念/主题/源摘要/分析 |
| 内容索引 | `{kb-root}/wiki/index.md` | 全部页面链接和摘要 |
| 活动日志 | `{kb-root}/log.md` | 时间线操作记录 |
| Schema 文件 | `{kb-root}/.schema/*` | LLM 配置指令 |
| KB 状态 | `{kb-root}/.kb-state.json` | 增量更新状态 |
| qmd 索引 | `{kb-root}/.qmd/` | 向量嵌入和搜索索引 |
| Lint 报告 | 输出到用户 + log.md | 健康检查结果 |

---

## 错误处理

| 错误场景 | 处理策略 |
|----------|----------|
| 语雀不可访问 | 提示用户检查 MCP 配置和权限，跳过语雀源继续 |
| qmd 未安装 | 降级为 index-only 导航，跳过 embed 步骤，提示安装建议 |
| Git 操作失败 | 提示错误详情，尝试不使用 git 继续操作 |
| 超大源文档 (>100 页 PDF) | 分段处理，每段提炼后合并；提示用户可能需要较长时间 |
| 信息矛盾（新源与已有 Wiki 冲突） | 使用 `AskUserQuestion` 展示矛盾，用户选择保留哪个版本 |
| 代码仓库 clone 失败 | 提示检查 SSH key / 权限，标记代码集成为不可用，继续其他操作 |
| 语雀批量摄入中断 | 保存进度到 `.kb-state.json`，支持从断点恢复 |
| 页面 frontmatter 解析错误 | 跳过该页面，在 lint 报告中标记为 ERROR |
| 磁盘空间不足 | 检测并提前警告，建议清理或更换路径 |

---

## Tips & Tricks

以下最佳实践来自 Karpathy LLM Wiki 方法论和实际使用经验：

1. **Obsidian Web Clipper**: 安装浏览器扩展，一键将网页保存为 `raw/` 中的 Markdown 源文件
2. **图片本地化**: 始终将源文档中的图片下载到 `raw/assets/`，LLM 无法访问外部图片 URL
3. **Obsidian Graph View**: 利用图谱视图可视化 Wiki 结构，快速发现孤岛页面和知识聚类
4. **Git 版本管理**: 使用 Git 管理 KB，获得完整变更历史，支持多人协作和回滚
5. **Schema 渐进演化**: 初始 Schema 保持简洁，随着 KB 增长逐步添加领域特定约定
6. **逐源摄入**: 每次摄入一个源，确保提炼质量；批量摄入时也是逐篇处理
7. **先查后写**: 摄入新源前，先查询已有 Wiki 页面，避免重复和矛盾
8. **定期 Lint**: 每摄入 10 个源后执行一次 `kb-lint`，保持 KB 健康度
9. **标签纪律**: 保持标签体系一致，定义好前缀后严格遵守，避免标签爆炸
10. **交叉引用**: 每创建一个新页面，至少建立 2 个到已有页面的 wikilink，保持图谱连通

