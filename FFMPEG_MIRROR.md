# FFmpeg Binary Mirror

This repository re-distributes pre-built FFmpeg binaries from upstream sources so that
the Lingo desktop CI build can fetch a stable, auditable copy without depending on
third-party personal web servers.

## What lives here

Releases tagged `ffmpeg-<version>` (e.g. `ffmpeg-8.1`) contain:

| Asset | Target | Upstream source |
|---|---|---|
| `ffmpeg-<version>-macos-arm64.zip` | macOS Apple Silicon | [martin-riedl.de](https://ffmpeg.martin-riedl.de/) |
| `ffprobe-<version>-macos-arm64.zip` | macOS Apple Silicon | [martin-riedl.de](https://ffmpeg.martin-riedl.de/) |
| `ffmpeg-<version>-macos-x86_64.zip` | macOS Intel | [evermeet.cx](https://evermeet.cx/ffmpeg/) |
| `ffprobe-<version>-macos-x86_64.zip` | macOS Intel | [evermeet.cx](https://evermeet.cx/ffmpeg/) |
| `ffmpeg-<version>-windows-x86_64.zip` | Windows x64 | [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) |
| `*.sha256` | SHA-256 checksum | computed by mirror workflow |
| `versions.txt` | Metadata | upstream URLs + hashes + mirror date |

## Why we mirror

1. **Reproducible CI** — upstream URLs can change (e.g. `evermeet.cx` rolls releases
   forward without fixed tags). Pinning to our mirror means the build is stable across
   time, independent of upstream availability.
2. **Arch safety** — `evermeet.cx` only ships Intel (`x86_64`) builds; using it for
   `aarch64-apple-darwin` produces a DMG that crashes with `OSError: [Errno 86] Bad CPU
   type in executable` on Apple Silicon. Our mirror workflow enforces architecture
   checks per asset.
3. **No hot-linking** — keeps load off the upstream maintainers' personal servers.

## What we do NOT do

- ❌ **No re-signing.** We copy bytes verbatim from upstream. The martin-riedl.de arm64
  builds carry an Apple Developer ID signature by Martin Riedl (KU3N25YGLU); we preserve
  that as-is. Re-signing with a Lingo-specific Developer ID would require a paid Apple
  account and a separate workflow.
- ❌ **No modifications.** The binaries are byte-identical to what upstream published at
  the URL provided to the mirror workflow (verified via SHA-256).
- ❌ **No rebuild from source.** We are not rebuilding FFmpeg ourselves; just hosting.

## License

FFmpeg is licensed under **LGPL v2.1 or later** (with parts optionally under GPL v2+
depending on build flags).

- **Source:** https://git.ffmpeg.org/ffmpeg.git
- **Upstream license notice:** https://www.ffmpeg.org/legal.html
- **Upstream release notes:** https://www.ffmpeg.org/download.html

Each release on this repo includes a `versions.txt` with the exact upstream URL that
was mirrored, so LGPL compliance (providing access to source for users of the bundled
binary) is satisfied by the upstream links.

## How to refresh the mirror

1. Obtain upstream URLs for the new version:
   - macOS arm64: https://ffmpeg.martin-riedl.de/ → copy DL link for `ffmpeg.zip` and `ffprobe.zip`
   - macOS x86_64: https://evermeet.cx/ffmpeg/ → `ffmpeg-<version>.zip`, `ffprobe-<version>.zip`
   - Windows: https://www.gyan.dev/ffmpeg/builds/ → release-essentials zip (single archive with both)
2. Compute SHA-256 of each download:
   ```bash
   curl -sL "<url>" | shasum -a 256
   ```
3. Trigger the `mirror-ffmpeg` workflow with `workflow_dispatch`, providing the URLs
   and expected SHA-256 values as inputs.
4. The workflow verifies hashes, enforces arch, renames assets, and publishes a new
   `ffmpeg-<version>` release.
5. Update the Lingo CI (`lingo/scripts/download-ffmpeg.sh` and
   `lingo/.github/workflows/build-desktop.yml`) to point at the new mirror version.

## Trust anchors

macOS arm64 binaries (from martin-riedl.de) should have:
```
Authority=Developer ID Application: Martin Riedl (KU3N25YGLU)
Format=Mach-O thin (arm64)
Runtime=12.3 (hardened runtime enabled)
```

Verify after downloading:
```bash
codesign --display --verbose=2 ffmpeg 2>&1 | grep -E 'Authority|Format|Runtime'
```
