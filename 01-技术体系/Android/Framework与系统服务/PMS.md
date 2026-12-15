---
title: "PMS"
domain: 客户端
category: Framework与系统服务
tags:
  - 客户端
  - 安卓开发者中心
status: refined
source: yuque
updated: 2026-12-15
---

# PMS

> [!abstract] 10 秒速览（复习只看这里）
> 1. **全局户籍大管家**：PMS 维护 `mPackages`（包名 → `PackageParser.Package`）、`Settings`（UID/路径/权限状态）和 `mUsers`（多用户隔离）三张核心内存账本。
> 2. **安装与卸载闭环**：安装走签名校验（V1/V2/V3）→ `PackageParser` 解析 Manifest → `installd` 执行 DexOpt（OAT）；卸载则原子清理数据目录、APK、内存表并广播 `ACTION_PACKAGE_REMOVED`。
> 3. **Intent 寻址引擎**：安装时由 `ComponentResolver` 把 `<intent-filter>` 编译为树状索引，支撑 AMS 对 action/category/data 的快速多级匹配（返回 `ResolveInfo`）。
> 4. **落盘容错**：元数据持久化在 `/data/system/packages.xml`（带备份回滚机制）和 `packages.list`，重启无缝恢复。

---

## 一、户籍建档：内存映射与全局状态

```mermaid
flowchart TD
    Caller["App / 安装器<br/>IPackageManager.aidl (Binder)"] --> PMS["PMS（SystemServer）"]
    subgraph Mem["内存户籍与索引"]
        MP["mPackages (ArrayMap)<br/>包名 -> PackageParser.Package"]
        ST["Settings<br/>UID / 安装路径 / 权限 / 禁用状态"]
        MU["mUsers<br/>多用户独立状态隔离"]
        CR["ComponentResolver<br/>IntentFilter 树状路由索引"]
    end
    PMS --> Mem
    PMS -- "签名校验 / Manifest 解析" --> PP["PackageParser"]
    PMS -- "文件拷贝 / DexOpt (OAT) / 清理目录" --> ID["installd 守护进程"]
    PMS -- "持久化与备份容错" --> Disk["/data/system/packages.xml<br/>packages.list"]
    PMS <--> Peers["AMS（进程与路由） / WMS（窗口权限与资源）"]
```

PMS 不负责画图，也不负责调度进程，它只负责在内存里为所有的 App 建立“户籍档案”。整个数据结构就像一本庞大的字典：

* **`mPackages`（全局户籍表）**：这是 PMS 最核心的内存映射表（`ArrayMap`）。Key 是应用的包名（如 `com.tencent.mm`），Value 是 `PackageParser.Package` 对象，里面包含了该 App 的所有元数据（四大组件、权限、签名等）。
* **`Settings`（全局配置与状态）**：记录着每个 App 的运行时状态，比如分配的 UID、安装路径、是否被禁用、权限授予状态等。
* **`mUsers`（多用户隔离）**：支持多用户环境的核心结构。记录不同用户下同一个应用的独立状态（例如：同一个微信在“主用户”和“访客”模式下可能有不同的权限和可见性）。

---

## 二、准入机制：APK 的安装与解析

当用户安装一个应用时，PMS 内部最核心的处理引擎就会开始工作。但在真正落盘前，必须经过严格的校验与解析：

* **签名与预检**：系统会验证 APK 的签名（V1/V2/V3 方案），检查证书链的有效性，并判断是否允许降级安装。
* **Manifest 解析**：通过 `PackageParser` 读取 `AndroidManifest.xml`，提取四大组件、权限声明、硬件依赖等信息，构建内存中的 `Package` 对象。
* **DexOpt 优化**：协同底层 `installd` 守护进程，将 DEX 文件编译优化成 OAT 文件（AOT 编译），加快应用后续的启动和运行速度。

> [!warning] 实战避坑：覆盖安装失败的两大高频原因
> 1. **签名不一致**：同包名覆盖安装时，PMS 严格校验新旧 APK 签名链；Debug 包与 Release 包混装必然触发 `INSTALL_FAILED_UPDATE_INCOMPATIBLE`。
> 2. **版本号降级**：`versionCode` 低于已安装版本默认拒绝安装（除非调试模式显式传入 `-d` 允许降级）。

---

## 三、清退机制：APK 的卸载与清理

卸载应用同样是一个严谨的原子化清理过程，确保不留任何“数字垃圾”：

* **权限与数据回收**：撤销该应用的所有权限记录，调用底层 `installd` 删除 `/data/data/<包名>` 下的私有数据目录。
* **文件与状态清理**：删除 `/data/app/` 下的 APK 文件，并从内存映射表（`mPackages`）中彻底移除该包的信息。
* **广播通知**：更新持久化文件后，发送 `ACTION_PACKAGE_REMOVED` 广播，通知 Launcher 移除桌面图标，通知 WMS 关闭该应用残留的窗口。

