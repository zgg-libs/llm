# llm 设计说明

面向维护者的内部文档：这个库为什么这样分层、适配器协议长什么样、新增一家厂商要改哪里。
使用方式见 [README](README.md)。

## 1. 设计目标

1. **一套调用方式覆盖所有厂商**：业务代码只认识 `Client` / `Chat` / `Stream`，换模型不改业务。
2. **符合 ZGG 的书写习惯**：纯 `.zgg` 实现、无 Go 插件；选项用普通对象、结果用普通对象；
   失败用 `assert`，兜底用 `try/catch` 或 `?? {}`；`if isMain` 提供自演示。
3. **协议差异收敛到适配器**：`providers/` 之外不出现任何厂商特有的字段名。
4. **可发布的库而不是示例集合**：有 LICENSE、README、可离线运行的测试、明确的版本号。

## 2. 为什么是纯 ZGG + 适配器

ZGG 自带 `@http`、`@json`、`@file`、`@concurrent`，实现一个 LLM 客户端所需的能力已经齐了：

| 需要的能力 | 用到的内置模块 |
|---|---|
| 发请求、读流式响应 | `@http.Request` / `Response.chunk` |
| 组 JSON、解 JSON | `@json` |
| 读图片转 base64 | `@file` + `Bytes.base64()` |
| 批量并发 | `@concurrent.Limiter` |
| 重试退避 | `@time.sleep` |

所以不需要 Go 插件，`zgg add llm` 之后在任何有 ZGG 解释器的机器上都能跑，也能直接改源码热更新。

厂商协议只分三族，因此只需要三个适配器：

```text
OpenAI Chat Completions  ── OpenAI / DeepSeek / Kimi / 智谱 / 通义 / 豆包 /
                             SiliconFlow / OpenRouter / Ollama / vLLM / 网关
Anthropic Messages       ── Claude
Gemini generateContent   ── Gemini
```

## 3. 分层

```text
index.zgg          对外 API：类、一次性函数、注册表
  ├── client.zgg   参数归一化、HTTP、重试、SSE 消费、结果拼装
  │     ├── presets.zgg      厂商预设（纯数据）
  │     └── providers/*.zgg  协议适配器（纯函数 + 闭包）
  ├── agent.zgg          工具循环（依赖 client 的 chat）
  ├── conversation.zgg   历史管理（依赖 client 的 chat/stream）
  ├── tools.zgg          工具声明 → JSON Schema
  ├── mcp/index.zgg      MCP 协议层：JSON-RPC、tools/resources/prompts、双代协议
  │     ├── mcp/stdio.zgg   stdio 传输
  │     └── mcp/http.zgg    Streamable HTTP 传输
  └── core.zgg           公共纯函数：消息、图片、SSE、JSON、用量、重试判定
```

依赖方向是单向的：`index → {client, agent, conversation, tools} → core`，
`providers → core`。`client` 反向依赖 `providers` 的工厂函数，`providers` 不 import `client`，
避免循环。

## 4. 适配器协议

`providers/xxx.zgg` 导出 `newAdapter(spec)`，`spec` 是客户端构造时解析好的配置：

```zgg
{
    name, adapter, baseUrl, model, apiKey,
    headers, options, preset,     // preset 是原始预设对象
}
```

返回一个对象，方法都是闭包（已捕获 `spec`）：

| 方法 | 签名 | 职责 |
|---|---|---|
| `chatRequest` | `(req, stream) -> {url, headers, body, model}` | 把统一请求编码成厂商请求 |
| `chatParse` | `(text) -> result` | 解析非流式响应 |
| `newStreamState` | `() -> state` | 流式累积状态（文本、工具参数片段、usage） |
| `streamEvent` | `(state, ev, params) -> 'done'?` | 消费一个 SSE 事件，可调 `onDelta`/`onReasoning` |
| `streamResult` | `(state) -> result` | 收尾成统一结果 |
| `embedRequest` | `(req) -> {url, headers, body, model}` | 向量请求 |
| `embedParse` | `(text) -> {vectors, usage, model, raw}` | 向量响应 |

