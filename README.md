<p align="center">
  <img src="banner.png" alt="ZeroStream" width="720" />
</p>

<h1 align="center">ZeroStream</h1>

<p align="center">
  <strong>Extension-driven streaming app for Android.</strong><br />
  An empty player by itself — install <em>extensions</em> and they power the
  Home, Search, Details and Player screens at runtime.<br />
  Rust <code>.zs</code> packages and CloudStream-style Kotlin plugins are both supported.
</p>

<p align="center">
  <a href="https://github.com/devfahim00/ZeroStream/releases"><img src="https://img.shields.io/github/v/release/devfahim00/ZeroStream?include_prereleases&sort=semver&label=Release&color=%2338BDF8&logo=github&style=flat-square" alt="Latest release" /></a>
  <a href="https://github.com/devfahim00/ZeroStream/releases/latest"><img src="https://img.shields.io/github/v/release/devfahim00/ZeroStream?label=Stable&color=%234ADE80&logo=github&style=flat-square" alt="Latest stable" /></a>
  <a href="https://github.com/devfahim00/ZeroStream/releases"><img src="https://img.shields.io/github/downloads/devfahim00/ZeroStream/total?label=Downloads&color=%2322D3EE&style=flat-square" alt="Total downloads" /></a>
  <a href="https://github.com/devfahim00/ZeroStream/releases"><img src="https://img.shields.io/github/downloads/devfahim00/ZeroStream/latest/total?label=Downloads%20%28latest%29&color=%2322D3EE&style=flat-square" alt="Latest downloads" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-7.0%2B%20%28API%2024%29-3DDC84?logo=android&logoColor=white&style=flat-square" alt="Android 7.0+" />
  <img src="https://img.shields.io/badge/Built%20with-Kotlin-7F52FF?logo=kotlin&logoColor=white&style=flat-square" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Extension%20engines-Rust%20%2B%20Kotlin-F74C00?logo=rust&logoColor=white&style=flat-square" alt="Rust + Kotlin engines" />
  <img src="https://img.shields.io/badge/UI-Material%20You-6200EE?style=flat-square" alt="Material You" />
  <img src="https://img.shields.io/badge/Channel-Pre--Release-orange?style=flat-square" alt="Pre-release channel" />
  <img src="https://img.shields.io/badge/Remote%20config-settings%20branch-22D3EE?style=flat-square" alt="Remote config" />
</p>

<p align="center">
  <a href="https://t.me/projectredfox"><img src="https://img.shields.io/badge/Telegram-projectredfox-26A5E4?logo=telegram&logoColor=white&style=flat-square" alt="Telegram" /></a>
  <a href="https://github.com/devfahim00/ZeroStream"><img src="https://img.shields.io/github/stars/devfahim00/ZeroStream?color=%23E3B341&style=flat-square" alt="Stars" /></a>
  <a href="https://github.com/devfahim00/ZeroStream"><img src="https://img.shields.io/github/forks/devfahim00/ZeroStream?style=flat-square" alt="Forks" /></a>
  <a href="https://github.com/devfahim00/ZeroStream/commits"><img src="https://img.shields.io/github/last-commit/devfahim00/ZeroStream?label=Last%20activity&color=%239CA3AF&style=flat-square" alt="Last activity" /></a>
</p>

<p align="center">
  <code>streaming</code>&nbsp;
  <code>android-app</code>&nbsp;
  <code>kotlin</code>&nbsp;
  <code>rust</code>&nbsp;
  <code>material-you</code>&nbsp;
  <code>extensions</code>&nbsp;
  <code>media-player</code>&nbsp;
  <code>remote-config</code>&nbsp;
  <code>in-app-updater</code>&nbsp;
  <code>ad-supported</code>&nbsp;
  <code>apk</code>
</p>

---

## Table of contents

