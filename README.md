<div align="center">

<img src=".github/assets/logo.svg" alt="Termux Enhance Logo" width="112" height="112" />

# Termux Enhance

**An offline-ready, developer-focused Android ARM64 Termux build with bundled Python 3.14.11, 37 pre-bundled wheels, `smart-pip`, Turbo Net optimization, and Shizuku (`rish`) integration.**

<p>
  <a href="https://github.com/amiiitofficiall/TermuxEnhance-/releases/latest"><img src="https://img.shields.io/github/v/release/amiiitofficiall/TermuxEnhance-?style=for-the-badge&color=10b981&label=Release" alt="Latest Release" /></a>
  <a href="https://github.com/amiiitofficiall/TermuxEnhance-/releases"><img src="https://img.shields.io/github/downloads/amiiitofficiall/TermuxEnhance-/total?style=for-the-badge&color=06b6d4&label=Downloads" alt="Downloads" /></a>
  <a href="https://github.com/amiiitofficiall/TermuxEnhance-/stargazers"><img src="https://img.shields.io/github/stars/amiiitofficiall/TermuxEnhance-?style=for-the-badge&color=f59e0b" alt="GitHub Stars" /></a>
  <a href="https://github.com/amiiitofficiall/TermuxEnhance-/issues"><img src="https://img.shields.io/github/issues/amiiitofficiall/TermuxEnhance-?style=for-the-badge&color=3b82f6" alt="Issues" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0-blue?style=for-the-badge" alt="License GPL-3.0" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Android-7.0%2B%20(API%2024%2B)-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 7.0+" />
  <img src="https://img.shields.io/badge/ABI-arm64--v8a-0f172a?style=flat-square&logo=arm&logoColor=white" alt="ARM64" />
  <img src="https://img.shields.io/badge/Python-3.14.11%20Bundled-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.14.11" />
  <img src="https://img.shields.io/badge/Shizuku-rish%20Ready-10b981?style=flat-square" alt="Shizuku Ready" />
  <img src="https://img.shields.io/badge/APK%20Size-~30%20MB-64748b?style=flat-square" alt="APK Size" />
</p>

<p>
  <a href="#-download--verify">Download APK</a> •
  <a href="#-key-features">Features</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="docs/TROUBLESHOOTING.md">Troubleshooting</a> •
  <a href="docs/ROADMAP.md">Roadmap</a> •
  <a href="CONTRIBUTING.md">Contributing</a> •
  <a href="https://github.com/amiiitofficiall/TermuxEnhance-/discussions">Discussions</a>
</p>

<img src=".github/assets/banner.svg" alt="Termux Enhance Overview Banner" width="100%" />

</div>

---

## Why Termux Enhance?

Setting up a fresh Android terminal often means fighting slow APT mirrors, SSL errors, failing `pip` builds, and missing offline dependencies. **Termux Enhance** packages a curated, offline-first ARM64 setup right inside the APK so you can get productive faster:

- **Offline Python out of the box** — 19 pre-bundled ARM64 `.deb` packages (`python 3.14.11`, `pip 26.3.1`, `openssl`, `sqlite`, `libffi`, `ncurses`, `readline`, and more).
- **37 ready-to-install Python wheels** — web, HTTP, CLI, scraping, and utility packages bundled directly in `assets/python_wheels/`.
- **Smart `pip` wrapper (`smart-pip`)** — prebuilt-first installs with native mappings, ABI3 forward compatibility, and automatic retry logic.
- **Built-in network optimizer (`termux-fast-net`)** — parallel mirror racer plus tuned APT, DNS, and `pip` defaults.
- **Shizuku (`rish`) CLI & Python helper** — run elevated ADB-level commands cleanly from shells, scripts, and Python subprocesses.

---

## Download & Verify

