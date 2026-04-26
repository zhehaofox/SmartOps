# SmartOps

SmartOps 通过集成知识库、对话、运维三大核心能力，提供自动化问题响应和智能故障诊断服务

## 功能特性

- 智能对话：支持普通请求响应式对话。
- 流式对话：通过 SSE 返回模型生成过程，提供类 ChatGPT 的实时响应体验。
- 知识库上传：支持上传文档并写入 Milvus 向量库，用于后续 RAG 检索增强。
- RAG 检索：基于 Milvus 保存业务知识文档，在回答问题时检索相关上下文。
- AI 运维分析：通过 Plan-Execute-Replan Agent 调用告警、日志、内部文档、当前时间等工具，生成告警分析报告。
- 前端页面：`SuperBizAgentFrontend` 提供原生 HTML/CSS/JavaScript 对话界面。

## 技术栈

- 后端：Go 1.24、GoFrame
- Agent 编排：CloudWeGo Eino
- 向量数据库：Milvus
- 嵌入模型：DashScope 兼容接口
- 对话模型：OpenAI 兼容接口，例如火山方舟 DeepSeek
- 工具接入：MCP、DuckDuckGo、Prometheus 告警查询、腾讯云日志 MCP
- 前端：原生 JavaScript、Fetch API、Server-Sent Events

## 项目结构

```text
.
├── api/                         # GoFrame API 入参、出参定义
├── docs/                        # 示例知识库文档
├── hack/                        # GoFrame CLI 等开发配置
├── internal/
│   ├── ai/
│   │   ├── agent/               # Chat、知识库索引、运维分析 Agent
│   │   ├── cmd/                 # AI 相关命令行示例
│   │   ├── embedder/            # Embedding 组件
│   │   ├── indexer/             # Milvus 索引组件
│   │   ├── loader/              # 文档加载组件
│   │   ├── models/              # OpenAI 兼容模型初始化
│   │   ├── retriever/           # Milvus 检索组件
│   │   └── tools/               # Agent 可调用工具
│   ├── controller/              # HTTP 控制器
│   ├── logic/                   # 业务逻辑与 SSE 服务
│   └── consts/                  # 常量
├── manifest/
│   ├── config/                  # 服务配置
│   └── docker/                  # Milvus Docker Compose 配置
├── SuperBizAgentFrontend/        # 前端对话界面
├── utility/                     # 通用工具、客户端、中间件、内存会话
├── main.go                      # 后端服务入口
├── go.mod
└── go.sum
```

## 环境要求

- Go 1.24+
- Docker 和 Docker Compose
- 可用的 OpenAI 兼容大模型接口
- 可用的 DashScope 兼容 Embedding 接口
- 可选：腾讯云日志 MCP 地址，用于日志查询工具

## 配置说明

主配置文件位于 `manifest/config/config.yaml`。启动前需要按实际环境修改以下配置：

```yaml
ds_think_chat_model:
  api_key: "你的模型 API Key"
  base_url: "https://ark.cn-beijing.volces.com/api/v3"
  model: "deepseek-v3-1-terminus"

ds_quick_chat_model:
  api_key: "你的模型 API Key"
  base_url: "https://ark.cn-beijing.volces.com/api/v3"
  model: "deepseek-v3-1-terminus"

doubao_embedding_model:
  api_key: "你的 DashScope API Key"
  base_url: "https://dashscope.aliyuncs.com/compatible-mode/v1"
  model: "text-embedding-v4"

file_dir: "/path/to/knowledge/docs"

mcp_url: "https://mcp-api.tencent-cloud.com/sse/XXXX"
```

其中：

- `ds_think_chat_model`：偏复杂推理场景使用的对话模型。
- `ds_quick_chat_model`：普通对话和快速响应场景使用的对话模型。
- `doubao_embedding_model`：知识库索引和检索使用的 Embedding 模型。
- `file_dir`：上传文件保存目录，同时也是知识库构建的文档来源目录。
- `mcp_url`：日志查询 MCP 服务地址。

## 启动 Milvus

项目使用 Milvus 存储知识库向量。可以通过仓库内置的 Docker Compose 启动：

```bash
cd manifest/docker
docker compose up -d
```

默认会启动：

- Milvus：`localhost:19530`
- Milvus 管理接口：`localhost:9091`
- MinIO：`localhost:9000`、`localhost:9001`
- Attu：`http://localhost:8000`

## 启动后端

在项目根目录执行：

```bash
go mod download
go run main.go
```

后端服务默认监听：

```text
http://localhost:6872
```

API 路由统一挂载在 `/api` 下。

## 启动前端

前端位于 `SuperBizAgentFrontend`，可以直接用浏览器打开 `index.html`，也可以启动一个静态文件服务：

```bash
cd SuperBizAgentFrontend
npm run start
```

默认前端地址：

```text
http://localhost:8080
```

前端默认请求后端地址为：

```text
http://localhost:6872/api
```

## API 概览

### 普通对话

```http
POST /api/chat
```

请求参数：

```json
{
  "id": "session-id",
  "question": "你的问题"
}
```

响应：

```json
{
  "answer": "模型回答"
}
```

### 流式对话

```http
POST /api/chat_stream
```

请求参数：

```json
{
  "id": "session-id",
  "question": "你的问题"
}
```

服务端通过 SSE 事件返回响应片段，事件类型包括：

- `message`：模型生成的内容片段。
- `done`：流式响应结束。
- `error`：流式响应异常。

### 上传文件到知识库

```http
POST /api/upload
Content-Type: multipart/form-data
```

表单字段：

- `file`：需要上传并写入知识库的文件。

示例：

```bash
curl -X POST http://localhost:6872/api/upload \
  -F "file=@/path/to/your/file.md"
```

上传成功后，后端会将文件保存到 `file_dir`，并通过知识库索引流水线写入 Milvus。

### AI 运维分析

```http
POST /api/ai_ops
```

该接口会触发内置运维分析任务：先查询活跃告警，再结合内部文档、日志与时间工具生成告警分析报告。

响应：

```json
{
  "result": "最终告警分析报告",
  "detail": ["Agent 执行过程中的中间消息"]
}
```

## 知识库工作流

知识库上传和检索主要由以下链路完成：

1. 用户通过 `/api/upload` 上传文件。
2. 后端将文件保存到 `file_dir`。
3. `knowledge_index_pipeline` 加载文件、切分 Markdown 文档、生成 Embedding。
4. 索引结果写入 Milvus 的 `agent` 数据库和 `biz` collection。
5. 用户对话时，`chat_pipeline` 根据问题从 Milvus 检索相关文档。
6. 检索结果和会话历史一起进入模型上下文，生成最终回答。

## 开发说明

- 后端入口：`main.go`
- API 定义：`api/chat/v1/chat.go`
- 对话控制器：`internal/controller/chat`
- 对话 Agent：`internal/ai/agent/chat_pipeline`
- 知识库索引 Agent：`internal/ai/agent/knowledge_index_pipeline`
- 运维分析 Agent：`internal/ai/agent/plan_execute_replan`
- 前端入口：`SuperBizAgentFrontend/index.html`

## 注意事项

- 配置文件中的 API Key、MCP URL、文件目录需要替换为真实可用值。
- Milvus 默认连接地址写在代码中：`localhost:19530`。
- 后端代码中服务端口设置为 `6872`。
- `manifest/config/config.yaml` 中的 `server.address` 不会覆盖 `main.go` 中显式设置的端口。
- 上传文件写入知识库前，请确保 `file_dir` 目录存在或进程有权限创建该目录。
