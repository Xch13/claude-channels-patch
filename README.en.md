# claude-channels-patch

> Disclaimer: This project is provided for learning and research purposes only.
> Do not use it on software or services you do not own or do not have permission to analyze.

Chinese primary README: [README.md](./README.md)

This repository contains a binary patch for **Claude Code** that enables the `--channels` feature without requiring claude.ai OAuth authentication.

## Overview

Claude Code's `--channels` flag allows MCP servers to push real-time messages into the current session. For example, a Telegram bot plugin can forward chat messages directly to Claude. In the stock binary, that path is usually blocked for API-key users or third-party proxy users by several gates.

The current script first tries a **whole decision-function patch**: it preserves the MCP capability check and forces the later decision path to return `register`. If that function cannot be located safely, it falls back to the original **equal-length byte patch** strategy.

## Supported versions

- Verified in practice only on **Linux** so far
- Adapted / verified against **2.1.81**, **2.1.83**, and **2.1.104**
- This README refresh is primarily documenting the latest **2.1.104** patch update
- Uses **stable string anchors** (property names, return values, string literals), not minified variable names
- The script can auto-detect official install targets, but the recommended default is to **manually specify the exact file you want to patch**
- Supports standalone version-suffixed binary names such as `2.1.85`; backups are written alongside as `2.1.85.bak`
- The patch refuses to apply if the expected patterns are not found

## What's new in this update

This refresh mainly adds compatibility work for **Claude Code 2.1.104** and reorganizes the project documentation. Highlights:

- Prefer the more semantic **decision-function patch** first
- Keep the capability check, remove the business gates that block channel registration
- Automatically fall back to the legacy equal-length byte patch when the function cannot be located safely
- Patch the newer **Bun runtime fallback** too by flipping `// @bun @bytecode` to `// @bun @source__`, so runtime execution uses the patched source copy
- The locating, analysis, adaptation, and documentation refresh for this 2.1.104 update were completed with substantial assistance from **Claude Code**

## What it bypasses

Claude Code's channels flow is typically gated by three checks:

| Gate | What it checks | Why it blocks |
|------|---------------|---------------|
| **Feature flags** | `tengu_harbor` and `tengu_harbor_permissions` | Default to `false`; unreachable when `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` |
| **OAuth** | `accessToken` check | Requires claude.ai login; blocks API key / third-party proxy users |
| **Allowlist** | Channel allowlist ledger | Server-side approved list is empty without GrowthBook |

## Usage

### Requirements

- **Python 3.10+**

### Which file should you patch?

This needs to be stated clearly: the actual patch target is not this repository directory and not a config file. The file you need to patch is the **`cli.js` JavaScript file** inside your Claude Code installation.

If you are not sure what the script auto-detected, the safest workflow is to manually pass the exact `cli.js` path you are actually using. In other words, the auto-detection logic is still there, but the recommended default is to specify the target file yourself.

### Basic commands

```bash
# Check detected targets and chosen patch strategy without modifying files
python patch.py --check

# Apply to a specific cli.js path (recommended)
python patch.py --binary /path/to/cli.js

# Check a specific cli.js path without writing changes
python patch.py --binary /path/to/cli.js --check

# Force the whole decision-function strategy
python patch.py --strategy decision

# Force the legacy byte-edit fallback
python patch.py --strategy legacy

# Revert to original
python patch.py revert
```

### Recommended flow

```bash
# 1) First identify the cli.js path you are actually using
# For example, locate cli.js inside your Claude Code installation

# 2) Inspect only, without writing
python patch.py --binary /path/to/cli.js --check

# 3) Apply the patch
python patch.py --binary /path/to/cli.js

# 4) Start Claude Code with channels enabled
claude --channels plugin:telegram@claude-plugins-official
```

If you are very sure the current environment's auto-detection result is correct, you can still run `python patch.py` directly. But based on current verified usage, this README recommends **manually specifying the `cli.js` path** by default.

## How it works

The Claude Code binary is a Node.js SEA (Single Executable Application) containing two copies of the bundled JS. The script supports two patch strategies and, in `auto` mode, prefers the more semantic one first.

### 1. Decision-function patch (default)

The script locates the channel decision function, keeps the first `claude/channel` capability check intact, and rewrites the rest of the function body so it returns `register`. Semantically, this means “keep the protocol check, remove the business gates.”

Regardless of strategy, the script also updates the Bun runtime fallback used by newer builds: it flips `// @bun @bytecode` to `// @bun @source__` so runtime execution uses the patched source copy. The `bun bytecode fallback` state is also included in `--check` classification as `clean`, `patched`, or `mixed`.

