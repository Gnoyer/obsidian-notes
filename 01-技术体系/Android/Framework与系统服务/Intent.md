---
title: "Intent"
domain: 客户端
category: Framework与系统服务
tags:
  - 客户端
  - 安卓开发者中心
status: refined
source: yuque
updated: 2026-12-15
---

# Intent

> [!abstract] 10 秒速览（复习只看这里）
> 1. **本质定位**：Intent 不是简单的传参工具，而是 Android **跨进程通信（IPC）的标准化数据载体**与组件路由匹配协议的输入。
> 2. **移动端内存优化**：`mCategories` 用 `ArraySet`、`mExtras`（`Bundle`）底层用 `ArrayMap`（双数组 + 二分查找），相比 `HashSet`/`HashMap` 大幅减少小数据量下的内存开销与碎片。
> 3. **一次拷贝 IPC 传输**：实现 `Parcelable`（零反射、低开销），经 `writeToParcel()` 写入 Binder 缓冲区，通过内核 `mmap` 只发生**一次内存拷贝**到达 `system_server` 后反序列化重建。
> 4. **隐式匹配 AND 规则**：系统将 Intent 与所有注册的 `IntentFilter` 按 **Action + Category + Data** 严格“与（AND）”匹配，无一命中即抛 `ActivityNotFoundException`。

---

## 一、Intent 跨进程传输与匹配全景

```mermaid
flowchart LR
    App["应用 A<br/>Intent 对象"]
    W["writeToParcel()<br/>Parcelable 序列化"]
    MMAP["Binder 驱动<br/>mmap 共享内存（仅 1 次拷贝）"]
    R["CREATOR.createFromParcel()<br/>system_server 重建 Intent"]
    Check{"显式还是隐式？"}
    Explicit["显式：直接按 ComponentName<br/>包名 + 类名绝对寻址"]
    Implicit["隐式：ATMS/PMS 遍历 IntentFilter<br/>Action AND Category AND Data"]
    Found["启动目标组件"]
    Err["抛出 ActivityNotFoundException"]

    App --> W --> MMAP --> R --> Check
    Check -- "mComponent != null" --> Explicit --> Found
    Check -- "mComponent == null" --> Implicit
    Implicit -- 匹配成功 --> Found
    Implicit -- 无匹配 --> Err
```

从原理和底层数据结构的角度来看，Intent 绝不仅仅是一个简单的“传参工具”，它是 Android 系统中**跨进程通信（IPC）的标准化数据载体**。

要真正理解 Intent 的原理，我们需要从**数据结构定义**、**序列化机制**以及**系统解析模型**三个维度来剖析。

---

## 二、数据结构：Intent 的内存布局

在 Android Framework 层，Intent 本质上是一个 Java 对象（`android.content.Intent`），它内部封装了几个核心的数据结构，用于描述“我要做什么”和“我要操作什么”。

### 核心成员变量（Java 层）
```java
public class Intent implements Parcelable {
    // 1. 目标组件标识（显式 Intent 的核心）
    private ComponentName mComponent; 

    // 2. 动作与分类（隐式 Intent 的核心）
    private String mAction;
    private ArraySet<String> mCategories; 

    // 3. 数据与类型
    private Uri mData;
    private String mType;

    // 4. 附加数据（核心载体，基于 Bundle）
    private Bundle mExtras; 

    // 5. 标志位（控制任务栈、生命周期等）
    private int mFlags; 
}
```

### 关键数据结构解析

* **ComponentName**：这是一个不可变对象，内部只包含两个字符串：`mPackage`（包名）和 `mClass`（全限定类名）。它是显式启动的绝对寻址方式。
* **ArraySet**：Categories 使用 `ArraySet` 而不是 `HashSet`。这是 Android 针对移动端内存优化的结果，在数据量较小的情况下，`ArraySet` 的内存开销远小于基于哈希表的 `HashSet`。
* **Bundle**：Extras 的底层是一个 `Bundle`，而 Bundle 的底层是一个 `ArrayMap<String, Object>`。`ArrayMap` 同样是为了节省内存设计的，它使用两个数组（一个存 key，一个存 value）并通过二分查找来定位，避免了 HashMap 的 Entry 节点带来的内存碎片。

---

## 三、序列化机制：Parcelable 与 Binder 传输

Intent 能够跨进程传递，核心在于它实现了 `Parcelable` 接口。在 Android 的 IPC 模型中，Intent 是 Binder 传输的“货物”。

### 为什么是 Parcelable 而不是 Serializable？

* **Serializable**：Java 标准序列化，基于反射，会产生大量临时对象，触发频繁 GC，速度极慢。
* **Parcelable**：Android 专属序列化，手动实现内存的序列化和反序列化，直接在内存中按序读写，**零反射、低开销**。

### Binder 传输原理

当应用 A 通过 `startActivity(intent)` 发起请求时：

