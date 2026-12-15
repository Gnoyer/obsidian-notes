---
title: "Zygote"
domain: 客户端
category: Framework与系统服务
tags:
  - 客户端
  - 安卓开发者中心
status: refined
source: yuque
updated: 2026-12-15
---

# Zygote

> [!abstract] 10 秒速览（复习只看这里）
> 1. **痛点与解法**：每个 App 都是独立进程 + ART 虚拟机；Zygote 预先启动虚拟机并预加载类/资源/共享库，再用 **`fork()` + COW（写时复制）** 极速克隆新进程，同时解决“启动慢”和“耗内存”。
> 2. **开机启动链路**：`init` 启动 Zygote → `ZygoteInit.main()` 预加载 → `fork` 出 `SystemServer` → 建立 Unix Domain Socket 进入 `runSelectLoop` 监听 AMS 请求。
> 3. **为何用 Socket 不用 Binder**：Binder 依赖多线程池，而多线程下 `fork()` 子进程只继承调用线程、其余线程持有的锁会永久死锁；Socket 保持 Zygote 单线程安全 `fork`。
> 4. **现代演进**：Boot Image（`.art` + `mmap` 瞬时复活）、`webview_zygote` 隔离渲染、Android 10 应用 Zygote（App Zygote）以及 `preloaded-classes` 精准裁剪。

---

## 一、为什么需要 Zygote？

在 Android 系统架构中，Zygote（中文意为“受精卵”）是最核心的底层进程之一。它的设计初衷是为了解决 Android 应用作为独立进程运行时面临的“启动慢”和“耗内存”两大核心痛点。

每一个 Android 应用本质上都是一个独立的 Linux 进程，运行在独立的 ART 虚拟机中。如果按照常规逻辑，每次启动 App 都从头创建一个全新的虚拟机，会面临两大问题：

1. **启动极慢**：初始化虚拟机需要加载数千个核心类库（如 Framework）和系统资源，涉及频繁的磁盘 I/O，耗时极长。
2. **内存浪费**：如果每个 App 都在内存中各持有一份相同的系统基础类库，手机的内存会被迅速耗尽。

Zygote 的核心思路是：**先初始化好最基础的环境，然后通过“克隆（Fork）”来快速创建新进程**。

---

## 二、Zygote 的启动与预加载

```mermaid
flowchart TD
    Init["Linux init 进程"] --> ZMain["ZygoteInit.main()"]
    ZMain --> VM["1. 启动 ART 虚拟机 & 注册 JNI"]
    VM --> Pre["2. 预加载三件套<br/>・/system/etc/preloaded-classes（ActivityThread/Context 等）<br/>・framework-res.apk 通用资源<br/>・JNI 共享库（libandroid.so 等）"]
    Pre --> SS["3. forkSystemServer()<br/>孵化 SystemServer（AMS/WMS 等）"]
    SS --> Sock["4. 创建 Unix Domain Socket<br/>进入 runSelectLoop 监听循环"]
    AMS["AMS（SystemServer）"] -- "Socket 发送启动请求" --> Sock
    Sock -- "单线程 fork() + COW" --> App["新生 App 进程<br/>共享只读物理页，写入时按页复制"]
```

Zygote 进程由 Linux 的 `init` 进程在系统开机时启动。进入 Java 层后（`ZygoteInit.main()`），它会执行一系列关键的初始化操作：

1. **创建虚拟机**：启动 ART 虚拟机并注册 JNI 函数。
2. **预加载类（Preload Classes）**：读取 `/system/etc/preloaded-classes` 文件，将数千个常用的 Android Framework 类（如 `ActivityThread`、`Context` 等）加载到内存中。
3. **预加载资源（Preload Resources）**：加载系统的通用资源，如 `framework-res.apk` 中的 drawables、xml 配置等。
4. **预加载共享库**：加载必要的 JNI 库（如 `libandroid.so`）。
5. **启动 System Server**：预加载完成后，Zygote 会 fork 出第一个也是最重要的子进程——System Server，它承载了 AMS、WMS 等所有关键的系统服务。
6. **进入 Socket 监听循环**：初始化完成后，Zygote 会创建一个 Unix Domain Socket，并进入无限循环（`runSelectLoop`），等待 ActivityManagerService (AMS) 发来的启动新应用的请求。

---

## 三、核心机制：Fork 与 写时复制 (COW)

这是 Zygote 能够节省内存并实现极速启动的基石。当用户点击 App 图标时，AMS 会通过 Socket 向 Zygote 发送请求，Zygote 随即调用 Linux 的 `fork()` 系统调用孵化新进程。

