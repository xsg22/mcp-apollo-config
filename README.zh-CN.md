# mcp-apollo-config（中文）

基于 **Apollo Portal 账号密码登录** 的 MCP 插件，底层使用 **FastMCP** 实现。

PyPI 包名：`mcp-apollo-config`

## 安装

```bash
pip install mcp-apollo-config
```

本地开发安装：

```bash
pip install -e .
```

## 鉴权方式

插件流程：

1. 调用 `POST /signin` 登录
2. 获取 `SESSION` Cookie
3. 使用管理接口 `/apps/{appId}/envs/{env}/...`

不依赖 OpenAPI token。

## 制度模式

- `readonly`（默认）：仅查询
- `editable`：查询 + 编辑（需要 `--operator`）

## MCP 配置方式

在 MCP 客户端中通过 `command` + `args` 配置：

```json
{
  "mcpServers": {
    "apollo": {
      "command": "mcp-apollo-config",
      "args": [
        "--portal-url", "http://apollo-portal.example.com",
        "--username", "your.username",
        "--password", "your.password",
        "--governance-mode", "readonly",
        "--default-app-id", "your-app-id",
        "--default-env", "DEV",
        "--default-cluster", "default",
        "--default-namespace", "application"
      ]
    }
  }
}
```

## 完整参数说明

必填：

- `--portal-url` 或 `APOLLO_PORTAL_URL`
- `--username` 或 `APOLLO_USERNAME`
- `--password` 或 `APOLLO_PASSWORD`

可选：

- `--login-submit` 或 `APOLLO_LOGIN_SUBMIT`
- `--governance-mode` 或 `APOLLO_GOVERNANCE_MODE`：`readonly|editable`
- `--operator` 或 `APOLLO_OPERATOR`（editable 模式必填）
- `--default-app-id` 或 `APOLLO_DEFAULT_APP_ID`
- `--default-env` 或 `APOLLO_DEFAULT_ENV`（例如 `DEV`、`TEST`）
- `--default-cluster` 或 `APOLLO_DEFAULT_CLUSTER`（默认：`default`）
- `--default-namespace` 或 `APOLLO_DEFAULT_NAMESPACE`
- `--timeout-ms` 或 `APOLLO_TIMEOUT_MS`（默认：`10000`）
- `--log-level` 或 `MCP_APOLLO_LOG_LEVEL`：`DEBUG|INFO|WARN|ERROR`（默认：`WARN`）
- `--debug-http` 或 `MCP_APOLLO_DEBUG_HTTP=true`


## Tools

- `apollo_get_namespace_configs`：按 app/env/cluster/namespace 查询全部配置项，支持 `pageSize`、`maxItems` 分页/截断控制。
- `apollo_get_key`：按 app/env/cluster/namespace 查询单个 key 的配置值。
- `apollo_edit_key`（仅 editable 模式）：创建或更新某个 key，并返回更新后的 item。

## 测试用例

项目提供本地 mock 测试，不依赖真实网络和账号。

```bash
python -m unittest discover -s tests -p "test_*.py"
```

覆盖内容：

- readonly / editable 下的 `tools/list`
- `apollo_get_key`
- `apollo_get_namespace_configs`
- `apollo_edit_key`
- 登录会话与 Cookie 链路

## 注意事项

- 管理接口路径包含 `/envs/{env}`，必须提供环境（默认值或工具参数）。
- 编辑后通常还需要 Apollo Release 才会对业务生效。
- 生产环境不建议长期开启 `DEBUG` 日志。
