---
title: "Manager"
domain: 客户端
category: Framework与系统服务
tags:
  - 客户端
  - 安卓开发者中心
status: refined
source: yuque
updated: 2026-12-15
---

# Manager

> [!abstract] 10 秒速览（复习只看这里）
> 1. **统一获取入口**：绝大多数系统 Manager 通过 `Context.getSystemService()` 获取（背后由 `SystemServiceRegistry` 缓存并返回），本质是应用进程通往 `system_server` 的 **Binder 客户端代理**。
> 2. **七大能力域**：覆盖核心系统与组件、UI/窗口/交互、硬件与传感器、网络与通信、数据/存储/资源、定位与多媒体、安全与系统信息。
> 3. **特殊管理类**：除常规 `getSystemService()` 外，还有 `Resources`（`getResources()`）、`LayoutInflater`、`DisplayManager` 等静态工具或组件级管理类。
> 4. **避坑要点**：获取全局长生命周期 Manager（如 `WifiManager`、`AudioManager`）时优先传 **`ApplicationContext`**，防止间接持有 `Activity` 引用引发内存泄漏。

---

## 一、Manager 七大分类与调用机制

```mermaid
flowchart LR
    Ctx["Context.getSystemService()<br/>SystemServiceRegistry"]
    subgraph Domains["七大 Manager 分类"]
        D1["1. 核心系统与组件<br/>Activity / Package / Alarm"]
        D2["2. UI、窗口与交互<br/>Window / Notification / InputMethod"]
        D3["3. 硬件与传感器<br/>Sensor / Camera / Power / Usb"]
        D4["4. 网络与通信<br/>Telephony / Connectivity / Wifi / BT / NFC"]
        D5["5. 数据、存储与资源<br/>ContentResolver / Clipboard / Storage / Download"]
        D6["6. 定位与多媒体<br/>Location / Audio / MediaRouter"]
        D7["7. 安全与系统信息<br/>Keyguard / AppOps / DevicePolicy / StatusBar"]
    end
    Binder["Binder IPC"]
    SS["system_server<br/>对应 System Services"]

    Ctx --> D1 & D2 & D3 & D4 & D5 & D6 & D7
    D1 & D2 & D3 & D4 & D5 & D6 & D7 --> Binder --> SS
```

---

## 二、Manager 分类速查清单

### 1. 核心系统与组件管理

* **ActivityManager**：管理四大组件的生命周期、任务栈和进程调度。
* **PackageManager**：管理应用的安装、卸载、权限校验及包信息查询。
* **AlarmManager**：用于设置在指定时间或周期触发应用代码（闹钟/定时任务）。
* **SearchManager**：提供对系统全局搜索功能的访问。
* **RestrictionsManager**：管理应用的企业级限制和配置。

### 2. UI、窗口与交互管理

* **WindowManager**：管理窗口的添加、移除、更新及层级（Z-Order）。
* **NotificationManager**：管理状态栏通知的创建、更新、删除及通知渠道（Channel）。
* **UiModeManager**：控制系统的全局 UI 模式（如夜间模式、车载模式）。
* **WallpaperManager**：管理系统壁纸的设置与获取。
* **InputMethodManager**：管理软键盘的显示、隐藏及输入法的切换。
* **AccessibilityManager**：提供对无障碍服务的支持（如屏幕朗读）。

### 3. 硬件与传感器管理

* **SensorManager**：访问设备的各类传感器（加速度计、陀螺仪、光线传感器等）。
* **CameraManager**：枚举、连接和控制设备的摄像头。
* **Vibrator**：控制设备的振动马达。
* **BatteryManager**：查询电池状态、电量及充电情况。
* **PowerManager**：管理设备的电源状态（如获取 WakeLock 防止休眠）。
* **UsbManager**：管理 USB 设备的连接与数据传输。

### 4. 网络与通信管理

* **TelephonyManager**：管理电话状态、SIM 卡信息、移动网络及通话控制。
* **ConnectivityManager**：监控网络连接状态（Wi-Fi/移动数据），管理网络请求。
* **WifiManager**：专门管理 Wi-Fi 网络的扫描、连接与配置。
* **BluetoothManager**：管理蓝牙设备的搜索、配对与数据传输。
* **NfcManager**：管理近场通信（NFC）功能。

