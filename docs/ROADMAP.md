# Termux Enhance Roadmap

This roadmap tracks realistic, high-impact milestones driven by community feedback and security best practices. Vote on ideas or propose additions in [GitHub Discussions](https://github.com/amiiitofficiall/TermuxEnhance-/discussions).

## v1.0 (Shipped — 2026-12-30)
- [x] Public release of `Termux_1.0.apk` (`arm64-v8a`, `minSdk 24`, `targetSdk 28`, `compileSdk 35`)
- [x] Offline bundled Python `3.14.11` + `pip 26.3.1` (19 ARM64 `.deb` packages)
- [x] 37 pre-bundled Python wheels (`flask`, `starlette`, `httpx`, `requests`, `rich`, `beautifulsoup4`, etc.)
- [x] Built-in `termux_pro` helpers (`smart-pip`, `termux-fast-net`, `termux-mega-libs`, `termux-shizuku`, `termux-install-bundled-python`)
- [x] SHA-256 release checksum & repository quality CI

## v1.1 (Trust, Signing & Polish) — Next
- [ ] Replace `TESTKEY` signing with a dedicated, securely stored release keystore
- [ ] Clean up duplicate `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` & unexpanded `${applicationId}` manifest entry
- [ ] Add real device screenshots & short terminal setup GIF (captured from a clean Android install)
- [ ] Publish complete license attribution & reproducible build instructions
- [ ] Clean up empty draft release (`termux_debug.apk`)

## v1.2 (Open Source & Reproducible Builds)
- [ ] Commit complete source code / patch set for GPL v3.0 compliance & community code review
- [ ] Automated GitHub Actions build + unit tests + signed release workflow (using encrypted GitHub Secrets)
- [ ] Optional standalone package ID exploration (to allow side-by-side install alongside upstream Termux without signature conflicts)

## v2.0 (Ecosystem & Community Scale)
- [ ] Expanded Shizuku (`rish`) automation recipes & example Python scripts
- [ ] Community-maintained `termux-mega-libs` curated profiles (ML/data, web dev, scripting)
- [ ] Multilingual documentation (English, Hindi/Hinglish, Spanish)
- [ ] Evaluate F-Droid / Obtainium compatibility once signed & reproducible from source
