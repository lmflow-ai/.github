<p align="center">
  <img src="./logo.svg" width="84" height="84" alt="LMFlow logo" />
</p>

<h1 align="center">LMFlow</h1>

<p align="center">
  <strong>Deterministic dataflow engine for real-time multimodal &amp; AI inference pipelines</strong><br/>
  Rust core &middot; C / C++17 SDK &middot; Python &middot; Android, Apple &amp; HarmonyOS Mobile SDKs &middot; Runtime Plugin ABI v3
</p>

<p align="center">
  <a href="https://lmflow-ai.github.io/lmflow/"><img src="https://img.shields.io/badge/docs-lmflow--ai.github.io-0f172a?style=flat-square" alt="Docs"/></a>
  <a href="https://pypi.org/project/pylmflow/"><img src="https://img.shields.io/pypi/v/pylmflow?style=flat-square&color=14b8a6" alt="PyPI"/></a>
  <a href="https://crates.io/crates/lmflow"><img src="https://img.shields.io/crates/v/lmflow?style=flat-square&color=f59e0b" alt="crates.io"/></a>
  <a href="https://github.com/lmflow-ai/lmflow/releases"><img src="https://img.shields.io/github/v/release/lmflow-ai/lmflow?style=flat-square" alt="Releases"/></a>
</p>

---

### Ecosystem Repositories

