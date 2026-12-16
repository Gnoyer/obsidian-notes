---
title: "03-事件循环、epoll 与调度（含四大系统对比）"
domain: 01-技术体系
category: Android底层进阶
tags:
  - android
  - looper
  - epoll
  - anr
  - scheduling
  - os
status: mastered
updated: 2026-12-16
---

# 03-事件循环、epoll 与调度

> [!abstract] 10 秒速览
> 1. **`Looper.loop()` 不耗 CPU 的本质**：Native 层靠 Linux **`epoll` + `eventfd`** 休眠；没消息时主线程陷入 `epoll_wait()` 退出 CPU 就绪队列（0% CPU），新消息来时往 `eventfd` 写 `1` 瞬间唤醒。
> 2. **`epoll` 极速的“贴纸条”模型**：`epoll_ctl(ADD, fd)` 造一个 `epitem` 节点——同时**贴在 `fd` 自己身上**（来数据时直接 $O(1)$ 塞进就绪链表，**压根不查红黑树**）和**存进红黑树留底**（退订 `DEL` 时 $O(\log N)$ 找到节点撕掉纸条防泄漏）。
> 3. **同步屏障（SyncBarrier）的真相与妥协**：`postSyncBarrier()` 提前“清空跑道”等 VSync 降落，但**拦不住排在屏障前面的消息洪水**，是 Android 早期单队列历史包袱下的补丁设计；现代 Android 通过 `RenderThread` + **ADPF（`PerformanceHintManager`）** 补齐短板。
> 4. **线上卡顿/ANR 四大元凶**：主线程耗时/消息洪水、等低优线程锁（优先级反转）、同步 Binder 占满 16 线程、**CPU 饿死（Perfetto 长期 `Runnable` 抢不到核）**。

---

## 1. `Looper.loop()` 与 Linux `epoll + eventfd` 底层机制

Android 主线程之所以既能死循环常驻、又不占 CPU，全靠 Native 层 `android::Looper` 维护的两个内核零件：
- **`mEpollFd`（`epoll` 实例）**：同时监控 `mWakeEventFd`、触摸事件 `InputChannel`（SocketPair）、VSync 信号等多个 `fd`；
- **`mWakeEventFd`（`eventfd`）**：内核维护的 64 位整数计数器（伪装成最轻量的 `fd`），充当 Java `MessageQueue` 专属“门铃”。

```mermaid
flowchart LR
    T["任意子线程<br/>handler.sendMessage()"] -->|"1. 插入 Java MessageQueue<br/>若插在队头则 nativeWake()"| EFD["mWakeEventFd<br/>write(1) 计数器 +1"]
    EFD -->|"2. 触发贴在 fd 上的回调纸条<br/>O(1) 塞入就绪链表"| RL["epoll 就绪链表<br/>rdllist"]
    RL -->|"3. 唤醒休眠中的主线程"| MAIN["主线程 epoll_wait() 返回<br/>read 清零 -> 取出消息执行"]
```

> [!tip] 个人盲区与顿悟：`epoll` 里红黑树和就绪链表到底什么关系？来数据时为什么不用查红黑树？
> 关键在于 **`epitem`（订阅记录节点）同时挂在两个地方**：
> 1. **添加监听 `epoll_ctl(ADD, 20)`**：内核造一个节点 `X`，一边**在 20 号 `fd` 自己身上贴纸条**（“我有数据时把 `X` 塞进就绪链表”），一边把**同一个节点 `X` 存进红黑树留底**。
> 2. **数据到达（20 号来数据）**：20 号直接看自己身上的纸条，把 `X` **$O(1)$ 塞进就绪链表并唤醒主线程**——压根不查红黑树！
> 3. **取消监听 `epoll_ctl(DEL, 20)`**：你只传了数字 `20`，内核必须靠**红黑树 $O(\log N)$ 找到节点 `X`**，才能顺着 `X` 去撕掉 20 号身上的纸条并释放内存（不用链表是防 10 万连接时 $O(N)$ 扫表卡死，不用哈希表是避免按小容量/扩容抖动浪费内核内存）。

---

## 2. 同步屏障（SyncBarrier）、`VSync` 与掉帧本质

当 `View.invalidate()` / `requestLayout()` → `ViewRootImpl.scheduleTraversals()` 触发时，系统向 `MessageQueue` 插入一条 **`msg.target == null`** 的同步屏障，并向 `Choreographer` 预约下一帧 **VSync 信号**。

