# llm —— ZGG 的统一大模型客户端

用一套参数调用各家大模型：OpenAI、DeepSeek、Kimi、智谱、通义千问、豆包、SiliconFlow、OpenRouter、Ollama、Claude、Gemini，以及任何 OpenAI 兼容网关。

纯 ZGG 实现，没有 Go 插件、没有第三方依赖，`zgg add llm` 后即可使用。

```zgg
llm := import('llm')

// 一次性调用
println(llm.ask('用一句话介绍 ZGG', {provider: 'deepseek'}))

// 客户端 + 流式 + 工具调用
c := llm.Client('deepseek', {apiKey: @sys.env('DEEPSEEK_API_KEY')})
c.stream('写一首关于秋天的短诗', {onDelta: t => printf('%s', t)})
```

## 特性

| 能力 | 说明 |
|---|---|
| 多厂商 | 11 家预设 + 任意 OpenAI 兼容端点（vLLM / one-api / LiteLLM / 自建网关） |
| 统一接口 | `chat` / `ask` / `stream` / `json` / `embed`，返回结构完全一致 |
| 流式 | SSE 全协议解析，`onDelta` / `onReasoning` / `onEvent` 回调 |
| 工具调用 | `llm.tool()` 定义函数，`llm.Agent` 自动执行多步工具循环 |
| 多轮对话 | `llm.Conversation` 自动维护历史，超长自动裁剪 |
| 结构化输出 | `c.json()` 直接得到 ZGG 对象，容忍 ```json 围栏与前后解释 |
| 多模态 | `llm.image()` 支持本地图片（base64）与图片 URL |
| 并发批量 | `llm.batch()` 按输入顺序返回，单项失败不影响整批 |
| MCP 服务 | 把 `llm.tool()` / 资源 / 提示词暴露成 stdio 或 Streamable HTTP 的 MCP 服务 |
| 健壮性 | 超时、指数退避重试、429/5xx 判定、带响应体的错误消息 |
| 可扩展 | `llm.register()` 注册新厂商预设，或直接传配置对象 |

## 安装

发布到 `github.com/zgg-libs/llm` 之后：

```bash
zgg add llm      # 写入 zggdeps.txt 并下载到 zgg_modules/llm
```

也可以本地使用：把本目录整个放到项目的 `zgg_modules/llm`，或加入 `ZGGPATH`；脚本里
`import('llm')` 会在 `zgg_modules/` 下找到 `index.zgg`。

之后在项目任意脚本里：

```zgg
llm := import('llm')
```

也可以把本目录放到 `ZGGPATH` 里，或直接 `import('./llm/index')`。离线环境不需要任何网络依赖，只在真正发请求时联网。

## 快速开始

### 1. 一次性调用

```zgg
llm := import('llm')

// provider / apiKey / model 都放在第二个参数里
println(llm.ask('你好', {
    provider: 'deepseek',
    apiKey:   @sys.env('DEEPSEEK_API_KEY'),
}))

// 想换模型就加 model
println(llm.ask('你好', {
    provider: 'deepseek',
    apiKey:   @sys.env('DEEPSEEK_API_KEY'),
    model:    'deepseek-reasoner',
}))
```

第二个参数里的 `provider`、`apiKey`、`baseUrl`、`model`、`timeout`、`retry` 用于建客户端；其余字段（`temperature`、`system`、`tools`……）作为本次生成参数。

### 2. 客户端

```zgg
c := llm.Client('deepseek', {
    apiKey:  @sys.env('DEEPSEEK_API_KEY'),
    model:   'deepseek-chat',
    timeout: '120s',
    retry:   2,
})

println(c.ask('你好'))

r := c.chat([
    {role: 'system', content: '你是一个严谨的中文助手'},
    {role: 'user',   content: '解释一下什么是 SSE'},
])
println(r.text)
println(r.usage.totalTokens, r.finishReason, r.latencyMs)
```

`Client` 是只读配置对象，可以安全地在 `@concurrent` 任务里共享。

### 3. 流式

```zgg
c := llm.Client('deepseek', {apiKey: @sys.env('DEEPSEEK_API_KEY')})

