# Android Permissions Transparency (`Termux_1.0.apk`)

Below is the exact list of permissions declared in `Termux_1.0.apk` (extracted via `aapt2 dump permissions`) so users and security reviewers know exactly what the APK requests.

| Permission | Category | Purpose / Notes |
| :--- | :--- | :--- |
| `android.permission.INTERNET` | Standard | Package management (`apt`, `pip`), Git, SSH, and network tools |
| `android.permission.ACCESS_NETWORK_STATE` | Standard | Detect connectivity for network optimizers (`termux-fast-net`) |
| `android.permission.WAKE_LOCK` | Standard | Prevent CPU sleep during long builds, servers, or downloads |
| `android.permission.VIBRATE` | Standard | Terminal bell haptic feedback |
| `android.permission.FOREGROUND_SERVICE` | Standard | Keep terminal sessions alive in the background |
| `android.permission.REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Optional | Help prevent Android from killing active terminal sessions |
| `android.permission.READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE` | Storage | Access shared storage (legacy APIs, `targetSdkVersion 28`) |
| `android.permission.MANAGE_EXTERNAL_STORAGE` | Storage (Special) | Full shared storage access on Android 11+ when granted by user |
| `android.permission.SYSTEM_ALERT_WINDOW` | Special | Optional overlay / background activity launch support |
| `android.permission.REQUEST_INSTALL_PACKAGES` | Special | Optional APK installation workflows triggered by the user |
| `android.permission.PACKAGE_USAGE_STATS` | Special | Optional system/app diagnostics (requires manual grant) |
| `android.permission.READ_LOGS` | Signature / ADB | Optional logcat diagnostics (only active if granted via ADB/Shizuku) |
| `android.permission.DUMP` | Signature / ADB | Optional `dumpsys` diagnostics (only active if granted via ADB/Shizuku) |
| `android.permission.WRITE_SECURE_SETTINGS` | Signature / ADB | Optional system tweaks (only active if granted via ADB/Shizuku) |
| `com.android.alarm.permission.SET_ALARM` | Standard | Optional alarm intent integration from terminal scripts |
| `moe.shizuku.manager.permission.API_V23` | Shizuku | Enables optional Shizuku (`rish`) integration when authorized in Shizuku Manager |
| `com.termux.permission.RUN_COMMAND` | Defined | Standard Termux `RUN_COMMAND` intent API |

## Known Manifest Cleanup Item (Scheduled for v1.1)

An audit of `Termux_1.0.apk` detected:
- A duplicate `com.termux.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` entry.
- An unexpanded `${applicationId}.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` placeholder string.

Neither blocks core terminal usage, and both are tracked in [ROADMAP.md](ROADMAP.md) for cleanup in `v1.1`.
