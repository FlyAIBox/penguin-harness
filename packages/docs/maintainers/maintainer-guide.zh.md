# PenguinHarness Maintainer 手册

[English](maintainer-guide.en.md)

本手册是面向 `packages/core`、`packages/server`、`packages/web` 产品主链路负责人的代码事实地图。
它不进入公开文档站导航；内容可公开，但目标读者是 maintainer。

## 使用方式

当不同来源冲突时，按以下顺序判断：

1. 可复现的运行行为，以及保护该行为的测试；
2. 实现代码与已导出或线上传输的契约；
3. 公开文档；
4. 注释与历史说明。

冲突应被记录为文档债务或设计债务，不能把观察到的现状悄悄包装成设计意图。既有专题页继续承担协议细节：
`content/architecture.*.md`、`agent-loop.*.md`、`interfaces.*.md`、`message-flow.*.md`、
`sessions-and-traces.*.md`、`server-boot.*.md`、`web-app.*.md`。

## 一张图看懂系统

```text
浏览器
  React 状态 + localStorage
       │ REST 命令                     ▲ SSE OmniMessage + server_event
       ▼                               │
Server App（可热替换的业务代际）
  Hono 路由 → Service → SessionManager → ChannelHub
       │                 │                    │
       │                 ├─ SQLite 控制/索引/聚合面
       │                 └─ 内存态运行/审批/队列面
       ▼
Core SDK
  Agent → Session → ContextEngine
                    ├─ LLMInterface → AgentHub → Provider
                    └─ EnvironmentInterface → Tool / MCP / Subagent
       │
       └─ 文件面：Project 配置、Agent State、Trace、scratchpad、Workspace
```

系统有三条彼此独立的主骨架：

- **执行骨架**在 core：把 OmniMessage 输入变成模型请求、审批、工具执行、重试、压缩和流式输出；
- **常驻控制骨架**在 server：负责认证授权、Session 注册、Schedule、消息渠道、用量/错误记录和实时分发；
- **交互骨架**在 web：通过 REST 发命令，并用 Trace 历史与 SSE 实时尾部重建一致视图。

CLI 直接内嵌 core；Desktop 在 Electron 外壳中运行原样的 Server 和 Web App。两者都不是第二套引擎。

## 包与依赖边界

| 包 | 承担 | 关键边界 |
| --- | --- | --- |
| `core` | OmniMessage、Agent/Session 组装、上下文循环、LLM/Environment 契约、文件状态、Trace 恢复 | 通过 AgentHub 路由 Provider；不含 Hono、React、认证或多用户策略 |
| `server` | 进程生命周期、Runtime/Platform 分层、Hono API、SQLite、认证、Service、Scheduler、消息渠道、Terminal 传输、SSE | 只通过 `createAgent`、`Session.run`、`Session.compact` 调 core；不得重写运行循环 |
| `web` | 浏览器交互与渲染、路由级状态、草稿/偏好存储、流重建 | 以 type-only 方式引用 server DTO 和 core OmniMessage；只经 REST/SSE/WebSocket 通信 |
| `cli` | 终端 Human 实现与 Server 启动器 | 内嵌 core 或启动/import server，不形成另一套持久化模型 |
| `desktop` | Electron 生命周期、登录/关机/更新桥 | 运行原样的 Server 与 Web App |

最重要的公开缝隙：

- `@prismshadow/penguin-core`：SDK 总入口；
- `@prismshadow/penguin-core/interfaces`：LLM 与 Environment 契约；
- `@prismshadow/penguin-core/kernel`：Server/Web Platform 共用的 Park/boot/upgrade 小内核；
- `@prismshadow/penguin-server/api`：Web 以 type-only 方式消费的 DTO；
- OmniMessage：引擎、Trace、SSE、CLI、Web reducer 共用的消息信封。

## 运行时组装与所有权

### Process Runtime 与 App 代际

Server 刻意维护两种生命周期。

`server/src/app.ts` 的 `bootAppDeps` 组装 Process Runtime，持有每个进程只能有一个实例或必须跨热推送存活的对象：

- SQLite handle；
- 已解析的 Server 配置；
- `ChannelHub`；
- HMR host 与资源注册表；
- 进程级认证状态和本地 API token；
- 全局代理控制；
- 可选 Desktop service；
- 已加载的 Extension host。

