---
title: "Window"
domain: 客户端
category: UI与渲染体系
tags:
  - 客户端
  - Android开发艺术探索
status: refined
source: yuque
updated: 2026-12-15
---

# Window

> [!abstract] 10 秒速览
> 1. **Window 是 View 的载体**：`PhoneWindow` 是唯一实现类，内部维护顶级 `DecorView`；`WindowManager`（实现类 `WindowManagerImpl`）是外界操作入口，真正干活的是 `WindowManagerGlobal` + `ViewRootImpl`。
> 2. **三类层级（Z-Order）**：应用 Window（`1~99`，Activity）、子 Window（`1000~1999`，Dialog，必须依附父 Window Token）、系统 Window（`2000~2999`，Toast/状态栏，需权限）。
> 3. **增删改本质**：所有 `addView / removeView / updateViewLayout` 最终都经 `ViewRootImpl` 通过 `Session`（Binder IPC）交由 `WindowManagerService`（WMS）完成。
> 4. **三大组件差异**：Activity 在 `attach()` 建 `PhoneWindow`、`handleResumeActivity()` 添加 `DecorView`；Dialog 必须传 Activity Context 复用 Token；Toast 通过 `TN`（Binder 回调）+ Handler 定时移除。

---

## 8.1 Window和WindowManager

```mermaid
flowchart LR
    WM["WindowManager<br/>(WindowManagerImpl)"] --> WMG["WindowManagerGlobal<br/>维护 mViews / mRoots / mParams"]
    WMG --> VRI["ViewRootImpl<br/>连接 View 与 Window 的桥梁"]
    VRI -- "mWindowSession (Binder IPC)" --> S["Session"]
    S --> WMS["WindowManagerService (WMS)<br/>真正创建 / 更新 / 删除 Window"]
```

### 核心概念

* **Window**：是一个抽象的“窗口”概念，是Android中所有视图（View）的载体。无论是Activity、Dialog还是Toast，其视图最终都必须附加在一个Window上才能显示。**Window是View的直接管理者**。
* **PhoneWindow**：是Window的唯一具体实现类，它内部维护着一个顶级View——**DecorView**。
* **WindowManager**：是外界访问Window的入口，它是一个接口，其真正实现类是`WindowManagerImpl`。WindowManager通过**IPC（跨进程通信）** 与系统服务`WindowManagerService`（WMS）交互，由WMS完成Window的真正创建、更新和删除。

### WindowManager.LayoutParams关键参数

* **type**：表示Window的类型，分为三类：
  * **应用Window**：对应一个Activity，层级范围1~99。
  * **子Window**：不能单独存在，必须依附于父Window，如Dialog，层级范围1000~1999。
  * **系统Window**：需要声明权限才能创建，如Toast、状态栏，层级范围2000~2999。
* **flags**：控制Window的显示特性，例如：
  * `FLAG_NOT_TOUCH_MODAL`：允许点击事件穿透到下层Window。
  * `FLAG_SHOW_WHEN_LOCKED`：允许Window在锁屏界面显示。
* **gravity / x / y**：控制Window在屏幕上的位置，默认居中，x/y是相对于gravity的偏移量。

> [!tip] 关键点：Z-Order 分层覆盖规则
> Window 是分层的（z-ordered），层级大的 Window 会覆盖在层级小的 Window 之上（系统 Window 2000~2999 > 子 Window 1000~1999 > 应用 Window 1~99）。

---

## 8.2 Window的内部机制

WindowManager对Window的三大操作：**添加、删除、更新**，均定义在`ViewManager`接口中，由`WindowManagerImpl`委托给`WindowManagerGlobal`实现。

### 8.2.1 Window的添加过程

1. **检查参数合法性**：如果是子Window，需调整布局参数。
2. **创建ViewRootImpl**：将View与Window绑定，并添加到`WindowManagerGlobal`的内部列表（mViews, mRoots, mParams）中。
3. **通过ViewRootImpl发起IPC调用**：调用`mWindowSession.addToDisplay()`，这是一个Binder对象，真正的实现类是`Session`，最终由`WindowManagerService`完成Window的添加。

> [!tip] 本质
> 添加 Window = 创建 `ViewRootImpl` + IPC 调用 WMS（`mWindowSession.addToDisplay()`）。

### 8.2.2 Window的删除过程

1. **查找待删除View**：通过`findViewLocked()`在mViews中找到索引。
2. **调用ViewRootImpl.die()**：分同步/异步删除，清理数据、消息、回调。
3. **IPC调用WMS.removeWindow()**：通知系统移除该Window。
4. **资源回收**：终止动画、停止线程、移除mRoots/mParams等关联对象。

### 8.2.3 Window的更新过程

