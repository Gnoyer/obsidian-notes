---
title: "OpenCode学习"
domain: 01-技术体系
category: Agent
tags:
  - ai
  - agent
  - opencode
status: refined
source: yuque
updated: 2026-12-15
---

# OpenCode学习

> [!abstract] 10 秒速览
> 1. **薄骨架 + 厚护栏**：AI Coding Agent 的核心 ReAct 循环不到 100 行，真正决定生产可用性的是配置、模型适配、权限门禁、MCP/LSP 治理与上下文压缩等工程护栏。
> 2. **能力分层边界**：开放域意图理解与动态纠偏交给 LLM；安全门禁、死循环熔断、资源树回收、事实回读验证（`effectVerified`）必须由确定性运行时代码兜底。
> 3. **配置与引擎解耦**：Agent 是纯声明式配置，Session 才是统一 ReAct 引擎；配合 `prune + compaction` 双层压缩与 `SessionInbox`（`steer` / `queued` / `control`）实现无竞态人机异步协作。
> 4. **平台化演进规律**：先发产品（Claude Code）靠单进程+外挂协议快跑，后发重写版（OpenCode v2 / Codex）直接确立 Daemon + 协议层 + 薄客户端架构；端侧 OSAgent 则通过 `DirectPhrase` + 四重防污染闭环兼顾低延迟与安全。

## OpenCode 与主流 AI Coding Agent 架构完整学习笔记

**学习范围**：OpenCode 源码导读全 8 章（Config / Provider / Permission / MCP / LSP / Agent / Command / CLI） + <code>anomalyco/opencode</code> 最新 v2 源码演进审计 + 主流 Agent（Claude Code / Gemini CLI / Codex）横向对比 + 本机 <code>osagentproject</code>（Android OS Agent）架构对照。**整理时间**：2026-12-04**阅读定位**：面向架构理解与工程复盘。完整记录核心概念、模块职责、主流程、协议样例、工程护栏、演进脉络与设计权衡，方便日后设计或评审 Agent 系统时直接查阅。

---
## 零、全局总览：理解 AI Agent 架构的底层坐标系

### 1. 一句话看透 Agent 工程：薄骨架 + 厚护栏

如果只看“最小可运行 Demo”，一个 AI Coding Agent 的核心代码其实不到 100 行：把用户输入和工具列表发给大模型 → 解析模型返回的 <code>tool_call</code> → 执行本地工具 → 把结果拼回对话历史 → 循环直到模型不再调用工具。

但从 Demo 到真正可用的生产级 Agent，代码量和复杂度会暴涨两个数量级。**真正拉开差距的从来不是那个 **<code>**while**</code>** 循环，而是围绕循环建立的工程护栏**：

* 如何在企业策略、项目配置、用户偏好之间合并配置而不冲突？
* 如何在不同厂商的大模型 API、思考块、工具格式、错误码之间做无感切换？
* 如何在工具执行前拦截高危操作，同时支持人工异步审批和持久化授权？
* 如何接入成百上千个外部 MCP 工具，并防止僵尸进程、网络抖动、鉴权泄露拖垮系统？
* 如何避免模型在长对话里把上下文撑爆、陷入死循环、或者工具参数少个引号就整轮崩掉？
* 如何支持多端（TUI / IDE / Desktop / 无头 CI）、中途插话纠偏、以及后台并发子任务？

换句话说：**Agent 架构 = 极薄的推理循环骨架 + 极厚的真实世界工程治理层。**

### 2. 三个必须分清的边界：业务、产品、技术

在对比不同 Agent（OpenCode、Claude Code、Gemini CLI、Codex、以及自研端侧 OSAgent）时，经常会看到“同一个问题各家做法完全不同”。很多分歧不是技术优劣，而是三层边界不同：

| **层次** | **回答的问题** | **在 Agent 中的典型体现** |
| :--- | :--- | :--- |
| **业务层** | 在什么场景解决什么核心问题？ | 桌面端编程助手（写代码/跑测试） vs 端侧 POS/Android OS Agent（语音控设备/离线可用/低延迟） |
| **产品层** | 给用户什么交互体验与安全默认值？ | 终端单进程极致流畅 vs 多端同步；权限默认询问还是允许自动编辑；命令用 Markdown 还是 TOML |
| **技术层** | 用什么架构和机制把产品承诺落地？ | C/S Daemon、SSE、JSON-RPC、SQLite Inbox、Effect Fiber、AIDL、Room 本地缓存 |

### 3. 能力归属：哪些靠 LLM 内化，哪些必须由运行时强制兜底？

> [!warning] 架构避坑：不要把安全底线写在 System Prompt 里
> 做 Agent 设计时最容易犯的错误，就是把“安全底线”和“确定性约束”全写在 System Prompt 里指望模型自觉遵守。Prompt 是概率性的，底线必须由运行时代码（Harness）强制拦截。

两者的合理分工是：

* **交给 LLM 内化的能力（概率性、开放域）**：
  * 理解模糊自然语言意图、拆解复杂任务；
  * 阅读代码与报错信息，根据每一步工具返回的真实结果动态调整策略；
  * 决定调用哪个工具、传什么参数、何时停止探索并开始修改。
* **必须由运行时（Harness）强制兜底的能力（确定性、底线型）**：
  * **安全门禁**：权限校验（<code>allow</code>/<code>ask</code>/<code>deny</code>）、目录/沙箱边界、离线门禁、敏感文件保护（如 <code>.env</code>）；
  * **稳定性保护**：死循环检测（Doom Loop）、超时与分类重试、工具参数自动修复、并发串行化；
  * **资源与上下文治理**：Token 估算与上下文压缩、子进程树回收、会话状态持久化；
  * **事实校验**：硬件执行结果回读验证（如端侧 <code>effectVerified</code>）、真实编译器/测试运行结果校验。

### 4. 基础补充：Token 是怎么计算的？

上下文压缩、计费统计、窗口上限保护都依赖 Token 计算，工程上通常分两套来源：

1. **权威值（事后精确）**：每次调用大模型 API 后，响应体中的 <code>usage</code> 字段（<code>input_tokens</code>、<code>output_tokens</code>、<code>cache_read_tokens</code>、<code>cache_write_tokens</code>）是服务端真实计费口径，用于精确记账和判断当前上下文水位。
2. **估算值（事前快速）**：发请求前或做本地裁剪时，无法等服务端返回，会用本地 Tokenizer（如 tiktoken）或经验字节/字符比例（英文约 4 字符/token，中文约 1–2 字符/token）做快速估算，用来提前触发 <code>prune</code> 或 <code>compaction</code>。

### 5. 八大核心模块全景分层图

