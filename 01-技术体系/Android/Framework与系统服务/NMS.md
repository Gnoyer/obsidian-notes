---
title: "NMS"
domain: 客户端
category: Framework与系统服务
tags:
  - 客户端
  - 安卓开发者中心
status: refined
source: yuque
updated: 2026-12-15
---

# NMS

> [!abstract] 10 秒速览（复习只看这里）
> 1. **大脑与画师分离**：NMS（`NotificationManagerService`）只负责校验、决策与持久化，真正的 UI 渲染交给 **SystemUI**（通过 `IStatusBar` 回调）。
> 2. **渠道决定打扰级别**：Android 8.0 引入 Notification Channels，NMS 按渠道的 Importance（`BLOCKED` ~ `HIGH`）决定是否响铃、震动或弹出 Heads-up 横幅。
> 3. **分发枢纽**：通过 `NotificationListenerService`（`BIND_NOTIFICATION_LISTENER_SERVICE`）把 `StatusBarNotification` 实时同步给手表、桌面等外部监听者。
> 4. **重启不丢状态**：所有 `NotificationRecord` 持久化在 SQLite（`notification_records`），设备重启或 SystemUI 崩溃后自动恢复。

---

## 一、核心架构：通知的“流水线”

```mermaid
flowchart LR
    App["App 进程<br/>NotificationManager.notify()"] -- "Binder IPC<br/>enqueueNotification()" --> NMS["NMS（SystemServer）<br/>校验 / 渠道决策 / 排序<br/>封装 NotificationRecord"]
    NMS -- "校验 UID 与包名" --> PMS["PMS"]
    NMS -- "持久化落盘" --> DB["SQLite<br/>notification_records"]
    NMS -- "IStatusBar 回调" --> SUI["SystemUI 进程<br/>状态栏图标 / 通知卡片 / Heads-up"]
    SUI -- "申请高优先级悬浮窗" --> WMS["WMS"]
    NMS -- "onPosted() / onRemoved()<br/>StatusBarNotification (SBN)" --> NLS["NotificationListenerService<br/>手表 / 无障碍 / 桌面启动器"]
```

NMS 并非孤立工作，它通过 Binder 机制与应用层和 UI 层紧密交互，形成了一条高效的消息流水线：

* **应用层入口**：应用通过 `NotificationManager.notify()` 发送通知。这只是一个门面 API，底层会通过 Binder 调用 NMS 的 `enqueueNotification()` 方法。
* **NMS 核心处理**：NMS 接收到请求后，会进行合法性校验（包名、UID、通知渠道等），将其封装为内部的 `NotificationRecord`，并写入 SQLite 数据库持久化（防止重启丢失）。
* **SystemUI 渲染**：NMS 处理完毕后，会通过注册的回调接口（`IStatusBar`）将通知推送到 SystemUI 进程。SystemUI 负责最终在状态栏显示图标、在下拉面板展示通知卡片，或弹出顶部横幅（Heads-up Notification）。

---

## 二、调度大脑：优先级与渠道管理

面对每天成百上千条涌入的推送，NMS 必须决定“谁该响铃震动，谁该静默显示”：

* **通知渠道 (Notification Channels)**：Android 8.0 引入的机制。NMS 强制要求应用将通知分类到不同的渠道（如“私信”、“系统更新”），用户可以针对每个渠道独立设置重要性级别。
* **重要性级别 (Importance)**：NMS 根据渠道设定的级别（从 `BLOCKED` 到 `HIGH`），决定该通知的打扰程度。例如，只有 `HIGH` 及以上级别的通知才能触发 Heads-up 弹窗和声音。
* **排序与过滤**：NMS 维护着一个全局的通知队列，根据时间、重要性、是否正在前台等条件动态调整通知的展示顺序。

> [!warning] 实战避坑：通知渠道“一经创建，应用不可单方面提权”
> Android 8.0+ 中，渠道创建后其 Importance 级别由**用户设置接管**；应用代码后续调高同一个 `channelId` 的优先级不会生效（甚至重复高频发通知会被 NMS 限流丢弃），修改打扰级别必须引导用户去系统设置页或合理规划新渠道。

---

## 三、分发枢纽：NotificationListenerService

