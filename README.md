# ZeroStream

**ZeroStream** is an extension-driven streaming app for Android. The app is an
empty player by itself — Rust-based extensions (`.zs` packages) power its Home,
Search, Details and Player screens, loaded straight from extension repositories
at runtime.

This repository is the **public release hub**:

- Every public ZeroStream release (signed APK) is published under
  [Releases](https://github.com/devfahim00/ZeroStream/releases).
- `notice.yml` in this repository controls the announcement banner shown at
  the top of the app's Home screen.

## Download

Grab the latest `ZeroStream-vX.Y.Z-arm64-v8a.apk` from the
[Releases page](https://github.com/devfahim00/ZeroStream/releases/latest) and
install it on any arm64 Android 7.0+ device. Test builds are published in the
private source repository; only finished releases land here.

## Notices

Edit [`notice.yml`](./notice.yml) on `main` to broadcast a message to every
install — set `enabled: false` to hide it everywhere. The full field reference
lives as comments inside the file.

## Links

- Updates, news and support: [t.me/projectredfox](https://t.me/projectredfox)
- Extensions: [zs-extension](https://github.com/devfahim00/zs-extension)

## Disclaimer

ZeroStream ships no content. Everything browsable comes from user-installed
third-party extensions; the project is not affiliated with any provider.
