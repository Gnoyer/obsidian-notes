---
title: "Activity核心调用链路"
domain: 客户端
category: Framework与系统服务
tags:
  - 客户端
  - 安卓开发者中心
status: refined
source: yuque
updated: 2026-12-15
---

# Activity核心调用链路

> [!abstract] 10 秒速览（复习只看这里）
> 1. **四阶段跨进程主线**：发起端应用进程（`Instrumentation` → Binder）→ `system_server`（`ATMS`/`PMS`/`ActivityStarter`/`AMS`）→ 目标应用进程（`ApplicationThread` → `ActivityThread` → `Instrumentation` 反射创建）→ 渲染输出（`WMS` + `SurfaceFlinger`）。
> 2. **冷启动分支点**：`system_server` 决策时若目标进程不存在，由 `AMS` 通知 `Zygote` 孵化新进程；若已存在则直接打包事务下发。
> 3. **双向 Binder 角色**：去程用 `IActivityTaskManager.Proxy` 找系统服务，回程系统服务把 `ClientTransaction` 投递到目标进程的 `ApplicationThread` 信箱，再切回 `ActivityThread` 主线程执行。
> 4. **系统侧与客户端对象隔离**：`ActivityRecord` 和 `Task` 只是系统侧内存档案，真正的 `Activity` 实例由 `Instrumentation` 在应用进程反射创建。

---

## 一、动态主线（冷启动的 4 步流转）

*💡 阅读提示：这里只看“动作”，忽略底层数据结构细节，感受数据是如何在不同进程间流转的。*

```mermaid
sequenceDiagram
    participant Caller as 发起端 App<br/>MainActivity / Instrumentation
    participant SS as system_server<br/>ATMS / ActivityStarter / PMS / AMS
    participant Zygote as Zygote 进程
    participant Target as 目标 App<br/>ApplicationThread / ActivityThread
    participant Render as WMS & SurfaceFlinger

    Caller->>SS: 1-3. startActivity() → 封装 Intent → IActivityTaskManager.Proxy
    SS->>SS: 4-5. PMS 校验 + ActivityStarter 决策 Task
    opt 目标进程不存在（冷启动）
        SS->>Zygote: 6. AMS 通知 Zygote 孵化新进程
        Zygote-->>Target: fork 新进程并向系统报到
    end
    SS->>Target: 7-8. 打包 ClientTransaction 反向发给 ApplicationThread
    Target->>Target: 9-10. ActivityThread 主线程调度 → Instrumentation 反射创建并回调 onCreate/onStart/onResume
    Target->>Render: 11-12. WMS 分配窗口 → SurfaceFlinger 合成上屏
```