NMS 不仅要把通知展示给用户，还要把通知事件分发给其他系统组件或第三方应用：

* **外部监听**：任何声明了 `BIND_NOTIFICATION_LISTENER_SERVICE` 权限的应用（如智能手表同步应用、无障碍服务、桌面启动器），都可以注册为监听器。
* **事件广播**：当有新通知发布、被用户滑动删除、或被应用主动清除时，NMS 会通过 `onPosted()`、`onRemoved()` 等回调，将 `StatusBarNotification` (SBN) 实时推送给这些监听器。

---

## 四、状态记忆：持久化与恢复

NMS 必须保证通知状态的绝对可靠：

* **SQLite 存储**：NMS 会将所有的 `NotificationRecord` 写入磁盘上的 SQLite 表（`notification_records`）。
* **无缝恢复**：当设备重启或 SystemUI 崩溃重启后，NMS 会从数据库中读取历史记录，重新推送到 SystemUI，确保用户下拉通知栏时，之前的未读消息依然存在。

---

## 五、协同枢纽：跨服务交互

NMS 需要与多个核心服务紧密配合：

* **与 SystemUI 交互**：NMS 是“大脑”，SystemUI 是“画师”。NMS 决定发什么通知，SystemUI 决定怎么画（充气布局、播放动画）。
* **与 WMS (WindowManagerService) 交互**：当 NMS 决定弹出 Heads-up 横幅时，需要 WMS 为其分配一个高优先级的系统窗口，确保它能悬浮在所有普通应用之上。
* **与 PMS (PackageManagerService) 交互**：NMS 在接收通知时，会向 PMS 校验发送方的 UID 和包名是否匹配，防止恶意应用伪造其他应用的通知。

> [!tip] 架构洞察：为什么 NMS 不自己画通知？
> 把**策略/数据（SystemServer 内的 NMS）**与**UI 渲染（独立进程 SystemUI）**解耦，一方面避免复杂 RemoteViews 布局崩溃拖垮整个 `SystemServer`，另一方面让 SystemUI 崩掉重启后能立刻从 NMS 恢复全部未读通知。

---

## 💡 完整闭环总结

NMS 的完整工作流可以浓缩为以下四步：

1. **接请求**：应用调用 `notify()`，通过 Binder 跨进程将数据交给 NMS。
2. **做决策**：NMS 校验权限、匹配通知渠道、计算重要性级别，生成 `NotificationRecord` 并落盘。
3. **下指令**：NMS 通过回调接口将通知推送到 SystemUI，同时广播给所有注册的 `NotificationListenerService`。
4. **交画师**：SystemUI 收到数据后，根据重要性级别渲染状态栏图标、通知列表项或 Heads-up 弹窗，最终呈现给用户。

至此，NMS 的“核心架构、调度大脑、分发枢纽、状态记忆、协同枢纽”五大核心拼图彻底完整！它与 AMS、ATMS、WMS、PMS 共同构成了 Android 系统最核心的服务矩阵。

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：如果 SystemUI 进程意外崩溃重启，通知栏里的未读通知会全部丢失吗？
> **不会。** NMS 将所有 `NotificationRecord` 持久化在 SQLite 的 `notification_records` 表中；SystemUI 重启并重新注册 `IStatusBar` 后，NMS 会重新把历史通知推送过去完成无缝恢复。

> [!question]- Q2：恶意应用在调用 `NotificationManager.notify()` 时伪造微信的包名，能成功冒充微信发通知吗？
> **不能。** NMS 收到 Binder 请求后会向 PMS 校验发送方的真实 UID 与声明包名是否一致，不匹配会直接拦截。

> [!question]- Q3：智能手表同步 App 是如何实时拿到手机上所有新通知和已清除通知的？
> 通过声明 `BIND_NOTIFICATION_LISTENER_SERVICE` 权限并继承 `NotificationListenerService`；NMS 在通知发布或移除时会回调其 `onPosted()` / `onRemoved()`，下发 `StatusBarNotification` (SBN)。

---

## 关联知识（AI 图谱）
- [[01-技术体系/Android/Framework与系统服务/SystemServer|SystemServer]]
- [[01-技术体系/Android/Framework与系统服务/Manager|Manager 代理模式]]
