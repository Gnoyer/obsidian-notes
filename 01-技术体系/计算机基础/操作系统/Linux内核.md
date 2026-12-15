---
title: "Linux内核"
domain: 计算机基础
category: 操作系统
tags:
  - 计算机基础
status: refined
source: yuque
updated: 2026-12-15
---

# Linux 内核

> [!abstract] 10 秒速览（复习只看这里）
> 1. **宏内核架构（Monolithic Kernel）**：进程调度、内存管理、VFS 文件系统、网络协议栈与设备驱动全部运行在同一内核地址空间（EL1 / Ring 0），通过函数调用直接协作，性能高。
> 2. **核心职责 = 资源抽象 + 安全隔离**：向下屏蔽异构硬件差异，向上通过统一的**系统调用（Syscall）**接口为用户态进程提供受控服务。
> 3. **模块化扩展**：虽为宏内核，但支持可加载内核模块（LKM）动态挂载驱动，兼顾性能与扩展性。
> 4. **Android 的底层底座**：Android 直接基于 Linux 内核，并扩展了 **Binder IPC**、**ashmem**、**PSI / lmkd**、**Energy Aware Scheduling（EAS）** 等移动端特性。

---

## 一、Linux 内核全景架构

```mermaid
flowchart TD
    US["用户态进程（EL0 / Ring 3）<br/>App / ART / SystemServer / Shell"]
    SCI["系统调用接口（SCI：svc / syscall）"]

    subgraph Kernel["Linux 内核态（EL1 / Ring 0，宏内核）"]
        PM["进程管理与调度<br/>task_struct / CFS / RT"]
        MM["内存管理<br/>虚拟内存 / 页表 / mmap / Page Cache"]
        VFS["虚拟文件系统 VFS<br/>ext4 / f2fs / procfs / sysfs"]
        NET["网络协议栈<br/>Socket / TCP-IP"]
        IPC["进程间通信 IPC<br/>Pipe / Signal / Binder 驱动"]
        DRV["设备驱动子系统<br/>字符设备 / 块设备 / GPU / 传感器"]
    end

    HW["物理硬件层<br/>CPU / MMU / RAM / 存储 / 外设"]

    US --> SCI
    SCI --> PM
    SCI --> MM
    SCI --> VFS
    SCI --> NET
    SCI --> IPC
    PM --> DRV
    MM --> DRV
    VFS --> DRV
    NET --> DRV
    IPC --> DRV
    DRV --> HW
```

### 原始架构全景图

![1785828196456-15eb550b-036e-42c3-a61f-79b13472c478.png](../../../99-系统/images/qy5iSZkHg61gi8Pk/1785828196456-15eb550b-036e-42c3-a61f-79b13472c478-927478.png)

---

## 二、五大核心子系统速查

| 子系统 | 核心职责 | 关键数据结构 / 机制 |
|---|---|---|
| **进程管理（PM）** | 进程/线程创建、销毁、CPU 调度与上下文切换 | `task_struct`、CFS（红黑树 + `vruntime`）、`fork`/`clone` |
| **内存管理（MM）** | 虚拟地址空间隔离、按需分页、物理页帧分配与回收 | `mm_struct`、VMA、`mmap`、Page Cache、Slab/Buddy |
| **虚拟文件系统（VFS）** | “一切皆文件”抽象，统一管理磁盘与伪文件系统 | `inode`、`dentry`、`file`、`/proc`、`/sys` |
| **网络协议栈（NET）** | 实现 Socket 接口与完整 TCP/IP 协议栈 | `sk_buff`、epoll、Netfilter |
| **设备驱动与 IPC** | 硬件中断处理、外设驱动、跨进程通信 | 中断上半部/下半部、Pipe、Signal、Android Binder |

> [!tip] Android 与 Linux 内核的演进（GKI）
> 早期 Android 各大芯片厂商魔改内核导致碎片化严重。从 Android 11/12 起 Google 推行 **GKI（Generic Kernel Image）**，将通用内核核心与厂商硬件驱动（Vendor Modules）解耦，使安全补丁与内核升级不再受限于特定 SoC 厂商。

> [!warning] 常见误区：宏内核稳定性风险
> 因为所有内核子系统和驱动共享同一个内核地址空间，**任意一个第三方驱动的空指针解引用或内存越界都会直接触发 Kernel Panic（整机重启）**；而用户态进程崩溃只会收到 `SIGSEGV` 并被内核安全回收，不会影响其他进程。

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：Linux 为什么采用宏内核而不是微内核？它如何兼顾扩展性？
> 宏内核将调度、内存、文件系统、网络和驱动放在同一内核地址空间，子系统间直接通过函数调用交互，**避免了微内核频繁跨进程 IPC 和上下文切换的性能开销**。同时通过 **LKM（可加载内核模块）** 支持按需动态加载/卸载驱动，兼顾了扩展性。

> [!question]- Q2：用户态程序（如 Android App 或 `adb`）能直接操作物理硬件或内核内存吗？
> **不能。** 用户态运行在低特权级（ARM64 EL0 / x86 Ring 3），必须通过**系统调用（`svc` / `syscall`）**触发陷阱进入内核态（EL1 / Ring 0），由内核完成权限校验后代为执行特权操作。

> [!question]- Q3：Android 在标准 Linux 内核之上最核心的 IPC 扩展是什么？
> **Binder 驱动。** 标准 Linux 的 Pipe/Socket 需要两次数据拷贝，而 Android 通过内核态 Binder 驱动结合 `mmap`，实现了跨进程通信的**一次拷贝**与安全的 UID/PID 身份鉴权。

---

## 关联知识（AI 图谱）
- [[01-技术体系/Android/底层进阶/01-进程线程与虚拟内存|Android 锚点：01-进程、线程与虚拟内存]]
- [[01-技术体系/计算机基础/操作系统/进程抽象|OSTEP - 进程]]
- [[01-技术体系/计算机基础/操作系统/受限直接执行-用户态与内核态|OSTEP - 受限直接执行]]
- [[01-技术体系/Android/架构与全景/安卓架构图|安卓架构图]]
