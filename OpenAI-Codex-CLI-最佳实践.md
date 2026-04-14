# OpenAI Codex CLI 最佳实践

## 1. 五大核心系统

Codex CLI 的能力由五个系统协同构成，掌握它们是高效使用的基础。

### 1.1 config.toml

全局配置文件，位于 `~/.codex/config.toml`。

推荐起步配置：

```toml
model = "o4-mini"                    # 或 codex-mini, gpt-5-codex
model_reasoning_effort = "high"      # low / medium / high
approval_policy = "on-failure"       # suggest / on-failure / never
sandbox_mode = "workspace-write"     # read-only / workspace-write / danger-full-access
history.persistence = "save-all"     # 保留所有会话记录
file_opener = "vscode"               # 编辑器集成
```

审批策略选择指南：

| 场景 | approval_policy | sandbox_mode |
|------|----------------|--------------|
| 初次使用 / 敏感仓库 | `suggest` | `workspace-write` |
| 日常开发（推荐） | `on-failure` | `workspace-write` |
| 一次性实验 / 沙箱环境 | `never` | `danger-full-access` |

核心原则：从严开始，逐步放宽。`on-failure` + `workspace-write` 是大多数场景的最佳平衡点。

### 1.2 AGENTS.md

AGENTS.md 是 Codex 的项目级系统提示，相当于 Claude Code 的 CLAUDE.md。每次会话启动时自动加载。

放置位置：
- 仓库根目录 → 全局项目规则
- 子目录 → 模块级规则（覆盖上级）
- `~/.codex/AGENTS.md` → 个人偏好（跨项目生效）

写作原则：

```markdown
# 好的 AGENTS.md — 命令式、具体、可执行

## 构建与测试
- 运行测试：`cargo test --workspace`
- 运行 lint：`cargo clippy -- -D warnings`
- 单个测试：`cargo test -p <crate> -- <test_name>`

## 代码规范
- 错误处理使用 `anyhow::Result`，不要用 `unwrap()`
- 公共 API 必须有文档注释
- 提交前必须通过 `cargo fmt --check`

## 架构约束
- `core/` 不得依赖 `cli/` 或 `web/`
- 新增工具实现 `Tool` trait 并在 `registry.rs` 注册

## 完成标准
- 所有测试通过
- 无 clippy 警告
- 已更新相关文档
```

```markdown
# 差的 AGENTS.md — 模糊、描述性、不可执行

请写出高质量的代码。
遵循最佳实践。
确保代码可维护。
```

关键要点：
- 写给 agent 看，不是写给人看——命令式、具体、可执行
- 提供精确的命令，不要模糊描述
- 定义明确的"完成"标准
- 按任务类型组织（编码、测试、发布）

### 1.3 审批与沙箱模型

三种审批模式对应不同的自主程度：

```
suggest     →  每个动作都问你（最安全）
on-failure  →  自动执行，失败时才问（推荐）
full-auto   →  完全自主（仅限沙箱环境）
```

CLI flag 覆盖：
```bash
codex --suggest          # 最保守
codex --auto-edit        # 自动编辑文件，shell 命令需确认
codex --full-auto        # 完全自主
```

### 1.4 MCP（Model Context Protocol）

MCP 让 Codex 连接外部工具和服务。在 `config.toml` 中配置：

```toml
[mcp_servers.github]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-github"]

[mcp_servers.postgres]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-postgres"]
env = { DATABASE_URL = "postgresql://..." }
```

三层组件的职责划分：
- Skills → 定义行为逻辑（agent 该怎么做）
- Apps → 管理服务连接和认证
- MCP Servers → 暴露真实工具和数据给 agent

常见错误：把工作流逻辑写进 MCP 配置（应该用 Skills），或者该用 MCP Server 的地方用了 App。

### 1.5 Skills

Skills 是可复用的工作流定义，让 Codex 执行特定模式的任务。可以从社区市场安装，也可以自定义。

---

## 2. Prompt 技巧

### 2.1 像和高级工程师结对编程一样沟通

```bash
# 好的 prompt — 明确意图、范围、约束
codex "在 src/api/handler.rs 中给 /users 端点添加分页支持。
使用 cursor-based 分页，默认 page_size=20，最大 100。
参考 /posts 端点的现有分页实现。"

# 差的 prompt — 模糊、开放
codex "改进 API"
```

### 2.2 分解大任务

不要一次性给一个巨大的需求。拆分为：
1. 先让 Codex 理解现有代码结构
2. 讨论方案
3. 分步实现

```bash
# 第一步：理解
codex "阅读 src/auth/ 目录，总结当前的认证流程"

# 第二步：方案
codex "基于现有认证流程，设计添加 OAuth2 支持的方案"

# 第三步：实现
codex "按照我们讨论的方案，实现 OAuth2 provider"
```

### 2.3 利用 /compact 管理 context

长会话中 context window 会逐渐填满。使用 `/compact` 压缩历史，释放空间。

适合 compact 的时机：
- 完成一个子任务后，准备开始下一个
- 调试了很久，中间产生了大量无用的尝试记录
- context 使用率超过 70%

---

## 3. 工作流模式

### 3.1 Git Worktree 并行执行

用 git worktree 让多个 Codex 实例并行工作在不同分支：

```bash
# 创建 worktree
git worktree add ../feature-auth feature/auth
git worktree add ../feature-api feature/api

# 在不同终端分别启动 Codex
cd ../feature-auth && codex "实现 OAuth2 登录"
cd ../feature-api && codex "添加 REST API 分页"
```

