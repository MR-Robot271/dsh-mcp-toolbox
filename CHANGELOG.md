# 更新日志

插件版本（`package.json` 的 `version`）与本插件桥接的运行时版本（`@toolbox-sdk/server`）相互独立：前者随本仓库发布递增，后者在 `cordis.patch.yml` 中固定。

## 0.2.1

- 修复 Windows 上服务端无法启动：桌面端 Host 是 Electron，`process.execPath` 指向应用可执行文件而不是 `node.exe`，旧写法拼出的 `...\node_modules\npm\bin\npx-cli.js` 并不存在。Windows 改经 `cmd.exe /d /s /c` 启动，`npx` 由 PATH 解析。
- 修复 `cmd.exe` 参数解析：`/c` 之后不能放在一整串含空格或引号的参数里——cmd 会自行重新解析该行，不理解 Node 的参数转义，子进程会立即退出并让客户端报 `SdkError: Connection closed`。现在按空格分隔逐项传参，同时把配置目录以 `.` 传入、由 `cwd` 指向该目录，保证所有参数都不含空格（用户目录带空格也不受影响）。
- 新增工具配置目录：`cwd` + `--config-folder .` 固定到 `<dsh home>/toolbox`（默认 `~/.dsh/toolbox`）。此前不传配置，服务端会因找不到 `tools.yaml`（`unable to read config file`）立即退出；现在目录内所有 `*.yaml` / `*.yml` 会被合并，可以一个数据库一个文件。
- README（简体中文 / English）补充配置目录、`${ENV_NAME}` 凭证替换与热加载说明。

## 0.2.0

- 运行时升级：`@toolbox-sdk/server` 1.12.0 → **1.19.0**（覆盖上游 v1.13.0 – v1.19.0）
- 上游相关改进：stdio 读通道在客户端仍可发送时不再提前关闭（v1.19.0）、MCP Apps UI / 动态 UI 资源支持（v1.15.0、v1.16.0）、skills over MCP 扩展（v1.16.0）、`--defer-source-connect` 首次使用时再连接数据源（v1.13.0）
- 新增数据源与工具改进：Bigtable 预置配置、Spanner Omni、Looker 控制面板/LookML 工具、PostgreSQL 18 与更多 Postgres/MSSQL 预置工具等
- 同步 README（简体中文 / English）中的运行时版本、安装示例与配置表

## 0.1.0

- 首个版本：通过 `@deepseek-ai/dsh-mcp-client` 以 stdio 桥接 `@toolbox-sdk/server@1.12.0`，暴露 `mcp__toolbox__*` 工具
- 跨平台 npx 解析（Windows 走 Node + npm 的 `npx-cli.js`，其余平台直接用 `npx`）
- `failOnStartupError: false` 与自动重连（500 ms 起、30 s 封顶、最多 10 次）
