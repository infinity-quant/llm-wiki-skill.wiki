---
title: "Workit — Agent Orchestrator 设计方案 v2.1"
type: architecture
tags: [workit, agent, orchestrator, cli, scheduling, goal-driven, state-machine]
created: 2026-04-14
updated: 2026-04-14
sources:
  - "[[agent-orchestrator-design]]"
  - "[[agent-orchestrator-design-v1]]"
  - "[[agent-orchestrator-design-v2]]"
---

# Workit — Agent Orchestrator 设计方案 v2.1

## 1. 概述

v2.1 的目标不是推翻 v2，而是把 v2 中已经明确暴露的实现断点补成一套可落地的运行时模型。核心修正点：

- 把 Goal 状态机补完整，加入 `interrupted`、`reviewing`、`ready_for_merge`、`blocked` 等显式状态
- 把 worker 从“长时间附着在 Goal 上的人格”改为“执行某个阶段 attempt 的一次性 runner”
- 把 planning、execute、review-fix、merge 都建模为独立 attempt，避免“worker 已退出但又继续工作”的矛盾
- 给 `plan.md` 增加 revision 和生效规则，支持用户干预而不破坏执行一致性
- 定义卡死检测和回收闭环，避免进程活着但无限占坑
- 明确恢复语义：崩溃重启时优先回收 orphan 进程，不做不可靠的 reattach
- 明确 `auto_merge=false` 时的停靠状态和人工介入点

设计原则保持不变：

- Goal-driven：用户提交 Goal，系统自动推动到可交付状态
- Worker rotation：rate limit / 失败时自动切换 worker
- File-based handoff：通过 plan/progress/debug/output 文件做交接
- Minimal human intervention：只在冲突、权限、策略边界处请求人工处理

## 2. 修订后的核心模型

### 2.1 Worker 与 Attempt

Worker 仍然定义为 `agent type × credential`，但职责收敛为“运行一次 attempt”。

```text
worker = 可被调度的执行槽位
attempt = Goal 某个阶段的一次具体执行
```

关键约束：

- 一个 worker 同时只能运行一个 attempt
- 一个 Goal 在任意时刻最多只有一个 active attempt
- worker 进程默认是一次性 CLI 进程，退出即 attempt 结束
- 后续修复、review、merge 都通过新的 attempt 继续，而不是复用已退出进程

### 2.2 Attempt 类型

```go
type AttemptType string

const (
    AttemptPlan       AttemptType = "plan"
    AttemptExecute    AttemptType = "execute"
    AttemptReviewFix  AttemptType = "review_fix"
    AttemptMerge      AttemptType = "merge"
)
```

语义：

- `plan`：生成或重生成 `plan.md`
- `execute`：按当前 plan 实施改动
- `review_fix`：review / 自动验证失败后的修复轮次
- `merge`：在获得 merge lock 后执行 rebase、冲突处理、merge / PR 准备

这样一来，Goal 生命周期和 worker 生命周期完全解耦。

### 2.3 Goal 状态机

```text
pending
  → planning
  → executing
  → reviewing
    ├─ pass & auto_merge=true  → merging
    │                           ├─ merge success      → done
    │                           ├─ conflict unresolved→ blocked
    │                           └─ merge retryable    → executing(review_fix)
    ├─ pass & auto_merge=false → ready_for_merge
    └─ fail                    → executing(review_fix)

planning / executing / reviewing / merging
  ├─ rate_limited  → escalated → planning|executing|merging
  ├─ transient     → escalated → same state retry
  ├─ interrupted   → interrupted
  ├─ user pause    → paused
  └─ user cancel   → cancelled

blocked
  ├─ human resolved → merging | executing
  └─ user cancel    → cancelled
```

补充说明：

- `reviewing` 是 orchestrator 主导的状态，不绑定活动 worker 进程
- `ready_for_merge` 只在 `auto_merge=false` 时出现，表示代码和验证都已完成，等待人工触发 merge 或创建 PR
- `interrupted` 是正式持久化状态，用于优雅退出和崩溃恢复
- `blocked` 表示系统已无自动化前进路径，例如不可自动解决的冲突、强交互权限阻塞、人工审批缺失
- `escalated` 不是 Goal 的持久化状态，而是一次调度动作的结果事件，记录在 attempt history 中

## 3. 文件契约

### 3.1 plan.md：显式版本化

`plan.md` 不再是“谁最后写谁生效”的松散文件，而是带 revision 的控制文件。

建议格式：

