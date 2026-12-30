# Changelog

All notable changes to **Termux Enhance** are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and releases adhere to [Semantic Versioning](https://semver.org/spec/v2.0.0.html) (`vMAJOR.MINOR.PATCH`).

## [Unreleased]

### Planned
- Migrate APK signing from `TESTKEY` to a dedicated private release keystore.
- Fix duplicate `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` / unresolved `${applicationId}` entry in `AndroidManifest.xml`.
- Publish reproducible source code and automated Gradle/APK CI builds.
- Add real device screenshots and short demo GIF.
- Evaluate modern `targetSdkVersion` compatibility & optional `armeabi-v7a` support.

## [1.0.0] - 2026-12-30 (Tag: `v1.0`)

### Added
- Initial public release of **Termux Enhance** (`Termux_1.0.apk`, `31,058,538` bytes, `arm64-v8a`, `minSdkVersion 24`, `targetSdkVersion 28`, `compileSdkVersion 35`).
- Bundled offline **Python 3.14.11** + **pip 26.3.1** environment via 19 ARM64 `.deb` packages (`assets/python_debs/`).
- **37 pre-bundled Python wheels** (`assets/python_wheels/`) including `flask`, `starlette`, `httpx`, `requests`, `beautifulsoup4`, `rich`, `click`, `qrcode`, `pyfiglet`, `pygments`, `tqdm`, and more.
- Custom `termux_pro` productivity toolkit:
  - `termux-pro.sh` — Pre-configured UTF-8, `ANDROID_API_LEVEL`, TLS, `PIP_PREFER_BINARY`, and ARM64 Rust target environment.
  - `smart-pip` — Prebuilt-first `pip` wrapper with ABI3 forward compatibility and retry handling.
  - `termux-fast-net` — Parallel mirror racer & APT/DNS/`pip` optimizer.
  - `termux-mega-libs` — Categorized Python package pack installer (`core`, `web`, `data`, `ai`, `security`, `cli`, `all`).
  - `termux-shizuku` & `termux_shizuku.py` — Built-in Shizuku (`rish`) CLI and Python helper.
  - `termux-install-bundled-python` — Lock-guarded offline installer for bundled Python.
- Published `Termux_1.0.apk.sha256` verification checksum (`b4ad66dfae64884cd9664e90f762e8300152b6b2718f84c2f3a617b0fe8b7254`).

### Known Issues
- Uses package name `com.termux` signed with generic `TESTKEY`; uninstall any conflicting `com.termux` installation before installing.
- `arm64-v8a` devices only (32-bit `armeabi-v7a` is not bundled).
- `AndroidManifest.xml` contains a duplicate `com.termux.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` entry and an unexpanded `${applicationId}.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` string.
- Android source code is not yet committed to this repository (APK-only release currently).

[Unreleased]: https://github.com/amiiitofficiall/TermuxEnhance-/compare/v1.0...HEAD
[1.0.0]: https://github.com/amiiitofficiall/TermuxEnhance-/releases/tag/v1.0