### 阶段 1：客户端申请 (应用进程)
1. **发起请求**：用户点击，`MainActivity` 调用 `startActivity()`。
2. **打包指令**：`Instrumentation` 整理 [Intent](https://www.yuque.com/zagul/egrezr/cvndxu7thxodqzh6)，将其封装为跨进程请求。
3. **跨进程发送**：通过 Binder 代理 (`IActivityTaskManager.Proxy`)，将请求发送给系统服务。

### 阶段 2：系统决策 (system_server 进程)
4. **接收请求**：`ATMS` 接收请求，并找 `PackageManager` 确认目标组件是否存在及权限。
5. **制定计划**：`ActivityStarter` 根据 LaunchMode 和 Flags，决定目标 Activity 进哪个任务栈（Task）。
6. **进程调度**：
   * **若进程不存在**：`AMS` 介入，通知 `Zygote` 孵化新进程。
   * **若进程已存在**：直接进入下一步。
7. **下发指令**：系统将启动任务打包（`ClientTransaction`），通过 Binder 反向发给应用进程。

### 阶段 3：客户端执行 (目标应用进程)
8. **接收指令**：应用进程的 `ApplicationThread` 收到系统指令。
9. **主线程调度**：`ActivityThread` 解析指令，安排在主线程执行。
10. **创建与回调**：`Instrumentation` 利用反射创建真实的 `Activity` 对象，并依次回调 `onCreate()` -> `onStart()` -> `onResume()`。

### 阶段 4：界面显示 (系统底层)
11. **窗口配置**：`WMS` 为新 Activity 分配窗口、计算层级和大小。
12. **图形合成**：`SurfaceFlinger` 将绘制好的图层合成，最终输出到物理屏幕。

> [!warning] 实战避坑：`ApplicationThread` 运行在 Binder 线程池，不是主线程！
> `system_server` 反向回调 `ApplicationThread` 时代码执行在 Binder 线程，绝对不能直接操作 UI；因此必须由 `ActivityThread` 的 `Handler`（`H`）把 `ClientTransaction` 投递到主线程 `Looper` 中执行生命周期回调。

> [!tip] 工程洞察：为什么插件化/热修复常 Hook `Instrumentation`？
> `Instrumentation` 既是客户端发起 `startActivity` 的出口，又是目标进程反射创建 `Activity`（`newActivity`）和触发生命周期的入口，因此在启动链路中处于最关键的“大管家”拦截点。

---

## 二、静态字典 A（核心角色职责表）

*💡 阅读提示：当你在上面的流程中看不懂某个角色时，来这里查它的“人设”。*

| **归属进程** | **核心角色** | **核心职责 (一句话总结)** |
| :--- | :--- | :--- |
| **应用进程** | **Instrumentation** | **大管家/代办**：负责封装 Intent、拦截测试、反射创建 Activity、回调生命周期。 |
| **应用进程** | **ActivityThread** | **主线程调度中枢**：应用的主线程，通过 Looper 消费系统发来的消息，驱动 UI 更新。 |
| **应用进程** | **ApplicationThread** | **Binder 接收器**：应用进程在系统侧的“信箱”，专门负责接收 system_server 的跨进程指令。 |
| **system_server** | **ATMS** | **任务栈总指挥**：管理 Display、Stack、Task 层级，决定哪个页面该显示、哪个该暂停。 |
| **system_server** | **AMS** | **进程与资源大管家**：管理进程的生死（配合 Zygote）、内存分配，以及 Service/Provider 的调度。 |
| **system_server** | **PMS** | **应用档案管理员**：解析 Manifest，检查组件是否存在、权限是否匹配、提供元数据。 |
| **system_server** | **WMS** | **窗口排版师**：管理窗口的添加、Z轴遮挡、焦点分配，配合 SurfaceFlinger 渲染画面。 |
| **Native** | **SurfaceFlinger** | **画师**：接收所有窗口的图形数据，进行图层合成，最终刷新到屏幕上。 |

---

## 三、静态字典 B（关键数据结构/概念）

*💡 阅读提示：这些是系统在做决策时，内存中实际存在的“对象”。*

| **数据结构/概念** | **所在阶段** | **作用解析** |
| :--- | :--- | :--- |
| **Intent** | 发起请求 | 启动的“车票”，包含要去哪（包名/类名）以及怎么去（Flags）。 |
| **ActivityRecord** | 系统决策 | **系统侧的档案**：注意！这不是真实的 Activity，而是系统在内存中记录该 Activity 状态（如是否暂停、所属 Task）的对象。 |
| **Task** | 系统决策 | **返回栈**：管理 Activity 的后进先出（LIFO）队列，决定按返回键回退到哪里。 |
| **ActivityStarter** | 系统决策 | **决策大脑**：一个逻辑类，负责计算复杂的启动规则（如 singleTask 该怎么复用栈）。 |
| **ClientTransaction** | 下发指令 | **指令包裹**：Android 9.0 引入的机制，将多个生命周期操作（如 launch + resume）打包成一个事务下发，保证执行的原子性。 |

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：`ActivityThread` 和 `ApplicationThread` 在启动链路中各自扮演什么角色？
> `ApplicationThread` 是应用进程暴露给 `system_server` 的 **Binder 接收器（信箱）**，运行在 Binder 线程接收系统下发的 `ClientTransaction`；`ActivityThread` 是**主线程调度中枢**，负责通过主线程 `Looper` 消费事务并驱动 UI 与生命周期执行。

> [!question]- Q2：`ActivityRecord` 和真实的 `Activity` 对象分别在哪个进程、由谁创建？
> `ActivityRecord` 存活在 `system_server` 进程，是 ATMS/ActivityStarter 在决策阶段创建的系统侧状态档案；真实的 `Activity` 对象由目标应用进程的 `Instrumentation` 通过反射创建。

> [!question]- Q3：为什么 Android 9.0 要引入 `ClientTransaction`？
> 为了将多个生命周期操作（如 `launch` + `resume`）打包成一个事务一次性通过 Binder 下发，减少跨进程通信次数并保证生命周期执行的原子性。

---

## 关联知识（AI 图谱）
- [[01-技术体系/Android/Framework与系统服务/Activity|Activity]]
- [[01-技术体系/Android/Framework与系统服务/AMS|AMS]]
- [[01-技术体系/Android/Framework与系统服务/ATMS|ATMS]]
- [[01-技术体系/Android/Framework与系统服务/应用启动到画面显示的全流程|应用启动到画面显示的全流程]]