r := c.stream('讲一个程序员笑话', {
    onDelta:     t => printf('%s', t),
    onReasoning: t => printf('[思考] %s', t),     // 推理模型才有
    onEvent:     ev => log.info(ev.event),        // 原始 SSE 事件，调试用
})
println('')
println('共 ${len(r.text)} 字，耗时 ${r.latencyMs}ms')
```

`stream` 返回与 `chat` 相同的结果结构，`text` 是拼接后的完整文本。

## 支持的厂商

| 预设名 | 厂商 | 协议 | 默认模型 | 环境变量 |
|---|---|---|---|---|
| `openai` | OpenAI | OpenAI | `gpt-4o` | `OPENAI_API_KEY` |
| `deepseek` | DeepSeek（默认） | OpenAI | `deepseek-chat` | `DEEPSEEK_API_KEY` |
| `moonshot` | Moonshot Kimi | OpenAI | `moonshot-v1-8k` | `MOONSHOT_API_KEY` |
| `zhipu` | 智谱 GLM | OpenAI | `glm-4-flash` | `ZHIPU_API_KEY` |
| `qwen` | 阿里通义千问 | OpenAI | `qwen-plus` | `DASHSCOPE_API_KEY` |
| `doubao` | 火山方舟豆包 | OpenAI | `doubao-1-5-pro-32k-250115` | `ARK_API_KEY` |
| `siliconflow` | 硅基流动 | OpenAI | `Qwen/Qwen2.5-7B-Instruct` | `SILICONFLOW_API_KEY` |
| `openrouter` | OpenRouter | OpenAI | `openai/gpt-4o-mini` | `OPENROUTER_API_KEY` |
| `ollama` | Ollama 本地 | OpenAI | `qwen2.5:7b` | 无需（`requireKey: false`） |
| `anthropic` | Anthropic Claude | Anthropic Messages | `claude-sonnet-4-5` | `ANTHROPIC_API_KEY` |
| `gemini` | Google Gemini | Gemini generateContent | `gemini-2.5-flash` | `GEMINI_API_KEY` |

说明：

- 所有 `*_API_KEY` 都可以用 `LLM_API_KEY` 兜底；找不到 key 时构造客户端直接报错，不会等到发请求才失败。
- 模型名会随厂商更新，上表只是默认值，用 `model:` 覆盖即可。
- 预设表就是普通对象：`llm.providers.deepseek.baseUrl` 可读，`llm.register()` 可写。

## Client

```zgg
c := llm.Client(provider, options)
```

`provider` 可以是预设名、预设对象，或自定义配置对象：

```zgg
c1 := llm.Client('qwen', {apiKey: '...'})
c2 := llm.Client({adapter: 'openai', baseUrl: 'http://llm.corp/v1', model: 'qwen2.5'})
```

| options | 默认值 | 说明 |
|---|---|---|
| `apiKey` | 按预设读环境变量 | 没有 key 的本地服务（Ollama）可不传 |
| `baseUrl` | 预设值 | 覆盖它就能走代理/网关 |
| `model` | 预设值 | 默认模型 |
| `timeout` | `'120s'` | 非流式请求超时；数字表示秒 |
| `streamTimeout` | `'600s'` | 流式请求总时长 |
| `retry` | `2` | 失败重试次数（总尝试次数 = retry + 1） |
| `headers` | `{}` | 附加请求头，覆盖预设头 |
| `params` | `{}` | 默认生成参数，调用时可覆盖 |
| `embedModel` | 预设值 | `embed()` 用的模型 |
| `adapter` | 预设值 | `openai` / `anthropic` / `gemini` |
| `debug` | `false` | 打印构造信息与重试日志 |

| 方法 | 返回 | 说明 |
|---|---|---|
| `chat(input, params?)` | 结果对象 | 非流式对话 |
| `ask(input, params?)` | `Str` | 只要文本 |
| `stream(input, params?)` | 结果对象 | 流式对话，可注册回调 |
| `json(input, params?)` | 任意值 | 要求模型输出 JSON 并解析 |
| `embed(input, params?)` | 结果对象 | 文本向量，输入字符串或字符串数组 |
| `info()` | 对象 | `{provider, adapter, model, baseUrl, timeout, retry}` |
| `with(overrides)` | 新 Client | 派生客户端，例如 `c.with({model: 'deepseek-reasoner'})` |

### 返回结构

`chat` / `stream` 返回同一个结构：

```zgg
{
    text:         '模型回复的文本',
    reasoning:    '推理/思考内容（推理模型才有）',
    toolCalls:    [{id, name, arguments, rawArguments}],
    usage:        {promptTokens, completionTokens, totalTokens},
    finishReason: 'stop' / 'tool_calls' / 'end_turn' / 'STOP' ...,
    model:        '实际使用的模型',
    provider:     '厂商预设名',
    latencyMs:    1234,
    raw:          原始响应对象（流式时为 nil）,
}
```

`embed` 返回：

```zgg
{vectors: [[0.1, 0.2, ...], ...], usage, model, provider, raw}
```

### 生成参数

| params | 说明 |
|---|---|
| `model` | 本次调用换模型，不改客户端默认值 |
| `system` | 系统提示；也可以直接在消息数组里写 system 消息 |
| `temperature` / `topP` | 采样参数 |
| `maxTokens` | 自动映射成厂商字段：`max_tokens` / `max_output_tokens` |
| `stop` | 停止词，字符串或字符串数组 |
| `tools` | `llm.tool()` 的返回值数组，或原始工具声明 |
| `toolChoice` | `'auto'` / `'none'` / `'any'` / `{name: 'x'}` |
| `json` | `true` 或 JSON Schema 对象，要求 JSON 输出 |
| `seed` | 随机种子（厂商支持时） |
| `extra` | 直接并入请求体的逃生舱，覆盖同名字段 |
| `headers` | 本次请求的附加头 |
| `timeout` | 本次请求超时 |
| `onDelta` / `onReasoning` / `onEvent` | 流式回调 |
| `onRetry` | 每次重试前回调 `{attempt, reason, waitMs}` |

## 便捷函数

不想先建客户端时，用这些一次性函数，`options` 里同时接受客户端参数与生成参数：

| 函数 | 说明 |
|---|---|
| `llm.chat(input, options)` | 返回完整结果 |
| `llm.ask(input, options)` | 返回文本 |
| `llm.stream(input, options)` | 流式，`options.onDelta` 接增量 |
| `llm.json(input, options)` | 要求 JSON 并解析 |
| `llm.embed(input, options)` | 向量 |
| `llm.batch(inputs, options)` | 并发批量，`options.concurrency` 控制并发数 |
| `llm.register(name, conf)` | 注册自定义厂商预设 |
| `llm.names()` | 所有预设名 |
| `llm.providers` | 预设表本体（可读写） |
| `llm.image(src[, mime])` | 构造图片片段 |
| `llm.extractJson(text)` | 从任意文本里抠 JSON，失败返回 `undefined` |
| `llm.version` | 版本号 |

## 消息格式

`chat` / `ask` / `stream` / `json` 的第一个参数支持三种写法：

```zgg
c.chat('你好')                                       // 等价于一条 user 消息
c.chat([                                             // 消息数组
    {role: 'system',    content: '你是助手'},
    {role: 'user',      content: '你好'},
    {role: 'assistant', content: '你好，有什么可以帮你？'},
    {role: 'user',      content: '讲个笑话'},
])
c.chat({messages: [...], system: '你是助手'})         // 对象形态
```

- `system` 消息会被提到厂商对应的位置（Anthropic 的顶层 `system`、Gemini 的 `systemInstruction`）。
- 只想改系统提示时，用 `{system: '...'}` 参数，比手写消息数组方便。

### 多模态

```zgg
c.chat([
    {role: 'user', content: [
        '这张截图里有什么问题？',
        llm.image('./screenshot.png'),        // 本地文件，自动 base64
        llm.image('https://x.com/a.jpg'),     // 图片 URL
    ]},
])
```

- OpenAI 协议 → `image_url`（本地文件转 data URL）
- Anthropic → `image.source`（base64 或 url）
- Gemini → `inlineData`（本地文件）或 `fileData`（URL，需是 Gemini 可访问的 URI）

## 工具调用与 Agent

### 定义工具

```zgg
weather := llm.tool('getWeather', '查询城市天气', {
    city: 'string',                                       // 简写：必填字符串
    unit: {enum: ['c', 'f'], description: '单位', required: false},
}, args => {
    return {city: args.city, temp: 26, unit: args.unit ?? 'c'}
})
```

参数描述支持：

| 写法 | 含义 |
|---|---|
| `'string'` | 必填字符串；支持 `string` / `integer` / `number` / `boolean` / `array` / `object` 及 `str` / `int` 等别名 |
| `{type: 'integer', description: '...'}` | 完整描述，默认必填 |
| `{enum: ['a', 'b']}` | 省略 type 时按 string 处理 |
| `{items: 'string'}` | 数组元素类型 |
| `{required: false}` | 标记可选 |
| `{type: 'object', properties: {...}}` | 直接给完整 JSON Schema |

工具执行函数收到已解析的参数对象；返回值是字符串就原样回填，其他值会 JSON 序列化后回填。执行失败不会中断 Agent，错误信息会作为工具结果交给模型自行纠正。

### Agent

```zgg
agent := llm.Agent(c, {
    system:   '你是天气助手，需要数据时调用工具',
    tools:    [weather],
    maxSteps: 8,
    onStep:   step => println('步骤 ${step.step}: ${step.name} -> ${step.result}'),
})

