# PenguinHarness 代码分析文档

## 1. 项目概述

PenguinHarness 是一个用 TypeScript 编写的 AI Agent 构建与运行平台。代码仓库采用 pnpm monorepo 组织，核心目标是把“模型调用、工具执行、状态文件、轨迹审计、Web/CLI/桌面交互”组合成一个可本地运行、可服务端部署、可自我评测优化的 Agent Harness。

从代码与文档看，它不是单纯聊天客户端，而是一套完整的 Agent 运行时：

- 提供 SDK：开发者可在自己的 TypeScript 应用中创建 Agent、创建 Session，并流式运行任务。
- 提供 CLI：支持单次任务、交互式会话、模型配置、服务启动与更新。
- 提供 Web Server：提供多用户认证、项目授权、Session 管理、SSE 流式输出、用量统计、Benchmark 与 Trace 服务。
- 提供 Web App：浏览器端渲染对话、工具调用、审批、Agent 配置、模型配置、技能库、轨迹和用量图表。
- 提供 Desktop App：Electron 外壳启动本地 server，并打开同源 Web UI。
- 提供内置 Skill 库：把可复用操作流程以 `SKILL.md` 形式交给 Agent 按需读取执行。
- 支持自我进化：通过 Benchmark、评分 Trace、快照和 Skill 驱动 Agent 迭代。

项目名称与版本来自根 `package.json`：`penguin-harness`，当前版本 `0.2.1`，要求 Node `>=24`。

## 2. 主要能力

### 2.1 Agent 任务执行能力

核心能力由 `packages/core` 提供。典型调用方式是：

```ts
import { createAgent, isCompleteModelMessage, userText } from "@prismshadow/penguin-core";

const agent = await createAgent({ agentId: "default_agent" });
const session = await agent.createSession({ workspaceDir: process.cwd() });

for await (const output of session.run([userText("Create hello.txt containing hi")], {
  approve: async () => "allow",
})) {
  if (isCompleteModelMessage(output) && output.payload.type === "text") {
    console.log(output.payload.text);
  }
}
```

一个 `session.run(...)` 会自动驱动完整 ReAct 循环：

1. 接收用户输入；
2. 调用 LLM 流式生成消息；
3. 遇到工具调用时触发审批；
4. 审批通过后执行工具；
5. 将工具结果送回模型进入下一轮；
6. 直到模型不再请求工具，输出最终答复。

它还支持中断、重连、上下文压缩、Session 恢复、输入图像折叠、Token 用量事件和 Trace 写入。

### 2.2 内置工具能力

内置工具由 `packages/core/src/environment/tools/` 实现并在 registry 中装配。文档显示共 9 个：

| 工具 | 权限 | 作用 |
| --- | --- | --- |
| `exec_command` | 读写 | 在 Workspace 中运行 shell 命令，流式返回 stdout/stderr |
| `input_command` | 读写 | 驱动后台命令会话，写 stdin、发 Ctrl-C 或轮询输出 |
| `read_file` | 只读 | 带行号读取文本文件，支持分页 |
| `edit_file` | 读写 | 对已有文件做精确字符串替换 |
| `write_file` | 读写 | 新建或整体覆写文件 |
| `run_subagent` | 读写 | 派生子 Agent 执行自包含子任务 |
| `input_subagent` | 读写 | 轮询或继续后台 Subagent |
| `read_image` | 只读 | 读取图片供视觉模型使用 |
| `describe_image` | 只读 | 对 text-only 模型，用配置的视觉模型代读图片并返回文字 |

工具执行由 Environment 统一收尾：处理 start/stop 分帧、超时、截断、错误归并、空输出补齐、图片附加和长输出恢复归档。工具错误不会向引擎抛异常，而是转换成模型可读的 `tool_call_output`。

### 2.3 人工审批与权限控制

`ApproveFn` 是每个 tool call 的审批边界，返回 `allow` 或 `deny`。SDK 默认无审批回调时拒绝所有工具调用。CLI 和 Web/Server 提供四种审批模式：

- allow-all
- deny-all
- read-only
- always-ask

每个审批决策会进入 Trace，形成审计记录。Subagent 会继承父 Agent 的审批回调与审批模式。

### 2.4 模型接入能力

`packages/core/src/llm/` 通过 `@prismshadow/agenthub` 适配模型。核心层只定义 `LLMInterface`，不绑定具体厂商 SDK。模型引用始终是 `(provider, model_id)` 二元组，避免 provider 推断导致凭据误用。

