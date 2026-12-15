---
title: "IPC"
domain: 客户端
category: 跨进程与SDK
tags:
  - 客户端
  - Android开发艺术探索
status: refined
source: yuque
updated: 2026-12-15
---

# IPC

> [!abstract] 10 秒速览
> 1. **开启多进程唯一方式**：在 `AndroidManifest.xml` 中给四大组件配置 `android:process` 属性。
> 2. **序列化选型**：跨进程优先用轻量高效的 `Parcelable`（内存序列化）；磁盘持久化或网络传输常用 `Serializable`（需声明 `serialVersionUID`）。
> 3. **Binder 调用核心**：客户端 `asInterface` 通过 `queryLocalInterface` 判断同/跨进程；跨进程时由 Proxy 调 `transact()` 挂起等待，服务端 Stub 在 Binder 线程池执行 `onTransact()` 返回结果。
> 4. **六大 IPC 方式 + 连接池**：Bundle、文件共享、Messenger、AIDL、ContentProvider、Socket；业务模块多时用 **Binder 连接池** 复用单个 Service，避免大量 Service 膨胀。

---

## Binder 跨进程调用时序

```mermaid
sequenceDiagram
    participant Client as 客户端线程
    participant Proxy as AIDL Proxy（客户端代理）
    participant Driver as Binder 驱动（内核态 mmap）
    participant Stub as AIDL Stub（服务端 Binder 线程池）

    Client->>Proxy: 调用接口方法（asInterface 返回 Proxy）
    Proxy->>Driver: 打包 Parcel 并调用 transact()
    Note over Client,Proxy: 客户端线程阻塞挂起，等待返回
    Driver->>Stub: 唤醒服务端线程并回调 onTransact()
    Stub->>Stub: 解析 Parcel → 执行业务逻辑 → 写入 reply Parcel
    Stub-->>Driver: 返回执行结果
    Driver-->>Proxy: 唤醒客户端线程并读出结果
    Proxy-->>Client: 返回调用结果
```

在Android中使用多进程只有一种方法，给四大组件在mainfest中指定android:process属性。

![1784253680488-c4f9645d-0e18-4f4f-ad7a-9d323a967247.png](../../../99-系统/images/768PjOYJPHjISggV/1784253680488-c4f9645d-0e18-4f4f-ad7a-9d323a967247-564854.png)

## 一、基础概念

### 1.Serializable接口

实现接口声明UID

ObjectOutputStream和ObjectInputStream进行序列化和反序列化

### 2.Parcelable接口

![1784254084222-9c894217-17da-4ed3-9d09-6e8acba67c0d.png](../../../99-系统/images/768PjOYJPHjISggV/1784254084222-9c894217-17da-4ed3-9d09-6e8acba67c0d-030954.png)

可以直接序列化的类：Intent、Bundle、List、Map、基本数据类型等

### 3.Binder

![1784254257186-da64be7a-8f3f-4c4b-a2a8-5fb478ef7ef2.png](../../../99-系统/images/768PjOYJPHjISggV/1784254257186-da64be7a-8f3f-4c4b-a2a8-5fb478ef7ef2-833343.png)

核心通信方法：

* <code>**transact()**</code>：这是客户端与服务端通信的**核心方法**。客户端通过调用此方法，将打包好的数据（Parcel）发送给服务端。调用后，客户端线程通常会挂起（阻塞），等待服务端处理完毕并返回结果。
* <code>**onTransact()**</code>：运行在服务端（Stub 端）。当服务端接收到客户端的 <code>transact()</code> 请求时，会触发此方法。它负责解析传入的数据，根据方法 ID 调用具体的业务逻辑，并将执行结果写入返回流中。
* <code>**asInterface(IBinder obj)**</code>：用于将底层的 <code>IBinder</code> 对象转换为开发者定义的 AIDL 接口类型。其内部会进行判断：如果客户端和服务端在**同一进程**，则直接返回 Stub 对象本身（无需跨进程）；如果在**不同进程**，则返回 Proxy 代理对象。
* <code>**queryLocalInterface(String descriptor)**</code>：由 <code>asInterface</code> 内部调用，用于查询当前进程是否已经存在该接口的本地实现，是实现本地与远程调用透明化的关键。

### 4.AIDL

#### AIDL 支持的数据类型

* **基本数据类型**：byte, short, int, long, float, double, boolean, char。
* **字符串类型**：String, CharSequence。
* **集合类型**：List 和 Map（Map 不支持泛型）。集合中的元素必须是 AIDL 支持的类型。
* **自定义对象**：必须实现 <code>Parcelable</code> 接口，并在 AIDL 文件中通过 <code>parcelable</code> 关键字声明。

