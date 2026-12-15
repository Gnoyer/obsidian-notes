---
title: "ATMS"
domain: 客户端
category: Framework与系统服务
tags:
  - 客户端
  - 安卓开发者中心
status: refined
source: yuque
updated: 2026-12-15
---

# ATMS

> [!abstract] 10 秒速览（复习只看这里）
> 1. **内存对象树**：ATMS 不负责画图，而是用继承自 `WindowContainer` 的倒立树（`RootWindowContainer` → `DisplayContent` → `DisplayArea` → `Task` → `ActivityRecord`）在内存中排兵布阵。
> 2. **调度与原子下发**：`ActivityStarter` 协同 PMS 完成权限校验、Intent 解析和启动模式决策，再由 `ClientLifecycleManager` 将多个生命周期打包成 `ClientTransaction` 一次性发给应用进程。
> 3. **多形态与状态记忆**：通过 `TaskOrganizer` 和 `VirtualDisplay` 支撑分屏/PiP/投屏，通过 `TaskSnapshot` 与 `RootProcessMap` 保障切后台视觉连贯与被杀后状态恢复。
> 4. **系统协同枢纽**：向上对接 App，向下对接 WMS 渲染，横向协同 AMS 孵化进程与 PMS 做包/权限校验。

---

## 一、WindowContainer 内存对象树与跨服务协同

```mermaid
flowchart TD
    RWC["RootWindowContainer<br/>剧院总控（全局唯一）"]
    DC["DisplayContent<br/>物理屏 / VirtualDisplay"]
    DA["DisplayArea<br/>舞台分区：全屏 / 分屏 / PiP / Freeform"]
    Task["Task<br/>任务栈 / Z-Order 排序"]
    AR["ActivityRecord<br/>系统侧演员档案（LIFO 栈）"]

    RWC --> DC
    DC --> DA
    DA --> Task
    Task --> AR

    ATMS["ATMS（核心枢纽）"]
    App["App 进程<br/>ClientTransaction"]
    WMS["WMS<br/>WindowState + SurfaceFlinger"]
    AMS["AMS<br/>进程孵化与内存调度"]
    PMS["PMS<br/>Intent 解析与权限校验"]

    App <--> ATMS
    ATMS --> WMS
    ATMS <--> AMS
    ATMS <--> PMS
```

---

## 二、ATMS 六大核心支柱

我们可以将现代 Android ATMS（ActivityTaskManagerService）的完整体系，深度整合为**六大核心支柱**。这六块拼图共同构建了一个从内存排兵布阵、规则校验、指令下发到跨屏形态控制的宏大闭环：

### 1. 舞台架构：WindowContainer 内存对象树

ATMS 不负责画图，它只负责在内存里“排兵布阵”。整个层级结构就像一棵倒立的树，所有节点均继承自 `WindowContainer` 抽象类，使得对整棵子树的遍历与状态变更极其高效：

* **RootWindowContainer（剧院总控）**：整个系统的最顶层，全局唯一。
* **DisplayContent（具体的舞台）**：代表一块完整的物理屏幕或虚拟屏幕。
* **DisplayArea（舞台分区）**：“逻辑窗口”。ATMS 通过划分不同的 DisplayArea，来实现全屏、分屏、画中画（PiP）、自由窗口（Freeform）等复杂形态。
* **Task（任务栈/剧组）**：代表一个独立的应用任务（如微信的所有页面）。Task 被放置在 DisplayArea 中，ATMS 通过管理 Task 的前后顺序（Z-Order）来决定哪个应用在前台显示。
* **ActivityRecord（演员档案）**：代表具体的 Activity 页面。它是 ATMS 最核心的数据结构，并非真实的 Activity 对象，而是系统服务在内存中建立的“档案”，记录了页面的所有状态信息（如可见性、所属 Task、启动 Intent 等）。多个 ActivityRecord 以“栈”的结构（后进先出）存放在 Task 中。

### 2. 调度大脑：ActivityStarter 与规则校验

当应用发起 `startActivity()` 时，ATMS 内部最核心的决策机构 `ActivityStarter` 就会开始工作。但在做最终决策前，必须经过严格的规则校验：

* **权限与安全校验**：系统会检查发起方和目标方是否有对应的 permission，处理跨应用调用的 `exported` 属性和 `grant-uri-permission` 等安全机制。
* **Intent 解析 (IntentResolver)**：如果是隐式 Intent，ATMS 会协同 PMS 查找 Manifest，解析出所有匹配的组件，并根据优先级和过滤条件决定最终启动谁。
* **启动模式决策**：根据 Intent 中的 Flags 和 Manifest 中的 launchMode，决定 Activity 的调度策略：
  * **Standard**：每次启动都新建一个 ActivityRecord，压入当前 Task 栈顶。
  * **SingleTop**：如果目标 Activity 刚好在栈顶，就不新建，直接回调 `onNewIntent()`；否则正常新建。
  * **SingleTask**：全局搜索包含该 Activity 的 Task，若有则将其挪到最前面，并销毁其上方的所有 Activity（Clear Top），然后回调 `onNewIntent()`。
  * **SingleInstance**：单独开辟一个全新的 Task（独占一个 DisplayArea），且该 Task 永远只有这一个 Activity。

> [!warning] 实战避坑：`ActivityRecord` ≠ 真实 `Activity` 对象
> 很多开发者误以为进程被杀后任务栈也会立刻清空。实际上 `ActivityRecord` 存活在 `system_server` 进程的 ATMS 内存中；即使应用进程被 AMS 回收，系统侧的 `ActivityRecord` 仍会保留“待恢复”档案，待用户返回时重新拉起进程并恢复状态。