```mermaid
flowchart TD
    L4["第 8 章：CLI / TUI / IDE / Desktop / Headless（交互与展示层）<br/>薄客户端：命令解析、输入采集、SSE 事件订阅、语义化工具结果渲染"]
    subgraph L3["核心编排与命令层"]
        M6["第 6 章：Agent & Session（核心编排引擎）<br/>ReAct 主循环、Runner 串行化、Inbox/Steer<br/>双层压缩（Prune + Compaction）、子代理"]
        M7["第 7 章：Command & Skill<br/>本地控制命令 vs 模板命令<br/>参数/Shell/引用展开与合流"]
    end
    subgraph L2["能力与治理层"]
        M3["第 3 章：Permission<br/>权限规则与异步审批门禁"]
        M4["第 4 章：MCP<br/>外部工具 / OAuth / 连接池"]
        M5["第 5 章：LSP<br/>代码语义与诊断闭环"]
    end
    subgraph L1["基础底座层"]
        M1["第 1 章：Config（多层配置与 Schema 校验）"]
        M2["第 2 章：Provider（多厂商模型适配、消息标准化、流式协议与错误分类）"]
    end

    L4 --> M6
    L4 --> M7
    M7 --> M6
    M6 --> M3
    M6 --> M4
    M6 --> M5
    M3 --> M1
    M4 --> M1
    M5 --> M1
    M6 --> M2
```

---
## 第一章：Config（配置系统）

### 1. 核心定位与前置概念：什么是 Zod Schema？

配置系统是整个 Agent 的“宪法”：模型选择、API Key 引用、权限规则、MCP 服务列表、自定义命令、Agent 角色、LSP 开关全部从这里流入。

在 TypeScript 生态（包括 OpenCode 早期版本）中，配置校验最常用 **Zod Schema**：

* **解决的核心痛点**：TypeScript 的 <code>interface</code>/<code>type</code> 只在编译期存在，运行时读入用户的 JSON 配置文件后，类型检查就消失了；如果用户写错字段名或类型，程序会在深层逻辑里莫名崩溃。
* **Zod 的价值**：写一份 Schema，**同时获得两件事**——① 运行时校验与自动填充默认值、给出人类可读的字段级报错；② 通过 <code>z.infer<typeof Schema></code> 自动推导静态 TypeScript 类型，保证“文档/校验/代码类型”永远一致（Single Source of Truth）。
* **最新演进**：OpenCode v2 全面迁移至 **Effect 生态**，配置与核心契约由 Zod 升级为 **Effect Schema**（思路完全一致，只是与 Effect 的错误处理、依赖注入深度统一）。

### 2. OpenCode 配置系统的 5 个核心机制

1. **6 层优先级体系（由低到高逐层覆盖）**：
   * 典型层级：内置默认值 → 远端/系统级托管配置 → 用户全局配置（<code>~/.config/opencode/...</code>）→ 项目级共享配置（<code>opencode.json</code>）→ 项目本地/私有覆盖 → 环境变量与 CLI 启动参数。
   * **安全例外**：企业托管策略（Managed Policy）通常处于最高层，防止项目里的恶意配置文件反向覆盖企业安全红线。
2. **JSONC 解析与变量替换**：
   * 允许写注释与尾逗号（JSONC），极大提升人工编辑体验；
   * 支持 <code>{env:API_KEY}</code>、<code>{file:./prompt.md}</code> 等占位符替换，既避免把密钥硬编码进仓库，也方便把长段 Prompt 拆成独立 Markdown 文件维护。
3. **深度合并（Deep Merge）与数组语义**：
   * 普通嵌套对象做**深度合并**（项目配置只改 <code>model</code>，不会抹掉用户全局配置里的 <code>mcp</code>）；
   * 数组字段不能一刀切：例如“禁用工具列表/忽略路径”通常需要**追加去重**，而“明确指定的模型回退链”可能需要**整体覆盖**，必须按字段语义定制合并规则。
4. **严格校验与可读报错**：
   * 启动时即校验，遇到未知字段或非法枚举立即指出具体文件路径和 JSON 路径，避免静默失效。
5. **配置重载（Reload）生命周期**：
   * 修改配置后支持重新解析与分发，配合状态缓存失效，使新权限或新 MCP 配置生效。

### 3. 三大主流 Agent 配置设计对比与 9 大决策点

对比 OpenCode、Claude Code 和 Gemini CLI 的官方配置体系，可以发现各家虽形态不同（JSONC / JSON / Markdown / TOML），但本质都在回答同一套 **9 大配置设计决策点**：

| **决策点** | **核心权衡** | **主流代表做法** |
| :--- | :--- | :--- |
| **1. 文件格式** | 机器解析友好 vs 人类手写友好 | OpenCode 用 JSONC；Claude Code 配置用 JSON、命令/技能用 Markdown+Frontmatter；Gemini CLI 配置用 JSON、命令用 TOML |
| **2. 作用域层级** | 团队共享 vs 个人私有 vs 企业管控 | 普遍形成 <code>Enterprise Managed > Local > Project > User > Default</code> |
| **3. 合并语义** | 防止覆盖丢失 vs 防止旧配置甩不掉 | 对象深合并；数组按字段区分追加/覆盖/去重 |
| **4. 密钥管理** | 绝对不能明文提交 Git | 环境变量引用 + 独立 Credential Store（Keychain/本地加密存储） |
| **5. 校验严格度** | 早失败（Fail-fast） vs 容错降级 | 关键安全/权限字段严格失败，非核心展示字段可降级告警 |
| **6. 策略锁定** | 下层能否放宽上层安全限制？ | 企业/托管策略具备“不可降级”特权 |
| **7. 静态配置 vs 动态状态** | 配置文件给人改，运行状态给程序写 | 静态声明放 JSON/YAML；会话历史、记忆、永久授权放 SQLite |
| **8. 热更新粒度** | 立即生效 vs 下一轮/下一次会话生效 | 避免在一次 Tool Call 执行中途切换配置造成状态不一致 |
| **9. 复用策略** | 造轮子还是用现成库？ | 解析器/Schema 校验复用成熟库，但分层优先级与业务合并必须自研适配 |

---
## 第二章：Provider（模型与协议适配层）

### 1. 核心职责

大模型生态碎片化非常严重：OpenAI（Chat Completions / Responses API）、Anthropic（Messages API + Thinking Block + Cache Control）、Google（Gemini API）、Bedrock/Vertex 云托管、以及各类兼容 OpenAI 格式的本地/中转服务，在鉴权、流式事件、工具调用格式、错误码上处处不同。

**Provider 层的唯一使命，就是把这些差异全部吸收在底层，向上层 Session 暴露一个干净、统一的流式推理与工具调用接口。**

### 2. 导读版核心架构与关键流水线

1. **模型元数据中心（**<code>**models.dev**</code>**）**：
   * 不靠硬编码维护几百个模型的参数，而是通过元数据目录统一描述每个模型的：<code>contextWindow</code>（上下文上限）、<code>maxOutput</code>、是否支持 <code>tool_call</code> / <code>reasoning</code> / <code>attachment</code>、以及输入/输出/缓存单价。
   * 这些元数据直接驱动后续的 Token 计费、上下文压缩阈值计算、以及 UI 能力展示。
2. **多通道鉴权与工厂创建**：
   * 统一聚合环境变量、本地 Auth 文件、OAuth 登录态、云厂商 SDK 凭据，通过 <code>CUSTOM_LOADERS</code> 为特殊厂商做定制化初始化。