#### 核心使用流程

##### 定义 AIDL 接口

<code>in</code> 表示客户端到服务端，<code>out</code> 表示服务端到客户端，<code>inout</code> 表示双向。

##### 实现服务端

* 创建一个 Service，并在 <code>AndroidManifest.xml</code> 中配置 <code>android:process=":remote"</code> 使其运行在独立进程。
* 在 Service 内部，继承 AIDL 生成的 <code>Stub</code> 抽象类（它本质上是一个 Binder），并实现接口中定义的方法。
* 在 <code>onBind()</code> 方法中返回该 Stub 对象

## 二、跨进程通信方式

![1784256071597-9a0c700b-a18b-49a4-9e6c-4008b57a64ff.png](../../../99-系统/images/768PjOYJPHjISggV/1784256071597-9a0c700b-a18b-49a4-9e6c-4008b57a64ff-509351.png)

### 1.Bundle

通过Intent传递Bundle进行通信

### 2.文件共享

任何文件，规定好格式，包括SharedPreferences。

### 3.Messenger

传递Message对象，底层使用AIDL。

* **服务端（Server）**：创建一个 <code>Handler</code> 来处理消息，并基于此 <code>Handler</code> 创建一个 <code>Messenger</code> 实例。在 <code>onBind()</code> 方法中，返回该 <code>Messenger</code> 底层的 <code>Binder</code> 对象。
* **客户端（Client）**：通过 <code>bindService()</code> 绑定服务后，利用服务端返回的 <code>Binder</code> 对象在本地创建一个 <code>Messenger</code> 实例。随后，客户端即可通过 <code>messenger.send(Message msg)</code> 方法向服务端发送消息。
* **消息处理**：服务端在其 <code>Handler</code> 的 <code>handleMessage()</code> 方法中接收并处理这些消息。

### 4.AIDL

### 5.ContentProvider

### 6.Socket

## 三、Binder连接池

> [!tip] 工程实践：为什么需要 Binder 连接池？
> 如果每个业务模块都单独创建一个 AIDL Service，会导致系统内 Service 数量过多、资源占用飙升。通过 **Binder 连接池（BinderPool）**，全局只维护一个远程 Service，客户端按 `binderCode` 向服务端查询并获取对应业务的 `IBinder` 对象，从而解耦并复用同一条跨进程通道。

> [!warning] Binder 避坑提醒
> - 客户端调用 `transact()` 默认是**同步阻塞**的，若服务端方法耗时较长，绝不能在客户端主线程直接发起同步 Binder 调用，否则极易触发 ANR。
> - AIDL 传递自定义 `Parcelable` 时，需按实际需要精确指定 `in` / `out` / `inout` 方向标签，避免滥用 `inout` 带来无谓的双向序列化开销。

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：`asInterface(IBinder obj)` 是如何实现同进程与跨进程调用透明化的？
> `asInterface` 内部会先调用 `obj.queryLocalInterface(descriptor)`：如果客户端与服务端在**同一进程**，直接返回本地的 `Stub` 对象本身（跳过跨进程通信）；如果在**不同进程**，则返回 `Proxy` 代理对象，通过 `transact()` 走 Binder 驱动通信。

> [!question]- Q2：AIDL 支持哪些数据类型？声明参数时 `in`、`out`、`inout` 有什么区别？
> - 支持：基本数据类型（byte/short/int/long/float/double/boolean/char）、`String`/`CharSequence`、`List`/`Map`（Map 不支持泛型，元素须为 AIDL 支持类型）以及实现 `Parcelable` 并在 AIDL 中声明的自定义对象。
> - 方向标签：`in` 表示数据由客户端流向服务端；`out` 表示服务端流向客户端；`inout` 表示双向流通。

> [!question]- Q3：Messenger 和 AIDL 的底层关系是什么？各自适合什么场景？
> `Messenger` 底层封装了 AIDL，通过 `Handler` 串行处理 `Message` 对象，天生线程安全、接入简单，适合低并发的一对一消息传递；而需要高并发 RPC 调用或复杂自定义接口时，应直接使用 AIDL（并在服务端处理好 Binder 线程池并发安全）。

---

## 关联知识（AI 图谱）
- [[01-技术体系/Android/底层进阶/01-进程线程与虚拟内存|01-进程、线程与虚拟内存（mmap 跨进程基础）]]
- [[01-技术体系/Android/Framework与系统服务/AMS|AMS]]
- [[01-技术体系/Android/跨进程与SDK/SDK开发阶段1|SDK开发阶段1]]
- [[01-技术体系/计算机基础/操作系统/Linux内核|Linux内核]]
