<p align="center">
  <img src="./logo.svg" width="84" height="84" alt="LMFlow logo" />
</p>

<h1 align="center">LMFlow</h1>

<p align="center">
  <strong>Deterministic dataflow engine for real-time multimodal &amp; AI inference pipelines</strong><br/>
  Rust core &middot; C / C++17 SDK &middot; Python &middot; Runtime Plugin ABI v3
</p>

<p align="center">
  <a href="https://lmflow-ai.github.io/lmflow/"><img src="https://img.shields.io/badge/docs-lmflow--ai.github.io-0f172a?style=flat-square" alt="Docs"/></a>
  <a href="https://pypi.org/project/pylmflow/"><img src="https://img.shields.io/pypi/v/pylmflow?style=flat-square&color=14b8a6" alt="PyPI"/></a>
  <a href="https://crates.io/crates/lmflow"><img src="https://img.shields.io/crates/v/lmflow?style=flat-square&color=f59e0b" alt="crates.io"/></a>
  <a href="https://github.com/lmflow-ai/lmflow/releases"><img src="https://img.shields.io/github/v/release/lmflow-ai/lmflow?style=flat-square" alt="Releases"/></a>
</p>

---

### Ecosystem Repositories

| Repository | Description |
| --- | --- |
| **[`lmflow-ai/lmflow`](https://github.com/lmflow-ai/lmflow)** | Core Rust dataflow engine (frozen **Core ABI v6** / **Plugin ABI v3**, `sticky_inputs`, deadline-bounded `batch`, cooperative token streaming), C/C++17 headers, `lmflow` CLI (`plugin`, `--ui`, `--trace`, `--diag-dot`, `kernels --contracts`), Python bindings (`pylmflow`), Prometheus metrics exporter, OpenCV / Vulkan / OpenCL adapters, optional FFmpeg media plugins, and in-repo plugins (`lmflow-jsonl`, `lmflow-image`, `lmflow-rtsp`). |
| **[`lmflow-ai/lmflow-llama`](https://github.com/lmflow-ai/lmflow-llama)** | Out-of-tree `llama.cpp` LLM & `mtmd` VLM plugin (`LlamaGenerate`, `PromptTemplate`, `PromptSource`, `TextStreamSink`) with cooperative low-TTFT token streaming, `Graph::reset()` weight reuse, Android `arm64-v8a` static build, and the single-YAML **See + Hear + Think** multimodal demo. |
| **[`lmflow-ai/lmflow-onnx`](https://github.com/lmflow-ai/lmflow-onnx)** | Out-of-tree ONNX Runtime vision inference plugin (`OnnxDetect`, `OnnxDrawBoxes`, `OnnxJsonSink`) with prebuilt Releases and reproducible Python-vs-native CLI benchmark using conditional routing (`type: route`). |
| **[`lmflow-ai/lmflow-whisper`](https://github.com/lmflow-ai/lmflow-whisper)** | Out-of-tree streaming audio AI plugin (`AudioVadGate` via Silero VAD / energy VAD, `WhisperTranscribe` via `whisper.cpp`, `WavAudioSource`, `TranscriptSink`) with prebuilt Releases, `type: route` speech branching, `on_error: skip`, and `--trace` RTF/RSS benchmarks. |
| **[`lmflow-ai/lmflow-ncnn`](https://github.com/lmflow-ai/lmflow-ncnn)** | Lightweight edge & mobile inference plugin (`NcnnInfer` wrapping Tencent NCNN) with prebuilt desktop + Android `arm64-v8a` static Releases, `Graph::reset()` weight reuse, Python-vs-CLI parity, and a 30 FPS YOLOv8n CameraX Android APK. |
| **[`lmflow-ai/lmflow-plugin-template`](https://github.com/lmflow-ai/lmflow-plugin-template)** | *(Template)* Standalone starter repository for authoring, testing (`KernelRunner`), and packaging out-of-tree C++17 kernel plugins against a prebuilt LMFlow SDK archive. |

### Why LMFlow?

- **Prototype in Python, deploy natively on the exact same YAML** — load C++ plugins in Python via `lmflow.load_plugin()`, validate graph logic, then run the identical graph definition in the native `lmflow` CLI or embedded Rust/C++ host with zero Python runtime overhead.
- **Multimodal scheduling & bounded memory** — timestamp-ordered streams, `sync` / `immediate` / `fixed_size` / `sync_set` / deadline-bounded `batch` policies, multi-rate `sticky_inputs`, cooperative 1-to-N streaming continuation, backpressure watermarks, feedback edges, and subgraphs.
- **Zero-friction prebuilt plugins** — frozen **Core ABI v6** (`flow.h`) and **Plugin ABI v3** (`plugin.h`) plus `lmflow plugin install` (SHA-256 + ABI verified) and a static catalog at `https://lmflow-ai.github.io/lmflow/plugins.json`.
- **Built-in observability** — live zero-CDN web inspector (`lmflow run --ui`), Chrome Trace (`--trace`), Graphviz bottleneck graphs (`--diag-dot`), static contract discovery (`lmflow kernels --json --contracts`), and Prometheus `/metrics` export.

### Quick Install

```bash
# Python bindings (Linux x86_64 & macOS arm64 wheels)
pip install pylmflow

# Rust core crate
cargo add lmflow

# Official prebuilt CLI plugins (SHA-256 + Plugin ABI v3 verified)
lmflow plugin search
lmflow plugin install lmflow-onnx
```

Prebuilt native SDK archives (C/C++ headers, `lmflow` CLI, CMake package config, mobile & desktop builds) are published on [GitHub Releases](https://github.com/lmflow-ai/lmflow/releases).

### Links

- **Documentation Portal:** <https://lmflow-ai.github.io/lmflow/>
- **Roadmap:** [`lmflow-ai/lmflow/ROADMAP.md`](https://github.com/lmflow-ai/lmflow/blob/main/ROADMAP.md)
- **Contributing:** [`good first issue`](https://github.com/lmflow-ai/lmflow/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) &middot; [`help wanted`](https://github.com/lmflow-ai/lmflow/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22)