You can inspect what the script would do without writing anything:

```bash
python patch.py --check
```

### 2. Legacy fallback byte patch

If the decision function cannot be located safely, the script falls back to the original 6 stable code-pattern edits and applies them across both bundled copies.

#### 2.1 Feature flag default: `!1` -> `!0`

```javascript
// Before
function waH() { return l$("tengu_harbor", !1) }  // default = false

// After
function waH() { return l$("tengu_harbor", !0) }  // default = true
```

The `l$` function reads feature flags from GrowthBook (Anthropic's remote config). When `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` is set, GrowthBook is unreachable and `l$` returns the default value. Changing the default from `false` to `true` enables the feature.

#### 2.2 Permissions feature flag default: `!1` -> `!0`

```javascript
// Before
return l$("tengu_harbor_permissions", !1)  // default = false

// After
return l$("tengu_harbor_permissions", !0)  // default = true
```

Newer Claude Code builds also consult `tengu_harbor_permissions`. The script flips it alongside `tengu_harbor` so the main channels gate and the permission-related path do not drift apart.

#### 2.3 OAuth gate: `if(!` -> `if( `

```javascript
// Before
if (!SL()?.accessToken)
  return { action: "skip", kind: "auth", ... };

// After
if ( SL()?.accessToken)
  return { action: "skip", kind: "auth", ... };
```

`SL()?.accessToken` reads the claude.ai OAuth token. API-key users do not have one, so it evaluates to `undefined`. Removing the `!` makes the condition falsy, so the skip branch never executes.

#### 2.4 Allowlist check (plugin): `&&!` -> `&& `

```javascript
// Before
if (!D.dev && !KaH().some((L) => L.plugin === D.name && L.marketplace === D.marketplace))
  return { action: "skip", kind: "allowlist", ... };

// After
if (!D.dev &&  KaH().some(...))
  return { action: "skip", kind: "allowlist", ... };
```

Removing the `!` before the allowlist lookup inverts the condition: it now skips only plugins that are already on the allowlist, letting non-allowlisted plugins through.

#### 2.5 Allowlist check (server): `if(!` -> `if( `

```javascript
// Before
else if (!D.dev) return { action: "skip", kind: "allowlist", ... };

// After
else if ( D.dev) return { action: "skip", kind: "allowlist", ... };
```

For production plugins, `D.dev` is `undefined`, so `if( D.dev)` stays falsy and the skip does not fire.

#### 2.6 noAuth state: `noAuth:!` -> `noAuth:+`

```javascript
// Before
noAuth: !SL()?.accessToken

// After
noAuth: +SL()?.accessToken
```

### Why two copies?

The binary embeds the bundled JS twice (main thread and worker). Every patch is applied at both offsets to keep behavior consistent.

## Legacy patch summary

| # | Anchor | Byte change | Purpose |
|---|--------|-------------|---------|
| 1 | `tengu_harbor",!1)}` | `1` -> `0` | Feature flag default |
| 2 | `tengu_harbor_permissions",!1)}` | `1` -> `0` | Permissions feature flag default |
| 3 | `?.accessToken)return{action:"skip",kind:"auth"` | `!` -> ` ` | OAuth bypass |
| 4 | `.marketplace))return{action:"skip",kind:"allowlist"` | `!` -> ` ` | Plugin allowlist bypass |
| 5 | `)return{action:"skip",kind:"allowlist",reason:\`server` | `!` -> ` ` | Server allowlist bypass |
| 6 | `noAuth:!` | `!` -> `+` | UI noAuth state |

## Safety

- **Backup first**: the original binary is saved as `*.bak` before modification
- **Pattern matching**: targets are located dynamically; no hardcoded offsets, no silent corruption
- **Atomic write**: uses a temp file plus `os.replace()` to avoid corrupting a running binary
- **Revertible**: `python patch.py revert` restores binaries at any time

## Adapting future versions

If a later Claude Code release changes again, the current rules in this repository may no longer match directly. But the underlying method is still reusable: use stable string anchors, local offset discovery, byte verification, and small equal-length edits to analyze the new `cli.js`.

That adaptation work can also continue to be assisted by **Claude Code**: use it to inspect the bundle, compare the relevant gates, update anchors, and tighten verification logic, then validate the runtime behavior yourself.

## Acknowledgements

This repository continues from publicly shared upstream work and community discussion, with additional adaptation, maintenance, and documentation updates in this fork.

If you maintain your own fork, consider keeping an acknowledgement to the original project and upstream authors.

## Links

- [linux.do](https://linux.do/)

## License

MIT
