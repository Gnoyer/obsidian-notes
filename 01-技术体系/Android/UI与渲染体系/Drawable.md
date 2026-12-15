---
title: "Drawable"
domain: 客户端
category: UI与渲染体系
tags:
  - 客户端
  - Android开发艺术探索
status: refined
source: yuque
updated: 2026-12-15
---

# Drawable

> [!abstract] 10 秒速览
> 1. **轻量级图形抽象**：`Drawable` 专注图形绘制，没有事件分发、焦点与布局开销，支持 XML/代码创建与状态感知。
> 2. **五大高频子类**：`ShapeDrawable`（几何图形省包体）、`StateListDrawable`（`<selector>` 状态切换）、`LayerDrawable`（`<layer-list>` 图层叠加）、`BitmapDrawable`（位图平铺/滤镜）、`NinePatchDrawable`（`.9` 图拉伸不变形）。
> 3. **自定义四要素**：继承 `Drawable` 必须重写 `draw()`、`setAlpha()`、`setColorFilter()`、`getOpacity()`，并按需处理 `setBounds()`、固有尺寸与 `onStateChange()` + `invalidateSelf()`。
> 4. **工程避坑**：复用 `ConstantState`、禁止持有 `Context` 防泄漏、优先用 `ContextCompat.getDrawable()` 与 `VectorDrawable` 兼顾兼容性与包体。

---

## 1. Drawable 基本概念与体系全景

```mermaid
flowchart TD
    D["Drawable<br/>轻量级图形抽象（无事件/无布局）"]
    D --> S["ShapeDrawable / GradientDrawable<br/>XML &lt;shape&gt; 几何图形"]
    D --> SL["StateListDrawable<br/>XML &lt;selector&gt; 状态切换"]
    D --> L["LayerDrawable<br/>XML &lt;layer-list&gt; 图层叠加"]
    D --> B["BitmapDrawable<br/>位图包装/平铺/滤镜"]
    D --> N["NinePatchDrawable<br/>.9 图自适应拉伸"]
    D --> V["VectorDrawable<br/>XML &lt;vector&gt; 矢量图标"]
    D --> C["自定义 Drawable<br/>重写 draw / setAlpha / setColorFilter / getOpacity"]
```

在 Android 开发中，Drawable 是一种通用的图形对象，它可以被绘制到屏幕上。与 View 不同，Drawable 专注于图形表现，而不具备事件处理和布局能力。

### 1.1 核心特性

* **轻量级**：相比 View，Drawable 没有事件分发、焦点处理等复杂逻辑，占用更少的系统资源。
* **灵活性**：支持 XML 定义和代码动态创建，易于复用和组合。
* **状态感知**：部分 Drawable 子类能够根据组件的状态（如按下、聚焦、选中等）自动切换外观。

### 1.2 常见获取方式

* 通过资源文件：`ContextCompat.getDrawable(context, R.drawable.xxx)`
* 通过代码实例化：直接 `new` 对应的 Drawable 子类
* 从 View 获取：`view.getBackground()`

---

## 2. 常用 Drawable 子类详解

### 2.1 ShapeDrawable

用于绘制基本的几何图形（矩形、椭圆、线段、圆环等）。

* **使用场景**：替代简单的 PNG 图片作为背景，减少包体积。
* **XML 属性**：通过 `<shape>` 标签定义，支持 `solid`（纯色填充）、`stroke`（描边）、`corners`（圆角）、`gradient`（渐变）等。

### 2.2 StateListDrawable

状态列表 Drawable，根据 View 的不同状态显示不同的图形。

* **使用场景**：按钮的按下、正常、禁用等不同状态的背景切换。
* **XML 标签**：`<selector>`，内部包含多个 `<item>`，通过 `android:state_pressed`、`android:state_focused` 等属性匹配状态。

> [!warning] `<selector>` 匹配顺序陷阱
> 匹配顺序是**从上到下**，命中第一条满足条件的 `<item>` 即停止。务必将特殊状态（如 `state_pressed`、`state_enabled="false"`）放在前面，默认状态（无状态属性）放在最后，否则默认项会短路后续所有状态。

### 2.3 LayerDrawable

图层 Drawable，将多个 Drawable 按照先后顺序层叠绘制。

* **使用场景**：组合多个图形实现复杂背景，如带边框的圆角矩形、叠加阴影等。
* **XML 标签**：`<layer-list>`，内部 `<item>` 的顺序决定了绘制层级（后面的覆盖前面的）。
* **进阶用法**：可通过 `android:top`、`android:bottom` 等属性控制每个图层的偏移量。

### 2.4 BitmapDrawable

最基础的图片 Drawable，用于包装和绘制位图资源。

* **核心属性**：支持设置抗锯齿（`antialias`）、滤镜（`filter`）、平铺模式（`tileMode`）以及重力对齐（`gravity`）。

### 2.5 NinePatchDrawable