r := agent.run('北京今天多少度？穿什么合适？')
println(r.text)
println('共 ${len(r.steps)} 次工具调用，消耗 ${r.usage.totalTokens} tokens')
```

`agent.run()` 返回 `{text, steps, messages, usage, finishReason}`，`steps` 每项是 `{step, name, arguments, result, ok}`。

| Agent options | 默认值 | 说明 |
|---|---|---|
| `system` | `''` | 系统提示 |
| `tools` | `[]` | `llm.tool()` 数组 |
| `maxSteps` | `8` | 最大工具循环步数，超过直接报错 |
| `maxToolResult` | `8000` | 工具结果回填前的最大字符数 |
| `params` | `{}` | 每一步的默认生成参数 |
| `onStep` | `nil` | 每次工具执行后的回调 |
| `debug` | `false` | 打印每一步的工具调用 |

也可以手动控制循环：``client.chat` 返回的 `toolCalls` 自己执行，再把 `{role: 'tool', toolCallId, name, content}` 加回消息数组。

## 多轮对话

```zgg
conv := llm.Conversation(c, {
    system:      '你是 ZGG 专家，回答简洁',
    maxMessages: 40,          // 历史超过 40 条时从最早的整轮开始丢
})

println(conv.ask('ZGG 是什么？'))
println(conv.ask('它和 Go 什么关系？'))    // 自动带上一轮

conv.add('assistant', '补充一句……')       // 手动插入
println(conv.messages())                  // [{role, content}, ...]
conv.reset()                              // 清空历史，保留 system
```