`server/src/hmr/platform.ts` 的 `platformImpl.create` 创建可热替换的 App 代际。它认领 Runtime 能力，重建 Repository、认证策略、Service、`SessionManager`、Scheduler、消息桥和 Hono 路由。所有业务请求都经 HTTP seam 交给当前代际。

`server/src/hmr/capabilities.ts` 的能力握手按结构检查：Platform 必须认领正确 family 和成员集合。Runtime 缺失、部分兼容或不兼容时，新 App 在接收请求前就被拒绝。

### 热更新资源归宿

新增有状态能力时，必须为资源选择一种归宿：

| 归宿 | 当前例子 | Maintainer 规则 |
| --- | --- | --- |
| 交付/接管 | SQLite/config/channel/HMR/desktop 单例；接口兼容的 Terminal 进程 | 维持对象身份，或在兼容检查后按 handle 接管 |
| 暂停并重建 | Scheduler、消息连接、Service、Repository | 停止旧代际，从持久化意图重新构建 |
| 中断后按需重建 | Agent run、审批、缓存 Session Environment、后台命令 | 在时限内 drain；从 Trace 恢复，不依赖旧对象 |
| 明确短暂 | OAuth PKCE、扫码任务、Preview 签名 key | 重启或推送可使其失效；UI 必须支持安全重试 |

凡是影响 Platform 的改动，如果未在 `hmr/platform.ts` 中说明新资源归宿，就不能算完成。

## 数据架构

### 文件面：可编辑定义与可回放历史

数据根目录为 `PENGUIN_HOME`，默认 `~/.penguin/data`。

```text
<root>/
├── web.db                         # Server 控制/索引/聚合数据库
├── server.lock                    # 每个数据根只能有一个 Server
├── api-token                      # 本次启动的本地 API 凭证，0600
├── install-id                     # 稳定安装身份
└── <project>/
    ├── .project_config.toml       # 模型、凭证、默认值、命令策略；0600
    └── agents/<agent>/
        ├── agent_state/
        │   ├── system_config.yaml
        │   ├── AGENTS.md
        │   ├── .vault.toml        # 命令环境密钥；0600
        │   ├── skills/
        │   ├── memory/
        │   └── schedule/*.toml    # Schedule 声明式意图
        ├── traces/<date>/<session>_<index>.jsonl
        ├── scratchpad/<session>/  # 附件、GOAL.yaml、被截断工具输出全文
        ├── workspaces/
        ├── benchmarks/
        └── snapshots/
```

Core 对可变配置采用原子替换。Trace 是 append-only JSONL；Writer 串行追加，每条记录对应一次底层写入。宽容读取器会忽略截断尾行，并诊断文件中间的损坏行。

### SQLite 面：权威控制态、索引与聚合

`server/src/db/schema.ts` 中的记录分四类：

| 类别 | 表 | 权威性 |
| --- | --- | --- |
| 身份与授权 | `users`、`auth_sessions`、`projects`、`project_members` | SQLite 是唯一事实来源 |
| Session 控制/索引 | `agents`、`sessions`、`schedule_state`、`goal_state`、`messaging_bindings` | SQLite 对 Server/UI 控制态权威；Trace 对回放权威 |
| 可观测聚合 | `usage_records`、`error_records` | 运行时追加、查询的记录库 |
| 可重建缓存/偏好 | `trace_files`、`trace_sessions`、`ui_prefs`、`server_settings` | Trace 索引行可重建；偏好与设置对自身职责权威 |

`sessions` 行不是对话历史，而是 Server 的授权与产品索引：Project/Agent/模型/Workspace、审批和 thinking 设置、标题/归档/client 标志、Trace 是否存在、fork 计数和最近活跃时间。可执行模型上下文由 `Agent.resumeSession` 从最新 Trace shard 与当前 Project/Agent 配置重建。

SQLite 使用单个同步 `node:sqlite` 连接、WAL、外键和 busy timeout，符合单进程、本地优先的产品模型。`server.lock` 阻止两个 Server writer 和两个 Scheduler 同时占用一个数据根。

### 内存运行面

以下状态明确不持久化：

- 已加载 Session 对象与每 Session 的互斥 Promise 链；
- 当前 run/compaction 的 AbortController；
- 待审批、steering、follow-up 队列；
- 实时 partial fragment；
- SSE Channel buffer 和订阅者；
- 后台命令/Subagent 注册表；
- OAuth/扫码操作和 Preview token。

