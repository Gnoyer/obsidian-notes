---
title: Activity（生命周期、启动模式、进程优先级与最近任务）
domain: 01-技术体系
category: Framework与系统服务
tags:
  - android
  - framework
  - activity
status: refined
source: yuque-merged
updated: 2026-12-15
---

# Activity

> [!abstract] 10 秒速览（复习只看这里）
> 1. **异常重建委托链**：系统配置变化或内存不足触发异常销毁时，数据保存走 `Activity` → `Window` → `DecorView` → 子 View 委托链，通过 `onSaveInstanceState` / `onRestoreInstanceState` 恢复。
> 2. **启动模式与标志位**：非 Activity Context 启动需加 `FLAG_ACTIVITY_NEW_TASK`；`Intent` Flags 优先级高于 Manifest `launchMode`，但无法指定 `singleInstance`。
> 3. **四级活跃/缓存进程模型**：前台进程 → 可见进程 → 服务进程 → 缓存进程；后台缓存进程随时会被系统终止，且**不保证调用 `onDestroy()`**。
> 4. **最近任务管理**：可通过 `finishAndRemoveTask()` 在结束所有关联 Activity 的同时将其从“最近任务”列表中移除。

> 本笔记已合并原《Android开发艺术探索/Activity》与《安卓开发者中心/Activity》两篇内容。

---

## 第一部分：异常生命周期与启动模式

```mermaid
flowchart LR
    subgraph Destroy["异常销毁阶段"]
        P["onPause"] --> S["onSaveInstanceState<br/>委托 Window → DecorView → 子View"]
        S --> ST["onStop"] --> D["onDestroy"]
    end
    subgraph Recreate["重建恢复阶段"]
        C["onCreate"] --> R["onRestoreInstanceState<br/>恢复 Bundle 状态"]
        R --> STA["onStart"] --> RE["onResume"]
    end
    D --> C
```

### 一、异常情况下Activity的生命周期

#### 1. 系统配置变化导致Activity重建
![1784192775791-92bf97f5-3f77-4ff2-a0ea-462cddef44b7.png](../../../99-系统/images/29aVbl2k9wSKzoHP/1784192775791-92bf97f5-3f77-4ff2-a0ea-462cddef44b7-913735.png)

**生命周期：** `onPause`、`onSaveInstanceState`、`onStop`、`onDestroy`

-> `onCreate`、`onRestoreInstanceState`、`onStart`、`onResume`

`onSaveInstanceState` 中保存数据、`onRestoreInstanceState` 中恢复数据

**流程：** 委托机制，Activity 委托 Window，Window 委托 DecorView，顶层容器一一通知子元素保存数据

#### 2. 内存不足导致低优先级Activity被杀死
![1784193193290-6dcd825e-5c75-4db1-a994-b2e5ee8e26d6.png](../../../99-系统/images/29aVbl2k9wSKzoHP/1784193193290-6dcd825e-5c75-4db1-a994-b2e5ee8e26d6-315759.png)

`configChanges` 常用 `locale`、`orientation`、`screensize`

> [!tip] 工程实践：View 状态自动保存的前提
> `DecorView` 向下通知子 View 保存状态时，只有**指定了 `android:id` 且实现了 `onSaveInstanceState` 的控件**（如 `EditText` 文本、`ListView` 滚动位置）才会自动保存与恢复。

### 二、启动模式

`standard` 模式，Activity 会进入启动它的 Activity 任务栈，非 Activity 类型的 Context 启动 Activity，需要指定 `FLAG_ACTIVITY_NEW_TASK` 标记位，创建新任务栈。

`TaskAffinity` 属性用于指定任务栈，默认为包名。

两种方法指定启动模式，`launchmode` 和 `Intent` 标识位，第二种优先级更高，无法指定 `singleInstance`。

> [!warning] 实战避坑：Application Context 启动 Activity 崩溃
> 直接使用 `Application` 或 `Service` 的 Context 调用 `startActivity()` 且未设置 `FLAG_ACTIVITY_NEW_TASK` 会抛出 `AndroidRuntimeException`（因为它们没有关联的 Activity 任务栈）。

---

## 第二部分：进程优先级与最近任务

### 一、进程优先级

```mermaid
flowchart LR
    FG["1. 前台进程<br/>onResume Activity / 执行中 Receiver / 回调中 Service"]
    VS["2. 可见进程<br/>onPause 但可见 Activity / startForeground Service / 壁纸输入法"]
    SV["3. 服务进程<br/>startService 后台服务（超时可能降级）"]
    CA["4. 缓存进程<br/>onStop 不可见 Activity（随时可杀，不保证 onDestroy）"]

    FG --> VS --> SV --> CA
```