`ask` 只要文本，`chat` 返回完整结果，`stream` 支持 `onDelta`。请求失败时会回滚这一轮提问，历史不会留下没有回复的 user 消息。

## 结构化输出

```zgg
// 只要 JSON，不要 schema
user := c.json('生成一个用户：字段 name、age、city')
println(user.name, user.age)

// 带 schema（OpenAI 走 json_schema；Gemini 走 responseSchema；Anthropic 用提示词约束）
point := c.json('给出一个坐标', {
    schema: {
        type: 'object',
        properties: {x: {type: 'number'}, y: {type: 'number'}},
        required: ['x', 'y'],
    },
})
```

`c.json` 容忍 ```json 围栏和前后解释文字；只想自己解析时用 `llm.extractJson(text)`。

> 兼容性提示：`json: true`（`response_format: json_object`）在兼容厂商里支持最广；
> 传 `schema` 会使用 `json_schema`，部分厂商不支持。遇到 400 时退回 `json: true`，
> 再用 `llm.extractJson` 解析即可。

## 批量并发

```zgg
results := llm.batch(['问题 A', '问题 B', '问题 C'], {
    provider:    'deepseek',
    apiKey:      @sys.env('DEEPSEEK_API_KEY'),
    concurrency: 3,
})

for r in results {
    if r.ok {
        println(r.text)
    } else {
        log.error(r.error)
    }
}
```

结果按输入顺序返回，单项失败只体现在 `{ok: false, error}` 里，不会中断整批。

## 暴露 MCP 服务

把同一批 `llm.tool()` 直接变成 MCP 工具，Claude Desktop、Cursor 以及其他 MCP 客户端都能调用。
底层是 JSON-RPC 2.0，支持 stdio 与 Streamable HTTP 两种传输。

### stdio：给桌面客户端用

```zgg
// mcp_server.zgg
llm := import('llm')

