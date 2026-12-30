# Troubleshooting Guide

Common issues and verified solutions for **Termux Enhance v1.0**.

## 1. "App not installed" / Package Conflicts With Existing Package

**Cause:** This APK uses the `com.termux` package ID signed with a custom `TESTKEY` certificate. Android blocks installing two apps with the same package name signed by different keys.

**Fix:**
1. **Back up** any important files from your existing Termux (`~/`, scripts, configs) before uninstalling.
2. Uninstall any existing `com.termux` installation (from Play Store, F-Droid, GitHub, or another fork).
3. Install `Termux_1.0.apk` again.

---

## 2. "There was a problem parsing the package" or Corrupted Download

**Cause:** Incomplete download or unsupported device ABI/Android version.

**Fix:**
1. Verify your device is **64-bit ARM (`arm64-v8a`)** and **Android 7.0+ (API 24+)**.
2. Verify the downloaded APK checksum:
   ```bash
   sha256sum Termux_1.0.apk
   # Expected: b4ad66dfae64884cd9664e90f762e8300152b6b2718f84c2f3a617b0fe8b7254
   ```
3. If the hash does not match, re-download from the [official v1.0 release](https://github.com/amiiitofficiall/TermuxEnhance-/releases/tag/v1.0).

---

## 3. Google Play Protect Warning

**Cause:** `Termux_1.0.apk` is sideloaded and signed with a generic `TESTKEY` certificate (not a Play Store developer certificate).

**Fix / Note:** Only install APKs downloaded from the official repository whose SHA-256 checksum matches the release. Migrating to a dedicated release keystore is planned for `v1.1` (see [ROADMAP.md](ROADMAP.md)).

---

## 4. Bundled Python Setup Issues

Run the bundled offline installer:

```bash
termux-install-bundled-python
python3 --version
```

If a previous interrupted run left a stale lock file:
```bash
rm -f "$PREFIX/tmp/.termux_py_bundle.lock"
termux-install-bundled-python
```

---

## 5. Slow APT or `pip` Downloads / Timeout Errors

Run the built-in mirror racer and optimizer:

```bash
termux-fast-net
```

For Python packages that fail to build or time out, use:

```bash
smart-pip install <package-name>
```

---

## 6. Shizuku (`rish`) Not Connecting

1. Ensure the **Shizuku** app is installed and **running** (via Wireless Debugging or Root).
2. Grant Termux permission inside **Shizuku → Authorized applications**.
3. Check connection status:
   ```bash
   termux-shizuku status
   ```
4. If the Android process was killed in the background, disable battery optimization for both Shizuku and Termux Enhance.

---

## Still Stuck?

Open an [Installation Problem](https://github.com/amiiitofficiall/TermuxEnhance-/issues/new?template=installation_problem.yml) issue or ask in [GitHub Discussions](https://github.com/amiiitofficiall/TermuxEnhance-/discussions). Never share passwords, tokens, or personal credentials in issue reports.
