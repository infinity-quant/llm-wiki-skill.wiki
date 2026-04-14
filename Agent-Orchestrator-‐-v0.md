---
title: Agent Orchestrator 设计方案
type: architecture
tags: [agent, orchestrator, cli, scheduling, design]
created: 2026-04-14
updated: 2026-04-14
sources: []
---

# Agent Orchestrator 设计方案

## 1. 背景与动机

在日常开发中，我们会使用多个 AI CLI agent（Claude Code、Codex、Gemini CLI、GitHub Copilot CLI 等）来辅助完成任务。这些 agent 都有各自的额度限制（rate limit），当一个 agent 被限时，需要手动切换到另一个，等额度恢复后再切回来。

目标：构建一个常驻的 orchestrator daemon，自动管理多个 CLI agent 的生命周期和调度，实现：

- 额度耗尽时自动切换到其他可用 agent
- 额度恢复后自动恢复执行
- 支持运行时动态添加任务
- 支持多种任务来源（本地文件、Teambition、Linear、GitHub Issues 等）
- 提供 Web UI / TUI 查看状态

## 2. 核心架构

本质上是一个 **agent team orchestrator**，通信层基于文件系统作为共享状态，而非 API 级别的 prompt 传递。

```
┌─────────────────────────────────────────┐
│           Web UI (Vite + React)         │
├─────────────────────────────────────────┤
│     REST API + WebSocket (Go backend)   │
├─────────────────────────────────────────┤
│            Orchestrator Core            │
│  ┌───────────┐  ┌──────────┐           │
│  │ Scheduler  │  │  Health   │           │
│  │            │  │  Prober   │           │
│  └─────┬─────┘  └────┬─────┘           │
├────────┼──────────────┼─────────────────┤
│   Agent Interface     │  Task Interface │
│   ┌────────┐          │  ┌───────────┐  │
│   │Execute │          │  │ Fetch     │  │
│   │Probe   │          │  │ Update    │  │
│   │Parse   │          │  │ Create    │  │
│   └────────┘          │  │ Complete  │  │
│        │              │  │ Watch     │  │
│        │              │  └─────┬─────┘  │
├────────┼──────────────┼────────┼────────┤
│  Agent Adapters       │  Task Adapters  │
│  ├─ claude-code       │  ├─ local/file  │
│  ├─ codex             │  ├─ teambition  │
│  ├─ gemini-cli        │  ├─ linear      │
│  ├─ copilot-cli       │  ├─ github      │
│  └─ ...               │  └─ ...         │
└───────────────────────┴─────────────────┘
```

### 与传统 Agent Team 的区别

| 维度 | 传统 agent team（AutoGen/CrewAI） | 本方案 |
|------|----------------------------------|--------|
| 通信 | prompt / message passing | 文件系统 |
| agent 运行时 | 同一进程内 | 独立 CLI 进程 |
| 上下文 | 共享对话历史 | 每次从文件重建 |
| 调度动机 | 角色分工 | **额度轮转 + 容错** |

文件系统作为通信层的好处：

- **解耦彻底**：orchestrator 不需要理解任何 agent 的 API 协议，只管起进程、传文件、收结果
- **可观测性好**：所有中间状态都是文件，随时可以人工介入查看、修改、重跑
- **agent 可替换**：新增一个 agent 就是实现一个"怎么调 CLI + 怎么判断 rate limit"的适配器

## 3. 两层抽象设计

### 3.1 Agent Interface — 统一不同 CLI agent

```go
type Agent interface {
    // agent 名称标识
    Name() string
    // 执行任务，传入任务描述和上下文文件路径
    Execute(ctx context.Context, task Task) (Result, error)
    // 轻量探针，检测 agent 是否可用（额度是否恢复）
    Probe(ctx context.Context) error
    // 解析错误，判断是否为 rate limit
    IsRateLimited(err error, stderr string) bool
}
```

每个 agent adapter 负责：
- 构造 CLI 调用命令
- 解析 stdout/stderr
- 识别 rate limit 错误（不同 CLI 的错误格式不同）

进程模型：**每次任务起一个新进程**。原因：
- CLI agent 本身是无状态的（靠 prompt 传上下文）
- 进程崩溃不影响 orchestrator
- 实现简单，隔离性好

### 3.2 Task Interface — 统一不同任务来源

