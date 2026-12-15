---
title: "卡顿与ANR"
domain: 客户端
category: 性能与稳定性
tags:
  - 客户端
status: refined
source: yuque
updated: 2026-12-15
---

# 卡顿与ANR

> [!abstract] 10 秒速览
> 1. **一条核心主线**：掉帧、卡顿、ANR 都围绕 **主线程 Looper 消息循环 + VSync + Choreographer 渲染链路** 展开。
> 2. **三层监控手段**：`Choreographer.postFrameCallback` 测帧间隔（掉帧）→ `Looper.setMessageLogging` 测单条消息耗时（BlockCanary 卡顿）→ `traces.txt` / `bugreport` 查 ANR。
> 3. **ANR 常见阈值**：输入事件 5s、前台广播 10s、后台广播 60s、前台服务 20s、ContentProvider 10s。
> 4. **排查反直觉陷阱**：ANR trace 中主线程当前执行的方法不一定是元凶，可能是前面耗时消息把消息队列堵死导致后续事件超时。

---

## 全景链路：从渲染到 ANR 排查

```mermaid
flowchart TD
    Main["主线程 Looper / MessageQueue<br/>串行调度所有消息"]
    VSync["VSync 信号 → Choreographer<br/>INPUT → ANIMATION → TRAVERSAL"]

    Main --> VSync
    VSync --> M1["掉帧监控<br/>Choreographer.postFrameCallback<br/>相邻帧差 > 16.6ms"]
    Main --> M2["卡顿监控（BlockCanary）<br/>Looper.setMessageLogging<br/>>>>>> 到 <<<<< 耗时超阈值 + 采样堆栈"]
    Main --> M3["ANR 排查<br/>输入 5s / 前台广播 10s / 前台服务 20s<br/>类型 → 线程状态 → 堆栈 → 责任线程"]
```

这块内容很适合用「先原理、再源码、再动手、再实战」的方式学。建议按下面顺序推进。

### 1. 先补一条主线：Android 主线程和渲染链路

这三个主题都绕不开同一个基础：**主线程消息循环 + VSync + 渲染流程**。

重点搞清楚：

* 主线程为什么是串行处理消息；
* `Handler / MessageQueue / Looper` 如何调度消息；
* `invalidate / requestLayout` 如何触发绘制；
* VSync 信号如何驱动 Choreographer；
* 一帧里 `INPUT → ANIMATION → TRAVERSAL` 的执行顺序。

如果这块不熟，直接看 BlockCanary 源码会很容易迷失。

### 2. 掉帧监控：从 Choreographer 帧回调入手

Choreographer 是应用层连接 VSync 信号的核心调度器。\
它会在每次 VSync 到来时执行 `doFrame`，按顺序处理输入、动画、视图绘制。

可以这样学：

1. 先看 `Choreographer.postFrameCallback` 的用法；
2. 在 `doFrame` 里记录相邻两帧的时间差；
3. 如果时间差明显超过 16.6ms，就说明发生了掉帧；
4. 再结合 Systrace / Perfetto 看主线程、RenderThread、Binder、IO、GC 是否阻塞。

示例思路：
```kotlin
Choreographer.getInstance().postFrameCallback(object : Choreographer.FrameCallback {
    var lastFrameTimeNanos = 0L

    override fun doFrame(frameTimeNanos: Long) {
        if (lastFrameTimeNanos != 0L) {
            val diffMs = (frameTimeNanos - lastFrameNanos) / 1_000_000f
            if (diffMs > 16.6f) {
                val dropped = (diffMs / 16.6f).toInt()
                Log.w("FrameMonitor", "dropped frames: $dropped, cost: $diffMs ms")
            }
        }
        lastFrameTimeNanos = frameTimeNanos
        Choreographer.getInstance().postFrameCallback(this)
    }
})
```

学习时要区分两件事：

* **掉帧监控**：看帧间隔是否超过 VSync 周期；
* **卡顿定位**：看主线程为什么没在周期内完成工作。

### 3. BlockCanary：重点理解 Looper 消息监听

BlockCanary 的核心不是魔法，而是利用了主线程 Looper 的 `setMessageLogging`。

主线程处理消息时，会打印类似：
```plain
>>>>> Dispatching to ...
<<<<< Finished to ...
```

BlockCanary 就是在这两个标记之间计时：

