# dsh-mcp-toolbox

[English](README.en.md) | 简体中文

DSH 插件：把 [Google MCP Toolbox for Databases](https://github.com/googleapis/mcp-toolbox)（官方 npm 包 `@toolbox-sdk/server`）桥接为 DSH 原生 MCP 工具。安装后所有 `mcp__toolbox__*` 工具（数据库连接查询等）直接可用。

## 运行时

- `@toolbox-sdk/server@1.19.0`（通过 `npx -y` 按需拉取，含平台二进制）
- MCP 命名空间：`mcp__toolbox__*`
- 连接方式：stdio（由 `@deepseek-ai/dsh-mcp-client` 桥接）
- 工具配置：`<dsh home>/toolbox/` 下的全部 `*.yaml` / `*.yml`，默认即 `~/.dsh/toolbox/`

## 安装

```bash
dsh plugin --profile web add github:MR-Robot271/dsh-mcp-toolbox
```

固定版本安装：

```bash
dsh plugin --profile web add github:MR-Robot271/dsh-mcp-toolbox#0.2.1
```

本地开发：

```bash
dsh plugin --profile web add link:/path/to/dsh-mcp-toolbox
```

安装后重启 DSH Web 宿主生效。首次启动会经 npx 下载平台二进制（约 300 MB），之后走 npx 缓存。

## 配置数据库

Toolbox 必须至少有一份工具配置才能启动。插件会把配置目录里的 YAML 全部合并，所以可以一个数据库一个文件、互不干扰：

```bash
mkdir -p ~/.dsh/toolbox
cat > ~/.dsh/toolbox/tools.yaml <<'YAML'
kind: source
name: my-pg-source
type: postgres
host: 127.0.0.1
port: 5432
database: toolbox_db
user: ${PG_USER}
password: ${PG_PASSWORD}
---
kind: tool
name: list-tables
type: postgres-sql
source: my-pg-source
description: List user tables.
statement: SELECT table_schema, table_name FROM information_schema.tables;
YAML
```

要点：

- 目录为空时 Toolbox 以 `no YAML files found` 退出，`mcp__toolbox__*` 工具不会出现；补上文件后客户端会自动重连，无需重启。
- 凭证用 `${ENV_NAME}` 引用宿主环境变量，不要把口令写进配置文件。
- 可用的源类型由图中的 Toolbox 运行时决定（PostgreSQL、MySQL、BigQuery、SQLite、Spanner、AlloyDB、Cloud SQL、MSSQL、Snowflake、Looker 等），写法见[官方配置文档](https://github.com/googleapis/mcp-toolbox/tree/main/docs/en/documentation/configuration)。
- 保存即生效：Toolbox 默认热加载配置文件（`--disable-reload` 可关闭）。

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
| command | `npx`（Windows 经 `cmd.exe`，Host 为 Electron 时 `process.execPath` 不是 Node） |
| args | `["-y", "@toolbox-sdk/server@1.19.0", "--stdio", "--config-folder", "."]`（Windows 为 `["/d", "/s", "/c", "npx", "-y", …]`） |
| cwd | `<dsh home>/toolbox`（配置目录） |
| failOnStartupError | `false`（npx/下载失败或配置目录为空都不阻断 Host 启动） |

数据库连接与工具定义完全由 Toolbox 自己的 `tools.yaml` 配置机制管理，DSH 侧只做 stdio 桥接。
