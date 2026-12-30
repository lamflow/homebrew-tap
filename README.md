# LamFlow Homebrew Tap

[![CI](https://github.com/lamflow/homebrew-tap/actions/workflows/ci.yml/badge.svg)](https://github.com/lamflow/homebrew-tap/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/lamflow/lamflow?label=lamflow)](https://github.com/lamflow/lamflow/releases)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

Official [Homebrew](https://brew.sh/) tap for [LamFlow](https://github.com/lamflow/lamflow) ([Docs](https://lamflow.github.io/lamflow/) · [Studio](https://lamflow.github.io/studio/) · [Portal](https://lamflow.github.io/)) — the real-time multimodal and AI dataflow-graph engine (native CLI, C/C++ SDK, and built-in C++/FFmpeg kernel plugins).

> **Rebrand notice (v0.11.0 → v0.12.0):** The project renamed from **LMFlow** to **LamFlow**. Starting with `v0.12.0`, this tap publishes `lamflow` and `lamflow-ffmpeg`, and includes `formula_renames.json` so existing `lmflow` / `lmflow-ffmpeg` installs migrate automatically on `brew upgrade`.

## Installation

```bash
brew tap lamflow/tap
brew install lamflow
# or with FFmpeg media kernel plugins:
brew install lamflow/tap/lamflow-ffmpeg
```

*(Note: `lamflow` and `lamflow-ffmpeg` install the same CLI executable and are mutually exclusive.)*

## Upgrading

```bash
brew update
brew upgrade lamflow
```

## Verify Installation & Install Plugins

```bash
lamflow --version
lamflow kernels --json

# Discover and install official out-of-tree AI & media plugins:
lamflow plugin search
lamflow plugin install lamflow-onnx
lamflow plugin install lamflow-ncnn
lamflow plugin install lamflow-whisper
lamflow plugin install lamflow-llama
lamflow plugin install lamflow-tts
```

## Using the C/C++ SDK with CMake

Headers (`include/lamflow/`), libraries (`lib/`), and CMake config packages (`lib/cmake/lamflow/`) are installed under the formula's `libexec` prefix:

```bash
cmake -S . -B build -DCMAKE_PREFIX_PATH="$(brew --prefix lamflow)/libexec"
```

## Supported Platforms

| Formula | macOS (`arm64`) | Linux (`x86_64`) | Linux (`aarch64`) |
| --- | :---: | :---: | :---: |
| `lamflow` | ✅ | ✅ | ✅ |
| `lamflow-ffmpeg` | ✅ | ✅ | ✅ |

All tarballs are downloaded directly from official [LamFlow GitHub Releases](https://github.com/lamflow/lamflow/releases) and verified against their release `SHA256SUMS.txt`.

## Maintainers

Regenerate formulas for a new LamFlow (`v0.12.0+`) release from the main repository:

```bash
python3 scripts/generate_homebrew_formula.py \
  --version vX.Y.Z \
  --checksums SHA256SUMS.txt \
  --out /path/to/homebrew-tap/Formula/lamflow.rb

python3 scripts/generate_homebrew_formula.py \
  --version vX.Y.Z \
  --checksums SHA256SUMS.txt \
  --ffmpeg \
  --out /path/to/homebrew-tap/Formula/lamflow-ffmpeg.rb
```

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
