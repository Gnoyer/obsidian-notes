---
title: "AndroidAPK_AAB包分析笔记"
domain: 客户端
category: 性能与稳定性
tags:
  - 客户端
  - 安卓性能优化
status: refined
source: yuque
updated: 2026-12-15
---

# Android APK/AAB 包分析笔记

> [!abstract] 10 秒速览
> 1. **三大体积口径绝不混淆**：**发布产物大小**（完整 APK/AAB）≠ **设备下载大小**（按 ABI/密度/语言下发的 Split 传输体积）≠ **设备实际占用**（APK + 提取的 `.so` + ART OAT/VDEX + 数据缓存）。
> 2. **静态拆包五维排查**：从 `unzip -l` 入手，逐层拆解 **ZIP 对齐与压缩策略、DEX/MultiDex/R8 产物、资源与 `resources.arsc`、Native `.so`/ABI/ELF、Manifest 与 Gradle 依赖闭包**。
> 3. **动态交付与安装升级**：AAB 通过 base + config/feature Split + Asset Pack 按需分发；安装升级需按**峰值空间**评估，覆盖升级严守同签名与 `versionCode` 递增，数据与数据库迁移需防回滚不兼容。
> 4. **运行期优化与兼容兜底**：用 **Baseline Profile** 加速新装/升级冷启动；结合 `SDK_INT`、内存/存储/热状态与低端机/折叠屏/ROM 后台限制建立完整发布前检查清单。

---

## APK / AAB 全生命周期分析链路

```mermaid
flowchart TD
    Build["1. 构建与静态包体分析<br/>ZIP 条目 · DEX/R8 · 资源/arsc · Native/ABI · Manifest · Gradle 依赖"]
    Sign["2. 对齐与签名（顺序不可逆）<br/>zipalign(4B / 4KB·16KB 页对齐) → apksigner(v1/v2/v3)"]
    Deliver["3. AAB 动态交付<br/>base APK + config Split + Dynamic Feature + Asset Pack"]
    Install["4. 安装、升级与 ART 优化<br/>pm path 验证 · 覆盖升级与数据迁移 · dexopt / Baseline Profile"]
    Runtime["5. 设备运行环境与兼容保障<br/>低内存/低存储/32位 · 折叠屏/大字体/深色模式 · 弱网/高温/ROM 限制"]

    Build --> Sign --> Deliver --> Install --> Runtime
```

本文整理 Android 安装包格式、ZIP 条目、DEX、资源、Native 库、Manifest 与 Gradle 依赖的分析要点。分析体积时应始终区分：

* **发布产物大小**：完整 APK 或 AAB 的大小。
* **设备下载大小**：商店针对某设备下发的 base、配置 Split 和动态功能 Split 的网络传输大小。
* **设备占用空间**：已安装 APK、提取或映射的 Native 库、ART 优化产物，以及应用数据和缓存的总和。

---
## 1. APK、AAB 与 Split APK

| 格式 | 含义 | 是否可直接安装 | 典型用途 |
| --- | --- | ---: | --- |
| APK | 单个 Android 安装包，含代码、资源、签名等 | 是 | 测试、侧载、第三方分发 |
| AAB | Android App Bundle，描述应用全部内容的发布包 | 否 | 上传 Google Play 或其他支持 Bundle 的商店 |
| Split APK | 将应用按配置或功能拆分后的 APK 集合 | 需成套安装 | 商店按设备下发、动态功能 |

### 1.1 base APK、config split、feature split

* **base APK**：通常名为 `base.apk`，包含应用核心代码、Manifest 和基础资源；必须安装。
* **config split**：通常名为 `split_config.<配置>.apk`，按 ABI、屏幕密度、语言等拆分。例如 `split_config.arm64_v8a.apk`、`split_config.xxhdpi.apk`、`split_config.zh.apk`。
* **feature split**：动态功能模块对应的 APK，例如 `split_feature_payment.apk`；依赖 base APK，可按需下载或卸载。

查看设备实际安装的包集合：
```bash
adb shell pm path <包名>
```

示例输出：
```latex
package:/data/app/.../base.apk
package:/data/app/.../split_config.arm64_v8a.apk
package:/data/app/.../split_config.xxhdpi.apk
package:/data/app/.../split_config.zh.apk
package:/data/app/.../split_feature_payment.apk
```

该命令反映的是**该设备当前实际使用的 APK 集合**，比单独查看 AAB 或通用 APK 更能说明用户拿到了哪些 ABI、语言、资源和功能模块。

### 1.2 下载体积与设备实际占用

* **下载体积**：商店为当前设备提供的必要 APK/Split 的压缩后传输大小。
* **安装包体积**：下载到设备的 APK 文件总大小。
* **设备实际占用**：除 APK 外，还可能包含 ART/Dex 优化文件、Native 库提取副本、数据库、缓存和用户下载内容。

因此 Play Console 的“下载大小”不能直接等同于设置页中的“应用占用空间”。

---
## 2. ZIP 条目与 APK 包体分析

APK 本质是 ZIP 文件，可先查看条目列表：
```bash
unzip -l app.apk
```

常见条目包括：
```latex
AndroidManifest.xml
classes.dex
classes2.dex
resources.arsc
res/
assets/
lib/arm64-v8a/*.so
META-INF/
```

`unzip -l` 可看到路径、未压缩大小、时间戳等；它不能直接读出二进制 Manifest 内容、代码逻辑或验证签名有效性。

### 2.1 ZIP 条目结构

每个 ZIP 条目通常包含：

* **路径**：用于判断其属于 DEX、资源、assets、Native 库或签名元数据。
* **未压缩大小**：原始文件大小。
* **压缩后大小**：实际贡献给 APK 的大小。
* **压缩方法**：`Deflated` 为 ZIP 压缩，`Stored` 为未压缩。
* **偏移量与对齐情况**：影响某些资源或 `.so` 是否能直接映射加载。

条目结构回答的是：**APK 中实际打入了什么内容。**

### 2.2 包体总体积与分类体积

应把 ZIP 条目按类型聚合，定位体积来源：

| 分类 | 常见条目 | 主要含义 |
| --- | --- | --- |
| DEX | `classes*.dex` | Java/Kotlin 代码与依赖代码 |
| Native 库 | `lib/<abi>/*.so` | C/C++、NDK 与第三方二进制库 |
| 编译资源 | `res/`、`resources.arsc` | 图片、布局、主题、字符串等 |
| Assets | `assets/` | 模型、字典、数据库、离线网页、音视频等 |
| 元数据与签名 | `AndroidManifest.xml`、`META-INF/` | 配置、签名相关内容 |

应同时记录压缩后大小和未压缩大小：前者影响下载，后者更接近解压、映射和运行时成本。

### 2.3 最大文件

按条目的压缩后大小和未压缩大小分别排序，优先检查：

* 大模型、数据库、字典；
* 高分辨率图片；
* 音视频；
* 大型 `.so`；
* 异常增大的 `classes.dex`。

最大文件不一定要删除；应结合其是否为核心功能、是否所有用户都需要、是否可按需下载判断。

### 2.4 压缩率

压缩率可定义为：
```latex
(未压缩大小 - 压缩后大小) / 未压缩大小
```

* JSON、XML、文本通常压缩收益高。
* JPEG、WebP、MP3、MP4 等已压缩媒体通常收益很低。
* `.so` 有时有压缩收益，但需同时考虑提取与加载策略。

压缩率可用于判断资源是否错误地未压缩打包，或是否对已压缩媒体做了无收益的二次 ZIP 压缩。

### 2.5 未压缩资源

`Stored` 条目表示资源未做 ZIP 压缩。其优点是在满足对齐要求时可直接通过 `mmap` 映射读取，减少完整解压或复制；代价是下载包可能更大。

适合与否取决于用途：

* 模型、数据库、音视频和需随机读取的大文件可能合理。
* 文本、JSON、普通配置文件通常应压缩。
* `.so` 需结合 `extractNativeLibs` 和页对齐策略判断。