| Repository | Description | Prebuilt Targets |
| --- | --- | --- |
| **[`lmflow-ai/lmflow`](https://github.com/lmflow-ai/lmflow)** | Core Rust dataflow engine (frozen **Core ABI v6** / **Plugin ABI v3**, unified core plugin host, zero-downtime live `update_node_options` + mid-stream barge-in, `LMFlowGpuBuffer` zero-copy contract, `sticky_inputs`, deadline-bounded `batch`, cooperative token streaming), C/C++17 SDK, `lmflow` CLI (`plugin`, `--ui`, `--ui-control`, `--trace`, `--diag-dot`, `kernels --contracts`), Python bindings (`pylmflow` with NumPy & DLPack v0.8/v1.0 zero-copy interop), **Android Prefab AAR**, **Apple XCFramework / SwiftPM**, **HarmonyOS CameraKit** demo, OpenCV / Vulkan / OpenCL adapters, in-repo plugins (`lmflow-jsonl`, `lmflow-image`, `lmflow-rtsp`, `lmflow-record`, `lmflow-realtime-sinks`), and the single-YAML **See + Hear + Think + Speak** voice assistant demo. | Linux `x86_64`/`aarch64`, macOS `arm64`, Windows `x86_64`, Android AAR, Apple XCFramework, PyPI, crates.io |
| **[`lmflow-ai/lmflow-tts`](https://github.com/lmflow-ai/lmflow-tts)** | Out-of-tree streaming neural text-to-speech plugin (`TtsSynthesize`, `TextStreamSource`, `WavAudioSink`) powered by `sherpa-onnx` (Kokoro, Piper VITS, Matcha, Kitten) plus a zero-model offline `synth` backend, clause-level streaming, and live barge-in interruption via `update_node_options`. | Linux `x86_64`/`aarch64`, macOS `arm64`, Windows `x86_64` |
| **[`lmflow-ai/lmflow-llama`](https://github.com/lmflow-ai/lmflow-llama)** | Out-of-tree `llama.cpp` LLM & `libmtmd` VLM plugin (`LlamaGenerate`, `PromptTemplate`, `PromptSource`, `TextStreamSink`) with `LMFlowGpuBuffer` VLM ingestion, cooperative low-TTFT token streaming, `Graph::reset()` weight reuse, and multimodal **See + Hear + Think + Speak** pipelines. | Linux `x86_64`/`aarch64`, macOS `arm64`, Windows `x86_64`, Android `arm64` static |
| **[`lmflow-ai/lmflow-onnx`](https://github.com/lmflow-ai/lmflow-onnx)** | Out-of-tree ONNX Runtime vision inference plugin (`OnnxDetect`, `OnnxDrawBoxes`, `OnnxJsonSink`) with `LMFlowGpuBuffer` zero-copy support and reproducible Python-vs-native CLI benchmarks using conditional routing (`type: route`). | Linux `x86_64`/`aarch64`, macOS `arm64`, Windows `x86_64` |
| **[`lmflow-ai/lmflow-whisper`](https://github.com/lmflow-ai/lmflow-whisper)** | Out-of-tree streaming audio AI plugin (`AudioVadGate` via Silero VAD / energy VAD, `WhisperTranscribe` via `whisper.cpp`, `WavAudioSource`, `TranscriptSink`) with `type: route` speech branching, `on_error: skip`, and `--trace` RTF/RSS benchmarks. | Linux `x86_64`/`aarch64`, macOS `arm64`, Windows `x86_64` |
| **[`lmflow-ai/lmflow-ncnn`](https://github.com/lmflow-ai/lmflow-ncnn)** | Lightweight edge & mobile inference plugin (`NcnnInfer` wrapping Tencent NCNN with CPU + Vulkan `LMFlowGpuBuffer` zero-copy), `Graph::reset()` weight reuse, Python-vs-CLI parity, and a 30 FPS YOLOv8n CameraX Android APK. | Linux `x86_64`/`aarch64`, macOS `arm64`, Windows `x86_64`, Android `arm64` static |
| **[`lmflow-ai/lmflow-plugin-template`](https://github.com/lmflow-ai/lmflow-plugin-template)** | *(Template)* Standalone 5-minute starter repository for authoring, testing (`KernelRunner`), and packaging out-of-tree C++17 kernel plugins against a prebuilt LMFlow SDK archive. | Template (Linux / macOS / Windows) |
| **[`lmflow-ai/homebrew-tap`](https://github.com/lmflow-ai/homebrew-tap)** | Official Homebrew tap (`brew install lmflow-ai/tap/lmflow` & `lmflow-ffmpeg`) distributing the native CLI, C/C++ SDK, and FFmpeg media plugins. | macOS `arm64`, Linux `x86_64`/`aarch64` |
| **[`lmflow-ai/lmflow-apple`](https://github.com/lmflow-ai/lmflow-apple)** | Official Swift Package Manager distribution (`CLmFlow.xcframework` + idiomatic `import LmFlow` Swift bindings) for Apple platforms. | iOS `arm64`, iOS Simulator `arm64`, macOS `arm64` |

### Why LMFlow?

- **Prototype in Python, deploy natively on the exact same YAML** — load C++ plugins in Python via `lmflow.load_plugin()`, exchange tensors zero-copy via NumPy & **DLPack v0.8/v1.0** (PyTorch / JAX / CuPy), then run the identical graph definition in the native `lmflow` CLI, mobile app, or embedded Rust/C++ host with zero Python overhead.
- **End-to-end GPU zero-copy & real-time scheduling** — unified `LMFlowGpuBuffer` contract across Vulkan, OpenCL, ONNX Runtime, NCNN, and `llama.cpp`, paired with timestamp-ordered streams, `sync` / `immediate` / `fixed_size` / `sync_set` / deadline-bounded `batch` policies, multi-rate `sticky_inputs`, cooperative 1-to-N streaming, backpressure watermarks, feedback edges, and subgraphs.
- **Zero-downtime live control plane** — hot-reconfigure node options, route rules, and mid-stream barge-in cancellation via `update_node_options` (Rust / C / C++ / Python / Kotlin / Swift) or the opt-in Web Inspector control panel (`lmflow run --ui-control`) without stopping the graph or dropping frames.
- **First-class mobile & plugin distribution** — frozen **Core ABI v6** (`flow.h`) and **Plugin ABI v3** (`plugin.h`), prebuilt **Android Prefab AAR** & **Apple XCFramework / SwiftPM** packages, plus `lmflow plugin install` (SHA-256 + ABI verified) backed by `https://lmflow-ai.github.io/lmflow/plugins.json`.
- **Observability & deterministic record/replay** — live zero-CDN web inspector (`--ui`), Chrome Trace (`--trace`), Graphviz bottleneck graphs (`--diag-dot`), deterministic packet capture/diff (`lmflow-record`), contract discovery (`lmflow kernels --json --contracts`), and Prometheus `/metrics`.

### Quick Install

```bash
# Native CLI + C/C++ SDK (Homebrew or one-line SHA-256 verified installer)
brew install lmflow-ai/tap/lmflow
curl -fsSL https://lmflow-ai.github.io/lmflow/install.sh | sh

# Python bindings (prebuilt wheels with NumPy & DLPack interop)
pip install pylmflow

# Rust core crate
cargo add lmflow

# Official prebuilt CLI plugins (SHA-256 + Plugin ABI v3 verified)
lmflow plugin search
lmflow plugin install lmflow-onnx
lmflow plugin install lmflow-tts
```

Prebuilt native SDK archives (C/C++ headers, `lmflow` CLI, CMake package config), **Android Prefab AAR**, and **Apple XCFramework / SwiftPM** bundles are published on [GitHub Releases](https://github.com/lmflow-ai/lmflow/releases).

### Links

- **Documentation Portal:** <https://lmflow-ai.github.io/lmflow/>
- **Installation Guide:** [`docs/installation.md`](https://github.com/lmflow-ai/lmflow/blob/main/docs/installation.md)
- **Voice Assistant Demo (See + Hear + Think + Speak):** [`docs/demos/voice-assistant.md`](https://github.com/lmflow-ai/lmflow/blob/main/docs/demos/voice-assistant.md)
- **GPU Zero-Copy Benchmarks:** [`docs/benchmarks/gpu-zero-copy.md`](https://github.com/lmflow-ai/lmflow/blob/main/docs/benchmarks/gpu-zero-copy.md)
- **Hardware Qualification Report:** [`docs/qualification-report.md`](https://github.com/lmflow-ai/lmflow/blob/main/docs/qualification-report.md)
- **Roadmap:** [`lmflow-ai/lmflow/ROADMAP.md`](https://github.com/lmflow-ai/lmflow/blob/main/ROADMAP.md)
- **Contributing:** [`good first issue`](https://github.com/lmflow-ai/lmflow/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) &middot; [`help wanted`](https://github.com/lmflow-ai/lmflow/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22)
