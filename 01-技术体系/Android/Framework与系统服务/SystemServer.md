---
title: "SystemServer"
domain: 客户端
category: Framework与系统服务
tags:
  - 客户端
  - 安卓开发者中心
status: refined
source: yuque
updated: 2026-12-15
---

# SystemServer

> [!abstract] 10 秒速览（复习只看这里）
> 1. **Zygote 的“皇长子”**：`SystemServer` 是 `Zygote` 开机后 `fork` 出的第一个子进程（UID `1000` / `system`），承载 Android 几乎全部 Java 系统服务。
> 2. **三阶段有序启动**：通过 `SystemServiceManager` 按依赖顺序依次启动 **Bootstrap（引导）→ Core（核心）→ Other（其他）** 三类服务，最后执行 `Looper.loop()` 常驻运行。
> 3. **对外提供 Binder 服务**：各服务通过 `ServiceManager.addService()` 注册为全局 Binder 实名服务，供所有 App 跨进程调用。
> 4. **Watchdog 守护与软重启**：一旦核心服务死锁超时，Watchdog 会强杀 `SystemServer`；Zygote 感知子进程死亡后主动自杀并由 `init` 重拉，表现为 Android 软重启。

---

## 一、定位与启动全流程

```mermaid
flowchart TD
    ZG["ZygoteInit.main()"] -- "forkSystemServer()<br/>UID=1000 (system)" --> SS["SystemServer.main() -> run()"]
    SS --> Init["初始化主线程 Looper<br/>加载 libandroid_servers.so<br/>创建 SystemServiceManager"]
    Init --> B["1. startBootstrapServices()<br/>ATMS / AMS / PMS / PowerManagerService"]
    B --> C["2. startCoreServices()<br/>BatteryService / UsageStatsService / WebViewUpdateService"]
    C --> O["3. startOtherServices()<br/>WMS / IMS / NMS / ConnectivityService<br/>启动 SystemUI & AMS.systemReady()"]
    O --> Loop["Looper.loop() 常驻运行<br/>+ Watchdog 死锁监控"]
    Loop -. "死锁超时 SIGKILL" .-> Crash["SystemServer 崩溃<br/>-> Zygote 自杀 -> init 重启（软重启）"]
```

1. **进程孵化**：`Zygote` 完成 ART 虚拟机初始化和类/资源预加载后，调用 `forkSystemServer()` 孵化 `system_server` 进程，随后通过反射调用 `SystemServer.main()`。
2. **基础环境准备**：在 `SystemServer.run()` 中：
   - 设置时间、语言环境与虚拟机内存策略（`BinderInternal.disableBackgroundScheduling(true)`）；
   - 调用 `Looper.prepareMainLooper()` 建立主线程消息循环；
   - 加载 Native 动态库 `libandroid_servers.so`；
   - 创建 `SystemContext` 与全局服务生命周期管理器 `SystemServiceManager`。
3. **分阶段拉起服务并进入常驻循环**：依次启动三类系统服务，调用 `AMS.systemReady()` 拉起桌面（Launcher），最后进入 `Looper.loop()` 持续响应系统事件。

---

## 二、三阶段服务启动矩阵

| 启动阶段 | 核心代表服务 | 为什么要在这个阶段启动 |
|---|---|---|
| **Bootstrap（引导服务）** | `Installer`、`ATMS`、`AMS`、`PMS`、`PowerManagerService`、`DisplayManagerService` | 系统运转的最底层依赖，存在强相互依赖（如 `AMS` 与 `PMS`） |
| **Core（核心服务）** | `BatteryService`、`UsageStatsService`、`WebViewUpdateService`、`CachedDeviceStateService` | 依赖引导服务提供的基础能力，但彼此耦合较低 |
| **Other（其他服务）** | `WMS`、`InputManagerService`、`NMS`、`NetworkManagementService`、`SystemUI` | 依赖完整系统上下文与包/进程管理，最终拉起用户可见界面 |

> [!tip] 架构洞察：为什么把几十个服务塞进同一个 `SystemServer` 进程？
> AMS、ATMS、WMS、PMS 之间存在极高频率的互相调用（例如启动一个 Activity 要跨 AMS/ATMS/PMS/WMS 交互）。放在同一进程内可以直接通过 `LocalServices` 做**进程内方法调用**，省去海量跨进程 Binder 序列化与上下文切换开销。

---

## 三、Watchdog 守护与软重启机制

由于核心服务都在同一进程，单个服务死锁会迅速拖垮整台手机：

- **Watchdog 巡检**：`Watchdog` 线程定期向 `AMS`、`WMS`、`PMS` 等核心服务的 Handler 投递检测任务并尝试获取其内部锁。
- **超时强杀**：若超过阈值（默认 60 秒）仍无响应，Watchdog 会先抓取 Traces 日志（`/data/anr/`），随后向自身进程发送 `SIGKILL`。
- **级联软重启**：`Zygote` 注册了 `SIGCHLD` 信号监听，一旦发现 `SystemServer` 死亡，Zygote 会主动退出，再由 `init` 进程重新拉起 Zygote 和 SystemServer——用户看到的现象就是**手机闪回开机动画（软重启）**。

> [!warning] 实战避坑：千万不要让 SystemServer 陷入锁竞争
> 系统 ROM 开发或定制 Framework 时，严禁在持有 `AMS`/`WMS` 全局锁（`mGlobalLock`）期间发起同步 Binder 调用去请求 App 进程；一旦 App 卡死，就会反向拖死 `SystemServer` 触发 Watchdog 软重启。

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：为什么 `SystemServer` 不直接由 `init` 进程启动，而要由 `Zygote` `fork` 出来？
> 因为 `SystemServer` 承载的是大量 Java 系统服务，需要 ART 虚拟机和 Framework 预加载类；由 `Zygote` `fork` 可以直接复用已初始化好的虚拟机环境和共享内存页（COW）。

> [!question]- Q2：`SystemServer` 挂掉后，为什么不需要整机冷重启，而是会触发“软重启”？
> `Zygote` 监听 `SIGCHLD` 发现 `SystemServer` 退出后会主动自杀，紧接着 Linux `init` 进程根据 `init.rc` 规则重新拉起 `Zygote` 与 `SystemServer`，Linux 内核本身并未重启。

> [!question]- Q3：同在 `SystemServer` 进程内的 AMS 和 PMS 互相调用时，必须走 Binder IPC 吗？
> **不需要。** 它们优先通过 `LocalServices` 获取同进程内的本地接口直接方法调用，只有外部 App 进程访问时才走 `ServiceManager` + Binder IPC。

---

## 关联知识（AI 图谱）
- [[01-技术体系/Android/底层进阶/01-进程线程与虚拟内存|01-进程、线程与虚拟内存]]
- [[01-技术体系/Android/Framework与系统服务/Zygote|Zygote]]
- [[01-技术体系/Android/Framework与系统服务/AMS|AMS]]
- [[01-技术体系/Android/Framework与系统服务/PMS|PMS]]
- [[01-技术体系/Android/UI与渲染体系/WMS|WMS]]
