Spec + Readme + CLAUDE.md，几乎等同于全部文档了。不用再花精力写其他文档了。以后只有一个 Readme 是给人看的，其他所有文档都是给 AI 看的。


---

```json
{
  "env": {
    "CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING": "1",
    "MAX_THINKING_TOKENS": "128000"
  }
}
```
* https://r.jina.ai/https://r.jina.ai/
* https://github.com/jayli/skills/blob/main/skills/claude-oil/SKILL.md
* https://developers.openai.com/codex/config-reference
* https://github.com/forrestchang/andrej-karpathy-skills
* https://tw93.fun/
* https://x.com/HiTw93/status/2034627967926825175
* https://github.com/tw93/tw93.github.io

```
 Codex 审批与沙箱配置总结

  统一配置文件


  所有配置通过 ~/.codex/config.toml（用户级）或 .codex/config.toml（项目级）设置。官方文档明确说明：这些配置对所有 Codex 表面（CLI、App、IDE
  扩展）通用，不区分 CLI 和 App。

  approval_policy — 审批策略

  控制 Codex 执行操作前是否暂停等待用户确认。

  ┌────────────┬────────────────────────┐
  │     值     │          行为          │
  ├────────────┼────────────────────────┤
  │ untrusted  │ 每次操作都问           │
  ├────────────┼────────────────────────┤
  │ on-request │ 模型主动请求确认时才问 │
  ├────────────┼────────────────────────┤
  │ never      │ 完全不问，直接执行     │
  └────────────┴────────────────────────┘

  注意：on-failure 已弃用。交互式场景用 on-request，非交互式用 never。

  支持 granular 细粒度控制，可以对特定类别单独开关：

  [approval_policy.granular]
  sandbox_approval = true        # 沙箱升级审批
  rules = true                   # execpolicy prompt 规则触发的审批
  mcp_elicitations = true        # MCP elicitation 提示
  request_permissions = true     # request_permissions 工具提示
  skill_approval = true          # skill-script 审批

  CLI 的 --full-auto 参数等价于临时设置 approval_policy = "never"，不写入配置文件。

  sandbox_mode — 沙箱权限

  独立于审批策略，控制命令执行时的文件系统和网络访问：

  ┌────────────────────┬──────────────────┐
  │         值         │       行为       │
  ├────────────────────┼──────────────────┤
  │ read-only          │ 只读             │
  ├────────────────────┼──────────────────┤
  │ workspace-write    │ 可写工作区目录   │
  ├────────────────────┼──────────────────┤
  │ danger-full-access │ 完全访问，无限制 │
  └────────────────────┴──────────────────┘

  workspace-write 有子配置：

  [sandbox_workspace_write]
  writable_roots = ["/some/path"]     # 额外可写目录
  exclude_slash_tmp = false            # 是否排除 /tmp
  exclude_tmpdir_env_var = false       # 是否排除 $TMPDIR
  network_access = true                # 是否允许出站网络

  实验性功能：smart_approvals

  [features]
  smart_approvals = true

  开启后，符合条件的审批请求会路由到 "guardian reviewer subagent" 自动审核，减少人工确认。

  你的当前问题

  你的 config.toml 里用的是旧字段 approvals_reviewer = "user"，这不是官方文档中的标准字段。正确的字段是 approval_policy。App GUI 下拉框改的就是
  approval_policy。

  推荐配置

  approval_policy = "never"
  sandbox_mode = "workspace-write"

  去掉旧的 approvals_reviewer = "user" 字段即可。
```

```
model = "gpt-5.4"
model_reasoning_effort = "medium"
approvals_reviewer = "user"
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