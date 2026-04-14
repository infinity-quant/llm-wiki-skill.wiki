---
title: Workit — Agent Orchestrator 设计方案 v2
type: architecture
tags: [workit, agent, orchestrator, cli, scheduling, goal-driven]
created: 2026-04-14
updated: 2026-04-14
sources:
  - "[[agent-orchestrator-design]]"
  - "[[agent-orchestrator-design-v1]]"
---

# Workit — Agent Orchestrator 设计方案 v2

## 1. 概述

Workit 是一个常驻的 agent orchestrator daemon，管理多个 AI CLI agent 的生命周期和调度。核心解决的问题：最大化 AI CLI agent 的可用时间，消除人工等待和手动切换。

### 1.1 核心设计原则

- 自动化 Planning：Goal 提交后自动生成执行计划，无需人工确认，用户可选择性干预
- Worker 自治执行：worker 按 plan 执行，自己处理子任务、解决冲突
- 进展文件驱动：worker 通过 progress.md 汇报过程，实现 worker 间无缝接力
- 额度轮转：worker 被限时自动切换，额度恢复后自动恢复
- 失败升级：根据错误类型动态决定升级策略
- 最少人工干预：用户只需提交 Goal，其余全自动

### 1.2 与 v1 的关键变化

- 恢复 Planner 模块，但设计为全自动（不需要人工确认）
- 进展文件由 agent 自己写入，workit 只读取和监控
- 合并冲突由 worker 自己解决
- TaskProvider 改名 GoalProvider
- 新增 worker 标签系统，通过 Web UI 注册和标注
- 新增优雅退出和状态恢复机制
- 去掉高频 hook（on_progress_update），只保留低频 hook
- 新增 worker 完成后的输出结构定义
- review 不通过时同一 worker 继续修复

## 2. 核心架构

```
┌──────────────────────────────────────────────────────┐
│                Web UI (Vite + React)                  │
│  ├─ Dashboard / Goals / Workers / Projects           │
│  └─ Worker 注册 + 标签管理 + Plan 查看/编辑            │
├──────────────────────────────────────────────────────┤
│          REST API + WebSocket (Go backend)            │
├──────────────────────────────────────────────────────┤
│                 Orchestrator Core                     │
│  ┌────────┐ ┌───────────┐ ┌────────┐ ┌─────────┐    │
│  │Planner │ │ Scheduler │ │ Health │ │Escalator│    │
│  │(自动规划)│ │ (Goal调度) │ │ Prober │ │(失败升级) │    │
│  └───┬────┘ └─────┬─────┘ └───┬────┘ └────┬────┘    │
│      │      ┌─────┴─────┐     │            │         │
│      │      │  Hook     │     │            │         │
│      │      │  Engine   │     │            │         │
│      │      └───────────┘     │            │         │
├──────┼──────────┼─────────────┼────────────┼─────────┤
│  Worker Interface        │    Project Manager        │
│  ┌────────────────┐      │    ┌──────────────────┐   │
│  │ Execute        │      │    │ Worktree Pool    │   │
│  │ Probe          │      │    │ Merge Lock       │   │
│  │ Heartbeat      │      │    │ Branch Manager   │   │
│  └───────┬────────┘      │    └──────────────────┘   │
├──────────┼───────────────┼───────────────────────────┤
│  Worker Adapters         │    Goal Providers         │
│  ├─ claude-acct-a        │    ├─ local/file          │
│  ├─ claude-acct-b        │    ├─ teambition          │
│  ├─ codex-main           │    ├─ linear              │
│  ├─ gemini-main          │    ├─ github-issues       │
│  ├─ copilot-main         │    └─ ...                 │
│  └─ ...                  │                           │
└──────────────────────────┴───────────────────────────┘
```

## 3. 核心模块

### 3.1 Worker — 调度最小单位

Worker = Agent 类型 × Credential。

```
claude-account-a  = claude-code × account-a
claude-account-b  = claude-code × account-b
codex-main        = codex × default
gemini-main       = gemini-cli × default
```

被限的是 worker 而不是整个 agent 类型。

Credential 管理：workit 不直接管理 API key / token。各 agent 的认证由其自身维护，workit 只在启动 worker 进程时注入对应的环境变量引用。

Worker 标签系统：

