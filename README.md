# RecoPS4

**RecoPS4 (RecompStore PS4) is a homebrew app store for jailbroken PlayStation 4 consoles, in the spirit of [RecompStore](https://recompstore.com) for PS5.** It installs and updates native PS4 homebrew packages (games and recomps, emulators, apps and tools), checks GitHub releases for newer versions, launches what you installed and removes it again.

**No game files are hosted here.** Each app is downloaded from its developer's own GitHub release, checked against GitHub's SHA-256 digest when one is published, and handed to the console's package installer.

> **Repository note:** The source code for this PS4 app is on the developer's PC. This repository still holds the old RecompLauncher fork files. The PS4 app source will replace them soon.

| | |
|---|---|
| Title | RecompStore PS4 |
| Title ID | `RECM00001` |
| Content ID | `IV0000-RECM00001_00-RECOMPSTORE00000` |
| Version | 1.0.0 |
| License | GPL-3.0-or-later |

## What it does

- **Games, Emulators, Apps and Tools tabs**, each with its own list from the catalog. The bundled catalog has 87 items: 21 games and recomps, 27 emulators, 22 apps and 17 tools. Each item was checked for a real `.pkg` release on GitHub.
- **Item pages** with the summary, author, source repository, title ID, release version and an install, update or open button. Games that need your own copy show a **Your game files** step with copy instructions.
- **Install and update** from GitHub releases: the store finds the newest release, picks the `.pkg` file, downloads it to `/data/RecompStorePS4/downloads`, checks the SHA-256 digest when one is published, and hands it to the console installer. Installs show up under **Notifications > Downloads** and then on the PS4 home screen.
- **Install queue:** while one install runs, press Cross on more items to add them to the queue. The store downloads and installs them one by one. Cancelling the active download starts the next item.
- **Library tab** lists installed apps with version and install date. You can open them, delete them with a confirmation dialog, and check for updates with Triangle.
- **Settings tab:** catalog source and refresh, privilege status, update check and about text. A remote `catalog.json` can be loaded over HTTPS from the URL in `/data/RecompStorePS4/config.json`.
- **Error hints:** common PS4 error codes show a short hint about what went wrong.
- **Controller only:** D-pad, Cross, Circle, Square, Triangle, L1/R1. The light bar follows the selected tab. Options exits to the home screen.
- **Log:** `/data/RecompStorePS4/recompstore.log`.

## Requirements

- A jailbroken PS4 with **GoldHEN 2.3 or newer**. The store leaves its sandbox with the GoldHEN SDK syscall, or with the Itemzflow credential helper as a fallback. Without these, the store can still browse the catalog, but installs and launches report that the console did not grant the rights.
- A network connection (direct or through the console's proxy setting).
- Emulators need your own ROMs or game files and BIOS. Recomps and games need your own copy of the game.

## Install

Build the package (below), then either:

- copy `dist/IV0000-RECM00001_00-RECOMPSTORE00000.pkg` to a USB drive and install it with the GoldHEN Package Installer, or
- send it to the console with Remote Package Installer, or
- FTP it to the console (for example to `/data/pkg`) and install it from there.

The package is fake-signed with the OpenOrbis toolchain, like every homebrew PKG.

## Controls

| Screen | Buttons |
|---|---|
| Store tabs (Games, Emulators, Apps, Tools) | D-pad move, **Cross** open item, **L1 / R1** change tab |
| Item page | **Cross** install / update / open (or cancel while downloading), **Square** delete or cancel download, **Circle** back |
| Library | Up / Down select, **Cross** open, **Square** delete, **Triangle** check for updates |
| Settings | Up / Down select, **Cross** run the action, **L1 / R1** change tab |
| Dialog | **Cross** confirm, **Circle** cancel |

## Build

### Windows (PowerShell)

Needs:

1. [OpenOrbis PS4 Toolchain](https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain/releases) v0.5.4, extracted somewhere (contains `bin/windows`, `include`, `lib`, `link.x`).
2. LLVM/Clang 18 for Windows (contains `clang++.exe` and `ld.lld.exe`).
3. .NET Core 3.1 runtime (x64) for `PkgTool.Core.exe`.

```powershell
.\build.ps1 -Toolchain C:\tools\OpenOrbis\PS4Toolchain `
            -LlvmDir  C:\tools\llvm\bin `
            -DotnetRoot C:\tools\dotnet
```

Output:

- `dist/IV0000-RECM00001_00-RECOMPSTORE00000.pkg` - installable package
- `build/RecompStorePS4.elf` - linked ELF
- `build/RecompStorePS4.oelf` - fSELF object (before `eboot.bin`)

Optional: `-CatalogUrl "https://example.com/catalog.json"` bakes in the default remote catalog URL (same as `CATALOG_URL=...` in the Makefile).

### Linux, WSL, macOS

```sh
export OO_PS4_TOOLCHAIN=/path/to/OpenOrbis/PS4Toolchain
make            # PS4 package
make elf        # only build/RecompStorePS4.elf
make host       # host preview binary build/rs_host
make test       # unit tests for the core logic
make clean
```

`PkgTool.Core` must find the .NET runtime (`DOTNET_ROOT` on Linux). On macOS the Makefile uses `/usr/local/opt/llvm/bin` for clang and ld.lld.

### Host preview (no PS4 needed)

`make host` (or any g++/clang++ build of the same sources with `-DHOST_BUILD`) builds a standalone binary that renders the same UI into a 1920x1080 frame and writes it as a BMP, driven by scripted button presses:

```sh
RS_ASSETS_DIR=assets RS_DATA_DIR=.host-data \
RS_PRESS="2:r1;4:r1;6:cross" RS_DUMP="7:/tmp/item.bmp" RS_EXIT_FRAME=8 \
./build/rs_host
```

- `RS_PRESS` - `frame:button[+button]` pairs separated by `;` (buttons: up, down, left, right, cross, circle, square, triangle, l1, r1, options)
- `RS_DUMP` - `frame:file.bmp` pairs; the frame is written after rendering
- `RS_EXIT_FRAME` - exit after this frame
- `RS_FAKE_JOB` - seed an active job for screenshots: `download:<item id>:<0..1>`, `verify:<item id>`, `install:<item id>`, `updates:<item id>`, `catalog:<item id>`
- `RS_FAKE_UPDATES` - `item-id:tag;item-id:tag` marks updates available
- `.host-data/library.json` seeds the Library tab

`tools/preview.ps1` runs a set of these scenarios and writes PNGs to `build/preview/`.

## Catalog and data files

The bundled catalog is `assets/catalog.json`, installed to `/app0/assets/catalog.json`. A remote catalog URL can be set in `/data/RecompStorePS4/config.json`. Files on the PS4:

| Path | Purpose |
|---|---|
| `/app0/assets/catalog.json` | bundled catalog |
| `/app0/assets/fonts/` | Figtree, Onest, JetBrains Mono (SIL OFL, license files included) |
| `/data/RecompStorePS4/recompstore.log` | log |
| `/data/RecompStorePS4/library.json` | installed apps known to the store |
| `/data/RecompStorePS4/config.json` | optional `catalog_url` |
| `/data/RecompStorePS4/catalog.json` | downloaded remote catalog |
| `/data/RecompStorePS4/downloads/` | downloaded `.pkg` files (kept after install) |
| `/data/RecompStorePS4/fonts/` | copy of the fonts |

If an old catalog list still shows after an update, delete `/data/RecompStorePS4/catalog.json` and restart the store.

## ⭐ Star History

<a href="https://www.star-history.com/?repos=ThatGirlLeyley%2FRecoPS4&type=date&legend=top-left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=ThatGirlLeyley/RecoPS4&type=date&theme=dark&legend=top-left" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=ThatGirlLeyley/RecoPS4&type=date&legend=top-left" />
    <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=ThatGirlLeyley/RecoPS4&type=date&legend=top-left" />
  </picture>
</a>

## About

RecoPS4 is a homebrew app store for jailbroken PS4 consoles, inspired by [RecompStore](https://recompstore.com) for PS5 by [Ripalda](https://github.com/elripalda). It is free software under the GPL-3.0-or-later ([LICENSE](LICENSE)). It isn't affiliated with or endorsed by Sony or any game's makers.
