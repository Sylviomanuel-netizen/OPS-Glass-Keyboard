![OPS GLASS — BLACKARCH OPS Keyboard](art/ops-glass-hero.png)

<h1 align="center">OPS GLASS</h1>
<p align="center"><strong>BLACKARCH OPS KEYBOARD · An OPS Terminal companion</strong></p>
<p align="center"><img src="art/ops-glass-icon.png" width="112" alt="OPS GLASS icon"></p>
<p align="center">
  <img alt="Development alpha" src="https://img.shields.io/badge/STATUS-ALPHA-101015?style=for-the-badge&amp;logo=android&amp;logoColor=55EFDD">
  <img alt="Android" src="https://img.shields.io/badge/ANDROID-101015?style=for-the-badge&amp;logo=android&amp;logoColor=55EFDD">
  <img alt="GPL 3.0" src="https://img.shields.io/badge/CODE-GPL--3.0-101015?style=for-the-badge&amp;logo=gnu&amp;logoColor=FF3955">
  <img alt="OPS Terminal companion" src="https://img.shields.io/badge/OPS_TERMINAL-COMPANION-101015?style=for-the-badge&amp;logo=gnubash&amp;logoColor=55EFDD">
</p>

[Español](README.es.md) · [Roadmap](ROADMAP.md) · [Security](SECURITY.md) · [OPS Terminal](https://github.com/Sylviomanuel-netizen/OPS-Terminal) · [OPS Keyboard](https://github.com/Sylviomanuel-netizen/OPS-Keyboard)

OPS GLASS is an independent Android keyboard prototype designed to complement OPS Terminal. Its Aurora appearance uses cyan, turquoise and dark glass-inspired surfaces. It is a separate project from [OPS Keyboard](https://github.com/Sylviomanuel-netizen/OPS-Keyboard).

> **ALPHA · DEVELOPMENT SNAPSHOT** — A HeliBoard-based `0.1.1-alpha` debug APK was built as reported by the operator. The source archive here was reconstructed from the pinned upstream source and recorded transformations; the new launcher icon is a later, **unbuilt and untested** branding change. The published source has not been independently built or device-tested. No APK is published here.

## 01 / Project at a glance

| **FIELD** | **DETAILS** |
|:---|:---|
| App | OPS GLASS |
| Development package | `org.blackarchops.glass.debug` |
| Source version | `0.1.1-alpha`, version code `2` |
| Foundation | [HeliBoard 4.2](https://github.com/HeliBorg/HeliBoard), commit `0c60dffb03a4e2e7a37cb82210f5299f93c03979` |
| Companion | [OPS Terminal](https://github.com/Sylviomanuel-netizen/OPS-Terminal) |
| Identity | Cyan glass, black and red accents |
| Credits | Juan Favela · SOL (AI assistance); maintained by BLACKARCH OPS |

## 02 / Aurora prototype

The alpha adds an Aurora palette, rounded keys, borders and OPS GLASS spacebar branding. It requests an alpha-capable IME window with a fallback, but what appears behind a keyboard depends on Android, the underlying app and device compositor. Visual appearance, touch handling, insets, accessibility and transparency remain to be validated for this source snapshot.

The separate [OPS Keyboard](https://github.com/Sylviomanuel-netizen/OPS-Keyboard) project uses a different Simple Keyboard foundation. A historical [Hacker's Keyboard compatibility experiment](source/ops-glass-hacker-0.2.0-alpha-source.zip) is preserved separately. The operator reported that its spacebar was obscured; it is not a stable release.

## 03 / Source and build

The complete reconstructed source is available as [ops-glass-0.1.1-alpha-source.zip](source/ops-glass-0.1.1-alpha-source.zip), with upstream license files and notices included. SHA-256:

```text
d8865854cb295cff84ded574d0559bd908f9e6d654ab3160667d64862b32a19f  ops-glass-0.1.1-alpha-source.zip
```

The historical compatibility experiment is available separately as [ops-glass-hacker-0.2.0-alpha-source.zip](source/ops-glass-hacker-0.2.0-alpha-source.zip); its SHA-256 is `d486023d32433bdbfcec3c6ba4a0b0af81be235b0bff55e0cbc6c720db355b82`. It is based on Hacker's Keyboard 1.41.1, retains its Apache-2.0 license and excludes the upstream voice JAR from the build.

The source uses JDK 17, Android SDK API 37, Gradle 9.7.1 and NDK `28.0.13004108`. After reviewing SDK licenses and installing required components in an appropriate SDK environment:

```bash
unzip source/ops-glass-0.1.1-alpha-source.zip
cd ops-glass-0.1.1-alpha
./gradlew assembleDebug
```

The new icon and public archive need a fresh build. Do not publish private signing keys or assume this source reproduces any previous binary. See [validation](docs/VALIDATION.md).

## 04 / Privacy and security

The operator-reported alpha merged manifest declared user dictionary read/write, boot completed and vibration permissions. It did not declare internet, microphone or contacts permissions. Upstream clipboard and gesture-data providers and other data-handling paths still require review; this is not a complete privacy or security audit. See [SECURITY.md](SECURITY.md).

## 05 / Credits and license

Based on [HeliBoard](https://github.com/HeliBorg/HeliBoard), itself derived from OpenBoard and AOSP LatinIME. The source archive preserves upstream copyright notices and GPL-3.0, Apache-2.0 and CC BY-SA 4.0 license texts where applicable. See [LICENSE](LICENSE), [NOTICE.md](NOTICE.md) and the upstream README inside the source archive.

The banner and icon are project artwork; the banner is a concept render, not a screenshot.