### 3. 指令下发：ClientLifecycleManager 事务打包

ATMS 在内存中把 Task 和 ActivityRecord 的位置排好后，需要通知应用进程去真正执行页面的创建和销毁。
现代 ATMS 引入了 `ClientLifecycleManager` 和 `ClientTransaction`（客户端事务）机制：ATMS 把一系列的生命周期操作（如：先 Pause 旧页面 -> 再 Resume 新页面）打包成一个 Transaction 事务，通过 Binder 一次性发给应用进程。应用进程的 `ActivityThread` 收到后按顺序执行，保证了状态切换的原子性和流畅性。

> [!tip] 架构演进：为什么引入 `ClientTransaction`？
> 早期 Android 对 `scheduleLaunchActivity`、`schedulePauseActivity` 等每个生命周期都要单独发起一次 Binder IPC，容易出现跨进程状态乱序和额外开销；打包为 `ClientTransaction` 后一次 IPC 即可原子化推进完整状态机。

### 4. 形态控制：TaskOrganizer 与 VirtualDisplay

随着折叠屏、车载多屏的普及，ATMS 的“舞台”不再局限于单一物理屏幕：

* **TaskOrganizer（任务组织者）**：ATMS 允许外部应用（如系统桌面 Launcher）通过此机制接管特定 Task 的窗口布局，极大地解耦了 ATMS 和 WMS，让桌面应用能自由定义分屏或画中画的样式。
* **VirtualDisplay（虚拟显示）**：ATMS 可以动态创建虚拟的 DisplayContent。例如开启无线投屏或启动 VR 应用时，ATMS 会在内存中凭空捏造一个舞台，并将特定的 Task 扔进去渲染。

### 5. 状态记忆：TaskSnapshot 与进程映射

ATMS 不仅管“启动”，还要管“恢复”和“状态记忆”：

* **TaskSnapshot（任务快照）**：当用户切走一个应用时，ATMS 会记录该 Task 的截图和状态。切回时优先展示快照，同时通知应用执行 `onResume`，保证视觉无缝衔接。
* **RootProcessMap 与进程绑定**：ATMS 内部维护着庞大的映射表，记录哪些 Task/Activity 绑定了哪些应用进程。当系统内存紧张，AMS 杀掉后台进程后，ATMS 会根据映射表将对应的 ActivityRecord 标记为“待恢复”，等进程被重新拉起时，再下发恢复 Bundle 的事务。

### 6. 协同枢纽：跨服务交互

ATMS 并非孤立工作，它是整个系统的协同枢纽：向上对接 App 进程，向下对接 WMS（WindowManagerService，负责真正的 UI 渲染与显示），横向协同 AMS（负责进程孵化与内存分配）与 PMS（负责包信息与权限校验）。

---

## 三、终极全景闭环总结

如果把 ATMS 看作一个完整的操作系统级服务，它的全貌可以浓缩为以下**完整工作流**：

1. **接请求**：应用调用 `startActivity`，请求通过 Binder 传给 ATMS。
2. **做校验与决策**：ATMS 内部的 `ActivityStarter` 协同 PMS 进行权限与 Intent 解析，根据启动模式在内存的 DisplayArea 和 Task 树中进行增、删、挪操作，并更新 ActivityRecord 的状态。若发现目标进程不存在，则向 AMS 发出“人事需求”孵化新进程。
3. **下指令**：ATMS 通过 `ClientLifecycleManager` 将生命周期事务打包，反向发给应用进程，保证原子化执行。
4. **交画师**：ATMS 把排好版的“站位图”交给 WMS，WMS 据此创建真正的 `WindowState`，最终由 SurfaceFlinger 渲染到屏幕上。
5. **状态维持**：在应用切换时，通过 `TaskSnapshot` 维持视觉连贯，并通过 `RootProcessMap` 协同 AMS 处理进程被杀后的无缝恢复。

至此，ATMS 的“舞台架构、调度大脑、指令下发、形态控制、状态记忆、协同枢纽”六大核心拼图彻底完整，共同撑起了现代 Android 庞大且复杂的窗口与任务帝国！

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：ATMS 的 `WindowContainer` 内存对象树从顶到底由哪五层构成？
> 依次是：`RootWindowContainer`（全局唯一总控）→ `DisplayContent`（物理/虚拟屏幕）→ `DisplayArea`（逻辑分区：全屏/分屏/PiP/Freeform）→ `Task`（任务栈，按 Z-Order 排序）→ `ActivityRecord`（系统侧页面档案，栈式存放）。

> [!question]- Q2：`ClientLifecycleManager` 和 `ClientTransaction` 解决了什么问题？
> 将一系列生命周期操作（如先 Pause 旧页面再 Resume 新页面）打包为一个事务，通过一次 Binder 通信下发给应用进程的 `ActivityThread` 按序执行，保证状态切换的**原子性与流畅性**。

> [!question]- Q3：当后台应用进程被 AMS 杀掉后，ATMS 如何保障用户切回时的无缝恢复？
> 一方面切后台时 ATMS 已保存 `TaskSnapshot` 用于切回时先展示视觉快照；另一方面 ATMS 通过 `RootProcessMap` 将关联的 `ActivityRecord` 标记为“待恢复”，等进程被重新拉起后下发恢复 Bundle 的事务。

---

## 关联知识（AI 图谱）
- [[01-技术体系/Android/Framework与系统服务/AMS|AMS]]
- [[01-技术体系/Android/Framework与系统服务/Activity核心调用链路|Activity核心调用链路]]
- [[01-技术体系/Android/UI与渲染体系/WMS|WMS]]
