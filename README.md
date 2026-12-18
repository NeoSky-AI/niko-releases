# Niko releases

Downloads and update files for **Niko by NeoSky AI**, the personal AI agent for your desktop.

This repository holds published builds only. The installed app checks it for updates, and the install guide downloads from it. You don't need a GitHub account to download anything here.

## Download

Get the newest version from the [latest release](https://github.com/NeoSky-AI/niko-releases/releases/latest).

| Platform               | File                     |
| ---------------------- | ------------------------ |
| Mac with Apple silicon | `niko-arm64.dmg`         |
| Mac with Intel         | `niko-x64.dmg`           |
| Windows x64            | `niko-Setup-x64.exe`     |
| Linux x64 (preview)    | `niko-linux-x64.flatpak` |

Mac needs macOS 14 or later. Windows needs Windows 11 on an Intel or AMD x64 PC; a local assistant also needs WSL 2, which the installer offers to set up. Windows on Arm isn't supported.

On a Mac, you can also install from Terminal:

```sh
(
  installer="$(mktemp)" || exit
  trap 'rm -f "$installer"' EXIT
  curl -q --proto '=https' --tlsv1.2 -fsSL https://github.com/NeoSky-AI/niko-releases/releases/latest/download/niko-install.sh -o "$installer" && /bin/sh "$installer"
)
```

On Windows, you can also install from PowerShell. Use a normal window, not **Run as administrator**:

```powershell
irm https://github.com/NeoSky-AI/niko-releases/releases/latest/download/niko-install.ps1 | iex
```

Step-by-step instructions are in the [install guide](https://niko.neoskyai.com/docs/get-started/install-desktop/).

## Updates

Niko on a Mac or Windows updates itself. It checks this repository when it starts and every six hours, downloads new versions in the background, and installs them when Niko is idle or when you choose **Restart to update**. Your settings and data are kept.

The Linux bundle doesn't update itself. Download and install the next bundle.

## Check a download

Each release lists SHA-256 checksums in `SHA256SUMS` (Apple silicon Mac), `SHA256SUMS-darwin-x64` (Intel Mac), `SHA256SUMS-win32-x64` (Windows) and `SHA256SUMS-linux-x64` (Linux). To check a file:

```sh
shasum -a 256 niko-arm64.dmg
```

On Windows, use `Get-FileHash niko-Setup-x64.exe` in PowerShell.

Compare the result with the matching line in the checksum file. Mac apps are signed with an Apple Developer ID and notarized by Apple. The Windows installer is signed through Microsoft Artifact Signing; Windows shows **Mark Chiles**, NeoSky AI's owner, as the publisher.

## Help and feedback

- Documentation: [niko.neoskyai.com/docs](https://niko.neoskyai.com/docs/)
- [Terms](https://niko.neoskyai.com/terms) · [Privacy](https://niko.neoskyai.com/privacy)

Please don't open issues or pull requests here. This repository is updated automatically by Niko's release process.

© NeoSky AI
