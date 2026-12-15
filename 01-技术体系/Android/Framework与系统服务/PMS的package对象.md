---
title: "PMS的package对象"
domain: 客户端
category: Framework与系统服务
tags:
  - 客户端
  - 安卓开发者中心
status: refined
source: yuque
updated: 2026-12-15
---

# PMS的package对象

> [!abstract] 10 秒速览（复习只看这里）
> 1. **Manifest 的内存镜像**：`PackageParser.Package` 本质上是二进制 `AndroidManifest.xml` 反序列化后的内存对象，存放在 PMS 的 `mPackages` 映射表中。
> 2. **六大核心模块**：覆盖基础身份、`ApplicationInfo`、四大组件集合、权限声明、硬件/共享库依赖、签名与 `meta-data`。
> 3. **沙箱与路由数据源**：`uid` 奠定 Linux 沙箱隔离基础；四大组件集合（注意 Receivers 复用 `Activity` 结构）是 AMS 组件路由的核心数据源。
> 4. **安全校验依据**：`mSignatures` 守卫安装/更新签名一致性，`requestedPermissions` 与 `permissions` 定义权限边界。

---

## 一、数据结构全景

```mermaid
flowchart TD
    XML["APK 内二进制 AndroidManifest.xml"] -- "PackageParser 解析" --> PKG["PackageParser.Package<br/>（存入 PMS.mPackages）"]
    PKG --> M1["1. 基础身份<br/>packageName / versionCode / targetSdk / mSharedUserId"]
    PKG --> M2["2. ApplicationInfo<br/>labelRes / iconRes / processName / debuggable / uid"]
    PKG --> M3["3. 四大组件集合<br/>Activities / Services / Receivers(复用Activity) / Providers"]
    PKG --> M4["4. 权限与安全<br/>requestedPermissions / permissions (protectionLevel)"]
    PKG --> M5["5. 硬件与共享库<br/>reqFeatures / usesLibraries"]
    PKG --> M6["6. 签名与元数据<br/>mSignatures / mAppMetaData (Bundle)"]
```

在 Android 的 PMS（PackageManagerService）体系中，`PackageParser.Package` 对象是内存中最核心的数据结构。它就像是每个应用的“超级档案”，完整映射了 APK 中 `AndroidManifest.xml` 的所有语义信息。

这个对象内部嵌套了极其丰富的子结构，我们可以将其拆解为以下**六大核心模块**：

---

## 二、六大核心模块拆解

### 1. 基础身份信息（Base Identity）

这是应用的全局唯一标识，对应 Manifest 根节点 `<manifest>` 的属性：

* **包名与版本**：`packageName`（唯一标识）、`versionCode`（内部版本号）、`versionName`（展示版本号）。
* **SDK 约束**：`targetSdkVersion`（目标 SDK）、`minSdkVersion`（最低兼容 SDK），决定了系统的权限策略和兼容性行为。
* **共享身份**：`mSharedUserId`，如果声明了该属性，允许具有相同签名的应用共享同一个 Linux UID 和进程空间。

### 2. 应用级全局配置（ApplicationInfo）

对应 `<application>` 标签，封装了应用运行时的关键配置：

* **UI 资源**：`labelRes`（应用名称）、`iconRes`（应用图标）、`theme`（全局主题）。
* **运行参数**：`processName`（默认进程名）、`largeHeap`（是否申请大内存）、`allowBackup`（是否允许备份）、`debuggable`（是否可调试）。
* **UID 分配**：`uid`，系统为该应用分配的底层 Linux 用户 ID，是 Android 沙箱隔离机制的基石。

### 3. 四大组件集合（Components）

这是 PMS 进行组件路由的核心数据源，分别对应 Manifest 中的四大组件标签：