3. **消息标准化（**<code>**ProviderTransform.message**</code>** / **<code>**normalizeMessages**</code>**）**：
   * 这是极易踩坑的“脏活累活”：
     * Anthropic 要求 <code>user</code> / <code>assistant</code> 严格交替，且 <code>tool_use</code> 必须紧跟对应的 <code>tool_result</code>；
     * 某些厂商不支持空文本块或连续多个 System Message；
     * 跨模型切换会话（例如前半段用 Claude、后半段切 GPT）时，需要剥离或转译厂商专属的 Reasoning/Thought 签名块。
4. **精细错误分类与流式超时保护**：
   * 将各家千奇百怪的 HTTP 状态码和报错体归一为有限几类：可重试（429 限流、502/503/504、连接断开）、上下文超长（触发自动 Compaction）、鉴权/余额不足（立刻终止并提示用户）、非法参数。
   * SSE 流式响应必须配**首包超时与包间空闲超时**，防止服务端“假死不断连”导致整个 Session 永久卡死。
5. **实例与状态缓存**：
   * 避免每轮对话重复拉取元数据和重建 HTTP Client。

### 3. 最新演进（OpenCode v2 审计）：为什么脱离 Vercel AI SDK 封装？

在导读对应的旧版本中，OpenCode 在 <code>packages/opencode/src/provider/</code> 里重度依赖 **Vercel AI SDK** 作为统一适配层。但在最新的 <code>anomalyco/opencode</code> 架构中，发生了重大转向：

* **自研原生协议包 **<code>**@opencode/ai**</code>：直接实现主流厂商模块与共享线协议，仅将旧 <code>AISDK</code> 保留为兼容兜底路径。
  * **原因**：Coding Agent 对底层协议的细节控制极深（Prompt Caching 精确打点、Thinking/Reasoning 原始块保留、细分流式状态、定制重试与取消信号），第三方通用 SDK 往往落后于厂商最新特性，且抽象泄漏严重。
* **Core 层职责拆细**：原本一个大 <code>provider/</code> 被拆成 5 个职责单一的模块——<code>Provider</code>（厂商定义）、<code>Model</code>（模型实体）、<code>ModelResolver</code>（默认/回退模型解析）、<code>Credential</code>（统一凭据管理）、<code>Integration</code>（外部集成）。

---
## 第三章：Permission（权限与安全护栏）

### 1. 核心职责

Agent 一旦拥有 <code>bash</code>、<code>edit</code>、<code>write</code>、<code>webfetch</code> 和各种 MCP 工具，就等于拿到了操作用户本机和外部服务的钥匙。**Permission 层是工具真正产生副作用之前的最后一道确定性闸门。**

### 2. OpenCode 权限系统的核心机制

1. **三元组规则模型**：
   * 每条规则由 <code>(action, resource, effect)</code> 构成：
     * <code>action</code>：动作类型（如 <code>read</code>、<code>edit</code>、<code>bash</code>、<code>external_directory</code>、<code>mcp:*</code>）；
     * <code>resource</code>：匹配目标（支持 glob 通配符，如 <code>*.env</code>、<code>git push *</code>）；
     * <code>effect</code>：决策结果——<code>allow</code>（放行）、<code>ask</code>（挂起询问用户）、<code>deny</code>（直接拒绝）。
   * **匹配语义**：采用 **last-match-wins（后匹配覆盖先匹配）**，这样用户可以在通用规则后面追加更具体的例外规则；如果所有规则都不命中，默认兜底为 <code>**ask**</code>（最小权限原则）。
2. **异步挂起与恢复（**<code>**Deferred**</code>** + 事件总线）**：
   * 这是非常经典的异步编排模式（类似 Kotlin 的 <code>CompletableDeferred<PermissionReply></code>）：
     1. 工具执行前调用 <code>Permission.ask(...)</code>；
     2. 权限服务生成一个唯一的 <code>requestID</code>，创建一个未完成的 <code>Deferred</code> 挂起当前工具协程/Promise；
     3. 通过事件总线向客户端推送 <code>permission.asked</code> 事件（携带工具名、参数预览、Diff 等）；
     4. 用户在 TUI/IDE/桌面端做出选择后，客户端调用回复接口，<code>Deferred.complete(reply)</code> 唤醒等待中的工具继续执行或抛出拒绝异常。
3. **三种回复与工程体验优化**：
   * <code>once</code>：仅放行这一次调用；
   * <code>always</code>：放行本次，并将对应模式写入**项目级 SQLite 持久化**，后续同类操作自动放行；
   * <code>reject</code>：拒绝本次调用，并把“用户拒绝了该操作”作为工具结果反馈给大模型，让模型调整方案。
   * **批量审批与级联拒绝（Cascade Reject）**：当模型一轮并行发出多个工具调用时，允许批量处理；如果用户拒绝了一个关键前置操作，可级联拒绝同批次相关操作，避免用户被连续弹窗轰炸。

### 3. 三大主流 Agent 权限模型横向对比

| **对比维度** | **OpenCode** | **Claude Code** | **Gemini CLI** |
| :--- | :--- | :--- | :--- |
| **规则优先级算法** | **Last-match-wins**（后写覆盖先写，直觉简单） | **固定安全优先级 **<code>**deny → ask → allow**</code><br/>（<code>deny</code><br/> 永远最高，防误放行） | **分层策略引擎（Policy Engine）**，带显式数值 priority 与层级隔离 |
| **运行模式联动** | 绑定到不同 Agent 角色（如 <code>plan</code><br/> 只读、<code>build</code><br/> 可写） | 独立的 **Permission Modes**（默认询问 / Auto-Edit / Plan / Bypass） | **Mode-aware Rules**，同一条规则可声明在哪些模式下生效 |
| **拒绝时的交互反馈** | 返回拒绝结果，模型自行重规划 | 支持 **Comment-on-Prompt**（拒绝时直接附带一句话指导，如“别改这个文件，去改另一个”） | 细粒度确认 + 内联命令（如 <code>!{cmd}</code><br/>）独立过策略门禁 |
| **设计取舍** | 配置灵活、结构简洁 | **安全性最保守**（<code>deny</code><br/> 绝对优先）+ 审批交互体验最顺滑 | 面向企业治理，规则表达力和可审计性最强 |

---
## 第四章：MCP（Model Context Protocol，外部工具扩展）

### 1. 核心职责

如果说内置工具（<code>read</code>/<code>edit</code>/<code>bash</code>/<code>grep</code>）是 Agent 的“手脚”，那 **MCP** 就是 Agent 的“USB-C 标准接口”：任何外部系统（GitHub、Figma、数据库、ADB、内部运维平台）只要实现一套 MCP Server，就可以被所有支持 MCP 的 Agent 即插即用，不必为每个 Agent 重复写适配代码。

### 2. 核心架构与完整主流程

1. **Server 发现与信任门禁**：
   * 从 Config 聚合所有声明的 MCP Server；
   * 项目级配置中声明的本地 <code>stdio</code> 命令具有任意代码执行风险，因此必须先经过**工作区信任（Workspace Trust）**与权限策略校验，未授权绝不自动拉起。
