# atlas-039-regrader

**Decaying bits** · Degrade successive repeats with quantization.

![Atlas 039 Decaying bits CLAP editor with Crush, Erosion, Regen and Blend controls](docs/screenshot.png)

[More in Delay and echo](https://github.com/offlineartisan/gedk-atlas#delay-and-echo) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [igorski/regrader](https://github.com/igorski/regrader) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Tempo-synced delay whose repeats degrade in resolution

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-039-regrader/releases) page:

- **Linux (`x86_64`)**: `atlas-039-regrader-linux-x86_64.clap.tar.gz` — extract `atlas-039-regrader.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-039-regrader-macos-arm64.clap.tar.gz` — extract `atlas-039-regrader.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=39 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_039_regrader.so` to `atlas-039-regrader.clap`.
On macOS, package `target/release/libatlas_039_regrader.dylib` into `atlas-039-regrader.clap/Contents/MacOS/atlas-039-regrader`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