```mermaid
flowchart LR
    M1["普通消息 A<br/>(when < now)"] --> B["🚧 同步屏障<br/>(target == null, when = now)"]
    B --> M2["普通消息 B<br/>(被跳过阻塞)"]
    M2 --> M3["普通消息 C<br/>(被跳过阻塞)"]
    M3 --> ASYNC["⚡ 异步消息 doFrame<br/>(FLAG_ASYNCHRONOUS)"]
    B -.->|"MessageQueue.next() 跳过同步消息<br/>优先执行异步消息"| ASYNC
```

> [!tip] 个人深度追问与顿悟（3 个 Framework 级洞察）
> 1. **屏障前面堆了很多普通消息怎么办？** `MessageQueue` 按时间戳 `when` 排序，屏障以 `when = now` 插入——**排在它前面且已到期（`when < now`）的普通消息拦不住，必须先跑完！** 这就是“没有单条大耗时消息，却因大量 1~2ms 小消息扎堆（消息洪水）导致疯狂掉帧”的根源。
> 2. **屏障插入到 VSync 到达之间有几毫秒时差，主线程在干嘛？** 屏障顶到队头且还没等到 VSync 异步消息时，主线程**宁可进 `epoll_wait()` 空等睡觉，也绝不放行新来的普通消息**——目的是提前“清空跑道”，防止临近 VSync 前放行一条耗时普通消息把整帧撞毁。
> 3. **这是历史妥协的补丁设计吗？** 是的！2008 年单队列把业务与 UI 混在一起，Android 4.1 才硬补同步屏障（漏撤会致普通消息永久饿死 ANR）。后续 **Android 5.0 拆出 `RenderThread`**、**Android 11+ `BLASTBufferQueue`**、**Android 12–15 ADPF（`PerformanceHintManager` 直接通知 Linux 调度器给主线程升频迁大核）** 都在持续为这个历史设计减负。

---

## 3. Linux CPU 调度（CFS / `nice` / `cgroup`）

把任务扔进子线程**不等于**不卡主线程——所有线程都在争抢有限的 CPU 核心：

1. **CFS（完全公平调度器）与 `nice` 值（`-20` 最高 ~ `+19` 最低）**：
   - CFS 用红黑树按 `vruntime`（虚拟运行时间）调度，谁跑得最少下一个就上 CPU；`nice` 越低权重越大，`vruntime` 涨得越慢，分到的时间片越多。
2. **`cgroup` 进程分组笼子**：
   - **`top-app`（前台）**：享有大核/超大核全部算力；
   - **`background`（后台）**：被死锁在 1~2 个小核且限额 CPU 占比，防后台偷跑拖垮前台。

> [!warning] 线上高频坑：主线程随手 `new Thread()` 抢死主线程！
> Java 的 `new Thread()` 默认**继承父线程优先级**！在主线程（`nice = -10`）直接开一堆解码/算法/压缩子线程且不降优，它们会以和主线程**同等高权重**抢占大核。
> - **铁律**：后台工作线程必须调用 `Process.setThreadPriority(Process.THREAD_PRIORITY_BACKGROUND)`（`nice = +10`）或统一使用受控线程池/协程 `Dispatchers.Default / IO`。
> - **Perfetto 诊断**：若主线程长时间处于 **`Runnable`（就绪态）** 却进不了 `Running`，说明不是代码慢也不是等锁，而是 **CPU 被高优线程抢光或进程掉进了 `background` cgroup**——直接抬头看 CPU 0~7 轨道是谁在跑即可破案！

---

## 4. ANR 埋雷拆雷机制

ANR 本质是 `system_server`（AMS/IMS）里的一颗**延时 `Handler` 炸弹**：派发任务时**埋雷**，App 完成回报后**拆雷（`removeMessages`）**，超时引爆并 dump `/data/anr/traces.txt`。

| ANR 类型 | 超时阈值 | 关键细节 |
| :--- | :---: | :--- |
| **Input（输入事件）** | **5s** | 必须有**触摸/按键派发进来**且 5s 未消费完才触发 |
| **BroadcastReceiver** | 前台 **10s** / 后台 **60s** | 串行有序广播或前台广播 |
| **Service** | 前台 **20s** / 后台 **200s** | `onCreate` / `onStartCommand` / `onBind` |
| **ContentProvider** | **10s** | 进程启动后 `publish` 超时 |

**线上 ANR 四大真实元凶**：① 主线程自身耗时/消息洪水；② 等低优线程持有的锁（优先级反转）；③ 主线程同步 Binder 对端 16 线程打满；④ CPU 饿死（长期 `Runnable`）。

---

## 5. 四大操作系统事件循环与防卡架构对比

