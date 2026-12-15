---
title: "AMS"
domain: 客户端
category: Framework与系统服务
tags:
  - 客户端
  - 安卓开发者中心
status: refined
source: yuque
updated: 2026-12-15
---

# AMS

> [!abstract] 10 秒速览（复习只看这里）
> 1. **职责定位**：Android 10+ 拆分后，ATMS 管“面子”（界面与任务栈），**AMS 管“里子”**（进程生命周期、内存优先级、三大组件与系统维稳）。
> 2. **进程孵化链路**：目标进程不存在时，ATMS 向 AMS 提“人事需求” → AMS 通过 **Socket** 通知 `Zygote` `fork` 新进程 → 新进程通过 Binder 向 AMS 注册 `ApplicationThread`。
> 3. **内存调度与 OOM 查杀**：AMS 维护 **LRU 列表 + 五级进程模型**（前台 → 可见 → 服务 → 后台 → 空进程），内存告急时从底层空进程开始回收。
> 4. **通信枢纽与纪律委员**：统一调度 Service / BroadcastReceiver / ContentProvider，同时盯紧主线程与广播超时（ANR 监控）并协同 PMS 做权限校验。

---

## 一、ATMS 与 AMS 协同全景

```mermaid
sequenceDiagram
    participant Launcher as Launcher 进程
    participant ATMS as ATMS（任务栈总指挥）
    participant AMS as AMS（进程与资源管家）
    participant Zygote as Zygote 进程
    participant App as 目标应用进程
    participant WMS as WMS（窗口渲染）

    Launcher->>ATMS: 1. startActivity() 发起启动请求
    ATMS->>ATMS: 解析 Intent，发现目标进程不存在
    ATMS->>AMS: 2. 发出“人事需求”：请求孵化进程
    AMS->>Zygote: 3. 通过 Socket 命令 fork 新进程
    Zygote-->>App: fork 生成应用进程
    App->>AMS: 4. 通过 Binder 注册 ApplicationThread 报到
    AMS-->>ATMS: 通知“人招到了”
    ATMS->>App: 5. ClientLifecycleManager 下发事务（执行 onCreate 等）
    ATMS->>WMS: 6. 交由 WMS 排版渲染，AMS 后台调整进程优先级
```

---

## 二、AMS 四大核心拼图

### 1. 人事招聘：进程生命周期管理

AMS 不再亲自去管 Activity 的“生老病死”，而是退居幕后，全权负责应用进程（Process）的“生老病死”。

* **进程孵化（Zygote 通信）**：当 ATMS 发现目标 Activity 没有对应的进程时，会向 AMS 求助。AMS 作为“人事总监”，会通过 Socket 联系 Zygote 进程，命令其 `fork` 出一个全新的应用进程。
* **进程注册**：新进程启动后，会通过 Binder 向 AMS “报到”（注册自己的 `ApplicationThread`）。
* **进程销毁**：当应用不再需要时，AMS 负责回收进程资源。

> [!tip] 工程洞察：为什么 AMS 联系 Zygote 用 Socket 而不是 Binder？
> Binder 机制天然开启多线程池，而 `fork()` 在多线程环境下会快照锁状态却只复制当前线程，极易引发子进程永久死锁。使用 Unix Domain Socket 可以让 Zygote 保持单线程监听，安全完成进程孵化。

### 2. 资源调配：内存与优先级调度

在有限的系统资源下，AMS 负责决定“谁吃肉，谁喝汤”，它是系统内存的绝对掌控者。

```mermaid
flowchart LR
    P1["1. 前台进程<br/>最高优先级"] --> P2["2. 可见进程"]
    P2 --> P3["3. 服务进程"]
    P3 --> P4["4. 后台进程"]
    P4 --> P5["5. 空进程<br/>内存告急优先被杀"]
```

* **五级进程模型**：AMS 维护着一个庞大的 LRU（最近最少使用）进程列表，将进程分为：前台进程、可见进程、服务进程、后台进程、空进程。
* **OOM Killer（内存杀手）**：当系统内存告急时，AMS 会根据 LRU 列表，从最底层的“空进程”开始，毫不留情地杀掉低优先级进程，以保全前台核心应用的流畅运行。

### 3. 全局通信：三大组件与广播枢纽

虽然 Activity 的调度权交出去了，但剩下的三大组件依然由 AMS 统一指挥，它是应用间通信的“总邮局”。

