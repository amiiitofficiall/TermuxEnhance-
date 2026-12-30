# Termux Enhance (v1.0)

An enhanced, offline-ready **Termux ARM64** Android build (`com.termux`) designed for fast setup, stable Python development, optimized networking, and built-in Shizuku (`rish`) integration.

## Download

Get the latest release APK from the **[Releases](https://github.com/amiiitofficiall/TermuxEnhance-/releases/tag/v1.0)** page:

- **File:** `Termux_1.0.apk`
- **Size:** ~30 MB (`31,058,538` bytes)
- **Package Name:** `com.termux`
- **Version:** `1.0` (`versionCode: 1`)
- **Architecture:** `arm64-v8a` (`libtermux.so`)
- **Android Compatibility:** Android 7.0+ (`minSdkVersion: 24`, `targetSdkVersion: 28`, `compileSdkVersion: 35`)
- **SHA-256:** `b4ad66dfae64884cd9664e90f762e8300152b6b2718f84c2f3a617b0fe8b7254`

## Key Features

### Built-in Offline Python 3.14.11 Environment
Includes **19 pre-bundled ARM64 `.deb` packages** (`assets/python_debs/`) for offline installation via `termux-install-bundled-python`:
- `python` (`3.14.11`) & `python-pip` (`26.3.1`)
- `openssl` (`1:4.1.1`), `openssl3` (`3.6.5`), `ca-certificates`
- `libsqlite` (`3.55.0`), `libffi` (`3.8.3`), `gdbm` (`1.26-1`), `libcrypt`, `libexpat`, `libbz2`, `liblzma`, `zlib`, `zstd`
- `ncurses`, `ncurses-ui-libs`, `readline`, `libandroid-support`, `libandroid-posix-semaphore`

### 37 Pre-bundled Python Wheels
Ready to install without slow downloads (`assets/python_wheels/`):
- **Web & HTTP:** `flask`, `starlette`, `werkzeug`, `httpx`, `httpcore`, `h11`, `requests`, `urllib3`, `anyio`, `sniffio`, `certifi`, `idna`, `charset-normalizer`, `itsdangerous`, `jinja2`, `blinker`
- **CLI & UI:** `rich`, `click`, `colorama`, `pygments`, `pyfiglet`, `tabulate`, `tqdm`, `markdown-it-py`, `mdurl`
- **Parsing & Utilities:** `beautifulsoup4`, `soupsieve`, `feedparser`, `qrcode`, `toml`, `python-dotenv`, `python-dateutil`, `pytz`, `packaging`, `six`, `annotated-doc`, `typing-extensions`

### Custom Productivity Scripts (`termux_pro`)
- **`termux-pro.sh`** — Configures UTF-8 safety, unbuffered Python output, `ANDROID_API_LEVEL`, `PIP_PREFER_BINARY=1`, `PIP_RETRIES=8`, `SSL_CERT_FILE`, `MATHLIB=m`, and `CARGO_BUILD_TARGET=aarch64-linux-android` automatically.
- **`smart-pip`** — Prebuilt-first `pip` wrapper with native mappings, `requirements.txt` handling, ABI3 forward compatibility (`PYO3_USE_ABI3_FORWARD_COMPATIBILITY=1`), and automatic retry logic.
- **`termux-fast-net`** — Parallel mirror racer & optimizer for APT sources, DNS, and `pip` configuration.
- **`termux-mega-libs`** — Safe, native-first Python library pack installer (`core`, `web`, `data`, `ai`, `security`, `cli`, `all`).
- **`termux-shizuku` / `termux_shizuku.py`** — Integrated Shizuku (`rish`) CLI & Python helper for elevated ADB-level commands inside interactive shells, scripts, and Python subprocesses.
- **`termux-install-bundled-python`** — Safe, lock-guarded offline installer for bundled Python 3.14.11 & `pip`.

## Installation

1. Download **`Termux_1.0.apk`** from the [v1.0 Release](https://github.com/amiiitofficiall/TermuxEnhance-/releases/tag/v1.0).
2. *(Optional)* Verify the SHA-256 checksum:
   ```bash
   sha256sum Termux_1.0.apk
   # Expected: b4ad66dfae64884cd9664e90f762e8300152b6b2718f84c2f3a617b0fe8b7254
   ```
3. Enable **Install unknown apps** for your browser or file manager if prompted, then install the APK.

## Release Notes

See the [Releases](https://github.com/amiiitofficiall/TermuxEnhance-/releases) tab for changelogs and checksums.

> **Note:** Because this APK uses the `com.termux` package name and a custom signature (`TESTKEY`), you may need to uninstall any conflicting `com.termux` installation before installing.
