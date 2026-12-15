---
title: "View的工作原理"
domain: 客户端
category: UI与渲染体系
tags:
  - 客户端
  - Android开发艺术探索
status: refined
source: yuque
updated: 2026-12-15
---

# View的工作原理

> [!abstract] 10 秒速览
> 1. **ViewRootImpl 是总枢纽**：连接 `WindowManager` 与顶级容器 `DecorView`，驱动 `Measure → Layout → Draw` 三大流程；`onCreate/onStart/onResume` 时测量尚未开始，无法直接拿 View 宽高。
> 2. **MeasureSpec = 父约束 + 自身 LayoutParams**：32 位 int（高 2 位 `SpecMode` + 低 30 位 `SpecSize`），分 `UNSPECIFIED`、`EXACTLY`、`AT_MOST` 三种模式。
> 3. **三大流程各司其职**：`Measure` 定测量宽高（`getMeasuredWidth`），`Layout` 定最终坐标（`getWidth`），`Draw` 按 `背景 → 自身 onDraw → 子 View dispatchDraw → 装饰` 顺序绘制。
> 4. **自定义 View 避坑**：直接继承 `View`/`ViewGroup` 必须自己处理 `wrap_content` 与 `padding`，并在 `onDetachedFromWindow` 停止线程/动画防泄漏；自定义 `ViewGroup` 若需绘制自身内容须关闭 `setWillNotDraw(false)`。

---

## 4.1 初识 ViewRoot 和 DecorView

```mermaid
flowchart TD
    WM["WindowManager"] --> VRI["ViewRootImpl<br/>连接纽带 & 三大流程起点"]
    VRI --> DV["DecorView (FrameLayout)<br/>顶级 View"]
    DV --> LL["竖直 LinearLayout"]
    LL --> TB["TitleBar（标题栏）"]
    LL --> CT["ContentView (android.R.id.content)<br/>setContentView() 加载的用户布局"]
    VRI --> P["performTraversals()"]
    P --> M["1. performMeasure()<br/>MeasureSpec → onMeasure()"]
    M --> L["2. performLayout()<br/>确定 mLeft/mTop/mRight/mBottom"]
    L --> D["3. performDraw()<br/>背景 → onDraw → dispatchDraw → 装饰"]
```

### 4.1.1 ViewRoot

* **定义**：`ViewRoot` 对应 `ViewRootImpl` 类，它是连接 `WindowManager` 和 `DecorView` 的纽带。
* **核心作用**：View 的三大流程（Measure、Layout、Draw）均是通过 `ViewRoot` 来完成的。
* **创建时机**：在 Activity 对象被创建完成后，将 DecorView 添加到 Window 中时，同时会创建 ViewRootImpl 对象。
* **异常机制**：由于 View 的绘制流程从 `ViewRoot` 开始，所以在 Activity 的 `onCreate()`、`onStart()`、`onResume()` 方法中无法获取到某个 View 的宽高信息（因为此时测量尚未开始）。

### 4.1.2 DecorView

* **定义**：DecorView 是顶级 View，是一个 FrameLayout。
* **结构**：
  * 一般情况下，DecorView 内部包含一个竖直方向的 LinearLayout。
  * 该 LinearLayout 分为两部分：上面是标题栏（TitleBar），下面是内容栏（Content）。
  * 我们通常在 `setContentView()` 中设置的布局，就是添加到这个 Content（ID为 `android.R.id.content`）中的。
* **获取方式**：
```java
// 获取 DecorView
ViewGroup decorView = (ViewGroup) activity.getWindow().getDecorView();
// 获取 ContentView
ViewGroup contentView = decorView.findViewById(android.R.id.content);
```

---

## 4.2 理解 MeasureSpec

### 4.2.1 MeasureSpec

* **定义**：MeasureSpec 代表一个 32 位的 int 值，高 2 位代表 **SpecMode**（测量模式），低 30 位代表 **SpecSize**（测量大小）。
* **作用**：它决定了 View 的尺寸规格。父容器通过 MeasureSpec 来指导子 View 的测量。
* **三种 SpecMode**：
  1. **UNSPECIFIED**：父容器不对 View 有任何限制，要多大给多大。这种情况一般用于系统内部，表示一种测量状态。（普通开发极少遇到）
  2. **EXACTLY**：父容器已经检测出 View 所需要的精确大小。此时 View 的最终大小就是 SpecSize 所指定的值。对应于 LayoutParams 中的 `match_parent` 和具体的数值（如 `100dp`）。
  3. **AT_MOST**：父容器指定了一个可用大小即 SpecSize，View 的大小不能大于这个值。对应于 LayoutParams 中的 `wrap_content`。

