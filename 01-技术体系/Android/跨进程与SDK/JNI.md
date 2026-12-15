---
title: "JNI"
domain: 客户端
category: 跨进程与SDK
tags:
  - 客户端
  - Android开发艺术探索
status: refined
source: yuque
updated: 2026-12-15
---

# JNI

> [!abstract] 10 秒速览
> 1. **核心桥梁 `JNIEnv`**：本质是指向 JVM 函数指针表的指针，**严格线程私有**；C++ 自建线程必须通过全局 `JavaVM` 调用 `AttachCurrentThread` 获取，用完必须 `DetachCurrentThread`。
> 2. **动态库加载与绑定**：`System.loadLibrary("foo")` 按平台自动补全为 `libfoo.so`，支持静态命名约定（`Java_包名_类名_方法名`）或 `JNI_OnLoad` 中调用 `RegisterNatives` 动态注册。
> 3. **类型与引用内存红线**：基本类型直接值映射；引用类型（`jstring`/`jobject`/数组）是不透明句柄，必须成对释放（`GetStringUTFChars` / `ReleaseStringUTFChars`），循环中注意**局部引用 512 上限**（`DeleteLocalRef`），跨方法持有需用 `NewGlobalRef` 且记得释放。
> 4. **异常处理反直觉**：Java 抛异常不会中断 C++ 执行流，必须主动 `ExceptionCheck()` + `ExceptionClear()`；异常未清除前禁止调用其他 JNI API。

---

## JNI 双向交互与生命周期全景

```mermaid
flowchart LR
    subgraph Java["Java / Kotlin 层（JVM / ART）"]
        Load["System.loadLibrary('name')<br/>加载 .so 并触发 JNI_OnLoad"]
        Call["调用 native 方法"]
        CB["Java 静态/实例回调方法"]
    end

    subgraph Bridge["JNI 边界（线程私有 JNIEnv*）"]
        Bind["静态命名匹配 / RegisterNatives 动态绑定"]
        Conv["类型转换与引用管理<br/>Get/ReleaseStringUTFChars · Local/GlobalRef"]
        Exc["异常检测<br/>ExceptionCheck / ExceptionClear"]
    end

    subgraph Native["Native 层（C / C++ .so）"]
        Impl["C/C++ 函数实现"]
        PThread["Native 子线程<br/>JavaVM->AttachCurrentThread"]
    end

    Load --> Bind
    Call --> Bind --> Impl
    Impl --> Conv --> Exc
    Impl -- "FindClass / GetMethodID / Call*Method" --> CB
    PThread -. 获取当前线程 JNIEnv .-> Bridge
```

JNI（Java Native Interface）是 Java 平台中最复杂但也最强大的机制之一。要深入理解 JNI，我们需要从它的核心原理、数据类型映射、内存管理机制以及开发流程等几个维度进行剖析。

### 1. JNI 的核心设计原理

JNI 的设计初衷是在 Java 的“安全性/平台无关性”与本地代码的“高性能/底层访问”之间建立一座桥梁。它的核心机制包括：

* **动态链接**：Java 代码通过 `System.loadLibrary()` 加载包含本地方法的动态链接库（如 `.so` 或 `.dll` 文件）。