now := llm.mcp.tool('now', '当前时间', {}, args => @time.now().format('%Y-%m-%d %H:%M:%S'))

llm.mcp.serve({
    name:         'zgg-tools',
    instructions: 'ZGG 提供的小工具',
    tools:        [now],
})
```

Claude Desktop 的配置（换成绝对路径）：

```json
{
  "mcpServers": {
    "zgg-tools": {
      "command": "/usr/local/bin/zgg",
      "args": ["/abs/path/mcp_server.zgg"]
    }
  }
}
```

> stdio 模式下 **stdout 是协议通道**：脚本和工具里不要 `println` / `log.info`，
> 日志请用 `llm.mcp.log()`（写 stderr）。

### Streamable HTTP

```zgg
now := llm.mcp.tool('now', '当前时间', {}, args => @time.now().format('%Y-%m-%d %H:%M:%S'))
server := llm.mcp.Server({name: 'zgg-http-mcp', tools: [now]})

http := @http.createServer()
server.mount(http, '/mcp')          // 只想自己写路由时用 server.httpHandler()
http.serve('127.0.0.1:8077')
```

```bash
curl -s http://127.0.0.1:8077/mcp \
  -H 'Content-Type: application/json' \
  -H 'MCP-Protocol-Version: 2026-07-28' \
  -H 'Mcp-Method: tools/list' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28"}}}'
