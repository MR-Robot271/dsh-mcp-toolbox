# dsh-mcp-toolbox

[English](README.en.md) | 简体中文

DSH 插件：把 [Google MCP Toolbox for Databases](https://github.com/googleapis/mcp-toolbox)（官方 npm 包 `@toolbox-sdk/server`）桥接为 DSH 原生 MCP 工具。安装后所有 `mcp__toolbox__*` 工具（数据库连接查询等）直接可用。

## 运行时

- `@toolbox-sdk/server@1.19.0`（通过 `npx -y` 按需拉取，含平台二进制）
- MCP 命名空间：`mcp__toolbox__*`
- 连接方式：stdio（由 `@deepseek-ai/dsh-mcp-client` 桥接）

## 安装

```bash
dsh plugin --profile web add github:MR-Robot271/dsh-mcp-toolbox
```

固定版本安装：

```bash
dsh plugin --profile web add github:MR-Robot271/dsh-mcp-toolbox#0.2.0
```

本地开发：

```bash
dsh plugin --profile web add link:/path/to/dsh-mcp-toolbox
```

安装后重启 DSH Web 宿主生效。首次启动会经 npx 下载平台二进制（约 300 MB），之后走 npx 缓存。

## 卸载

```bash
dsh plugin --profile web remove dsh-mcp-toolbox
```

npx 缓存中的运行时如需彻底清除：`npm cache clean --force`（或删除 npx 缓存目录）。

## 配置

`cordis.patch.yml` 注册单个 cordis entry：

| 字段 | 值 |
|---|---|
| id | `mcp-toolbox` |
| serverName | `toolbox` |
| transport | `stdio` |
| command | `npx`（Windows 用 Node + npm 的 npx-cli.js） |
| args | `["-y", "@toolbox-sdk/server@1.19.0", "--stdio"]` |
| failOnStartupError | `false`（npx/下载失败不阻断 Host 启动） |

数据库连接配置（连接串、认证）由 Toolbox 自身的配置机制管理，DSH 侧只做 stdio 桥接。