1. 看到 `>>>>>` 开始计时；
2. 看到 `<<<<<` 结束计时；
3. 如果耗时超过阈值，判定为卡顿；
4. 同时采样主线程堆栈、CPU、内存等信息；
5. 最后生成报告，方便定位具体代码位置。

你可以先手写一个简化版：
```kotlin
Looper.getMainLooper().setMessageLogging { log ->
    if (log.startsWith(">>>>> Dispatching")) {
        startTime = SystemClock.uptimeMillis()
    } else if (log.startsWith("<<<<< Finished")) {
        val cost = SystemClock.uptimeMillis() - startTime
        if (cost > 300) {
            Log.w("BlockMonitor", "slow message: ${cost}ms")
            // 这里可以 dump 主线程堆栈
        }
    }
}
```

> [!tip] BlockCanary 学习与工程落地重点
> - 为什么监控主线程要放在 Looper 层；
> - 阈值为什么不能设得太低；
> - 堆栈采样为什么不能太频繁；
> - 线上版本为什么通常只上报关键信息，而不用通知栏弹窗。

### 4. ANR trace 文件分析：按“类型 → 线程 → 堆栈 → 责任线程”走

ANR 排查不要一上来就盯着堆栈看，先确认 ANR 类型。

常见触发阈值：

* 输入事件：5s；
* 前台广播：10s；
* 后台广播：60s；
* 前台服务：20s；
* ContentProvider：10s。

获取 trace 的方式：
```bash
adb shell cat /data/anr/traces.txt
# Android 11+ 推荐
adb bugreport anr_report.zip
```

分析步骤：

1. 找到对应进程的 `main` 线程；
2. 看线程状态：`RUNNABLE / BLOCKED / WAITING / Native`；
3. 从下往上读堆栈，先找应用自身包名；
4. 如果看到 `waiting to lock`，继续找 `held by thread X`；
5. 如果是 `BinderProxy.transact`，怀疑跨进程调用阻塞；
6. 如果是 `read / write / fsync / SQLite / SharedPreferences`，怀疑主线程 IO；
7. 如果是 `performTraversals / measure / layout / draw`，怀疑 UI 构建过重。

> [!warning] 关键避坑：trace 中的当前方法不一定是元凶
> 一个关键提醒：**trace 里主线程正在执行的方法，不一定是真正元凶**。有时是前面某条耗时消息把队列堵住了，ANR 只是发生在后续输入事件上。
>
> 所以最好结合：
> - logcat 看 ANR Reason；
> - Perfetto / Systrace 看主线程时间片；
> - 慢消息监控看消息队列是否积压。

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：BlockCanary 是如何无侵入地监控主线程卡顿的？
> 通过 `Looper.getMainLooper().setMessageLogging(...)` 监听主线程每条消息分发前后的 `>>>>> Dispatching` 和 `<<<<< Finished` 日志，计算单条消息执行耗时；一旦超过阈值，结合后台线程采集的主线程堆栈、CPU 与内存快照输出报告。

> [!question]- Q2：分析 ANR trace 时，遇到 `waiting to lock` 或 `BinderProxy.transact` 分别应该怎么往下查？
> - 看到 `waiting to lock`：顺着锁地址继续查找 `held by thread X`，定位真正持锁未释放的责任线程；
> - 看到 `BinderProxy.transact`：说明主线程在同步跨进程调用处阻塞，需要结合对端服务进程堆栈或系统服务负载排查 IPC 阻塞。

> [!question]- Q3：为什么说 ANR trace 里主线程正在执行的方法不一定是真正的卡顿元凶？
> 因为主线程消息队列是串行的。如果前面有一条或多条耗时消息占用了接近阈值的时间，后续输入事件刚轮到执行时就触发了 5s ANR 超时，此时抓到的 trace 堆栈可能停在无辜的后续方法上；必须结合 logcat ANR Reason、Perfetto 时间片与慢消息队列监控综合定因。

---

## 关联知识（AI 图谱）
- [[01-技术体系/Android/性能与稳定性/掉帧|掉帧]]
- [[01-技术体系/Android/UI与渲染体系/UI绘制|UI绘制]]
- [[01-技术体系/Android/UI与渲染体系/View事件体系|View事件体系]]
- [[01-技术体系/Android/Framework与系统服务/AMS|AMS]]