```

- 请求 → `200` + JSON-RPC 响应；通知 → `202` 空 body；`GET` / `DELETE` → `405`。
- 带 `MCP-Protocol-Version` 时会校验版本：未知版本 → `400` + `UnsupportedProtocolVersionError (-32022)`；
  头与 body `_meta` 不一致 → `400` + `HeaderMismatch (-32020)`。
- `strictHeaders: true` 时按 2026-07-28 规范强制校验 `Mcp-Method` / `Mcp-Name` 头（只服务新版客户端）。

### 资源与提示词

```zgg
server := llm.mcp.Server({
    tools: [now],
    resources: [
        llm.mcp.resource('file://README.md', {
            name:     'README.md',
            mimeType: 'text/markdown',
            read:     uri => str(@file.readBytes('./README.md')!),
        }),
    ],
    resourceTemplates: [
        {uriTemplate: 'mem://item/{id}', name: 'item', read: uri => 'item: ' + uri.substr(11)},
    ],
    prompts: [
        llm.mcp.prompt('review', {
            description: '代码审查',
            arguments:   [{name: 'code', required: true}],
            get:         args => '请审查这段代码：\n\n' + args.code,
        }),
    ],
})
```

| Server options | 说明 |
|---|---|
| `name` / `version` / `title` | `serverInfo` 里的身份信息 |
| `instructions` | 给模型的自然语言使用说明 |
| `tools` | `llm.mcp.tool()` 或 `llm.tool()` 的结果 |
| `resources` / `resourceTemplates` | 固定 URI 资源与 URI 模板资源 |
| `prompts` | 提示词模板，`get(args)` 返回字符串或消息数组 |
| `strictHeaders` | 是否严格校验新版 HTTP 请求头 |
| `supportedVersions` / `modernVersion` | 覆盖默认的协议版本表 |

### 工具返回值

| handler 返回 | MCP content |
|---|---|
| `Str` | 一段 `text` |
| 数字 / 对象 / 数组 | JSON 序列化后的 `text` |
| `llm.mcp.image('./a.png')` | `image` 内容块（base64） |
| `{content: [...], isError: true}` | 原样透传，可直接返回多内容块 |
| `{structuredContent: {...}}` | 结构化内容 + JSON 文本兜底 |
| 抛异常 | `isError: true`，错误信息交回模型自行纠正 |

### 协议版本

同一个服务同时支持两代 MCP：

| 客户端行为 | 服务端响应 |
|---|---|
| 发 `initialize` 握手（2024-11-05 ~ 2025-11-25） | 旧版握手：`protocolVersion` / `capabilities` / `serverInfo`，支持 `ping`、`logging/setLevel` |
| 直接发 `server/discover` 或带 `_meta` 的请求（2026-07-28） | 无状态响应：结果带 `resultType: "complete"` 与 `_meta` 里的 `serverInfo` |

### 安全与边界

- 默认只监听 localhost；对外暴露前请加鉴权、限流和 TLS。
- MCP 端点本身没有认证机制；需要时在路由前自行校验 token。
- 没有实现 `subscriptions/listen`（列表变更推送）、MRTR（sampling / elicitation / roots）以及已废弃的 HTTP+SSE 传输。
- 工具里读文件、发请求请自行加白名单，不要把任意路径/URL 直接暴露给模型。

## 自定义厂商 / 网关

```zgg
// 方式一：临时用，不注册
c := llm.Client('openai', {
    baseUrl: 'http://vllm.corp:8000/v1',
    model:   'Qwen2.5-72B-Instruct',
    apiKey:  'internal',
})