UI 不得假设这些状态能跨进程重启存活。如果产品要求持久化，应先定义磁盘格式和兼容策略，不能直接序列化实现对象。

### 浏览器数据面

浏览器在 `localStorage`/`sessionStorage` 中保存展示和草稿状态：语言、主题、当前 Project/Agent、分组与置顶、聊天草稿、Dock 布局、Composer 模式和 Terminal 选择。认证仍使用 HttpOnly Server Session Cookie；Project/Session 事实来自 Server。浏览器存储值均需校验，损坏时退回默认值。

## Server 启动顺序

`server/src/index.ts` 是启动流程目录：

1. 加载 `.env`；
2. 安装全局代理 dispatcher；
3. 解析进程配置；
4. 拒绝同一数据根上的第二个存活 Server；
5. 加载 Extension，各 Extension 失败相互隔离；
6. 打开 SQLite、发布 Runtime 能力、启动 packaged/pushed Platform；
7. 应用 SQLite 中保存的代理设置；
8. 组装 Runtime Hono shell；
9. seed admin 与首次登录流程；
10. listen 并挂接 Terminal WebSocket；
11. 安装信号与进程错误处理。

硬约束是：代理安装前不能发外部请求；单实例检查前不能打开数据库；Extension/能力注册前不能启动 Platform；业务面就绪前不能接收请求。

优雅关停会拒绝新任务、要求当前 App drain Session run、停止 listener、释放 HMR/资源和 Extension、关闭 SQLite，最后删除实例文件。SIGKILL 或断电会绕过该路径，下面的恢复规则仍必须成立。

## Task 端到端流程

### 1. 浏览器先建立一致读取路径

`useSessionStream` 先连 SSE，再取历史；历史未就绪时到达的事件先缓存。`GET /messages` 返回 Trace 支撑的尾窗口、实时 fragment 快照和 Channel cursor。Stream controller 去重重叠部分后进入 live 阶段。

### 2. 浏览器提交命令

`ChatPage` 通过 `POST /api/sessions/:id/tasks` 提交 Task；创建 Session 是另一请求。只有 Server 接受 Task 后才清空草稿。文件经校验后写入 Session scratchpad，并以附件路径行呈现给模型。

### 3. Server 串行化 Session 状态迁移

Route 先做廉价预检，随后 `SessionManager.startTask` 获取每 Session 的 Promise mutex。它按需加载/恢复 core Session，拒绝并发工作或排队 follow-up，把状态设为 running，先发布输入再发布状态，最后在后台 drive。

### 4. Core 启动并执行

第一次 `Session.run` 会延迟连接 MCP、解析 Tool、创建 LLM adapter 并写入启动记录。随后 `ContextEngine`：

1. 写入用户输入和 `request_begin`；
2. 流式输出 LLM fragment 与完整消息；
3. 每个完成的 tool call 只询问一次审批；
4. 并发执行允许的 Tool；
5. 保证每个已提交 tool call 恰有一个完整 output；
6. 下一轮请求前把 Tool 结果恢复为原 tool-call 顺序；
7. 某轮既无 tool call，也无 steering/后台通知注入时结束 Task。

完整消息和事件在进入输出流时写入 Trace。Partial fragment 和带 `origin` 的子 Session 消息不写入父 Trace；每个子 Session 有自己的 Trace，父 Trace 只存 Subagent 指针。

### 5. Server 分发并记录副作用

`SessionManager.drive` 把每条消息发布到 Session `Channel`，维护 live-tail 快照，记录 Token 用量和分类错误，注册子 Session，并在 run 边界更新 Session 索引。`finally` 中清理 live fragment、拒绝未决主 Session 审批、发布 idle，然后启动下一个 follow-up 或后台完成通知。

### 6. 浏览器归并消息流

Web reducer 聚合 partial，渲染 Tool/Subagent/Compaction/Usage，把流中的 `task_state` 视作权威状态，并在保证最终 delta 到达的前提下节流 React commit。人工审批与 abort/retry/steer/compact 动作都经 REST 返回 Server。

## 失败、中断与恢复