统一的请求对象 `req`：

```zgg
{
    model, system, messages,          // messages 已归一化，role 只有 user/assistant/tool
    temperature, topP, maxTokens, stop,
    tools, toolChoice, json, seed, extra,
}
```

统一的结果对象：

```zgg
{text, reasoning, toolCalls, finishReason, usage, model, raw}
```

`client` 负责在结果上补 `provider` / `latencyMs`，业务代码只依赖这个结构。

## 5. 消息归一化

`core.normalizeMessages(input, params)` 是整个库的"入口漏斗"：

- `'你好'` → 一条 user 消息
- 消息数组 → 逐条规范化；`system` 角色被抽出为独立字符串
- 对象 → 取 `messages` / `prompt` / `content`，支持 `system` 字段

规范化后的消息只有三种角色：`user` / `assistant` / `tool`。
工具调用统一为 `{id, name, arguments, rawArguments}`，
工具结果统一为 `{role: 'tool', toolCallId, name, content: 字符串}`。

各适配器再做二次转换：

| 统一形态 | OpenAI | Anthropic | Gemini |
|---|---|---|---|
| system 字符串 | 消息数组第一条 | 顶层 `system` | `systemInstruction` |
| assistant + toolCalls | `tool_calls` | `tool_use` 内容块 | `functionCall` part |
| tool 消息 | `role: 'tool'` | `tool_result` 块，连续结果合并为一条 user | `functionResponse` part，连续结果合并为一个 turn |

多模态统一成 `{type: 'text'}` / `{type: 'image', url}` / `{type: 'image', mime, base64}`，
由 `llm.image()` 负责把本地路径读成 base64、把 http(s) 地址标成 URL。

## 6. 流式处理

所有厂商的流式都是 SSE，但事件格式不同，所以拆成两层：

1. `core.readSse`：字节级切分 SSE，回调 `{event, data}`。
2. 适配器的 `streamEvent`：解释 `data` / `event`，累积文本、思考内容、工具参数片段、usage。

**UTF-8 坑**：`@http.Response.chunk` 返回的字节可能把一个汉字切成两半，而 ZGG 的 `Str` 内部是
`[]rune`，直接 `str(bytes)` 会把残缺字节变成 `U+FFFD`。所以 `readSse` 先把每块字节转成十六进制
（ASCII 无损）拼接，凑满一个完整事件后再 `Bytes.fromHex` 解码。测试里 `跨 chunk 的中文` 覆盖了这一点。

工具调用的参数在流式里是分片的（`arguments` 字符串一段段到达），适配器按 `index` 累积
`rawArguments`，收尾时统一 `@json.decode`。

## 7. 重试与超时

`client._sendBuilt` 是所有请求的唯一出口：

- 网络层异常（连接失败、超时）→ 可重试
- `408 / 409 / 425 / 429 / 5xx` → 可重试
- 其他 4xx → 立即抛错，消息里带状态码与响应体片段

退避：`min(8000, 500 * 2^(attempt-1))` 毫秒，每次重试前回调 `params.onRetry`。
`timeout` 控制非流式与向量请求，`streamTimeout` 控制整个流式响应体读取。

错误统一走 `assert`，因此调用方可以用 `try/catch` 或 `?? {}`：

```zgg
c.ask('你好') ?? {
    log.error('模型暂时不可用')
}
```

## 8. 安全与边界

- **API Key 只从参数或环境变量读取**，不落盘、不打印；`debug` 模式只打印厂商/模型/地址。
- 请求头统一按小写合并，`params.headers` 可以覆盖预设头（包括 `Authorization`）。
- 工具结果超过 `maxToolResult`（默认 8000 字符）会截断后再回填给模型，避免撑爆上下文。
- 工具执行异常不会中断 Agent：错误文本作为工具结果交回模型，让它自行纠正。

## 9. MCP 服务

`mcp/` 把同一批 `llm.tool()`、资源、提示词暴露给外部 MCP 客户端（Claude Desktop、Cursor 等）。
分层和 LLM 调用完全对称：协议层不关心字节怎么走，传输层不关心 JSON 是什么意思。

