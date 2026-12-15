---
title: "UI绘制"
domain: 客户端
category: UI与渲染体系
tags:
  - 客户端
  - 安卓开发者中心
status: refined
source: yuque
updated: 2026-12-15
---

# UI绘制

> [!abstract] 10 秒速览
> 1. **按帧驱动流水线**：`invalidate()/requestLayout()` → `ViewRootImpl.scheduleTraversals()`（插同步屏障）→ 等 VSync → `Choreographer.doFrame()` → `performTraversals()`（Measure/Layout/Draw）。
> 2. **四类帧内回调顺序**：VSync 到达后 `Choreographer` 严格按 `Input → Animation → Traversal → Commit` 依次执行。
> 3. **硬件加速双线程接力**：主线程 `onDraw()` 只录制 **DisplayList** 绘制指令；**RenderThread** 异步转成 OpenGL/Vulkan 指令交给 GPU 写入 Back Buffer，最后由 **SurfaceFlinger** 合成上屏。
> 4. **掉帧红线**：60Hz 屏幕每帧预算仅 **16.6ms**，主线程消息 + `performTraversals()` 一旦超时就会丢帧。

---

可以把 Android 的 UI 绘制理解成一条**按帧驱动的流水线**：

**界面变化 → 申请重绘 → 等 VSync → Choreographer 调度 → Measure / Layout / Draw → RenderThread 交给 GPU → SurfaceFlinger 合成 → 屏幕显示。**

```mermaid
flowchart TD
    A["invalidate() / requestLayout()"] --> B["ViewRootImpl.scheduleTraversals()<br/>插同步屏障 + 注册 TRAVERSAL 回调"]
    B --> C["等待下一次 VSync 信号<br/>(60Hz ≈ 16.6ms)"]
    C --> D["Choreographer.doFrame()<br/>Input → Animation → Traversal → Commit"]
    D --> E["ViewRootImpl.doTraversal()<br/>移除同步屏障 → performTraversals()"]
    E --> F["Measure → Layout → Draw<br/>录制 DisplayList 绘制指令"]
    F --> G["RenderThread → GPU 栅格化<br/>写入 Back Buffer"]
    G --> H["SurfaceFlinger 多窗口合成<br/>Display Controller 输出屏幕"]
```

### 1. 谁在驱动绘制？

Android 不是“改一下 UI 就立刻画一帧”，而是由 **VSync 信号** 控制节奏。

以 60Hz 为例，屏幕大约每 **16.6ms** 刷新一次。VSync 就像发令枪，告诉系统：上一帧已经显示完了，可以准备下一帧。

应用层负责调度的是 **Choreographer**。它会在 VSync 到来时，按优先级执行几类回调：

* **CALLBACK_INPUT**：触摸、按键等输入事件；
* **CALLBACK_ANIMATION**：属性动画、ValueAnimator 等；
* **CALLBACK_TRAVERSAL**：真正的视图遍历，也就是 Measure / Layout / Draw；
* **CALLBACK_COMMIT**：提交阶段。

### 2. 从 `invalidate()` / `requestLayout()` 开始

当你调用 `invalidate()` 或 `requestLayout()` 时，并不会立刻执行绘制，而是向上传递到 **ViewRootImpl**。

`ViewRootImpl` 是窗口视图树的总调度者，它会调用 `scheduleTraversals()`：
```kotlin
void scheduleTraversals() {
    if (!mTraversalScheduled) {
        mTraversalScheduled = true;

        // 1. 插入同步屏障，避免普通消息插队
        mTraversalBarrier = mHandler.getLooper().getQueue().postSyncBarrier();

        // 2. 向 Choreographer 注册绘制回调
        mChoreographer.postCallback(
            Choreographer.CALLBACK_TRAVERSAL,
            mTraversalRunnable,
            null
        );

        // 3. 请求下一次 VSync
        notifyRendererOfFramePending();
    }
}
```

这里做了三件事：

1. 设置 `mTraversalScheduled`，防止同一帧重复请求绘制；
2. 向主线程消息队列插入一个 **同步屏障**；
3. 向 Choreographer 注册一个 **TRAVERSAL 回调**，并请求下一次 VSync。

> [!tip] 同步屏障（Sync Barrier）的核心价值
> 当同步屏障存在时，`MessageQueue.next()` 会跳过所有普通同步消息，优先取出**异步消息**。`Choreographer` 的绘制回调就是异步消息，由此在繁忙的主线程队列中获得最高调度优先级，避免 UI 渲染被业务 `Handler.post()` 饿死。

### 3. VSync 到来后，Choreographer 开始调度

下一次 VSync 到达时，`FrameDisplayEventReceiver` 收到信号，触发 `Choreographer.doFrame()`。

`doFrame()` 会按顺序执行回调队列：
```plain
Input → Animation → Traversal → Commit
```

其中 **Traversal 回调** 最终会执行 `ViewRootImpl.doTraversal()`，然后进入真正的绘制总入口：
```kotlin
void doTraversal() {
    if (mTraversalScheduled) {
        mTraversalScheduled = false;
        mHandler.getLooper().getQueue().removeSyncBarrier(mTraversalBarrier);
        performTraversals();
    }
}
```

所以，**performTraversals() 才是真正开始 Measure / Layout / Draw 的地方。**

### 4. Measure：测量宽高

`performTraversals()` 会调用 `performMeasure()`，然后递归遍历 View 树。

父 View 会根据自己的约束和子 View 的 `LayoutParams`，生成一个 **MeasureSpec** 传给子 View。

