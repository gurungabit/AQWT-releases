# AQWT Releases

Prebuilt desktop binaries for **AQWT** (macOS, Windows, and Linux).

Download the latest build from the [**Releases**](https://github.com/gurungabit/AQWT-releases/releases) page. Starting with **v0.2.0**, AQWT checks for updates automatically and notifies you inside the launcher when a new version is available.

## Downloads

| Platform | Architecture | Package |
| --- | --- | --- |
| macOS 11+ | Apple Silicon (`arm64`) | `AQWT-macos-arm64.zip` |
| Windows 10/11 | x64 (`x86_64`) | `AQWT-windows-x64.zip` |
| Linux | x64 (`x86_64`) | `AQWT-linux-x64.tar.gz` |

## Quick Start

- **macOS**: Unzip `AQWT-macos-arm64.zip` and move `AQWT.app` to `/Applications`. If Gatekeeper blocks the unsigned app, run `xattr -dr com.apple.quarantine /Applications/AQWT.app`.
- **Windows**: Extract `AQWT-windows-x64.zip` and run `aqwt.exe` (single executable).
- **Linux**: Extract `tar -xzf AQWT-linux-x64.tar.gz` and run `./AQWT-linux-x64/aqwt`. Requires Vulkan/OpenGL graphics drivers and ALSA/PulseAudio/PipeWire audio.

## Verify Checksums

Each release includes a `SHA256SUMS.txt` file:

```bash
# macOS / Linux
shasum -a 256 -c SHA256SUMS.txt
# or: sha256sum -c SHA256SUMS.txt
```

## Credits

- **[Skua](https://github.com/auqw/Skua) and [auqw/Scripts](https://github.com/auqw/Scripts)**: quest steps in nine built-in story scripts (Brightoak, Fourth Dimensional Pyramid, Glacera, Kimberly, Lionfang, Poison Forest, Pyrewatch, Ravenloss, Temple of Doom) are adapted from `auqw/Scripts`, as are some map item IDs in the Brethwren reputation script.

Thanks to their authors and contributors. AQWT is not affiliated with or endorsed by these projects.
