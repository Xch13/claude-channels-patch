# claude-channels-patch

English version: [README.en.md](./README.en.md)

> 免责声明：本项目仅供学习和研究使用。
> 请勿将其用于你不拥有或未获授权分析的软件或服务。

这是一个针对 **Claude Code** 的二进制补丁项目，用来在无需 `claude.ai` OAuth 认证的情况下启用 `--channels` 功能。

## 项目简介

Claude Code 的 `--channels` 参数允许 MCP 服务器向当前会话推送实时消息。例如，Telegram 机器人插件可以把聊天消息直接转发给 Claude。不过，官方二进制默认会经过多层限制检查，导致 API key 用户或第三方代理用户通常无法直接使用这一能力。

当前版本的脚本会优先尝试**整体 decision-function 补丁**：保留前面的 MCP capability check，并直接让后续流程返回 `register`。如果无法安全定位该函数，再回退到原来的**等长字节补丁**策略。

## 支持版本

- 仅在 **Linux** 环境下完成过实际验证
- 已在 **2.1.81**、**2.1.83**、**2.1.104** 上完成适配/验证
- 当前 README 重点说明的是 **2.1.104** 这一轮更新后的补丁逻辑
- 仍然坚持使用**稳定字符串锚点**（属性名、返回值、字符串字面量），不依赖混淆变量名
- 脚本支持自动检测官方安装方式对应的目标，但默认更推荐你**手动指定实际要修补的文件路径**
- 支持 `2.1.85` 这类带点版本号的独立二进制文件名；对应备份会写成同目录下的 `2.1.85.bak`
- 如果未找到预期代码模式，补丁会拒绝执行

## 这次更新包含什么

本次仓库更新主要补充了对 **Claude Code 2.1.104** 的兼容处理，并同步整理了说明文档。重点包括：

- 优先使用语义更完整的 **decision-function patch**
- 保留 capability check，只去掉阻止 channels 注册的业务限制
- 无法安全定位时，自动回退到 legacy 等长字节替换方案
- 同步处理较新构建里的 **Bun runtime fallback**，把 `// @bun @bytecode` 改成 `// @bun @source__`，确保运行时使用已修改过的源码副本
- 这一次针对 2.1.104 的定位、分析、适配与说明整理，主要由 **Claude Code** 协助完成

## 它绕过了哪些限制

Claude Code 的 channels 能力通常受三层检查限制：

| 限制项 | 检查内容 | 为什么会阻止 |
|------|---------------|---------------|
| **功能开关** | `tengu_harbor` 和 `tengu_harbor_permissions` | 默认值为 `false`；当 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` 时无法访问 |
| **OAuth** | `accessToken` 检查 | 需要登录 claude.ai，会阻止 API key 或第三方代理用户 |
| **Allowlist** | Channel allowlist ledger | 没有 GrowthBook 时，服务端批准列表为空 |

## 使用方法

### 需求

- **Python 3.10+**

### 先确认要修补哪个文件

这次要说明清楚：实际要修补的目标不是这个仓库目录本身，也不是配置文件，而是 Claude Code 安装目录里的 **JS 文件 `cli.js`**。

如果你不确定脚本自动匹配到了哪个目标，最稳妥的方式是直接手动指定你正在使用的那个 `cli.js` 路径。也就是说，虽然脚本保留了自动检测逻辑，但默认更推荐你自己把目标文件写明。

### 基本命令

```bash
# 只检查检测结果和将采用的补丁策略，不修改文件
python patch.py --check

# 对指定 cli.js 路径应用补丁（推荐）
python patch.py --binary /path/to/cli.js

# 对指定 cli.js 路径只做检查，不写入
python patch.py --binary /path/to/cli.js --check

# 强制使用整体 decision-function 补丁策略
python patch.py --strategy decision

# 强制使用 legacy 等长字节替换策略
python patch.py --strategy legacy

# 恢复原始状态
python patch.py revert
```

### 推荐使用流程

```bash
# 1) 先确认你实际在用的 cli.js 路径
# 例如可先自己定位 Claude Code 安装目录中的 cli.js

# 2) 先只检查，不写入
python patch.py --binary /path/to/cli.js --check

# 3) 再执行实际补丁
python patch.py --binary /path/to/cli.js

# 4) 补丁完成后，用 channels 启动 Claude Code
claude --channels plugin:telegram@claude-plugins-official
```

如果你非常确定当前环境中的自动检测结果是对的，也可以直接执行 `python patch.py`。但按照目前已验证的实际使用经验，README 默认推荐的仍然是**手动指定 `cli.js` 路径**。

## 工作原理

Claude Code 的二进制是一个 Node.js SEA（Single Executable Application），其中包含两份打包后的 JS 文件。脚本支持两种补丁策略，在 `auto` 模式下会优先选择语义更完整的方案。

### 1. 整体 decision-function 补丁（默认）

脚本会定位 channel decision function，保留最前面的 `claude/channel` capability check，然后把函数体后半段改写成直接返回 `register`。这个策略更接近“保留协议层检查，去掉业务限制”的语义。

无论采用哪种补丁策略，脚本都会同步处理较新版本里的 Bun runtime fallback：把 `// @bun @bytecode` 标记改成 `// @bun @source__`，确保运行时使用已经修改过的源码副本；`--check` 输出中的 `bun bytecode fallback` 也会参与 `clean` / `patched` / `mixed` 状态判断。

