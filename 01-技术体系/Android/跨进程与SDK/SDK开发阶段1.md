---
title: "阶段1"
domain: 客户端
category: 跨进程与SDK
tags:
  - 客户端
  - SDK
status: refined
source: yuque
updated: 2026-12-15
---

# 阶段1

> [!abstract] 10 秒速览
> 1. **交付闭环**：单机本地算法能力不是“调通一次”，而是打通 **契约 → 模块/JNI 适配 → Service → AIDL → SDK 门面 → Demo → 日志/测试/文档** 的完整产品链路。
> 2. **三类状态机解耦**：绝不用一堆布尔值拼状态，必须拆清 **连接状态（Connected）**、**能力状态（Ready）** 与 **任务状态（含 Cancelling 丢弃迟到结果）**。
> 3. **边界与资源所有权**：大输入禁止直接走 Binder（改用 FD/共享内存）；禁止在主线程或 Binder 线程推理；客户端 `release()` 绝不能销毁 Service 全局资源。
> 4. **全链路排障**：所有请求用同一个 `requestId` 从 Demo 串联到 native 回调，错误码稳定且带 `retryable` 语义，严禁日志泄露输入内容或授权凭据。

---

## 整体架构与调用链路

```mermaid
flowchart LR
    Demo["Demo 调用方<br/>仅依赖 SDK 公开入口"] --> SDK["SDK 门面（Facade）<br/>状态机 · 幂等初始化 · 隐藏 Binder"]
    SDK -- "AIDL + FD/共享内存<br/>(requestId 全链路串联)" --> Svc["远程 Service 执行入口<br/>受控线程/协程调度"]
    Svc --> Mod["算法适配模块（Adapter）<br/>输入校验 · 资源/ABI 检查 · 错误映射"]
    Mod -- "JNI / 厂商 AAR" --> Native["Native / 模型 / 硬件后端<br/>CPU / GPU / NPU"]
```

## 阶段 1：单机本地算法能力学习笔记

## 1. 目标

阶段一不是把某个算法“调用成功一次”，而是完成可对外交付的本地算法能力闭环：
```latex
算法输入
    -> 模块/JNI 适配
    -> Service 执行入口
    -> AIDL 协议
    -> SDK 门面
    -> Demo 调用
    -> 日志、测试、接入文档
```

完成标准是：新调用方只根据 SDK 文档和 Demo 即可完成第一次调用；发生异常时，可以定位到调用方、SDK、AIDL、Service、算法模块或设备环境。

## 2. 练习对象选择

第一项能力应保持小而完整。

| 维度 | 选择标准 |
| --- | --- |
| 输入 | 图片、音频、单帧或少量参数，格式和大小可明确 |
| 输出 | 结构化结果、置信度、耗时和失败语义可明确 |
| 环境 | 可在设备本地运行，不依赖复杂后端 |
| Demo | 能看到成功结果和明确错误 |
| 故障 | 可复现成功、失败、取消、资源缺失和服务死亡 |
| 并发 | 初期可以限定为单任务串行执行 |

不要在阶段一选择多个模型、多个硬件、多个客户或复杂网络流程同时参与的能力。

## 3. 第一件事：能力契约

代码之前先产出一页能力契约。它是算法团队、模块、Service、SDK、Demo、测试和接入文档共同遵守的依据。

### 3.1 输入契约

| 项目 | 需要确认的内容 |
| --- | --- |
| 类型 | 图片、音频、帧数据或参数对象 |
| 格式 | 编码格式、色彩空间、采样率、通道、位深 |
| 大小 | 最小/最大尺寸、最大像素数、最大文件或帧长度 |
| 前处理 | 旋转、裁切、缩放、归一化、色彩转换的责任归属 |
| 传输 | 大输入使用文件描述符、共享内存或受控缓冲；禁止传大 Bitmap、模型或大 JSON 经 Binder |
| 隐私 | 输入内容、识别结果和授权凭据的日志/存储规则 |

### 3.2 输出契约

对外结果必须领域化、结构化，不能只返回厂商原始 JSON：
```latex
AlgorithmResult
- requestId
- resultData
- confidence
- elapsedMs
- capabilityVersion
- modelVersion
```

还要明确空结果、低置信度、部分结果和算法失败是否为不同状态；阈值含义、范围和配置方；字段缺失时的默认值。

### 3.3 错误契约