每个 worker 通过 Web UI 注册并标注标签，用于匹配合适的 Goal。

```yaml
# 标签维度
tags:
  capability:    # 能力等级
    - strong     # 强模型（opus 级别）
    - standard   # 标准模型（sonnet 级别）
    - fast       # 快速模型（haiku 级别）
  language:      # 擅长语言
    - go
    - rust
    - python
    - typescript
  domain:        # 擅长领域
    - backend
    - frontend
    - infra
    - docs
```

Goal 可以指定标签要求：

```yaml
goal:
  title: "重构认证模块"
  require_tags:
    capability: strong      # 需要强模型
    language: go            # 需要擅长 Go
```

Scheduler 匹配逻辑：从满足标签要求的可用 worker 中，按优先级选择。

### 3.2 Planner — 自动规划模块

Goal 提交后，Planner 自动用一个 worker 生成执行计划（plan.md），无需人工确认，直接进入执行阶段。用户可以在 Web UI 查看和修改 plan，想干预时随时改。

流程：

```
Goal 提交
    │
    ▼
Planner 分配一个 worker 生成 plan.md
    │
    ▼
plan.md 自动生效（不等人确认）
    │
    ▼
执行 worker 按 plan.md 执行
```

plan.md 由 agent 写入，约定格式：

```markdown
# Plan: {goal title}

## 分析
- 对目标的理解和现状分析

## 执行步骤
1. 步骤描述（预估影响的文件/模块）
2. 步骤描述
3. 步骤描述
...

## 风险点
- 可能遇到的问题和应对思路

## 验证方式
- 如何验证目标已完成
```

plan.md 的作用：

- 给执行 worker 一个明确的路径，避免不同 worker 对同一 Goal 理解不一致
- 换 worker 时，新 worker 读 plan.md + progress.md，知道该做什么、做到哪了
- 用户可以在 Web UI 查看 plan，想干预时直接编辑 plan.md
- Planner 和执行可以是同一个 worker（如果 planning 完成后该 worker 仍然可用，直接继续执行）

Planning 阶段也走 worker 调度逻辑：如果 planning 时 worker 被 rate limit，自动切换到其他 worker 继续生成 plan。

### 3.3 Goal — 目标驱动模型

用户提交 Goal，Planner 自动生成 plan.md，然后 worker 按 plan 执行。

Worker 自治意味着：
- 按 plan.md 的步骤执行
- 自己处理子任务细节
- 自己解决合并冲突
- 通过 progress.md 汇报过程

每个 Goal 占用一个 worker 和一个 worktree。多个 Goal 可以并发执行。

Goal 状态流转：

```
pending → planning → executing → review → done
                               ↘ failed → escalated → executing（换 worker）
                   executing → paused（用户暂停）
                   executing → cancelled（用户取消）
                   review    → executing（review 不通过，同一 worker 继续修）
```

### 3.4 进展文件（Progress File）

由 agent 自己写入，workit 只读取和监控。这是 worker 间接力的核心机制。

agent 写入 `progress.md` 的约定：

```markdown
# Goal: {goal title}

## 已完成
- [x] 步骤描述
- [x] 步骤描述

## 当前进行
- [ ] 步骤描述（进行中）

## 遇到的问题
- 问题描述和决策记录

## 下一步
- 待完成的步骤
```

workit 对 progress.md 的使用：
- 监控文件修改时间，作为心跳检测的辅助信号
- worker 被限或失败后，将 progress.md 传给新 worker 继续
- Web UI 展示实时进展

如何让 agent 写 progress.md：在传给 agent 的 prompt 中包含写入约定。每个 worker adapter 负责构造包含此约定的 prompt。

### 3.4 Worker 输出结构

Worker 完成后，workit 通过以下方式收集产出：

```
{goal-dir}/
  progress.md          # agent 写入的进展记录
  output.md            # agent 写入的最终总结（做了什么、改了哪些文件）
```

同时，workit 自动收集：

```
git diff（worktree 中的代码变更）
exit code（进程退出码）
stderr / stdout（进程输出，写入 attempt-{n}.log）
```

output.md 由 agent 写入，约定格式：

```markdown
# Output: {goal title}

## 变更摘要
- 简要描述做了什么

## 修改的文件
- path/to/file1.go — 描述
- path/to/file2.go — 描述

## 测试
- 运行了哪些测试，结果如何

## 注意事项
- 需要人工关注的点（如果有）
```

