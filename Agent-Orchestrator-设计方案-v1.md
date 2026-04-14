---
title: Agent Orchestrator 设计方案 v1
type: architecture
tags: [agent, orchestrator, cli, scheduling, design, goal-driven]
created: 2026-04-14
updated: 2026-04-14
sources:
  - "[[agent-orchestrator-design]]"
---

# Agent Orchestrator 设计方案 v1

## 1. 背景与动机

在日常开发中，我们使用多个 AI CLI agent（Claude Code、Codex、Gemini CLI、GitHub Copilot CLI 等）辅助完成任务。这些 agent 都有各自的额度限制（rate limit），当一个 agent 被限时，需要手动切换到另一个，等额度恢复后再切回来。

目标：构建一个常驻的 orchestrator daemon，实现：

- 目标驱动：用户提交目标，orchestrator 自动拆解为任务 DAG 并调度执行
- 额度轮转：agent 被限时自动切换到其他可用 worker（agent × credential 组合）
- 账号切换：同一 agent 支持多账号，额度耗尽时切换账号恢复可用性
- 失败升级：worker 反复失败时，自动升级到更强模型并传递 debug 上下文
- 多项目支持：全局 orchestrator 管理多个项目的任务调度
- 质量验证：自动验证 + LLM review + 人工 PR review 分层质量保障
- 运行时动态添加任务
- 支持多种任务来源（本地文件、Teambition、Linear、GitHub Issues 等）
- Web UI 查看状态

## 2. 核心架构

本质上是一个目标驱动的 agent team orchestrator，通信层基于文件系统作为共享状态。

```
┌──────────────────────────────────────────────────────┐
│                Web UI (Vite + React)                  │
├──────────────────────────────────────────────────────┤
│          REST API + WebSocket (Go backend)            │
├──────────────────────────────────────────────────────┤
│                 Orchestrator Core                     │
│  ┌──────────┐ ┌───────────┐ ┌────────┐ ┌─────────┐  │
│  │ Planner  │ │ Scheduler │ │ Health │ │Reviewer │  │
│  │(目标拆分) │ │ (DAG调度)  │ │ Prober │ │(质量验证)│  │
│  └────┬─────┘ └─────┬─────┘ └───┬────┘ └────┬────┘  │
├───────┼─────────────┼───────────┼────────────┼───────┤
│  Worker Interface   │     Task Interface     │       │
│  ┌────────┐         │     ┌───────────┐      │       │
│  │Execute │         │     │ Fetch     │      │       │
│  │Probe   │         │     │ Update    │      │       │
│  │Parse   │         │     │ Create    │      │       │
│  └────────┘         │     │ Watch     │      │       │
│       │             │     └─────┬─────┘      │       │
├───────┼─────────────┼───────────┼────────────┼───────┤
│  Worker Adapters    │     Task Adapters       │       │
│  ├─ claude-acct-a   │     ├─ local/file       │       │
│  ├─ claude-acct-b   │     ├─ teambition       │       │
│  ├─ codex-main      │     ├─ linear           │       │
│  ├─ gemini-main     │     ├─ github-issues    │       │
│  ├─ copilot-main    │     └─ ...              │       │
│  └─ ...             │                         │       │
├─────────────────────┼─────────────────────────┼───────┤
│                  Project Manager                      │
│  ├─ project-a (git repo + worktree pool)              │
│  ├─ project-b                                         │
│  └─ project-c                                         │
└──────────────────────────────────────────────────────┘
```

### 与传统 Agent Team 的区别

| 维度 | 传统 agent team（AutoGen/CrewAI） | 本方案 |
|------|----------------------------------|--------|
| 通信 | prompt / message passing | 文件系统 |
| agent 运行时 | 同一进程内 | 独立 CLI 进程 |
| 上下文 | 共享对话历史 | 每次从文件重建 |
| 调度动机 | 角色分工 | 额度轮转 + 容错 + 目标驱动 |
| 任务模型 | 扁平任务列表 | DAG 依赖图 |
| 失败处理 | 重试或放弃 | 升级模型 + debug context 传递 |

文件系统作为通信层的好处：

- 解耦彻底：orchestrator 不需要理解任何 agent 的 API 协议，只管起进程、传文件、收结果
- 可观测性好：所有中间状态都是文件，随时可以人工介入查看、修改、重跑
- agent 可替换：新增一个 agent 就是实现一个适配器
- 可审计：所有执行历史、debug 记录持久化在磁盘上

