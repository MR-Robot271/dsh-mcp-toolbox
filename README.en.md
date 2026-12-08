# dsh-mcp-toolbox

[简体中文](README.md) | English

DSH bundle that bridges [Google MCP Toolbox for Databases](https://github.com/googleapis/mcp-toolbox) (official npm package `@toolbox-sdk/server`) into DSH as native MCP tools. After installation every `mcp__toolbox__*` tool (database connections and queries) becomes directly available.

## Runtime

- `@toolbox-sdk/server@1.19.0` (fetched on demand via `npx -y`, ships the platform binary)
- MCP namespace: `mcp__toolbox__*`
- Transport: stdio (bridged by `@deepseek-ai/dsh-mcp-client`)

## Install

```bash
dsh plugin --profile web add github:MR-Robot271/dsh-mcp-toolbox
```

Pin a release:

```bash
dsh plugin --profile web add github:MR-Robot271/dsh-mcp-toolbox#0.2.0
```

Local development:

```bash
dsh plugin --profile web add link:/path/to/dsh-mcp-toolbox
```

Restart the DSH Web host after installation. The first start downloads the platform binary via npx (~300 MB), cached afterwards.

## Remove

```bash
dsh plugin --profile web remove dsh-mcp-toolbox
```

## Configuration

`cordis.patch.yml` registers a single cordis entry:

| Field | Value |
|---|---|
| id | `mcp-toolbox` |
| serverName | `toolbox` |
| transport | `stdio` |
| command | `npx` (Windows: Node + npm's npx-cli.js) |
| args | `["-y", "@toolbox-sdk/server@1.19.0", "--stdio"]` |
| failOnStartupError | `false` (a missing npx/binary never blocks Host boot) |

Database connection configuration (connection strings, auth) is managed by Toolbox's own config mechanism; DSH only provides the stdio bridge.