| 错误类别 | 含义 | 常见处理 |
| --- | --- | --- |
| 服务不可用 | 宿主未安装、未注册或绑定失败 | 修复环境后重新初始化 |
| 服务死亡 | 远程进程或 Binder 失效 | 重新初始化后重试 |
| 权限不足 | 调用方没有 Service 权限 | 修复权限，不自动重试 |
| 资源缺失 | 模型、配置、字典、SO 或设备资源不存在 | 修复资源后重试 |
| 环境不支持 | ABI、设备、硬件或能力版本不支持 | 不重试，选择兼容能力 |
| 授权失败 | License、Token 或设备授权无效 | 更新授权后重试 |
| 输入无效 | 格式、尺寸、描述符或参数不符合契约 | 修正输入后重试 |
| 超时 | 超过约定时限 | 按业务策略决定 |
| 已取消 | 任务被调用方或生命周期取消 | 不自动重试 |
| 算法失败 | 算法执行但未产生有效结果 | 更换输入后重试 |
| 内部错误 | 未分类实现或 native 异常 | 保留 requestId 排障 |

错误码需要稳定，并携带 `retryable` 语义。不能将模型缺失、授权失败、输入错误和空结果折叠为一个通用失败。

### 3.4 性能基线

在目标设备上，用固定、脱敏样本测量：

| 指标 | 要求 |
| --- | --- |
| 冷启动耗时 | 准备能力至首次结果的 p50/p95 |
| 稳定运行耗时 | 多次任务后的 p50/p95 |
| 内存 | Java 堆与 native 堆峰值 |
| 取消响应 | 请求取消到不再回调的耗时 |
| 并发 | 排队、拒绝或替换策略及结果 |

每条记录包含设备、ABI、系统版本、能力/模型版本、输入规格和样本次数。

## 4. 模块和 native 适配

模块负责隔离厂商 SDK、JNI、SO、模型和硬件细节。Service 和 SDK 不应感知厂商对象或 native 内存模型。
```latex
领域请求
    -> 校验输入
    -> 检查模型、配置、SO、ABI、设备条件
    -> 创建或取得算法会话
    -> 执行推理
    -> 转换领域结果和错误
    -> 释放 Java/native 资源
```

### 4.1 native 学习范围

| 场景 | 学习重点 |
| --- | --- |
| JNI | CMake、ABI 打包、`System.loadLibrary`、参数转换、引用和异常边界 |
| 厂商 AAR | AAR/SO 打包、初始化参数、版本兼容和返回码 |
| 模型资源 | 来源、版本、校验、拷贝/解压、可读性和缺失检测 |
| 硬件后端 | CPU/GPU/NPU 前提、支持设备、后端选择和降级 |

不需要为了学习而强行新增 JNI；当前算法使用厂商 AAR 时，应学习其实际的 native 边界。

### 4.2 资源所有权

| 资源 | 推荐所有者 | 释放时机 |
| --- | --- | --- |
| 输入文件描述符 | 单次 Service 任务 | 输入读取完成 |
| Bitmap、音频缓冲、帧副本 | 单次算法任务 | 成功、失败或取消 |
| native Handle/Session | 算法会话 | 会话结束 |
| 模型运行时、全局执行器 | Service 或模块运行时 | Service 销毁 |

> [!warning] Native 适配与并发红线
> 必须避免在主线程或 Binder 线程推理、解码超大输入、吞掉 native 错误、释放任务后继续回调。

## 5. Service 生命周期和状态机

不要用多个布尔值拼状态，也不要把“已连接”和“算法可执行”混成一个初始化状态。至少拆成三类状态。

### 5.1 连接状态
```latex
Disconnected
    -> initialize() -> Binding
Binding
    -> bind 成功 -> Connected
    -> bind 失败 -> Disconnected(ServiceUnavailable)
Connected
    -> Binder 死亡 -> Dead
    -> release() -> Disconnected
Dead
    -> retry initialize() -> Binding
```

`Connected` 仅表示 SDK 可以与远程 Service 通信。

### 5.2 能力状态
```latex
Unprepared
    -> prepare() -> Preparing
Preparing
    -> 资源和环境检查成功 -> Ready
    -> 准备失败 -> Unavailable(error)
Ready
    -> Service 死亡或资源失效 -> Unprepared
Unavailable
    -> retry prepare() -> Preparing
```