项目预置多个模型系列，并支持 OpenAI 兼容端点，因此可接入在线模型、第三方聚合供应商或本地模型服务。

LLM 请求有统一终态：

- `completed`
- `failed`
- `aborted`
- `timeout`
- `malformed`
- `auth`

其中 `timeout`、`malformed`、部分 `failed` 会由引擎按策略重连重试；`auth` 是凭据错误终态。

### 2.5 Agent State 与 Skill 能力

Agent 的行为定义来自文件层，而不是数据库黑盒。主要包括：

- `agent_state/system_config.yaml`：模型、工具、压缩、提示词等配置；
- `agent_state/AGENTS.md`：Agent 的长期行为指令；
- `agent_state/skills/<name>/SKILL.md`：可复用技能；
- `agent_state/.vault.toml`：Agent 私有密钥；
- `benchmarks/`：评测题库与分数记录；
- `snapshots/`：版本快照。

Skill 是目录加 `SKILL.md` 的轻量机制。系统 Prompt 先注入 Skill 元数据，任务匹配时再让 Agent 读取对应 `SKILL.md` 正文执行。内置 Skill 覆盖数据分析、软件工程、Web 设计、模型部署、SDK 开发、Agent 创建、Benchmark 设计、Agent 优化等。

### 2.6 Trace、恢复与审计

Trace 由 `packages/core/src/trace/` 管理，是追加式 JSONL。它同时服务于：

- Session 历史恢复；
- Web/CLI 实时渲染；
- 工具审批审计；
- Benchmark 分数回溯；
- 错误与用量观测。

设计上，Trace 是恢复 Session 的唯一事实来源。Server 的 SQLite 只保存索引与聚合，不替代 Trace 和 Agent State。

### 2.7 Web 多用户平台能力

`packages/server` 在 core 上提供常驻 Web 后端。主要能力包括：

- Hono HTTP API；
- SQLite 持久化用户、认证会话、项目授权、Session 索引、用量、UI 偏好与错误记录；
- Server-Sent Events 输出 OmniMessage 流；
- 多用户认证与项目成员管理；
- Agent、模型、Vault、Skill、Schedule、Benchmark、Trace、Usage 等 API；
- Session manager：恢复、互斥、运行、压缩、自愈；
- Scheduler：执行 `agent_state/schedule/*.toml` 定时任务；
- Usage recorder：记录 token usage 并按模型价格计算成本；
- Workspace 文件浏览和预览 token。

SSE 通道具备单调事件 id、有限 replay buffer、心跳与断线恢复机制。

### 2.8 Web 前端能力

`packages/web` 是 React + Vite + Tailwind CSS SPA。它不实现 Agent 引擎，只作为 Human 边界的渲染与交互层。功能模块包括：

- 聊天页面：流式消息、工具调用卡片、思考块、审批按钮、附件、Workspace 浏览、Subagent 面板、任务统计、会话草稿；
- Agent 管理：Agent 列表、设置、Skill、Vault、Schedule；
- 模型管理：模型配置、分组、同步、速度测试；
- Skill 库页面；
- Benchmark 页面：case 浏览、指标图；
- Trace 页面：Trace 树、事件行、时间线；
- Usage 页面：用量图表、错误面板；
- Admin 页面：用户管理；
- 登录、主题、语言、项目状态等基础 UI。

### 2.9 CLI 与桌面端能力

`packages/cli` 基于 commander，主要命令包括：

- `penguin config ...`：配置模型、默认模型、Vault 等；
- `penguin run`：单次任务；
- `penguin chat`：交互式 REPL；
- `penguin server` / `penguin web`：启动服务或 Web；
- `penguin update`：更新相关命令。

`packages/desktop` 是 Electron 桌面外壳。它以 utilityProcess 运行 `@prismshadow/penguin-server`，窗口打开本地 `http://localhost` Web UI，不通过私有 IPC 承载业务协议。桌面端与 CLI/Web 共用同一数据目录。

### 2.10 文档站与落地页

`packages/docs` 和 `packages/landing` 分别提供双语文档站和产品落地页，均使用 React + Vite + Tailwind CSS。文档站内容与代码架构高度同步，覆盖架构、接口、Agent loop、工具、模型、配置、Server API、Web App、Skill、自我进化等。

## 3. 总体架构