如果你只想看脚本会采用哪种策略，而不实际写入文件，可以执行：

```bash
python patch.py --check
```

### 2. Legacy 回退字节补丁

如果无法安全定位 decision function，脚本会回退到原来的 6 处稳定代码模式替换，并在两份 bundle 副本上分别应用（总计 12 处修改）。

#### 2.1 功能开关默认值：`!1` -> `!0`

```javascript
// 修改前
function waH() { return l$("tengu_harbor", !1) }  // default = false

// 修改后
function waH() { return l$("tengu_harbor", !0) }  // default = true
```

`l$` 函数会从 GrowthBook（Anthropic 的远程配置）读取功能开关。当设置 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` 时，GrowthBook 无法访问，`l$` 会返回默认值。把默认值从 `false` 改为 `true` 后，该功能就会被启用。

#### 2.2 权限功能开关默认值：`!1` -> `!0`

```javascript
// 修改前
return l$("tengu_harbor_permissions", !1)  // default = false

// 修改后
return l$("tengu_harbor_permissions", !0)  // default = true
```

较新的 Claude Code 构建还会读取 `tengu_harbor_permissions`。脚本会和 `tengu_harbor` 一起把它的默认值改为 `true`，避免只开启主 channels 开关、却遗漏权限相关分支。

#### 2.3 OAuth 限制：`if(!` -> `if( `

```javascript
// 修改前：位于 channel 注册逻辑中
if (!SL()?.accessToken)
  return { action: "skip", kind: "auth", ... };

// 修改后
if ( SL()?.accessToken)
  return { action: "skip", kind: "auth", ... };
```

`SL()?.accessToken` 读取 claude.ai 的 OAuth token。API key 用户没有这个 token，因此它会返回 `undefined`。移除 `!` 后，条件变为 `if(undefined)`，结果为假，因此 skip 分支不会执行。

#### 2.4 Allowlist 检查（插件）：`&&!` -> `&& `

```javascript
// 修改前
if (!D.dev && !KaH().some((L) => L.plugin === D.name && L.marketplace === D.marketplace))
  return { action: "skip", kind: "allowlist", ... };

// 修改后
if (!D.dev &&  KaH().some(...))
  return { action: "skip", kind: "allowlist", ... };
```

移除 allowlist 查询前的 `!` 后，判断条件被反转：现在只有插件已经在 allowlist 中时才会跳过，从而允许不在 allowlist 中的插件通过。

#### 2.5 Allowlist 检查（服务端）：`if(!` -> `if( `

```javascript
// 修改前
else if (!D.dev) return { action: "skip", kind: "allowlist", ... };

// 修改后
else if ( D.dev) return { action: "skip", kind: "allowlist", ... };
```

对于生产插件，`D.dev` 为 `undefined`，因此 `if( D.dev)` 始终为假，skip 不会执行。

#### 2.6 noAuth 状态：`noAuth:!` -> `noAuth:+`

```javascript
// 修改前
noAuth: !SL()?.accessToken

// 修改后
noAuth: +SL()?.accessToken
```

### 为什么是两份副本？

二进制内部嵌入了两份 JS bundle（主线程和 worker）。每个补丁都会应用到两个偏移位置，以保持一致性。

## Legacy 补丁摘要

| # | 锚点 | 字节修改 | 目的 |
|---|--------|-------------|---------|
| 1 | `tengu_harbor",!1)}` | `1` -> `0` | 功能开关默认值 |
| 2 | `tengu_harbor_permissions",!1)}` | `1` -> `0` | 权限功能开关默认值 |
| 3 | `?.accessToken)return{action:"skip",kind:"auth"` | `!` -> ` ` | 绕过 OAuth |
| 4 | `.marketplace))return{action:"skip",kind:"allowlist"` | `!` -> ` ` | 绕过插件 allowlist |
| 5 | `)return{action:"skip",kind:"allowlist",reason:\`server` | `!` -> ` ` | 绕过服务端 allowlist |
| 6 | `noAuth:!` | `!` -> `+` | UI 的 noAuth 状态 |

## 安全性

- **备份优先**：修改前会将原始二进制保存为 `*.bak`
- **模式匹配**：动态定位目标，不依赖硬编码偏移，也不会静默损坏文件
- **原子写入**：使用临时文件和 `os.replace()`，避免破坏正在运行的二进制
- **可恢复**：`python patch.py revert` 可以随时恢复所有二进制

## 不同版本如何继续适配

如果后续 Claude Code 版本再次变化，这个仓库里的现成规则不一定能直接命中。但目前这套思路本身是可以继续复用的：围绕稳定字符串锚点、局部定位、字节校验和小范围等长修改，继续分析新的 `cli.js`。

这类版本适配工作同样可以继续借助 **Claude Code** 完成，例如让它协助阅读 bundle、比对关键 gate、调整锚点、补充校验逻辑，再由你自己验证实际运行效果。

## 致谢

本仓库是在他人公开项目基础上继续整理、适配和补充说明而来，相关思路与早期工作来自上游仓库作者及社区讨论。

如果你正在维护自己的分支，建议在 README 或仓库说明中保留对原始项目/原作者的感谢与引用。

## 友情链接

- [linux.do](https://linux.do/)

## 许可证

MIT
