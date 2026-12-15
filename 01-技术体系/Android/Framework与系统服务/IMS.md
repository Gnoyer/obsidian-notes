---
title: "IMS"
domain: 客户端
category: Framework与系统服务
tags:
  - 客户端
  - 安卓开发者中心
status: refined
source: yuque
updated: 2026-12-15
---

# IMS

> [!abstract] 10 秒速览（复习只看这里）
> 1. **核心定位**：`InputManagerService` 运行在 `system_server` 中，是 Android 输入系统的“邮政局”，负责监听硬件设备并将事件精准投递到目标窗口。
> 2. **双核心 Native 线程**：`InputReaderThread` 通过 `EventHub`（`epoll` + `inotify`）读取 `/dev/input/eventX` 并加工成 `MotionEvent`/`KeyEvent`；`InputDispatcherThread` 根据 WMS 同步的窗口信息查找目标窗口。
> 3. **Socket 跨进程传输**：事件分发走的是基于 Unix Domain Socket 的 **InputChannel**，而非 Binder，最终由应用进程的 `ViewRootImpl` 接收并分发给 View 树。
> 4. **策略拦截与 ANR 监控**：通过 `InputDispatcherPolicy` 拦截 HOME/电源等系统按键交由 `PhoneWindowManager` 处理；若应用超过 5 秒未消费输入事件，则触发 ANR。

---

## 一、从硬件中断到 View 树的四层流水线

```mermaid
flowchart LR
    subgraph Kernel["Linux Kernel 层"]
        Dev["/dev/input/eventX<br/>硬件中断写入 RawEvent"]
    end

    subgraph Native["Native 层 (C++) / system_server"]
        EH["EventHub<br/>epoll + inotify 监听"]
        IR["InputReaderThread<br/>InputMapper 加工 MotionEvent/KeyEvent"]
        ID["InputDispatcherThread<br/>查找目标窗口 / 策略拦截 / ANR 监控"]
    end

    subgraph Framework["Framework 层 (Java)"]
        IMS["InputManagerService"]
        WMS["WMS<br/>同步窗口布局/Z-Order/焦点"]
    end

    subgraph App["Application 层"]
        VRI["ViewRootImpl<br/>InputChannel (Socket 接收)"]
        View["DecorView → Activity / View<br/>onTouchEvent()"]
    end

    Dev --> EH --> IR --> ID
    WMS <--> IMS
    IMS <--> ID
    ID -- "InputChannel (Socket)" --> VRI --> View
```

---

## 二、IMS 五大核心模块

在 Android 系统框架中，**IMS** 的全称是 **InputManagerService**（输入管理服务）。

如果说 AMS 是系统的“劳动局”，PMS 是“户籍管理局”，WMS 是“城市规划局”，那么 **IMS 就是整个系统的“邮政局”**。它运行在 `system_server` 进程中，是 Android 输入系统的中枢神经，全权负责监听输入设备、读取硬件事件，并将其精准投递到目标窗口。

按照我们之前的经典模板，我们可以将 IMS 的完整体系拆解为以下**五大核心模块**：

### 1. 核心架构：从硬件到应用的四层流水线

IMS 的架构跨越了从 Linux 内核到 Java 应用层的完整链路，分为四个层次：

* **Linux Kernel 层**：输入设备驱动（触摸屏、键盘、鼠标等）检测到硬件中断，将原始事件数据写入设备节点（如 `/dev/input/eventX`）。
* **Native 层 (C++)**：这是 IMS 真正干活的“车间”。包含 **EventHub**（使用 epoll 监听设备节点）、**InputReader**（读取并解析原始事件）和 **InputDispatcher**（查找目标窗口并分发事件）。
* **Framework 层 (Java)**：**InputManagerService** 作为 Java 层的入口，主要负责与 WMS 通信，获取窗口信息，并启动底层的 Native 线程。
* **Application 层**：应用进程中的 **ViewRootImpl** 通过 InputChannel（Socket 跨进程通信）接收事件，最终交由 Activity 或 View 的 `onTouchEvent` 处理。

> [!tip] 工程洞察：为什么输入事件用 `InputChannel`（Socket）而不是 Binder？
> 触摸滑动时事件频率极高（60Hz/120Hz+），且需要双向轻量级异步通知（`system_server` 推送事件 + 应用消费完回发 finish 信号用于 ANR 计时）。Unix Domain Socket 搭配 `Looper`/`epoll` 在高频小包流式传输上比 Binder 线程池调度更低延迟、更可控。

### 2. 事件读取：InputReader 的“加工车间”

IMS 内部运行着一个独立的 `InputReaderThread` 线程，它像一台不知疲倦的水泵，不断从底层抽取事件：

* **EventHub 监听**：EventHub 通过 Linux 的 `epoll` 和 `inotify` 机制，监听 `/dev/input` 目录下的所有设备节点，捕获触摸、按键以及设备的插拔事件。
* **事件加工 (InputMapper)**：InputReader 从 EventHub 获取原始事件（RawEvent）后，会根据设备类型分配对应的 Mapper（如触摸屏、物理键盘）。它负责将零散的底层坐标、压力值、按键码翻译、组装成 Android 标准的 `MotionEvent` 或 `KeyEvent`。
* **通知派发**：加工完成后，InputReader 将事件放入 InputDispatcher 的派发队列中，并唤醒分发线程。

