# Benno releases

Compiled downloads for Benno AI. This repository holds release assets only; it
contains no source code.

The app source stays in the private `nickpressler/benno-ai` (web and desktop) and
`nickpressler/benno-ios` (iPhone and iPad) repositories.

## Downloads

Get the files from [the Benno download page](https://benno-ai.vercel.app/download)
or from the [Releases](https://github.com/nickpressler/benno-releases/releases) page.

- **Windows 10/11 (64-bit):** `Benno-0.1.0-windows-x64-setup.exe` (release `v0.1.0`). Not code-signed yet: SmartScreen can ask for **More info → Run anyway**.
- **Ubuntu / Debian:** `Benno-0.1.0-amd64.deb` (release `v0.1.0`).
- **Linux portable:** `Benno-0.1.0-x86_64.AppImage` (release `v0.1.0`).
- **iPhone / iPad (iOS 26 or later):** `Benno-1.0-ios-unsigned.ipa` (release `ios-v1.0`). Unsigned: sign it with your Apple ID (Sideloadly, AltStore or Xcode) before installing.

Each installer is built by GitHub Actions from the private source repos. The
downloads are hosted here as GitHub Release assets, so no Vercel Blob quota
applies. GitHub allows assets up to 2 GB each.