> - **注意**：传入的参数**不包含**文件后缀。比如你写 `System.loadLibrary("hello")`，JVM 会自动根据操作系统补全后缀（Windows 找 `hello.dll`，Linux/Android 找 `libhello.so`，macOS 找 `libhello.dylib`）。
>
> ### 2. 它是怎么找到文件的？（路径解析）
>
> JVM 并不是漫无目的地找，而是按照一套严格的规则：
>
> * **环境变量**：在桌面端（Windows/Linux），JVM 会去检查 `java.library.path` 这个系统属性（通常由 `LD_LIBRARY_PATH` 或 `PATH` 环境变量决定）。
> * **APK 内部（Android 特例）**：在 Android 上，`.so` 文件是打包在 APK 内部的。当调用 `loadLibrary` 时，Android 的 Zygote 进程会负责将 APK 中对应 CPU 架构（如 `arm64-v8a`）下的 `.so` 文件解压，并拷贝到应用的本地沙盒目录（如 `/data/data/包名/lib/`），然后再加载它。
>
> ### 3. 它是怎么“连”上的？（符号绑定）
>
> 这是最核心的机制。加载进内存后，JVM 需要把 Java 的 `native` 方法和 C++ 的函数**绑定**起来：
>
> * **动态符号表**：`.so` 文件内部有一张“导出符号表”（Export Symbol Table）。
> * **命名约定匹配**：JVM 会根据 Java 方法的“全限定名”生成一个特定的 C 函数名（例如 `Java_com_example_MainActivity_sayHello`），然后去 `.so` 的符号表里找这个函数。
> * **注册**：如果找到了，JVM 就会在内部建立一个映射关系。以后 Java 代码再调用这个 `native` 方法时，JVM 就会直接跳转到内存中对应的 C++ 函数地址去执行。
>
> ### 4. 底层发生了什么？（生命周期与加载机制）
>
> * **只加载一次**：JVM 内部有一个已加载库的列表。如果同一个库被 `loadLibrary` 了多次，JVM 会直接忽略，不会重复加载。
> * **触发初始化函数**：当 `.so` 被加载到内存时，操作系统会执行库中的初始化函数。在 C++ 中通常是 `__attribute__((constructor))` 标记的函数，或者在 JNI 规范中定义的 `JNI_OnLoad` 函数。这通常是注册本地方法（RegisterNatives）的最佳时机。
> * **卸载**：当 JVM 进程退出，或者对应的 ClassLoader 被完全回收时，这个动态库才会从内存中卸载。
>
> ### 💡 补充：loadLibrary vs load
>
> 除了 `System.loadLibrary()`，还有一个 `System.load("/绝对路径/xxx.so")`。
>
> * **loadLibrary**：只传名字，由 JVM 去系统路径找。适合常规开发。
> * **load**：必须传完整的绝对路径。常用于需要动态下载 `.so` 文件并加载的场景（比如某些热修复框架、或者按需下载的 AI 模型库）。
>
> ### ⚠️ 常见报错排查
>
> 如果你在运行时报错 `java.lang.UnsatisfiedLinkError`，通常意味着：
>
> 1. **找不到文件**：路径不对，或者 APK 里漏打包了对应 CPU 架构的 `.so`。
> 2. **找不到符号**：`.so` 加载成功了，但里面的 C++ 函数名和 Java 的 `native` 方法名对不上（拼写错误、包名不对）。
> 3. **依赖缺失**：你的 `.so` 依赖了另一个 `.so`（比如 `libffmpeg.so`），但那个被依赖的库没有先被加载。

* **命名约定**：JVM 通过特定的命名规则（如 `Java_包名_类名_方法名`）将 Java 的 `native` 声明与 C/C++ 中的函数实现绑定。
* **JNIEnv 指针**：这是 JNI 的“灵魂”。它是一个指向函数指针表的指针（类似 C++ 中的虚函数表）。Java 和 C++ 之间的所有交互（如调用方法、访问字段、创建对象）都必须通过 `JNIEnv` 提供的 API 来完成，它封装了 JVM 的内部细节，保证了跨平台的兼容性。

