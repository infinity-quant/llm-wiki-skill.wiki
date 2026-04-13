  Claude Code 的 OpenAI Codex Plugin 实现原理

  这个插件本质上是一个桥接层，让你在 Claude Code 会话里直接调用 OpenAI 的 Codex 来做代码审查和任务委派。架构相当精巧。

  整体架构：三层设计

  ┌─────────────────────────────────────────────┐
  │  Layer 1: Claude Code Plugin System         │
  │  (slash commands, hooks, skills, subagent)  │
  ├─────────────────────────────────────────────┤
  │  Layer 2: codex-companion.mjs               │
  │  (CLI dispatcher — 所有命令的统一入口)        │
  ├─────────────────────────────────────────────┤
  │  Layer 3: Codex App Server (JSON-RPC)       │
  │  (通过 stdin/stdout 或 Unix socket broker)   │
  └─────────────────────────────────────────────┘

  核心组件

  1. 插件注册 — 通过 plugin.json 向 Claude Code 注册 7 个 slash command（/codex:setup, /codex:review, /codex:rescue 等）、3 个生命周期
  hook（SessionStart/SessionEnd/Stop）、1 个 subagent（codex-rescue）。

  2. codex-companion.mjs — 中央调度器。所有命令最终都走这个 Node.js 脚本，它负责参数解析、认证检查、job 创建和状态管理。

  3. App Server 通信 — 实际与 Codex 交互通过 CodexAppServerClient，有两种传输模式：
  - Direct mode：直接 spawn codex app-server 子进程，stdin/stdout JSON-RPC 通信
  - Broker mode（首选）：通过 Unix socket broker 复用单个 Codex app-server 实例，避免冷启动

  关键流程

  Review 流程 (/codex:review)：
  1. Claude Code 调用 codex-companion.mjs review
  2. 检测 git 状态，收集 diff 上下文
  3. 标准 review 走 review/start RPC；adversarial review 则手动构建 XML prompt + JSON output schema，走 turn/start
  4. 通过流式通知（turn/started → item/started → item/completed → turn/completed）追踪进度
  5. 解析结构化 JSON 输出（verdict, findings, severity, file, line）
  6. 渲染结果，存入 job 文件

  Rescue/Task 流程 (/codex:rescue)：
  1. 路由到 codex-rescue subagent
  2. subagent 是个纯转发器 — 它不分析代码，只用 gpt-5-4-prompting skill 优化 prompt，然后一次 Bash 调用 codex-companion.mjs task
  3. 支持 --write（沙箱写入）、--resume-last（续接上次对话线程）

  Stop Review Gate（可选）：
  1. 启用后，Claude Code 会话结束时触发 Stop hook
  2. 把 Claude 最后的回复注入 prompt，发给 Codex 问"这个工作能上线吗？"
  3. Codex 返回 ALLOW 或 BLOCK，BLOCK 会阻止会话结束

  设计亮点

  - Broker 模式：一个 session 内所有命令共享同一个 Codex app-server 实例，通过 Unix socket 多路复用，避免重复冷启动
  - 严格的职责隔离：rescue subagent 被明确禁止自己分析代码或解决问题，只做转发；review 结果永远不会自动应用，必须先问用户
  - Thread 持久化：job 记录 threadId，支持 --resume 续接对话，甚至可以用 codex resume <session-id> 在 Codex CLI 里直接恢复
  - Prompt 工程体系：内置了一套完整的 prompt 构建框架（XML tagged blocks + 5 种 recipe + anti-patterns），核心理念是"像 operator 一样指挥
  Codex，而不是像 collaborator 一样对话"

  状态管理

  每个 workspace 的状态存在 $CLAUDE_PLUGIN_DATA/state/<slug>-<hash>/：
  - state.json — 配置 + job 列表（最多 50 个，按时间裁剪）
  - jobs/<job-id>.json — 完整 job 数据（request, result, threadId, turnId）
  - jobs/<job-id>.log — 进度日志

  ---
  总结一下：这个插件的核心思路是把 Codex 当作一个可编程的 code review / task execution 后端，通过 JSON-RPC 协议与之通信，用 broker
  模式优化连接复用，用结构化 prompt + JSON schema 约束输出格式，再通过 Claude Code 的 plugin 体系（commands + hooks +
  subagent）暴露给用户。设计上刻意让 Claude 和 Codex 各司其职 — Claude 负责交互和上下文理解，Codex 负责独立的代码审查和任务执行。