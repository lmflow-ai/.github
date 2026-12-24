# Contributing to LMFlow Ecosystem Repositories

Thank you for contributing to the **LMFlow** organization!

- **Core engine, CLI, bindings, SDKs, and docs:** See the detailed contributor guide in [`lmflow-ai/lmflow/CONTRIBUTING.md`](https://github.com/lmflow-ai/lmflow/blob/main/CONTRIBUTING.md).
- **Out-of-tree plugins (`lmflow-onnx`, `lmflow-ncnn`, `lmflow-whisper`, `lmflow-llama`, `lmflow-tts`, `lmflow-plugin-template`):** Follow the guidelines below.

## Plugin Architecture Guardrails

1. **Frozen ABI compliance:** Build strictly against public **Core ABI v6** (`<lmflow/flow.h>` / `<lmflow/flow.hpp>`) and **Plugin ABI v3** (`<lmflow/plugin.h>` / `<lmflow/plugin.hpp>`). Never depend on internal LMFlow headers.
2. **Sealed symbol exports:** Dynamic plugin libraries should export only the `lmflow_kernel_plugin_*` entry points so multiple plugins (e.g. `lmflow-whisper` and `lmflow-llama`) can coexist in the same process without symbol collisions.
3. **Warm `Graph::reset()` reuse:** Load heavy model weights once in `Initialize()` and reset only per-run state in `BeginRun()`.
4. **Static port contracts:** Declare exact input/output port types in `GetContract()` so `lmflow kernels --contracts` and graph validation catch mismatches before execution.
5. **Cross-platform builds:** Keep CMake targets warning-clean across Linux (`x86_64` / `aarch64`), macOS (`arm64`), Windows (`x86_64` MSVC), and (where applicable) Android (`arm64-v8a`).

## Submitting a Pull Request

1. Fork the repository and create a focused feature/fix branch off `main`.
2. Add or update unit tests (`KernelRunner`) and/or CLI smoke tests covering your change.
3. Run the repository's local build and `ctest --output-on-failure` checks.
4. Keep `README.md` and `plugin.yaml` in sync when adding kernels, options, or emitted metadata/counters.
5. Open a PR describing the motivation, verification steps, and any ABI or runtime behavior impact.

## Code of Conduct & License

All contributions are governed by our [Code of Conduct](CODE_OF_CONDUCT.md) and licensed under **Apache-2.0**.