* **Activities**：`ArrayList<Activity>`，每个 Activity 包含 `ActivityInfo`（类名、启动模式 `launchMode`、导出状态 `exported`）以及对应的 `intent-filter` 列表。
* **Services**：`ArrayList<Service>`，包含 `ServiceInfo`（类名、前台服务类型 `foregroundServiceType`）。
* **Receivers**：`ArrayList<Activity>`（PMS 内部复用 Activity 结构），包含 `BroadcastReceiverInfo` 和监听的广播动作（Action）。
* **Providers**：`ArrayList<Provider>`，包含 `ProviderInfo`（类名、授权 URI `authorities`、数据路径、读写权限）。

> [!tip] 源码细节：为什么 Receivers 复用 `ArrayList<Activity>`？
> 在 PMS 解析模型里，静态广播接收器和 Activity 一样都依赖 `<intent-filter>` 匹配与 `ActivityInfo` 元数据；复用结构可以统一组件解析与 `ComponentResolver` 的匹配逻辑。

### 4. 权限与安全声明（Permissions）

记录了应用的安全边界：

* **请求的权限**：`requestedPermissions`（`ArrayList<String>`），记录应用声明需要的系统权限（如 `READ_EXTERNAL_STORAGE`）。
* **自定义的权限**：`permissions`（`ArrayList<Permission>`），记录应用自己定义的权限及其保护等级（`protectionLevel`，如 `normal`, `dangerous`, `signature`）。

### 5. 硬件与依赖声明（Features & Libraries）

决定了应用能否在特定设备上安装或运行：

* **硬件特性**：`reqFeatures` / `usesFeatures`，记录应用需要的硬件支持（如 `<uses-feature android:name="android.hardware.camera" />`）。
* **共享库**：`usesLibraries`，记录应用依赖的系统级共享库（如 `<uses-library android:name="org.apache.http.legacy" />`）。

### 6. 签名与元数据（Signatures & Metadata）

* **签名信息**：`mSignatures`，存储 APK 的证书签名信息，PMS 在安装和更新时会严格校验签名链的一致性。
* **元数据**：`mAppMetaData`（`Bundle`），解析 `<meta-data>` 标签生成的 Key-Value 键值对，供系统或其他应用查询。

> [!warning] 实战避坑：Manifest 配置的三个高发雷区
> 1. **`exported` 显式声明**：Android 12（API 31）起，任何带 `<intent-filter>` 的组件必须显式声明 `android:exported`，否则 PMS 解析阶段直接拒绝安装。
> 2. **`mSharedUserId` 已废弃**：API 29 起已不推荐新应用使用 `sharedUserId`，会破坏应用沙箱隔离边界。
> 3. **线上关闭 `debuggable`**：若 Release 包误开 `debuggable=true`，攻击者可直接附加调试器读取私有数据。

---

## 💡 总结

`PackageParser.Package` 对象本质上就是 `AndroidManifest.xml` 在内存中的**反序列化映射**。PMS 在系统启动或安装应用时，通过 `PackageParser` 将二进制的 XML 解码并填充到这个对象中，随后将其存入 `mPackages` 映射表，供 AMS 进行组件调度和 WMS 进行窗口渲染使用。

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：两个不同的 App 想要共享同一个 Linux UID 和进程空间，Manifest 里需要满足哪两个条件？
> 两者必须声明相同的 `mSharedUserId`（`android:sharedUserId`），并且使用**相同的签名证书**（`mSignatures` 一致）。

> [!question]- Q2：在 `PackageParser.Package` 中，静态注册的 BroadcastReceiver 存在哪种集合里？
> 存在 `ArrayList<Activity>` 中——PMS 内部复用了 `Activity` 的数据结构来存储 Receiver 及其 `intent-filter` 信息。

> [!question]- Q3：APK 安装时，PMS 靠 `Package` 对象的哪个字段防止“同名恶意包覆盖正规 App”？
> `mSignatures`。覆盖安装同 `packageName` 的 APK 时，PMS 会严格比对新旧包的签名证书链是否一致。

---

## 关联知识（AI 图谱）
- [[01-技术体系/Android/Framework与系统服务/PMS|PMS]]