1. **更新LayoutParams**：为View设置新的布局参数。
2. **查找对应ViewRootImpl**：通过`findViewLocked()`找到。
3. **调用ViewRootImpl.setLayoutParams()**：触发重新测量、布局、绘制。
4. **IPC调用WMS.updateWindowLayout()**：通知系统更新Window属性。

> [!tip] 关键点
> 所有操作最终都通过 `ViewRootImpl` 与 `WindowManagerService` 通信，`ViewRootImpl` 是连接 View 系统与 Window 系统的桥梁。

---

## 8.3 Window的创建过程

### 8.3.1 Activity的Window创建过程

1. **创建PhoneWindow**：在Activity.attach()中完成。
2. **创建DecorView**：调用`installDecor()`，根据主题加载布局（包含标题栏和内容区）。
3. **设置内容视图**：调用`setContentView()`，将用户布局inflate到DecorView的`mContentParent`中。
4. **绑定WindowManager**：在`handleResumeActivity()`中，调用`WindowManager.addView(decorView, layoutParams)`，触发Window添加流程。

> [!tip] 关键点
> Activity 的视图显示是在 `onResume` 之后，通过 `WindowManager` 将 `DecorView` 添加到 Window 中。

### 8.3.2 Dialog的Window创建过程

1. **创建PhoneWindow**：Dialog构造时创建自己的PhoneWindow。
2. **设置ContentView**：调用`setContentView()`加载布局。
3. **获取WindowManager**：从Activity获取WindowManager（共享同一个WMS）。
4. **添加Window**：调用`WindowManager.addView()`，由于Dialog是子Window，需设置父Window的token。

> [!warning] Dialog 避坑：禁止传 `ApplicationContext`
> Dialog 的 Window 是**子 Window**，必须依附于 Activity 的 Window（需要父 Window 的 token）；传入 `ApplicationContext` 会因为缺少应用 Token 而直接抛出 `WindowManager.BadTokenException` 无法显示。

### 8.3.3 Toast的Window创建过程

1. **创建TN对象**：Toast内部有一个`TN`类，继承自`ITransientNotification.Stub`，用于跨进程回调。
2. **创建Window**：TN内部持有WindowManager，调用`addView()`添加一个自定义View（通常是TextView）。
3. **设置系统Window类型**：Toast的Window类型为`TYPE_TOAST`（系统Window），需声明权限`SYSTEM_ALERT_WINDOW`（Android 6.0+）。
4. **定时自动移除**：通过Handler延时调用`removeView()`。

> [!tip] 关键点
> Toast 是系统 Window，不依赖 Activity，可在后台显示，但需要特殊权限。

---

## 总结

* **Window是View的载体**，所有UI都必须附着在Window上。
* **WindowManager是操作入口**，实际工作由`WindowManagerGlobal`和`ViewRootImpl`完成。
* **WMS是系统服务**，负责Window的真正管理，通过IPC与应用进程通信。
* **Window分层管理**，应用、子、系统Window有明确的层级范围。
* **三大操作（增删改）** 都围绕`ViewRootImpl`展开，它是View系统与Window系统的桥梁。
* **不同组件的Window创建方式不同**：Activity由系统自动创建，Dialog需手动添加，Toast依赖系统权限和TN机制。

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：为什么创建 `Dialog` 时传入 `ApplicationContext` 会失败，而 `Toast` 却不依赖 `Activity`？
> 因为 `Dialog` 属于**子 Window**（1000~1999），必须依附于父 Window 并携带 Activity 的 `token` 才能通过 WMS 校验；而 `Toast` 属于**系统 Window**（`TYPE_TOAST`，2000~2999），由内部 `TN`（`ITransientNotification.Stub`）跨进程调度，不依赖 Activity。

> [!question]- Q2：`WindowManager.addView()` 背后真正做了哪几步？
> `WindowManagerImpl` 委托给 `WindowManagerGlobal`：检查参数合法性 → 创建 `ViewRootImpl` 并将其与 View、LayoutParams 存入 `mViews/mRoots/mParams` → 通过 `ViewRootImpl` 调用 `mWindowSession.addToDisplay()`（Binder IPC）交由 WMS 完成真正的 Window 添加。

> [!question]- Q3：Activity 的 `PhoneWindow` 和 `DecorView` 分别在何时创建，又在何时真正添加到 Window 显示？
> `PhoneWindow` 在 `Activity.attach()` 中创建；`DecorView` 在 `setContentView()` 调用 `installDecor()` 时创建并加载用户布局到 `mContentParent`；真正添加到 Window 并显示是在 `handleResumeActivity()` 中调用 `WindowManager.addView(decorView, layoutParams)` 时。

---

## 关联知识（AI 图谱）
- [[01-技术体系/Android/UI与渲染体系/WMS|WMS]]
- [[01-技术体系/Android/Framework与系统服务/Activity|Activity]]
- [[01-技术体系/Android/UI与渲染体系/安卓UI体系|安卓UI体系]]