### 2.6 重复文件

重复可分为：

1. **内容重复**：文件哈希完全相同。
2. **语义重复**：文件略有差异，但业务只需要一份。
3. **模块重复**：多个模块或 SDK 各自打入同一资源。

不同语言、密度、夜间模式或 ABI 的文件可能是必要适配，不应仅因文件名类似就删除。

### 2.7 无用文件

无用文件常见于测试资源、样例文件、废弃功能残留、误打入的文档或源码、未使用 assets 等。

删除前必须排查动态读取：
```kotlin
assets.open("model.bin")
resources.getIdentifier(name, "drawable", packageName)
Class.forName(className)
```

动态路径、反射、插件、WebView 和第三方 SDK 都可能使静态搜索遗漏真实引用。

### 2.8 ZIP 对齐与页对齐

`zipalign` 用于调整 ZIP 条目的偏移：
```bash
zipalign -c -v 4 app.apk
```

* **常规 ZIP 对齐**：常见为 4 字节对齐。
* **页对齐**：常针对未压缩 `.so` 或可直接映射资源，页大小常见为 4 KB；新设备生态还需关注 16 KB 页兼容性。

对齐可减少加载时复制、改善映射效率，但会因填充字节略增 APK 大小。对齐必须在签名之前进行，修改已签名 APK 会使签名失效。

> [!warning] 静态包体与发布构建核心避坑
> - **对齐必须在签名之前**：对已签名 APK 执行 `zipalign` 或二次修改会直接破坏 v2/v3 签名完整性。
> - **绝不用 Debug 包评估体积与配置**：Debug 包通常关闭 R8/资源压缩且包含调试依赖，不能代表 Release 真实体积、Manifest、签名与运行行为。
> - **`-dontwarn` 不能修复缺失类**：它只隐藏构建警告，运行时依然会触发 `ClassNotFoundException` / `NoClassDefFoundError`。

### 2.9 条目增量与版本间变化

比较两个版本时应记录：

* 新增和删除的条目；
* 同路径条目的压缩后与未压缩大小变化；
* 压缩方式变化；
* 新增 ABI、语言、密度资源或动态模块；
* DEX、资源表和 Native 库的增长。

条目增量回答的是：**本次版本具体为什么变大。** 需分别比较完整发布产物和特定设备的下载包，避免把不影响目标设备的 ABI 增长误判为用户下载回归。

---
## 3. 签名、构建类型与发布包

### 3.1 APK 签名方案 v1-v4

| 方案 | 说明 |
| --- | --- |
| v1 | JAR 签名，基于 `META-INF/` 中的条目摘要，兼容旧系统 |
| v2 | 对 APK 内容整体签名，增强完整性校验，Android 7.0+ 支持 |
| v3 | 在 v2 基础上支持签名证书轮换，Android 9.0+ 支持 |
| v4 | 独立 `.idsig` 文件，主要服务 Incremental 安装，不嵌入普通 APK |

校验命令：
```bash
apksigner verify --verbose --print-certs app.apk
```

签名用于确认包未被篡改、来源可信，并确保应用升级时新旧 APK 使用兼容的签名证书。普通 APK 的 v4 校验为 `false` 通常是正常的，因为没有配套 `.idsig` 文件。

### 3.2 Debug 与 Release 差异

| 维度 | Debug | Release |
| --- | --- | --- |
| 目的 | 开发与测试 | 正式发布 |
| 签名 | 默认 Debug keystore | 正式发布证书 |
| `debuggable` | 通常为 `true` | 必须为 `false` |
| R8 与资源压缩 | 通常关闭 | 通常开启 |
| 调试依赖与日志 | 可能存在 | 应排除或收敛 |
| 包体与 DEX | 往往更大 | 通常更接近真实发布体积 |

Debug 包不能代表 Release 包的真实体积、Manifest、签名、R8 结果或运行行为。不同签名的 Debug 与 Release 包也不能互相覆盖安装。

---
## 4. DEX、MultiDex 与 R8

### 4.1 DEX 数量

APK 中的 `classes.dex`、`classes2.dex` 等为 ART 可执行字节码。DEX 数量增加通常表示应用代码和依赖规模增加，也可能增加安装、类加载、冷启动与内存成本。

### 4.2 方法数、字段数、类数

每个 DEX 都有方法、字段和类等索引。单 DEX 的方法/字段引用上限约为 65,536。

* **方法数**：方法定义和调用引用数量。
* **字段数**：成员字段与静态字段引用数量。
* **类数**：DEX 中定义的类数量。

应以 Release 产物为准，因为 R8 可能删除大量未使用代码。

### 4.3 MultiDex

当单 DEX 容纳不下全部方法或字段引用时，需要 MultiDex：
```kotlin
defaultConfig {
    multiDexEnabled = true
}
```

Android 5.0+ 原生支持多 DEX；更低版本需兼容加载逻辑。MultiDex 只是突破索引上限，不是体积或性能优化手段；根本优化仍是控制依赖并正确配置 R8。

### 4.4 依赖引入的 DEX 增量

新增 SDK 后，应比较加入前后的 Release APK/AAB：

* DEX 数量；
* 方法、字段、类数量；
* DEX 压缩后与未压缩大小；
* SDK 传递依赖；
* 因 Keep 规则或反射无法移除的代码。

不能仅看 Gradle 声明的一行依赖；SDK 可能带来网络、日志、协程、图片解码、Native 库等完整依赖闭包。

### 4.5 重复类

重复类通常会导致构建失败：
```latex
Duplicate class com.example.Util found in modules ...
```

常见原因是同一库多版本、fat AAR 内嵌依赖后又额外引入原依赖，或同时保留旧 SDK 与新 SDK。应通过 Gradle 排除、依赖替换或升级解决，不能在 APK 中手工删除类。

### 4.6 反射依赖

反射按字符串查找类或成员，R8 可能无法识别：
```kotlin
Class.forName("com.example.Plugin")
```

若没有精确 Keep 规则，R8 可能删除或重命名目标类。Keep 规则应最小化，避免：
```plain
-keep class ** { *; }
```

过宽规则会显著削弱压缩、优化和混淆效果。

### 4.7 动态类加载

`DexClassLoader`、`PathClassLoader`、`InMemoryDexClassLoader` 等可在运行时加载额外 DEX/JAR/APK，常见于插件化和热修复。

它不同于构建期 MultiDex。动态加载需要额外处理来源完整性、签名、版本兼容、ClassLoader 隔离、R8 Keep 规则和商店政策。

### 4.8 类缺失

常见异常：
```latex
ClassNotFoundException
NoClassDefFoundError
NoSuchMethodError
NoSuchFieldError
```

根因可能是依赖未打包、R8 删除反射目标、Split 未安装、动态模块缺失，或运行时依赖版本与编译时不一致。R8 的 missing class 警告应优先查明；`-dontwarn` 只能隐藏警告，不能提供真正缺失的类。

### 4.9 验证失败

ART 会校验 DEX 字节码的类型安全和调用合法性。`VerifyError`、`Verifier rejected class` 常由字节码插桩错误、类层级不一致、动态加载冲突或工具链不兼容导致。排查时应以 `logcat` 的首个 verifier 错误为准。

### 4.10 R8 压缩、优化、混淆

| 能力 | 作用 |
| --- | --- |
| 压缩 | 删除无用类、方法、字段和部分资源 |
| 优化 | 内联、合并类、删除无效分支等 |
| 混淆 | 重命名符号，减小体积并提高逆向成本 |

R8 结果需通过 Release 功能测试验证，尤其是反射、序列化、JNI、WebView Bridge、动态加载和第三方 SDK。

### 4.11 Keep 规则影响

Keep 规则决定哪些符号不可删除或不可改名。规则过宽会保留大量无用代码；规则过窄会造成线上反射、JNI 或框架初始化崩溃。应仅保留明确的类、成员、注解目标和运行时入口。

### 4.12 R8 输出文件

