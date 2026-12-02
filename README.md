# Lilt — releases

Downloads and the landing page for **Lilt**, a floating lyrics widget for Windows and Linux.

- **Landing page:** https://nk12kumar.github.io/lilt-releases/
- **Latest release:** https://github.com/nk12Kumar/lilt-releases/releases/latest

| File | What it is |
| --- | --- |
| `Lilt-Setup.exe` | Installer for Windows 10/11 (64-bit). Per-user, no admin password. |
| `Lilt-Portable.exe` | The same app as a single file — no install, no registry, delete it when done. |
| `lilt-extension.zip` | Optional browser add-on for exact YouTube sync. Unzip, then load it in Chrome/Edge. |

Source code lives in a private repository. Lyrics come from [LRCLIB](https://lrclib.net); translations from MyMemory.

## Requirements

- Windows 10 or 11, 64-bit (WebView2 is already present on both).
- Linux: MPRIS over D-Bus, WebKitGTK 4.1. Build from source with `npm install && npm run tauri build`.