### 3.1 分层图

```text
┌─────────────┐   ┌─────────────────────────────┐   ┌────────────────┐
│ CLI         │   │ Web App (React SPA)         │   │ Desktop App    │
│ penguin     │   │ OmniMessage over SSE        │   │ Electron shell │
└──────┬──────┘   └──────────────┬──────────────┘   └───────┬────────┘
       │                         │                          │
       │ session.run(...)        │ HTTP/SSE                  │ starts server
       │                         ▼                          │
       │              ┌──────────────────────┐               │
       └─────────────►│ Server (Hono+SQLite) │◄──────────────┘
                      └──────────┬───────────┘
                                 │ Human boundary
                                 ▼
┌──────────────────────────────────────────────────────────────┐
│ packages/core                                                 │
│ ContextEngine / Session / Agent / OmniMessage                 │
│ ├─ LLMInterface ─────────► AgentHub ───────► Model providers  │
│ ├─ EnvironmentInterface ─► Built-in tools / Subagent / Image  │
│ ├─ Agent State ──────────► Editable files                    │
│ └─ Trace ────────────────► Append-only JSONL                 │
└──────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌──────────────────────────────────────────────────────────────┐
│ 文件层：~/.penguin/data 或 PENGUIN_HOME                       │
│ Project config / Agent State / Skills / Vault / Traces        │
│ Benchmarks / Snapshots / Scratchpad / Workspaces              │
└──────────────────────────────────────────────────────────────┘
```

### 3.2 三接口边界

核心引擎 `ContextEngine` 只处理 OmniMessage，并在三个边界间编排消息：

1. **Human 边界**  
   没有单独接口类。`Session.run(newMessages, { approve, signal })` 本身就是输入输出边界。CLI 直接调用它，Server 把 HTTP 输入与 SSE 输出适配到它。

2. **LLMInterface**  
   负责把 OmniMessage 转换为模型请求，再把模型流式响应转换回 OmniMessage。具体 provider 适配由 AgentHub 完成。

3. **EnvironmentInterface**  
   负责执行通过审批的工具调用，并把工具输出流式转换为 OmniMessage。

这种设计使 core 不依赖 UI、数据库或具体模型厂商，便于 SDK 嵌入、CLI 运行、Web 服务和桌面端复用同一引擎。

### 3.3 包结构与职责

| 包 | 职责 |
| --- | --- |
| `packages/core` | SDK 与 Agent 执行引擎：OmniMessage、ContextEngine、Agent、Session、Environment、LLM、State、Trace、Goal |
| `packages/cli` | 终端入口：配置、单次运行、交互聊天、启动 server/web、更新 |
| `packages/server` | Web 后端：认证授权、Session runtime、SSE、SQLite 索引、用量、Benchmark、Trace、Schedule |
| `packages/web` | React SPA：聊天、审批、Agent/模型/Skill/Trace/Benchmark/Usage 管理界面 |
| `packages/desktop` | Electron 桌面端：启动/连接本地 server 并承载 Web UI |
| `packages/skills` | 内置 Skill 库，以 `SKILL.md` 文件发布 |
| `packages/docs` | 双语文档站 |
| `packages/landing` | 产品官网与博客 |

## 4. 核心模块分析

### 4.1 `packages/core`

核心入口是 `packages/core/src/index.ts`，对外导出：

- OmniMessage 协议；
- 接口契约；
- state / llm / environment / trace / goal 子模块；
- `ContextEngine`；
- `Session`；
- `Agent` 与 `createAgent`；
- 版本号与默认端口等公共辅助。

关键文件：

| 文件/目录 | 作用 |
| --- | --- |
| `agent.ts` | `createAgent` 入口；加载/初始化 Agent State；解析模型；组装 LLM、Environment、Trace 和 Subagent runner |
| `session.ts` | 连续会话对象；暴露 `run`、goal mode、标题生成；管理 Session 元数据和输入图像处理 |
| `engine/context-engine.ts` | ReAct 主循环；审批、工具并发、重连、上下文压缩、中断、Trace 写入 |
| `interfaces.ts` | LLM、Environment、ApproveFn、Subagent、Vision describer 等契约 |
| `omnimessage/` | 消息类型、构造器、流式分片聚合、系统标记解析 |
| `environment/` | 工具执行环境、内置工具、长输出归档 |
| `llm/` | AgentHub 适配与 tool_call_id 唯一化 |
| `state/` | Agent State、Project Config、模型目录、默认配置、路径、Vault、示例 Benchmark |
| `trace/` | Trace 写入、读取、恢复 |
| `goal/` | Goal mode 文件与循环协议 |

