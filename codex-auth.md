# agentsw — 统一 AI Agent 多账号管理 CLI 设计方案

## Context

Codex / Claude Code / Gemini CLI 等 AI agent 终端工具都只支持单账号（单一 auth 文件），无法在个人号/公司号之间快速切换。社区已有 [codex-auth](https://github.com/Loongphy/codex-auth)、[codex-profiles](https://lib.rs/crates/codex-profiles) 等方案，但都只针对 Codex，且存在各种局限（无加密、无用量监控、切换需重启等）。

`agentsw` 是一个独立的 Rust CLI 工具，统一管理多个 agent 的凭证，支持用量监控和自动切换。

### 设计决策

| 决策项 | 选择 | 理由 |
|--------|------|------|
| 工具名称 | `agentsw` | agent switch，明确表达多 agent 切换 |
| 语言 | Rust | 与 Codex 生态一致（codex-rs） |
| 用量数据源 | 仅本地解析 | 不调用 ChatGPT backend API，避免 ToS 风险 |
| Daemon 模式 | 前台进程 + 系统服务 | 两种都支持，灵活适配不同场景 |
| 覆盖范围 | Codex + Claude Code + Gemini CLI | 可扩展，新增 agent 只需实现 trait |

---

## 各 Agent 凭证存储现状

| Agent | 配置目录 | 认证文件 | 目录覆盖环境变量 | 认证方式 |
|-------|---------|---------|----------------|---------|
| Codex | `~/.codex/` | `auth.json` | `CODEX_HOME` | OAuth / `OPENAI_API_KEY` |
| Claude Code | `~/.claude/` | 内部 auth 文件 | `CLAUDE_CONFIG_DIR` | OAuth / `ANTHROPIC_API_KEY` |
| Gemini CLI | `~/.gemini/` | `oauth_creds.json` | — | OAuth / `GEMINI_API_KEY` |

核心切换机制：所有 agent 都读单一 auth 文件 → 多账号 = 在多份 auth 文件之间做文件交换。

---

## 数据模型

```rust
/// 支持的 agent 类型
enum AgentKind {
    Codex,
    Claude,
    Gemini,
}

/// 一个账号 = 一个命名的 auth 快照
struct Account {
    name: String,           // 用户自定义名称，如 "work", "personal"
    agent: AgentKind,       // 属于哪个 agent
    label: Option<String>,  // 可选描述，如 "公司 Team 账号"
    created_at: DateTime<Utc>,
    last_used: Option<DateTime<Utc>>,
}

/// 全局状态
struct Store {
    version: u32,
    active: HashMap<AgentKind, String>,  // 每个 agent 各自的当前活跃账号
    accounts: Vec<Account>,              // 所有账号元数据
}
```

---

## 存储布局

```
~/.config/agentsw/
├── store.json                          # 元数据索引（0600 权限）
├── accounts/
│   ├── codex/
│   │   ├── work/
│   │   │   └── auth.json              # Codex auth 快照
│   │   └── personal/
│   │       └── auth.json
│   ├── claude/
│   │   ├── work/
│   │   │   └── auth/                  # Claude auth 目录快照
│   │   └── personal/
│   │       └── auth/
│   └── gemini/
│       ├── work/
│       │   └── oauth_creds.json
│       └── personal/
│           └── oauth_creds.json
├── usage/
│   └── cache.json                      # 用量缓存
├── backups/                            # 切换前自动备份
└── switch.log                          # 自动切换日志
```

每个 agent 的 auth 文件/目录结构不同，按 agent 类型分目录存储原始快照，而不是统一格式。

---

## CLI 命令设计

```
agentsw <agent> <command> [args]

# agent = codex | claude | gemini (也支持 all)
```

### 账号管理

```bash
agentsw codex add <name>              # 保存当前 ~/.codex/auth.json 为命名账号
agentsw codex rm <name>               # 删除账号
agentsw codex ls                      # 列出该 agent 的所有账号
agentsw codex use <name>              # 切换到指定账号（交换 auth 文件）
agentsw codex show [name]             # 查看账号详情（token 脱敏）
agentsw codex login [name]            # 触发 agent 原生登录流程，完成后自动保存
```

### 跨 agent 操作

```bash
agentsw ls                            # 列出所有 agent 的所有账号
agentsw status                        # 显示各 agent 当前活跃账号 + 用量摘要
```

### 用量监控

```bash
agentsw codex usage [name]            # 查看指定账号用量
agentsw usage                         # 查看所有 agent 用量汇总
```

### 自动切换

```bash
agentsw auto enable                   # 启用自动切换（需 daemon 运行中）
agentsw auto disable                  # 停用自动切换
agentsw auto config                   # 配置切换阈值
```

### Daemon

```bash
agentsw daemon run                    # 前台运行（Ctrl-C 停止）
agentsw daemon run --once             # 单次检查后退出
agentsw daemon install                # 安装为系统服务（launchd/systemd）
agentsw daemon uninstall              # 卸载系统服务
agentsw daemon status                 # 查看 daemon 状态
```

### Profile（跨 agent 组合）

```bash
agentsw profile add <name> --codex=work --claude=personal --gemini=work
agentsw profile use <name>            # 一键切换多个 agent 的账号
agentsw profile ls
```

### 工具

```bash
agentsw doctor                        # 诊断各 agent 配置状态
agentsw export <file>                 # 导出（加密）
agentsw import <file>                 # 导入
```

---

## 切换机制

核心操作就两步：

```
save:  cp ~/.codex/auth.json → ~/.config/agentsw/accounts/codex/<name>/auth.json
load:  cp ~/.config/agentsw/accounts/codex/<name>/auth.json → ~/.codex/auth.json
```

每个 agent 的切换逻辑封装为 trait：

```rust
trait AgentBackend {
    fn kind(&self) -> AgentKind;
    fn config_dir(&self) -> PathBuf;           // ~/.codex, ~/.claude, ~/.gemini
    fn auth_paths(&self) -> Vec<PathBuf>;      // 需要交换的文件/目录列表
    fn save(&self, name: &str, dest: &Path) -> Result<()>;
    fn load(&self, name: &str, src: &Path) -> Result<()>;
    fn current_identity(&self) -> Result<Option<String>>;  // 从 auth 文件解析当前身份
    fn fetch_usage(&self, auth_path: &Path) -> Result<Usage>;  // 本地解析用量
    fn trigger_login(&self) -> Result<()>;     // 调用原生 login 命令
}
```

新增 agent 只需实现这个 trait。

---

## 用量监控

```rust
struct Usage {
    agent: AgentKind,
    account: String,
    period_5h: Option<UsagePeriod>,    // Codex 5小时窗口
    period_daily: Option<UsagePeriod>, // 日用量
    period_weekly: Option<UsagePeriod>,// 周用量
    fetched_at: DateTime<Utc>,
}

struct UsagePeriod {
    used: f64,      // 百分比
    remaining: f64,
    resets_at: Option<DateTime<Utc>>,
}
```

用量获取方式（仅本地解析，不调用任何远程 API，避免 ToS 风险）：

- **Codex**: 解析 `~/.codex/sessions/**/rollout-*.jsonl` 本地文件，提取 `rate_limits` 字段
  - 已知限制：Codex 新版本可能写入 `rate_limits: null`（上游 issue [openai/codex#14880](https://github.com/openai/codex/issues/14880)），此时标记为 "unavailable"
- **Claude Code**: 解析 `~/.claude/` 下的 session/usage 数据文件
- **Gemini CLI**: 解析 `~/.gemini/` 下的本地 session 数据

用量数据缓存在 `~/.config/agentsw/usage/cache.json`，TTL 5 分钟。
如果本地数据不可用，`agentsw usage` 显示 "N/A" 而非报错，不影响其他功能。

---

## 自动切换

后台 daemon 定期检查用量，当活跃账号接近限额时自动切换到同 agent 的下一个可用账号。

```rust
struct AutoSwitchConfig {
    enabled: bool,
    check_interval_secs: u64,        // 默认 300（5分钟）
    thresholds: HashMap<AgentKind, SwitchThreshold>,
}

struct SwitchThreshold {
    remaining_pct: f64,  // 剩余低于此百分比时触发切换，默认 10%
}
```

### Daemon 两种运行模式

**1. 前台长驻进程（开发/调试用）：**

```bash
agentsw daemon run              # 前台运行，Ctrl-C 停止
agentsw daemon run --once       # 单次检查后退出（测试用）
```

**2. 系统服务（生产用）：**

```bash
agentsw daemon install          # 安装为系统服务
agentsw daemon uninstall        # 卸载系统服务
agentsw daemon status           # 查看服务状态
```

- macOS: `launchd` plist（`~/Library/LaunchAgents/com.agentsw.daemon.plist`）
- Linux: `systemd --user` service（`~/.config/systemd/user/agentsw.service`）

切换时写日志到 `~/.config/agentsw/switch.log`，方便排查。

---

## Profile（跨 agent 组合切换）

Profile 解决的场景：上班时 Codex 用公司号、Claude 用公司号、Gemini 用公司号；下班切回个人号。一个 profile 就是一组 agent→account 的映射。

```rust
struct Profile {
    name: String,
    mapping: HashMap<AgentKind, String>,  // agent → account name
}
```

`agentsw profile use work` = 批量执行 `agentsw codex use work && agentsw claude use work && agentsw gemini use work`。

---

## 安全

- 所有文件 `0600` 权限，目录 `0700`
- `export` 命令使用 `age` 加密（passphrase 或 recipient key）
- `agentsw show` 默认脱敏 token，`--reveal` 显示完整
- 切换前自动备份当前 auth 文件到 `~/.config/agentsw/backups/`
- 文件操作使用 `fslock` 防并发

---

## 项目结构

```
agentsw/
├── Cargo.toml
├── src/
│   ├── main.rs                 # CLI 入口，clap 命令定义
│   ├── cli/
│   │   ├── mod.rs
│   │   ├── account.rs          # add/rm/ls/use/show/login 子命令
│   │   ├── usage.rs            # usage 子命令
│   │   ├── auto.rs             # auto enable/disable/config
│   │   ├── profile.rs          # profile 子命令
│   │   └── doctor.rs           # doctor 子命令
│   ├── agent/
│   │   ├── mod.rs              # AgentBackend trait
│   │   ├── codex.rs            # Codex 实现
│   │   ├── claude.rs           # Claude Code 实现
│   │   └── gemini.rs           # Gemini CLI 实现
│   ├── store/
│   │   ├── mod.rs              # Store CRUD
│   │   └── migration.rs        # store.json 版本迁移
│   ├── usage/
│   │   ├── mod.rs              # Usage trait + 缓存
│   │   ├── codex.rs            # Codex 用量获取
│   │   ├── claude.rs
│   │   └── gemini.rs
│   ├── daemon/
│   │   ├── mod.rs              # 自动切换 daemon
│   │   └── install.rs          # launchd/systemd 安装
│   └── crypto.rs               # export/import 加密
└── tests/
    ├── integration/
    └── fixtures/
```

### 依赖

| crate | 用途 |
|-------|------|
| `clap` | CLI 框架（derive 模式） |
| `serde` + `serde_json` | 序列化 |
| `chrono` | 时间处理 |
| `fslock` | 文件锁 |
| `inquire` | 交互式选择器 |
| `age` | 加密（export/import） |
| `directories` | 跨平台路径 |

---

## 使用示例

```bash
# 初次设置：保存当前已登录的 Codex 账号
$ agentsw codex add personal
Saved current Codex auth as "personal"

# 登录公司账号并保存
$ agentsw codex login work
Opening Codex login flow...
Login successful. Saved as "work"

# 切换
$ agentsw codex use personal
Switched Codex to "personal" (was: work)

# 查看所有 agent 状态
$ agentsw status
AGENT     ACTIVE      USAGE (5h)   USAGE (weekly)
codex     personal    62%          34%
claude    work        --           45%
gemini    personal    --           12%

# 设置 profile 一键切换
$ agentsw profile add office --codex=work --claude=work --gemini=work
$ agentsw profile add home --codex=personal --claude=personal --gemini=personal
$ agentsw profile use office
Switched codex → work, claude → work, gemini → work

# 启用自动切换
$ agentsw daemon install
$ agentsw auto enable
Daemon installed and started.

# 诊断
$ agentsw doctor
[ok] Codex: ~/.codex/auth.json exists, 2 accounts saved
[ok] Claude: ~/.claude/ exists, 2 accounts saved
[warn] Gemini: ~/.gemini/oauth_creds.json not found — run `agentsw gemini login`
```

---

## 参考

- [openai/codex#4432](https://github.com/openai/codex/issues/4432) — 官方 `--auth-profile` 提案（78 赞，未合并）
- [openai/codex#3860](https://github.com/openai/codex/issues/3860) — Dynamic profile switching 提案
- [openai/codex#2818](https://github.com/openai/codex/issues/2818) — 多账号登录原始 bug 报告
- [Loongphy/codex-auth](https://github.com/Loongphy/codex-auth) — Zig 实现，功能最全但重
- [codex-profiles](https://lib.rs/crates/codex-profiles) — Rust 实现，轻量但仅 Codex
- [Codex CLI auth docs](https://docs.onlinetool.cc/codex/docs/authentication.html)
- [Claude Code settings](https://docs.claude.com/en/docs/claude-code/settings)
- [Gemini CLI config](https://gemini-cli-docs.pages.dev/cli/configuration)