## 3. 核心概念

### 3.1 Worker = Agent × Credential

调度的最小单位不是 agent，而是 worker。一个 worker 是 agent 类型和 credential 的组合。同一个 agent 类型配不同账号就是不同的 worker。

```
Worker = Agent类型 × Credential

例：
  claude-account-a  = claude-code × account-a
  claude-account-b  = claude-code × account-b
  codex-main        = codex × default
  gemini-main       = gemini-cli × default
```

被限的是 worker 而不是整个 agent 类型。claude 账号 A 被限了，切到 claude 账号 B 继续，而不是切到 codex。

### 3.2 Goal → Plan → Task DAG

系统采用目标驱动模型，分三层：

```
Goal（用户提交的目标）
  └─ Plan（Planner 拆解出的执行计划，人工确认后生效）
       └─ Task DAG（具体任务的有向无环图，有依赖关系）
            ├─ Task A (无依赖，可立即执行)
            ├─ Task B (无依赖，可立即执行)
            ├─ Task C (依赖 A)
            └─ Task D (依赖 B, C)
```

- Goal：用户用自然语言描述的目标，如"重构认证模块，支持 OAuth2"
- Plan：Planner 用一个 worker 做 planning，生成任务拆分方案，人 review 确认后进入执行
- Task DAG：任务之间有依赖关系，无依赖的任务可以并行执行

### 3.3 失败升级（Escalation）

当一个 worker 反复失败时，不是简单重试，而是升级：

```
尝试 1: claude-sonnet (账号A) → 失败
尝试 2: claude-sonnet (账号B) → 失败
尝试 3: codex → 失败（不同 agent 视角）
尝试 4: claude-opus (更强模型) → 携带前 3 次的 debug context
```

每次失败的诊断信息结构化记录：

```yaml
task_id: task-001
attempts:
  - worker: claude-account-a
    status: failed
    error_summary: "类型推断错误，没有处理 nullable 字段"
    output_ref: outputs/task-001-attempt-1.md
    duration: 180s
  - worker: codex-main
    status: failed
    error_summary: "修复了类型问题但引入了循环依赖"
    output_ref: outputs/task-001-attempt-2.md
    duration: 240s
```

下一次尝试时，orchestrator 把这些摘要拼进 prompt，让新 worker 知道前人踩过的坑。

### 3.4 质量验证（Review Pipeline）

任务完成后进入分层验证：

```
Layer 1: 自动验证（必须通过）
  ├─ 编译 / 类型检查
  ├─ lint
  ├─ 单元测试
  └─ 集成测试

Layer 2: LLM Review（可选，消耗额度）
  └─ 用另一个 worker 做 code review，输出评审意见

Layer 3: 人工 Review（通过 PR 流程）
  └─ 创建 PR，等待人工审核
```

Layer 1 不通过则任务标记失败，进入重试/升级流程。Layer 2 发现问题可以自动创建修复任务。

## 4. 接口设计

### 4.1 Worker Interface

```go
type WorkerAdapter interface {
    // worker 标识
    Name() string
    // agent 类型（claude-code / codex / gemini / copilot）
    AgentType() string
    // 执行任务
    Execute(ctx context.Context, req ExecuteRequest) (ExecuteResult, error)
    // 轻量探针，检测是否可用
    Probe(ctx context.Context) error
    // 判断错误是否为 rate limit
    IsRateLimited(err error, stderr string) bool
}

type ExecuteRequest struct {
    Task        Task
    ContextFile string   // 上下文文件路径
    DebugFile   string   // 前序失败的 debug 记录（升级时使用）
    WorkingDir  string   // 工作目录（git worktree 路径）
    EnvVars     map[string]string // credential 相关环境变量
}

type ExecuteResult struct {
    ExitCode int
    Stdout   string
    Stderr   string
    Duration time.Duration
}
```

进程模型：每次任务起一个新进程。CLI agent 无状态，靠 prompt 传上下文，进程崩溃不影响 orchestrator。

### 4.2 Task Provider Interface