| 文件 | 用途 |
| --- | --- |
| `mapping.txt` | 混淆前后名称映射，用于还原崩溃堆栈 |
| `usage.txt` | 被判定无用并移除的代码 |
| `seeds.txt` | 命中 Keep 规则、被保留的符号 |
| `configuration.txt` | 最终合并后的 R8 配置 |

`mapping.txt` 必须按发布版本保存。`usage.txt` 可排查被误删代码，`seeds.txt` 可定位过宽 Keep 规则，`configuration.txt` 可确认规则来源与最终生效结果。

---
## 5. 资源分析

### 5.1 图片

图片通常位于 `res/drawable*`、`res/mipmap*` 或 `assets/`。常见优化点：

* 图片像素尺寸是否远超实际显示尺寸；
* 是否应使用 WebP、AVIF 或 Vector Drawable；
* 是否存在重复图片和错误 density 目录；
* 是否保留了不必要的透明通道；
* 是否为不同夜间模式或尺寸提供了真正不同的资源。

### 5.2 音频

音频多位于 `res/raw/` 或 `assets/`。需检查采样率、码率、声道、时长和重复格式。大音频应评估流式播放、按需下载或动态模块；WAV 往往远大于 MP3、AAC 或 OGG。

### 5.3 视频

视频通常是包内最大资源之一。应评估分辨率、帧率、码率、编码格式，以及是否必须随包预置。MP4/WebM 已经压缩，ZIP 二次压缩通常收益很低。

### 5.4 字体

字体位于 `res/font/` 或 `assets/fonts/`。应检查未使用字重、重复字体、多语种字体和图标字体。可优先使用系统字体、可变字体或按需下载字体。

### 5.5 `raw` 资源

`res/raw/` 文件可通过资源 ID 读取：
```kotlin
resources.openRawResource(R.raw.startup_sound)
```

它会参与资源系统和限定符匹配，文件名受资源命名规则限制。适合音频、视频、静态配置和数据文件。

### 5.6 `assets`

`assets/` 按路径读取：
```kotlin
assets.open("config/default.json")
```

它不生成 `R` ID，目录结构自由，适合模型、离线网页、字典和动态文件名资源。由于访问路径可能动态拼接，构建工具通常难以自动清理无用 assets。

### 5.7 `resources.arsc`

`resources.arsc` 是二进制资源表，保存资源 ID 与不同配置资源的映射。它会随字符串、多语言、密度、样式、主题、属性和 XML 资源增长。应使用 APK Analyzer、`aapt2` 等工具分析，而非把它当普通文本。

### 5.8 字符串与多语言资源

字符串通常在 `res/values/strings.xml`，多语言使用 `values-zh/`、`values-en/` 等目录。

* 默认资源必须存在，供未匹配配置回退。
* AAB 可按语言 Split 下发，通用 APK 往往包含全部语言。
* 不应把大段协议、帮助文档或离线内容无差别放入字符串资源。
* 清理语言前应确认产品支持范围与 fallback 体验。

### 5.9 density 限定符

常见目录：
```latex
drawable-mdpi/
drawable-hdpi/
drawable-xhdpi/
drawable-xxhdpi/
drawable-xxxhdpi/
drawable-nodpi/
```

系统根据设备密度选择最佳资源。`nodpi` 不参与密度缩放，适用于必须保持原始像素的特殊位图。不要在所有 density 目录复制完全相同的图片，也不要把高分辨率图片随意放入无限定符目录。

### 5.10 屏幕尺寸限定符

例如：
```latex
layout-sw600dp/
layout-sw720dp/
values-sw600dp/
```

`sw<N>dp` 表示最小可用宽度，适合平板、折叠屏和大屏。应优先采用自适应布局，仅在布局或视觉确有差异时增加尺寸限定资源。

### 5.11 夜间模式限定符

例如：
```latex
values-night/
drawable-night/
```

系统在深色模式下选择 `-night` 资源。优先通过主题属性、颜色状态和矢量图着色适配，避免整套位图重复；同时确保深色模式下文字、图标和背景对比度足够。

### 5.12 资源重复、无用资源与大资源

* **资源重复**：需区分内容重复与为语言、密度、夜间模式、尺寸适配而存在的合理差异。
* **无用资源**：可能来自废弃页面、未清理 assets、SDK 默认资源或构建配置；动态资源访问会使自动清理不可靠。
* **大资源**：模型、字体、音视频、高分辨率图片和离线数据应同时分析下载成本、未压缩大小、首次使用时机和用户覆盖范围。

### 5.13 资源加载失败与资源适配缺失

常见问题包括：
```latex
Resources$NotFoundException
FileNotFoundException
```

根因可能是资源 ID 失效、动态名称错误、feature split 未安装、assets 大小写不一致、R8/资源压缩误删、构建变体覆盖、限定资源缺少默认回退等。

资源适配还应覆盖语言、地区、密度、窗口宽度、深色模式、方向、字体缩放和显示大小。不能用固定像素尺寸代替 `dp` 和 `sp`。

---
## 6. Native 库与 ABI

### 6.1 ABI 覆盖范围

| ABI | 架构 | 位数 |
| --- | --- | ---: |
| `arm64-v8a` | ARM | 64 位 |
| `armeabi-v7a` | ARM | 32 位 |
| `x86_64` | x86 | 64 位 |
| `x86` | x86 | 32 位 |

ABI 覆盖越广，兼容设备越多；完整 APK 的 Native 库体积也会随 ABI 数量累加。

### 6.2 设备 ABI 与应用 ABI

查看设备支持的 ABI：
```bash
adb shell getprop ro.product.cpu.abilist
adb shell getprop ro.product.cpu.abilist64
adb shell getprop ro.product.cpu.abilist32
```

应用 ABI 由 APK 中的 `lib/<abi>/` 决定。系统从设备 ABI 与应用 ABI 的交集中选择适配版本。只包含 `arm64-v8a` 的应用无法安装到仅支持 32 位 ARM 的设备。

### 6.3 `.so` 大小与重复 ABI 包体

`.so` 的大小应分别看单 ABI、所有 ABI 汇总、压缩后大小和未压缩大小。不同 ABI 下的同名 `.so` 是不同机器码，不是可直接删除的重复文件。

优化方向包括：

* AAB 按 ABI 拆分分发；
* 限制不需要的 ABI；
* 剥离发布符号；
* 关闭不需要的 Native 功能；
* 评估第三方 SDK 的 Native 依赖。

### 6.4 ELF 位数与架构

检查 `.so`：
```bash
readelf -h libnative.so
```

应确认目录名与 ELF 一致，例如 `lib/arm64-v8a/` 下应为 `ELF64`、`AArch64`。目录与实际架构不一致会导致安装或加载失败。

### 6.5 Native 库压缩与提取策略

`.so` 可压缩打包，也可未压缩且对齐打包：

| 策略 | 优点 | 代价 |
| --- | --- | --- |
| 压缩 `.so` | 下载包可能更小 | 常需提取后再加载 |
| 未压缩且对齐 | 可直接映射加载，减少提取副本 | 下载包通常更大 |

Gradle 可影响打包策略：
```kotlin
android {
    packaging {
        jniLibs {
            useLegacyPackaging = false
        }
    }
}
```

应以最终 APK 的压缩与对齐状态验证，不要只看源配置。

### 6.6 `extractNativeLibs`

Manifest 属性：
```xml
<application android:extractNativeLibs="false" />
```

* `true`：安装时提取 `.so`。
* `false`：尽量直接从 APK 加载，通常要求 `.so` 未压缩且正确对齐。

现代 Android Gradle Plugin 常能自动处理相关配置，不应在不了解最终产物的情况下强行修改此属性。

### 6.7 Native 库加载路径与 `System.loadLibrary`

常见加载方式：
```kotlin
System.loadLibrary("speech")
```

它会按当前 ABI 查找 `libspeech.so`。参数不应带 `lib` 前缀或 `.so` 后缀。
```kotlin
System.load("/绝对路径/libspeech.so")
```