* **Service 管理**：负责 Service 的启动（start）、绑定（bind）以及生命周期流转。
* **BroadcastReceiver 管理**：负责全局广播的分发。当系统或应用发出广播时，AMS 负责精准匹配并唤醒对应的接收者。
* **ContentProvider 管理**：管理跨应用的数据共享，处理 ContentProvider 的生命周期与访问权限。

### 4. 系统维稳：ANR 监控与权限把关

AMS 还是整个系统的“纪律委员”和“安全卫士”，确保应用不会把系统拖垮。

* **ANR（Application Not Responding）监控**：AMS 会死死盯着应用主线程的响应时间。如果主线程阻塞超过 5 秒（如输入事件无响应），或者 BroadcastReceiver 执行超时，AMS 就会判定应用“假死”，直接弹出 ANR 对话框，并抓取 `traces.txt` 供开发者排查。
* **权限与安全校验**：在组件启动或通信前，AMS 会协同 PMS（PackageManagerService）进行严格的权限检查，防止恶意应用越权访问。

> [!warning] 实战避坑：不要在 `onReceive()` 或主线程中做耗时操作
> AMS 对广播接收器与主线程响应设置了严格埋点（如输入超时 5s、前台广播 10s、后台广播 60s）。一旦超时未解除埋点，AMS 就会触发 ANR 并 dump `traces.txt`；耗时任务应交由异步线程、WorkManager 或前台服务处理。

---

## 三、完整闭环总结：ATMS 与 AMS 的“双剑合璧”

在现代 Android 中，当用户点击一个 App 图标时，一场由“董事会”协同指挥的戏剧上演了：

1. **接请求**：Launcher 发起启动请求，ATMS 接收并解析 Intent。
2. **做决策**：ATMS 发现目标进程不存在，于是向 AMS 发出“人事需求”。
3. **招人才**：AMS 命令 Zygote 孵化新进程，新进程启动后向 AMS 报到。
4. **下指令**：AMS 通知 ATMS “人招到了”，ATMS 随即通过 `ClientLifecycleManager` 下发事务，让新进程真正执行 `onCreate` 等生命周期。
5. **交画师**：ATMS 将排好版的界面交给 WMS 渲染，AMS 则在后台默默调整该进程的内存优先级，确保其流畅运行。

至此，AMS 的“人事招聘、资源调配、全局通信、系统维稳”四大核心拼图也彻底完整了！ATMS 管“面子”（界面与任务栈），AMS 管“里子”（进程与内存），两者各司其职，共同撑起了现代 Android 的庞大帝国。

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：现代 Android（Android 10+）中，ATMS 和 AMS 分别是如何分工的？
> **ATMS 管“面子”，AMS 管“里子”。** ATMS 负责 Activity 生命周期调度、任务栈（Task）与窗口层级排布；AMS 退居幕后负责进程生命周期（Zygote 孵化/注册/销毁）、LRU 与五级进程内存优先级调度、Service/BroadcastReceiver/ContentProvider 三大组件管理，以及 ANR 监控与权限校验。

> [!question]- Q2：冷启动一个尚不存在的应用进程时，AMS 与 Zygote、目标进程是如何完成闭环的？
> ATMS 发现进程不存在后请求 AMS → AMS 通过 **Socket** 通知 Zygote `fork` 新进程 → 新进程启动后通过 **Binder** 向 AMS 注册自己的 `ApplicationThread` → AMS 通知 ATMS 进程已就绪 → ATMS 通过 `ClientLifecycleManager` 下发启动事务执行 `onCreate`。

> [!question]- Q3：系统内存告急时，AMS 依据什么策略回收进程？
> AMS 维护 **LRU（最近最少使用）进程列表** 和 **五级进程模型**（前台进程 → 可见进程 → 服务进程 → 后台进程 → 空进程），优先从最底层的**空进程**开始逐级查杀，以保全前台核心应用的流畅运行。

---

## 关联知识（AI 图谱）
- [[01-技术体系/Android/Framework与系统服务/SystemServer|SystemServer]]
- [[01-技术体系/Android/Framework与系统服务/ATMS|ATMS]]
- [[01-技术体系/Android/Framework与系统服务/Activity|Activity]]
- [[01-技术体系/Android/Framework与系统服务/Activity核心调用链路|Activity核心调用链路]]
- [[01-技术体系/Android/Framework与系统服务/四大组件工作原理|四大组件工作原理]]
- [[01-技术体系/Android/跨进程与SDK/IPC|IPC 与 Binder]]
