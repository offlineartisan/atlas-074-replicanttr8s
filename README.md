# atlas-074-replicanttr8s

**Circuit kit** · Program kick, snare and metal percussion.

![Atlas 074 Circuit kit CLAP editor with Pitch, Decay, Metal and Drive controls](docs/screenshot.png)

[More in Drums and beats](https://github.com/offlineartisan/gedk-atlas#drums-and-beats) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [DanimanX/ReplicantTr8s](https://github.com/DanimanX/ReplicantTr8s) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — TR-8S clone (ACB 808/909/707/727/606/CR-78 + FM + samples)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-074-replicanttr8s/releases) page:

- **Linux (`x86_64`)**: `atlas-074-replicanttr8s-linux-x86_64.clap.tar.gz` — extract `atlas-074-replicanttr8s.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-074-replicanttr8s-macos-arm64.clap.tar.gz` — extract `atlas-074-replicanttr8s.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=74 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_074_replicanttr8s.so` to `atlas-074-replicanttr8s.clap`.
On macOS, package `target/release/libatlas_074_replicanttr8s.dylib` into `atlas-074-replicanttr8s.clap/Contents/MacOS/atlas-074-replicanttr8s`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