核心设计特点：

- **消息统一**：OmniMessage 同时是 SDK 输出、Trace 落盘、引擎内部流通格式。
- **错误消息化**：LLM 和工具异常都收敛为结构化终态或消息，避免破坏运行循环。
- **可恢复**：通过 Trace replay 恢复历史、carry-over、token 状态、压缩状态。
- **可替换**：LLM 和 Environment 是接口，理论上可替换模型适配层和工具沙箱。
- **最小工具集**：文件操作用专门工具保证可靠性，shell 作为通用兜底。

### 4.2 `packages/server`

Server 是 Web 场景下的 Human 实现和常驻运行时。入口组织在：

- `src/index.ts`：启动入口；
- `src/app.ts`：Hono app 组装；
- `src/config.ts`：配置加载；
- `src/db/`：SQLite schema 和 repo；
- `src/http/routes/`：HTTP 路由；
- `src/runtime/`：Session/SSE/Schedule/Usage runtime；
- `src/services/`：面向业务的服务层。

`createApp(deps)` 是纯 app 组装，不直接绑定端口，便于测试通过 `app.request()` 驱动。

主要路由覆盖：

- `auth` / `me` / `admin`：登录、当前用户、管理员；
- `projects` / `members`：项目与成员；
- `models` / `chat-defaults`：模型与默认聊天配置；
- `agents` / `agent-config` / `skills` / `vault` / `schedules`：Agent 管理；
- `sessions` / `events`：会话创建、运行、SSE 事件；
- `agent-traces` / `benchmarks` / `usage`：轨迹、评测与用量；
- `preview` / `dirs`：Workspace 文件和预览；
- `desktop` / `version`：桌面端与版本信息。

Server 的 SQLite 存储用户态索引和聚合，文件层仍是 Agent 定义与 Trace 的事实来源。这保证 CLI、SDK、Web、Desktop 可以共用同一 `PENGUIN_HOME` 数据目录。

### 4.3 `packages/web`

Web 前端是 React SPA，通过 HTTP API 与 SSE 连接 Server。其职责是渲染与交互，不包含核心 Agent 逻辑。

主要目录：

| 目录 | 作用 |
| --- | --- |
| `api/` | API client、endpoint 定义、SSE 客户端 |
| `features/chat/` | 会话页、流式渲染、工具卡片、审批、附件、Subagent、Workspace 浏览 |
| `features/agents/` | Agent 列表、设置、Skill、Vault、Schedule |
| `features/models/` | 模型管理、分组、同步、速度测试 |
| `features/skills/` | Skill 库展示 |
| `features/benchmark/` | Benchmark 页面、case 浏览、指标展示 |
| `features/traces/` | Trace 文件树、事件查看、时间线 |
| `features/usage/` | Token/成本图表与错误面板 |
| `features/admin/` | 管理员用户页 |
| `state/` | auth、locale、project、sessions、theme 等全局状态 |
| `components/ui/` | 通用 UI 组件 |
| `lib/omni/` | OmniMessage 前端流式状态模型 |

前端采用 React 19、Vite 7、Tailwind CSS 4，支持中英文字符串与明暗主题。

### 4.4 `packages/cli`

CLI 是最薄的一层，负责把命令行输入转换为 SDK 参数并渲染 OmniMessage 流。入口 `src/index.ts` 注册以下命令模块：

- `commands/config.ts`
- `commands/run.ts`
- `commands/chat.ts`
- `commands/serve.ts`
- `commands/update.ts`

同时包含审批交互、输入处理、任务循环、工具渲染、i18n 与目标模式命令支持。

### 4.5 `packages/desktop`

Desktop 端是 Electron 应用，核心文件包括：

- `main.ts`：Electron 主进程入口；
- `server-process.ts`：管理 server utilityProcess；
- `launcher.ts`：窗口与启动流程；
- `cli-install.ts`：CLI 安装/集成；
- `os-proxy.ts`：系统代理读取；
- `port-memory.ts`：端口记忆；
- `menu.ts`、`app-icon.ts`：桌面应用体验。

它复用 server + web，不另起一套业务协议。

### 4.6 `packages/skills`

