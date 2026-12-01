<div align="center">
<h1>ZhangVirtualEnv</h1>
<p>A system-environment test framework for Android development: profile-driven location, GNSS, cellular, Wi-Fi, BLE, sensor, and subscription data on controlled devices, plus a local API for automation.</p>
<img src="https://img.shields.io/badge/platform-LSPosed%20libxposed%20101-orange" alt="LSPosed"><img src="https://img.shields.io/badge/Android-10%2B%20baseline-3DDC84" alt="Android"><img src="https://img.shields.io/badge/minSdk-26-blue" alt="minSdk"><img src="https://img.shields.io/badge/Kotlin%20%2B%20NDK%2027.1-7F52FF" alt="Kotlin"><img src="https://img.shields.io/badge/license-GPL--3.0-blue" alt="License">
</div>

<p align="center">
🇨🇳 <a href="./README.md">简体中文</a> | 🇺🇸 <a href="./README.en.md">English</a>
</p>

## Table of Contents

- [Introduction](#introduction)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [How It Works](#how-it-works)
- [API Reference](#api-reference)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [FAQ](#faq)
- [Contributing](#contributing)
- [License](#license)

## Introduction

ZhangVirtualEnv is a **libxposed API 101 system module** that gives controlled Android test devices a repeatable environment data plane:

- **Test adapters**: injects Location / GNSS / Cell / Wi-Fi / BLE / Sensor / SIM data inside `system_server` and system processes; apps read it through standard Android APIs.
- **Controller app**: full UI for profiles, location points, routes, environment items, recording/replay, presets, and reports.
- **Local HTTP API**: `127.0.0.1:18790`, about 70 `/api/*` endpoints for scripts and CI.
- **Independent verifier**: the companion `VirEnvDetector` checks from a plain app's perspective whether the data takes effect.

The project targets **only devices and test subjects that the user controls or is authorized to test**, and adapts to no specific third-party app or online service.

> [!WARNING]
> The module changes system-service return values and injects into system processes. Use it only on devices you own and can recover. Every hook is fail-open: missing config, version mismatch, or adapter failure preserves the system's original behavior.

## Features

| Capability | Notes |
|---|---|
| Location | Single point and routes, update rate, continuous replay, state observation |
| GNSS | Satellite status, NMEA, callback ordering, location update chain; remote GPS can derive satellites in real time |
| Cell | `CellInfo` / Telephony modes, subscription state, signal summaries |
| Wi-Fi | Scan results, SSID/BSSID, signal, frequency |
| Bluetooth/BLE | BLE advertisement summaries, classic discovery, raw fields |
| Sensor | Step rate, cumulative values, timestamps, continuous replay; arm64 native backend |
| SIM / subscription | Subscription state, network config, publicly readable fields |
| Recording/replay | Capture, snapshot, record, replay, speed and smoothing |
| Remote collection | Connect, heartbeat, subscribe, latest-frame cache, freshness, sequence ACK, reconnect |
| Local API | Status, config, lifecycle, reports, diagnostics |
| Profiles | Backend selection by OS version and device capability; skipped on mismatch |

## Requirements

| Item | Value |
|---|---|
| `minSdk` | 26 |
| `targetSdk` | 33 (deliberately below latest: ColorOS `WallpaperManager` needs a grantable `READ_EXTERNAL_STORAGE`) |
| `compileSdk` | 37 |
| Build Tools | 37.0.0 |
| NDK | 27.1.12297006 (CMake 3.22.1) |
| ABI | `arm64-v8a` only (native sensor simulation targets 64-bit devices) |
| Java / Kotlin | JVM 21 / Kotlin 2.4.10 |
| AGP | 9.3.0 |
| libxposed API / service | 101.0.0 |
| Application ID | `io.github.fairyxh.VirtualEnv` |
| Module metadata | `minApiVersion=101`, `targetApiVersion=101` |
| Version | `VERSION_CODE=404` → `5.0.4` |

**Scope** (`scope.list`, 14 entries): `android`, `system`, `com.android.phone`, `com.oplus.location`, `com.android.bluetooth`, `com.google.android.gms`, `com.android.server.wifi`, `com.google.android.wifi`, `com.android.wifi.service`, `com.xiaomi.location.fuse`, `com.android.location.fused`, `io.github.fairyxh.VirtualEnv`, `com.google.android.wifi.service`, `io.github.fairyxh.VirEnvDetector`.

**Prerequisites**: root + a framework supporting libxposed API 101; an Android 10+ test device; a lab-approved system test environment.

## Installation

<details>
<summary>Expand: build, install, scope</summary>

1. Build the debug APK (see Quick Start).
2. Install:

```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

3. Enable the module in the framework and confirm the 14-entry scope (frameworks usually suggest `scope.list`).
4. Reboot so system-side hooks reload.
5. Open the controller and configure items; for a plain-app check, install `VirEnvDetector` and keep it in scope.

</details>

> [!WARNING]
> After installing or updating system-level test components, reload the test environment as the target device requires. Save config and logs before any validation that needs a reboot.

## Quick Start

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

Release builds require four signing environment variables: `ZVE_RELEASE_STORE_FILE`, `ZVE_RELEASE_STORE_PASSWORD`, `ZVE_RELEASE_KEY_ALIAS`, `ZVE_RELEASE_KEY_PASSWORD`.

## Usage

### Basic flow

1. Install and launch the controller.
2. Configure a single test or import a fixed profile.
3. Enable items and confirm status and last-update timestamps.
4. Launch the app under test and run the case.
5. Cross-check with controller status, `VirEnvDetector`, reports, and system logs.
6. Exercise process restart, Activity recreation, permission changes, remote disconnects, and profile switches.
7. Disable items, clean temp data, and confirm APIs return to defaults.

### Independent enable/disable

Each item (location / route / gnss / cell / wifi / ble / sensor / sim) has its own enable state and backend status and can be paused without affecting others. `/api/env/suspend` and `/api/env/resume` suspend and resume everything.

### Remote GPS / GNSS arbitration

- Remote GPS supports single point and route: two or more valid lat/lon points advance as a route; missing speed, bearing, or altitude fall back to a default walking speed.
- When the source enables GNSS, server GNSS is used directly.
- Otherwise the environment synthesizes GNSS satellites from each remote GPS point in real time; it does not depend on the server sending GNSS.

### Recording and replay

`/api/recording/*` provides start / append / stop / play / pause / resume / speed / smooth plus pause-capture and resume-capture, for reproducing time-series scenarios.

### Safety fuse: return-type validation

Every hook installation validates callback return values against the target's return type: for primitive returns, null or mismatched values are replaced with the type's default so unboxing cannot crash the host. Hooks that restore original behavior always return the original call result.

## How It Works

### Architecture (experimental diagram)

```mermaid
graph TD
    A[Controller app<br/>profiles / map / recording / reports] -->|HTTP 127.0.0.1:18790<br/>X-ZVE-Token| B[system_server Backend Core]
    A -->|XposedModule service| C[module status / dynamic capability]
    B --> D[ApiServer]
    B --> E[EnvironmentManager / TimelineEngine]
    B --> F[database / snapshots / presets]
    E --> G[hook adapters]
    G --> H[Location / GNSS / Cell / WiFi / BLE / Sensor / SIM]
    H --> I[app under test]
    J[remote collection server] -->|WebSocket| B
    K[VirEnvDetector] -->|HTTP| D
```

### Injection

- Entry: `io.github.fairyxh.VirtualEnv.hook.VirtualEnvEntry`, extending `XposedModule`.
- Declaration: `META-INF/xposed/java_init.list`.
- `onModuleLoaded`: identifies the process; for non-system_server, initializes `EnvStateCache` and the sensor backend.
- `onSystemServerStarting`: initializes Backend Core, starts `ApiServer`, loads profiles, installs hook adapters.
- `onPackageReady`: **must** use the host `ClassLoader` for targets living in their own APKs (`com.android.phone`, `com.android.bluetooth`). `ClassLoader.getSystemClassLoader()` only resolves the boot classpath and fails silently.

### Key hook adapters

| Adapter | Target |
|---|---|
| `LocationHookAdapter` / `LocationResultFactory` / `LocationFresh` | `LocationManager` and location results |
| `GnssDataBlockHookAdapter` | GNSS status / NMEA data blocks |
| `CellObserveHookAdapter` / `VirtualCellFactory` / `VirtualSignalFactory` | `CellInfo` and signal |
| `WifiServiceHookAdapter` / `WifiScannerServiceHookAdapter` | Wi-Fi service and scanning |
| `BleStackHookAdapter` / `BluetoothIdentityHookAdapter` / `VirtualBleFactory` | BLE stack and Bluetooth identity |
| `StepSensorInjector` / `AppHookSensorBackend` / native `zve_sensor.c` | sensor event injection |
| `SimTelephonyHookAdapter` / `SimSubscriptionHookAdapter` / `SimSystemPropertyHookAdapter` / `PhoneInterfaceManagerHookAdapter` | SIM / subscription / Telephony |
| `TelephonyRegistryStateHookAdapter` / `RilDefensiveHookAdapter` | telephony registry and RIL defense |
| `FrameworkEnvHookAdapter` | in-app environment injection (including `VirEnvDetector`) |

### Permission model

No new system service name is added. Capability comes from:

1. **Framework injection** into `system_server` and the system processes in `scope.list`;
2. **Controller app** talking to the local HTTP server and framework service;
3. **Native sensor backend**, arm64 only, inline-hooking `SensorEventQueue::write`.

### Local API authentication

- Address `127.0.0.1:18790`; header `X-ZVE-Token`.
- The token lives in `assets/api_token.txt` inside the module APK; system_server and injected processes read it by APK path. The controller and verifier read the same asset from their own APKs.
- On mismatch the server **closes the connection without writing any bytes** (reset/EOF), so the interface's existence is not revealed.

## API Reference

About 70 `/api/*` endpoints; the full list is in [`docs/API.en.md`](docs/API.en.md). Group overview:

| Group | Endpoints |
|---|---|
| Service / system | `/api/status`, `/api/system/info`, `/api/module/status`, `/api/module/enable`, `/api/profile/status` |
| Location / route | `/api/location/{status,set,enable,point/*}`, `/api/route/{create,list,get,delete,start,pause,resume,reset,config,stop,status}` |
| Environment items | `/api/{cell,wifi,bluetooth,sensor,gnss,sim}/{status,set}`, `/api/env/{status,use,clear,enable,auto-managed,suspend,resume}` |
| Snapshots / presets | `/api/env-snapshot/*`, `/api/preset/*`, `/api/config/{export,import}` |
| Recording | `/api/recording/*` |
| Remote | `/api/remote/{gps,status}` |
| Debug / reports | `/api/debug/*`, `/api/hook/status`, `/api/test/report`, `/api/report/export` |

Unified response:

```json
{ "code": 0, "message": "ok", "data": { } }
```

`code=0` is success, `code=-1` a business error; an unknown route returns `code=404` while the HTTP status stays 200.

## Configuration

| Item | Location | Notes |
|---|---|---|
| `assets/api_token.txt` | module APK | API token (**never commit a real value**) |
| `carrier_presets.json` | `assets/` | carrier presets |
| `country_templates.json` | `assets/` | country/region templates |
| `assets/profiles/` | `assets/` | OS version and device capability profiles |
| `.vrenv.json` | import/export | test data pack |
| Remote collection config | controller settings | server URL, device selection, credentials |

> [!WARNING]
> Real device identifiers, locations, credentials, and captured data must never appear in a public repo or README example.

## Project Structure

```text
ZhangVirtualEnv/
├── app/src/main/
│   ├── java/io/github/fairyxh/VirtualEnv/
│   │   ├── app/       # controller, pages, permissions, remote session, ApiClient
│   │   ├── core/      # ApiServer, Backend, engines, caches, database, snapshots
│   │   ├── hook/      # Android API adapters and entry
│   │   ├── profile/   # OS version and capability profiles
│   │   └── util/      # logging, validation, ApiToken
│   ├── jni/           # optional native sensor backend (zve_sensor.c)
│   ├── assets/        # token, presets, profiles
│   └── resources/META-INF/xposed/  # java_init.list / module.prop / scope.list
├── buildSrc/          # GitVersion
├── docs/              # dev plan, remote environment, reverse-engineering notes
├── gradle/libs.versions.toml
└── version.properties # VERSION_CODE=404
```

## FAQ

**Q: The controller says the service is not running.**
Confirm the module is enabled, scope includes `system`, the device has rebooted, and the controller can read the token from its APK.

**Q: API connections are reset.**
`X-ZVE-Token` is missing or wrong. The silent rejection is deliberate and returns no HTTP error.

**Q: Hooks in one system process do not apply.**
Check that the package is in `scope.list`, that hooks install in `onPackageReady` with the host ClassLoader, and that the profile matches the OS version.

**Q: Sensor simulation does nothing.**
Confirm the device is arm64; the native backend is `arm64-v8a` only. Then check `ACTIVITY_RECOGNITION` and the backend status.

**Q: Remote GPS with one point does not move.**
A single valid coordinate enters single-point mode; at least two valid points are needed to advance as a route.

**Q: The system behaves oddly after testing.**
Disable the items and the module, reboot, and check whether behavior returns; keep logs and the profile version for diagnosis.

## Contributing

- New adapters must implement fail-open and return-type validation.
- New device support records API level, OS version, architecture, and permissions first, then verifies signatures and callback ordering item by item.
- Profile changes must not widen the verified boundary.
- Never commit tokens, real locations, device identifiers, or captured data.

## License

GPL-3.0 (see `LICENSE`).

> This project is for software development, debugging, automated testing, and compatibility validation only. Ensure devices, data, and test subjects stay within authorized bounds.
