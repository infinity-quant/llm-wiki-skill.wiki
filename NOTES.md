```json
{
  "env": {
    "CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING": "1",
    "MAX_THINKING_TOKENS": "128000"
  }
}
```

* https://github.com/jayli/skills/blob/main/skills/claude-oil/SKILL.md
* https://developers.openai.com/codex/config-reference

```
Codex 审批机制总结

  共性：config.toml 是共享配置

  ~/.codex/config.toml 对 CLI 和 App 都生效，是统一的配置源。两者共享以下设置：

  - model / model_reasoning_effort — 模型选择
  - projects.*.trust_level — 项目信任级别，决定文件读写范围
  - default.rules — 命令白名单，匹配的命令跳过审批直接执行

  CLI 的审批控制

  CLI 通过 config.toml 中的 approval_mode 字段控制：

  ┌───────────┬────────────────────────────────────┐
  │    值     │                行为                │
  ├───────────┼────────────────────────────────────┤
  │ suggest   │ 自动读写文件，shell 命令需确认     │
  ├───────────┼────────────────────────────────────┤
  │ auto-edit │ 自动读写文件和编辑，危险命令需确认 │
  ├───────────┼────────────────────────────────────┤
  │ full-auto │ 全部自动执行，不询问               │
  └───────────┴────────────────────────────────────┘

  你当前 config.toml 里用的是 approvals_reviewer = "user"，这是旧字段，等价于非 full-auto 模式。

  App 的审批控制

  App 在设置面板 → 配置 → Approval policy 中控制，有四个级别：

  ┌────────────┬────────────────────────────────────────┐
  │    选项    │                  行为                  │
  ├────────────┼────────────────────────────────────────┤
  │ Untrusted  │ 每次操作都问                           │
  ├────────────┼────────────────────────────────────────┤
  │ On failure │ 只在命令失败时问                       │
  ├────────────┼────────────────────────────────────────┤
  │ On request │ 模型主动请求确认时才问（你当前的设置） │
  ├────────────┼────────────────────────────────────────┤
  │ Never      │ 完全不问，直接执行                     │
  └────────────┴────────────────────────────────────────┘

  App 的设置会覆盖 config.toml 中的对应字段。

  关键差异

  1. CLI 和 App 的选项名称和粒度不同 — CLI 是 suggest/auto-edit/full-auto，App 是 Untrusted/On failure/On request/Never
  2. App 额外有 Sandbox settings（Read only 等），控制命令执行的沙箱权限，CLI 没有这个独立设置
  3. 当两者冲突时，App UI 设置优先
```

```
model = "gpt-5.4"
model_reasoning_effort = "medium"
approvals_reviewer = "auto"
personality = "pragmatic"
approval_policy = "never"
sandbox_mode = "workspace-write"
[projects."/Users/carpela"]
trust_level = "trusted"

[projects."/Users/carpela/ai-landing"]
trust_level = "trusted"

[projects."/Users/carpela/workspace/workit-agents"]
trust_level = "trusted"

[projects."/Users/carpela/workspace/agent"]
trust_level = "trusted"

[tui]
status_line = ["model-with-reasoning", "context-remaining", "current-dir", "git-branch", "context-used", "five-hour-limit", "weekly-limit", "context-window-size"]

[sandbox_workspace_write]
network_access = true
```