// 方式二：注册成预设，全项目复用
llm.register('corp', {
    adapter: 'openai',
    label:   '公司内网网关',
    baseUrl: 'http://llm.corp/v1',
    model:   'qwen2.5-72b',
    envKeys: ['CORP_LLM_KEY'],
})
c2 := llm.Client('corp', {})
```

预设可用字段：`adapter`、`label`、`baseUrl`、`model`、`embedModel`、`envKeys`、`requireKey`、`headers`、`authHeader` / `authPrefix`（非 `Authorization: Bearer` 时用）、`chatPath` / `embedPath`、`query`（固定查询参数）、`maxTokens`、`maxTokensKey`、`streamUsage`、`version`（Anthropic）。

## 错误与重试

所有失败都通过 `assert` 抛出，用 `try/catch` 捕获、`e.message` 取描述：

```zgg
try {
    c.ask('你好')
} catch (e) {
    log.error(e.message)
}
```

错误消息统一带上下文：

```text
llm 调用失败 [deepseek/deepseek-chat] HTTP 429: {"error":{"message":"rate limit exceeded"}}
```

- 重试：`408` / `409` / `425` / `429` / `5xx` 与网络错误会按 0.5s、1s、2s…（上限 8s）退避重试；其余 4xx 立即失败。
- 超时：`timeout` / `streamTimeout` 分别控制非流式与流式；流式超时覆盖整个响应体读取。
- 可以用 `params.onRetry` 记录重试。
- ZGG 的 `?? {}` 也能做语句级兜底：

```zgg
c.ask('你好') ?? {
    log.error('模型暂时不可用，稍后重试')
}
```

## 各厂商差异一览

| 差异点 | OpenAI 兼容 | Anthropic | Gemini |
|---|---|---|---|
| 鉴权 | `Authorization: Bearer` | `x-api-key` + `anthropic-version` | `?key=` 查询参数 |
| system | 消息数组第一条 | 顶层 `system` | `systemInstruction` |
| 最大 token | `max_tokens` | `max_tokens`（必填） | `maxOutputTokens` |
| 工具声明 | `tools[].function` | `input_schema` | `functionDeclarations` |
| 工具结果 | `role: 'tool'` | `tool_result` 内容块 | `functionResponse` |
| 流式 | `data: [DONE]` | `event:` 事件名区分类型 | `alt=sse` |
| JSON 模式 | `response_format` | 提示词约束 | `responseMimeType` |
| 向量 | `/embeddings` | 不支持 | `batchEmbedContents` |

## 目录结构

```text
llm/
├── index.zgg              统一入口：Client / Agent / Conversation / mcp / 便捷函数
├── client.zgg             客户端：参数归一化、HTTP、重试、流式消费
├── core.zgg               公共逻辑：消息/图片归一化、SSE、JSON 提取、用量
├── presets.zgg            11 家厂商预设
├── tools.zgg              工具定义与 JSON Schema 简写
├── agent.zgg              工具自动多步循环
├── conversation.zgg       多轮上下文
├── version.zgg            版本号唯一来源
├── mcp/
│   ├── index.zgg          MCP Server：JSON-RPC、tools/resources/prompts、双协议
│   ├── stdio.zgg          stdio 传输（字节安全逐行读取）
│   └── http.zgg           Streamable HTTP 传输（版本头校验）
├── providers/
│   ├── openai.zgg         OpenAI Chat Completions 协议（兼容一大片）
│   ├── anthropic.zgg      Anthropic Messages 协议
│   └── gemini.zgg         Gemini generateContent 协议
├── examples/              可直接运行的小例子
├── tests/test_mock.zgg    不联网的全链路自测（假服务端）
└── DESIGN.md              设计说明：分层、适配器协议、如何新增厂商
```

## 示例

`examples/` 下有几个可直接运行的脚本（把 `examples/xxx.zgg` 里的 `../index` 换成 `llm` 即可在项目中使用）：

| 文件 | 内容 |
|---|---|
| `examples/chat.zgg` | 一问一答、多轮对话、结构化输出 |
| `examples/stream.zgg` | 流式打印 + 用量/耗时统计 |
| `examples/agent.zgg` | 三个工具 + Agent 自动多步调用 |
| `examples/mcp_stdio.zgg` | stdio MCP 服务（Claude Desktop / Cursor） |
| `examples/mcp_http.zgg` | Streamable HTTP MCP 服务 + curl 用法 |

```bash
export DEEPSEEK_API_KEY=sk-xxx
zgg examples/chat.zgg
```

## 测试

```bash
cd llm
zgg tests/test_mock.zgg
```

测试会在本机起假模型服务与假 MCP 端点，把三家厂商协议的对话、流式、工具调用、重试、JSON、图片、向量、多轮、批量和 MCP 的双版本协议一起跑一遍，不需要真实 API Key：

```text
通过 186，失败 0
```

## 已知限制

- 流式接口是回调式，没有返回可 `for` 遍历的事件流对象；需要逐事件处理时用 `onEvent`。
- `Agent` 内部只用非流式请求（工具循环需要完整响应）；需要流式请直接用 `Client.stream`。
- 若服务端忽略 `stream` 而返回普通 JSON，`Client.stream` 会自动降级为一次性解析，`onDelta` 仍会收到完整文本。
- `stream` 中途失败会抛异常，已收到的增量文本不会作为结果返回（可用闭包自行累积 `onDelta`）。
- Anthropic / DeepSeek / Moonshot / OpenRouter 没有 embedding 接口；`c.embed()` 会直接报错并提示改用其他厂商（OpenAI、通义、智谱、豆包、硅基流动、Gemini、Ollama）。
- Gemini 的图片 URL 走 `fileData`，只接受 Gemini 可访问的 URI；普通 http 图片请先下载成本地文件。
- 各厂商模型名变化很快，预设里的默认模型仅作示例。
- ZGG 的并发没有内存隔离，跨线程共享的 `Conversation` 需要自己加 `@concurrent.Mutex`。

## 许可证

MIT