```markdown
# Plan: {goal title}

Revision: 3
Status: active
Generated-By: claude-account-a
Generated-At: 2026-04-14T10:30:00+08:00

## 分析
- ...

## 执行步骤
1. ...

## 风险点
- ...

## 验证方式
- ...

## Change Log
- r3: 用户补充要求，增加回滚验证
- r2: 基于代码现状重排步骤
```

生效规则：

- 只有 orchestrator 能提升 `Revision`
- worker 可以提议新 plan，但必须由 orchestrator 落盘为新 revision
- active attempt 启动时绑定一个 `plan_revision`
- 用户在 Web UI 修改 plan 时，生成新 revision
- 若 Goal 正在 `planning`，新 revision 立即替换当前 revision
- 若 Goal 正在 `executing` / `merging`，新 revision 进入 `pending_activation`，当前 attempt 结束后生效
- 用户也可以显式选择“立即中断并切到新 plan”，此时当前 attempt 被标记为 `interrupted`

### 3.2 progress.md：弱结构、强约束

`progress.md` 仍由 agent 写入，但增加头部元数据，便于 handoff。

```markdown
# Goal: {goal title}

Attempt: 7
Attempt-Type: execute
Plan-Revision: 3
Updated-At: 2026-04-14T10:52:00+08:00

## 已完成
- [x] ...

## 当前进行
- [ ] ...

## 遇到的问题
- ...

## 下一步
- ...
```

约束：

- orchestrator 不解析正文语义，只校验头部字段和 mtime
- 新 worker 接力时必须拿到最近一次 `progress.md`
- 如果 `progress.md` 缺失，不视为失败，但 handoff 质量降级，记录 warning

### 3.3 output.md 与 debug.md

`output.md` 保持 v2 语义，用于最终交付摘要。

`debug.md` 改为 attempt append-only 日志：

```markdown
# Debug Record: {goal-id}

## Attempt 4 — execute — codex-main
- Plan Revision: 3
- Error Type: transient_error
- Summary: go test 因临时网络依赖失败
- Next Action: retry_same_worker
- Log: attempt-4.log
```

## 4. 调度与升级

### 4.1 标签模型修正

v2 的标签表达不一致，v2.1 统一为“单值维度 + 多值维度”。

```go
type WorkerTags struct {
    Capability string              // single-value
    Labels     map[string][]string // multi-value: language/domain/framework...
}

type TagRequirement struct {
    Capability *string
    RequireAny map[string][]string
    RequireAll map[string][]string
}
```

匹配规则：

- `capability` 是单值等级，支持 `fast < standard < strong` 的阶梯匹配
- `RequireAny.language = [go, rust]` 表示命中任意一个即可
- `RequireAll.domain = [backend, infra]` 表示必须同时具备
- UI 和配置文件都使用 YAML list，不再使用逗号拼接字符串

配置示例：

```yaml
tags:
  capability: strong
  language: [go, typescript]
  domain: [backend]
```

### 4.2 Scheduler

调度策略改为“按状态选下一类 attempt”：

```text
pending         -> 调度 plan attempt
planning        -> 若无 active attempt，继续调度 plan attempt
executing       -> 若无 active attempt，调度 execute/review_fix attempt
reviewing       -> orchestrator 执行 review，不占 worker
merging         -> 若无 active attempt，调度 merge attempt
ready_for_merge -> 等待人工动作，不自动占 worker
interrupted     -> 恢复为 planning/executing/merging 后再调度
blocked         -> 不自动调度
```

### 4.3 Escalator

错误分类保持四类，但动作收紧：

```text
rate_limited
  -> 当前 attempt 结束
  -> worker 进入 cooldown
  -> 重新调度同阶段的新 attempt

capability_error
  -> 提升 capability 下限
  -> 重新调度同阶段的新 attempt

transient_error
  -> 同 worker 最多重试 1 次
  -> 超过后改用其他同类 worker

unknown_error
  -> 切到不同 agent type
  -> 保留同阶段 attempt type
```

明确约束：

- Escalator 不能跨阶段“偷跑”
- `review_fix` 失败仍然回到 `executing`
- `merge` 失败优先留在 `merging`；只有需要改代码修复验证时才回退到 `executing`

## 5. Review 与 Merge 闭环

### 5.1 Reviewing

`reviewing` 阶段不依赖 worker 常驻进程，由 orchestrator 触发自动检查：

- 编译
- 单元测试
- lint / static check
- 可选自定义 review hook

结果分三类：

- 通过：进入 `merging` 或 `ready_for_merge`
- 可修复失败：进入 `executing`，并创建 `review_fix` attempt
- 不可自动判定：进入 `blocked`，通知人工