> `JNIEnv`（JNI Environment）确实是整个 JNI 体系中最核心的概念。要彻底理解它，我们可以从它的**本质结构**、**核心作用**、**线程特性**以及**跨平台意义**四个维度来剖析：
>
> ### 1. 本质结构：它到底是什么？
>
> 从底层来看，`JNIEnv` 并不是一个包含数据的普通对象，而是一个**指向函数指针表的指针**（类似于 C++ 中的虚函数表 vtable）。
>
> * 这个函数指针表（函数表）里封装了上百个 JNI 官方 API 函数（如 `NewStringUTF`、`GetObjectClass`、`CallVoidMethod` 等）。
> * 当你在 C++ 中调用 `env->FindClass("java/lang/String")` 时，实际上是通过这个指针去查表，然后跳转到 JVM 内部对应的底层函数去执行。
>
> ### 2. 核心作用：为什么必须通过它？
>
> Java 和 C/C++ 运行在完全不同的世界中（Java 在 JVM 托管层，C/C++ 在 Native 原生层），它们的数据类型和内存模型是不互通的。`JNIEnv` 就是连接这两个世界的**唯一合法桥梁**。
>
> * **类型转换**：Java 的 `String` 在 C++ 中是 `jstring`（一个不透明的句柄）。你不能直接把它当 `char*` 用，必须通过 `env->GetStringUTFChars()` 转换，用完后再通过 `env->ReleaseStringUTFChars()` 释放。
> * **对象操作**：要在 Native 层创建 Java 对象或调用 Java 方法，必须通过 `env->NewObject()` 或 `env->CallVoidMethod()` 等函数，让 JVM 去执行这些操作。
> * **内存管理**：JVM 有垃圾回收（GC），而 C++ 是手动管理内存。通过 `JNIEnv` 创建的局部引用（Local Reference），JVM 会在 Native 方法返回时自动回收，防止内存泄漏。
>
> ### 3. 线程特性：极其严格的“线程私有”
>
> 这是 `JNIEnv` 最重要、也最容易踩坑的特性：
>
> * **线程专属**：每个 Java 线程都有自己独立的 `JNIEnv` 指针，**绝对不能跨线程共享**。线程 A 的 `env` 绝对不能传给线程 B 使用。
> * **Native 多线程处理**：如果你在 C++ 层自己创建了一个新线程（例如使用 `pthread`），这个新线程默认是没有 `JNIEnv` 的。你必须通过全局的 `JavaVM` 指针调用 `AttachCurrentThread()` 来获取当前线程的 `JNIEnv`，用完后必须调用 `DetachCurrentThread()` 解绑，否则会导致内存泄漏或 JVM 崩溃。
>
> ### 4. 跨平台兼容性：为什么它是“灵魂”？
>
> `JNIEnv` 的设计巧妙地解耦了 Native 代码与特定的 JVM 实现：
>
> * **无需链接特定 JVM**：因为 Native 代码拿到的是“函数指针表”，它不需要在编译时和某个具体的 JVM（如 HotSpot 或 ART）进行底层链接。只要遵循 JNI 规范，同一份编译好的 `.so` 动态库，可以在任何支持 JNI 的 JVM 上运行。
> * **版本兼容**：JVM 可以提供不同版本的函数表（例如调试版包含更多错误检测，发布版追求极致性能），Native 代码无需修改即可无缝切换。

> `System.loadLibrary()` 是 JNI 机制中极其关键的一环，它标志着 Java 世界与 Native（本地）世界正式打通。
>
> 要透彻理解这句话，我们可以从**“是什么”**、**“怎么找”**、**“怎么连”**以及**“底层发生了什么”**四个维度来剖析：
>
> ### 1. 它是什么？（入口与触发器）
>
> 在 Java 代码中，当你声明一个 `native` 方法时，JVM 只知道“这个方法在别处实现”，但并不知道具体在哪里。\
> `System.loadLibrary("库名")` 就是告诉 JVM：“请去系统的标准库路径中，把这个库加载到当前进程的内存里。”
>
> *

### 2. 数据类型映射与转换

Java 和 C/C++ 的数据类型并不完全对应，JNI 定义了一套映射规则：

* **基本数据类型**：直接对应。例如 `jint` 对应 `int`，`jboolean` 对应 `unsigned char`，`jdouble` 对应 `double`。
* **引用类型**：Java 中的对象、数组、字符串在 JNI 中都是不透明的指针（如 `jobject`, `jstring`, `jintArray`）。
* **字符串转换**：`jstring` 不能直接在 C++ 中当 `char*` 用。必须使用 `GetStringUTFChars` 获取 UTF-8 编码的指针，使用完毕后**必须**调用 `ReleaseStringUTFChars` 释放内存。
* **数组操作**：不能直接通过指针访问 Java 数组。需要使用 `GetIntArrayElements` 获取数组指针，操作完后用 `ReleaseIntArrayElements` 释放，或者使用 `GetArrayLength` 配合 `GetIntArrayRegion` 进行安全拷贝。

