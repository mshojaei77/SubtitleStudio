# Subtitle Studio

**Translate the dialogue. Preserve the timing.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Local-first AI subtitle translation with contextual dialogue, glossary, translation memory, quality review and resumable jobs.

> Status: existing prototype under active refinement. Current features are based on the source tree; no new runtime tests were run for this documentation change.

## Designed for subtitle localization

Subtitle Studio (formerly SubTrans-Ollama) translates timed text with locally hosted language models. Its current workflow is Persian-focused; more language pairs are a roadmap goal, not an already validated capability.

| Capability | Current implementation |
| --- | --- |
| Providers | Ollama, LM Studio, OpenAI-compatible adapter |
| Formats | SRT, ASS, SSA, VTT, LRC |
| Translation | Context windows, terminology glossary, translation memory |
| Quality | Structure validation and review/correction components |
| Execution | Parallel workers, progress, checkpoints, cancellation and resume |
| Interface | FastAPI service and local Streamlit interface |

```mermaid
flowchart LR
  A[Subtitle file] --> B[Parse cues]
  B --> C[Context and glossary]
  C --> D[Translation workers]
  D --> E[Validation and quality review]
  E --> F[Reconstruct subtitle]
  D --> G[Job checkpoints]
  G --> D
```

## Quick start

Prerequisites: Python 3.12+ (as declared in pyproject.toml), uv, and a running Ollama or LM Studio server with a compatible model installed.

```bash
git clone https://github.com/mshojaei77/SubtitleStudio.git
cd SubtitleStudio
uv sync
uv run uvicorn src.api.main:app
```

In a second terminal:

```bash
uv run streamlit run app.py
```

Open the local Streamlit URL, choose an available model, upload a subtitle file, translate and download the result.

For Ollama, install a model from its supported catalog and start the service. For LM Studio, load a model and enable its local server. The app discovers supported model endpoints. Model names and memory needs vary; choose a model that fits your hardware. See [development](docs/development.md) and [troubleshooting](docs/troubleshooting.md).

Setup is documented from the repository; this documentation update does not establish a fresh runtime or translation-quality test.

## Why format preservation matters

Translate the text, not the timestamp or cue identity. Review the output for names, speaker continuity, idioms, line length, RTL readability and styling. Structure and linguistic fidelity are separate quality dimensions.

## Developer resources

- [API reference](docs/api.md)
- [Architecture](docs/architecture.md)
- [Development guide](docs/development.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Evaluation plan](docs/EVALUATION.md)

The Python package and lockfile still use their historical identity. Package-level migration is intentionally deferred until the lockfile and deployment configuration can be tested together. No packaged desktop launcher or universal translation accuracy is promised.

## Privacy and data

Local providers keep model processing local when configured to use local endpoints. Remote OpenAI-compatible endpoints may receive subtitle text. Use only authorized subtitles. Do not redistribute copyrighted sample dialogue or translation artifacts without permission. The tracked sample files and job database require a separate provenance/privacy audit.

## Roadmap and contribution

See [ROADMAP.md](ROADMAP.md), [engineering instructions](AGENTS.md), [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md). New capabilities in the roadmap are planned, not shipped.

## License

[MIT](LICENSE) for original project code and documentation. Third-party dependencies and source data retain applicable rights.