`System.load` 需要真实绝对路径，常用于应用私有目录或插件目录。可通过 `applicationInfo.nativeLibraryDir` 查看应用 Native 库目录；不提取库时不应假设每个库都以普通文件形式存在。

### 6.8 `dlopen` 失败、链接库缺失与 `UnsatisfiedLinkError`

Native 层可能报：
```latex
dlopen failed: library "libdependency.so" not found
dlopen failed: cannot locate symbol "xxx"
```

查看 ELF 依赖：
```bash
readelf -d libnative.so
```

关注 `NEEDED` 项，确保每个非系统依赖库均按对应 ABI 打包。Java/Kotlin 层通常表现为：
```latex
UnsatisfiedLinkError
```

若错误为 `No implementation found for ...`，还应检查 JNI 方法名、`RegisterNatives` 签名、混淆规则以及 `.so` 是否已成功加载。

### 6.9 Native Crash

Native 崩溃常见信号：
```latex
SIGSEGV
SIGABRT
SIGBUS
SIGILL
```

根因包括空指针、越界、Use-After-Free、线程竞争、JNI 生命周期错误、ABI/指令集不兼容或库版本不一致。发布时必须保存与版本对应的未剥离符号文件，才能对 tombstone 或 Native 堆栈进行符号化。

### 6.10 32 位与 64 位兼容性

常见覆盖组合：
```latex
arm64-v8a
armeabi-v7a
```

同一进程不能混用 32 位和 64 位 `.so`。若应用含 Native 代码，需同时评估 64 位发布要求、目标设备范围及每个 ABI 是否具备完整依赖集合。`armeabi` 已废弃。

---
## 7. SDK 版本、Manifest 与系统兼容性

### 7.1 `minSdk`、`targetSdk`、`compileSdk`
```kotlin
defaultConfig {
    minSdk = 23
    targetSdk = 35
}

android {
    compileSdk = 35
}
```

| 配置 | 作用 |
| --- | --- |
| `minSdk` | 最低可安装 Android 版本 |
| `targetSdk` | 已适配的目标版本，决定新系统行为限制是否生效 |
| `compileSdk` | 编译时可引用的 Android API 范围 |

一般应满足：
```latex
minSdk <= targetSdk <= compileSdk
```

升级 `targetSdk` 不只是改数字，需完成权限、存储、后台任务、组件安全和界面行为等适配。

### 7.2 权限声明与运行时权限兼容性

Manifest 声明示例：
```xml
<uses-permission android:name="android.permission.CAMERA" />
```

危险权限在 Android 6.0+ 还需运行时请求。必须处理授权、拒绝和永久拒绝，并提供明确失败反馈或功能降级。

典型版本差异包括 Android 13+ 通知权限、媒体分类权限，Android 12+ 蓝牙权限，定位前后台分级授权等。优先采用 Photo Picker 等系统能力，以减少不必要权限。

### 7.3 四大组件

| 组件 | 用途 |
| --- | --- |
| `Activity` | 页面与交互入口 |
| `Service` | 后台任务、播放、同步、设备连接等 |
| `BroadcastReceiver` | 接收系统或应用广播 |
| `ContentProvider` | 跨进程或对外提供数据 |

每个组件都应检查是否确有必要、是否对外暴露、是否需要权限保护，以及是否适配后台执行限制。

### 7.4 `exported`
```xml
<activity
    android:name=".MainActivity"
    android:exported="true" />
```

`true` 表示允许其他应用访问，`false` 表示仅应用内部使用。Android 12+ 中，带 `intent-filter` 的组件必须显式声明该属性。

安全原则：内部组件默认不导出；必须导出的组件应校验 Intent 参数、调用方身份和权限。

### 7.5 `debuggable`

Release 必须保持：
```xml
<application android:debuggable="false" />
```

通常由 Build Type 控制。开放调试能力会增加被调试、分析和篡改的风险。

### 7.6 `usesCleartextTraffic` 与 Network Security Config
```xml
<application android:usesCleartextTraffic="false" />
```

正式环境应默认禁止 HTTP 明文流量。若局域网设备或开发环境确需明文，应通过 Network Security Config 仅针对明确域名或环境放行，而不是全局开启。
```xml
<network-security-config>
    <base-config cleartextTrafficPermitted="false" />
</network-security-config>

```

还可借此配置系统/自定义 CA 信任范围和 Debug 证书信任策略。Release 不应无边界信任用户证书。

### 7.7 `uses-feature` 与设备能力限制
```xml
<uses-feature
    android:name="android.hardware.camera"
    android:required="false" />
```

`required="true"` 会过滤不具备该能力的设备；只有当应用无法在缺少该能力的设备上工作时才应设为必需。设备覆盖范围还受 `minSdk`、ABI、屏幕能力、商店规则和企业管理策略影响。

### 7.8 屏幕适配声明

Manifest 可包含 `supports-screens`、`resizeableActivity` 等声明，但更重要的是使用 `dp`、`sp`、自适应布局和窗口尺寸设计，适配平板、折叠屏、分屏、字体缩放和边到边显示。

### 7.9 安装来源限制

普通应用不能仅依靠 Manifest 强制“只能从指定商店安装”。安装来源受用户未知来源授权、企业 MDM、OEM 政策、商店分发规则和签名升级规则共同影响。

安装器包名信息不应作为可信安全边界。需要官方渠道验证时，应结合签名证书、服务端授权、企业受控分发或 Play Integrity 等机制。

### 7.10 Android 版本行为变更适配

升级 `targetSdk` 时需系统检查：

* 权限与隐私；
* Scoped Storage、媒体访问和 Photo Picker；
* 后台 Service、前台服务类型、后台启动 Activity；
* 通知权限；
* `exported`、PendingIntent 可变性与包可见性；
* 明文流量与 TLS；
* 大屏、窗口化、边到边显示；
* Native 64 位和页大小兼容性；
* 商店 targetSdk 截止与隐私政策要求。

---
## 8. Gradle 依赖与构建变体

### 8.1 Gradle 依赖树

查看 Release 运行时依赖：
```bash
./gradlew :app:dependencies --configuration releaseRuntimeClasspath
```

查看特定依赖来自哪里：
```bash
./gradlew :app:dependencyInsight \
  --dependency okhttp \
  --configuration releaseRuntimeClasspath
```

依赖树可显示直接依赖、传递依赖、版本冲突及最终版本选择。

### 8.2 直接依赖与传递依赖

直接依赖示例：
```kotlin
dependencies {
    implementation("androidx.core:core-ktx:1.15.0")
}
```

它可能继续带来网络、协程、注解、图片解码、资源或 Native 库等传递依赖。评估 SDK 成本时必须看完整依赖闭包和最终 Release 包，而不是只看一条 Gradle 声明。

### 8.3 依赖作用域

| 配置 | 是否打入正式 APK | 说明 |
| --- | ---: | --- |
| `implementation` | 是 | 当前模块运行需要 |
| `api` | 是 | 同时暴露给调用模块 |
| `compileOnly` | 否 | 仅编译期需要 |
| `runtimeOnly` | 是 | 仅运行时需要 |
| `debugImplementation` | 否 | 仅 Debug 使用 |
| `releaseImplementation` | 是 | 仅 Release 使用 |
| `testImplementation` | 否 | 单元测试使用 |

### 8.4 重复依赖与无用依赖

同一依赖多版本请求通常由 Gradle 解析为一个最终版本，但可能造成兼容问题。不同 fat AAR 内嵌相同类则可能导致 Duplicate class 构建失败。

无用依赖可能来自历史功能、错误作用域、功能重叠库或仅为测试而引入的 SDK。删除前需验证反射、注解生成、动态加载和运行时配置没有使用它。

### 8.5 AAR 与 JAR 体积

