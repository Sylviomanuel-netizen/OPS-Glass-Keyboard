![OPS GLASS — BLACKARCH OPS KEYBOARD](art/ops-glass-blackarch-ops.png)

<h1 align="center">OPS GLASS</h1>
<p align="center"><strong>BLACKARCH KEYBOARD · An OPS Terminal companion</strong></p>

<p align="center">
  <img alt="Status: research and design" src="https://img.shields.io/badge/STATUS-RESEARCH%20%26%20DESIGN-55EFDD?style=for-the-badge">
  <img alt="Android" src="https://img.shields.io/badge/ANDROID-101827?style=for-the-badge&amp;logo=android&amp;logoColor=55EFDD">
  <img alt="Aurora: cyan and violet" src="https://img.shields.io/badge/AURORA-CYAN%20%2B%20VIOLET-CF85FF?style=for-the-badge">
</p>

[Español](README.es.md) · [Roadmap](ROADMAP.md) · [Security](SECURITY.md) · [OPS Terminal](https://github.com/Sylviomanuel-netizen/OPS-Terminal)

## 01 / Project at a glance

OPS GLASS is a planned independent Android keyboard designed to complement [OPS Terminal](https://github.com/Sylviomanuel-netizen/OPS-Terminal) and work with other compatible apps. Its Aurora identity combines cyan, turquoise, violet and dark glass-inspired surfaces.

**Current status: research and design.** There is no keyboard source, APK, downloadable release or validated device compatibility yet. The banner is a concept illustration, not a screenshot.

| Field | Project direction |
|:---|:---|
| Companion | [OPS Terminal](https://github.com/Sylviomanuel-netizen/OPS-Terminal) |
| Proposed package | `org.blackarchops.glass` |
| Candidate foundation | HeliBoard; final selection pending source and license review |
| Visual direction | Aurora, BlackArch Red, Monochrome and Violet |
| Target devices | Moto G 2025 and Pixel 9 with GrapheneOS; validation pending |

## 02 / Design goals

- Rounded keys and adjustable backgrounds, borders, spacing and keyboard height.
- Optional blur, animation and key illumination, with readable fallbacks.
- English and Spanish layouts and optional terminal controls.
- A terminal mode intended to avoid unwanted autocorrection.
- A privacy-conscious design targeting no internet permission, telemetry, advertising, root or unnecessary clipboard collection.

These are **planned goals**, not implemented or audited features. True transparency and blur depend on Android, the device and what the underlying app draws. [Transparency research](docs/TRANSPARENCY.md)

## 03 / Companion to OPS Terminal

Follow [OPS Terminal](https://github.com/Sylviomanuel-netizen/OPS-Terminal) for the terminal project. OPS GLASS is intended as its recommended visual and functional keyboard companion once it is built and validated. It will be a separate keyboard app; terminal controls and compatibility still need testing. Existing terminal extra keys are intended to remain independently configurable.

### Aurora · OPS GLASS × OPS Terminal

<p align="center"><a href="art/aurora-ops-terminal-stack.png"><img src="art/aurora-ops-terminal-stack.png" width="300" alt="Aurora development screenshot showing OPS Terminal Stack and translucent OPS GLASS keys"></a></p>

Development screenshot: two Stack shells, Aurora colors and a continuous wallpaper behind the keyboard. The keyboard is a separate prototype; this image is not a release or a device compatibility claim.

### Monochrome · Stack

<p align="center"><a href="art/monochrome-ops-terminal-stack.png"><img src="art/monochrome-ops-terminal-stack.png" width="300" alt="Development screenshot showing a black and white Stack layout, geometric wallpaper and monochrome keyboard"></a></p>

Development screenshot showing the monochrome visual treatment and wallpaper continuity behind the keyboard.

### Multicolor · Stack

<p align="center"><a href="art/multicolor-ops-terminal-stack.png"><img src="art/multicolor-ops-terminal-stack.png" width="300" alt="Development screenshot showing Stack shells and translucent keyboard over a multicolor geometric wallpaper"></a></p>

Development screenshot highlighting wallpaper continuity and translucent keyboard keys over a multicolor background.

### Alpine Sunset · Stack

<p align="center"><a href="art/alpine-sunset-ops-terminal-stack.png"><img src="art/alpine-sunset-ops-terminal-stack.png" width="300" alt="Development screenshot showing two Stack shells, translucent keyboard and a colorful mountain wallpaper"></a></p>

Development screenshot showing the mountain wallpaper running continuously behind the Stack panels and keyboard.

## 04 / Source and licensing

[HeliBoard](https://github.com/HeliBorg/HeliBoard) is the leading foundation candidate. [BlurBoard](https://github.com/HansHolz09/BlurBoard) is being reviewed for window blur, and [Simple Keyboard](https://github.com/rkkr/simple-keyboard) is another candidate. No upstream code has been imported into this repository.

The final foundation and repository license are pending review. HeliBoard and BlurBoard state GPLv3 licensing; any use of their code must preserve applicable notices and meet their license requirements. The exact font and other assets also require license verification.

[Roadmap](ROADMAP.md) · [Security policy](SECURITY.md) · [BLACKARCH OPS profile](https://github.com/Sylviomanuel-netizen)