> 在 JNI 中，Java 和 C/C++ 之间的数据类型传递规则截然不同。理解这一差异是掌握 JNI 内存管理和数据交互的核心。我们可以将其分为“基本数据类型”和“引用类型”两个维度来深入剖析。
>
> ### 1. 基本数据类型：直接映射，无需转换
>
> Java 的基本数据类型（如 `int`, `float`, `boolean` 等）在 JNI 中有一套一一对应的 C/C++ 类型。它们之间的转换是**直接映射**的，不会发生数据格式的转换，可以直接当作普通的 C/C++ 变量来使用，不依赖 `JNIEnv` 环境对象。
>
> **核心映射关系如下：**
>
> * <code>boolean</code> ↔↔ <code>jboolean</code> (本质是 <code>unsigned char</code>，占 1 字节，取值为 <code>JNI_TRUE</code> 或 <code>JNI_FALSE</code>)
> * <code>byte</code> ↔↔ <code>jbyte</code> (本质是 <code>signed char</code>，占 1 字节)
> * <code>char</code> ↔↔ <code>jchar</code> (本质是 <code>unsigned short</code>，占 2 字节，采用 UTF-16 编码)
> * <code>short</code> ↔↔ <code>jshort</code> (本质是 <code>signed short</code>，占 2 字节)
> * <code>int</code> ↔↔ <code>jint</code> (本质是 <code>signed int</code>，占 4 字节)
> * <code>long</code> ↔↔ <code>jlong</code> (本质是 <code>signed long long</code>，占 8 字节)
> * <code>float</code> ↔↔ <code>jfloat</code> (占 4 字节)
> * <code>double</code> ↔↔ <code>jdouble</code> (占 8 字节)
>
> **使用示例：**\
> 在 C++ 层接收到 `jint a` 和 `jint b` 后，你可以直接进行数学运算，例如 `jint sum = a + b;`，这在底层与普通的 `int` 运算完全一致。
>
> ### 2. 引用类型：不透明的指针（Opaque Pointers）
>
> 与基本类型不同，Java 中的对象（如 `Object`、`String`、数组等）属于引用类型。在 JNI 中，它们被映射为以 `j` 开头的 C/C++ 指针类型（如 `jobject`, `jstring`, `jintArray`）。
>
> **核心特征与限制：**
>
> * **不透明性**：这些指针指向的是 JVM 内部的数据结构，其内存布局对 Native 代码是**不可见**的。因此，你**绝对不能**在 C/C++ 中像解构普通 C 指针那样直接访问或修改它们（例如，不能把 `jstring` 直接传给 `printf` 当作字符串使用）。
> * **必须通过 JNIEnv 操作**：要处理这些引用类型，必须依赖 `JNIEnv` 提供的专用 API。例如，要将 `jstring` 转换为 C++ 可用的字符串，必须调用 `env->GetStringUTFChars()`；操作完毕后，还必须调用 `env->ReleaseStringUTFChars()` 释放资源，否则会导致内存泄漏。
> * **GC 保护机制**：为了防止 Native 代码在使用对象的过程中，该对象被 JVM 的垃圾回收器（GC）意外回收，虚拟机会在本地方法执行期间“固定（pin）”这些对象，阻止其被 GC。
>
> **常见的引用类型映射：**
>
> **总结：**\
> 基本数据类型是**值传递**，跨越 JNI 边界时数据被直接复制，C++ 代码可以自由处理；而引用类型是**句柄传递**，C++ 拿到的只是一个“遥控器（指针）”，想要真正操作里面的数据，必须通过 `JNIEnv` 这个“翻译官”来代为执行。

### 3. 内存管理与垃圾回收（GC）

这是 JNI 开发中最容易出错的地方。JVM 有自己的垃圾回收器（GC），而 C++ 需要手动管理内存，JNI 必须协调这两者：

* **局部引用（Local Reference）**：
  * 默认情况下，通过 JNI 创建的 Java 对象都是局部引用。
  * **生命周期**：仅在当前 Native 方法执行期间有效。方法返回后，JVM 会自动释放它们。
  * **限制**：默认最多只能创建 512 个局部引用（超出会崩溃）。在循环中大量创建对象时，必须手动调用 `DeleteLocalRef` 释放。
* **全局引用（Global Reference）**：
  * 如果 Native 代码需要在方法返回后继续持有某个 Java 对象（例如缓存一个类或对象），必须使用 `NewGlobalRef` 创建全局引用。
  * **生命周期**：直到显式调用 `DeleteGlobalRef` 之前，GC 永远不会回收该对象。
  * **风险**：忘记释放全局引用会导致严重的内存泄漏。
* **弱全局引用（Weak Global Reference）**：
  * 使用 `NewWeakGlobalRef` 创建，允许 GC 回收对象。使用前必须通过 `IsSameObject` 检查对象是否已被回收。

### 4. Java 与 Native 的双向交互

