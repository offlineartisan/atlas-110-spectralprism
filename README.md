# atlas-110-spectralprism

**Prism hold** · Freeze a sample and replay selected partials.

![Atlas 110 Prism hold CLAP editor with Position, Tune, Spread and Motion controls](docs/screenshot.png)

[More in Samplers and loops](https://github.com/offlineartisan/gedk-atlas#samplers-and-loops) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [johnoestmannmusic/SpectralPrism](https://github.com/johnoestmannmusic/SpectralPrism) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Phase-vocoder spectral freeze turning audio snapshots into MIDI-playable polyphonic drones

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-110-spectralprism/releases) page:

- **Linux (`x86_64`)**: `atlas-110-spectralprism-linux-x86_64.clap.tar.gz` — extract `atlas-110-spectralprism.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-110-spectralprism-macos-arm64.clap.tar.gz` — extract `atlas-110-spectralprism.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=110 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_110_spectralprism.so` to `atlas-110-spectralprism.clap`.
On macOS, package `target/release/libatlas_110_spectralprism.dylib` into `atlas-110-spectralprism.clap/Contents/MacOS/atlas-110-spectralprism`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