| 文件 | 职责 |
|---|---|
| `mcp/index.zgg` | `Server` 类：JSON-RPC 分发、initialize/discover、tools/resources/prompts、结果转换 |
| `mcp/stdio.zgg` | stdin 逐行读 JSON-RPC，stdout 逐行写响应 |
| `mcp/http.zgg` | Streamable HTTP：一次 POST 一个 JSON-RPC，校验版本头，处理 202/404/405 |

### 双代协议

MCP 在 2026-07-28 改成了无状态协议，和之前的 `initialize` 握手不兼容。服务端按请求自动判断：

```text
method == 'initialize'                    -> 旧版语义
method == 'server/discover'               -> 新版语义
params._meta 带 protocolVersion           -> 新版语义
HTTP 版本头 == 2026-07-28                  -> 新版语义
其他                                       -> 旧版语义（兼容 2024-11-05 ~ 2025-11-25）
```

新版结果统一加 `resultType: "complete"` 和 `_meta["io.modelcontextprotocol/serverInfo"]`；
旧版保持 `protocolVersion` / `capabilities` / `serverInfo` 的老结构。这样同一个进程
既能被老客户端 `initialize`，也能被新客户端 `server/discover` + 无状态调用。

### stdio 的两个坑

1. ZGG 内置 `input()` 每次新建 `bufio.Scanner`，会预读并丢弃后续行，不能用于逐行协议；
   这里改用 `os.Stdin.Read` + 自己的行缓冲。
2. `os.Stdin.Read` 的 chunk 边界可能切断 UTF-8 汉字，所以和 SSE 一样先累积十六进制、
   凑满一行再 `Bytes.fromHex` 解码。

另外 stdout 是协议通道，`mcp.log` 固定写 stderr；工具里误用 `println` 会破坏协议，
这一点在 README 里单独警告。

### HTTP 校验

`mcp/http.zgg` 按 2026-07-28 的传输规范处理：

| 场景 | 响应 |
|---|---|
| 普通请求 | `200` + JSON-RPC |
| 通知 | `202` 空 body |
| `GET` / `DELETE` | `405` |
| 未知协议版本 | `400` + `-32022 UnsupportedProtocolVersionError` |
| 版本头与 `_meta` 不一致 | `400` + `-32020 HeaderMismatch` |
| 新版未知方法 | `404` + `-32601` |

`strictHeaders: true` 时额外强制 `Mcp-Method` 头与请求体 `method` 一致。
没实现 `subscriptions/listen`、MRTR、sampling/elicitation 与旧版 HTTP+SSE 传输，
这些在 README 的「安全与边界」里写明。

### 结果转换

工具/资源/prompt 的返回值统一在 `mcp/index.zgg` 的 `toolResult` / `resourceContents` /
`promptMessages` 里转成 MCP 内容块，业务代码只写普通 ZGG 值。`llm.mcp.image()` 负责把
本地图片或 http 图片转成 MCP 的 base64 image 块。

## 10. 如何新增一家厂商

1. 若它兼容 OpenAI Chat Completions：只在 `presets.zgg` 里加一条预设
   （`adapter: 'openai'`、`baseUrl`、`model`、`envKeys`），无需改代码。
2. 若协议不同：
   - 新建 `providers/xxx.zgg`，实现第 4 节的 7 个方法，参照 `anthropic.zgg` 与 `gemini.zgg`。
   - 若流式事件需要事件名，用 `ev.event`；若思考内容字段不同，在 `streamEvent` 里映射。
   - 在 `presets.zgg` 加预设，`adapter: 'xxx'`。
   - 在 `client.zgg` 的 `adapters` 表里注册工厂函数。
3. 在 `tests/test_mock.zgg` 里加一个假路由和一组断言，跑 `zgg tests/test_mock.zgg`。

## 11. 版本与演进

- 当前 `0.2.0`，对外 API 以 `index.zgg` 的导出为准。
- 适配器协议是内部接口，允许在不破坏 `Client` 的前提下调整。
- 厂商默认模型名会过时，改动 `presets.zgg` 即可，不需要发版说明。
