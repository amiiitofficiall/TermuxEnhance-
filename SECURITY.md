# Security Policy

## Supported Versions

| Version | Supported | Notes |
| :--- | :---: | :--- |
| `v1.0` | Yes | Current public ARM64 release (`Termux_1.0.apk`) |
| Draft / pre-release builds | No | Do not install draft builds in production environments |

## Verifying Release Integrity

Always verify downloaded APKs against the published SHA-256 checksum before installing:

```bash
sha256sum Termux_1.0.apk
```

Expected checksum for **`v1.0`** (`Termux_1.0.apk`, `31,058,538` bytes):

```text
b4ad66dfae64884cd9664e90f762e8300152b6b2718f84c2f3a617b0fe8b7254  Termux_1.0.apk
```

You can also download [`Termux_1.0.apk.sha256`](https://github.com/amiiitofficiall/TermuxEnhance-/releases/download/v1.0/Termux_1.0.apk.sha256) and run:

```bash
sha256sum -c Termux_1.0.apk.sha256
```

## Current Signing & Permissions Disclosure

To maintain full transparency with users and security reviewers:

- **APK Signature (`v1.0`):** Signed with a generic Android `TESTKEY` certificate (`META-INF/TESTKEY.*`). Migrating future releases (`v1.1+`) to a dedicated, private release keystore is a top-priority roadmap item. Never reuse `TESTKEY` for sensitive production workflows.
- **Permissions:** This build declares elevated optional permissions (including `moe.shizuku.manager.permission.API_V23`, `MANAGE_EXTERNAL_STORAGE`, `WRITE_SECURE_SETTINGS`, `READ_LOGS`, `DUMP`, and `REQUEST_INSTALL_PACKAGES`). See [docs/PERMISSIONS.md](docs/PERMISSIONS.md) for the exact breakdown.
- **Credentials Warning:** Never share GitHub passwords, Personal Access Tokens, keystores, or private keys in Issues, Discussions, Pull Requests, or chat messages.

## Reporting a Vulnerability

If you discover a security vulnerability, malicious artifact, signing issue, or credential leak:

1. **Do NOT post exploit details, credentials, or private data in a public issue.**
2. Use GitHub's **Private Vulnerability Reporting** (`Security` tab → `Report a vulnerability`) if enabled on this repository.
3. Alternatively, open a minimal issue titled `[Security] Request private contact channel` without sensitive details so the maintainer can arrange private disclosure.

Please include (when sharing privately):
- Affected release tag / APK SHA-256
- Android version & device architecture
- Steps to reproduce or proof of concept
- Suggested mitigation (if available)

We aim to acknowledge reports promptly and publish verified security fixes as new semantic-versioned releases with updated SHA-256 checksums.