```go
type TaskProvider interface {
    // 拉取待执行任务
    FetchPending(ctx context.Context, filters TaskFilters) ([]Task, error)
    // 更新任务状态
    UpdateStatus(ctx context.Context, taskID string, status Status, result *Result) error
    // 运行时动态添加任务
    Create(ctx context.Context, spec TaskSpec) (Task, error)
    // 监听新任务事件
    Watch(ctx context.Context) (<-chan TaskEvent, error)
    // 同步结果回任务后端
    SyncResult(ctx context.Context, taskID string, result *Result) error
}
```

Watch 机制：
- 本地文件后端：fsnotify 做 watch，几乎零延迟
- 远程后端（Teambition 等）：有 webhook 用 webhook，没有就 poll（间隔 30s-60s）
- 统一抽象成 `Watch() <-chan TaskEvent`

上下文传递：orchestrator 内部始终用本地文件做 context 中转。不管任务从哪来，执行前 materialize 成本地文件，执行后 sync 回任务后端。

```
Teambition task → fetch → materialize context.md → worker 执行 → 结果写回 Teambition
```

## 5. 数据模型

### 5.1 Project

```go
type Project struct {
    ID         string
    Name       string
    RepoPath   string   // git 仓库路径
    RepoURL    string   // 远程仓库地址
    Config     ProjectConfig
    CreatedAt  time.Time
}

type ProjectConfig struct {
    DefaultBranch    string   // 默认分支（main/master）
    AutoMerge        bool     // 是否自动合并无冲突 PR
    ReviewRequired   bool     // 是否需要 LLM review
    MaxConcurrency   int      // 该项目最大并发任务数
}
```

### 5.2 Goal

```go
type Goal struct {
    ID          string
    ProjectID   string
    Title       string
    Description string     // 用户的自然语言描述
    Status      GoalStatus // planning / approved / executing / done / failed
    PlanRef     string     // 关联的 plan 文件路径
    CreatedAt   time.Time
    UpdatedAt   time.Time
}
```

### 5.3 Task

```go
type Task struct {
    ID              string
    GoalID          string     // 所属目标
    ProjectID       string     // 所属项目
    Title           string
    Prompt          string     // 任务描述
    Dependencies    []string   // 依赖的 task ID 列表
    Status          TaskStatus
    AssignedWorker  string     // 当前分配给哪个 worker
    Priority        int
    PreferredAgent  string     // 偏好 agent 类型（可选）
    ContextFile     string     // 上下文文件路径
    DebugFile       string     // debug 记录文件路径
    Branch          string     // Git 分支名
    PRUrl           string     // PR 地址
    Attempts        []Attempt  // 执行尝试记录
    MaxRetries      int
    Source          string     // 任务来源（local / teambition / github）
    CreatedAt       time.Time
    UpdatedAt       time.Time
}

type TaskStatus string

const (
    TaskPending     TaskStatus = "pending"
    TaskReady       TaskStatus = "ready"       // 依赖已满足，可调度
    TaskRunning     TaskStatus = "running"
    TaskReview      TaskStatus = "review"      // 等待质量验证
    TaskDone        TaskStatus = "done"
    TaskFailed      TaskStatus = "failed"
    TaskNeedsRebase TaskStatus = "needs_rebase"
)

type Attempt struct {
    Worker       string
    Status       string
    ErrorSummary string
    OutputRef    string        // 输出文件路径
    Duration     time.Duration
    Timestamp    time.Time
}
```

### 5.4 Worker State

```go
type WorkerState struct {
    Name        string
    AgentType   string
    Status      WorkerStatus // available / busy / cooldown
    Priority    int
    CurrentTask string       // 当前执行的 task ID
    CooldownUntil time.Time  // cooldown 结束时间（预估）
    ProbeCount  int          // 连续探测次数
}

type WorkerStatus string

const (
    WorkerAvailable WorkerStatus = "available"
    WorkerBusy      WorkerStatus = "busy"
    WorkerCooldown  WorkerStatus = "cooldown"
)
```

## 6. 调度策略

### 6.1 推模型（Orchestrator 主动分发）

orchestrator 掌握全局视图，主动把任务推给 worker。

选择推模型的原因：
- 额度轮转需要 orchestrator 知道每个 worker 的健康状态
- worker 是 CLI 进程，不是长驻服务，没法自己轮询
- worker 有优先级差异、能力差异，需要中心调度

### 6.2 DAG 调度流程