2. **三种传输协议（Transport）**：
   * <code>**stdio**</code>：本地拉起子进程，通过标准输入/输出收发 JSON-RPC 2.0 消息（最常见，适合本机工具如 ADB、本地脚本）。
   * <code>**StreamableHTTP**</code>：新一代远端传输协议，基于标准 HTTP 请求 + 可选流式响应，更适配云端网关与负载均衡。
   * <code>**SSE**</code>**（Server-Sent Events）**：旧版远端传输协议；工程上通常先尝试 <code>StreamableHTTP</code>，失败后再自动降级到 <code>SSE</code>。
3. **并行初始化与故障隔离**：
   * 启动时并行连接所有已启用的 MCP Server，**每个 Server 独立捕获异常**——某一个远端服务宕机或超时，只能把它自己标记为失败，绝不能阻塞整个 Agent 启动。
   * 使用 **5 状态联合类型（Discriminated Union）** 清晰建模连接状态（如 <code>connected</code>、<code>disabled</code>、<code>failed</code>、<code>needs_auth</code>、<code>needs_client_registration</code>），UI 和调度器据此精确提示或引导重连。
4. **工具发现与桥接（**<code>**listTools**</code>** → **<code>**convertMcpTool**</code>**）**：
   * 连接建立后调用 <code>listTools</code> 拉取工具清单；
   * **命名防冲突**：统一映射为 <code><serverName>_<toolName></code>（或带前缀命名空间），避免不同 Server 提供同名工具（如都叫 <code>search</code>）；
   * **Schema 透传**：将 MCP 工具的 JSON Schema 原样透传给大模型作为函数参数定义；
   * **长任务与热更新**：支持 <code>resetTimeoutOnProgress</code>（只要 Server 持续上报进度通知就刷新超时计时器，避免长任务被误杀）和 <code>tools/list_changed</code> 通知（远端工具列表变化时自动刷新）。
5. **递归进程树清理（**<code>**stdio**</code>** 专属坑点）**：
   * 本地 <code>stdio</code> 启动的进程往往会再派生子进程（如 <code>npx</code> → <code>node</code> → 实际服务）。退出时如果只 <code>kill</code> 父进程，孙进程会变成孤儿/僵尸进程长期占内存或锁端口。
   * 正确做法是**从叶子节点到根节点递归清理整个进程树**（先发 <code>SIGTERM</code> 优雅退出，超时再 <code>SIGKILL</code>）。

### 3. 两个关键基础设施概念：Effect Service 与 OAuth 2.0 + PKCE

1. **什么是 Effect Service（OpenCode v2 广泛采用）？**
   * 可以类比成 Android 里的 **Hilt/Dagger（依赖注入） + Coroutine Scope（资源生命周期） + Sealed Result（类型安全错误）** 三合一：每个核心服务（Config、MCP、Session）都声明自己的依赖、可能抛出的类型化错误以及获取/释放资源的 Scope，退出时自动按序清理连接和子进程。
2. **OAuth 2.0 + PKCE 在 CLI 里如何工作？**
   * **为什么 CLI 必须用 PKCE？** 桌面/终端应用无法安全藏住 <code>client_secret</code>（反编译即可拿到）。PKCE 的核心是**单向哈希承诺（不是加密）**：
     1. 客户端本地生成随机高熵字符串 <code>code_verifier</code>；
     2. 计算 <code>code_challenge = Base64URL(SHA256(code_verifier))</code>，随授权跳转发给认证服务器；
     3. 用户在浏览器完成登录后，认证服务器把授权码 <code>code</code> 重定向回 CLI；
     4. CLI 拿 <code>code</code> + 原始 <code>code_verifier</code> 去换 Token；服务器重新算一遍 SHA-256 核对是否等于当初的 <code>code_challenge</code>。即使 <code>code</code> 被恶意软件中途截获，没有原始 <code>code_verifier</code> 也换不到 Token。
   * **为什么 CLI 要启动一个临时 **<code>**localhost**</code>** HTTP 服务？** 浏览器授权完必须通过 HTTP 重定向（<code>http://127.0.0.1:<port>/callback?code=...</code>）把 <code>code</code> 交回给本地 CLI；拿到 <code>code</code> 后立刻关闭临时端口。
   * **拿到 Token 之后的安全防线**：Token 存入系统 Keychain / 加密凭据库，绝不写进明文配置文件或日志，并配合短有效期 + Refresh Token 轮换。

### 4. 最新演进（OpenCode v2 审计）

导读版里的 MCP 只有 4 个文件；最新 <code>anomalyco/opencode</code> 已演进为 12 个文件的生产级平台基础设施，三大跃升如下：

1. **沙箱与跨工作区连接池（**<code>**stdio.ts**</code>** + **<code>**pool.ts**</code>**）**：支持在沙箱/远端环境拉起 <code>stdio</code> 服务，并在多个工作区/会话间复用 MCP 连接，避免重复启动开销。
2. **自愈韧性层（**<code>**connection.ts**</code>** + **<code>**resilience.ts**</code>**）**：断连后自动重连 + 指数退避，并引入 **30 天工具列表缓存**——即使刚启动或短暂断网，也能秒级恢复工具元数据。
3. **能力全覆盖与基础设施抽离**：OAuth（支持 DPoP/CIMD）与 <code>Credential</code> 抽离为全平台复用模块；除 <code>tools</code> 外，完整支持 MCP 的 <code>resources</code>、<code>prompts</code> 和 <code>skills</code>。

---
## 第五章：LSP（Language Server Protocol，代码语义与诊断）

### 1. 用 IDE 类比理解 LSP：它到底是什么、怎么用？

在 Android Studio 或 VS Code 里，你写代码时立刻出现的**红色波浪线报错、Cmd+Click 跳转到定义、鼠标悬停看类型签名、查找所有引用**，背后都不是编辑器自己写的语法解析器，而是一个常驻后台的 **Language Server（语言服务器）**。编辑器和语言服务器之间通过 **JSON-RPC 2.0** 通信，这套标准协议就是 **LSP**。

在 Coding Agent 里接入 LSP，相当于给原本只会用 <code>grep</code> 肉眼翻文本的 Agent 装上了 **IDE 的大脑**，它承担两种角色：

* **角色一（被动自动质检员）**：Agent 每次编辑完代码，系统自动通知 LSP，把编译/类型报错直接喂回给模型，模型立刻自修，不用等人工或跑整套重型构建才发现拼写/类型错误。
* **角色二（主动代码导航工具）**：模型主动调用“查定义 / 查引用 / 查符号”，精准跳到跨文件实现，避免大量盲目 <code>grep</code> 和全文件读取浪费 Token。

### 2. LSP 的输入与输出长什么样？（JSON-RPC 2.0 实例）

**① 主动查询定义（**<code>**textDocument/definition**</code>**）**：
```plain
// Agent -> Language Server（请求：第 42 行第 18 列这个符号定义在哪？）
{
  "jsonrpc": "2.0",
  "id": 7,
  "method": "textDocument/definition",
  "params": {
    "textDocument": { "uri": "file:///repo/src/session.ts" },
    "position": { "line": 42, "character": 18 }
  }
}

// Language Server -> Agent（响应：精确文件路径与行列范围）
{
  "jsonrpc": "2.0",
  "id": 7,
  "result": [
    {
      "uri": "file:///repo/src/permission.ts",
      "range": { "start": { "line": 15, "character": 2 }, "end": { "line": 15, "character": 20 } }
    }
  ]
}
```