| 类型 | 常见内容 | 主要影响 |
| --- | --- | --- |
| AAR | Manifest、`classes.jar`、`res/`、assets、`jni/`、consumer R8 规则 | 代码、资源、Native 库、Manifest 配置 |
| JAR | `.class`、`META-INF/` | DEX 体积、方法数、类数和重复类 |

AAR 很小不代表最终成本低，因为它可能继续引入大型传递依赖；JAR 也可能因 fat JAR 而携带额外内容。

### 8.6 Kotlin、Compose 与第三方 SDK 增量

* **Kotlin**：关注标准库、协程、序列化和相对较重的 `kotlin-reflect`。
* **Compose**：关注 Runtime、UI、Foundation、Material、动画、导航及编译器生成代码；应以 Release APK 为准。
* **第三方 SDK**：除代码外，还可能带来 Native 库、资源、自动初始化器、权限、组件、Keep 规则、网络和日志依赖。

接入或升级 SDK 后，应比较 Release 包的体积、DEX 指标、Native 库、Manifest、启动耗时及权限变化。

### 8.7 依赖携带的资源、Native 库与 Manifest

AAR 的 `res/`、assets、`jni/` 和 Manifest 会在构建中合并到应用：

* 资源可能增加图片、字体、字符串、主题和 `resources.arsc`。
* Native 库可能增加 ABI 体积、加载依赖和 64 位兼容风险。
* Manifest 可能新增权限、组件、Provider、`meta-data`、`uses-feature` 或启动初始化器。

应检查 Manifest 合并报告，例如：
```latex
app/build/outputs/logs/manifest-merger-<variant>-report.txt
```

必要时使用 `tools:node`、`tools:remove` 或 `tools:replace` 精确处理合并结果，并先理解原依赖的声明目的。

### 8.8 构建变体差异

Build Type 与 Product Flavor 可形成：
```latex
debug
release
demoDebug
demoRelease
chinaRelease
globalRelease
```

不同变体可能具有不同包名、签名、接口地址、资源、依赖、ABI、Manifest 占位符、R8 配置和动态模块。因此必须分析实际发布的目标变体。

### 8.9 Debug 与 Release 包差异

Release 通常启用 R8、资源压缩、正式签名和生产网络配置；Debug 可能含调试工具、额外日志、测试服务器和 Debug 签名。发布体积、权限、组件和安全策略必须以 Release APK/AAB 验证，不应以 Debug 包替代。

---
## 9. 发布前检查清单

1. 确认 AAB/APK、base/config/feature split 与目标设备实际安装集合。
2. 比较本版本与基线版本的 ZIP 条目、分类体积和最大增量。
3. 分析 DEX 数、方法/字段/类数、R8 输出和 Keep 规则。
4. 检查图片、音视频、字体、assets、多语言、密度、大屏和夜间模式资源。
5. 确认 Native ABI 覆盖、ELF 架构、依赖库、加载路径和符号文件。
6. 审核最终 Manifest、权限、`exported`、明文流量、组件和设备过滤条件。
7. 审核 Release 依赖树、Manifest 合并报告、AAR/JAR/Native 资源增量。
8. 在目标 Android 版本、目标 ABI、目标语言、深色模式和大屏设备上安装并验证核心功能。

---
## 10. AAB 动态交付与模块状态

### 10.1 AAB 模块结构

AAB 由基础模块、动态功能模块和资源包模块组成：
```latex
app.aab
├── base/
├── feature_payment/
├── feature_offline_map/
└── asset_pack_models/
```

应用商店会依据设备 ABI、语言、屏幕密度和模块交付规则生成对应的 APK/Split APK 集合。

### 10.2 base Module

base 是应用必须安装的模块，通常包含启动 Activity、主 Manifest、核心代码、基础资源和公共 API。其他模块可以依赖 base；base 不应依赖动态功能模块。

### 10.3 install-time、on-demand 与 conditional Module

| 模块类型 | 交付时机 | 适用场景 |
| --- | --- | --- |
| install-time | 与 base 一起安装 | 首次使用必需，但希望保持工程模块独立的能力 |
| on-demand | 用户使用功能时请求安装 | 离线地图、高级能力、大型模型等低使用率功能 |
| conditional | 满足设备条件时随安装交付 | NFC、特定 Android 版本或特定硬件能力功能 |

install-time 模块不会减少首次下载的功能内容；on-demand 模块可降低首次安装体积，但必须处理下载、失败、取消和不可用状态；conditional 模块由商店根据设备条件决定是否下发。

### 10.4 Dynamic Feature 安装状态

通过 Play Feature Delivery 的 `SplitInstallManager` 可获取安装会话状态：

| 状态 | 含义 |
| --- | --- |
| `PENDING` | 请求已提交，等待处理 |
| `REQUIRES_USER_CONFIRMATION` | 需要用户确认下载 |
| `DOWNLOADING` | 正在下载 |
| `DOWNLOADED` | 下载完成，等待安装 |
| `INSTALLING` | 正在安装 Split |
| `INSTALLED` | 模块可用 |
| `CANCELING` / `CANCELED` | 正在取消或已取消 |
| `FAILED` | 下载或安装失败 |

只有模块进入 `INSTALLED` 后，才可安全访问其中的代码、资源或 Native 库。

### 10.5 Asset Pack 安装状态

Asset Pack 由 Play Asset Delivery 管理，只应包含非代码资源，如游戏素材、地图、AI 模型、音视频或离线数据。其交付方式为 install-time、fast-follow、on-demand。

常见状态包括 `PENDING`、`DOWNLOADING`、`TRANSFERRING`、`COMPLETED`、`FAILED`、`CANCELED`、`WAITING_FOR_WIFI` 和 `REQUIRES_USER_CONFIRMATION`。Asset Pack 不能承载 Android 组件或可执行代码。

### 10.6 已安装 Split 与 Split 路径

查看设备实际安装包：
```bash
adb shell pm path <包名>
```

示例：
```latex
package:/data/app/.../base.apk
package:/data/app/.../split_config.arm64_v8a.apk
package:/data/app/.../split_config.xxhdpi.apk
package:/data/app/.../split_feature_payment.apk
```

* `base.apk` 为基础模块；
* `split_config.*.apk` 为 ABI、语言、密度等配置 Split；
* `split_feature_*` 为已安装动态功能模块。

路径结构会随系统和安装变化，不应硬编码 `/data/app` 路径。应用应通过资源系统、模块 API 或 Play Asset Delivery API 访问内容。

### 10.7 模块缺失与模块加载失败

模块缺失常见表现：
```latex
ClassNotFoundException
NoClassDefFoundError
Resources$NotFoundException
UnsatisfiedLinkError
```

常见原因包括 on-demand 模块未安装、请求后未等待 `INSTALLED`、模块名错误、设备或渠道不支持、模块被卸载、侧载 APK 集合不完整等。

模块已安装但仍加载失败时，还应排查依赖方向、R8 混淆、模块入口、ABI 缺失、Native 库依赖、多进程和 SplitCompat 兼容性。base 不应直接硬引用按需模块类；应在模块确认安装后通过明确入口、路由或反射调用。

### 10.8 动态模块安装失败

常见原因包括网络中断、设备空间不足、模块在当前地区/轨道/设备不可用、用户未拥有商店版本、安装会话冲突、用户取消或商店服务异常。

失败时应记录模块名、会话 ID、状态、错误码、应用版本、设备 ABI 与首个异常原因；界面应提供重试、连接 Wi-Fi、清理空间或返回上一步等明确操作。

### 10.9 动态交付后的空间增量

模块体积应区分：

| 指标 | 含义 |
| --- | --- |
| 下载增量 | 当前设备下载的压缩后 Split/Asset Pack 大小 |
| 安装增量 | APK、Native 库和 ART 产物增加的空间 |
| 运行时增量 | 模型解压、缓存、数据库和临时文件增长 |
| 可回收空间 | 可卸载模块或可清理资源包释放的空间 |

动态模块安装后，可能同时增加 feature APK、配置 Split、Native 库、ART 优化产物和业务缓存。下载大小不等于最终设备空间增量。不再需要的 on-demand 模块可延迟卸载，但再次使用需重新下载。