* **物理内存共享**：`fork()` 出的子进程在初始状态下，与父进程（Zygote）完全共享同一块物理内存。它们共享已经初始化好的虚拟机环境和预加载的类库。
* **写时复制 (Copy-on-Write, COW)**：父进程和子进程共享的内存页被标记为“只读”。只有当新 App 尝试修改某块内存（例如定义自己的变量）时，内核才会捕获异常，并**仅为该进程复制一份该内存页的副本**让其修改。其他未修改的内存页继续保持共享。

**带来的巨大优势**：

* **内存效率**：100 个 App 可能共享了 90% 的 Framework 代码和资源。如果没有 COW，内存占用将是 100 倍的 Zygote 内存；有了 COW，内存占用接近于 `Zygote内存 + 100 * (每个App的私有内存)`。
* **启动速度**：因为不需要重新加载类和资源，`fork()` 一个进程并“特化”它，比从头启动一个 JVM 要快得多。

> [!tip] 工程洞察：Zygote 的本质是“样板房克隆”
> 通过把最沉重的 ART 运行时 + 公共类库提前固化在 Zygote 内存里，再借助内核 COW，Android 把“每个 App 独立进程隔离”的成本压到了最低。

---

## 四、为什么 Zygote 使用 Socket 而不是 Binder 通信？

Zygote 采用 Unix Domain Socket 与 SystemServer 通信，而不是 Android 常用的 Binder，核心原因是**为了避免死锁风险**：

* `fork()` 系统调用在多线程环境下非常危险。如果父进程有多个线程，`fork()` 出的子进程只会继承调用 `fork()` 的那个线程，而其他线程持有的锁在子进程中会处于“永久锁定”状态，极易导致死锁。
* Binder 通信底层高度依赖线程池和多线程处理。如果在 Zygote 中使用 Binder，`fork()` 出来的 App 进程极易发生死锁。
* Socket 支持同步阻塞模型，结构简单，非常适合这种“一对多”的控制指令传输。

> [!warning] 实战避坑：不要在 Zygote 阶段偷偷起线程
> 定制 ROM 或做 Framework 预加载优化时，切忌在 Zygote `fork` 之前引入常驻后台线程或提前初始化 Binder 线程池，否则极易触发子进程偶发永久死锁。

---

## 五、Zygote 的演进与优化

随着 Android 系统的发展，Zygote 也在不断演进以适应新的需求：

1. **Boot Image 优化**：ART 虚拟机将核心类的内存结构提前编译成 `.art` 文件（二进制快照）。Zygote 启动时通过 `mmap` 映射这些文件，实现了零转换开销的“瞬时复活”。
2. **WebView Zygote**：为了让 WebView 享受预加载的好处，同时实现与 App 主进程的安全隔离，Android 引入了独立的 `webview_zygote`，专门用于孵化渲染 Web 内容的进程。
3. **应用 Zygote (App Zygote)**：从 Android 10 开始引入。允许某个应用在系统启动时提前初始化一个自己的 Zygote 进程。当需要启动该应用的组件时，可以直接从它的应用 Zygote 中 fork，进一步加快特定应用的启动速度。
4. **预加载精准裁剪**：并非所有预加载都是有益的。通过分析线上应用的类加载频率，动态调整 `preloaded-classes` 列表，剔除冷门类，可以显著降低每个应用的常驻内存底噪。

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：Zygote 为什么坚持使用 Unix Domain Socket 与 AMS 通信，而不用 Android 标配的 Binder？
> 因为 Binder 底层依赖多线程池，而多线程状态下调用 `fork()` 时子进程只复制当前线程、却原样快照了其他线程持有的锁状态，导致子进程永远等不到解锁而死锁；Socket 可以让 Zygote 保持单线程监听循环（`runSelectLoop`）。

> [!question]- Q2：有了 COW（写时复制）后，同时运行 100 个 App 的内存占用大致是什么量级？
> 接近 `Zygote 内存 + 100 × (每个 App 的私有内存)`，而不是 `100 × Zygote 内存`，因为约 90% 的 Framework 代码与资源物理页被所有子进程只读共享。

> [!question]- Q3：Android 引入 `webview_zygote` 和 App Zygote（Android 10）分别为了解决什么问题？
> `webview_zygote` 用于让 WebView 既享受预加载加速，又与 App 主进程实现安全隔离；App Zygote 允许特定应用提前初始化专属 Zygote，进一步加速其组件（如独立服务进程）的 `fork` 启动。

---

## 关联知识（AI 图谱）
- [[01-技术体系/Android/底层进阶/01-进程线程与虚拟内存|01-进程、线程与虚拟内存（COW/多线程fork死锁）]]
- [[01-技术体系/Android/Framework与系统服务/SystemServer|SystemServer]]
- [[01-技术体系/Android/Framework与系统服务/安卓冷启动核心知识点全景图|安卓冷启动全景图]]
- [[01-技术体系/计算机基础/操作系统/进程接口-fork与exec|OSTEP - 5 进程接口（fork/exec）]]
