# Contributing to Termux Enhance

Thank you for your interest in contributing to **Termux Enhance**! Whether you are reporting an install conflict, improving shell helpers, adding documentation, or sharing real-device test results, every genuine contribution helps the community.

## Ways to Contribute

- **Report Bugs & Installation Issues:** Use our structured issue templates in [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) so maintainers can reproduce problems quickly.
- **Suggest Features & Ideas:** Open a [Feature Request](https://github.com/amiiitofficiall/TermuxEnhance-/issues/new?template=feature_request.yml) or join [GitHub Discussions](https://github.com/amiiitofficiall/TermuxEnhance-/discussions).
- **Improve Documentation:** Fix typos, expand device-specific troubleshooting tips, add translations, or contribute verified terminal screenshots.
- **Share Real-Device Testing:** Test releases on different Android versions/OEM skins (Android 7–15, MIUI/HyperOS, One UI, ColorOS, Pixel) and report results with SHA-256 verification.
- **Contribute Helper Scripts & Automation:** Help improve `termux_pro` helper concepts (`smart-pip`, `termux-fast-net`, `termux-mega-libs`, `termux-shizuku`) or repository QA workflows.

## Finding Good Starter Tasks

Browse issues by label:
- [`good first issue`](https://github.com/amiiitofficiall/TermuxEnhance-/labels/good%20first%20issue) — Beginner-friendly documentation or small improvements.
- [`help wanted`](https://github.com/amiiitofficiall/TermuxEnhance-/labels/help%20wanted) — Areas where community PRs are especially welcome.
- [`documentation`](https://github.com/amiiitofficiall/TermuxEnhance-/labels/documentation) — Guides, FAQs, and troubleshooting updates.
- [`python`](https://github.com/amiiitofficiall/TermuxEnhance-/labels/python) / [`shizuku`](https://github.com/amiiitofficiall/TermuxEnhance-/labels/shizuku) — Domain-specific improvements.

## Pull Request Workflow

1. **Fork** the repository and create a descriptive branch from `main` (e.g., `docs/hyperos-troubleshooting` or `fix/readme-checksum-typo`).
2. **Keep changes focused:** One logical change per PR. Do not commit unrelated files, secrets, keystores (`*.jks`, `*.keystore`), or unverified binaries.
3. **Verify locally:**
   - Ensure Markdown links resolve correctly.
   - Ensure YAML templates and workflow files remain valid.
   - Run relevant shell/Python checks if scripts are modified.
4. **Open a Pull Request** using the PR template, clearly explaining **what** changed, **why**, and **how** you verified it.

## Coding & Documentation Standards

- Be honest and accurate: never invent benchmarks, compatibility claims, screenshots, or download links.
- Respect Android security & privacy: avoid adding unnecessary permissions or hardcoded credentials.
- Attribute upstream projects properly (especially [Termux](https://github.com/termux/termux-app) and [Shizuku](https://github.com/RikkaApps/Shizuku)).
- Keep tone welcoming and respectful — see our [Code of Conduct](CODE_OF_CONDUCT.md).

## Licensing Note

This project builds on Termux (`com.termux`, GPL v3.0). Contributions to this repository are submitted under the same [LICENSE](LICENSE) unless explicitly stated otherwise.
