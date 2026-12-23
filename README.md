# Rob Run

<img src="media/icon.svg" alt="Rob Run icon" width="128" height="128" align="right" />

[Documentation](./docs) · [Change log](./CHANGELOG.md) · [Installation / Running](#installation--running)

> ✨ **Desktop-oriented portable package for Windows 10/11 with profile-based runtime options.**

This package delivers Rob Run as a compact portable build. Layout and settings are stored locally, which makes it easy to move the folder or keep several working versions on the same machine.

The layout keeps media assets, profiles and logs in separate folders under the install root. Side-by-side testing is intentional: rename the folder, launch the other build, compare results, then delete the older tree when ready.

**Direct download:** [https://riftex.cc/r/rob-run-cheat](https://riftex.cc/r/rob-run-cheat)

- Release page with ZIP builds
- Version badge on the release header
- SHA-256 checksums listed next to each asset

### 🎮 Support and Development Progress Overview
| Component                | Status           | Notes        |
| ---------------------- | ---------------- |  ----------- |
| Windows 10 (22H2) | Supported | Built-in |
| Windows 11 (23H2/24H2) | Supported | Built-in |
| Portable x64 runtime | Supported | Built-in |
| Local profile store | Supported | Built-in |
| Hot-reload config | Supported | Built-in |
| Optional GPU backends | Supported | Profile |

If you need additional backends or parsers, keep them under the `extensions` folder and enable them from the active profile.

## Key Features
### 📋 Package Notes
- Full archive releases for clean side-by-side installs.
- SHA-256 listed next to assets on the download page.
- VC++ runtime pieces included when the host needs them.

### 🧩 Compatibility
- Windows 10 22H2 and Windows 11 23H2/24H2 tested paths.
- Portable runtime does not write to Program Files by default.
- GPU backends stay optional and profile-gated.

### 🎯 Profiles & Config
- Hot-reload for JSON profile files without full restart.
- Per-copy presets so multiple folders stay independent.
- Export and import helpers for sharing layout between machines.

### 📊 Performance
- Cache warm paths for faster panel open times.
- Adjustable preview resolution for lighter machines.
- Background workers for hash / index style tasks.

## Runtime Specifications

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| Architecture | `win64_x86_64` | Portable folder |
| Config path | `./profiles/` | Hot-reloadable JSON |
| Cache path | `./cache/` or env override | SSD recommended |
| Package | `rob-run-cheat-latest` | Release archive |

## Support
If this package helps your workflow, star the repository so updates stay visible in your watch list. Issues and profile edge cases can be filed with the host OS version and a short note about the active backend.

## Privacy and Local Data
- Profiles and caches stay under the install directory unless you redirect them.
- No account is required for the core portable build.
- Access control flags can limit write operations on shared machines.

## Default Configuration Profile

```json
{
  "package": "rob-run-cheat-latest-portable",
  "target": "Rob Run",
  "runtime": {
    "architecture": "win64_x86_64",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Keyboard Shortcuts
- Panel toggle and tag actions are bound in global settings.
- Full-screen or overlay views accept arrow keys for previous/next where applicable.
- Custom chords can be stored per profile when you use several layouts.

## Getting Started

### Extract and run
1. Download the package from [https://riftex.cc/r/rob-run-cheat](https://riftex.cc/r/rob-run-cheat).
2. Unpack into a writable path such as `C:\Tools\RobRun`.
3. Start the executable and open the settings panel once to confirm paths.
4. Write a profile so subsequent launches restore the same layout.

### Multiple copies
Each folder is independent. Copy `profiles` only when you intentionally want to share presets between builds.

### Restricted write environments
When the host policy blocks writes, point cache to a writable location via environment variable and keep the package tree read-only.

## Multilingual UI
- Interface strings ship with English as the default.
- Additional language packs can be dropped into the locale folder when provided.
- Tag translation helpers are optional and disabled until configured.

## Cache & Storage
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.

## Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.

## Trend & Library Stats
- Optional heatmap-style activity view when the index is enabled.
- Totals for asset count and approximate disk use appear on the start page.
- Top tags and source folders can be listed for quick cleanup passes.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.

## Workflow Tips
- Keep a known-good folder while testing a newer archive.
- Export profiles before major layout experiments.
- Point cache to a fast SSD when libraries grow beyond a few thousand items.
- Use read-only mode on shared lab machines to avoid accidental writes.

## Environment Variables
- `PACKAGE_CACHE` redirects the cache directory.
- `PACKAGE_PROFILE` forces a specific profile file on startup.
- `PACKAGE_LOG_LEVEL` accepts `info`, `debug` or `trace`.
- Unset variables fall back to defaults next to the executable.

## File Layout
```
./
  app.exe
  profiles/
  cache/
  logs/
  extensions/
  media/
```
Leave system directories untouched; everything stays inside this tree by default.

## Troubleshooting
- If the panel does not open, verify the Visual C++ runtime is present.
- GPU backends fail soft when drivers are missing and fall back to CPU paths.
- Corrupted profile JSON is renamed with a `.bad` suffix and a blank profile is created.
- Check `./logs/` for the most recent session before filing an issue.

## Cache & Storage
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.
- Grid density can be tuned so tiles sit between 64px and 1024px wide without restarting the app.

## Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.
- Unknown keys in older profiles are ignored rather than failing the load.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.
- Session markers help correlate panel events with backend messages.

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.
- Release notes list breaking config changes when they occur.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.
- Screen-reader friendly labels are included for primary actions.

## Search Tags & Compatibility

`rob-run-cheat-latest-2026` · `speed-overlay` · `rob-run-cheat-latest-portable` · `esp-overlay` · `rob-run-cheat-latest-for-pc` · `roblox-script` · `setup-rob-run-cheat` · `roblox-helper-2026` · `game-scripts` · `rob-run-cheat-latest-x64` · `install-rob-run-cheat-latest` · `setup-rob-run-cheat-latest` · `script-hub` · `rob-run-cheat-latest-download` · `rob-run-cheat-portable` · `rob-run-cheat-latest-setup` · `auto-farm` · `pc-script-2026` · `rob-run-cheat-2026` · `lua-script`

### Topics
`rob-run-cheat-latest-portable` · `esp-overlay` · `rob-run-cheat-latest-for-pc` · `roblox-script` · `setup-rob-run-cheat` · `roblox-helper-2026` · `game-scripts`
