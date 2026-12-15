---
title: "进程接口-fork与exec"
domain: 计算机基础
category: 操作系统
tags:
  - 计算机基础
  - OSTEP
status: refined
source: yuque
updated: 2026-12-15
book: OSTEP
---

# 5 进程接口

> [!abstract] 10 秒速览（复习只看这里）
> 1. **进程创建三板斧**：`fork()` 复制当前进程，`exec()` 替换为新程序，`wait()` 等待子进程结束并回收状态。
> 2. **为什么把 `fork()` 和 `exec()` 分离**：中间留出的“黄金窗口”让 Shell 可以在不改动目标程序代码的前提下，轻松实现 **I/O 重定向（`>`）** 和 **管道（`|`）**。
> 3. **Android Zygote 的极致利用**：Zygote 只 `fork()` 不 `exec()`，直接借助 **COW（写时复制）** 继承预加载好的 ART 虚拟机与 Framework 资源，极大加速 App 冷启动。

---

## 一、核心系统调用

进程的创建是通过底层 `fork()` 和 `exec()` 系统调用；进程可通过 `wait()` 系统调用等待其创建的子进程执行完成。

1. **`fork()` 系统调用**：`fork()` 用于创建进程。当进程调用 `fork()` 时，会复制当前进程所有环境条件参数，生成新的进程。它们有同样的环境参数，但是 **PID（进程 ID）不同**，同时拥有**自己的内存空间**。
2. **`exec()` 系统调用**：`fork()` 调用创建新的进程后，`exec()` 系统调用加载其它程序，**覆写代码和静态数据**，同时**堆、栈和其它内存空间都会重新初始化**。
3. **`wait()` 系统调用**：父进程通过调用 `wait()`，等待其创建的子进程执行完成，然后再运行自己后续操作。

---

## 二、为什么分离 `fork()` 与 `exec()`？

```mermaid
sequenceDiagram
    participant Shell as 父进程（Shell）
    participant Child as 子进程（fork 产出）
    participant File as newFile.txt

    Shell->>Child: 1. 调用 fork() 创建子进程
    Shell->>Shell: 2. 调用 wait() 阻塞等待子进程结束
    Note over Child: 黄金窗口：fork 之后、exec 之前
    Child->>File: 3. 关闭 stdout，打开 newFile.txt（重定向）
    Child->>Child: 4. 调用 exec("wc", "p3.c") 替换程序映像
    Child->>File: 5. wc 输出自动写入 newFile.txt
    Child-->>Shell: 6. 子进程退出，唤醒 wait()
```

通过 `fork()` 和 `exec()` 组合创建新进程来运行不同的程序，**分离的步骤给予了系统在进程创建期间插入自定义操作的可能**：
- 比如通过 Shell 操作时，`fork()` 返回后，父进程通过 `wait()` 等待该子进程 PID 执行，打印该进程的输出到屏幕。
- 再比如可以在 `fork()` 之后、`exec()` 之前，通过命令改变文件描述符（例如 `wc p3.c > newFile.txt`），把输出结果重定向到文件中。

---

## 三、其它常用进程控制与观测 API

| 命令 / API | 作用 |
|---|---|
| **`kill`** | 向进程发送信号，包括睡眠、终止等 |
| **`ps`** | 查看当前运行的进程 |
| **`top`** | 查看当前系统进程的资源消耗 |

> [!tip] Android 实战连接：Zygote 为什么“只 `fork` 不 `exec`”？
> 传统 Linux Shell 用 `fork() + exec()` 启动独立程序；而 Android 的 **Zygote** 在开机时预先加载了 ART 虚拟机和大量 Framework 类/资源。启动新 App 时，Zygote **只做 `fork()` 而不调用 `exec()`**，通过 **COW（写时复制）** 直接复用只读页，大幅缩短冷启动耗时。

> [!warning] 避坑：`fork()` 与多线程死锁
> POSIX 规定 `fork()` 只复制调用线程，但会原样快照整个进程的内存（包括所有互斥锁状态）。如果父进程里其他线程正持有锁，子进程里该锁永远无人释放，必然死锁。这也是 **Android Zygote 坚持单线程 + Unix Domain Socket（不用多线程 Binder）** 的根本原因。

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：Unix 为什么不直接提供一个合并的 `create_process()`，而要拆成 `fork()` 和 `exec()`？
> 拆分成两步后，Shell 可以在 **`fork()` 返回之后、`exec()` 执行之前** 修改子进程的环境（例如重定向标准输入/输出、搭建管道、修改工作目录或权限），而完全不需要修改目标程序的代码。

> [!question]- Q2：`exec()` 执行成功后，子进程的 PID 会改变吗？内存空间会发生什么变化？
> **PID 保持不变**；但原进程的代码段、静态数据段会被新程序覆写，堆、栈和其它用户态内存空间都会被重新初始化。

> [!question]- Q3：如果父进程 `fork()` 出子进程后不调用 `wait()`，可能会带来什么问题？
> 子进程退出后会停留在内核中变成**僵尸进程（Zombie）**，持续占用进程表项和 PID 等内核资源，直到父进程调用 `wait()`/`waitpid()` 回收（或父进程退出后由 `init` 进程接管回收）。

---

## 关联知识（AI 图谱）
- [[01-技术体系/Android/底层进阶/01-进程线程与虚拟内存|Android 锚点：Zygote fork 与多线程死锁]]
- [[01-技术体系/Android/Framework与系统服务/Zygote|Android Zygote]]
- [[01-技术体系/计算机基础/操作系统/进程抽象|OSTEP - 4 抽象：进程]]