### 3. 事件分发：InputDispatcher 的“精准投递”

IMS 内部还运行着另一个独立的 `InputDispatcherThread` 线程，负责将事件准确投递给目标窗口：

* **窗口信息同步**：WMS 在创建或调整窗口时，会将窗口的可点击区域、Z-Order、焦点状态等信息实时更新到 InputDispatcher 中。
* **目标查找**：InputDispatcher 收到事件后，会根据触摸坐标或焦点状态，在内存中的窗口列表里查找最合适的“收件人”（目标窗口）。
* **跨进程传输**：找到目标后，InputDispatcher 通过 **InputChannel**（基于 Socket 的跨进程管道）将事件发送给应用进程的 `ViewRootImpl`，最终触发 View 树的事件分发。

### 4. 策略控制与 ANR 检测：系统的“纪律委员”

IMS 不仅负责“送信”，还负责拦截和监控：

* **策略拦截 (InputDispatcherPolicy)**：对于系统级按键（如 HOME 键、电源键），IMS 会通过策略接口将其拦截并交由 `PhoneWindowManager` 处理，阻止普通应用窗口收到这些事件。
* **ANR 监控**：InputDispatcher 会死死盯着应用进程对输入事件的响应时间。如果事件分发后，应用主线程阻塞超过阈值（如 5 秒）仍未消费该事件，IMS 就会判定应用“假死”，触发 **ANR (Application Not Responding)** 弹窗。

> [!warning] 实战避坑：输入 ANR 的触发前提是“有输入事件到来”
> 主线程卡死 10 秒但用户没点屏幕、也没触发广播/服务超时，并不会立刻弹输入 ANR；只有当新的触摸/按键事件到达 `InputDispatcher` 且超过 5 秒未收到应用端的 finish 回执，才会触发 Input Dispatching Timeout ANR。

### 5. 协同枢纽：与 WMS 的“双剑合璧”

IMS 与 WMS 是形影不离的搭档，在 `SystemServer` 启动时紧密绑定：

* **WMS 提供地图**：WMS 告诉 IMS 当前屏幕上的窗口布局、哪个窗口拥有焦点、哪些区域可以响应点击。
* **IMS 汇报焦点**：当用户点击了某个窗口，IMS 会将输入焦点的变化反馈给 WMS，WMS 据此调整窗口的层级和状态。

---

## 三、完整闭环总结

IMS 的完整工作流可以浓缩为以下四步：

1. **硬件中断**：用户触摸屏幕，Linux 内核将原始数据写入 `/dev/input/eventX` 节点。
2. **读取与加工**：`InputReader` 线程通过 EventHub 读取原始数据，将其封装为标准的 `MotionEvent`，放入派发队列。
3. **查找与分发**：`InputDispatcher` 线程被唤醒，根据 WMS 提供的窗口布局查找目标窗口，并通过 Socket 管道跨进程发送给应用。
4. **应用响应**：应用进程的 `ViewRootImpl` 接收事件，交由 DecorView 和具体的 View 处理。如果处理超时，IMS 将触发 ANR。

至此，IMS 的“核心架构、事件读取、事件分发、策略与 ANR 监控、协同枢纽”五大核心拼图彻底完整！它与 AMS、ATMS、WMS、PMS、NMS 共同构成了 Android 系统最核心的服务矩阵。

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：IMS 内部负责干活的两个核心 Native 线程分别是什么？各自做什么？
> 1. **`InputReaderThread`**：通过 `EventHub`（`epoll` + `inotify`）监听 `/dev/input/eventX`，利用 `InputMapper` 将原始硬件数据加工成标准 `MotionEvent`/`KeyEvent`，并放入派发队列。
> 2. **`InputDispatcherThread`**：结合 WMS 同步的窗口布局与焦点信息查找目标窗口，通过 `InputChannel`（Socket）发送给应用进程 `ViewRootImpl`，同时负责系统按键策略拦截与 5 秒 ANR 监控。

> [!question]- Q2：按下 HOME 键或电源键时，为什么普通 App 的 Activity 收不到这个按键事件？
> `InputDispatcher` 在派发前会通过 `InputDispatcherPolicy` 策略接口拦截系统级按键，直接交由 `PhoneWindowManager` 处理，从而阻止普通应用窗口收到这些事件。

> [!question]- Q3：IMS 和 WMS 在运行期是如何双向协同的？
> **WMS 提供地图**：将窗口的可点击区域、Z-Order、焦点状态实时同步给 `InputDispatcher`；**IMS 汇报焦点**：用户点击新窗口后，IMS 将输入焦点变化反馈给 WMS，由 WMS 调整窗口层级与状态。

---

## 关联知识（AI 图谱）
- [[01-技术体系/Android/Framework与系统服务/SystemServer|SystemServer]]
- [[01-技术体系/Android/UI与渲染体系/View事件体系|View事件体系]]
- [[01-技术体系/Android/UI与渲染体系/WMS|WMS]]