### 3.5 Scheduler — 调度器

职责：将 pending 的 Goal 分配给可用的 worker，先 planning 再执行。

```
1. 扫描所有 pending 状态的 Goal
2. 检查并发限制（全局 + 项目级）
3. 按优先级排序
4. 对每个可调度的 Goal：
   a. 根据 Goal 的 require_tags 过滤 worker
   b. 从匹配的可用 worker 中按优先级选择
   c. 为 Goal 分配一个 worktree
   d. 启动 worker 进程，先进入 planning 阶段生成 plan.md
   e. plan.md 生成后自动进入 executing 阶段
   f. 如果 Planner 和执行是同一个 worker 且仍可用，直接继续执行
5. 循环
```

并发限制：

```yaml
concurrency:
  global_max: 5
  per_project_max: 3
```

### 3.6 Health Prober — 健康探针

两个维度：

心跳检测（运行中的 worker）：
- 监控 worker 进程是否存活（PID 检查）
- 监控 progress.md 文件修改时间
- 进程存活 + progress.md 有更新 = 正常
- 进程存活 + progress.md 长时间无更新 = 可能卡住，发出告警（不强制终止）
- 进程退出 = 检查退出原因

额度恢复探测（cooldown 中的 worker）：
- 初始间隔 2 分钟，指数退避到最大 10 分钟
- 探针：发最小请求
- 恢复后移回可用池

不设硬超时。只对 worker 进程无响应（进程死亡或僵死）做处理。

### 3.7 Escalator — 失败升级模块

独立模块，根据错误类型动态决定升级策略。

```
错误分类 → 升级动作：
  rate_limited     → 切换 credential 或 agent（不算失败次数）
  capability_error → 直接升级到 capability:strong 标签的 worker
  transient_error  → 同 worker 重试一次
  unknown_error    → 切换到不同 agent 类型（换视角）
```

错误分类由 worker adapter 的 `ClassifyError` 方法提供。

升级时传递的上下文：
- progress.md — 已完成的进展
- debug.md — 前序失败的诊断记录

debug.md 格式：

```markdown
# Debug Record: {goal-id}

## Attempt 1 — {worker-name}
- 错误类型: {error_type}
- 摘要: {error_summary}
- 详细日志: -> attempt-1.log
```

### 3.8 Hook Engine — 钩子系统

提供生命周期和关键路径 hook。去掉高频 hook，只保留低频事件。

Hook 列表：

```yaml
hooks:
  # Goal 生命周期
  lifecycle:
    on_goal_created:
    on_goal_started:
    on_goal_completed:
    on_goal_failed:
    on_goal_paused:
    on_goal_cancelled:

  # Worker 事件
  worker:
    before_worker_start:
    after_worker_stop:
    on_worker_cooldown:
    on_worker_recovered:

  # 关键路径
  critical_path:
    before_execute:         # 执行前（可修改 prompt / context）
    after_execute:          # 执行后（可检查产出）
    before_escalate:        # 升级前（可覆盖升级决策）
    after_escalate:         # 升级后

  # Git 事件
  git:
    before_merge:
    after_merge:
    on_conflict:

  # Review 事件
  review:
    before_review:
    after_review:
```

Hook 执行方式：
- 每个 hook 是一个 shell 命令或可执行文件
- 通过环境变量传递上下文（GOAL_ID、WORKER_NAME、PROJECT_ID、STATUS、WORKTREE_PATH 等）
- `before_*` hook 返回非零退出码可阻止后续操作
- 每个 hook 有超时限制（默认 30s），避免阻塞主流程

### 3.9 Project Manager — 项目管理

管理多个项目的 Git 仓库、worktree 池和合并锁。

Worktree Pool：
- 每个并发 Goal 分配一个独立 worktree
- Goal 完成后回收 worktree

```
project-repo/                    # 主仓库
../worktrees/
  project-a/
    goal-001/                    # Goal 001 的工作目录
    goal-002/
  project-b/
    goal-003/
```

Merge Lock（项目级锁）：
- 每个项目一把锁
- 合并流程：获取锁 → worker 自己 rebase 到最新 main → worker 解决冲突 → 合并 → 释放锁
- 冲突解决是 worker 的职责，不是 orchestrator 的