### 5. 数据、存储与资源管理

* **ContentResolver**：作为 ContentProvider 的客户端，负责跨应用的数据增删改查。
* **ClipboardManager**：管理系统的剪贴板操作（复制、粘贴）。
* **StorageManager**：查询和管理设备的存储空间及挂载的卷。
* **DownloadManager**：处理长时间的 HTTP 下载任务，并在后台管理下载队列。
* **AccountManager**：集中管理用户账户的认证、令牌（Token）和同步设置。

### 6. 定位与多媒体管理

* **LocationManager**：提供基于 GPS、基站、Wi-Fi 的地理位置服务。
* **AudioManager**：控制音量大小、铃声模式及音频焦点的获取。
* **MediaRouter**：管理多媒体内容的路由输出（如投屏到电视、连接蓝牙音箱）。

### 7. 安全与系统信息

* **KeyguardManager**：管理锁屏界面的状态与安全解锁。
* **AppOpsManager**：管理应用的操作权限（比传统权限更细粒度的操作监控）。
* **DevicePolicyManager**：供企业设备管理应用使用，强制执行安全策略。
* **StatusBarManager**：控制状态栏的展开、折叠及自定义图标（通常为隐藏 API）。

---

## 三、补充说明与实战避坑

> [!tip] 补充说明：非常规入口与组件级管理类
> 除了上述通过 `getSystemService()` 获取的 Manager 外，还有一些管理类是作为**静态工具类**或**组件基类**存在的，例如：
> - **Resources**：资源管理器（通过 `getResources()` 获取）。
> - **LayoutInflater**：布局加载器（通过 `getSystemService()` 获取）。
> - **DisplayManager**：管理物理屏幕属性（如分辨率、刷新率）。

> [!warning] 实战避坑：`getSystemService()` 的 Context 选择与资源释放
> 1. **防止内存泄漏**：对于与界面无关的 Manager（如 `WifiManager`、`ConnectivityManager`、`AudioManager`），务必用 `applicationContext.getSystemService()`，避免某些系统版本中 Manager 持有 `Activity` Context 导致泄漏；而 `WindowManager`、`LayoutInflater` 等与窗口/主题强相关的服务则需使用 `Activity` Context。
> 2. **防耗电与泄漏**：向 `SensorManager`、`LocationManager` 注册监听或通过 `PowerManager` 申请 `WakeLock` 后，必须在合适的生命周期及时反注册 / `release()`。

---

## 🧠 自测闪卡（点击展开）

> [!question]- Q1：调用 `getSystemService()` 获取 `WindowManager` 和 `WifiManager` 时，传入的 `Context` 有什么讲究？
> `WindowManager` 与具体窗口令牌/界面主题强相关，应使用 **`Activity` Context**；`WifiManager` 等全局非 UI 服务应优先使用 **`ApplicationContext`**，防止 Manager 内部持有 `Activity` 引用造成内存泄漏。

> [!question]- Q2：`AppOpsManager` 和传统的 Android 权限校验相比有什么特点？
> `AppOpsManager` 提供比传统 Manifest/运行时权限**更细粒度的应用操作权限监控与管理**（例如记录与管控应用每次访问定位、剪贴板、悬浮窗等具体操作）。

> [!question]- Q3：如果要在应用内控制音量/音频焦点，以及投屏或切换蓝牙音箱输出，分别应该找哪个 Manager？
> 控制音量、铃声模式和音频焦点找 **`AudioManager`**；管理多媒体路由输出（如投屏到电视、连接蓝牙音箱）找 **`MediaRouter`**。

---

## 关联知识（AI 图谱）
- [[01-技术体系/Android/Framework与系统服务/JavaAPI框架层|JavaAPI框架层]]
- [[01-技术体系/Android/跨进程与SDK/IPC|IPC 与 Binder]]
- [[01-技术体系/Android/Framework与系统服务/AMS|AMS]]