| 失败 | 行为 | 持久结果 |
| --- | --- | --- |
| 用户中断 | AbortSignal 传到 LLM/Tool；引擎闭合中断内容、写 `abort`，为下次 run 生成 carry-over | Trace 保存结构化收尾；恢复时尽可能重建 carry-over |
| 可重试 LLM 结果 | 引擎写带重试信息的 `request_end`，按有上限的指数退避等待；“立即重试”只跳过等待 | 每次尝试可观察；只有 completed 请求提交历史 |
| Fatal LLM 结果（含凭据失败） | 不自动重连 | 终态 `request_end` 与错误记录 |
| Tool 或注入 Environment 抛异常 | 边界收敛为恰好一条 fatal tool output | Trace/历史中的 tool-call 配对仍合法 |
| Compaction 失败 | 保留原 Context，阈值可在之后再次触发 | 记录失败 span，不轮转 Trace |
| SSE 断线 | 浏览器携 `Last-Event-ID` 重连；Server 从有界 ring replay | Buffer 命中无需落盘 |
| SSE Buffer miss 或 Server/Channel 重启 | Server 发 `resync_required`；浏览器重取 Trace 历史并对齐 live tail | Trace/历史重新成为基线 |
| Trace 追加时进程崩溃 | 宽容读取器只丢弃撕裂尾记录，并跳过已诊断坏行 | 可解析已提交历史仍可恢复 |
| 进程重启 | Session Runtime 按需从 Trace 重建；Scheduler/消息桥从持久意图重建 | 待审批/steering/follow-up 与 live fragment 丢失；孤儿 active Goal 在 SQLite 标为 aborted |
| Platform 热推送 | 兼容的 Terminal/Runtime 单例存活；Scheduler/消息桥重建；活动 Agent 工作被中断并 drain | Trace 是恢复边界；短暂流程重新开始 |

恢复要求原 Workspace 目录和模型配置仍存在，不会静默替换模型或 Workspace。

## 关键产品能力与归属

| 能力 | 主要归属 | 承重模块 |
| --- | --- | --- |
| Agent SDK 与可编程 Human 边界 | Core | `agent.ts`、`session.ts`、公开 barrel |
| Provider 无关模型执行 | Core + AgentHub | `llm/generative-model.ts`、接口契约 |
| 内置 Tool、MCP、审批、命令策略 | Core；Server 保存/注入策略 | `environment/`、`interfaces/`、Server approvals |
| Subagent 与后台工作 | Core 执行；Server 注册/实时转发；Web 拓扑 | `run-subagent`、SessionManager、聊天流模型 |
| Context 压缩与恢复 | Core | `context-engine.ts`、`trace/` |
| 多用户 Project 与角色 | Server | Auth/Project service 与 SQLite repo |
| Goal Mode 与 Schedule | Core Goal 协议 + Server 编排 | `core/goal`、`server/runtime/scheduler.ts`、Goal repo |
| 消息渠道绑定 | Server | Messaging bridge/connector 与 `messaging_bindings` |
| Web 实时对话 | Server + Web | Channel/SSE route、Stream controller/reducer |
| Usage、Cost、Error、Trace 分析 | Server + Web | Recorder/Service/Repo 与 Usage/Trace 页面 |
| 可热分发业务 Platform | Core kernel + Server HMR | `core/kernel`、`server/hmr` |
| Terminal、文件、Preview、Machines | Server + Web | Terminal/Service/Route 与 Feature 页面 |

## 改动影响地图

审核跨层改动时，逐项走对应行：

| 改动 | 必须联查 |
| --- | --- |
| OmniMessage payload/event | Core builder/type/Trace resume、Server watcher/channel/API DTO、Web reducer/render、公开协议文档 |
| Session 生命周期或状态 | Core Session/Engine、Server SessionManager/Route/SQLite 行、用户和 Session SSE、Web stream/list store |
| Tool 契约 | Interface、Environment 收尾、审批策略、AgentHub 转换、Web Tool card、Trace replay |
| Project/Agent/Trace 磁盘格式 | Reader/Writer、CLI/Server 调用者、重置/迁移选择、兼容期限、双语文档 |
| SQLite schema | Schema 与 `openDatabase` 升级行为、Repo、删除顺序、重启测试 |
| HMR capability/resource | 能力描述、活对象成员检查、park/adopt/dispose 归宿、回滚/drain 测试 |
| REST DTO 或 Route | Server API type、Route/Service/Auth 检查、Web type-only endpoint wrapper 与消费者 |
| SSE 传输 | Channel Buffer/Replay、Route 快照顺序、Live-tail cursor、Web connect-first controller 与 resync 测试 |