* **Java 调用 Native**：在 Java 中声明 `native` 方法，在 C++ 中实现对应的 JNI 函数。
* **Native 调用 Java**：
  * 获取类：`FindClass`
  * 获取方法/字段 ID：`GetMethodID` / `GetFieldID`
  * 创建对象：`NewObject`
  * 调用方法：`CallVoidMethod`, `CallIntMethod`, `CallObjectMethod` 等。
  * 访问字段：`GetObjectField`, `SetIntField` 等。

### 5. 异常处理

JNI 中的异常处理与 C++ 不同。Native 方法中抛出的异常**不会**立即中断 C++ 代码的执行。

* 当 Java 层抛出异常时，JNI 函数会返回特定的错误值（如 `NULL` 或 `JNI_ERR`）。
* Native 代码必须主动调用 `ExceptionCheck()` 或 `ExceptionOccurred()` 来检测异常。
* 检测到异常后，必须调用 `ExceptionClear()` 清除异常，或者让异常传播回 Java 层。**在异常未清除前，不能调用其他 JNI 函数**（除了异常处理相关的函数）。

> [!warning] JNI 三大高频崩溃与泄漏红线
> 1. **`JNIEnv` 绝对禁止跨线程共享**：Native 自建 `pthread` 必须用全局 `JavaVM` 调 `AttachCurrentThread()` 获取专属 `JNIEnv`，退出前必须 `DetachCurrentThread()`。
> 2. **局部引用表溢出（512 上限）**：在循环中批量创建 Java 对象或字符串时，必须手动 `DeleteLocalRef()`，否则触发局部引用表溢出崩溃。
> 3. **异常未清除继续调 JNI**：检测到 Java 异常后，在 `ExceptionClear()` 之前绝不能调用其他常规 JNI 函数。

### 6. 性能与安全性注意事项

* **减少跨越边界的次数**：JNI 调用本身有开销（参数转换、GC 状态切换）。应尽量在 Native 层完成批量数据处理，而不是在循环中频繁调用 Java 方法。
* **线程安全**：`JNIEnv` 指针是**线程局部**的，绝不能跨线程传递。如果 Native 线程需要访问 JVM，必须先调用 `AttachCurrentThread` 获取当前线程的 `JNIEnv`。
* **避免阻塞**：不要在 Native 方法中执行耗时操作，否则会阻塞 Java 线程，导致 ANR（Application Not Responding）。

### 7. 现代开发工具

手动编写 JNI 极其繁琐且易错。现代 Android 开发通常使用以下工具简化流程：

* **CMake / ndk-build**：自动化构建系统，管理头文件路径、编译参数和链接库。
* **JNI 生成工具**：IDE（如 Android Studio）可以自动生成 JNI 头文件和基础 C++ 代码。
* **高级抽象框架**：如 **JNA**（Java Native Access，无需编写 C++ 胶水代码）、**SWIG**（自动生成多语言绑定）、**Kotlin/Native** 等，进一步降低了 JNI 的使用门槛。

### 8.实现代码

1. Java 层：声明 Native 方法与加载库

首先，在 Java 中定义 `native` 方法，并在静态代码块中加载 C++ 编译生成的动态库。
```java
public class JniDemo {
    // 1. 声明 native 方法
    public native String formatMessage(String name, int age);

    // 2. 加载动态链接库（Windows下找 JniDemo.dll，Linux/Android下找 libJniDemo.so）
    static {
        System.loadLibrary("JniDemo");
    }

    // 测试入口
    public static void main(String[] args) {
        JniDemo demo = new JniDemo();
        String result = demo.formatMessage("Alice", 25);
        System.out.println(result); // 输出: Hello, Alice! You are 25 years old.
    }
}
```

2. C++ 层：实现 Native 方法

这是核心部分。我们需要严格遵循 JNI 的命名规范，并通过 `JNIEnv` 处理字符串转换。
```cpp
#include <jni.h>
#include <string>

// JNI 函数的命名规则：Java_包名_类名_方法名
// 参数1：JNIEnv指针（必备）
// 参数2：jobject（调用该方法的Java对象本身）
// 参数3、4：Java层传过来的参数
extern "C" JNIEXPORT jstring JNICALL
Java_JniDemo_formatMessage(JNIEnv *env, jobject thiz, jstring name, jint age) {
    
    // 1. 将 jstring 转换为 C++ 的 const char*
    const char *nativeName = env->GetStringUTFChars(name, nullptr);
    if (nativeName == nullptr) {
        return nullptr; // 内存不足导致转换失败
    }

    // 2. 在 C++ 层进行业务逻辑处理
    std::string resultStr = "Hello, ";
    resultStr += nativeName;
    resultStr += "! You are ";
    resultStr += std::to_string(age);
    resultStr += " years old.";

    // 3. 【关键】用完必须释放 jstring 占用的内存，防止内存泄漏！
    env->ReleaseStringUTFChars(name, nativeName);

    // 4. 将 C++ 的 std::string 转换回 Java 的 jstring 并返回
    return env->NewStringUTF(resultStr.c_str());
}
```