Download the latest verified ARM64 build from **[GitHub Releases](https://github.com/amiiitofficiall/TermuxEnhance-/releases/tag/v1.0)**:

| Property | Value |
| :--- | :--- |
| **APK File** | [`Termux_1.0.apk`](https://github.com/amiiitofficiall/TermuxEnhance-/releases/download/v1.0/Termux_1.0.apk) |
| **Checksum File** | [`Termux_1.0.apk.sha256`](https://github.com/amiiitofficiall/TermuxEnhance-/releases/download/v1.0/Termux_1.0.apk.sha256) |
| **Version** | `v1.0` (`versionCode: 1`) |
| **Size** | ~30 MB (`31,058,538` bytes) |
| **Package Name** | `com.termux` |
| **Architecture** | `arm64-v8a` only |
| **Android Compatibility** | Android 7.0+ (`minSdkVersion: 24`, `targetSdkVersion: 28`, `compileSdkVersion: 35`) |
| **SHA-256** | `b4ad66dfae64884cd9664e90f762e8300152b6b2718f84c2f3a617b0fe8b7254` |

### Verify Checksum Before Installing

```bash
sha256sum Termux_1.0.apk
# Expected: b4ad66dfae64884cd9664e90f762e8300152b6b2718f84c2f3a617b0fe8b7254
```

Or with the downloaded checksum file:

```bash
sha256sum -c Termux_1.0.apk.sha256
```

### Installation Steps

1. **Back up** any existing Termux data if you already have `com.termux` installed.
2. Uninstall any conflicting `com.termux` app signed with a different key (see [Troubleshooting](docs/TROUBLESHOOTING.md#1-app-not-installed--package-conflicts-with-existing-package)).
3. Download **`Termux_1.0.apk`** from the [v1.0 Release](https://github.com/amiiitofficiall/TermuxEnhance-/releases/tag/v1.0) and verify its SHA-256 checksum.
4. Enable **Install unknown apps** for your browser or file manager if prompted, then install.

> **Transparency Note:** `v1.0` is currently signed with a generic Android `TESTKEY` certificate. Migrating to a dedicated private release keystore and publishing full reproducible source code are top priorities on our [Roadmap](docs/ROADMAP.md). Read [SECURITY.md](SECURITY.md) and [docs/PERMISSIONS.md](docs/PERMISSIONS.md) before installing.

---

## Key Features

### 1. Pre-Bundled Offline Python 3.14.11 (`assets/python_debs/`)
19 official ARM64 `.deb` packages ready for offline installation via `termux-install-bundled-python`:

| Category | Bundled Packages |
| :--- | :--- |
| **Runtime** | `python` (`3.14.11`), `python-pip` (`26.3.1`) |
| **TLS & Crypto** | `openssl` (`1:4.1.1`), `openssl3` (`3.6.5`), `ca-certificates`, `libcrypt` |
| **Storage & Compression** | `libsqlite` (`3.55.0`), `gdbm` (`1.26-1`), `zlib`, `zstd`, `libbz2`, `liblzma` |
| **Terminal & FFI** | `ncurses`, `ncurses-ui-libs`, `readline`, `libffi` (`3.8.3`), `libexpat` |
| **Android Shims** | `libandroid-support`, `libandroid-posix-semaphore` |

### 2. 37 Pre-Bundled Python Wheels (`assets/python_wheels/`)

- **Web & HTTP:** `flask`, `starlette`, `werkzeug`, `httpx`, `httpcore`, `h11`, `requests`, `urllib3`, `anyio`, `sniffio`, `certifi`, `idna`, `charset-normalizer`, `itsdangerous`, `jinja2`, `blinker`
- **CLI & Terminal UI:** `rich`, `click`, `colorama`, `pygments`, `pyfiglet`, `tabulate`, `tqdm`, `markdown-it-py`, `mdurl`
- **Parsing & Utilities:** `beautifulsoup4`, `soupsieve`, `feedparser`, `qrcode`, `toml`, `python-dotenv`, `python-dateutil`, `pytz`, `packaging`, `six`, `annotated-doc`, `typing-extensions`

### 3. `termux_pro` Toolkit (`assets/termux_pro/`)

| Command / File | What It Does |
| :--- | :--- |
| `termux-install-bundled-python` | Lock-guarded offline installer for bundled Python 3.14.11 & `pip 26.3.1`. |
| `smart-pip` | Prebuilt-first `pip` wrapper (`requirements.txt`, native mappings, ABI3 forward compatibility, auto-retry). |
| `termux-fast-net` | Parallel mirror racer & max-speed APT / DNS / `pip` optimizer. |
| `termux-mega-libs` | Safe, native-first Python package pack installer (`core`, `web`, `data`, `ai`, `security`, `cli`, `all`). |
| `termux-shizuku` | Integrated Shizuku (`rish`) CLI helper for shells and scripts. |
| `termux_shizuku.py` | Python helper module for calling `rish` cleanly from Python subprocesses. |
| `termux-pro.sh` | Sets `PYTHONUTF8=1`, `PYTHONUNBUFFERED=1`, `ANDROID_API_LEVEL`, `PIP_PREFER_BINARY=1`, `PIP_RETRIES=8`, `SSL_CERT_FILE`, `MATHLIB=m`, and `CARGO_BUILD_TARGET=aarch64-linux-android`. |

---

## Quick Start

After installing **Termux Enhance**:

```bash
# 1. Install bundled offline Python 3.14.11 + pip
termux-install-bundled-python
python3 --version

# 2. Race APT mirrors and optimize network/pip settings
termux-fast-net

# 3. Install Python packages with automatic prebuilt-first retries
smart-pip install requests rich

# 4. Install curated library packs
termux-mega-libs web

# 5. Check Shizuku (rish) connection (requires Shizuku running & authorized)
termux-shizuku status
```

---

## Screenshots & Demo

> **Real device screenshots coming soon.** We do not publish mockups or fabricated screenshots. If you are running `Termux_1.0.apk` on Android, contributions of clean real-device captures (terminal dashboard, `termux-fast-net`, `smart-pip`, `termux-shizuku status`) are welcome via Pull Request!

---

## Architecture & Packaging Overview

Inside `Termux_1.0.apk` (`31,058,538` bytes, `1,190` zip entries):

- **DEX bytecode:** `classes.dex` through `classes9.dex`
- **Native library:** `assets/jni/arm64-v8a/libtermux.so`
- **Bundled assets (`~20.0 MB`):**
  - `assets/termux_pro/` — 9 helper scripts/configs (plus bytecode cache)
  - `assets/python_debs/` — 19 ARM64 `.deb` archives + `manifest.txt`
  - `assets/python_wheels/` — 37 pure-Python `.whl` packages
- **Permissions:** Documented transparently in [docs/PERMISSIONS.md](docs/PERMISSIONS.md).

### Source Code & Build Status

This repository currently hosts the **verified APK release**, checksums, documentation, community templates, and repository QA automation. Full Gradle/Android source code is **not yet committed** to this repository — see [ROADMAP.md](docs/ROADMAP.md) (`v1.2`) for the planned source-code release and reproducible GitHub Actions build workflow.

---

## FAQ

<details>
<summary><b>Can I install this alongside official Termux (F-Droid / GitHub)?</b></summary>

Not yet. `v1.0` uses the same `com.termux` package ID, so Android requires uninstalling any differently signed `com.termux` build first. Back up your files before switching.
</details>

<details>
<summary><b>Does it work on 32-bit Android phones?</b></summary>

No. `v1.0` targets `arm64-v8a` (64-bit ARM) devices running Android 7.0+ (API 24+).
</details>

<details>
<summary><b>Is root required for Shizuku integration?</b></summary>

No. Shizuku supports both Root and Wireless Debugging on Android 11+. Make sure Shizuku is running and authorize Termux inside Shizuku Manager.
</details>

<details>
<summary><b>Why did Play Protect show a warning?</b></summary>

Because `v1.0` is sideloaded and signed with `TESTKEY`. Always verify the SHA-256 checksum matches the official release, and check [SECURITY.md](SECURITY.md) for signing roadmap details.
</details>

---

## Roadmap

See **[docs/ROADMAP.md](docs/ROADMAP.md)** for full milestones:
- **v1.1:** Dedicated release keystore, manifest cleanup, real screenshots & demo GIF
- **v1.2:** Full source code release (GPL v3.0) & reproducible automated APK CI builds
- **v2.0:** Expanded Shizuku recipes, curated Python profiles, multilingual docs

---

## Contributing & Community

Contributions, device testing reports, bug fixes, and docs improvements are genuinely welcome!

- Read **[CONTRIBUTING.md](CONTRIBUTING.md)** and **[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)**
- Browse [`good first issue`](https://github.com/amiiitofficiall/TermuxEnhance-/labels/good%20first%20issue) and [`help wanted`](https://github.com/amiiitofficiall/TermuxEnhance-/labels/help%20wanted)
- Report issues via structured templates: [Bug Report](https://github.com/amiiitofficiall/TermuxEnhance-/issues/new?template=bug_report.yml) • [Feature Request](https://github.com/amiiitofficiall/TermuxEnhance-/issues/new?template=feature_request.yml) • [Install Help](https://github.com/amiiitofficiall/TermuxEnhance-/issues/new?template=installation_problem.yml)
- Join **[GitHub Discussions](https://github.com/amiiitofficiall/TermuxEnhance-/discussions)** for Q&A, setups, and feature votes

---

## Security & License

- **Security Policy:** See [SECURITY.md](SECURITY.md)
- **Permissions Audit:** See [docs/PERMISSIONS.md](docs/PERMISSIONS.md)
- **License:** [GNU General Public License v3.0](LICENSE)
- **Maintainer:** [@amiiitofficiall](https://github.com/amiiitofficiall)
- **Credits & Upstream Attribution:** Built upon [Termux](https://github.com/termux/termux-app) (GPL v3.0) and integrates with [Shizuku](https://github.com/RikkaApps/Shizuku).

---

<div align="center">

**Found Termux Enhance helpful?** Consider giving the repository a **Star** and sharing feedback in [Discussions](https://github.com/amiiitofficiall/TermuxEnhance-/discussions) — genuine community feedback makes every release better.

</div>