| 维度 | **Android (`Looper`)** | **iOS (`CFRunLoop`)** | **HarmonyOS NEXT (`EventHandler`)** | **Windows (`Win32 Loop`)** |
| :--- | :--- | :--- | :--- | :--- |
| **底层休眠原语** | `epoll` + `eventfd`（Reactor） | **`mach_msg()`**（同时承担 `epoll + eventfd + Binder`） | `epoll` + `eventfd` | `GetMessage()`；高并发 I/O 用 **`IOCP`（Proactor 真异步）** |
| **防杂事卡 UI 机制** | 单队列 + **同步屏障**（临时立路障）+ ADPF | **多 Mode 隔离**（滑列表切 `UITrackingMode` 物理屏蔽普通 Timer） | **原生 4 级优先级队列**（`IMMEDIATE` > `HIGH` > `LOW` > `IDLE`） | **4 层固定优先级池**（Send > Post > Input > 脏标记合并的 `WM_PAINT`/`WM_TIMER`） |
| **独立渲染合成** | `RenderThread`（App 进程内）+ `SurfaceFlinger` | **CoreAnimation 独立系统进程（Render Server）** | 独立 **`RenderService`** 进程 | 独立 **`DWM`** 桌面窗口管理器 |
| **主线程卡死兜底** | **ANR**（5s 弹窗：等待/关闭） | **Watchdog 铁血强杀**（不弹窗，死亡码 **`0x8badf00d`**） | **AppFreeze**（3s 预警 / 6s 冻结上报） | 5s 判 Hung，DWM 生成发白**幽灵窗口（Ghost Window）**接管拖动与关闭 |

> [!tip] `epoll`（Reactor）vs Windows `IOCP`（Proactor）一句话分清
> - **`epoll`（按门铃）**：内核只通知你“20 号有数据可读了”，你醒来还得自己调 `read()` 把数据从内核拷到用户态。
> - **`IOCP`（送货进屋）**：你提前把用户态内存交给内核，内核/DMA 直接帮你把数据填进去后再发完成通知，醒来直接用数据（Linux 5.1+ 的 **`io_uring`** 正是向此看齐）。

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：`epoll` 中红黑树和就绪链表分别存什么？为什么收到数据时不需要查红黑树？
> 两者存放的是**同一个 `epitem` 订阅节点**。调用 `epoll_ctl(ADD, fd)` 时，内核把 `epitem` 存进红黑树留底，同时在目标 `fd` 自身挂上回调（贴纸条）。数据到达时，`fd` 直接触发自身回调将 `epitem` $O(1)$ 塞入就绪链表并唤醒线程，**完全不查红黑树**；红黑树用于 `ADD/MOD/DEL` 时 $O(\log N)$ 查重与找到节点解绑回调、防止泄漏。

> [!question]- Q2：既然有同步屏障保护 VSync，为什么“没有任何单条耗时大消息”时 App 依然会掉帧？
> 同步屏障以 `when = now` 插入 `MessageQueue`，只能跳过排在它后面的普通消息，**无法打断正在执行的消息，也无法跳过排在它前面已到期的普通消息（`when < now`）**。当主线程队头积压几十条 1~2ms 的小消息（消息洪水）时，总耗时仍会突破 8.3ms/16.6ms 导致掉帧。

> [!question]- Q3：Perfetto 里看到主线程长期处于 `Runnable`（蓝色）却进不了 `Running`（绿色），根因是什么？怎么排查？
> 这是典型的 **CPU 饿死（调度竞争）**，而非代码慢或等锁。常见原因：① 主线程 `new Thread()` 继承了高优先级（`nice=-10`）且未降优，大量子线程抢光大核；② 进程被限在 `background` `cgroup` 笼子里只能挤小核。排查方式：直接看 Perfetto 中对应时间段 **CPU 0~7 轨道上到底是谁在 `Running`**。

---

## 关联知识（AI 图谱）
- [[01-技术体系/Android/底层进阶/01-进程线程与虚拟内存|01-进程、线程与虚拟内存]]
- [[01-技术体系/Android/底层进阶/02-IPC与Binder底层原理|02-IPC 与 Binder 底层原理]]
- [[01-技术体系/Android/性能与稳定性/卡顿与ANR|卡顿与ANR]]
- [[01-技术体系/Android/性能与稳定性/掉帧|掉帧]]
- [[01-技术体系/Android/UI与渲染体系/UI绘制|UI绘制]]
- [[01-技术体系/计算机基础/操作系统/CPU调度策略|CPU调度策略]]
- [[01-技术体系/计算机基础/操作系统/系统IO|系统IO]]