`Ready` 才表示模型、SO、ABI、设备和必要运行环境均已验证，可以接受任务。

### 5.3 任务状态
```latex
Idle
    -> recognize(request) -> Running(requestId)
Running
    -> 成功 -> Succeeded(result)
    -> 失败 -> Failed(error)
    -> cancel(requestId) -> Cancelling
    -> Service 死亡 -> Failed(ServiceDied)
Cancelling
    -> native 停止或丢弃迟到结果 -> Cancelled
Succeeded / Failed / Cancelled
    -> 终态回调完成 -> Idle
```

`Cancelling` 必不可少。native 推理不一定可立即中断；任务被标记取消后，即使 native 稍后返回结果，也必须丢弃，不能发送成功回调。

### 5.4 初始化语义

客户端只调用一次 `initialize()`，但 SDK 内部应完成：
```latex
保存 applicationContext
    -> bindService
    -> 获取可通信 Binder
    -> 监听 Binder 死亡
    -> 请求 Service 准备能力
    -> 检查协议、权限、SO、ABI、模型和设备条件
    -> Ready 或明确失败
```

因此，初始化成功的语义应为：
```latex
Service 已连接
+ 算法运行环境已经验证可执行
```

若授权凭据是每次请求或每个调用方不同的，能力 `Ready` 只表示运行环境可用；授权失败应只让当前任务失败。

初始化必须幂等：准备中共享同一次结果，已就绪立即成功，失败后可显式重试。

### 5.5 release 与 destroy
```latex
SDK release()
    -> 注销当前客户端回调
    -> 取消当前客户端任务
    -> unbindService()

Service onDestroy()
    -> 关闭全局执行器
    -> 释放全局模型、设备和 native 资源
```

客户端 `release()` 不能关闭全局线程池、模型或其他客户端任务。需要用会话身份（或回调 Binder 身份）管理客户端资源，用 `requestId` 管理任务资源。

### 5.6 Binder 死亡
```latex
Binder 死亡
    -> SDK 进入 Dead
    -> 当前任务返回 SERVICE_DIED
    -> 清理旧 Binder、回调和会话
    -> 重新 initialize()
    -> Ready 后发起新任务
```

服务端回调时必须处理 `RemoteException`，因为客户端也可能在任务结束前退出。

## 6. AIDL 协议

### 6.1 请求、结果、错误、取消
```latex
AlgorithmRequest
- requestId
- 输入文件描述符或受控输入引用
- 算法模式
- 输入元数据
- timeoutMs

AlgorithmResult
- requestId
- 领域结果
- confidence
- elapsedMs
- capabilityVersion
- modelVersion

AlgorithmError
- requestId
- code
- message
- retryable
```

典型接口：
```latex
prepare(callback)
recognize(request, callback)
cancel(requestId)
getCapabilityStatus()
```

同步调用只用于快速状态查询、参数检查和请求受理。耗时推理应在 Service 的受控线程或协程中执行，并通过异步回调返回。

### 6.2 兼容性

SDK AAR 与宿主 APK 可以独立升级。因此：

1. 不修改已有 AIDL 方法的参数、顺序、方向和含义。
2. 使用新接口、追加方法或版本检查实现新能力。
3. 新 SDK 在调用新协议前先确认宿主支持。
4. Parcelable 明确可空性、默认值、字段顺序和缺失字段语义。
5. 旧客户端/新宿主与新客户端/旧宿主都要定义行为。

## 7. SDK 门面

SDK 是调用方唯一需要理解的产品边界，隐藏 ServiceConnection、AIDL Stub、Binder、文件描述符、线程、模块、JNI、模型和厂商细节。

调用方只接触：
```latex
initialize(...)
capabilityStatus
recognize(request, listener)
cancel(requestId)
release()
```

| 模式 | 作用 |
| --- | --- |
| Facade | 隐藏绑定服务、AIDL、线程和内部实现 |
| Adapter | 隔离 SDK DTO、AIDL Parcelable 与厂商 DTO |
| State | 表达连接、能力与任务状态 |
| Factory | 根据能力版本或设备条件选择实现 |
| Strategy | 在不同后端或降级方案间选择 |
| Observer | 管理状态、进度、结果和错误回调 |

SDK 文档必须说明初始化完成的语义、回调线程、并发限制、取消、释放、版本支持和错误重试策略。

## 8. Demo 验证

