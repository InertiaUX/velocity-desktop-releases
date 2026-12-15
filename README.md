# Velocity Desktop

Velocity Desktop is the computer app for Velocity. It finds PlayStations on the local network, keeps a local console list, and gives you a place for the save library, processing, and backups.

This repository holds public install files only. Desktop source is open under MIT at [InertiaUX/velocity-desktop](https://github.com/InertiaUX/velocity-desktop).

## About

Velocity is a local-first PlayStation save manager. There are no Velocity accounts. Save files stay on the console, USB, or a folder you choose.

The PS5 manager dashboard stays at `http://<ps5-ip>:8888` after velocity-engine is running. Desktop is the computer control panel beside that dashboard.

Velocity is not affiliated with PlayStation or SIE.

## Download

Open [Releases](https://github.com/InertiaUX/velocity-desktop-releases/releases/latest) and take the file for this computer.

| Platform | File |
| --- | --- |
| macOS Apple Silicon | `Velocity-Desktop-<version>-macOS-arm64.dmg` |
| Windows x64 | `Velocity-Desktop-<version>-windows-x64-setup.exe` when that build is on the release |
| Linux x64 | `Velocity-Desktop-<version>-linux-x64.AppImage` when that build is on the release |

If you want to check the files, also download `SHA256SUMS`.

```sh
shasum -a 256 -c SHA256SUMS
```

On Linux, `sha256sum -c SHA256SUMS` works the same way.

A published Desktop build is an installer. It is not a recorded console or pairing result.

## Install on macOS

1. Download the `.dmg`.
2. Open it and drag **Velocity Desktop** to Applications.
3. Open the app. If macOS says the app cannot be opened because it is from an unidentified developer, Control-click the app, choose **Open**, then **Open** again.

This first public Mac build is Apple Silicon. An Intel Mac build is not on this release yet.

## Install on Windows

When a Windows installer is on the release:

1. Download the `-setup.exe` file.
2. Run it. Windows may ask for WebView2 if that runtime is missing.
3. Open Velocity Desktop from the Start menu.

## Install on Linux

When a Linux AppImage is on the release:

1. Download the `.AppImage`.
2. Make it executable: `chmod +x Velocity-Desktop-*-linux-x64.AppImage`
3. Run it. The computer needs WebKitGTK.

Pairing on Linux also needs permission to open UDP 1006 and TCP 1004. Desktop asks for that permission when Pair starts if the signed-in user cannot bind those ports.

## After it is installed

Velocity Desktop talks to consoles on the local network. Pairing and save work still depend on the PlayStation and, for Data Transfer pairing, on a velocity-engine worker that can answer the Velocity API.

Engine downloads stay on [velocity-engine releases](https://github.com/InertiaUX/velocity-engine/releases/latest).