Skill 库以 npm 包 `@prismshadow/penguin-skills` 发布。源码入口 `src/index.ts` 定义 Skill 分组；实际 Skill 是文件目录，安装时写入 Agent State。此设计让 Skill 可被 Agent 读取、编辑和优化，形成自我改进闭环。

### 4.7 `packages/docs` 与 `packages/landing`

这两个包服务产品与开发者体验：

- docs：双语 Markdown 文档站，包含架构、接口、消息协议、工具、Skill、自我进化等；
- landing：官网、博客、案例展示、下载入口与截图生成脚本。

## 5. 数据与状态架构

### 5.1 文件层是事实来源

默认数据根目录为 `~/.penguin/data`，也可通过 `PENGUIN_HOME` 改写。项目级与 Agent 级数据大致包括：

```text
~/.penguin/data/
└── <project>/
    ├── .project_config.toml          # 模型表、默认模型、模型凭据
    └── agents/
        └── <agent>/
            ├── agent_state/
            │   ├── system_config.yaml
            │   ├── AGENTS.md
            │   ├── skills/<name>/SKILL.md
            │   ├── .vault.toml
            │   └── schedule/*.toml
            ├── traces/<date>/*.jsonl
            ├── scratchpad/<session-id>/
            ├── benchmarks/<id>/
            └── snapshots/v<version>.tar.gz
```

注意：模型密钥、Vault 等敏感数据在隐藏配置文件中，Server API 返回时会遮蔽。

### 5.2 SQLite 只做索引与聚合

Server 使用 Node 内置 `node:sqlite`。数据库保存：

- 用户；
- 登录会话；
- 项目与成员授权；
- Agent/Session 索引；
- Trace 索引缓存；
- token usage 与错误；
- UI 偏好；
- schedule/goals 等运行辅助。

它不复制 Agent State 和 Trace 正文，避免多事实源冲突。

## 6. 消息流与运行机制

### 6.1 单任务流程

```text
用户输入
  ↓
Session.run(newMessages, options)
  ↓
ContextEngine 发起 LLM Request
  ↓
LLMInterface 流式输出 partial / complete OmniMessage
  ↓
如果出现 tool_call：逐个审批
  ↓
Environment 并发执行已通过工具
  ↓
tool_call_output 回填给 LLM 作为下一轮输入
  ↓
无 tool_call 后输出最终答复并结束 Task
```

### 6.2 工具并发与顺序

ContextEngine 支持在 LLM 继续流式输出时启动已审批工具。审批仍逐个进行，但工具执行可重叠。工具输出按完成顺序流式推送，全部工具结果收齐后作为下一轮 LLM 输入。

### 6.3 中断、重试与压缩

- 用户中断会收敛 pending approval 并产生 aborted 事件；
- LLM timeout/malformed/failed 可按指数退避重连，默认最多 5 次；
- auth 错误不会重复请求；
- 上下文达到阈值或轮数阈值时执行 compaction；
- compaction 可写入新 Trace 文件并保留 Session 累计 token。

### 6.4 Goal mode

`Session.run` 支持 `opts.goal`。Goal mode 会把目标写入 `GOAL.yaml`，按轮执行普通 Task，直到目标文件指示完成、预算耗尽、达到最大轮数或中断。它适合长目标、多轮自主执行任务。

## 7. 安全与权限设计

代码体现了几个安全边界：

- 工具调用必须通过审批回调，SDK 默认拒绝；
- 工具配置带 `permission: r/rw`，read-only 审批模式可自动放行只读工具；
- Web 有用户认证、项目授权、管理员角色；
- 初始 admin 随机密码只在首次 seed 时打印；
- 密码用 `node:crypto` scrypt 存储，登录 token 只存 sha256；
- 模型凭据和 Vault 在隐藏本地文件中，API 层遮蔽；
- Workspace preview token 短期签名；
- Server 对写请求要求 JSON content-type，并设置请求体大小限制；
- Server 可配置是否向工具子进程传递系统代理环境变量。

已知 MVP 限制也在 server README 中说明：CSRF token 未实现、登录限流为内存级、公开部署时建议反向代理补充 IP 级限制并正确处理 SSE。

## 8. 测试与工程质量

仓库提供统一脚本：

```bash
pnpm -r typecheck
pnpm -r test
pnpm -r build
pnpm format:check
```