```go
type TaskProvider interface {
    // 拉取待执行任务
    FetchPending(ctx context.Context, filters TaskFilters) ([]Task, error)
    // 更新任务状态
    UpdateStatus(ctx context.Context, taskID string, status Status, result *Result) error
    // 运行时动态添加任务
    Create(ctx context.Context, spec TaskSpec) (Task, error)
    // 监听新任务事件（支持 webhook / polling / fsnotify）
    Watch(ctx context.Context) (<-chan TaskEvent, error)
}
```

本地文件后端就是读写 SQLite/JSONL，Teambition 后端就是调它的 API。orchestrator 不关心任务从哪来，只管拿到 Task 结构体然后分发。

### 3.3 上下文传递 — 跨后端统一

orchestrator 内部始终用本地文件做 context 中转。不管任务从哪来，执行前都把上下文 materialize 成本地文件，执行后把结果 sync 回任务后端。

```
Teambition task → fetch → materialize context.md → agent 执行 → 结果写回 Teambition 评论
```

agent 层完全不需要知道任务来源，它只看到本地文件。

## 4. 任务模型

```go
type Task struct {
    ID             string
    Title          string
    Prompt         string     // 任务描述
    ContextFile    string     // 上下文文件路径（前序任务的输出摘要）
    WorkingDir     string     // 工作目录
    Status         Status     // pending / running / blocked / done / failed / needs_rebase
    AssignedAgent  string     // 当前分配给哪个 agent
    Priority       int        // 任务优先级
    PreferredAgent string     // 偏好 agent（可选，利用不同 agent 能力差异）
    Retries        int
    MaxRetries     int
    Output         string     // 执行结果
    Branch         string     // Git 分支名
    Source         string     // 任务来源标识（local / teambition / github）
    CreatedAt      time.Time
    UpdatedAt      time.Time
}

type Status string

const (
    StatusPending    Status = "pending"
    StatusRunning    Status = "running"
    StatusBlocked    Status = "blocked"
    StatusDone       Status = "done"
    StatusFailed     Status = "failed"
    StatusNeedsRebase Status = "needs_rebase"
)
```

### 任务幂等性

大任务被限后的策略：**重跑整个任务（幂等设计）**。

不做 checkpoint 续跑，原因：
- checkpoint 机制复杂度高，需要 agent 配合
- 让任务本身是幂等的（比如"处理这个文件并更新 wiki"，重跑不会出错）
- 被限了就换 agent 重跑整个任务，简单可靠

## 5. 调度策略

### 5.1 调度模型 — 推模型（Orchestrator 主动分发）

orchestrator 掌握全局视图，知道哪个 agent 空闲、哪个被限，主动把任务推给 agent。

选择推模型而非拉模型的原因：
- 核心需求是额度轮转，需要 orchestrator 知道每个 agent 的健康状态
- agent 是 CLI 进程，不是长驻服务，没法自己轮询
- agent 有优先级差异、能力差异，需要中心调度

### 5.2 调度流程

```
1. 从任务队列取最高优先级的 pending 任务
2. 从可用 agent 池中选优先级最高的 agent
   - 如果任务有 preferred_agent 且该 agent 可用，优先选它
3. 分发任务给选中的 agent
4. 等待执行结果
   ├─ 成功 → 标记任务 done，处理产出（创建 PR 等）
   ├─ rate limited → agent 移入 cooldown 池，任务回队列，切换到下一个可用 agent
   └─ 其他错误 → 记录错误，retries++，超过 max_retries 标记 failed
5. 如果所有 agent 都被限 → 进入等待模式，由 health prober 监控恢复
6. 循环
```

### 5.3 额度检测

**被动检测**：不预先查额度，直接跑任务。捕获 rate limit / 429 错误，触发切换。

原因：Claude Code 和 Codex 等都没有公开的"查余额" API，唯一可靠的方式是被动检测。

### 5.4 额度恢复检测 — Health Prober

被限的 agent 进入 cooldown 池，prober 定时探测：

- 初始间隔 2 分钟，指数退避到最大 10 分钟
- 探针：发一个最小请求（如 `echo test | claude --print`）
- 恢复后移回可用池，scheduler 下次调度时即可选到

### 5.5 Watch + Poll 混合机制

任务来源的监听策略：

- 本地文件后端：fsnotify 做 watch，几乎零延迟
- 远程后端（Teambition 等）：有 webhook 就用 webhook，没有就 poll（间隔 30s-60s）
- 统一抽象成 `Watch() <-chan TaskEvent`，底层实现各自选择

## 6. Git 工作流

