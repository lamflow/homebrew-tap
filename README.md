# LMFlow Homebrew Tap

[![CI](https://github.com/lmflow-ai/homebrew-tap/actions/workflows/ci.yml/badge.svg)](https://github.com/lmflow-ai/homebrew-tap/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/lmflow-ai/lmflow?label=lmflow)](https://github.com/lmflow-ai/lmflow/releases)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

Official [Homebrew](https://brew.sh/) tap for [LMFlow](https://github.com/lmflow-ai/lmflow) — the real-time multimodal and AI dataflow-graph engine (native `lmflow` CLI, C/C++ SDK, and built-in C++/FFmpeg kernel plugins).

## Installation

### Standard CLI + C/C++ SDK

```bash
brew tap lmflow-ai/tap
brew install lmflow
```

Or in a single command:

```bash
brew install lmflow-ai/tap/lmflow
```

### With FFmpeg Media Kernel Plugins

Includes `VideoDecode`, `AudioDecode`, `MediaCapture`, and related FFmpeg-backed plugins (depends on Homebrew `ffmpeg`):

```bash
brew install lmflow-ai/tap/lmflow-ffmpeg
```

*(Note: `lmflow` and `lmflow-ffmpeg` both install the `lmflow` executable and are mutually exclusive.)*

## Upgrading

```bash
brew update
brew upgrade lmflow
```

## Verify Installation & Install Plugins

```bash
lmflow --version
lmflow kernels --json

# Discover and install official out-of-tree AI & media plugins:
lmflow plugin search
lmflow plugin install lmflow-onnx
lmflow plugin install lmflow-ncnn
lmflow plugin install lmflow-whisper
lmflow plugin install lmflow-llama
lmflow plugin install lmflow-tts
```

## Using the C/C++ SDK with CMake

Headers (`include/lmflow/`), libraries (`lib/`), and CMake config packages (`lib/cmake/lmflow/`) are installed under the formula's `libexec` prefix:

```bash
cmake -S . -B build -DCMAKE_PREFIX_PATH="$(brew --prefix lmflow)/libexec"
```

## Supported Platforms

| Formula | macOS (`arm64`) | Linux (`x86_64`) | Linux (`aarch64`) |
| --- | :---: | :---: | :---: |
| `lmflow` | ✅ | ✅ | ✅ |
| `lmflow-ffmpeg` | ✅ | ✅ | — |

All tarballs are downloaded directly from official [LMFlow GitHub Releases](https://github.com/lmflow-ai/lmflow/releases) and verified against their release `SHA256SUMS.txt`.

## Maintainers

Regenerate formulas for a new LMFlow release from the main repository:

```bash
python3 scripts/generate_homebrew_formula.py \
  --version vX.Y.Z \
  --checksums SHA256SUMS.txt \
  --out /path/to/homebrew-tap/Formula/lmflow.rb

python3 scripts/generate_homebrew_formula.py \
  --version vX.Y.Z \
  --checksums SHA256SUMS.txt \
  --ffmpeg \
  --out /path/to/homebrew-tap/Formula/lmflow-ffmpeg.rb
```

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