---

## 四、寻址引擎：Intent 的路由匹配

PMS 支撑着 Android 极其灵活的松耦合组件通信，它是 Intent 的“寻址引擎”：

* **`ComponentResolver`（组件解析器）**：PMS 在安装时，会将 Manifest 中声明的 `<intent-filter>` 编译为内部的树状索引结构，极大加速了隐式 Intent 的匹配查找。
* **Intent 匹配算法**：当 AMS 收到隐式 Intent 时，会向 PMS 查询。PMS 通过支持 action、category、data 的多级匹配算法，找出所有符合条件的组件列表（`ResolveInfo`）供系统调度。

> [!tip] 工程洞察：为什么隐式 Intent 不需要每次遍历所有 APK？
> `ComponentResolver` 采用了典型的**空间换时间**策略：在安装和开机扫描阶段就把所有 `<intent-filter>` 预编译成内存索引表，运行期 AMS 查询路由时只需在内存中做多级匹配即可快速返回 `ResolveInfo`。

---

## 五、持久化账本：状态恢复与容错

PMS 不仅管内存，还要管“落盘”和“状态记忆”：

* **`packages.xml`（主账本）**：位于 `/data/system/`。PMS 将解析出的应用信息、权限授予状态持久化到此 XML 文件中。每次开机时，PMS 会读取它来恢复内存状态。
* **容错与备份机制**：为了防止系统掉电导致数据损坏，PMS 在写入时会先写备份文件，若主文件损坏，启动时会自动回滚读取备份文件，保证系统“户口本”不丢失。
* **`packages.list`（底层清单）**：记录非系统自带 APK 的数据信息（包名、UID、数据路径），主要用于系统底层的权限和存储管理。

---

## 六、协同枢纽：跨服务交互

PMS 并非孤立工作，它是整个系统的协同枢纽：向上对接 App 进程，横向协同 AMS（负责进程孵化与组件路由）、WMS（负责窗口权限与资源加载），向下对接底层 `installd`（负责文件拷贝与 DEX 优化）。

---

## 💡 终极全景闭环总结

如果把 PMS 看作一个完整的操作系统级服务，它的全貌可以浓缩为以下完整工作流：

1. **接请求**：应用或安装器通过 Binder（`IPackageManager.aidl`）向 PMS 发起安装/查询请求。
2. **做校验与解析**：PMS 验证签名、解析 Manifest、检查包名唯一性及权限声明。
3. **落盘与优化**：协同底层 `installd` 拷贝文件、执行 DexOpt 优化，并将元数据持久化到 `packages.xml`。
4. **广播与路由**：发送包变更广播，更新内存中的组件映射表（`ComponentResolver`），供 AMS 随时进行 Intent 路由匹配。
5. **状态维持**：在系统重启时，通过读取持久化账本无缝恢复所有应用的状态和权限。

至此，PMS 的“户籍建档、准入机制、清退机制、寻址引擎、持久化账本、协同枢纽”六大核心拼图彻底完整，它与 ATMS（管界面）、AMS（管进程）共同构成了 Android 系统的“三剑客”，支撑起整个移动生态的运转！

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：如果写入 `/data/system/packages.xml` 的瞬间手机断电，下次开机所有 App 的安装记录会全丢吗？
> **不会。** PMS 写入前会先维护备份文件；开机恢复时若检测到主账本 `packages.xml` 损坏，会自动回滚读取备份文件。

> [!question]- Q2：安装或卸载 APK 时，为什么 PMS 要通过 `installd` 而不是自己直接操作 `/data/data/` 目录？
> `installd` 是拥有更高文件操作权限的底层 Native 守护进程，专门负责私有数据目录的创建/清理、文件拷贝以及耗时的 DexOpt（编译 OAT），从而将特权文件操作与重计算从 `SystemServer` 隔离出去。

> [!question]- Q3：AMS 收到一个隐式 Intent 时，PMS 是如何快速找到目标组件的？
> PMS 在安装/扫描阶段已由 `ComponentResolver` 将各应用的 `<intent-filter>` 构建成树状内存索引；收到查询后按 `action`、`category`、`data` 多级匹配，返回符合条件的 `ResolveInfo` 列表。

---

## 关联知识（AI 图谱）
- [[01-技术体系/Android/Framework与系统服务/SystemServer|SystemServer]]
- [[01-技术体系/Android/Framework与系统服务/PMS的package对象|PMS的package对象]]
- [[01-技术体系/Android/性能与稳定性/AndroidAPK_AAB包分析笔记|APK/AAB 包体分析]]