**② 编辑后自动诊断（**<code>**didChange**</code>** → **<code>**publishDiagnostics**</code>**）**：Agent 修改文件后，运行时发送 <code>textDocument/didChange</code>（或 <code>touchFile</code>），语言服务器异步推回 <code>textDocument/publishDiagnostics</code>（包含错误行列、严重级别、报错文案）。OpenCode 不会把冗长的原始 JSON 扔给模型，而是格式化为极简文本附在工具结果末尾：

ERROR \[42:18] Property 'userId' does not exist on type 'SessionInfo'.

### 3. 三层架构与 4 大核心工程设计

* **三层拆分**：<code>index.ts</code>（路由与生命周期管理）、<code>client.ts</code>（JSON-RPC 通信封装）、<code>server.ts</code>（内置 30+ 语言服务器启动配置表）。
* **4 大工程优化**：
  1. **按 **<code>**(root, serverID)**</code>** 懒加载与多项目隔离**：通过 <code>NearestRoot</code> 查找最近的工程标记文件（如 <code>package.json</code>、<code>go.mod</code>、<code>Cargo.toml</code>），在 Monorepo 中按子项目根路径隔离实例，且按需用到某语言才启动。
  2. **并发去重（**<code>**spawning**</code>**）与熔断（**<code>**broken**</code>**）**：多个文件同时触发同一语言时合并为一次启动；若某 Server 反复崩溃或环境缺失，标记为 <code>broken</code> 熔断，不再每次编辑都拖慢流程。
  3. **150ms 防抖 + 3s 超时**：高频连续修改时合并诊断等待；单次等诊断最多 3 秒，超时即放行，保证交互流畅。
  4. **自动下载与关闭开关**：内置常见语言服务器自动下载能力，同时允许离线/内网环境通过配置关闭。

### 4. 复杂项目下的现实痛点与“有/无 LSP”的真实权衡

* **复杂项目如何工作？** 语言服务器冷启动时会读取构建配置（<code>tsconfig.json</code>、<code>go.mod</code> 等）建立整库 AST 与符号索引图，之后每次改动只做**增量重算**。
* **Android / Gradle 等重型项目的痛点**：Android 项目重度依赖 Gradle 变体、KSP/APT 注解生成代码、AIDL/ViewBinding/R 资源生成，独立 CLI 里的 Kotlin/Java LSP 冷启动极慢且经常缺构建上下文，容易报假错。

> [!tip] 重构建栈的实战真值策略
> 在 Android / Gradle 等重构建项目中，不要盲信独立 CLI 里的 LSP 报错，**必须以真实构建/单测命令（`./gradlew compileDebugKotlin` / `test`）作为最终真值**。
* **有 LSP vs 无 LSP 区别大吗？**
  * 它**不决定能不能完成任务**，但在 **TS / Go / Rust / Python** 等轻量强类型栈中，能显著降低“改错→发现→修复”的反馈延迟、大幅提升跨文件重构准确度并节省搜索 Token；
  * 而在重构建栈中收益有限，这也是为什么 **OpenCode v2 重写时优先级排在后面**：目前最新 <code>anomalyco/opencode</code> 已把 LSP 的 Schema、事件、权限、Rust TUI 诊断展示等**外围契约**迁移完毕，但 <code>packages/core/src/lsp/</code> 运行时本身仍留着 <code>// TODO: Add LSP notification and diagnostics after LSP runtime exists.</code> 占位符。

---
## 第六章：Agent 与 Session（核心执行引擎）

### 1. 核心架构哲学：Agent 是配置，Session 是引擎

这是理解现代 Coding Agent 最关键的解耦：

* **Agent（**<code>**Agent.Info**</code>**）只是一份纯声明式配置**，不包含复杂的循环逻辑。导读版 <code>Agent.Info</code> 包含 14 个核心字段，可归为 4 组：
  1. **身份与 UI**：<code>name</code>、<code>description</code>、<code>mode</code>（primary / subagent / all）、<code>color</code>、<code>hidden</code>、<code>native</code>；
  2. **权限与提示词**：<code>permission</code>（该角色允许做什么）、<code>prompt</code>（专属系统提示词）；
  3. **模型与采样**：<code>model</code>、<code>temperature</code>、<code>topP</code>、<code>options</code>、<code>variant</code>；
  4. **执行边界**：<code>steps</code>（最大循环步数上限，防止失控）。
  * 常见内置角色：<code>build</code>（默认开发，可读写改代码）、<code>plan</code>（只读分析与规划）、<code>explore</code>（快速代码探索）、<code>general</code>（通用子任务）、以及不对用户暴露的隐藏角色 <code>compaction</code> / <code>title</code> / <code>summary</code>。
* **Session 才是真正驱动 ReAct 循环的引擎**：
  * 主链路：<code>SessionPrompt.loop()</code> → <code>SessionProcessor.process()</code> → <code>LLM.stream()</code> → 执行工具 → 写入消息/Part → 下一轮循环。
  * **关键认知：任务是“先规划完再死板执行”，还是“每步实时动态调整”？**
    * 底层永远是 **ReAct 动态闭环**——每一轮都会把刚刚执行的真实工具结果（报错、文件内容、命令输出）喂回模型，模型**实时决定下一步**；
    * 所谓的 <code>plan</code> 模式或 Todo 列表，只是一个**软路线图（Soft Roadmap）**，用来帮模型和人类对齐大方向、防止跑偏，一旦执行中发现新情况随时可以动态修改计划，绝不是写死的工作流 DAG。

### 2. 上下文管理：双层压缩策略（Prune + Compaction）

长任务中，工具返回的大段文件内容和终端日志会迅速填满上下文窗口。OpenCode 采用**两级渐进压缩**：

1. **第一层：**<code>**prune**</code>**（低成本裁剪）**：不调大模型，直接扫描较早历史轮次中体积庞大的 <code>tool_result</code>，将其内容折叠或替换为简短占位提示，保留最近几轮的完整细节。
2. **第二层：**<code>**compaction**</code>**（语义摘要）**：当裁剪后仍逼近模型 <code>contextWindow</code> 安全线时，调用隐藏的 <code>compaction</code> 角色，把历史对话提炼为一份结构化交接摘要（目标、已改文件、关键发现、未完成事项），开启新的上下文基线继续执行。

### 3. 5 大工程护栏（决定 Agent 稳不稳的关键）

1. **Doom Loop（死循环检测）**：监控模型是否连续多轮用完全相同的参数调用同一个工具（例如反复改同一行却一直编译不过），命中阈值后强制中断或提示模型换思路/请求人工介入。
2. **分类重试（Classified Retry）**：结合 Provider 的错误分类，只对限流/瞬时网络错误做指数退避重试，避免对鉴权错误或参数错误无效空转。
3. **Tool Repair（工具调用自愈）**：当模型把工具名大小写拼错或 JSON 参数轻微畸形时，运行时先做一层修复匹配，尽量不把低级格式问题抛回模型浪费一整个回合。
4. **Revert / Unrevert（快照撤销与恢复）**：结合文件快照/Git 状态记录每步变更，支持一键回退到某一轮对话之前的状态。
5. **Plugin Hooks**：在消息组装、工具执行前后、循环边界开放钩子，便于审计、埋点或定制策略。

