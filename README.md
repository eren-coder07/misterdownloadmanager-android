# Mister Download Manager for Android

<p align="center">
  <img src="docs/images/logo.png" alt="Mister Download Manager's logo" width="140">
</p>

<h3 align="center">The MDM download manager, on your phone. Free, no ads, no sign-up.</h3>

<p align="center">
  <a href="https://github.com/eren-coder07/misterdownloadmanager-android/releases/latest"><img src="https://img.shields.io/badge/Download-APK-2a78d6?style=flat-square&logo=android&logoColor=white" alt="Download the APK" height="34"></a>
</p>

This is a standalone Android port of
[Mister Download Manager](https://github.com/anefzaoui/misterdownloadmanager) (MDM 0.5.2), the
desktop download manager for Windows, Linux and macOS. The desktop app is untouched; this
repository adds a `NativeActivity` build around the same Rust code, so the phone runs the same
engine and the same interface.

## Install

1. Open the [latest release](https://github.com/eren-coder07/misterdownloadmanager-android/releases/latest).
2. Download `MDM-<version>-android-universal-arm32-arm64.apk`. It runs on every real phone and
   tablet, 32-bit or 64-bit, Android 8.0 or newer. The release also has smaller per-ABI APKs
   (`-arm64`, `-arm32`, `-x86_64` for emulators) and `SHA256SUMS.txt`.
3. Open the file and allow installs from your browser or file manager when Android asks, or run
   `adb install -r <file>.apk`.

Updates install over the previous version (same signing key).

## What works

- Downloads from URLs: batches, queues, scheduler, categories, checksums, RSS rules
- Torrents (magnet links and `.torrent` files, through librqbit)
- Debrid provider accounts
- Remote control: pair the phone with a desktop MDM over your network, or pair a second device
- 86 interface languages

Downloads are saved in the app's storage (`Android/data/io.github.anefzaoui.mdm/files`), which
file managers can open.

## Not yet

- The browser extension and the browser-like TLS connection (desktop only): paste links into MDM
  or send them through the remote control
- Tray, single-instance hand-over and the desktop folder pickers (the video extractor and RSS
  folders) have no Android counterpart

## If it closes or will not start

MDM reports its own crashes. The next time you open it, a screen shows the last crash report and
copies it to the clipboard. Use **Copy** or **Share**, then **Start MDM**. Please attach that
report to an [issue](https://github.com/eren-coder07/misterdownloadmanager-android/issues): it
names the device, the Android version and what the app logged.

## Build it yourself

You need the Android SDK (platform 36, build-tools 36), NDK 29.0.14206865, Rust with the
`aarch64-linux-android` and `armv7-linux-androideabi` targets, and `cargo-ndk`:

```sh
cargo install cargo-ndk --locked
cd android
./gradlew assembleRelease                      # universal APK
./gradlew assembleRelease -Pmdm.abis=arm64-v8a # one ABI
```

The APK lands in `android/app/build/outputs/apk/release/`. How the port works, and every build
option, is in [android/README.md](android/README.md). Releases are built by
[`android-release.yml`](.github/workflows/android-release.yml) on GitHub's runners.

## Credits and licence

MDM is by [Ahmed Nefzaoui](https://github.com/anefzaoui) and its contributors. This port keeps
its GPL-3.0-or-later licence: see [LICENSE](LICENSE) and [ATTRIBUTION.md](ATTRIBUTION.md). The
desktop project's own documentation is in [docs/](docs/).