3. 构建配置（以 Android CMake 为例）

如果你是在 Android 环境下开发，需要一个 `CMakeLists.txt` 告诉编译器如何生成 `.so` 文件：
```cmake
cmake_minimum_required(VERSION 3.10)

# 声明一个动态库，名字叫 JniDemo
add_library(JniDemo SHARED jni_demo.cpp)

# 寻找 JNI 的日志库（可选，方便调试）
find_library(log-lib log)

# 将 JNI 库链接到我们的动态库中
target_link_libraries(JniDemo ${log-lib})
```

4. 核心机制回顾

结合上面的代码，你可以清晰地看到之前讲过的理论是如何落地的：

* **命名绑定**：C++ 的函数名 `Java_JniDemo_formatMessage` 完美对应了 Java 类中的 `formatMessage`。
* **JNIEnv 的作用**：`GetStringUTFChars` 和 `NewStringUTF` 就是 `JNIEnv` 提供的“翻译”API。
* **内存安全**：`ReleaseStringUTFChars` 是 JNI 开发中必须养成的肌肉记忆，有借必有还。

> [!tip] 静态注册 vs 动态注册（`JNI_OnLoad` + `RegisterNatives`）
> 生产级 SDK 通常优先使用下面的**动态注册**：无需冗长的 `Java_包名_类名_方法名` 前缀，首次调用免去符号表查找开销，也更利于代码重构与混淆管理。

---

```cpp
#include <jni.h>
#include <string>

// 1. 定义任意名字的 C++ 函数（不再需要 Java_包名_类名 前缀）
extern "C" jstring nativeFormatMessage(JNIEnv *env, jobject thiz, jstring name, jint age) {
    const char *nativeName = env->GetStringUTFChars(name, nullptr);
    std::string resultStr = "Hello, ";
    resultStr += nativeName;
    resultStr += "! You are ";
    resultStr += std::to_string(age);
    resultStr += " years old.";
    env->ReleaseStringUTFChars(name, nativeName);
    return env->NewStringUTF(resultStr.c_str());
}

// 2. 定义映射表（JNINativeMethod 数组）
// 格式：{ "Java方法名", "Java方法签名", C++函数指针 }
static const JNINativeMethod methods[] = {
{"formatMessage", "(Ljava/lang/String;I)Ljava/lang/String;", (void *)nativeFormatMessage}
};

// 3. 核心：JNI_OnLoad 函数
// 当 Java 调用 System.loadLibrary() 时，JVM 会自动触发此函数
extern "C" JNIEXPORT jint JNICALL JNI_OnLoad(JavaVM *vm, void *reserved) {
    JNIEnv *env = nullptr;
    // 获取当前线程的 JNIEnv
    if (vm->GetEnv(reinterpret_cast<void **>(&env), JNI_VERSION_1_6) != JNI_OK) {
        return JNI_ERR;
    }

    // 找到对应的 Java 类
    jclass clazz = env->FindClass("JniDemo"); // 注意：这里通常需要写全限定名，如 "com/example/JniDemo"
    if (clazz == nullptr) {
        return JNI_ERR;
    }

    // 【核心动作】将 C++ 函数与 Java 方法进行动态绑定
    // 参数：Java类、映射表、映射表大小
    if (env->RegisterNatives(clazz, methods, sizeof(methods) / sizeof(methods[0])) < 0) {
        return JNI_ERR;
    }

    return JNI_VERSION_1_6;
}
```

### 9.JNI回调Java对象