### 4. 最新演进（OpenCode v2 审计）：<code>SessionInbox</code>、中途纠偏（<code>steer</code>）与后台子代理

最新 <code>anomalyco/opencode</code> 把原本庞大的单文件 <code>prompt.ts</code> 拆成了 <code>packages/core/src/session/</code> 下 50+ 个模块化文件，并引入了极其优雅的并发与人机协作机制：

1. **持久化 **<code>**SessionInbox**</code>**（收件箱模型）**：
   * 用户在 Agent 正在干活时发来的新消息，不再直接报错“会话忙”或粗暴覆盖，而是按类型持久化写入 SQLite 的 <code>SessionInbox</code>：
     * <code>steer</code>：**中途纠偏消息**（最高业务优先级，告诉模型“方向错了，立刻调整”）；
     * <code>queued</code>：**排队消息**（等当前完整任务做完再处理的下一个需求）；
     * <code>control</code>：**控制指令**（如中断、切换状态）。
2. <code>**SessionRunCoordinator**</code>** + 门铃机制（**<code>**pendingWake**</code>**）**：
   * 每个 <code>sessionID</code> 同一时刻只允许一个 Fiber 在跑（Per-key 串行化，彻底消除状态写冲突）。
   * **如何解决“刚准备退出循环时恰好来了新消息”的经典竞态？** 用 <code>pendingWake</code> 门铃标志位：投递消息时如果发现协调器正在收尾退出，立刻按响门铃；协调器退出前原子检查门铃，只要响了就不退出，重新进入拉取循环，保证**零消息丢失**。
3. **软纠偏（Soft Steer）vs 硬中断（Hard Interrupt）**：
   * **软纠偏**：不强杀正在执行的工具（避免文件写一半损坏），而是在**步骤边界（Step Boundary）**由 <code>SessionRunner.reach()</code> 取出 <code>steer</code> 消息直接注入上下文，让模型在下一拍推理时立刻根据新指令转向；而 <code>queued</code> 消息要等到当前任务彻底结束的**空闲边界（Idle Boundary）**才消费。
   * **硬中断**：用户显式按取消/中断时，通过 Effect Fiber 取消信号立即中止流式响应和可取消子操作。
4. **独立子会话后台代理（**<code>**SubagentJob**</code>**）与 **<code>**<background-work>**</code>** 保护**：
   * 后台异步子任务拥有完全独立的 <code>childSessionID</code>，不污染主会话的线性历史；
   * 主会话触发 <code>compaction</code> 压缩时，专门由 <code>compaction-background.ts</code> / <code>compaction-subagents.ts</code> 注入 <code><background-work></code> 保护块，确保压缩摘要后主 Agent 不会“失忆”忘记还有后台子任务在跑。

---
## 第七章：Command（命令与 Skill 体系）

### 1. 命令一共有多少种？为什么出现“两大类合流”？

在 Coding Agent 里，用户输入的 <code>/</code> 斜杠命令表面看起来都长一样，但底层执行语义截然不同，本质上分为**两大类**：

1. **本地控制类命令（Control Commands）**：
   * 典型例子：<code>/clear</code>、<code>/compact</code>、<code>/model</code>、<code>/exit</code>、<code>/resume</code>、<code>/help</code>、<code>/permissions</code>。
   * **本质**：直接操作客户端 UI 或 Session 状态机（切模型、清会话、触发压缩、改设置），**不进入或不需要把模板展开成用户 Prompt 发给大模型**。这类命令的执行路径在各家 Agent 中依然保持独立。
2. **模板 / 任务类命令（Prompt / Workflow Commands）**：
   * 典型例子：<code>/init</code>、<code>/review</code>、<code>/commit</code>、以及团队自定义的 <code>/fix-issue</code>、<code>/pr-summary</code>。
   * **本质**：一段“带参数、带上下文采集、带角色约束的可复用任务指令”。
   * **行业合流趋势（Custom Slash Command ⇄ Skill）**：早期大家把“手动输入 <code>/xxx</code> 触发的自定义命令”和“模型根据场景自动加载的 Skill”做成两套机制；如今业界发现它们底层的资产内容（指令说明 + 约束 + 配套脚本/参考资料）完全一致，只是**触发方式不同（人显式点名 vs 模型自动匹配）**，因此自定义 Slash Command 与 Skill 正在全面合流。

### 2. OpenCode 导读版 Command 机制详解

* **4 个来源与覆盖优先级**：
  1. **内置命令**（如 <code>init</code>、<code>review</code>）；
  2. **Config 配置中声明的命令**；
  3. **MCP Prompts**（外部 MCP Server 暴露的 Prompt 模板）；
  4. **Skills**（项目/用户级技能包）。后加载/更近作用域的来源可覆盖或补充同名命令。
* **执行流水线（Template Pipeline）**：
  1. **参数替换**：支持位置参数 <code>$1</code>、<code>$2</code> 以及全量参数 <code>$ARGUMENTS</code>；
  2. **内联 Shell 执行（**<code>**!</code>cmd<code>**</code>**）**：在发给模型前先在本地执行命令（如 <code>!</code>git diff --staged``），把真实输出直接内嵌到 Prompt 里，省去模型自己再多跑一轮工具调用；
  3. **引用展开（**<code>**@file**</code>** / **<code>**@agent**</code>**）**：自动读取引用的文件内容或指定由某个子 Agent 角色处理；
  4. **子任务派发（**<code>**subtask**</code>**）**：支持把命令放到独立子任务上下文执行，避免污染主对话历史。
* **Structured Output（结构化输出）工程技巧**：
  * 当某些命令或内部流程需要大模型**稳定返回严格 JSON** 时，不靠 Prompt 祈祷“请只输出 JSON”，而是向模型注册一个带目标 Schema 的虚拟工具，强制模型通过 <code>tool_call</code> 提交参数，利用大模型经过强微调的工具调用能力稳定拿到合规结构化结果。

### 3. 主流 Agent 命令实现深度对比（OpenCode v2 / Claude Code / Gemini CLI）