.9 图 Drawable，允许图片在拉伸时保持关键区域（如四角）不变形。

* **使用场景**：聊天气泡、按钮背景等需要自适应尺寸的图形。
* **制作工具**：Android Studio 自带的 Draw 9-patch 工具。

---

## 3. 自定义 Drawable 的实现原理

当系统提供的 Drawable 无法满足需求时，可以通过继承 `Drawable` 类来实现自定义图形。

### 3.1 核心方法重写

自定义 Drawable 必须实现以下关键方法：

* **`draw(Canvas canvas)`**：核心绘制逻辑，所有图形绘制操作都在此完成。
* **`setAlpha(int alpha)`**：设置透明度，需同步更新内部绘制参数。
* **`setColorFilter(ColorFilter colorFilter)`**：设置颜色过滤器。
* **`getOpacity()`**：返回像素格式（如 `PixelFormat.TRANSLUCENT`），影响系统渲染优化。

### 3.2 尺寸与边界

* **`getIntrinsicWidth()` / `getIntrinsicHeight()`**：返回 Drawable 的固有宽高。若没有固有尺寸则返回 `-1`。
* **`setBounds(int left, int top, int right, int bottom)`**：设置绘制边界，`draw()` 方法应基于此边界进行绘制。

### 3.3 状态与常量

* **`isStateful()`**：如果 Drawable 会根据状态改变外观，需返回 `true`。
* **`onStateChange(int[] stateSet)`**：当状态改变时回调，用于更新内部绘制参数并调用 `invalidateSelf()` 触发重绘。
* **`getConstantState()`**：返回 `ConstantState` 对象，用于支持 Drawable 的缓存和复用。

---

## 4. 实际开发中的最佳实践

### 4.1 性能优化

* **优先使用 XML Drawable**：相比自定义 View，XML Drawable 由系统缓存，内存开销更小。
* **避免过度绘制**：在 `LayerDrawable` 中，确保上层图层仅在必要时覆盖下层，避免全屏无效重绘。
* **合理使用 TileMode**：对于需要平铺的背景，使用 `CLAMP`、`REPEAT` 或 `MIRROR` 模式，避免创建超大尺寸 Bitmap。

### 4.2 内存管理

> [!warning] 内存泄漏与共享状态避坑
> - **避免在 Drawable 中持有 `Context` 引用**：防止内存泄漏。若需访问资源，使用 `Resources` 对象或弱引用。
> - **复用 `ConstantState`**：通过 `getConstantState().newDrawable()` 创建新实例，避免重复解析 XML 或创建 Bitmap；若需单独修改某一份实例的 alpha/colorFilter，别忘了先调用 `mutate()` 解除状态共享。

### 4.3 兼容性与适配

> [!tip] 现代适配首选组合
> - **使用 `ContextCompat.getDrawable()`**：替代已过时的 `Resources.getDrawable()`，自动处理主题和 API 版本差异。
> - **矢量图（`VectorDrawable`）**：对于简单图标，优先使用 `<vector>` 标签定义，支持无限缩放且无失真，配合 `AnimatedVectorDrawable` 可实现轻量级动画。

### 4.4 调试技巧

* **开启 GPU 呈现模式分析**：在开发者选项中查看自定义 Drawable 是否导致过度绘制或帧率下降。
* **使用 Layout Inspector**：实时查看 View 的 Background Drawable 层级和属性，快速定位层叠或状态切换问题。

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：为什么 `<selector>` 里默认状态的 `<item>` 必须放在最后？
> 因为 `StateListDrawable` 从上到下逐条匹配状态，第一条满足条件的 `<item>` 会立刻命中并终止匹配；无任何 `state_*` 属性的默认项对所有状态都成立，放前面会导致后续特殊状态永远无法生效。

> [!question]- Q2：自定义 `Drawable` 与自定义 `View` 的核心区别是什么？自定义 `Drawable` 必须重写哪四个方法？
> `Drawable` 只负责图形绘制，不参与事件分发、焦点与布局，开销更轻。必须重写 `draw(Canvas)`、`setAlpha(int)`、`setColorFilter(ColorFilter)`、`getOpacity()`；若需响应状态变化，还应重写 `isStateful()` 和 `onStateChange()` 并调用 `invalidateSelf()`。

> [!question]- Q3：如何高效复用同一个 XML `Drawable` 又不重复解析资源，同时避免内存泄漏？
> 通过 `getConstantState().newDrawable()` 复用底层共享数据（避免重复解析 XML / 创建 Bitmap），并且严禁在自定义 `Drawable` 中持有 `Activity` / `Context` 强引用，改用 `Resources` 或弱引用。

---

## 关联知识（AI 图谱）
- [[01-技术体系/Android/UI与渲染体系/安卓UI体系|安卓UI体系]]
- [[01-技术体系/Android/UI与渲染体系/资源文件|资源文件]]
