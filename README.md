# RecoPS4

**RecoPS4 is a fork of [RecompLauncher](https://github.com/elripalda/RecompLauncher), the PC recomp launcher by [Ripalda](https://github.com/elripalda).**

<p align="center"><img src="docs/images/banner.jpg" alt="RecompLauncher v0.95 Beta 1: every recomp, all in one place. Windows, macOS, Linux and Android." width="100%"></p>
<p align="center">
  <a href="https://github.com/elripalda/RecompLauncher/releases/latest"><b>Download RecompLauncher (upstream)</b></a> ·
  <a href="https://recomplauncher.com">recomplauncher.com</a> ·
  <a href="https://discord.gg/FUzqGM2cvf">Discord</a>
</p>

<p align="center">
  <a href="https://github.com/elripalda/RecompLauncher/releases/latest"><img src="docs/images/platforms/windows.svg" alt="Windows 10 or 11"></a>
  <a href="https://github.com/elripalda/RecompLauncher/releases/latest"><img src="docs/images/platforms/macos.svg" alt="macOS on Apple Silicon"></a>
  <a href="https://github.com/elripalda/RecompLauncher/releases/latest"><img src="docs/images/platforms/linux.svg" alt="Linux: AppImage, deb or Arch"></a>
  <a href="https://recomplauncher.com/get"><img src="docs/images/platforms/android.svg" alt="Android 8 or newer"></a>
</p>

<p align="center">
  <a href="https://github.com/ThatGirlLeyley/RecoPS4/stargazers"><img src="https://img.shields.io/github/stars/ThatGirlLeyley/RecoPS4?style=flat&color=34f2e8&label=Stars" alt="Stars"></a>
  <a href="https://github.com/elripalda/RecompLauncher/releases"><img src="https://img.shields.io/github/downloads/elripalda/RecompLauncher/total?style=flat&color=34f2e8&label=Downloads" alt="Downloads"></a>
  <a href="https://github.com/elripalda/RecompLauncher/releases"><img src="https://img.shields.io/github/v/release/elripalda/RecompLauncher?include_prereleases&style=flat&color=34f2e8&label=Latest" alt="Latest version"></a>
</p>

<p align="center">
  <b>English</b> · <a href="README.el.md">Ελληνικά</a> · <a href="README.ja.md">日本語</a> · <a href="README.vi.md">Tiếng Việt</a>
</p>

---

RecoPS4 is its own copy of the launcher in this repository. It runs on its own and does not
need RecompLauncher installed. Like RecompLauncher, it finds, installs, updates and plays PC
recomps: native PC versions of console games, made by their developers from the original
game. You bring your own copy of the game and the launcher sets it up.

## How RecoPS4 works

- **Separate app:** RecoPS4 is built from the source in this repository. It is a Tauri app
  with a Rust core in `src-tauri/` and a window in `ui/`. You do not need RecompLauncher to
  build or run it.
- **Run it from source:** you need Rust 1.90 or newer, Node.js 20 or newer and CMake. Then
  run `npm ci` and `npm run dev`. The full steps are in
  [docs/BUILDING.md](docs/BUILDING.md).
- **No builds of its own yet:** RecoPS4 has no release builds yet. Until it does, the
  download links and release badges on this page go to the original RecompLauncher releases.
- **Same code for now:** RecoPS4 currently has RecompLauncher's code with no PS4-specific
  changes yet. It still uses the recomplauncher.com catalog and services. It still shows the
  RecompLauncher name and uses the same app ID.

## What's in it

- **Catalog:** every recomp on recomplauncher.com, with screenshots, what it needs and how it
  runs for other players.
- **Coming Soon:** the recomps on the way. Save one and the launcher tells you when it comes
  out (by email too when you're signed in), and
  Request a Recomp to ask for a project on GitHub or GitLab.
- **Install and update in one click,** straight from the developer's own GitHub release. Every
  download is checked against GitHub's checksum.
- **Easy Setup:** point it at your disc image or game folder and it does the rest, for the
  recomps that support it.
- **Versions:** games with more than one recomp show once, and you can switch between
  versions or keep a few side by side.
- **Saves:** backups before every update, and cloud saves with a free account.
- **Big Picture mode:** a full-screen view for a controller and a TV.
- **Looks:** CRT and other screen effects, per game.
- **Player reports:** see how a recomp runs for people before you install it, and add your
  own.
- **Verified developers:** follow the people making the recomps you like and hear when they
  put out something new.

## A look around

<table>
  <tr>
    <td width="50%"><img src="docs/images/home.jpg" alt="Home"><p align="center"><b>Home</b></p></td>
    <td width="50%"><img src="docs/images/discover.jpg" alt="Catalog"><p align="center"><b>Catalog</b></p></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/game.jpg" alt="Game Page"><p align="center"><b>Game Page</b></p></td>
    <td width="50%"><img src="docs/images/easy-setup.jpg" alt="Easy Setup"><p align="center"><b>Easy Setup</b></p></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/settings.jpg" alt="Game Settings"><p align="center"><b>Game Settings</b></p></td>
    <td width="50%"><img src="docs/images/library.jpg" alt="Library"><p align="center"><b>Library</b></p></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/saves.jpg" alt="Cloud Saves"><p align="center"><b>Cloud Saves</b></p></td>
    <td width="50%"><img src="docs/images/achievements.jpg" alt="Achievements"><p align="center"><b>Achievements</b></p></td>
  </tr>
</table>

<p align="center"><img src="docs/images/bigpicture.jpg" alt="Big Picture Mode" width="100%"></p>
<p align="center"><b>Big Picture Mode</b></p>

## Get it

RecoPS4 has no builds of its own yet. The download links and release badges below go to the original RecompLauncher releases.

Windows 10 or 11, 64-bit. Initial macOS support targets Apple Silicon: see the
[Mac build and test-artifact instructions](docs/BUILDING.md#macos-initial-apple-silicon-support).
Mac test builds support native Mac games packaged as ZIP, DMG, RAR or 7z and are not Apple-notarized releases. If macOS blocks the first launch because it cannot verify the developer, follow the [Mac first-launch
steps](docs/TROUBLESHOOTING.md#macos-cannot-verify-the-developer).

Arch Linux x86_64 has a native `.pkg.tar.zst` build: see the
[Arch package instructions](packaging/arch/README.md) for building and installing it with pacman.

NixOS and Nix (x86_64): `nix run github:elripalda/RecompLauncher`, or see the
[Nix
instructions](packaging/nix/README.md) to install it with your system.

Download the setup file from [Releases](https://github.com/elripalda/RecompLauncher/releases/latest)
and run it. While the beta is new, Windows may say "Windows protected your PC". Click
**More info**, then **Run anyway**. Each release lists its file's SHA-256 so you can check you
have the real one.
In **Settings > General > When you close the window**, **Close to tray** controls whether
closing the window keeps the launcher in the system tray. Turn it off to exit the launcher
and its background work when you close the window. **Quit RecompLauncher** always exits.
The setting is also available in Big Picture mode.
It is off by default for new installations;
existing saved choices are kept. Games already running keep playing.

**Settings > General > Starting up > Start with your PC** starts the launcher when you sign
in, waiting in the system tray. The entry goes in your system's own startup list (Startup apps
on Windows, Autostart on KDE Plasma and GNOME, Login Items on a Mac), so you can turn it off
there too. The Flatpak asks your desktop through its Background portal. On a Mac (macOS 13 or
newer) the window opens at login instead. It is off by default and also in Big Picture mode.

## No game files

RecoPS4 has no game files and never downloads any.
Every recomp comes from its developer's
GitHub, and you set it up with your own copy of the game.

## Found a bug? Have an idea?

The quickest way is **Settings > Beta** in the launcher. It goes straight to the developer and can
include your PC's details. You can also post in the [Discord](https://discord.gg/FUzqGM2cvf) or
[open an issue](https://github.com/ThatGirlLeyley/RecoPS4/issues/new/choose) here.

If a game crashes, send the log from the crash screen. Every one helps.

## Making a recomp?

Add a `recomplauncher.json` to your release and players get one-click setup, your settings inside
the launcher, and Big Picture mode support.
The guide is in [docs/DEVELOPERS.md](docs/DEVELOPERS.md),
with examples in [docs/examples](docs/examples). [docs/ADD-SUPPORT.md](docs/ADD-SUPPORT.md) is the
checklist for adding support to a recomp.
Shipping an Android build? See [docs/ANDROID.md](docs/ANDROID.md).

## Source code
The full source of the launcher is here: the Rust core in `src-tauri/` and the window in `ui/`. You
can read exactly what it does, or build it yourself with the steps in
[docs/BUILDING.md](docs/BUILDING.md). It's licensed under the GPL v3 ([LICENSE](LICENSE)).

## ⭐ Star History

<a href="https://www.star-history.com/?repos=ThatGirlLeyley%2FRecoPS4&type=date&legend=top-left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=ThatGirlLeyley/RecoPS4&type=date&theme=dark&legend=top-left" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=ThatGirlLeyley/RecoPS4&type=date&legend=top-left" />
    <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=ThatGirlLeyley/RecoPS4&type=date&legend=top-left" />
  </picture>
</a>

## About

RecompLauncher was made by [Ripalda](https://github.com/elripalda). RecoPS4 is a fork by
[ThatGirlLeyley](https://github.com/ThatGirlLeyley). If you'd like to support the original project: [Ko-fi](https://ko-fi.com/recomp).

RecoPS4 is based on RecompLauncher by Ripalda and is free to download and use. It isn't affiliated with or endorsed by any game's makers or platform holders.