---
## 11. 安装与升级

### 11.1 首次安装耗时

首次安装通常包含：
```latex
传输 APK/Split
→ 解析 Manifest
→ 签名、ABI 与 SDK 校验
→ 写入安装目录
→ Native 库处理
→ 创建数据目录
→ DEX 优化
→ 完成安装
```

耗时受包体、Split 数量、设备存储性能、CPU、签名校验、Native 库策略和 DEX 优化策略影响。应分别统计下载耗时和系统安装耗时。

### 11.2 分包安装耗时

Split APK 必须与对应 base APK 在同一安装会话中提交。Split 越多，解析、校验和写入成本越高；但用户通常只下载所需 ABI、语言、密度资源，可降低网络传输体积。

侧载 Split APK 时，缺少 base 或必需配置 Split 会导致安装失败；不应将同一应用的 Split 逐个独立安装。

### 11.3 常见安装失败码

| 失败码/现象 | 常见原因 |
| --- | --- |
| `INSTALL_FAILED_INSUFFICIENT_STORAGE` | 存储空间不足 |
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | 覆盖安装签名不一致 |
| `INSTALL_FAILED_NO_MATCHING_ABIS` | Native ABI 不匹配 |
| `INSTALL_FAILED_OLDER_SDK` | 设备版本低于 `minSdk` |
| `INSTALL_PARSE_FAILED_*` | APK 结构、Manifest、签名或压缩包异常 |
| `INSTALL_FAILED_VERSION_DOWNGRADE` | `versionCode` 低于已安装版本 |
| `INSTALL_FAILED_MISSING_SPLIT` | 缺少必需的 Split |
| `INSTALL_FAILED_USER_RESTRICTED` | 用户、企业策略或系统限制安装 |

排查时应保留完整 Package Installer、`adb install` 或商店错误信息，不应只记录“安装失败”。

### 11.4 空间不足

安装和升级除最终 APK 外，还可能需要临时下载文件、新旧包短暂共存、Native 库提取、DEX 优化产物和数据迁移副本。因此剩余空间略大于 APK 下载大小并不保证可安装，应按峰值空间评估。

### 11.5 签名校验失败

签名失败可能源于 APK 未签名、签名损坏、包内容被修改、签名方案不兼容、覆盖升级证书不同，或多个 Split 签名不一致。
```bash
apksigner verify --verbose --print-certs app.apk
```

覆盖升级必须使用相同证书，或采用系统支持的合法证书轮换链路。

### 11.6 ABI、SDK 与包损坏

若应用含 Native 库，系统需从应用 ABI 中找到与设备 ABI 匹配的 `.so`；否则会出现 `INSTALL_FAILED_NO_MATCHING_ABIS`。纯 Java/Kotlin 应用通常无 ABI 安装限制。

当设备 API Level 小于 `minSdk` 时，会出现 `INSTALL_FAILED_OLDER_SDK`。`targetSdk` 影响系统行为，不决定低版本设备能否安装；`compileSdk` 仅影响编译期。

包损坏通常表现为 `INSTALL_PARSE_FAILED_*`，可能由下载不完整、APK 被错误重压缩/重签、ZIP 结构损坏、Manifest 或资源表无效、Split 集合不完整造成。可使用 `apksigner verify`、`zipalign -c`、`unzip -t` 检查。

### 11.7 安装来源限制与实际安装路径

普通应用不能通过 Manifest 强制要求仅从某商店安装。未知来源授权、企业 MDM、OEM 政策、商店规则和包签名共同影响安装。安装器包名只能作为风险或统计信号，不能作为唯一安全边界。

安装后应使用 `adb shell pm path <包名>` 查看真实的 base 与 Split APK 集合。

### 11.8 覆盖升级

覆盖升级需满足：

* 包名相同；
* 签名相同或签名轮换链兼容；
* `versionCode` 不低于已安装版本；
* 必需 base/config/feature Split 完整且版本一致；
* ABI 和 `minSdk` 仍满足设备条件。

正常覆盖升级会保留 SharedPreferences、DataStore、数据库、文件和用户登录状态，除非应用主动清理。

### 11.9 增量升级与降级安装

商店的增量更新通常是网络传输层面的差分下载；设备最终仍需校验并安装完整的新 APK/Split 集合。因此网络下载量小于新包总大小，不代表升级没有磁盘和 dexopt 成本。

低 `versionCode` 覆盖高版本默认会失败：
```latex
INSTALL_FAILED_VERSION_DOWNGRADE
```

开发阶段可使用允许降级的安装参数，但生产环境不应依赖它。降级的主要风险是高版本已迁移的数据无法被旧代码读取。

### 11.10 升级耗时、首次启动与 DEX 优化

升级耗时包含传输、签名与版本校验、APK/Split 替换、DEX 优化和数据迁移。升级后的首次启动还可能进行应用初始化、数据库 Schema 迁移、缓存重建、模型版本检查与 Profile 相关处理。

性能测试至少应覆盖全新安装首次启动、第二次冷启动、覆盖升级后首次启动以及系统空闲优化后的冷启动。

### 11.11 数据迁移与数据库迁移

数据迁移涉及 SharedPreferences、DataStore、文件、序列化协议、缓存、草稿、离线内容和模型数据。迁移应可恢复、可重复或幂等，失败时应明确记录和提示，避免静默丢失数据。

数据库迁移应：

* 定义完整 Schema 版本路径；
* 覆盖真实历史版本，而不只测上一版；
* 使用事务、分批处理和必要备份；
* 防止半完成状态；
* 验证迁移后的 Schema 与关键数据。

Room 等框架应提供迁移测试。

### 11.12 升级后空间增量

升级后空间可能增加新 APK/Split、Native 库、OAT/VDEX、数据库迁移临时副本、缓存重建内容、模型和 Asset Pack。峰值空间通常大于最终占用，尤其要测试大模型、动态模块和大数据库升级。

### 11.13 签名变更与 `versionCode` 冲突

普通应用不能以不同签名证书替换已安装应用。Google Play App Signing 中，上传密钥用于提交 AAB，应用签名密钥才是设备最终 APK 的签名身份；更换上传密钥不等于更换应用签名证书。

`versionCode` 是系统和商店用于判断版本先后的整数，`versionName` 仅展示。正式发布的新构建应使用更高且未复用的 `versionCode`；不同 ABI、配置 Split 和动态模块必须与 base 保持一致版本体系。

### 11.14 回滚兼容性

回滚不仅是 APK 回退，更重要的是数据和协议回退。应验证旧版本能否读取新版本迁移后的数据库、新旧 API 与远程配置是否兼容、动态模块与 Native 库能否回退，以及回滚时数据应恢复、保留还是清除。

不能把系统回滚能力当作数据兼容策略。高风险迁移应提前设计向后兼容、服务器开关、备份恢复或安全清理策略。

---
## 12. ART、DEX 优化与 Profile

### 12.1 dexopt 状态

`dexopt` 是系统对 DEX 执行验证、优化、编译或生成辅助产物的统称。它可能发生在首次安装、覆盖升级、首次启动、设备空闲充电、系统 OTA 或 ART 更新后。

状态和实际产物受 Android 版本、ROM、存储、电量、温度和编译策略影响。量产设备对部分 ART 信息访问受限，诊断时可结合 Package Manager、ART、`installd`、`dex2oat` 日志。

### 12.2 Compiler Filter

| Filter | 大致行为 |
| --- | --- |
| `verify` | 校验 DEX，不做明显 AOT 编译 |
| `quicken` | 做轻量优化，减少部分解析开销 |
| `space` / `space-profile` | 偏向节省磁盘；profile 版本重点编译热点代码 |
| `speed` / `speed-profile` | 偏向运行性能；profile 版本按热点编译 |
| `everything` / `everything-profile` | 更激进编译，安装与空间成本更高 |
| `run-from-apk` | 尽量直接使用 APK 内 DEX，减少独立产物 |
| `run-from-apk-fallback` | 优先从 APK 运行，条件不满足时回退 |