各包有较完整的 Vitest 测试目录：core 覆盖 Agent 生命周期、环境工具、Trace、恢复、Subagent、LLM、workspace 等；server 覆盖路由、服务与 runtime；web/docs/landing 覆盖前端模型与内容解析；desktop 覆盖启动、代理、端口等逻辑。

根脚本中还有：

- `pnpm dev`：同时启动 server 与 web；
- `pnpm dev:docs` / `pnpm dev:landing`：文档站与官网开发；
- `pnpm test:e2e`：core live-model e2e，需要模型 API key；
- `pnpm desktop`：构建并启动桌面端。

## 9. 典型应用场景

### 9.1 本地 Agent 工作台

用户安装桌面端或 CLI 后，在本机通过 Web UI 管理模型、创建 Agent、运行任务、审批工具、查看文件和 Trace。适合个人开发者、数据分析人员和 AI 工具使用者。

### 9.2 编程与自动化任务执行

内置文件工具、shell、Subagent 和软件工程 Skill，使它适合：

- 代码库理解与文档生成；
- Bug 修复与小功能实现；
- 测试、构建、脚本运行；
- 自动生成应用脚手架；
- 多步骤命令行自动化。

### 9.3 AI 应用开发 SDK

开发者可直接依赖 `@prismshadow/penguin-core`，把 Agent 运行循环嵌入自有应用，自己实现审批、UI 或环境沙箱。适合构建内部 Agent 服务、RAG 应用、自动化平台。

### 9.4 团队级 Web Agent 服务

`packages/server` 的多用户认证、项目授权、用量统计、SSE 会话和 Web UI，使它可以作为小团队的 Agent Web 服务运行在服务器或内网机器上。

### 9.5 Agent 评测与自我进化

Benchmark、scoreboard、Trace、snapshot 和优化 Skill 组合后，可用于：

- 为特定能力设计评测集；
- 记录 Formal Baseline；
- 多轮优化 Agent 指令或 Skill；
- 用分数与 Trace 验证优化是否有效；
- 回滚无效版本。

### 9.6 模型接入与本地模型实验

通过 AgentHub 和 OpenAI 兼容端点，可连接主流在线模型、聚合供应商、本地 Ollama/vLLM 服务。适合模型对比、成本评估、私有部署实验。

### 9.7 可审计的自动化执行

追加式 Trace、审批事件、token usage 和工具输出归档适合需要复盘和审计的场景，例如企业内部自动化、Benchmark 评分、敏感文件操作前的人审流程。

## 10. 架构优势与边界

### 10.1 优势

- **核心抽象清晰**：Human / LLM / Environment 三边界让引擎独立于 UI 和模型厂商。
- **协议统一**：OmniMessage 同时用于运行、渲染、Trace 和恢复，降低转换复杂度。
- **文件优先**：Agent State、Skill、Benchmark、Trace 均为可编辑文件，利于透明性和自我优化。
- **部署形态完整**：SDK、CLI、Web、Desktop 共用同一 core。
- **审计友好**：Trace 与 approval decision 使每个结果可追溯。
- **工具集克制**：内置工具少但覆盖关键能力，降低模型 schema 负担。
- **扩展模型灵活**：通过 AgentHub 接入多供应商和 OpenAI 兼容端点。

### 10.2 边界与注意事项

- 运行 shell/file 工具具有用户权限，必须依赖审批模式和部署策略控制风险；
- Web Server 当前 README 明确提到 CSRF 仍是 MVP 限制；
- SQLite 存索引和聚合，文件层损坏或手工编辑错误仍可能影响恢复；
- 自我进化依赖 Benchmark 设计质量，低质量 rubric 会导致优化方向偏移；
- live-model e2e 依赖外部 API key 和供应商稳定性。

## 11. 总结

PenguinHarness 的本质是一套“可审计、可配置、可自我优化”的 Agent 运行平台。它把 Agent 执行内核放在 `packages/core`，用 OmniMessage 统一协议和 Trace；CLI、Server、Web、Desktop 都只是围绕同一内核的不同 Human 实现。文件层作为事实来源保存 Agent 行为、技能、评测和历史，Server 的数据库只负责索引与多用户运行态。

因此，该代码库适合用作：

1. 个人本地 AI Agent 工作台；
2. 团队内部 Web Agent 平台；
3. Agent SDK 与自动化应用底座；
4. 代码、数据分析、RAG、模型部署等任务型 Agent 的执行环境；
5. Agent Benchmark、评估和持续优化系统。
