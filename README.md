# Lingo Desktop App

Official release distribution for the Lingo desktop application.

## Releases

This repository hosts **two different types of releases** — check the tag prefix to tell them apart:

### Desktop app releases (`v<version>`)

Tags like `v0.1.0`, `v0.1.1`, etc. These are the Lingo desktop app bundles themselves:

- `Lingo_<version>_aarch64.dmg` — macOS Apple Silicon
- `Lingo_<version>_x64.dmg` — macOS Intel
- `Lingo_<version>_x64_en-US.msi` — Windows
- `*.sig` files — Tauri updater signatures
- `latest.json` — Tauri auto-updater manifest

**End users download from [Releases](../../releases) → latest `v*` tag.**

### FFmpeg binary mirror (`ffmpeg-<version>`)

Tags like `ffmpeg-8.1`, `ffmpeg-8.2`, etc. These are re-distributions of upstream FFmpeg
binaries used by the Lingo desktop CI to avoid hard-coupling the build to third-party
personal servers (`evermeet.cx`, `martin-riedl.de`, `gyan.dev`).

See [FFMPEG_MIRROR.md](./FFMPEG_MIRROR.md) for details, license notices, and upstream sources.

**End users should NOT download FFmpeg releases directly.** They are bundled inside
the desktop app DMG/MSI.

## Project

- **Source (private):** https://github.com/huuhoa143/Lingo
- **Issues:** please open issues in the source repository.

## License

- **Lingo app** — proprietary. See LICENSE in source repository.
- **FFmpeg binaries** — LGPL v2.1+ (see [FFMPEG_MIRROR.md](./FFMPEG_MIRROR.md) for upstream sources).