多个 agent 可能同时产出代码变更，直接推同一个分支必然冲突。

### 6.1 每个任务一个独立分支

```
main
├── agent/task-001-update-wiki    (claude 产出)
├── agent/task-002-refactor-auth  (codex 产出)
└── agent/task-003-fix-bug        (gemini 产出)
```

### 6.2 流程

1. orchestrator 为每个任务创建分支（从 main checkout）
2. agent 在自己的分支上工作
3. 完成后自动创建 PR
4. 合并策略：
   - 自动合并：CI 通过且无冲突时自动 merge
   - 人工审核：创建 PR 后等人 review（可配置）

### 6.3 并行工作 — Git Worktree

使用 git worktree 实现多 agent 并行工作，不需要来回切换分支：

```bash
git worktree add ../task-001 -b agent/task-001
# agent 在 ../task-001 目录里工作
# 完成后 push + 创建 PR
git worktree remove ../task-001
```

### 6.4 冲突处理

如果 PR 有冲突，标记任务为 `needs_rebase`，orchestrator 可以：
- 自动 rebase（简单冲突）
- 通知人工处理（复杂冲突）

## 7. 状态持久化

```
state/
  orchestrator.db      # SQLite — 任务队列、agent 状态、调度历史
  contexts/
    task-{id}.md       # 每个任务的上下文（前序输出摘要）
  outputs/
    task-{id}.md       # 每个任务的执行结果
  logs/
    task-{id}.log      # 每个任务的执行日志（agent stdout/stderr）
```

## 8. 技术选型

### 8.1 后端 — Go

选择 Go 的原因：

| 考量 | Go | Rust |
|------|-----|------|
| 子进程管理 | `os/exec` 成熟，goroutine 管理简单 | `tokio::process` 可行，但 async 生命周期复杂 |
| 并发模型 | goroutine + channel，天然适合调度场景 | tokio 也能做，但心智负担更大 |
| HTTP server | `net/http` / chi / echo，几行搞定 | axum / actix，模板代码多一些 |
| 编译速度 | 快，迭代舒服 | 慢，前期频繁改设计时拖节奏 |
| 二进制分发 | 单二进制，交叉编译简单 | 同样单二进制 |

项目瓶颈在 IO（等 CLI agent 响应），不在 CPU。Go 的 goroutine 模型写调度器、进程管理、定时器非常自然，代码量少，迭代快。

### 8.2 前端 — Vite + React

前端需求：
- 任务列表 + 状态展示
- Agent 健康状态面板
- 运行时添加任务的表单
- 任务日志 / 输出查看
- 实时状态更新（WebSocket）

技术栈：Vite + React + shadcn/ui（或 Ant Design）

### 8.3 通信

- 后端提供 REST API（任务 CRUD、agent 管理）
- WebSocket 推送状态变更（任务状态、agent 健康状态）

## 9. Agent 优先级与能力差异

agent 优先级可配置，支持两种调度模式：

- **同质 worker pool**：所有 agent 视为等价，谁有额度谁上
- **能力感知调度**：任务可指定 `preferred_agent` 或 `agent_capability_requirement`，利用不同 agent 的能力差异做分工（如 Claude 推理强、Codex 代码生成快）

配置示例：

```yaml
agents:
  - name: claude-code
    priority: 1          # 最高优先级
    command: claude
    probe_command: "echo test | claude --print"
    rate_limit_patterns:
      - "rate.limit"
      - "429"
      - "quota.*exceeded"

  - name: codex
    priority: 2
    command: codex
    probe_command: "codex --quiet 'echo test'"
    rate_limit_patterns:
      - "rate_limit"
      - "429"

  - name: gemini-cli
    priority: 3
    command: gemini
    probe_command: "gemini 'test'"
    rate_limit_patterns:
      - "RESOURCE_EXHAUSTED"
      - "429"

  - name: copilot-cli
    priority: 4
    command: gh copilot
    probe_command: "gh copilot suggest -t shell 'echo test'"
    rate_limit_patterns:
      - "rate limit"
```

## 10. 待定事项

- [ ] 项目命名
- [ ] 项目目录结构设计
- [ ] 详细 API 设计（REST + WebSocket）
- [ ] Agent adapter 具体实现（各 CLI 的调用方式和错误解析）
- [ ] Task adapter 具体实现（Teambition API 对接等）
- [ ] 前端 UI 详细设计
- [ ] CI/CD 与发布流程
- [ ] 配置文件格式最终确定
- [ ] 日志与监控方案