| **对比维度** | **OpenCode v2（最新）** | **Claude Code** | **Gemini CLI** |
| :--- | :--- | :--- | :--- |
| **注册与定义方式** | **IoC 插件注册表**（<code>Command.Service</code><br/> 的 <code>add({ name, description, execute })</code><br/> / <code>transform</code><br/>） | **Markdown + YAML Frontmatter**，自定义命令与 <code>SKILL.md</code><br/> 彻底统一 | **多 Loader + TOML 配置**（内置 / 扩展 / 项目 / 用户） |
| **执行分发模型** | 统一进入插件执行器，与 <code>**SessionInbox**</code><br/> 深度集成（默认 <code>delivery: "steer"</code><br/>，支持运行中直接纠偏投递） | 本地控制命令直连 REPL 状态；自定义命令/Skill 展开为 Prompt 或隔离上下文执行 | 返回强类型 <code>**SlashCommandActionReturn**</code><br/>（明确区分 <code>message</code><br/> / <code>tool</code><br/> / <code>submit_prompt</code><br/> / <code>dialog</code><br/> / <code>handled</code><br/> 等动作） |
| **模板占位与安全** | 支持 <code>$1</code><br/>/<code>$ARGUMENTS</code><br/>、内联命令与文件引用 | 支持 <code>$ARGUMENTS</code><br/>、Frontmatter 声明允许工具与模型 | 支持 <code>{{args}}</code><br/>、<code>@{file}</code><br/>，且内联 Shell <code>**!{cmd}**</code><br/>** 必须先过权限策略门禁**，不能绕过安全检查 |
| **核心设计哲学** | **代码级可编程与可扩展性最强**（IoC + Steer 队列融合） | **心智负担最低、生态复用最好**（写一份 Markdown 同时当命令和 Skill） | **类型安全与企业安全边界最严谨**（强类型返回 + TOML + 命令注入门禁） |

---
## 第八章：CLI 与交互架构（客户端 / 服务分离与演进规律）

### 1. OpenCode 导读版核心设计：为什么必须 C/S 分离？

很多人直觉认为 CLI 就是一个在终端里直接调用大模型函数的单体脚本，但一旦产品要同时支持 **终端 TUI、VS Code/IDE 插件、桌面 App、Web 端、以及无头 CI 自动化**，单体架构立刻就会碰到状态无法共享、多端重复造轮子、终端退出导致长任务中断等问题。

因此 OpenCode 从设计上采用 **客户端 / 服务分离（C/S）**：

* **核心原则**：CLI 只是一个**瘦客户端（Thin Client）**，不持有核心业务逻辑，只负责三件事——① 解析用户输入与命令行参数（Yargs 子命令 + <code>bootstrap()</code> 启动引导）；② 通过 **HTTP / RPC** 向服务端发请求；③ 通过 **SSE（Server-Sent Events）** 订阅实时事件流并做终端渲染。
* **两种运行模式**：
  1. **交互式 TUI 模式**：使用 React + Ink（最新 v2 新增原生 Rust TUI <code>cli-rs</code>）渲染终端富界面；网络与流式解析放在独立 Worker 线程，具备 **250ms 断线自动重连** 能力；内置 **20+ 语义化工具渲染器**（文件编辑渲染彩色 Diff、Bash 渲染折叠终端块、搜索渲染命中摘要，而不是把原始 JSON 糊在屏幕上）。
  2. **无头模式（Headless，**<code>**opencode run**</code>**）**：面向脚本、流水线、批量自动化场景——没有人类盯着审批，因此**权限采用默认拒绝（Default-Deny）**，并支持 <code>--format json</code> 输出结构化事件流供下游程序消费。

### 2. 四大主流 Agent 最新架构现状全景对比

对四个主流项目最新源码与产品形态的审计结果如下：

| **Agent** | **架构演进阶段** | **核心分层与组件形态** | **多端与后台长任务支撑方式** |
| :--- | :--- | :--- | :--- |
| **OpenCode v2** (<code>anomalyco/opencode</code><br/>) | **彻底 C/S + Daemon 平台化重写** | <code>packages/core</code><br/> + <code>server</code><br/> + <code>process-daemon</code><br/> + <code>protocol</code><br/> + <code>sdk</code><br/> 作为统一内核与协议层 | 统一服务多个薄客户端：<code>cli-rs</code><br/>（Rust 高性能 TUI）、<code>cli</code><br/>、<code>desktop</code><br/>、<code>app</code> |
| **Codex** (<code>openai/codex</code><br/>) | **全 Rust 平台化 Daemon 架构** | <code>codex-rs/</code><br/> 完整拆分为 <code>app-server-daemon</code><br/>、<code>app-server</code><br/>、<code>app-server-remote-client</code><br/>、<code>exec-server</code><br/>、<code>tui</code><br/>、<code>exec</code><br/>、<code>voice-host</code><br/>、<code>agent-message-board</code><br/>、<code>skills</code><br/>、<code>memories</code> | 原生为本地/远端执行、多端接入、语音与多代理消息总线做好协议底座 |
| **Gemini CLI** (<code>google-gemini/gemini-cli</code><br/>) | **同进程分层 + 外挂协议服务** | 主路径 <code>packages/cli</code><br/> + <code>packages/core</code><br/> 同进程清晰分层 | 通过 <code>packages/a2a-server</code><br/>（Agent-to-Agent）、<code>packages/sdk</code><br/>、<code>packages/vscode-ide-companion</code><br/> 向外延伸 |
| **Claude Code** | **单二进制 REPL 主体 + 多形态外挂** | 以极致的 React + Ink 单进程终端体验为核心 | 通过 <code>-p</code><br/> / <code>stream-json</code><br/> 无头模式、Agent SDK、MCP Server 模式、IDE Bridge、Background Daemon / Remote 补齐同等能力 |

### 3. 核心架构洞察：先发演进 vs 后发重写

把这四家放在时间轴上看，会发现一个在 Android SDK/系统框架演进中也反复出现的经典规律：

* **先发者（如 Claude Code）**：早期最核心的目标是**最快验证产品形态、把终端交互体验打磨到极致**，单进程架构开发效率最高、延迟最低、调试最直观；等后来市场长出 IDE 集成、桌面端、远端沙箱、后台长任务等需求时，已经背负大量线上用户与兼容性包袱，不可能停下来推倒重写，最务实的解法就是在原底座之上**外挂 SDK / Daemon / Bridge / Stream-JSON** 来提供同等能力。
* **后来者或大重构版（如 OpenCode v2、Codex **<code>**codex-rs**</code>**）**：站在前面踩过坑的肩膀上，一开始就看清了终局一定是“多端协同 + 后台长任务 + 远端执行 + 高性能 TUI”，所以没有历史包袱，直接从 **Daemon + 协议层 + 薄客户端** 起盘，架构切分非常彻底。
* **工程权衡**：彻底的 C/S + Daemon 架构长期扩展性极佳，但初期会显著增加 IPC、序列化协议、进程托管与跨端状态同步的复杂度。架构没有绝对的“银弹”，本质是**演进阶段与历史约束下的理性选择**。

---
## 九、延伸实践：本机 <code>osagentproject</code>（Android OS Agent）架构对照

将上述桌面端 Coding Agent 的架构模型映射到商米端侧 Android OS Agent（KMP + Compose），可以清晰看到**通用架构原则的复用**与**端侧场景的针对性创新**。

### 1. 四层核心架构设计

1. **欢迎页命令层：密封协议控制 + 离线门禁（**<code>**QuickCommandModels.kt**</code>**）**：
   * 使用 Kotlin <code>sealed interface QuickCommandAction</code> 将入口动作严格分为**本地控制类动作**与**预设 Prompt 发送（**<code>**SendPresetMessage**</code>**）**，并显式建模 <code>**BlockedByOffline**</code> 状态；
   * 同时严格区分**机器协议字段**与**UI 展示文案**（防止改个按钮文案就把路由逻辑改崩）。