分支策略：

```
main
├── workit/goal-001-refactor-auth
├── workit/goal-002-add-oauth
└── workit/goal-003-fix-bug
```

## 4. 接口设计

### 4.1 Worker Adapter Interface

```go
type WorkerAdapter interface {
    Name() string
    AgentType() string
    Tags() map[string]string
    Execute(ctx context.Context, req ExecuteRequest) error
    Probe(ctx context.Context) error
    IsAlive(pid int) bool
    ClassifyError(exitCode int, stderr string) ErrorType
}

type ExecuteRequest struct {
    GoalID       string
    GoalPrompt   string
    PlanFile     string            // plan.md 路径
    ProgressFile string            // 已有进展时传入
    DebugFile    string            // 升级时传入
    WorkingDir   string            // worktree 路径
    EnvVars      map[string]string // credential 环境变量
}

type ErrorType string

const (
    ErrRateLimited  ErrorType = "rate_limited"
    ErrCapability   ErrorType = "capability_error"
    ErrTransient    ErrorType = "transient_error"
    ErrUnknown      ErrorType = "unknown_error"
)
```

### 4.2 Goal Provider Interface

```go
type GoalProvider interface {
    FetchPending(ctx context.Context, filters Filters) ([]Goal, error)
    UpdateStatus(ctx context.Context, goalID string, status GoalStatus, result *Result) error
    Create(ctx context.Context, spec GoalSpec) (Goal, error)
    Watch(ctx context.Context) (<-chan GoalEvent, error)
    SyncResult(ctx context.Context, goalID string, result *Result) error
}
```

Watch 机制：
- 本地文件后端：fsnotify
- 远程后端：webhook 优先，fallback 到 poll（30s-60s）

上下文传递：不管 Goal 从哪来，执行前 materialize 成本地文件，执行后 sync 回来源后端。

### 4.3 Hook Interface

```go
type HookEngine interface {
    Register(event HookEvent, hook HookConfig) error
    Trigger(event HookEvent, ctx HookContext) (HookResult, error)
}

type HookConfig struct {
    Command  string
    Timeout  time.Duration
    Blocking bool
}

type HookContext struct {
    GoalID       string
    WorkerName   string
    ProjectID    string
    Status       string
    WorkDir      string
    Branch       string
    ErrorType    string
    ExtraEnv     map[string]string
}

type HookResult struct {
    ExitCode int
    Stdout   string
    Stderr   string
    Abort    bool
}
```

## 5. 数据模型

### 5.1 Goal

```go
type Goal struct {
    ID             string
    ProjectID      string
    Title          string
    Description    string
    Status         GoalStatus
    Priority       int
    RequireTags    map[string]string  // 标签要求
    AssignedWorker string
    Branch         string
    PRUrl          string
    PlanRef        string             // plan.md 路径
    ProgressRef    string
    DebugRef       string
    OutputRef      string
    Attempts       []Attempt
    MaxRetries     int
    Source         string
    CreatedAt      time.Time
    UpdatedAt      time.Time
}

const (
    GoalPending   GoalStatus = "pending"
    GoalPlanning  GoalStatus = "planning"    // Planner 正在生成 plan
    GoalExecuting GoalStatus = "executing"   // Worker 按 plan 执行中
    GoalReview    GoalStatus = "review"
    GoalDone      GoalStatus = "done"
    GoalFailed    GoalStatus = "failed"
    GoalPaused    GoalStatus = "paused"
    GoalCancelled GoalStatus = "cancelled"
)
```

### 5.2 Worker

```go
type Worker struct {
    Name          string
    AgentType     string
    Tags          map[string]string  // 标签（capability、language、domain 等）
    Priority      int
    Status        WorkerStatus       // available / busy / cooldown
    CurrentGoal   string
    PID           int
    LastHeartbeat time.Time
    CooldownUntil time.Time
    ProbeCount    int
    Config        WorkerConfig
}

type WorkerConfig struct {
    Command           string
    Args              []string
    ProbeCommand      string
    RateLimitPatterns []string
    Env               map[string]string
}
```

### 5.3 Attempt

```go
type Attempt struct {
    Worker       string
    ErrorType    ErrorType
    ErrorSummary string
    OutputRef    string
    LogRef       string
    Duration     time.Duration
    Timestamp    time.Time
}
```

