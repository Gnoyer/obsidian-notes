---
title: "WMS"
domain: 客户端
category: UI与渲染体系
tags:
  - 客户端
  - 安卓开发者中心
status: refined
source: yuque
updated: 2026-12-15
---

# WMS

> [!abstract] 10 秒速览
> 1. **纯粹的窗口层级树**：现代 WMS 专注窗口本身，以 `RootWindowContainer` 为根、`WindowState` 为最小核心单元、`WindowToken` 做归属与权限校验凭证。
> 2. **四大管家职能**：窗口排版与 Surface 分配、`WindowAnimator` 窗口动画、协助 IMS 做触摸分发中转、配合 ATMS 的 DisplayArea 支持多窗口模式。
> 3. **SystemServer 铁三角协同**：ATMS 管任务与 Activity 站位，WMS 建 `WindowState` 并通过 `SurfaceControl` 交 SurfaceFlinger 合成上屏，同时把焦点与位置同步给 IMS。
> 4. **双 Binder 缓冲通信**：应用端通过 `IWindowSession`（Session 代理）批量处理琐碎请求，WMS 通过 `IWindow` 反向回调通知 `ViewRootImpl`。

---

按照我们之前梳理的“模块化+闭环总结”模板，结合最新的现代架构，我们将 WMS 的完整体系重新拆解为以下**五大核心模块**：

```mermaid
flowchart LR
    subgraph App["应用进程（App）"]
        VRI["ViewRootImpl<br/>持有 IWindow 回调"]
    end

    subgraph SS["SystemServer 进程"]
        ATMS["ATMS<br/>管理 Task / ActivityRecord 站位图"]
        WMS["WMS<br/>RootWindowContainer → WindowToken → WindowState"]
        IMS["IMS<br/>输入事件分发"]
    end

    SF["SurfaceFlinger<br/>图像合成与上屏"]

    VRI -- "IWindowSession (Binder)" --> WMS
    WMS -- "IWindow 回调（尺寸/焦点变化）" --> VRI
    ATMS -- "共享 RootWindowContainer 与站位图" --> WMS
    WMS -- "同步窗口焦点与边界" --> IMS
    WMS -- "SurfaceControl 提交排版与层级" --> SF
```

### 1. 核心架构：纯粹的窗口层级树

现代 WMS 不再管理 `DisplayContent` 和 `Task`，它的内存对象树只专注于“窗口”本身：

* **RootWindowContainer（根容器）**：WMS 窗口体系的根节点，在 WMS 构造时创建，并传递给 ATMS 共享。
* **WindowState（窗口状态）**：WMS 管理的**最小核心单元**。它代表一个具体的窗口（如 Activity 窗口、Dialog、系统状态栏等），记录了该窗口的位置、大小、可见性、Z-Order 等排版信息。
* **WindowToken（窗口令牌）**：与应用端一一对应，标识一组窗口的归属，是 WMS 进行权限校验和防滥用的核心凭证。

### 2. 核心职责：四大“管家”职能

WMS 现在只负责“界面”相关的状态和属性，具体包括：

* **窗口排版与 Surface 分配**：决定窗口的尺寸、位置、Z-Order 层叠顺序，并为每个窗口分配一块 Surface（图形缓冲区）。
* **窗口动画管理**：通过专门的 `WindowAnimator` 子系统，负责窗口切换、启动、关闭时的过渡动画。
* **输入系统的中转站**：WMS 掌握所有窗口的位置和层级。当 IMS 收到触摸事件时，WMS 负责计算出“当前哪个窗口应该接收此事件”，并协助 IMS 完成精准分发。
* **多窗口模式支持**：配合 ATMS 的 DisplayArea，处理分屏、画中画（PiP）、自由窗口等模式下的窗口边界计算。

### 3. 诞生与启动：高优先级的系统服务

WMS 在 `SystemServer` 进程中启动，其初始化顺序极其关键：

* **创建与线程切换**：通过 `WindowManagerService.main()` 创建。为了保证显示初始化的优先级，WMS 的构造逻辑会被强制扔到 `DisplayThread` 线程执行。
* **服务注册**：通过 `ServiceManager.addService()` 注册为实名 Binder Service，使客户端能通过 Binder 获取 WMS 代理。
* **核心组件初始化**：在构造方法中，WMS 会保存 IMS 的引用，初始化窗口策略类 `PhoneWindowManager`（定义状态栏多高、键盘怎么顶等规范），并创建 `WindowAnimator` 和 `RootWindowContainer`。

### 4. 跨服务协同：与 ATMS、IMS 的“铁三角”

现代 WMS 的运作高度依赖与其他核心服务的配合：