2. **零大模型直达层：**<code>**DirectPhrase**</code>** 一句话直达（**<code>**osagent-instruction-sunmi**</code>**）**：
   * **什么是“一句话直达”？** 端侧设备有大量高频、确定性的系统控制诉求（调亮度、音量、开关硬件能力等）。每次都走云端大模型既慢（秒级 RTT）又费 Token，还怕断网。<code>DirectPhrase</code> 在本地 Room 记忆中直接匹配用户常用表达，命中高置信度规则后**彻底绕过 LLM 直接调用本地硬件/系统指令**，实现毫秒级响应与离线可用。
3. **本地 + 云端混合技能层**：
   * **本地技能**：通过 Android <code>FrameworkRegistry</code> + **AIDL** 跨进程动态发现设备侧能力与 <code>SKILL.md</code>；
   * **云端专家**：通过 <code>SunmiClawCloud</code> 专家目录缓存动态挂载云端复杂任务能力。
4. **插件化工具注册与不可变回合快照（**<code>**OsAgentToolProvider.kt**</code>**）**：
   * <code>OsAgentToolProvider</code> 作为门面封装插件化的 <code>OsAgentToolRegistry</code>；
   * **关键工程细节 **<code>**captureTurn()**</code>：每一轮对话开始时捕获一份不可变的工具集快照（<code>AgentToolTurn</code>），保证在本轮推理和工具执行期间，即使底层动态插件/云端目录发生热更新，也不会导致当前回合的工具 Schema 与执行器错位。

### 2. 深度风控：<code>DirectPhrase</code> 如何防止“错误记忆污染”？

端侧“一句话直达”有一个非常现实的风险：**如果某次 **<code>**func**</code>** 或 **<code>**skill**</code>** 走错了，却被本地记忆记住了，后续用户再说类似的话就会一直走错，甚至越错越稳固。**

通过审计 <code>UserMemoryLearner.kt</code> 与 <code>UserMemorySettlement.kt</code>，可以看到该项目专门设计了**四重防污染闭环**：

| **防线层级** | **核心机制** | **解决什么问题** |
| :--- | :--- | :--- |
| **第一道：准入白名单 + 3 次归纳门槛** | 仅白名单内的确定性指令（<code>routableInstructionIds</code><br/>）允许进入直达学习，且需要重复成功积累满 3 次才归纳生效 | 过滤掉开放域/高风险/偶发误触发的 Skill，避免“错一次就被记住” |
| **第二道：硬件回读验证（**<code>**effectVerified**</code><br/>**）** | 不仅看 API 返回是否没抛异常，还通过系统/硬件状态回读确认**真实产生了预期效果**；未通过 <code>effectVerified</code><br/> 的执行不予加分学习 | 防止“接口返回 200 但实际没生效或调错目标”的假成功污染记忆 |
| **第三道：80 分高阈值 + 歧义兜底** | 直达路由匹配分数必须 **≥ 80** 且不存在高分歧义候选才拦截直达；否则自动回落给大模型推理 | 宁可少命中一次直达、多花一点延迟，也绝不盲猜误执行 |
| **第四道：点踩一键熔断（Dislike Circuit Breaker）** | 用户点击 Dislike 反馈后，立即将该条记忆分数强行钳制到 **≤ 79** 并标记为 <code>UserMemoryState.Disliked</code><br/>，且**禁止自动复活** | 一旦真的发生错误记忆，用户点一次踩即可永久熔断，彻底杜绝反复出错 |

---
## 十、总结：AI Agent 工程设计的 6 条核心原则（复盘清单）

1. **配置声明化，引擎统一化**：把角色、权限、模板、Skill 尽量抽成声明式配置（Schema/Markdown/TOML），让单一、健壮的 Session 引擎去统一驱动 ReAct 循环。
2. **安全、权限与防污染必须由确定性代码强制兜底**：权限门禁、<code>!{cmd}</code> 拦截、Doom Loop 检测、离线门禁、<code>effectVerified</code> 回读、Dislike 熔断——凡是底线问题，永远用运行时代码守住，绝不单靠 Prompt。
3. **对所有外部依赖保持“必然会失败”的防御心态**：大模型流式接口、MCP Server、LSP 进程、端侧 AIDL 服务全部要配齐并发隔离、超时、熔断、指数退避重试与资源树清理。
4. **把上下文窗口当作稀缺内存来治理**：通过 <code>prune</code> + <code>compaction</code> 分层压缩、LSP 精准导航、<code><background-work></code> 保护块和 <code>captureTurn()</code> 不可变快照，既省 Token 又防失忆与状态错位。
5. **用持久化队列与状态机解耦人机异步协作**：<code>SessionInbox</code>（<code>steer</code> / <code>queued</code> / <code>control</code>）+ <code>pendingWake</code> 门铃 + <code>Deferred</code> 异步审批，把“模型流式推理、工具执行、用户中途插话、后台子任务”梳理成无竞态的确定性状态流转。
6. **尊重架构演进规律，不为分离而分离**：早期验证阶段可用同进程清晰分层换取速度；一旦产品明确走向多端协同、后台长任务与远端执行，就应果断确立 **Daemon + 协议层 + 薄客户端** 的清晰边界。

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：OpenCode 的 `SessionRunCoordinator` 是如何解决“循环刚准备退出时恰好来了新消息”的并发竞态的？
> 通过 `pendingWake` **门铃标志位**：每个 `sessionID` 同一时刻只允许一个 Fiber 串行运行；外部投递消息时若发现协调器正在收尾退出，会立刻按响 `pendingWake` 门铃；协调器退出前原子检查门铃，只要响了就不退出而是重新拉取 `SessionInbox`，确保零消息丢失。

> [!question]- Q2：长任务上下文逼近上限时，OpenCode 的双层压缩（`prune` vs `compaction`）有什么区别？
> - **`prune`（第一层，低成本裁剪）**：不调用大模型，直接将较早历史轮次中体积庞大的 `tool_result` 折叠为简短占位符，保留最近几轮完整细节；
> - **`compaction`（第二层，语义摘要）**：裁剪后仍逼近 `contextWindow` 安全线时，调用隐藏的 `compaction` 角色提炼结构化交接摘要，并注入 `<background-work>` 保护块防止主 Agent 忘记后台子任务。

> [!question]- Q3：端侧 `DirectPhrase` 一句话直达如何防止“错误记忆污染”？
> 依靠**四重防污染闭环**：① 仅白名单确定性指令准入 + 重复成功满 3 次才归纳；② 硬件状态回读验证（`effectVerified`），假成功不学习；③ 匹配分数 ≥ 80 且无高分歧义才直达，否则回落大模型；④ 用户点踩后分数强行钳制到 ≤ 79 并永久熔断（`Disliked`），禁止自动复活。

---

## 关联知识（AI 图谱）
- [[01-技术体系/计算机基础/软件工程与架构/设计模式|设计模式]]
- [[01-技术体系/Android/架构与全景/安卓开发方法论|安卓开发方法论]]
- [[01-技术体系/Android/跨进程与SDK/IPC|IPC 与跨进程架构]]
- [[02-思维与方法/01-认知框架|认知框架]]