1. **找类**：使用 <code>FindClass</code> 获取 Java 类的引用（<code>jclass</code>）。
2. **找方法**：使用 <code>GetMethodID</code>（实例方法）或 <code>GetStaticMethodID</code>（静态方法），结合方法名和**方法签名**，获取方法 ID（<code>jmethodID</code>）。
3. **调方法**：使用 <code>CallVoidMethod</code>、<code>CallIntMethod</code> 等 API 执行调用。
```cpp
// C++ 代码示例
void callJavaStaticMethod(JNIEnv *env) {
    // 1. 找类（注意：包名中的 '.' 要换成 '/'）
    jclass clazz = env->FindClass("com/example/JniDemo");
    if (clazz == nullptr) return;

    // 2. 找静态方法（签名含义：参数为 String，返回 void）
    jmethodID mid = env->GetStaticMethodID(clazz, "onNativeCallback", "(Ljava/lang/String;)V");
    if (mid == nullptr) return;

    // 3. 构造参数并调用
    jstring jMsg = env->NewStringUTF("Hello from C++!");
    env->CallStaticVoidMethod(clazz, mid, jMsg);

    // 4. 清理局部引用（好习惯）
    env->DeleteLocalRef(clazz);
    env->DeleteLocalRef(jMsg);
}
```
```cpp
extern "C" JNIEXPORT void JNICALL
Java_com_example_JniDemo_triggerCallback(JNIEnv *env, jobject thiz) {
    // 1. 通过 thiz 获取它所属的类
    jclass clazz = env->GetObjectClass(thiz);
    
    // 2. 获取实例方法 ID
    jmethodID mid = env->GetMethodID(clazz, "updateUI", "(I)V");
    
    // 3. 调用实例方法（注意：第一个参数必须传对象 thiz）
    env->CallVoidMethod(thiz, mid, 100);
    
    env->DeleteLocalRef(clazz);
}
```
```cpp
void createAndCall(JNIEnv *env) {
    // 1. 找类
    jclass clazz = env->FindClass("com/example/MyObject");
    // 2. 找无参构造方法（构造方法的签名固定为 "<init>"，返回值为 "V"）
    jmethodID initMethod = env->GetMethodID(clazz, "<init>", "()V");
    
    // 3. 创建对象实例
    jobject jObj = env->NewObject(clazz, initMethod);
    
    // 4. 调用该对象的实例方法
    jmethodID mid = env->GetMethodID(clazz, "doSomething", "()V");
    env->CallVoidMethod(jObj, mid);

    env->DeleteLocalRef(clazz);
    env->DeleteLocalRef(jObj);
}
```

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：为什么 `JNIEnv*` 不能保存到全局变量里给其他线程复用？Native 子线程应该怎么回调 Java？
> 因为 `JNIEnv*` 是**线程私有**的（每个线程指向各自的 JNI 环境上下文）。Native 自建线程（如 `pthread`）必须持有进程全局唯一的 `JavaVM*`，先调用 `vm->AttachCurrentThread(&env, nullptr)` 绑定并拿到当前线程的 `JNIEnv*`，回调完成后务必调用 `vm->DetachCurrentThread()` 解绑，否则会引发内存泄漏或 JVM 崩溃。

> [!question]- Q2：在 JNI 中循环创建大量 `jstring` 或 `jobject` 时，为什么容易直接崩溃？如何解决？
> 默认通过 JNI 创建的对象都是**局部引用（Local Reference）**，在 Native 方法返回前不会释放，且引用表默认上限通常为 512 个；循环中未及时清理会撑爆局部引用表导致崩溃。必须在每次迭代末尾显式调用 `env->DeleteLocalRef(ref)` 释放不再使用的局部引用。

> [!question]- Q3：Native 代码调用 Java 方法触发了 Java 异常，C++ 会立刻抛出异常并中止执行吗？
> **不会。** JNI 不会像 C++ `throw` 那样中断当前 Native 函数执行，而是返回特定错误值（如 `NULL` / `JNI_ERR`）。Native 代码必须主动调用 `env->ExceptionCheck()` 或 `ExceptionOccurred()` 检查，并调用 `env->ExceptionClear()` 清除或直接返回让异常传播回 Java；在未清除前绝不能继续调用其他常规 JNI 函数。

---

## 关联知识（AI 图谱）
- [[01-技术体系/Android/底层进阶/01-进程线程与虚拟内存|01-进程、线程与虚拟内存（Native 堆与 SIGSEGV）]]
- [[01-技术体系/Android/跨进程与SDK/SDK开发阶段1|SDK开发阶段1]]
- [[01-技术体系/计算机基础/计算机组成与编译/编译与链接|CSAPP - 链接（ELF/.so）]]
