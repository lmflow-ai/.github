# Security Policy

## Supported Versions

Security fixes are backported to the current release line and active development branch:

| Component | Supported Versions |
| --- | --- |
| `lmflow` (Core engine, CLI, C/C++/Python/Android/Apple SDKs) | Latest `v0.9.x` release & `main` |
| Official Plugin ABI v3 plugins (`lmflow-onnx`, `lmflow-ncnn`, `lmflow-whisper`, `lmflow-llama`, `lmflow-tts`) | Latest release & `main` |

## Reporting a Vulnerability

**Please do not open a public GitHub issue for security vulnerabilities.**

1. **Preferred:** Report privately via GitHub Security Advisories on the affected repository (for the core engine: <https://github.com/lmflow-ai/lmflow/security/advisories/new>).
2. **Alternative:** Send an encrypted or plain report to **rui.mou@foxmail.com** with `[SECURITY]` in the subject line.

Please include:
- Affected repository, release tag or commit SHA, and platform/ABI.
- Minimal reproduction input (YAML graph, malformed media/buffer payload, or plugin sample) and observed impact (crash, memory corruption, arbitrary file access, etc.).
- Any relevant sanitizer output (ASan / UBSan / TSan / Miri) if available.

## Response Timeline

- **Acknowledgment:** within **3 business days**.
- **Triage & fix plan:** within **7 business days** for confirmed vulnerabilities.
- **Coordinated disclosure:** once a patched release is published and affected users have had a reasonable window to upgrade, we will credit reporters (unless anonymity is requested) in the release notes and advisory.

## Security Boundaries & Hardening

- **FFI & memory safety:** The Rust core and C ABI v6 boundary are continuously tested under ASan, UBSan, TSan, and Miri, alongside malformed YAML and FFmpeg fuzz corpora.
- **Native plugins:** Out-of-tree plugins run in-process as native shared libraries; only load plugins from trusted sources and verify SHA-256 digests (automatically checked by `lmflow plugin install`).
- **Live web inspector (`--ui` / `--ui-control`):** Binds to localhost by default; `--ui-control` is strictly opt-in and should not be exposed unauthenticated on untrusted networks.