* **与 ATMS 交互**：ATMS 在内存中把 Task 和 ActivityRecord 的位置排好后，会把“站位图”交给 WMS。WMS 据此创建真正的 `WindowState`，并为其分配 Surface。
* **与 IMS 交互**：WMS 将窗口的焦点信息和位置大小信息传递给 IMS，IMS 据此确定输入事件的最终分发目标。
* **与 SurfaceFlinger 交互**：WMS 只负责计算窗口的层叠顺序和显示区域，不直接画图。它通过 `SurfaceControl` 将排版信息提交给 SurfaceFlinger，由后者负责最终的图像合成和上屏。

> [!warning] 常见认知误区：WMS 并不负责画图
> WMS 只做“排座位”（计算尺寸、位置、Z-Order、可见性）和分配 Surface；真正的图形绘制在 App 进程（主线程 + RenderThread + GPU），最终的多窗口合成上屏由 **SurfaceFlinger** 完成。

### 5. 通信机制：Session 与 IWindowSession

由于 WMS 面向全系统所有应用服务，如果每个应用的“小请求”都直接通过 WMS 处理，会极大加重系统负担。因此 WMS 采用了 Session 机制：

* **IWindowSession**：WMS 通过 `openSession()` 接口向外界开放 Session。客户端的一些琐碎杂事（如频繁的属性更新）交由 Session 解决，起到缓冲和代理的作用。
* **IWindow**：App 进程会为每个 Activity 创建一个实现 `IWindow` 的 Binder 对象传给 WMS。当 WMS 检测到窗口需要调整大小或重新获取焦点时，会通过这个回调通知 App 进程（由 `ViewRootImpl` 接收）。

> [!tip] 架构设计洞察：为什么要拆出 `IWindowSession` + `IWindow`？
> - **`IWindowSession`** 是“进程级会话代理”，避免所有 App 的高频窗口属性调用全部打在单一 WMS 入口上，并隔离不同客户端状态。
> - **`IWindow`** 是“窗口级反向通道”，让 WMS 能在尺寸变化、焦点切换等时机精准回调对应窗口的 `ViewRootImpl`。

---

### 💡 完整闭环总结

现代 WMS 的完整工作流可以浓缩为以下四步：

1. **接请求**：应用进程通过 Binder 获取 WMS 代理，并通过 `IWindowSession` 发起添加窗口的请求。
2. **建档案**：WMS 验证 Token 权限后，创建 `WindowState` 记录窗口信息，并为其分配一块 Surface。
3. **排座位**：WMS 根据窗口类型计算 Z-Order 层级、大小和位置，并执行窗口动画。
4. **交画师与邮递员**：WMS 将排版好的 Surface 和层级信息交给 SurfaceFlinger 渲染上屏；同时更新窗口位置信息给 IMS，准备接收用户的触摸事件。

至此，现代 WMS 的“核心架构、四大职责、启动流程、跨服务协同、通信机制”五大核心拼图彻底完整！它与 ATMS（管任务调度）、IMS（管输入分发）各司其职，共同撑起了 Android 庞大且复杂的系统帝国。

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：现代 WMS 的内存树中，`WindowState` 和 `WindowToken` 各自扮演什么角色？
> `WindowState` 是 WMS 管理的最小核心单元，代表一个具体窗口，记录尺寸、位置、可见性、Z-Order 等排版信息；`WindowToken` 与应用端窗口归属一一对应，用于权限校验和防止窗口滥用。

> [!question]- Q2：触摸屏幕时，为什么 IMS 需要依赖 WMS 才能把事件准确发给目标窗口？
> 因为 WMS 掌握全系统所有窗口的焦点信息、位置边界和 Z-Order 层叠顺序；WMS 将这些窗口布局信息同步给 IMS，IMS 据此判断当前触摸坐标应分发给哪个窗口。

> [!question]- Q3：WMS 的 `IWindowSession` 和 `IWindow` 分别用于哪个方向的通信？
> `IWindowSession` 用于 **App → WMS**（通过 `openSession()` 创建，代理客户端添加/更新窗口等高频请求，减轻 WMS 负担）；`IWindow` 用于 **WMS → App**（由 App 为窗口创建并传给 WMS，用于回调 `ViewRootImpl` 通知尺寸或焦点变化）。

---

## 关联知识（AI 图谱）
- [[01-技术体系/Android/Framework与系统服务/SystemServer|SystemServer]]
- [[01-技术体系/Android/UI与渲染体系/Window|Window]]
- [[01-技术体系/Android/UI与渲染体系/UI绘制|UI绘制]]
- [[01-技术体系/Android/Framework与系统服务/IMS|IMS]]