```
1. 扫描所有 ready 状态的任务（依赖已满足）
2. 按优先级排序
3. 对每个 ready 任务：
   a. 选择可用 worker（优先级：preferred_agent > 全局优先级排序）
   b. 为任务创建 git worktree
   c. materialize context 文件
   d. 分发给 worker 执行
4. 等待执行结果：
   ├─ 成功 → 进入 review pipeline
   │         ├─ review 通过 → 创建 PR → 标记 done → 解锁下游任务
   │         └─ review 不通过 → 创建修复子任务
   ├─ rate limited → worker 移入 cooldown → 任务回 ready → 重新调度
   └─ 其他错误 → 记录 attempt → 判断是否升级
5. 当一个任务 done 后，检查其下游任务的依赖是否全部满足
   → 满足则标记为 ready，进入下一轮调度
6. 所有 worker 都 cooldown → 等待 health prober 恢复
7. 循环
```

### 6.3 额度检测与恢复

被动检测：直接跑任务，捕获 rate limit 错误触发切换。

Health Prober：
- 被限 worker 进入 cooldown 池
- 初始探测间隔 2 分钟，指数退避到最大 10 分钟
- 探针：发最小请求（如 `echo test | claude --print`）
- 恢复后移回可用池

### 6.4 失败升级策略

```
attempt 1-2: 同 agent 类型，切换 credential（账号轮转）
attempt 3:   切换到不同 agent 类型（不同视角）
attempt 4:   升级到更强模型 + 携带所有 debug context
attempt 5+:  标记 failed，通知人工介入
```

每次升级时，orchestrator 将前序 attempt 的 error_summary 汇总写入 debug 文件，拼进下一次执行的 prompt。

## 7. Git 工作流

### 7.1 分支策略

每个任务一个独立分支：

```
main
├── agent/goal-001/task-001-update-wiki
├── agent/goal-001/task-002-refactor-auth
└── agent/goal-002/task-003-fix-bug
```

### 7.2 Git Worktree 并行

使用 git worktree 实现多 worker 并行工作：

```bash
git worktree add ../worktrees/task-001 -b agent/goal-001/task-001
# worker 在 ../worktrees/task-001 目录里工作
# 完成后 push + 创建 PR
git worktree remove ../worktrees/task-001
```

orchestrator 维护一个 worktree pool，为每个并发任务分配独立的 worktree。

### 7.3 合并策略

- 自动合并：CI 通过且无冲突时自动 merge（可配置）
- 人工审核：创建 PR 后等人 review
- 顺序合并：同一 goal 下的任务按 DAG 顺序合并，减少冲突

### 7.4 冲突处理

PR 有冲突时：
1. 标记任务为 `needs_rebase`
2. orchestrator 尝试自动 rebase
3. 自动 rebase 失败 → 通知人工处理

## 8. 状态持久化

```
state/
  orchestrator.db          # SQLite — 全局状态
  projects/
    {project-id}/
      goals/
        {goal-id}/
          plan.md          # Planner 生成的执行计划
          tasks/
            {task-id}/
              context.md   # 任务上下文
              debug.md     # 失败升级的 debug 记录
              output.md    # 执行结果
              attempt-{n}.log  # 每次尝试的完整日志
  worktrees/               # git worktree 工作目录池
```

SQLite 存储：
- 所有结构化数据（goal、task、worker state、调度历史）
- 支持事务，保证状态一致性
- 轻量，无需额外依赖

文件存储：
- 所有非结构化数据（context、debug、output、log）
- 方便人工查看和 agent 读取

## 9. 技术选型

### 9.1 后端 — Go

| 考量 | Go | Rust |
|------|-----|------|
| 子进程管理 | `os/exec` 成熟，goroutine 管理简单 | `tokio::process` 可行，async 生命周期复杂 |
| 并发模型 | goroutine + channel，天然适合调度场景 | tokio 也能做，心智负担更大 |
| HTTP server | `net/http` / chi / echo | axum / actix |
| 编译速度 | 快，迭代舒服 | 慢，前期频繁改设计时拖节奏 |
| DAG 调度 | 实现简单直观 | 同样可行 |

项目瓶颈在 IO（等 CLI agent 响应），不在 CPU。Go 的 goroutine 模型写调度器、进程管理、定时器非常自然。

### 9.2 前端 — Vite + React

技术栈：Vite + React + shadcn/ui（或 Ant Design）