### 5.4 Project

```go
type Project struct {
    ID             string
    Name           string
    RepoPath       string
    RepoURL        string
    DefaultBranch  string
    AutoMerge      bool
    MaxConcurrency int
    CreatedAt      time.Time
}
```

## 6. 优雅退出与状态恢复

### 6.1 优雅退出

orchestrator 收到 SIGTERM / SIGINT 时：

```
1. 停止接受新 Goal
2. 向所有运行中的 worker 进程发送 SIGTERM
3. 等待 worker 进程退出（grace period 30s）
4. 超过 grace period 的 worker 发送 SIGKILL
5. 将所有 running 状态的 Goal 标记为 interrupted
6. 持久化当前状态到 SQLite
7. 退出
```

### 6.2 状态恢复

orchestrator 启动时：

```
1. 读取 SQLite 中的状态
2. 扫描所有 interrupted 状态的 Goal
3. 检查对应的 worker 进程是否还存活（PID 检查）
   ├─ 存活 → 重新接管监控（恢复心跳检测）
   └─ 不存活 → 标记为 pending，等待重新调度
4. 检查 orphan worktree（有 worktree 但无对应 Goal）→ 清理
5. 恢复正常调度循环
```

### 6.3 Orphan 进程处理

orchestrator 崩溃后重启，可能存在 orphan worker 进程：

- 启动时扫描 SQLite 中记录的 PID
- 检查进程是否存活
- 存活的 orphan 进程：发送 SIGTERM 回收
- 对应的 Goal 标记为 pending 重新调度（progress.md 保留，新 worker 可以接力）

## 7. 执行流程总览

```
用户提交 Goal（Web UI / CLI / GoalProvider）
    │
    ▼
[hook: on_goal_created]
    │
    ▼
Scheduler 检查并发限制
    │
    ├─ 超限 → 排队等待
    │
    ▼
匹配 worker（标签 + 优先级）+ 创建 worktree + 创建分支
    │
    ▼
Planning 阶段
    │
    ├─ [hook: before_execute]
    ├─ worker 生成 plan.md（自动，不等人确认）
    ├─ plan.md 写入 goal 目录
    ├─ Goal 状态: planning → executing
    ├─ 如果 planning 时被 rate limit → 切换 worker 继续生成 plan
    │
    ▼（Planner 和执行可以是同一个 worker，直接继续）
    │
[hook: on_goal_started, before_worker_start]
    │
    ▼
Worker 按 plan.md 执行
    │
    ├─ agent 自己写 progress.md
    ├─ agent 产出代码变更到 worktree
    ├─ Health Prober 监控进程存活 + progress.md 更新时间
    │
    ▼
Worker 退出
    │
    ├─ 正常完成
    │   ├─ [hook: after_execute]
    │   ├─ 进入 review 状态
    │   ├─ [hook: before_review]
    │   ├─ 自动验证（编译/测试/lint，通过 after_execute hook 实现）
    │   │   ├─ 通过 → [hook: after_review]
    │   │   └─ 不通过 → 回到 executing，同一 worker 继续修
    │   ├─ 获取项目 merge lock
    │   ├─ [hook: before_merge]
    │   ├─ worker rebase + 解决冲突 + 合并
    │   │   └─ 冲突无法解决 → [hook: on_conflict] → 通知人工
    │   ├─ [hook: after_merge]
    │   ├─ 释放 merge lock
    │   ├─ [hook: on_goal_completed]
    │   └─ 回收 worktree
    │
    ├─ Rate Limited
    │   ├─ [hook: on_worker_cooldown]
    │   ├─ worker 进入 cooldown
    │   ├─ Escalator: rate_limited → 切 credential/agent
    │   ├─ 新 worker 读取 plan.md + progress.md 继续
    │   └─ [hook: before_execute] → 重新执行
    │
    └─ 失败
        ├─ [hook: after_execute]
        ├─ 记录 attempt 到 debug.md
        ├─ [hook: before_escalate]
        ├─ Escalator 根据错误类型决定：
        │   ├─ capability_error → 升级到 capability:strong worker
        │   ├─ transient_error → 同 worker 重试
        │   └─ unknown_error → 切不同 agent 类型
        ├─ [hook: after_escalate]
        ├─ 新 worker 读取 plan.md + progress.md + debug.md
        └─ 重新执行 / 超限则 [hook: on_goal_failed]
```

