# Velocity Desktop

![Velocity Desktop](promo.jpg)

Velocity Desktop is the computer app for Velocity. It finds PlayStations on the local network, keeps a local console list, and gives you a place for the save library and backups.

This repository holds public install files only. Desktop source is open under MIT at [InertiaUX/velocity-desktop](https://github.com/InertiaUX/velocity-desktop).

## About

Velocity is a local-first PlayStation save manager. There are no Velocity accounts. Save files stay on the console, USB, or a folder you choose.

The PS5 manager dashboard stays at `http://<ps5-ip>:8888` after velocity-engine is running. Desktop is the computer control panel beside that dashboard.

Velocity is not affiliated with PlayStation or SIE.

## Download

Version **0.2.0**.

### macOS Apple Silicon

- [Velocity-Desktop-0.2.0-macOS-arm64.dmg](https://github.com/InertiaUX/velocity-desktop-releases/releases/download/v0.2.0/Velocity-Desktop-0.2.0-macOS-arm64.dmg)
- [Velocity-Desktop-0.2.0-macOS-arm64.zip](https://github.com/InertiaUX/velocity-desktop-releases/releases/download/v0.2.0/Velocity-Desktop-0.2.0-macOS-arm64.zip)

### macOS Intel

- [Velocity-Desktop-0.2.0-macOS-x86_64.dmg](https://github.com/InertiaUX/velocity-desktop-releases/releases/download/v0.2.0/Velocity-Desktop-0.2.0-macOS-x86_64.dmg)
- [Velocity-Desktop-0.2.0-macOS-x86_64.zip](https://github.com/InertiaUX/velocity-desktop-releases/releases/download/v0.2.0/Velocity-Desktop-0.2.0-macOS-x86_64.zip)

### Windows

- [Velocity-Desktop-0.2.0-windows-x64-setup.exe](https://github.com/InertiaUX/velocity-desktop-releases/releases/download/v0.2.0/Velocity-Desktop-0.2.0-windows-x64-setup.exe)

### Linux

- [Velocity-Desktop-0.2.0-linux-x64.AppImage](https://github.com/InertiaUX/velocity-desktop-releases/releases/download/v0.2.0/Velocity-Desktop-0.2.0-linux-x64.AppImage)
- [Velocity-Desktop-0.2.0-linux-x64.deb](https://github.com/InertiaUX/velocity-desktop-releases/releases/download/v0.2.0/Velocity-Desktop-0.2.0-linux-x64.deb)

### Checksums

- [SHA256SUMS](https://github.com/InertiaUX/velocity-desktop-releases/releases/download/v0.2.0/SHA256SUMS)

```sh
shasum -a 256 -c SHA256SUMS
```

On Linux, `sha256sum -c SHA256SUMS` works the same way.

A published Desktop build is an installer. It is not a recorded console or pairing result.

## Install on macOS

1. Download the `.dmg` for Apple Silicon or Intel.
2. Open it and drag **Velocity Desktop** to Applications.
3. Open the app. If macOS says the app cannot be opened because it is from an unidentified developer, Control-click the app, choose **Open**, then **Open** again.

The `.zip` is the same app if you would rather skip the disk image.

## Install on Windows

1. Download `Velocity-Desktop-0.2.0-windows-x64-setup.exe`.
2. Run it. Windows may ask for WebView2 if that runtime is missing.
3. Open Velocity Desktop from the Start menu.

## Install on Linux

AppImage:

1. Download `Velocity-Desktop-0.2.0-linux-x64.AppImage`.
2. Make it executable: `chmod +x Velocity-Desktop-0.2.0-linux-x64.AppImage`
3. Run it. The computer needs WebKitGTK.

Debian and Ubuntu can use `Velocity-Desktop-0.2.0-linux-x64.deb` instead.

Pairing on Linux also needs permission to open UDP 1006 and TCP 1004. Desktop asks for that permission when Pair starts if the signed-in user cannot bind those ports.

## After it is installed

Velocity Desktop talks to consoles on the local network. Pairing and save work still depend on the PlayStation and, for Data Transfer pairing, on a velocity-engine worker that can answer the Velocity API.

Engine downloads stay on [velocity-engine releases](https://github.com/InertiaUX/velocity-engine/releases/latest).