实际 Filter 由系统 dexopt reason、Profile、设备状态和系统配置决定，不应假设应用可强制指定。

### 12.3 run-from-apk

`run-from-apk` 尽量直接使用 APK 内 DEX，减少 OAT/ODEX 等独立产物。优点是安装和存储成本低；代价是首次执行、解释/JIT 预热成本可能更高，运行性能更依赖后续 Profile 优化和系统策略。

### 12.4 OAT、VDEX 与 ART 编译产物

| 产物 | 主要作用 |
| --- | --- |
| OAT/ODEX | AOT 编译机器码和相关元数据 |
| VDEX | 已验证 DEX、校验依赖与版本相关辅助信息 |
| ART 映像/辅助文件 | 运行时加载与优化所需的其他数据 |
| Profile | 热点类和方法信息 |

常见路径可能包括 `/data/app/.../oat/<isa>/` 或 `/data/dalvik-cache/`，但实际路径、文件名和可见性随 Android 版本和 ROM 变化。设备占用分析不能只统计 APK/Split，还应考虑这些产物。

### 12.5 Baseline Profile

Baseline Profile 描述启动和热点路径中的类、方法，通常由 Macrobenchmark 等方式生成，并随 Release 包打入：
```latex
assets/dexopt/baseline.prof
assets/dexopt/baseline.profm
```

它可降低首次启动和早期使用成本，使新装或升级用户不必完全等待运行时 Profile 积累。代码、R8 配置或启动路径大幅变化后，应重新生成并验证 Profile。

### 12.6 Cloud Profile

Cloud Profile 通常是商店或平台基于大量匿名设备热点数据提供的优化信息。它依赖分发渠道和设备条件，覆盖与下发时机不可由应用控制。它可补充 Baseline Profile，但不能替代可控的 Baseline Profile；也不等同于应用数据云备份。

### 12.7 Profile 安装与可见状态

需要区分：

1. Baseline Profile 是否已打入 APK；
2. ProfileInstaller 或平台是否成功写入 Profile；
3. ART 是否已依据 Profile 执行编译；
4. OAT/VDEX 是否生成并投入使用。

Profile 安装成功不代表热点方法立即完成 AOT 编译。Profile 是二进制数据，量产设备上常无法直接读取；可通过 APK 条目、ProfileInstaller 诊断、启动性能、系统日志和受限的 ART 工具间接确认。

### 12.8 升级后重新编译线索

DEX 或 Split 变化、APK 校验和变化、Baseline Profile 更新、系统 OTA、ART 模块更新、ABI 环境变化、旧 OAT/VDEX 不匹配都可能触发重新验证或重新编译。

线索包括升级后首次启动变慢、安装或后台优化时间增加、`dex2oat`/`dexopt`/`installd` 日志、OAT/VDEX 文件变化等。校验和不匹配通常意味着系统安全地废弃旧产物并重建，不必然是异常。

### 12.9 首次安装与首次启动的编译成本

| 阶段 | 可能成本 |
| --- | --- |
| 安装 | APK 解析、签名与 DEX 校验、Native 库处理、部分 AOT 编译 |
| 首次启动 | 类加载、DEX 验证、解释/JIT 执行、应用初始化、Profile 写入 |
| 后台 | 基于 Profile 的优化和编译产物更新 |
| 后续启动 | 已编译热点代码、缓存和 Profile 收益 |

不同设备会把成本分配在安装、首次运行或后台空闲阶段。测试应覆盖全新安装、升级和优化完成后的多种启动场景。

### 12.10 ART 编译失败线索

常见日志：
```latex
dex2oat failed
dexopt failed
Could not create oat file
Failed to open vdex
OAT checksum mismatch
No space left on device
Permission denied
```

根因可能是空间不足、APK/DEX 损坏、校验和不匹配、ABI/ISA 不支持、内存不足、权限/SELinux 问题、模块或 Profile 不完整、ART/系统兼容问题。

ART 编译失败后系统可能退回解释执行或 JIT，因此应用仍能运行但冷启动和热点性能下降。诊断应记录设备型号、系统/ART 版本、应用版本、安装方式、首个错误日志和可用空间。

---
## 13. 设备与运行环境信息

### 13.1 Android 版本、API Level 与 ROM

| 项目 | 含义 | 常用信息 |
| --- | --- | --- |
| Android 版本 | 面向用户的系统版本 | `Build.VERSION.RELEASE` |
| API Level | 应用兼容逻辑使用的整数版本 | `Build.VERSION.SDK_INT` |
| ROM 信息 | 厂商定制系统诊断信息 | `Build.DISPLAY`、`Build.FINGERPRINT`、`Build.VERSION.INCREMENTAL` |

兼容逻辑必须使用 `SDK_INT`，不应解析 `RELEASE` 字符串。ROM 字段没有统一标准，适合诊断和统计，不适合安全或核心业务决策。

### 13.2 品牌、型号、CPU 架构与 ABI
```kotlin
Build.MANUFACTURER
Build.BRAND
Build.MODEL
Build.DEVICE
Build.SUPPORTED_ABIS
```

品牌和型号适合定位特定设备问题，不应替代能力检测。CPU 架构描述指令集，ABI 描述 Android Native 二进制兼容规范；应用实际 ABI 仍由所安装 APK/Split 内的 `lib/<abi>/` 决定。

### 13.3 CPU 核心数、RAM 与存储

`Runtime.getRuntime().availableProcessors()` 表示当前进程可用处理器数，不等于硬件物理核心数，适合限制并行度。

RAM 可通过 `ActivityManager.MemoryInfo` 获取总内存、可用内存和低内存状态；内存是动态信息，应用应在 `onTrimMemory()` 等回调中释放可重建缓存。

存储应区分总容量、当前可用空间、应用占用和外部存储空间。模型下载、安装升级、DEX 优化和数据库迁移均应按峰值空间设计。

### 13.4 屏幕分辨率、密度、尺寸与方向

* **分辨率**：物理像素数，适合诊断图片和渲染压力，不应用于固定布局。
* **密度**：决定 dp 到 px 的换算；应使用 `dp`、`sp` 和 density 限定资源。
* **屏幕/窗口尺寸**：应优先采用当前窗口宽高与 `smallestScreenWidthDp`，而非不可靠的物理英寸。
* **横竖屏**：可由 `Configuration.orientation` 判断，但多窗口和折叠屏下应以窗口尺寸为准。

### 13.5 字体缩放、显示缩放与夜间模式

`fontScale` 反映系统文字大小。文字必须使用 `sp`，并在大字体下保证不截断、可滚动、关键操作可达。

显示缩放会改变整体逻辑密度，影响所有控件、布局和可视区域；需与大字体组合测试。

夜间模式由 `uiMode` 控制，系统会选择 `values-night/`、`drawable-night/` 等资源。应验证文字对比度、图标、图片、主题属性、WebView 和第三方 SDK 的深色模式表现。

### 13.6 系统语言与时区

系统语言应读取 `LocaleList` 或 `Configuration.locales`，支持多语言优先级、长文本、RTL、日期、数字、货币和字体覆盖。

时区可通过 `TimeZone.getDefault()` 获取。接口传输和数据存储应优先使用 UTC 时间戳或带时区 ISO-8601，仅在展示和本地规则计算时转为设备时区。时区会变化，不应长期缓存。

### 13.7 网络、电池、充电与热状态

网络状态应区分是否存在活动网络、是否具备 Internet、是否计费、是否漫游和是否受数据节省限制。连接 Wi-Fi 不等于可访问互联网，所有请求仍需处理 DNS、TLS、超时与断网。

电量和充电状态适合用于延迟非关键高耗电任务；应优先使用 WorkManager、JobScheduler 表达充电、网络等约束。