这样避免了“worker 已退出，但同一 worker 继续修”的矛盾。所谓“同一 worker 继续修”在 v2.1 中的真实含义是：

- 优先使用同一个 worker 再启动一个新的 `review_fix` attempt
- 如果该 worker不可用，再按正常调度升级

### 5.2 Merging

`merging` 是独立状态，必须获取项目级 merge lock 后才能创建 `merge` attempt。

流程：

```text
1. 获取 merge lock
2. 拉取目标分支最新状态
3. 启动 merge attempt
4. worker 在 worktree 中执行 rebase / resolve / merge or prepare PR
5. success -> done
6. retryable failure -> merging 重试
7. unresolved conflict / policy block -> blocked
8. 释放 merge lock
```

冲突策略：

- 简单 textual conflict：允许 merge attempt 自动解决
- 语义冲突、测试回归、需要产品判断：直接 `blocked`
- 冲突不会自动无限重试，默认最多 2 次 merge attempt

### 5.3 auto_merge=false

当项目配置 `auto_merge=false`：

- review 通过后进入 `ready_for_merge`
- orchestrator 生成 `output.md`、diff 摘要、可选 PR 草稿
- 不自动获取 merge lock
- 用户可从 UI 触发：
  - `merge now`：进入 `merging`
  - `create pr only`：Goal 标记为 `done`，并附带 `PRUrl`
  - `send back to execute`：回到 `executing`

## 6. 健康检测与卡死回收

v2 的“只告警不处理”会让系统永久丢失并发槽位，v2.1 改为三段式治理。

### 6.1 心跳来源

worker attempt 的活跃度由三类信号组成：

- PID 存活
- stdout/stderr 流仍有输出
- `progress.md` 在阈值内更新

### 6.2 状态判定

```text
healthy:
  近期有任一活跃信号

stalled:
  PID 存活，但连续 N 分钟无输出且 progress 未更新

dead:
  PID 不存在 / 进程退出
```

默认阈值：

- `warn_after = 5m`
- `stalled_after = 15m`
- `kill_after = 20m`（可配置）

### 6.3 回收策略

- `warn_after`：告警并记录事件
- `stalled_after`：向进程发送 SIGTERM，请求优雅结束
- 若 grace period 后仍未退出：SIGKILL
- 当前 attempt 标记为 `interrupted`
- Goal 回到对应阶段的待调度状态，并带上 `stale_worker_killed` 原因

对需要长时间运行的任务，可以项目级或 Goal 级覆盖阈值，但不能是无限大。

## 7. 恢复语义

v2.1 不再尝试“重启后可靠 reattach CLI 会话”。默认策略是回收 orphan，然后基于文件恢复。

### 7.1 优雅退出

收到 SIGTERM / SIGINT：

```text
1. 停止接收新 Goal
2. 将 active attempt 标记为 interrupting
3. 向所有 worker 进程发送 SIGTERM
4. grace period 后 SIGKILL
5. 将对应 Goal 标记为 interrupted
6. 持久化 SQLite 与 attempt 记录
7. 退出
```

### 7.2 启动恢复

```text
1. 读取 SQLite
2. 扫描所有 active attempt 的 PID
3. 发现残留 worker 进程 -> 一律视为 orphan，发送 SIGTERM 回收
4. 对应 Goal 标记为 interrupted
5. interrupted Goal 根据 last_attempt_type 恢复到：
   - plan       -> planning
   - execute    -> executing
   - review_fix -> executing
   - merge      -> merging
6. 重新进入调度循环
```

原因：

- CLI agent 普遍不是为“父进程死亡后会话接管”设计的
- reattach 成功率和语义一致性都不可验证
- file-based resume 比 session-based resume 更简单可靠

因此，v2.1 中“恢复”指的是恢复任务推进，不是恢复原进程会话。

## 8. 接口修订

### 8.1 Worker Adapter Interface

```go
type WorkerAdapter interface {
    Name() string
    AgentType() string
    Tags() WorkerTags
    Start(ctx context.Context, req AttemptRequest) (RunningAttempt, error)
    Probe(ctx context.Context) error
    ClassifyError(exitCode int, stderr string) ErrorType
}

type AttemptRequest struct {
    GoalID         string
    AttemptID      string
    AttemptType    AttemptType
    GoalPrompt     string
    PlanFile       string
    PlanRevision   int
    ProgressFile   string
    DebugFile      string
    OutputFile     string
    WorkingDir     string
    EnvVars        map[string]string
}

type RunningAttempt interface {
    PID() int
    Wait() error
    Signal(sig os.Signal) error
}
```

改动点：

