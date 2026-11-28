# Context7

Context7 让 Agent 按库名和版本查询开发文档与代码示例。适合在升级依赖或核对 API 用法时使用。[官方仓库](https://github.com/upstash/context7)

## 连接

支持远程 HTTP MCP 的客户端可连接 `https://mcp.context7.com/mcp`。下面以 Codex CLI 为例。先在启动 Codex 的环境中设置 `CONTEXT7_API_KEY`，再执行注册命令。需要更高的请求额度时，可从 [Context7 控制台](https://context7.com/dashboard) 获取密钥。

```sh
codex mcp add context7 --url https://mcp.context7.com/mcp --bearer-token-env-var CONTEXT7_API_KEY
```

匿名使用时可省略 `--bearer-token-env-var CONTEXT7_API_KEY` 和设置环境变量的步骤。Claude Code、Cursor 等客户端的配置方式见[官方客户端指南](https://context7.com/docs/resources/all-clients)。

## 验证

打开新的 Agent 会话，提问「用 Context7 查一下 Python Requests 如何给 GET 请求设置超时」。查看工具调用记录，应能看到 `resolve-library-id` 找到库 ID，随后 `query-docs` 返回含 `timeout` 参数的文档示例。