`PowerManager.getCurrentThermalStatus()` 可提供热状态。高温时应降级 AI 推理、视频处理、图像处理、并发与后台任务，并在温度恢复后逐步恢复能力。

### 13.8 省电、后台与电池优化限制

| 状态 | 常用检查 | 影响 |
| --- | --- | --- |
| 省电模式 | `isPowerSaveMode` | 后台网络、CPU、定位、任务调度受限 |
| 后台限制 | `isBackgroundRestricted` | 后台工作、网络和启动行为受限 |
| 电池优化忽略状态 | `isIgnoringBatteryOptimizations` | Doze 下的后台执行行为变化 |

普通应用应优先使用 WorkManager、JobScheduler、推送和合理重试，不应为普通同步、日志上传或广告统计要求用户关闭系统电池优化。

---
## 14. 低端设备与兼容性

### 14.1 小内存设备

小内存设备容易发生 OOM、后台进程被杀、大图或模型加载失败、页面状态丢失和数据库/列表卡顿。

应使用按显示尺寸解码图片、分页与流式加载、缓存上限、分批处理和 `onTrimMemory()` 清理；页面状态应保存至 `SavedStateHandle` 或持久化层，不能假设进程始终存活。

### 14.2 低存储设备

低存储会导致安装、升级、Native 库提取、DEX 优化、模型下载、日志写入和数据库迁移失败。

应控制包体和缓存，下载前检查可用与峰值空间，提供清理入口，并在空间不足时显式提示用户，而不能静默失败。

### 14.3 32 位设备与低性能 CPU

仅包含 `arm64-v8a` 的应用不能安装到仅支持 32 位 ABI 的设备。32 位进程地址空间较小，对大模型、大位图和 Native 缓冲区更敏感。

低性能 CPU 上应避免主线程 I/O、解析、加密、迁移和模型初始化；控制线程池、延迟非关键 SDK、分片处理大任务，并在真实低端设备上验证冷启动、首帧、滚动和关键操作。

### 14.4 旧 Android 与弱 GPU

旧版本需使用 `SDK_INT` 做 API 兼容，检查权限、存储、后台任务、WebView、TLS、媒体与第三方 SDK 支持范围。

弱 GPU 或驱动兼容性差时，复杂动画、实时模糊、阴影、透明叠加、路径裁剪、视频特效和大面积重绘可能掉帧。应减少过度绘制，为重型特效提供可控降级。

### 14.5 低分辨率与高密度屏幕

低分辨率屏幕容易出现固定高度导致的截断、按钮不可见和操作区域过小；应使用可滚动、可伸缩布局。

高密度屏幕容易因错误密度资源、超大原图或按原尺寸解码导致模糊、下载冗余或 OOM。应使用正确 density 目录和按目标尺寸解码。

### 14.6 异形屏、折叠屏、平板与方向切换

需适配刘海、打孔、圆角、折叠状态、大屏、多栏布局、外接显示器和窗口 Insets。UI 应以当前窗口尺寸为依据，不应假设完整矩形屏幕或固定手机尺寸。

横竖屏切换可能重建 Activity。业务状态、输入内容、下载、播放和请求应通过 `ViewModel`、`SavedStateHandle` 或持久化层恢复，初始化与请求应具备幂等性；不要滥用 `configChanges`。

### 14.7 多窗口、大字体与显示缩放

多窗口、自由窗口和画中画会使应用处于非全屏、可见但非前台或频繁改变尺寸的状态。布局、媒体、焦点和状态恢复均应正确处理。

大字体和显示缩放是无障碍场景。应避免固定文本容器高度和固定行数，保证文字不重叠、不截断，关键操作可访问、内容可滚动。

### 14.8 深色模式与多语言

深色模式应验证颜色对比、图片白底/黑边、动态主题、WebView 和第三方 SDK 表现。

多语言需处理长文本、RTL、语言优先级、本地化日期数字货币、字体覆盖和应用内语言切换。不能把句子拆分后拼接，也不能只按中文长度设计布局。

### 14.9 弱网与无网

应处理 DNS、TLS、连接、读取、整体超时、丢包、断网、请求重试和响应乱序。重试应有限次数并采用退避与抖动；下载需支持校验、取消、恢复；写请求应幂等。

网络失败必须明确展示错误、离线状态或手动重试入口，不能伪装成空数据。

### 14.10 低电量与高温降频

低电量时应减少模型下载、全量同步、高频扫描、重型推理和后台整理。用户主动发起的关键操作可提示耗电风险，但不应无提示拒绝。

高温时系统会降频，应降低推理并发、视频分辨率/帧率、图像处理质量和后台任务；温度恢复后再逐步恢复能力。

### 14.11 厂商 ROM 后台限制与权限策略

厂商 ROM 可能更激进地限制后台网络、定时任务、广播、Service、推送、自启动和关联启动。应用应依赖 WorkManager、JobScheduler、推送和服务端补偿，而不应通过频繁拉活或隐蔽保活绕过限制。

厂商权限页面路径不稳定。优先使用标准 Android 权限 API 和系统设置 Intent；厂商专用跳转失败时应提供通用说明与标准入口。

### 14.12 自启动、前台服务与通知权限限制

普通应用没有统一的“自启动权限”标准，不应把关键可靠性建立在 ROM 自启动开关上。应通过用户操作、推送、系统任务调度和下次启动补偿完成业务。

前台服务必须展示用户可见通知，并符合启动时机、服务类型和相关权限要求。它只适用于用户可感知、持续且必要的任务，如导航、播放、通话、设备连接或用户主动上传下载。

Android 13+ 的普通通知需要 `POST_NOTIFICATIONS` 运行时授权。用户拒绝后，依赖通知的功能应提供应用内替代提示；前台服务仍需遵守通知和服务规则，不能借此绕过系统限制。

> [!tip] 高效排查三板斧
> 1. 查设备真实安装 Split 集合：`adb shell pm path <包名>`；
> 2. 查 Release 真实传递依赖：`./gradlew :app:dependencies --configuration releaseRuntimeClasspath`；
> 3. 查合并后最终 Manifest 来源：`app/build/outputs/logs/manifest-merger-<variant>-report.txt`，并务必归档每版 Release 的 `mapping.txt` 与未剥离 Native 符号文件。

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：为什么说 `zipalign` 必须在 `apksigner` 签名之前执行，且未压缩 `.so` 需要关注 4KB / 16KB 页对齐？
> 因为 APK v2/v3 签名是对整个 APK 二进制内容做完整性校验，签名后再执行 `zipalign` 修改条目偏移会直接导致签名失效；未压缩 `.so` 满足页对齐（4KB 及新生态 16KB）后，系统可直接通过 `mmap` 从 APK 映射加载，避免安装时解压复制副本。

> [!question]- Q2：如何排查和定位 Release 包里的过宽 R8 Keep 规则与误删反射类？
> 利用 R8 输出的四份核心诊断文件：用 `seeds.txt` 定位命中过宽 Keep 规则（如 `-keep class ** { *; }`）被强制保留的冗余符号，用 `usage.txt` 检查被误删的反射目标类，用 `configuration.txt` 追查最终合并规则来源，并妥善保存 `mapping.txt` 用于线上崩溃堆栈还原。

> [!question]- Q3：为什么剩余存储空间略大于 APK 下载体积时，应用安装或覆盖升级依然可能报 `INSTALL_FAILED_INSUFFICIENT_STORAGE`？
> 因为安装与升级需要评估**峰值空间**：除了最终 APK/Split 体积外，还需要临时下载文件、覆盖升级期间新旧包短暂共存、Native 库提取副本、ART `dexopt` 编译产物（OAT/VDEX）以及数据库迁移临时副本所占用的额外空间。

---

## 关联知识（AI 图谱）
- [[01-技术体系/Android/性能与稳定性/包体优化总览|包体优化总览]]
- [[01-技术体系/Android/UI与渲染体系/资源文件|资源文件]]
- [[01-技术体系/Android/Framework与系统服务/PMS|PMS]]