- `Execute()` 改为 `Start()`，明确是启动一个可监控的 attempt
- `IsAlive(pid)` 不再放在 adapter，统一由 orchestrator 进程管理层处理
- 请求对象显式携带 `AttemptType` 和 `PlanRevision`

### 8.2 Goal / Attempt 数据模型

```go
type GoalStatus string

const (
    GoalPending       GoalStatus = "pending"
    GoalPlanning      GoalStatus = "planning"
    GoalExecuting     GoalStatus = "executing"
    GoalReviewing     GoalStatus = "reviewing"
    GoalMerging       GoalStatus = "merging"
    GoalReadyForMerge GoalStatus = "ready_for_merge"
    GoalBlocked       GoalStatus = "blocked"
    GoalInterrupted   GoalStatus = "interrupted"
    GoalDone          GoalStatus = "done"
    GoalPaused        GoalStatus = "paused"
    GoalCancelled     GoalStatus = "cancelled"
)

type Goal struct {
    ID                 string
    ProjectID          string
    Title              string
    Description        string
    Status             GoalStatus
    Priority           int
    RequireTags        TagRequirement
    Branch             string
    PRUrl              string
    ActivePlanRevision int
    PendingPlanRevision *int
    CurrentAttemptID   *string
    LastAttemptType    *AttemptType
    PlanRef            string
    ProgressRef        string
    DebugRef           string
    OutputRef          string
    Attempts           []Attempt
    MaxAttempts        int
    CreatedAt          time.Time
    UpdatedAt          time.Time
}

type AttemptStatus string

const (
    AttemptQueued       AttemptStatus = "queued"
    AttemptRunning      AttemptStatus = "running"
    AttemptSucceeded    AttemptStatus = "succeeded"
    AttemptFailed       AttemptStatus = "failed"
    AttemptInterrupted  AttemptStatus = "interrupted"
)

type Attempt struct {
    ID           string
    GoalID       string
    Type         AttemptType
    Status       AttemptStatus
    Worker       string
    PlanRevision int
    ErrorType    ErrorType
    ErrorSummary string
    ExitCode     int
    LogRef       string
    OutputRef    string
    StartedAt    time.Time
    EndedAt      *time.Time
}
```

## 9. 执行流程总览

```text
用户提交 Goal
  -> pending
  -> Scheduler 创建 plan attempt
  -> planning
  -> plan 完成，生成 revision 1
  -> executing
  -> execute attempt 运行
  -> reviewing（orchestrator 执行自动验证）
     -> fail 可修复      -> executing(review_fix)
     -> fail 不可自动化  -> blocked
     -> pass + auto_merge=false -> ready_for_merge
     -> pass + auto_merge=true  -> merging
  -> merge attempt
     -> success          -> done
     -> retryable        -> merging
     -> unresolved       -> blocked

任一 running attempt:
  -> rate_limited / capability / transient / unknown
  -> escalator 选择下一 worker
  -> 创建新 attempt，阶段不变

任一 running attempt:
  -> stalled kill / process crash / graceful shutdown
  -> interrupted
  -> 恢复到对应阶段重新调度
```

## 10. 配置修订

```yaml
projects:
  - id: my-project
    default_branch: main
    auto_merge: false
    merge:
      max_attempts: 2

workers:
  - name: claude-account-a
    agent_type: claude-code
    priority: 1
    tags:
      capability: strong
      language: [go, typescript]
      domain: [backend]

health:
  warn_after: 5m
  stalled_after: 15m
  kill_after: 20m
  shutdown_grace: 30s
```

## 11. 相比 v2 的关键修复

- `interrupted` 成为正式 Goal 状态，恢复流程与状态机一致
- review、merge 从“worker 退出后继续做事”的隐式过程，改成独立状态 + 独立 attempt
- `auto_merge=false` 时停在 `ready_for_merge`，不再与主流程冲突
- 标签模型统一为单值/多值结构，配置、接口、匹配逻辑一致
- plan 增加 revision，用户编辑不再破坏执行一致性
- health 检测从“只告警”改成“告警 + 回收 + 重新调度”
- 崩溃恢复不再同时支持 reattach 和 kill orphan，统一为 kill orphan + file resume

## 12. 待定事项

- [ ] `reviewing` 阶段的内建验证器清单和可插拔接口
- [ ] `ready_for_merge` 下的 PR 工作流设计
- [ ] Web UI 的 plan revision diff / approve / interrupt 交互
- [ ] blocked Goal 的人工接管协议
- [ ] 各 CLI adapter 对 `AttemptRequest` 的 prompt 模板细节
