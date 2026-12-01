<div align="center">
<h1>ZhangVirtualEnv</h1>
<p>面向 Android 应用开发的系统环境参数测试框架：在受控设备上按 Profile 提供位置、GNSS、蜂窝、Wi-Fi、BLE、传感器与订阅数据，并通过本地 API 驱动自动化。</p>
<img src="https://img.shields.io/badge/platform-LSPosed%20libxposed%20101-orange" alt="LSPosed"><img src="https://img.shields.io/badge/Android-10%2B%20baseline-3DDC84" alt="Android"><img src="https://img.shields.io/badge/minSdk-26-blue" alt="minSdk"><img src="https://img.shields.io/badge/Kotlin%20%2B%20NDK%2027.1-7F52FF" alt="Kotlin"><img src="https://img.shields.io/badge/license-GPL--3.0-blue" alt="License">
</div>

<p align="center">
🇨🇳 <a href="./README.md">简体中文</a> | 🇺🇸 <a href="./README.en.md">English</a>
</p>

## 目录

- [简介](#简介)
- [特性](#特性)
- [环境要求](#环境要求)
- [安装](#安装)
- [快速开始](#快速开始)
- [使用说明](#使用说明)
- [工作原理](#工作原理)
- [API 参考](#api-参考)
- [配置](#配置)
- [项目结构](#项目结构)
- [常见问题](#常见问题)
- [贡献](#贡献)
- [许可证](#许可证)

## 简介

ZhangVirtualEnv 是一个 **libxposed API 101 系统模块**，为受控 Android 测试设备提供可重复的环境数据面：

- **测试适配**：在 `system_server` 与系统进程内注入 Location / GNSS / Cell / Wi-Fi / BLE / Sensor / SIM 数据，被测应用通过标准 Android API 读取。
- **控制端 App**：提供 Profile、位置点、轨迹、环境项、录制回放、预设与报告的完整 UI。
- **本地 HTTP API**：`127.0.0.1:18790`，约 70 个 `/api/*` 端点，供脚本与 CI 驱动。
- **独立校验工具**：配套 `VirEnvDetector` 从普通应用视角验证数据是否生效。

项目**只面向使用者控制或已获授权的测试设备与测试对象**，不针对任何特定第三方应用或线上业务提供适配。

> [!WARNING]
> 本模块会修改系统服务返回值并注入系统进程。仅可在自有、可恢复的测试设备上使用。所有 Hook 采用 fail-open：配置缺失、版本不匹配或适配失败时保留系统原始行为。

## 特性

| 能力 | 说明 |
|---|---|
| Location | 单点与轨迹，支持更新频率、连续回放、状态观察 |
| GNSS | 卫星状态、NMEA、回调时序、位置更新链路；远程 GPS 可实时派生卫星状态 |
| Cell | `CellInfo` / Telephony 常见制式、订阅状态、信号摘要 |
| Wi-Fi | 扫描结果、SSID/BSSID、信号、频率 |
| Bluetooth/BLE | BLE 广播摘要、经典发现、原始字段 |
| Sensor | 步频、累计值、时间戳、连续事件回放；含 arm64 Native 后端 |
| SIM / 订阅 | 订阅状态、网络配置、可公开字段 |
| 录制回放 | 采集、快照、录制、回放、速度与平滑控制 |
| 远程采集 | 连接、心跳、订阅、最新帧缓存、新鲜度、序号确认、断线重连 |
| 本地 API | 状态、配置、生命周期、报告、诊断包 |
| Profile | 按系统版本与设备能力选择测试后端，不匹配时跳过 |

## 环境要求

| 项 | 值 |
|---|---|
| `minSdk` | 26 |
| `targetSdk` | 33（刻意低于最新：ColorOS `WallpaperManager` 读取壁纸位图需要可授予的 `READ_EXTERNAL_STORAGE`） |
| `compileSdk` | 37 |
| Build Tools | 37.0.0 |
| NDK | 27.1.12297006（CMake 3.22.1） |
| ABI | 仅 `arm64-v8a`（Native 传感器全局模拟只面向 64 位真机） |
| Java / Kotlin | JVM 21 / Kotlin 2.4.10 |
| AGP | 9.3.0 |
| libxposed API / service | 101.0.0 |
| 应用包名 | `io.github.fairyxh.VirtualEnv` |
| 模块元数据 | `minApiVersion=101`、`targetApiVersion=101` |
| 版本 | `VERSION_CODE=404` → `5.0.4` |

**作用域**（`scope.list`，共 14 项）：`android`、`system`、`com.android.phone`、`com.oplus.location`、`com.android.bluetooth`、`com.google.android.gms`、`com.android.server.wifi`、`com.google.android.wifi`、`com.android.wifi.service`、`com.xiaomi.location.fuse`、`com.android.location.fused`、`io.github.fairyxh.VirtualEnv`、`com.google.android.wifi.service`、`io.github.fairyxh.VirEnvDetector`。

**运行前提**：Root + 支持 libxposed API 101 的框架；Android 10+ 测试设备；按实验室要求准备系统测试环境。

## 安装

<details>
<summary>展开：构建、安装与作用域</summary>

1. 构建 Debug APK（见快速开始）。
2. 安装：

```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

3. 在框架中启用模块，确认作用域覆盖上述 14 项（框架通常按 `scope.list` 推荐）。
4. 重启系统，使 `system_server` 侧 Hook 重新加载。
5. 打开控制端配置测试项；如需普通应用视角验证，再安装 `VirEnvDetector` 并保持其在作用域内。

</details>

> [!WARNING]
> 系统级测试组件安装或更新后，需要按目标设备要求重新加载测试环境。涉及重启的验证必须先保存配置与日志。

## 快速开始

```bash
cd ZhangVirtualEnv
./gradlew assembleDebug --no-daemon
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

```powershell
# Windows
.\gradlew.bat assembleDebug --console=plain --no-daemon > build.log 2>&1
Get-Content build.log -Tail 80
```

Release 构建强制要求四个签名环境变量：`ZVE_RELEASE_STORE_FILE`、`ZVE_RELEASE_STORE_PASSWORD`、`ZVE_RELEASE_KEY_ALIAS`、`ZVE_RELEASE_KEY_PASSWORD`。

## 使用说明

### 基本流程

1. 安装并启动控制端；
2. 配置单项测试或导入固定 Profile；
3. 启用测试项，确认状态与最近更新时间；
4. 启动被测应用执行用例；
5. 用控制端状态、`VirEnvDetector`、测试报告与系统日志交叉确认；
6. 逐项验证进程重启、Activity 重建、权限变化、远程断线、配置切换；
7. 停用测试项、清理临时数据、确认 API 恢复默认。

### 环境项独立启停

每个测试项（location / route / gnss / cell / wifi / ble / sensor / sim）都有独立的启用状态与后端状态，可单独暂停而不影响其他项。`/api/env/suspend` 与 `/api/env/resume` 可整体挂起/恢复。

### 远程 GPS / GNSS 仲裁

- 远程 GPS 支持单点与路线：至少两个有效经纬度点即按路线推进；缺少速度、方向、海拔时使用默认步行速度；
- 数据源启用 GNSS 时直接使用服务端 GNSS；
- 未启用时，环境模拟 GNSS 以每个远程 GPS 点为输入**实时派生**卫星状态，不依赖服务端是否发送 GNSS。

### 录制与回放

`/api/recording/*` 提供 start / append / stop / play / pause / resume / speed / smooth 等控制，支持暂停采集与继续采集，用于复现时间序列场景。

### 保险丝：返回类型校验

所有 Hook 安装点统一对回调返回值做返回类型校验：目标方法返回基本类型时，空值或类型不匹配的返回值会被替换为该类型默认值，避免返回值解包失败中断宿主进程；恢复系统原始行为的 Hook 一律返回原始调用结果。

## 工作原理

### 架构（实验性示意图）

```mermaid
graph TD
    A[控制端 App<br/>Profile / 地图 / 录制 / 报告] -->|HTTP 127.0.0.1:18790<br/>X-ZVE-Token| B[system_server Backend Core]
    A -->|XposedModule service| C[模块状态 / 动态能力]
    B --> D[ApiServer]
    B --> E[EnvironmentManager / TimelineEngine]
    B --> F[Database / 快照 / 预设]
    E --> G[hook 适配层]
    G --> H[Location / GNSS / Cell / WiFi / BLE / Sensor / SIM]
    H --> I[被测应用]
    J[远程采集服务端] -->|WebSocket| B
    K[VirEnvDetector] -->|HTTP| D
```

### 注入方式

- 入口：`io.github.fairyxh.VirtualEnv.hook.VirtualEnvEntry`，继承 `XposedModule`。
- 声明：`META-INF/xposed/java_init.list`。
- `onModuleLoaded`：识别进程；非 system_server 时初始化 `EnvStateCache` 与传感器后端。
- `onSystemServerStarting`：初始化 Backend Core、启动 `ApiServer`、加载 Profile 并安装 Hook Adapter。
- `onPackageReady`：**必须**用宿主 `ClassLoader` 安装目标类位于各 APK 的 Hook（如 `com.android.phone`、`com.android.bluetooth`）；`ClassLoader.getSystemClassLoader()` 只能解析 boot classpath，会导致静默失败。

### 关键 Hook 适配器

| 适配器 | 目标 |
|---|---|
| `LocationHookAdapter` / `LocationResultFactory` / `LocationFresh` | `LocationManager` 与位置结果构造 |
| `GnssDataBlockHookAdapter` | GNSS 状态 / NMEA 数据块 |
| `CellObserveHookAdapter` / `VirtualCellFactory` / `VirtualSignalFactory` | `CellInfo` 与信号 |
| `WifiServiceHookAdapter` / `WifiScannerServiceHookAdapter` | Wi-Fi 服务与扫描 |
| `BleStackHookAdapter` / `BluetoothIdentityHookAdapter` / `VirtualBleFactory` | BLE 栈与蓝牙身份 |
| `StepSensorInjector` / `AppHookSensorBackend` / Native `zve_sensor.c` | 传感器事件注入 |
| `SimTelephonyHookAdapter` / `SimSubscriptionHookAdapter` / `SimSystemPropertyHookAdapter` / `PhoneInterfaceManagerHookAdapter` | SIM / 订阅 / Telephony |
| `TelephonyRegistryStateHookAdapter` / `RilDefensiveHookAdapter` | Telephony 注册状态与 RIL 防御 |
| `FrameworkEnvHookAdapter` | 应用进程内的环境注入（含 `VirEnvDetector`） |

### 权限模型

模块不新增系统服务名，能力来自：

1. **框架注入**到 `system_server` 与 `scope.list` 中的系统进程；
2. **控制端 App** 通过本地 HTTP 与框架 service 交互；
3. **Native 传感器后端** 仅在 arm64 上启用，内联 Hook `SensorEventQueue::write` 分发点。

### 本地 API 鉴权

- 地址：`127.0.0.1:18790`；请求头 `X-ZVE-Token`。
- Token 来自模块 APK 内的 `assets/api_token.txt`，由 system_server 与被注入进程按 APK 路径读取；控制端与检测器读取各自 APK 的同名 asset。
- Token 不匹配时**直接断开连接、不返回任何字节**（表现为连接重置 / EOF），避免暴露接口存在。

## API 参考

约 70 个 `/api/*` 端点，完整清单见 [`docs/API.md`](docs/API.md)。分组概览：

| 分组 | 端点 |
|---|---|
| 服务 / 系统 | `/api/status`、`/api/system/info`、`/api/module/status`、`/api/module/enable`、`/api/profile/status` |
| 位置 / 轨迹 | `/api/location/{status,set,enable,point/*}`、`/api/route/{create,list,get,delete,start,pause,resume,reset,config,stop,status}` |
| 环境项 | `/api/{cell,wifi,bluetooth,sensor,gnss,sim}/{status,set}`、`/api/env/{status,use,clear,enable,auto-managed,suspend,resume}` |
| 快照 / 预设 | `/api/env-snapshot/*`、`/api/preset/*`、`/api/config/{export,import}` |
| 录制回放 | `/api/recording/*` |
| 远程 | `/api/remote/{gps,status}` |
| 调试 / 报告 | `/api/debug/*`、`/api/hook/status`、`/api/test/report`、`/api/report/export` |

统一响应：

```json
{ "code": 0, "message": "ok", "data": { } }
```

`code=0` 成功，`code=-1` 业务错误；未知路由返回 `code=404`，但 HTTP 状态始终是 200。

## 配置

| 项 | 位置 | 说明 |
|---|---|---|
| `assets/api_token.txt` | 模块 APK | API 访问令牌（**不要提交真实值**） |
| `carrier_presets.json` | `assets/` | 运营商预设 |
| `country_templates.json` | `assets/` | 国家/地区模板 |
| `assets/profiles/` | `assets/` | 系统版本与设备能力 Profile |
| `.vrenv.json` | 导入导出 | 测试数据包 |
| 远程采集配置 | 控制端设置 | 服务端地址、设备选择、凭据 |

> [!WARNING]
> 真实设备标识、位置、认证值与采集数据不得写入公开仓库或 README 示例。

## 项目结构

```text
ZhangVirtualEnv/
├── app/src/main/
│   ├── java/io/github/fairyxh/VirtualEnv/
│   │   ├── app/       # 控制端、页面、权限、远程会话、ApiClient
│   │   ├── core/      # ApiServer、Backend、引擎、缓存、数据库、快照
│   │   ├── hook/      # Android API 测试适配器与入口
│   │   ├── profile/   # 系统版本与设备能力 Profile
│   │   └── util/      # 日志、校验、ApiToken
│   ├── jni/           # 可选 Native 传感器后端（zve_sensor.c）
│   ├── assets/        # token、预设、Profile
│   └── resources/META-INF/xposed/  # java_init.list / module.prop / scope.list
├── buildSrc/          # GitVersion
├── docs/              # 开发计划、远程环境、逆向记录
├── gradle/libs.versions.toml
└── version.properties # VERSION_CODE=404
```

## 常见问题

**Q：控制端显示服务未运行。**
确认模块已启用、作用域包含 `system`、已重启系统，并检查控制端能否读取 APK 内 token。

**Q：API 请求连接被重置。**
`X-ZVE-Token` 缺失或不匹配。这是刻意的静默拒绝，不会返回 HTTP 错误。

**Q：某个系统进程的 Hook 不生效。**
检查该包是否在 `scope.list`、Hook 是否在 `onPackageReady` 用宿主 ClassLoader 安装、Profile 是否匹配当前系统版本。

**Q：传感器模拟无效。**
确认设备为 arm64；Native 后端仅支持 `arm64-v8a`。再检查 `ACTIVITY_RECOGNITION` 权限与传感器后端状态。

**Q：远程 GPS 只有一个点却不移动。**
单点有效坐标会进入单点模式；至少两个有效经纬度点才会按路线推进。

**Q：测试后系统行为异常。**
先停用测试项与模块、重启设备，确认是否恢复；保留日志与配置版本用于定位。

## 贡献

- 新增适配器必须实现 fail-open 与返回类型校验；
- 新设备适配先记录 API 级别、系统版本、架构与权限，再逐项验证方法签名与回调时序；
- Profile 变更不得扩大已验证边界；
- 不要提交 token、真实位置、设备标识或采集数据。

## 许可证

GPL-3.0（见 `LICENSE`）。

> 本项目仅用于软件开发、调试、自动化测试与兼容性验证。请确保设备、数据与测试对象均处于合法授权范围内。