## 8. 技术选型

### 8.1 后端 — Go

项目瓶颈在 IO（等 CLI agent 响应），不在 CPU。Go 的 goroutine + channel 模型天然适合：
- 子进程管理（`os/exec`）
- 并发调度
- 定时器（health prober、poll）
- HTTP server（REST API + WebSocket）

### 8.2 前端 — Vite + React

技术栈：Vite + React + shadcn/ui

页面：
- Dashboard：全局概览（活跃 Goal、worker 状态、并发使用率）
- Goals：Goal 列表 + progress.md 实时查看 + 状态流转
- Workers：worker 注册 + 标签管理 + 健康状态面板
- Projects：项目管理 + worktree 状态
- 新建 Goal 表单（支持指定标签要求）
- Hook 配置管理

通信：REST API + WebSocket 实时推送

## 9. 状态持久化

```
~/.workit/
  config.yaml              # 全局配置
  workit.db                # SQLite — 结构化数据（Goal、Worker、Project、Attempt）
  projects/
    {project-id}/
      goals/
        {goal-id}/
          plan.md          # Planner 生成的执行计划（agent 写入）
          progress.md      # agent 写入的进展记录
          debug.md         # 失败升级的 debug 记录
          output.md        # agent 写入的最终总结
          attempt-{n}.log  # 每次尝试的完整日志
  worktrees/               # git worktree 工作目录池
```

## 10. 配置

```yaml
# ~/.workit/config.yaml

server:
  port: 8080

concurrency:
  global_max: 5
  per_project_max: 3

projects:
  - id: my-project
    name: "My Project"
    repo_path: /path/to/repo
    repo_url: git@github.com:user/repo.git
    default_branch: main
    auto_merge: false

# worker 可通过配置文件预定义，也可通过 Web UI 动态注册
workers:
  - name: claude-account-a
    agent_type: claude-code
    priority: 1
    tags:
      capability: strong
      language: go,typescript
      domain: backend
    command: claude
    args: ["--print"]
    probe_command: "echo test | claude --print"
    rate_limit_patterns:
      - "rate.limit"
      - "429"
      - "quota.*exceeded"
    env:
      CLAUDE_CONFIG: /path/to/account-a/config

  - name: codex-main
    agent_type: codex
    priority: 3
    tags:
      capability: standard
      language: go,python
      domain: backend
    command: codex
    probe_command: "codex --quiet 'echo test'"
    rate_limit_patterns:
      - "rate_limit"
      - "429"

  - name: gemini-main
    agent_type: gemini-cli
    priority: 4
    tags:
      capability: standard
      language: go,python,typescript
      domain: backend,frontend
    command: gemini
    probe_command: "gemini 'test'"
    rate_limit_patterns:
      - "RESOURCE_EXHAUSTED"
      - "429"

goal_providers:
  - type: local
    watch_dir: ./goals
  - type: teambition
    project_id: "xxx"
    poll_interval: 60s

escalation:
  max_attempts: 5
  error_strategies:
    rate_limited: rotate_credential
    capability_error: upgrade_model
    transient_error: retry_same
    unknown_error: switch_agent

health_prober:
  initial_interval: 2m
  max_interval: 10m
  backoff_factor: 2
  progress_stale_threshold: 5m

graceful_shutdown:
  grace_period: 30s

hooks:
  lifecycle:
    on_goal_completed:
      - command: "./scripts/notify.sh"
  critical_path:
    after_execute:
      - command: "./scripts/run-checks.sh ${WORKTREE_PATH}"
        timeout: 120s
  git:
    on_conflict:
      - command: "./scripts/notify-conflict.sh"

# 通知系统（TODO: 后续设计）
notifications: {}
```

## 11. 待定事项

- [ ] 项目目录结构（Go 项目布局）
- [ ] 详细 REST API 设计
- [ ] WebSocket 消息协议设计
- [ ] 各 CLI agent adapter 的具体实现
- [ ] 各 goal provider adapter 的具体实现
- [ ] 前端 UI 详细设计
- [ ] 通知系统设计
- [ ] 日志与监控方案
