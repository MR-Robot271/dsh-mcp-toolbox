# dsh-mcp-toolbox

[简体中文](README.md) | English

DSH bundle that bridges [Google MCP Toolbox for Databases](https://github.com/googleapis/mcp-toolbox) (official npm package `@toolbox-sdk/server`) into DSH as native MCP tools. After installation every `mcp__toolbox__*` tool (database connections and queries) becomes directly available.

## Runtime

- `@toolbox-sdk/server@1.19.0` (fetched on demand via `npx -y`, ships the platform binary)
- MCP namespace: `mcp__toolbox__*`
- Transport: stdio (bridged by `@deepseek-ai/dsh-mcp-client`)
- Tool configuration: every `*.yaml` / `*.yml` under `<dsh home>/toolbox/`, by default `~/.dsh/toolbox/`

## Install

```bash
dsh plugin --profile web add github:MR-Robot271/dsh-mcp-toolbox
```

Pin a release:

```bash
dsh plugin --profile web add github:MR-Robot271/dsh-mcp-toolbox#0.2.1
```

Local development:

```bash
dsh plugin --profile web add link:/path/to/dsh-mcp-toolbox
```

Restart the DSH Web host after installation. The first start downloads the platform binary via npx (~300 MB), cached afterwards.

## Configure your databases

Toolbox needs at least one tool configuration to start. The bundle merges every YAML in the configuration folder, so one file per database works:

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

Notes:

- An empty folder makes Toolbox exit with `no YAML files found`, so no `mcp__toolbox__*` tools appear; dropping a file in reconnects automatically, no restart needed.
- Reference credentials as `${ENV_NAME}` from the host environment instead of hardcoding them.
- Which source types exist is decided by the Toolbox runtime itself (PostgreSQL, MySQL, BigQuery, SQLite, Spanner, AlloyDB, Cloud SQL, MSSQL, Snowflake, Looker, and more); see the [official configuration docs](https://github.com/googleapis/mcp-toolbox/tree/main/docs/en/documentation/configuration).
- Saving a file is enough: Toolbox reloads configuration by default (`--disable-reload` turns that off).

## Remove

```bash
dsh plugin --profile web remove dsh-mcp-toolbox
```

The runtime in the npx cache can be cleared with `npm cache clean --force` (or by deleting the npx cache directory).

## Configuration

`cordis.patch.yml` registers a single cordis entry:

| Field | Value |
|---|---|
| id | `mcp-toolbox` |
| serverName | `toolbox` |
| transport | `stdio` |
| command | `npx` (Windows: through `cmd.exe`, because the Electron host's `process.execPath` is not Node) |
| args | `["-y", "@toolbox-sdk/server@1.19.0", "--stdio", "--config-folder", "."]` (Windows: `["/d", "/s", "/c", "npx", "-y", …]`) |
| cwd | `<dsh home>/toolbox` (the config folder) |
| failOnStartupError | `false` (a missing npx, a failed download, or an empty config folder never blocks Host boot) |

Database connections and tool definitions stay entirely under Toolbox's own `tools.yaml` mechanism; DSH only provides the stdio bridge.
