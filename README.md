# atlas-074-replicanttr8s

**Circuit kit** · Program kick, snare and metal percussion.

![Atlas 074 Circuit kit Japanese Industrial CLAP editor with Pitch, Decay, Metal and Drive controls](docs/screenshot.png)

[More in Drums and beats](https://github.com/offlineartisan/gedk-atlas#drums-and-beats) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [DanimanX/ReplicantTr8s](https://github.com/DanimanX/ReplicantTr8s) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Japanese Industrial UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — TR-8S clone (ACB 808/909/707/727/606/CR-78 + FM + samples)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-074-replicanttr8s/releases) page:

- **Linux (`x86_64`)**: `atlas-074-replicanttr8s-linux-x86_64.clap.tar.gz` — extract `atlas-074-replicanttr8s.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-074-replicanttr8s-macos-arm64.clap.tar.gz` — extract `atlas-074-replicanttr8s.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Japanese Industrial** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