1. **序列化**：Intent 调用 `writeToParcel()`，将上述成员变量（String, Uri, Bundle 等）按照严格的顺序写入到一块**共享内存**（Binder Transaction Buffer）中。
2. **内核拷贝**：通过 Linux 内核的 `mmap` 机制，这块内存被映射到系统服务（`system_server`）的地址空间。这里只发生了**一次内存拷贝**。
3. **反序列化**：`system_server` 读取共享内存，调用 Intent 的 `CREATOR.createFromParcel()`，在系统进程中重建出一个一模一样的 Intent 对象。

> [!warning] 实战避坑：切勿通过 Intent 的 `Bundle` 传递大图或大列表
> Binder 进程级共享缓冲区总上限约 **1MB**（且为该进程所有并发 Binder 事务共享）。如果把 Bitmap 或超大 JSON/List 塞进 `Intent.putExtra()`，会直接触发 `TransactionTooLargeException` 崩溃；大数据应改用文件 URI、内存缓存或数据库主键传递。

---

## 四、系统解析模型：IntentFilter 的匹配算法

当 Intent 以**隐式**形式到达 `system_server` 时，ATMS/PMS 需要对其进行解析。这涉及到另一个核心数据结构：**IntentFilter**。

### IntentFilter 的结构
```java
public class IntentFilter {
    private ArraySet<String> mActions;      // 支持的 Action 集合
    private ArraySet<String> mCategories;   // 支持的 Category 集合
    private ArrayList<PatternMatcher> mDataAuthorities; // URI Authority
    private ArrayList<PatternMatcher> mDataPaths;       // URI Path
    private ArraySet<String> mDataSchemes;  // URI Scheme (http, content)
    private ArraySet<String> mDataTypes;    // MIME Types
}
```

### 匹配算法（核心逻辑）

系统会将传入的 Intent 与系统中所有注册的 IntentFilter 进行**“与（AND）”逻辑匹配**：

1. **Action 匹配**：Intent 的 Action 必须存在于 Filter 的 `mActions` 中。（若 Intent 没设 Action，则自动通过）。
2. **Category 匹配**：Intent 中的**每一个** Category 都必须存在于 Filter 的 `mCategories` 中。（Filter 可以有多余的 Category，但 Intent 的必须全被包含）。
3. **Data 匹配**：如果 Intent 设置了 Data，则 Data 的 Scheme、Type、Authority、Path 必须与 Filter 的规则匹配。

> [!tip] 原理注脚：隐式启动为什么容易抛 `ActivityNotFoundException`？
> 系统遍历所有 `IntentFilter` 时，必须**同时满足 Action、Category、Data 三个条件**。实战中调用隐式 `startActivity` 前建议先用 `intent.resolveActivity(packageManager)` 校验，并且注意 `startActivity` 会默认给 Intent 添加 `CATEGORY_DEFAULT`，因此目标 Activity 的 `IntentFilter` 必须声明 `android.intent.category.DEFAULT`。

---

## 五、总结：Intent 的本质

从底层原理来看，Intent 是：

1. **一个高度优化的内存数据包**：基于 `ArrayMap`/`ArraySet` 和 `Parcelable`，专为移动端低内存、高频 IPC 场景设计。
2. **一次 Binder 事务的载荷**：它跨越进程边界，将调用者的意图无损地传递给系统服务。
3. **一套路由匹配协议的输入**：在系统侧，它作为 Key，去匹配 Manifest 中注册的 Filter（Value），从而完成组件的动态绑定。

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：为什么 `Intent` 的 `mCategories` 和 `Bundle` 分别选择 `ArraySet` 和 `ArrayMap`，而不用 `HashSet`/`HashMap`？
> Android 针对移动端小数据量场景做了内存优化：`ArrayMap` 用两个数组分别存 key 和 value 并通过二分查找定位，避免了 `HashMap` 大量 `Entry` 节点对象带来的内存开销与碎片；`ArraySet` 同理，小集合下内存占用远低于 `HashSet`。

> [!question]- Q2：`Intent` 跨进程传给 `system_server` 时，经历了哪 3 步？为什么只发生一次拷贝？
> 1. 客户端调用 `writeToParcel()` 将成员按序序列化写入 Binder Transaction Buffer；
> 2. 内核通过 `mmap` 将该缓冲区映射到 `system_server` 地址空间（仅 1 次数据拷贝）；
> 3. `system_server` 调用 `CREATOR.createFromParcel()` 反序列化重建 `Intent`。

> [!question]- Q3：隐式 `Intent` 与 `IntentFilter` 的 Category 匹配规则是什么？
> Intent 中的**每一个** Category 都必须存在于 `IntentFilter` 的 `mCategories` 中（Filter 可以有多余的 Category，但 Intent 里的必须全被包含），且 Action、Category、Data 之间是严格“与（AND）”关系。

---

## 关联知识（AI 图谱）
- [[01-技术体系/Android/Framework与系统服务/四大组件工作原理|四大组件工作原理]]
- [[01-技术体系/Android/Framework与系统服务/Activity|Activity]]
- [[01-技术体系/Android/Framework与系统服务/PMS|PMS]]