1. **前台进程 (Foreground process)** 是用户当前操作所必需的进程。各种应用组件可以通过不同方式使包含它们的进程被视为前台进程。如果满足以下任一条件，进程即被视为处于前台：
   * 它正在运行用户与之交互的屏幕顶部的 <code>[Activity](https://android-docs.cn/reference/android/app/Activity)</code>（其 <code>[onResume()](https://android-docs.cn/reference/android/app/Activity#onResume())</code> 方法已被调用）。
   * 它有一个正在运行的 <code>[BroadcastReceiver](https://android-docs.cn/reference/android/content/BroadcastReceiver)</code>（其 <code>[BroadcastReceiver.onReceive()](https://android-docs.cn/reference/android/content/BroadcastReceiver#onReceive(android.content.Context,%20android.content.Intent))</code> 方法正在执行）。
   * 它有一个正在其回调方法之一中执行代码的 <code>[Service](https://android-docs.cn/reference/android/app/Service)</code>（<code>[Service.onCreate()](https://android-docs.cn/reference/android/app/Service#onCreate())</code>、<code>[Service.onStart()](https://android-docs.cn/reference/android/app/Service#onStart(android.content.Intent,%20int))</code> 或 <code>[Service.onDestroy()](https://android-docs.cn/reference/android/app/Service#onDestroy())</code>）。

系统中这类进程的数量始终很少，只有在内存极其紧张、甚至这些进程都无法继续运行时，系统才会作为最后手段终止它们。通常情况下，如果发生这种情况，设备已达到内存分页状态，因此必须采取此操作来保持用户界面的响应速度。

2. **可见进程 (Visible process)** 正在执行用户当前知晓的任务，因此终止它会对用户体验产生明显的负面影响。在以下条件下，进程被视为可见：
   * 它正在运行一个用户在屏幕上可见但未处于前台的 <code>[Activity](https://android-docs.cn/reference/android/app/Activity)</code>（其 <code>[onPause()](https://android-docs.cn/reference/android/app/Activity#onPause())</code> 方法已被调用）。例如，如果前台 <code>Activity</code> 以对话框形式显示，使得背后的前一个 <code>Activity</code> 可见，就会出现这种情况。
   * 它拥有一个通过 <code>[Service.startForeground()](https://android-docs.cn/reference/android/app/Service#startForeground(int,%20android.app.Notification))</code> 作为前台服务运行的 <code>[Service](https://android-docs.cn/reference/android/app/Service)</code>（这会请求系统将该服务视为用户知晓的任务，本质上等同于可见）。
   * 它承载着系统正用于用户知晓的特定功能的服务，例如动态壁纸或输入法服务。

系统中此类进程的数量限制不如前台进程严格，但仍然受到相对控制。这些进程被认为非常重要，除非为了保持所有前台进程的运行而必须这样做，否则不会被终止。

3. **服务进程 (Service process)** 是指持有一个已通过 <code>[startService()](https://android-docs.cn/reference/android/content/Context#startService(android.content.Intent))</code> 方法启动的 <code>[Service](https://android-docs.cn/reference/android/app/Service)</code> 的进程。虽然这些进程对用户不可见，但它们通常执行用户所关心的任务（如后台网络数据上传或下载），因此除非内存不足以保留所有前台和可见进程，否则系统始终会保持这些进程运行。

运行时间较长（例如 30 分钟或更久）的服务可能会被降低优先级，从而使其进程进入缓存列表。

需要长期运行的进程可以通过 <code>[setForeground](https://android-docs.cn/reference/kotlin/androidx/work/CoroutineWorker#setForeground(androidx.work.ForegroundInfo))</code> 创建。如果是需要严格执行时间的周期性进程，可以通过 <code>[AlarmManager](https://android-docs.cn/reference/android/app/AlarmManager)</code> 进行调度。更多信息，请参阅 [支持长时间运行的 worker](https://android-docs.cn/topic/libraries/architecture/workmanager/advanced/long-running)。这有助于避免因长期运行的服务占用过多资源（例如内存泄漏）而导致系统无法提供良好用户体验的情况。

4. **缓存进程 (Cached process)** 是指当前不需要的进程，因此当其他地方需要内存等资源时，系统可以随时随意终止它。在正常运行的系统中，这些是资源管理中唯一涉及的进程。

运行良好的系统始终有多个可用的缓存进程，以便在应用程序之间高效切换，并会根据需要定期终止缓存的应用。只有在非常极端的情况下，系统才会耗尽所有缓存进程，并不得不开始终止服务进程。

由于缓存进程可以被系统随时终止，应用在进入缓存状态时应停止所有工作。如果应用必须执行对用户至关重要的工作，应使用上述 API 之一从活跃的进程状态中运行工作。

缓存进程通常持有一个或多个当前对用户不可见的 <code>[Activity](https://android-docs.cn/reference/android/app/Activity)</code> 实例（它们的 <code>[onStop()](https://android-docs.cn/reference/android/app/Activity#onStop())</code> 方法已被调用并返回）。只要它们正确实现了 <code>Activity</code> 生命周期，当系统终止这些进程时，用户返回该应用时不会受到影响。当关联的 activity 在新进程中重新创建时，它可以恢复之前保存的状态。请注意，在进程被系统终止的情况下，不保证会调用 <code>[onDestroy()](https://android-docs.cn/guide/components/activities/activity-lifecycle#ondestroy)</code>。更多详情，请参阅 <code>[Activity](https://android-docs.cn/reference/android/app/Activity)</code>。

从 Android 13 开始，应用进程在进入上述活跃生命周期状态之前，可能会获得有限或零执行时间。

缓存进程保存在一个列表中。该列表的具体排序策略是平台的实现细节。通常，它会尝试优先保留更有用的进程，例如承载用户主屏幕应用或用户最后看到的 activity 的进程，然后再考虑其他类型的进程。系统也可能应用其他终止进程的策略，例如对允许的进程数量设置硬性限制，或限制进程可以持续处于缓存状态的时间。

> [!warning] 实战避坑：不要把关键数据持久化放在 `onDestroy()`
> 进程进入缓存状态后可能被系统直接强杀，**不保证回调 `onDestroy()`**；持久化状态与释放关键资源应提前在 `onPause()` / `onStop()` 或 `onSaveInstanceState()` 中完成。

### 二、最近任务

![1784195420609-979e3857-c296-4416-92d5-7523c67fc6ab.png](../../../99-系统/images/_CJItMKH3wAkpFOc/1784195420609-979e3857-c296-4416-92d5-7523c67fc6ab-883111.png)![1784195431923-007e99cc-0d55-4afc-a8ea-ef7fb4dca655.png](../../../99-系统/images/_CJItMKH3wAkpFOc/1784195431923-007e99cc-0d55-4afc-a8ea-ef7fb4dca655-619778.png)

在创建“最近任务”屏幕新任务的活动中，您可以通过调用 [finishAndRemoveTask()](https://android-docs.cn/reference/kotlin/android/app/ActivityManager.AppTask#finishandremovetask) 方法来指定何时移除任务并结束与之关联的所有活动。

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：系统配置变化导致 Activity 重建时，View 的状态是如何层层保存的？
> 采用**委托机制**：`Activity` 委托给 `Window`，`Window` 委托给 `DecorView`，再由顶层容器逐层通知所有子元素保存自身状态（在 `onSaveInstanceState` 中保存，`onRestoreInstanceState` 中恢复）。

> [!question]- Q2：用 `launchMode` 和 `Intent` Flags 指定启动模式有什么区别？
> `Intent` 标识位的优先级高于 Manifest 中的 `launchMode`，但 `Intent` Flags 无法指定 `singleInstance`；此外非 Activity Context 启动 Activity 时必须加上 `FLAG_ACTIVITY_NEW_TASK`。

> [!question]- Q3：后台缓存进程被系统杀死时，一定会执行 `onDestroy()` 吗？为什么长时服务会降级？
> **不保证执行 `onDestroy()`**，所以关键数据应在进入后台前保存。通过 `startService()` 启动的服务进程如果持续运行时间较长（如 30 分钟或更久），可能会被系统降低优先级进入缓存列表；长时任务应使用 `WorkManager` 的 `setForeground` 或 `AlarmManager` 调度。

---

## 关联知识（AI 图谱）
- [[01-技术体系/Android/Framework与系统服务/Activity核心调用链路|Activity核心调用链路（冷启动4步源码）]]
- [[01-技术体系/Android/Framework与系统服务/AMS|AMS]]
- [[01-技术体系/Android/Framework与系统服务/ATMS|ATMS]]
- [[01-技术体系/Android/Framework与系统服务/Intent|Intent]]
- [[01-技术体系/Android/UI与渲染体系/Window|Window]]