### 3.2 Ralph Loop（长时间自主任务）

用 bash 循环反复调用 Codex，适合大型重构或迁移任务：

```bash
# 基础版
while true; do
  codex --full-auto "$(cat PLAN.md)"
  git add -A && git commit -m "auto: progress checkpoint"
  sleep 2
done
```

关键要素：
- `PLAN.md` 必须包含清晰的任务列表和验收条件
- 每次迭代是全新 session，不受 context window 限制
- 进度持久化在文件和 git 历史中，不在 agent 记忆里
- agent 每次读计划 → 找最高优先级未完成任务 → 干活 → 更新计划 → 退出

### 3.3 Plan Mode（架构对齐）

对于复杂任务，先用 plan mode 对齐方案再动手：

```bash
codex "我想重构数据库层，从 raw SQL 迁移到 sqlx。
先给我一个计划，不要直接改代码。"
```

确认方案后再让 Codex 执行。避免 agent 在错误方向上走太远。

### 3.4 验证门控

在 AGENTS.md 中定义验证步骤，防止 agent 提交不完整的工作：

```markdown
## 提交前检查清单
1. `cargo test --workspace` 全部通过
2. `cargo clippy -- -D warnings` 无警告
3. `cargo fmt --check` 格式正确
4. 如果修改了 API，更新 OpenAPI spec
```

---

## 4. 常用 Slash 命令

| 命令 | 用途 |
|------|------|
| `/compact` | 压缩会话历史，释放 context |
| `/clear` | 清空当前会话 |
| `/model` | 切换模型 |
| `/help` | 查看帮助 |
| `/diff` | 查看当前会话的文件变更 |
| `/undo` | 撤销上一次文件修改 |

---

## 5. 安全与风险控制

### 5.1 沙箱策略

- 生产仓库永远用 `workspace-write`，不要用 `danger-full-access`
- 在 CI/CD 中使用 Codex 时，用 `read-only` + `suggest` 模式
- 自定义 CA 证书支持（v0.116.0+）适用于企业代理环境

### 5.2 敏感信息

- 不要在 AGENTS.md 中写入 API key 或密码
- 使用环境变量或 `.env` 文件（已在 `.gitignore` 中）
- MCP server 的凭证通过 `env` 字段传入，不要硬编码

### 5.3 代码审查

即使在 `full-auto` 模式下，也要在合并前审查 Codex 的变更：

```bash
# 查看 Codex 做了什么
git diff
# 或在会话中
/diff
```

---

## 6. 性能优化

### 6.1 模型选择

| 模型 | 适用场景 |
|------|---------|
| `o4-mini` | 日常编码、快速迭代 |
| `o3` | 复杂推理、架构设计 |
| `gpt-5-codex` | 大型代码生成 |

可以在 `config.toml` 中设置默认模型，也可以用 `/model` 临时切换。

### 6.2 reasoning_effort

```toml
model_reasoning_effort = "high"    # 复杂任务
model_reasoning_effort = "medium"  # 日常任务
model_reasoning_effort = "low"     # 简单修改
```

高 reasoning effort 消耗更多 token 但结果更好，简单任务用 low 可以节省配额。

---

## 7. 与 Claude Code 的对比

| 特性 | Codex CLI | Claude Code |
|------|-----------|-------------|
| 项目指令文件 | `AGENTS.md` | `CLAUDE.md` |
| 配置文件 | `config.toml` | `settings.json` |
| 生命周期 Hooks | 有限（user prompt hook） | 完整（PreToolUse, PostToolUse, Stop 等） |
| 审批模式 | suggest / on-failure / never | default / bypass |
| 沙箱 | 内置 OS 级沙箱 | 依赖权限模式 |
| MCP 支持 | 支持 | 支持 |
| 多账号 | 不支持（社区方案） | 不原生支持 |
| Context 管理 | `/compact` | 自动压缩 |
| 并行执行 | git worktree | git worktree |

---

## 参考资源

- [Codex CLI 官方仓库](https://github.com/openai/codex)
- [Codex CLI Cheatsheet (Shipyard)](https://shipyard.build/blog/codex-cli-cheat-sheet/)
- [Codex 权威技术参考 (Blake Crosley)](https://blakecrosley.com/guides/codex)
- [AGENTS.md 行为模式分析](https://blakecrosley.com/blog/agents-md-patterns)
- [AGENTS.md 完整指南](https://vibecoding.app/blog/agents-md-guide)
- [Codex config.toml 优化指南](https://www.ipfly.net/blog/codex-config-toml-optimize-openai-codex/)
- [Codex 企业实践指南](https://hyperion-consulting.io/en/insights/openai-codex-cli-a-practical-guide-for-enterprise-developers)
- [Codex 可靠工作流构建](https://www.implicator.ai/intermediate-tutorial-how-to-build-reliable-workflows-with-openai-codex/)
- [Codex Context 管理策略](https://blog.datalakehouse.help/posts/2026-03-context-openai-codex/)
- [MCP Server 配置指南](https://inventivehq.com/knowledge-base/openai/how-to-set-up-mcp-servers)
- [Ralph Loop 技术深度解析](https://zerosync.co/blog/ralph-loop-technical-deep-dive)
- [Ralph Loop 原理 (antran.app)](https://antran.app/blogs/2026/ralph_wiggum/)