### 4.2.2 MeasureSpec 和 LayoutParams 的对应关系

在 View 测量的时候，系统会将 LayoutParams 在父容器的约束下转换成对应的 MeasureSpec，然后再根据这个 MeasureSpec 来确定 View 测量后的宽/高。

> [!tip] 核心原则
> `MeasureSpec` 不是唯一由 `LayoutParams` 决定的，`LayoutParams` 需要和**父容器的 `MeasureSpec`** 一起才能决定子 View 的 `MeasureSpec`。

**对于顶级 View（DecorView）：**
其 MeasureSpec 由窗口的尺寸和其自身的 LayoutParams 共同决定。

**对于普通 View：**
其 MeasureSpec 由父容器的 MeasureSpec 和自身的 LayoutParams 共同决定。一旦确定了 MeasureSpec，在 `onMeasure` 中就可以确定 View 的测量宽/高。

**转换规则表（核心逻辑）：**

| 父容器 Mode | 子 View LayoutParams | 子 View 生成的 Mode | 子 View 生成的 Size |
| :--- | :--- | :--- | :--- |
| **EXACTLY** | 具体数值 (dp/px) | EXACTLY | childSize |
| **EXACTLY** | match_parent | EXACTLY | parentSize |
| **EXACTLY** | wrap_content | AT_MOST | parentSize |
| **AT_MOST** | 具体数值 (dp/px) | EXACTLY | childSize |
| **AT_MOST** | match_parent | AT_MOST | parentSize |
| **AT_MOST** | wrap_content | AT_MOST | parentSize |
| **UNSPECIFIED** | 具体数值 | EXACTLY | childSize |
| **UNSPECIFIED** | match_parent | UNSPECIFIED | 0 |
| **UNSPECIFIED** | wrap_content | UNSPECIFIED | 0 |

---

## 4.3 View 的工作流程

View 的工作流程主要指 **measure**（测量）、**layout**（布局）、**draw**（绘制）三大流程。

### 4.3.1 measure 过程

measure 完成 View 的宽和高的测量。

#### 1. View 的 measure 过程

* View 的 measure 过程由其 `measure()` 方法完成，该方法是一个 final 类型的方法，子类不能重写。
* 在 `measure()` 中会调用 `onMeasure()` 方法。
* **默认实现逻辑**：
  * 如果是 `wrap_content`，宽高默认为 100px（具体值视版本而定，通常很小）。
  * 如果是 `match_parent` 或固定值，则直接使用父容器传递的大小。
* **自定义建议**：重写 `onMeasure()` 以支持 `wrap_content`。通常需要处理 AT_MOST 模式，将其视为 wrap_content 处理，设置一个默认的宽高。

#### 2. ViewGroup 的 measure 过程

* ViewGroup 除了完成自己的 measure 过程，还会遍历去调用所有子元素的 `measure()` 方法。
* ViewGroup 是一个抽象类，没有重写 `onMeasure()`，但提供了一个 `measureChildren()` 方法。
* **为什么没有统一的 onMeasure？** 因为不同的布局（LinearLayout, RelativeLayout）有不同的布局特性，无法统一测量逻辑。
* **获取子 View 宽高**：必须在 `onLayout` 之后，或者通过 `view.post(new Runnable...)` / `ViewTreeObserver` 来获取，因为在 `onCreate` 中 View 还没测量完。

### 4.3.2 layout 过程

layout 的作用是 ViewGroup 用来确定子元素的位置。

* **流程**：
  1. ViewGroup 的位置确定后，它在 `onLayout` 中会遍历所有子元素并调用其 `layout()` 方法。
  2. 子元素的 `layout()` 方法确定自己的位置（mLeft, mTop, mRight, mBottom）。
  3. 子元素如果是 ViewGroup，会继续调用其子元素的 `layout`。
* **关键方法**：
  * `getMeasuredWidth()` vs `getWidth()`：在正常情况下，这两个值是相等的。`getMeasuredWidth` 是 measure 过程得到的，`getWidth` 是 layout 过程得到的（最终坐标计算得出）。

### 4.3.3 draw 过程

draw 的作用是将 View 绘制在屏幕上。

* **步骤**（严格遵循以下顺序）：
  1. **绘制背景** (`drawBackground`)。
  2. **绘制自己** (`onDraw`)：这是开发者最需要关注的方法，Canvas 就在这里操作。
  3. **绘制 Children** (`dispatchDraw`)：遍历调用子元素的 draw 方法。
  4. **绘制装饰** (`onDrawScrollBars`)：如滚动条等。

