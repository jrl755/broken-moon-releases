# Broken Moon Redux — Official Releases

A dark-fantasy 2D action-platformer beneath a shattered moon. Fight your way across eight cursed lands, claim Moon Blade Boons, and bring down the bosses guarding every realm.

This repository hosts official release downloads only. Source code is proprietary and not published here.

## Downloads

Grab the latest build for your platform from the **[Releases](https://github.com/jrl755/broken-moon-releases/releases)** page:

- **macOS (Apple Silicon, macOS 11.0+):** `BrokenMoon-<version>-arm64.dmg` (signed & notarized)
  - Open the `.dmg` and drag **BrokenMoon.app** into **Applications**.
- **Windows (64-bit):** `BrokenMoon-<version>-windows.zip`
  - Extract the archive and run `BrokenMoon.exe`.
- **Linux (x86_64, Ubuntu 22.04+ / Debian 12+ / glibc 2.35+):** `BrokenMoon-<version>-linux.tar.gz`
  - Extract (`tar -xzf BrokenMoon-*.tar.gz`) and run `./BrokenMoon/BrokenMoon`.

Every release package includes:
- `Broken_Moon_Instructions.txt` — Quick-start controls and tips
- `Broken_Moon_Manual.pdf` — Full 16-page illustrated player manual
- `LICENSE` — End-user license terms
- `THIRD_PARTY_LICENSES.txt` — Open-source runtime & font notices

## Verifying Downloads

Each release includes a `SHA256SUMS.txt` manifest:

```bash
# macOS / Linux
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
```

```powershell
# Windows (PowerShell)
Get-FileHash .\BrokenMoon-*.zip -Algorithm SHA256
```

## License

Copyright © 2026 Trashpanda Software LLC. All rights reserved.  
This repository contains distribution releases only; see `LICENSE` inside each release package for full terms.