MeasureSpec 是一个 32 位整数：

* **高 2 位**：Mode；
* **低 30 位**：Size。

Mode 有三种：

| Mode | 含义 | 常见场景 |
| --- | --- | --- |
| EXACTLY | 精确尺寸 | `match_parent`<br/> 或具体 dp |
| AT_MOST | 不能超过某个值 | `wrap_content` |
| UNSPECIFIED | 不限制 | ScrollView 内部等 |

子 View 在 `onMeasure()` 中根据约束计算自己的宽高，最后调用：
```kotlin
setMeasuredDimension(width, height)
```

保存测量结果。

### 5. Layout：确定位置

Measure 完成后，进入 `performLayout()`。

父 View 根据子 View 的测量宽高、padding、margin、gravity 等信息，调用：
```kotlin
child.layout(left, top, right, bottom)
```

子 View 在 `onLayout()` 中继续安排自己的子 View。

这一步确定的是每个 View 在父容器中的坐标：`mLeft / mTop / mRight / mBottom`。

### 6. Draw：生成绘制指令

Layout 完成后，进入 `performDraw()`。

`View.draw()` 内部大致按这个顺序执行：

1. 绘制背景；
2. 保存 Canvas 图层（如有需要）；
3. 调用 `onDraw()` 绘制自身内容；
4. 调用 `dispatchDraw()` 绘制子 View；
5. 恢复图层；
6. 绘制前景、滚动条等装饰。

在开启硬件加速的情况下，`onDraw()` 并不是直接把像素画到屏幕上，而是把绘制操作记录成 **DisplayList**。

DisplayList 可以理解成一组绘制指令，比如：

* 画一个矩形；
* 画一段文字；
* 贴一张 Bitmap；
* 设置透明度；
* 做矩阵变换。

这些指令随后会交给 **RenderThread**。

### 7. RenderThread 和 SurfaceFlinger

RenderThread 是一个独立于主线程的渲染线程。它会解析 DisplayList，转成 OpenGL / Vulkan 等 GPU 指令，交给 GPU 执行栅格化。

GPU 把渲染结果写入 **Back Buffer**，然后交给 **SurfaceFlinger**。

SurfaceFlinger 负责把不同窗口、状态栏、导航栏、输入法窗口等图层合成到一起，再通过 Display Controller 输出到屏幕。

### 8. 整个流程串起来

可以用这一条链路记忆：
```plain
invalidate / requestLayout
    ↓
ViewRootImpl.scheduleTraversals()
    ↓
插入同步屏障 + 注册 Choreographer.TRAVERSAL 回调
    ↓
等待下一次 VSync
    ↓
Choreographer.doFrame()
    ↓
执行 Input / Animation / Traversal 回调
    ↓
ViewRootImpl.performTraversals()
    ↓
Measure → Layout → Draw
    ↓
生成 DisplayList
    ↓
RenderThread 提交给 GPU
    ↓
SurfaceFlinger 合成
    ↓
屏幕显示
```

### 9. 和 Looper / MessageQueue 的关系

* 真正触发 UI 重绘的核心消息，通常就是 **Choreographer 的 doFrame 异步消息**；
* 它被同步屏障保护，优先级更高；
* 但同一帧里，主线程 Looper 还会处理输入事件、动画回调、业务 post 消息等；
* 所以一帧里可能有几条到几十条消息，但**绘制本身只由一次 `performTraversals()` 主导**。

> [!warning] 掉帧的直接原因
> 如果 `performTraversals()` 加上主线程其他消息处理总耗时超过 **16.6ms**（60Hz，90Hz/120Hz 预算更短，分别为 11.1ms / 8.3ms），错过当前 VSync 窗口，这一帧就会掉帧。

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：连续在同一帧里调用 10 次 `invalidate()`，会立刻触发 10 次重绘吗？
> **不会。** `ViewRootImpl.scheduleTraversals()` 用 `mTraversalScheduled` 做了去重，只会插入一次同步屏障、注册一次 `CALLBACK_TRAVERSAL` 回调，等下一次 VSync 到达时统一执行一次 `performTraversals()`。

> [!question]- Q2：`scheduleTraversals()` 为什么要往 `MessageQueue` 里插同步屏障，又在何时移除？
> 插入同步屏障后，`MessageQueue.next()` 会跳过普通同步消息、优先执行异步消息，确保 VSync 到来后 `Choreographer.doFrame()` 的异步绘制消息不被业务消息堵住；在 `doTraversal()` 真正执行 `performTraversals()` 之前，会立刻调用 `removeSyncBarrier()` 移除屏障。

> [!question]- Q3：开启硬件加速后，`View.onDraw()` 是直接把像素画到屏幕上的吗？
> **不是。** 主线程在 `onDraw()` 中只是将绘制操作记录成 **DisplayList** 指令集，随后交给独立的 **RenderThread** 解析为 OpenGL/Vulkan 指令，由 GPU 栅格化到 Back Buffer，最后交给 **SurfaceFlinger** 合成上屏。

---

## 关联知识（AI 图谱）
- [[01-技术体系/Android/UI与渲染体系/安卓UI体系|安卓UI体系]]
- [[01-技术体系/Android/UI与渲染体系/View的工作原理|View的工作原理]]
- [[01-技术体系/Android/性能与稳定性/掉帧|掉帧]]
- [[01-技术体系/Android/性能与稳定性/卡顿与ANR|卡顿与ANR]]