> [!warning] `setWillNotDraw` 优化开关陷阱
> View 有一个特殊的方法 `setWillNotDraw(boolean willNotDraw)`。如果一个 View 不需要绘制任何内容（例如只作为容器），设置这个标记位为 `true`，系统会进行相应的优化。**`ViewGroup` 默认开启了这个标记（`true`）**，而 `View` 默认关闭（`false`）。自定义 `ViewGroup` 如果需要重写 `onDraw()` 绘制自身内容，必须手动调用 `setWillNotDraw(false)`，否则 `onDraw()` 不会被执行。

---

## 4.4 自定义 View

### 4.4.1 自定义 View 的分类

1. **继承 View 重写 onDraw**：主要用于实现一些不规则的效果，非标准控件。需要自己支持 `wrap_content` 和 padding。
2. **继承 ViewGroup 派生特殊的 Layout**：主要用于实现自定义布局。需要合适地处理 ViewGroup 的测量、布局这两个过程，并同时处理子元素的测量和布局。
3. **继承特定的 View（如 TextView）**：用于扩展某种已有的控件功能。
4. **继承特定的 ViewGroup（如 LinearLayout）**：用于组合某种已有的控件功能。

### 4.4.2 自定义 View 须知

1. **让 View 支持 wrap_content**：直接继承 View 或 ViewGroup 的控件，如果不在 `onMeasure` 中对 wrap_content 做特殊处理，其在布局中使用 wrap_content 时将无法生效（效果等同于 match_parent）。
2. **如果有必要，让你的 View 支持 padding**：直接继承 View 的控件，如果不在 `draw` 方法中处理 padding，那么 padding 属性是无法起作用的。直接继承 ViewGroup 的控件需要在 `onMeasure` 和 `onLayout` 中考虑 padding 和子元素 margin 带来的影响。
3. **尽量不要在 View 中使用 Handler**：View 内部本身就提供了 `post` 系列的方法，完全可以替代 Handler。
4. **View 中如果有线程或者动画，需要及时停止**：这通常涉及到 View 的生命周期。当包含此 View 的 Activity 退出或当前 View 被 remove 时，需要停止线程或动画，否则可能导致内存泄漏。可以使用 `onDetachedFromWindow` 进行处理。
5. **View 带有滑动嵌套情形时，需要处理好滑动冲突**。

### 4.4.3 自定义 View 示例

* 实现圆形进度条：继承 View，重写 `onMeasure` 处理宽高，重写 `onDraw` 使用 Canvas 画圆弧和文字。
* 实现流式布局：继承 ViewGroup，重写 `onMeasure` 累加子 View 宽高并处理换行，重写 `onLayout` 摆放子 View 位置。

### 4.4.4 自定义 View 的思想

自定义 View 是 Android 进阶的必经之路。核心在于理解 **Measure -> Layout -> Draw** 这一生命周期。

* **Measure** 决定了 View "想要" 多大以及 "被允许" 多大。
* **Layout** 决定了 View 最终 "坐落" 在哪里。
* **Draw** 决定了 View "长" 什么样。

掌握这三点，配合 Canvas 的绘图 API（Path, Paint, Matrix 等），就能创造出任何想要的 UI 效果。

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：为什么在 Activity 的 `onCreate()` / `onResume()` 中直接调用 `view.getWidth()` 往往返回 0？如何正确获取？
> 因为 `View` 的测量流程由 `ViewRootImpl` 驱动，在 `onCreate()` / `onStart()` / `onResume()` 时测量尚未开始。应在 `onLayout` 之后获取，或通过 `view.post(Runnable)`、`ViewTreeObserver` 回调在测量完成后读取。

> [!question]- Q2：直接继承 `View` 的自定义控件，如果不重写 `onMeasure()` 处理 `AT_MOST`，在 XML 里写 `wrap_content` 会发生什么？
> `wrap_content` 会退化成 `match_parent` 的效果（占满父容器剩余空间），因为默认 `onMeasure()` 在 `AT_MOST` 模式下直接使用了父容器传入的 `SpecSize`。必须针对 `AT_MOST` 设置合理的默认宽高。

> [!question]- Q3：自定义 `ViewGroup` 重写了 `onDraw()` 却发现完全不回调，最常见的原因是什么？
> `ViewGroup` 为了性能优化默认调用了 `setWillNotDraw(true)`，跳过自身的 `onDraw()`。在自定义 `ViewGroup` 构造方法中手动调用 `setWillNotDraw(false)` 即可恢复绘制。

---

## 关联知识（AI 图谱）
- [[01-技术体系/Android/UI与渲染体系/UI绘制|UI绘制]]
- [[01-技术体系/Android/UI与渲染体系/View事件体系|View事件体系]]
- [[01-技术体系/Android/UI与渲染体系/动画|动画]]