页面：
- Dashboard：全局概览（活跃 goal、worker 状态、任务统计）
- Goals：目标列表，展开查看 plan 和 task DAG 可视化
- Tasks：任务列表 + 状态流转 + 日志查看
- Workers：worker 健康状态面板（available / busy / cooldown）
- Projects：项目管理
- 新建 Goal / Task 表单

### 9.3 通信

- REST API：goal / task / worker / project CRUD
- WebSocket：实时推送状态变更（任务状态、worker 健康状态、日志流）

## 10. 配置

```yaml
# orchestrator.yaml

server:
  port: 8080
  ws_port: 8081

projects:
  - id: my-project
    name: "My Project"
    repo_path: /path/to/repo
    repo_url: git@github.com:user/repo.git
    default_branch: main
    auto_merge: false
    review_required: true
    max_concurrency: 3

workers:
  - name: claude-account-a
    agent_type: claude-code
    priority: 1
    command: claude
    probe_command: "echo test | claude --print"
    rate_limit_patterns:
      - "rate.limit"
      - "429"
      - "quota.*exceeded"
    env:
      CLAUDE_CONFIG: /path/to/account-a/config

  - name: claude-account-b
    agent_type: claude-code
    priority: 2
    command: claude
    probe_command: "echo test | claude --print"
    rate_limit_patterns:
      - "rate.limit"
      - "429"
    env:
      CLAUDE_CONFIG: /path/to/account-b/config

  - name: codex-main
    agent_type: codex
    priority: 3
    command: codex
    probe_command: "codex --quiet 'echo test'"
    rate_limit_patterns:
      - "rate_limit"
      - "429"

  - name: gemini-main
    agent_type: gemini-cli
    priority: 4
    command: gemini
    probe_command: "gemini 'test'"
    rate_limit_patterns:
      - "RESOURCE_EXHAUSTED"
      - "429"

  - name: copilot-main
    agent_type: copilot-cli
    priority: 5
    command: "gh copilot"
    probe_command: "gh copilot suggest -t shell 'echo test'"
    rate_limit_patterns:
      - "rate limit"

task_providers:
  - type: local
    watch_dir: ./tasks
  - type: teambition
    project_id: "xxx"
    poll_interval: 60s

escalation:
  max_attempts: 5
  strategy:
    - same_agent_rotate_credential   # attempt 1-2
    - switch_agent                   # attempt 3
    - upgrade_model_with_debug       # attempt 4
    - fail_and_notify                # attempt 5

health_prober:
  initial_interval: 2m
  max_interval: 10m
  backoff_factor: 2
```

## 11. 执行流程总览

```
用户提交 Goal
    │
    ▼
Planner（用一个 worker 做 planning）
    │
    ▼
生成 Plan（任务拆分方案）
    │
    ▼
人工 Review & 确认 Plan
    │
    ▼
生成 Task DAG
    │
    ▼
Scheduler 调度 ◄──────────────────────────┐
    │                                      │
    ├─ 选择 ready 任务                      │
    ├─ 分配 worker                         │
    ├─ 创建 git worktree                   │
    ├─ 执行任务                             │
    │                                      │
    ▼                                      │
执行结果                                    │
    │                                      │
    ├─ 成功 → Review Pipeline              │
    │         ├─ 自动验证（编译/测试/lint）   │
    │         ├─ LLM Review（可选）          │
    │         ├─ 创建 PR                    │
    │         └─ 通过 → 解锁下游任务 ────────┘
    │
    ├─ Rate Limited → cooldown + 切换 worker ──→ 重新调度
    │
    └─ 失败 → 记录 debug context
              ├─ 未超限 → 升级策略 ──→ 重新调度
              └─ 超限 → 标记 failed，通知人工
```

## 12. 待定事项

- [ ] 项目命名
- [ ] 项目目录结构（Go 项目布局）
- [ ] 详细 REST API 设计
- [ ] WebSocket 消息协议设计
- [ ] 各 CLI agent adapter 的具体实现细节
- [ ] 各 task provider adapter 的具体实现细节
- [ ] 前端 UI 详细设计（线框图）
- [ ] Planner 的 prompt 工程设计
- [ ] LLM Reviewer 的 prompt 工程设计
- [ ] DAG 可视化方案
- [ ] CI/CD 与发布流程
- [ ] 日志与监控方案（Prometheus metrics？）
- [ ] 安全性：credential 存储与隔离
- [ ] 多用户支持（是否需要？）