Demo 仅依赖 SDK 公开入口，不得直接调用模块、Service 实现、AIDL Stub 或厂商 SDK。

最小页面展示：
```latex
连接状态、能力状态、输入条件、任务状态
结果、置信度、耗时、requestId
错误码、可读原因、是否可重试
可复制调试日志
```

| 场景 | 预期 |
| --- | --- |
| 有效输入 | 结果、耗时和 requestId |
| 输入无效 | 明确输入错误 |
| 无服务权限 | 明确权限错误 |
| 服务未连接 | 服务不可用及重新初始化入口 |
| 资源缺失 | 模型/SO/配置错误 |
| 授权无效 | 授权错误且不泄露凭据 |
| 取消 | 取消后不再收到成功 |
| Service 死亡 | 明确提示并允许重新初始化 |

故障通过 debug 或测试专用 Fake Service/Fake Engine 注入，不能通过破坏真实资源制造。

## 9. 质量、日志和交付

### 9.1 测试

| 层级 | 最小验证 |
| --- | --- |
| 算法适配层 | 输入校验、资源缺失、厂商错误映射、资源释放 |
| Service | 并发、重复请求、取消、客户端死亡、Service 销毁 |
| SDK | 状态机、重复初始化、release、死亡、重连、结果/错误转换 |
| AIDL | 新旧 SDK 与新旧宿主兼容 |
| Fake | 成功、超时、失败、取消、服务死亡 |
| Demo | 所有可见成功和失败路径 |
| 真机 | 最小冒烟与性能基线 |

### 9.2 日志

所有任务使用同一个 `requestId` 串联：
```latex
Demo -> SDK -> AIDL -> Service -> 模块 -> native -> callback
```

记录状态迁移、版本、设备/ABI、输入元数据、阶段耗时和错误类别；不得记录输入内容、敏感识别结果、Token、密钥或授权文件内容。

### 9.3 接入文档

接入文档至少包含：

1. 宿主、SDK、AIDL 的版本兼容范围。
2. 所需权限、设备、ABI、模型和资源条件。
3. 初始化、等待 `Ready`、执行、取消、release 的最小示例。
4. 回调线程、并发限制、超时和取消语义。
5. 全部公开错误码及重试建议。
6. 已知限制和排障命令。

> [!tip] 架构与交付心法
> 阶段一的核心价值在于“边界清晰”：先写一页**能力契约**统一各方语言，再通过**三类正交状态机**管理生命周期，最后用 **Fake 故障注入 + 真机基线 + `requestId` 全链路日志** 确保交付可验证、可排障。

通用排障命令：
```bash
adb devices
adb logcat -v threadtime | grep -i "<tag>"
adb shell dumpsys activity services <host-package>
adb shell pm path <host-package>
adb shell am force-stop <host-package>
```

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：为什么 Service 生命周期不能只用一个 `isInitialized` 布尔值，而要拆成连接、能力、任务三类状态机？
> 因为 `Connected` 仅代表 Binder 链路已连上，`Ready` 才代表模型/SO/ABI/设备环境全部校验通过可执行推理，而 `Running / Cancelling` 负责单次任务控制；三者正交拆分才能准确处理“连上但模型缺失”、“Binder 死亡重连”和“取消后丢弃 native 迟到回调”等复杂场景。

> [!question]- Q2：任务状态机里为什么必须保留 `Cancelling` 状态，而不是调用 `cancel()` 后直接进入 `Cancelled`？
> 因为 native 算法推理往往无法瞬时中断。引入 `Cancelling` 状态后，即使底层 native 稍后返回了迟到的推理结果，也能准确识别并丢弃，绝不会向调用方错误发送成功回调。

> [!question]- Q3：在 AIDL 跨进程算法 SDK 中，客户端调用 `release()` 和服务端 `onDestroy()` 的资源释放边界有什么区别？
> 客户端 `release()` 只应注销当前客户端回调、取消当前客户端所属任务并 `unbindService()`，**不能关闭全局线程池、模型或其他客户端任务**；全局模型、执行器与设备 native 资源应由 Service 在 `onDestroy()` 时统一释放。

---

## 关联知识（AI 图谱）
- [[01-技术体系/Android/跨进程与SDK/IPC|IPC 与 Binder]]
- [[01-技术体系/Android/跨进程与SDK/JNI|JNI]]
- [[01-技术体系/Android/架构与全景/安卓开发方法论|安卓开发方法论]]