- [About](#about)
- [Features](#features)
- [Download](#download)
- [Release channels](#release-channels)
- [Remote configuration](#remote-configuration)
- [What's new](#whats-new)
- [Tech stack](#tech-stack)
- [Project family](#project-family)
- [FAQ](#faq)
- [Community &amp; support](#community--support)
- [Contributing](#contributing)
- [Disclaimer](#disclaimer)

## About

**ZeroStream** is an extension-driven streaming app for Android. The app is an
empty player by itself — it ships no content and bundles no sources. Instead,
*extensions* loaded straight from extension repositories at runtime power its
Home, Search, Details and Player screens.

Two extension engines are supported:

- **Rust extensions** — compiled `.zs` packages executed by the built-in engine.
- **Kotlin extensions** — CloudStream-style compiled plugins.

This repository is the **public release hub**:

- Every public ZeroStream release (signed APK, one per Android ABI) is
  published under [Releases](https://github.com/devfahim00/ZeroStream/releases).
- The app's remote configuration — broadcast notices and the daily ad gate —
  is served from the [`settings` branch](https://github.com/devfahim00/ZeroStream/tree/settings)
  of this repository.

## Features

- **Extension-driven core** — the app ships zero content; everything browsable
  comes from user-installed third-party extensions.
- **Dual extension engines** — Rust `.zs` packages and CloudStream-style Kotlin
  plugins, installed straight from extension repositories.
- **Home / Search / Details / Player** — every screen is powered by the
  installed extensions.
- **Library** — watch history, favorites, downloads and custom collections.
- **Downloads** — background downloads with live progress, pause and resume;
  watch offline.
- **Player** — built-in player with a screen lock against accidental taps.
- **Search** — global search across installed extensions, with search history.
- **Security** — app lock and backup &amp; restore.
- **Material You** — Material 3 design with configurable appearance and theming.
- **In-app updater** — update channels (stable / pre-release); the updater
  automatically picks the APK matching your device's ABI.
- **Forced update gate** — when a new version is out, a dedicated full-screen
  page keeps every install current. No bypass, no stale clients.
- **Remote notices** — popup announcement cards (HTML body, banner image,
  action button) broadcast from this repository.
- **Daily ad gate** — one short ad per day in the built-in ad browser keeps
  ZeroStream free for everyone.

## Download

Grab the APK matching your device from the
[Releases page](https://github.com/devfahim00/ZeroStream/releases):

| File | For |
| ---- | --- |
| `ZeroStream-vX.Y.Z-arm64-v8a.apk` | Modern 64-bit phones — most users |
| `ZeroStream-vX.Y.Z-armeabi-v7a.apk` | Older 32-bit phones |
| `ZeroStream-vX.Y.Z-x86.apk` | x86 devices and emulators |
| `ZeroStream-vX.Y.Z-x86_64.apk` | x86_64 devices and emulators |

**Requirements**

- Android 7.0 (API 24) or newer.
- Permission to install unknown apps for the browser you download with.
- Extensions work on every ABI — pick the APK only for your device, not for
  the extensions you want.

## Release channels

ZeroStream ships on two channels, both published in
[Releases](https://github.com/devfahim00/ZeroStream/releases):

| Channel | What it is | Where |
| ------- | ---------- | ----- |
| **Stable** | Polished, finished releases | [Latest stable](https://github.com/devfahim00/ZeroStream/releases/latest) |
| **Pre-release** | Early access to the next version | [All releases](https://github.com/devfahim00/ZeroStream/releases) (marked *Pre-release*) |

- The in-app updater follows the channel matching your installed build
  (stable builds track stable, pre-releases track pre-releases).
- The forced update gate makes sure no install stays behind on either channel.

## Remote configuration

The app is remotely controlled from this repository — no app update needed.
Since v0.12.1-pre the configuration files live on the dedicated
[`settings` branch](https://github.com/devfahim00/ZeroStream/tree/settings)
(they are intentionally kept out of `main`, which stays a clean release hub):

| File | Controls |
| ---- | -------- |
| [`settings` → `notice.yml`](https://github.com/devfahim00/ZeroStream/blob/settings/notice.yml) | The popup notice card shown when the app opens |
| [`settings` → `settings.yml`](https://github.com/devfahim00/ZeroStream/blob/settings/settings.yml) | The daily ad gate (on/off, ad link, duration, prompt text) |

Edit a file on the `settings` branch and every install picks the change up on
the next app launch — usually within minutes (the raw content CDN caches for
about 5 minutes). Both files are documented line-by-line with comments.

## What's new

| Version | Channel | Highlights |
| ------- | ------- | ---------- |
| [v0.12.1-pre](https://github.com/devfahim00/ZeroStream/releases/tag/v0.12.1-pre) | Pre-release | Remote configuration (notices + ad gate) now served from the dedicated `settings` branch |
| [v0.12.0-pre](https://github.com/devfahim00/ZeroStream/releases/tag/v0.12.0-pre) | Pre-release | Forced update gate: updates always have the highest priority, dedicated full-screen update page with inline download, no bypass |
| [v0.11.1-pre](https://github.com/devfahim00/ZeroStream/releases/tag/v0.11.1-pre) | Pre-release | Notice dialog keeps the CLOSE button on screen no matter how long the notice is |
| [v0.11.0-pre](https://github.com/devfahim00/ZeroStream/releases/tag/v0.11.0-pre) | Pre-release | Daily ad gate with in-app ad browser and countdown |
| [v0.10.1](https://github.com/devfahim00/ZeroStream/releases/tag/v0.10.1) | Stable | Fix: crash when installing Kotlin extensions |
| [v0.10.0](https://github.com/devfahim00/ZeroStream/releases/tag/v0.10.0) | Stable | Kotlin extension engine (CloudStream-style plugins) alongside Rust |

See [Releases](https://github.com/devfahim00/ZeroStream/releases) for the
full history and per-release notes.

## Tech stack

- **App:** Kotlin, Material 3 / Material You, ViewBinding, ConstraintLayout,
  OkHttp, kotlinx.serialization.
- **Extension engines:** Rust (`.zs` packages) and Kotlin compiled plugins.
- **CI/CD:** GitHub Actions — every release builds four signed APKs
  (arm64-v8a, armeabi-v7a, x86, x86_64) and publishes them here automatically.

## Project family

| Repository | Purpose |
| ---------- | ------- |
| **ZeroStream** (this repo) | Public release hub: signed APKs, remote config on the `settings` branch |
| [zs-extension](https://github.com/devfahim00/zs-extension) | Official Rust-based extensions |
| [zs-kotlin-extension](https://github.com/devfahim00/zs-kotlin-extension) | Official Kotlin extensions |
| Source repository | Private — development, test builds and CI |

## FAQ

<details>
<summary><b>Which APK should I download?</b></summary>

`arm64-v8a` fits almost every modern phone. Use `armeabi-v7a` only on very old
32-bit devices, and `x86` / `x86_64` for emulators. The in-app updater always
picks the right APK for you automatically.
</details>

<details>
<summary><b>Why is the app asking me to update?</b></summary>

The forced update gate keeps every install on the latest version — it cannot
be skipped. This makes sure new features, fixes and remote-config changes
reach everyone. The update downloads and installs straight from the update
page.
</details>

<details>
<summary><b>What is the daily ad?</b></summary>

One short ad per day, opened inside the app's own ad browser with a countdown.
Watch it once and every feature stays unlocked for 24 hours. The maintainer
can turn it off or change it remotely at any time via `settings.yml`.
</details>

<details>
<summary><b>The app shows no content — is it broken?</b></summary>

No — ZeroStream ships no content by design. Open the **Extensions** tab,
install extensions from the official repositories (or any repository you
trust), and the Home, Search and Player screens come alive.
</details>

<details>
<summary><b>How do notices work?</b></summary>

A popup card can be broadcast to every install by editing `notice.yml` on the
`settings` branch. Dismissals are remembered per content — if the notice is
edited, users who dismissed the old version see the new one once.
</details>

## Community &amp; support

- Updates, news and support: **[t.me/projectredfox](https://t.me/projectredfox)**
- Bug reports and feedback: [Issues](https://github.com/devfahim00/ZeroStream/issues)

## Contributing

- Found a bug or have an idea? Open an
  [issue](https://github.com/devfahim00/ZeroStream/issues) — or reach out on
  [Telegram](https://t.me/projectredfox).
- Extension development happens in
  [zs-extension](https://github.com/devfahim00/zs-extension) and
  [zs-kotlin-extension](https://github.com/devfahim00/zs-kotlin-extension).
- Pull requests to this repository (release hub) are not accepted — it is
  managed by the release pipeline.

## Disclaimer

ZeroStream ships no content. Everything browsable comes from user-installed
third-party extensions; the project is not affiliated with any provider. The
maintainers of this app do not host, distribute or endorse any content that
third-party extensions may provide.

---

<p align="center">
  <sub>Built with Kotlin &amp; Rust. Released via GitHub Actions.</sub><br />
  <a href="https://t.me/projectredfox"><img src="https://img.shields.io/badge/Telegram-Join%20the%20channel-26A5E4?logo=telegram&logoColor=white&style=flat-square" alt="Telegram channel" /></a>
</p>