## 验证地图

选择真正能因契约退化而失败的最窄证据：

- Core 循环/恢复：`packages/core/test/` 中 `engine`、`resume`、`compaction`、`subagent`、`environment` 等聚焦测试；
- Server Session/SSE/重启：`session-manager`、`sse-stream`、`messages-live`、`session-state-events`、`db-upgrade`、`park-quiesce` 及对应 Route 测试；
- Web 重建：`stream-controller`、`stream-model`、Chat feature 测试；交互面广泛变更再跑整个 Web package；
- Core 导出类型变化：先 build 与全仓 typecheck，再跑测试；
- 仅文档变化：format check + docs test；新增实现结论仍需跑对应行为测试。

手工验证一律使用隔离的 `PENGUIN_HOME`，绝不能把开发进程指向 `~/.penguin/data`。

## Maintainer 风险表

以下是维护风险，不等于已经存在用户可见缺陷。

| 优先级 | 风险 | 证据 | 建议动作 |
| --- | --- | --- | --- |
| 高 | 磁盘兼容策略分散在宽容 Reader、`ensureColumn` 与明确拒绝旧格式的分支中，没有统一版本迁移账本 | `core/state`、`core/trace`、`server/db/database.ts` | 稳定版前盘点全部持久格式，为每项指定 owner/version/兼容期限并补升级 fixture |
| 高 | 实时正确性横跨 Trace、内存 live fragment、Channel replay、REST 快照与 Web reducer | `channel.ts`、`live-tail.ts`、messages route、stream controller | 持续维护 connect-before-history、Buffer 淘汰、Channel epoch 变化、流中刷新和重启的故障注入测试 |
| 高 | 热推送资源生命周期面很大；未分类资源可能泄漏、双重持有或被不兼容接管 | `hmr/platform.ts`、`capabilities.ts`、Kernel upgrade 测试 | 每个 HMR 相关评审强制写明 delivered/suspended/aborted/ephemeral 归宿 |
| 中 | Credential 与消息渠道 Secret 明文落盘，主要依赖文件权限、API 掩码和本机信任 | Project config、Agent Vault、`messaging_bindings.config_json` | 写清威胁模型；远程/多租户部署前决定是否需要 Keychain 或信封加密 |
| 中 | 本地优先单进程使用同步 SQLite，且关键编排模块较大 | `db/database.ts`、`app.ts`、`session-manager.ts`、`context-engine.ts` | 明示规模假设；提高并发或放到远程/共享文件系统前先测 event-loop 延迟 |
| 中 | 部分用户意图刻意短暂：审批、steering、follow-up queue、活动 Goal runner、OAuth/扫码任务 | SessionManager 与 Platform 重建 | 在产品文案和测试中明确重启语义；只有先定义冲突/回放规则后才持久化 |
| 中 | SQLite 同时保存权威控制事实和可重建索引，容易让“事实来源”描述漂移 | Schema、Trace index、Project/Session service | 维护本手册的所有权表，拒绝“SQLite 只是缓存”这类笼统描述 |

## 产品技术负责人前 30 天

1. 用隔离数据根复现启动、一次 Task、一次 Tool 审批、abort/retry、重启/resume；
2. 从每个验证组各读一个测试，并追到生产缝隙；
3. 端到端负责一个小型跨层改动，覆盖 DTO、恢复行为、Web resync 和双语文档；
4. 把高优先级风险变成明确团队决策或跟踪事项，不从大范围重构开始。

## 证据基线

本版于 2026-08-29 对照实现和聚焦测试检查。主要入口：

- Core：`core/src/index.ts`、`agent.ts`、`session.ts`、`engine/context-engine.ts`、
  `environment/environment.ts`、`trace/`、`state/paths.ts`；
- Server：`server/src/index.ts`、`app.ts`、`hmr/platform.ts`、`hmr/capabilities.ts`、
  `runtime/session-manager.ts`、`runtime/channel.ts`、`db/schema.ts` 与 Session routes；
- Web：`web/src/app.tsx`、`router.tsx`、`api/`、`features/chat/use-session-stream.ts` 与
  `lib/omni/stream-controller.ts`。
