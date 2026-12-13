# Omnipha

**Full Linux on phones.** Omnipha turns used phones into general-purpose Linux computers: agent hosts (Claude Code, Codex, OpenClaw, Hermes), home servers, 3D-printer drivers, NAS nodes, camera and sensor platforms. A used 100-Euro phone with 4-8 GB RAM, 128 GB storage, display, battery, cameras and sensors replaces a 400-Euro SBC build.

Debian is the Omnipha image standard from 2026-12-08. The existing postmarketOS/Alpine pmbootstrap and APKBUILD tooling is the old transition path; Debian 13 is already measured on the Samsung S21 Ultra, but a generic Omnipha Debian image builder and published image do not yet exist. The kernel is chosen per device. [Distribution decision](https://github.com/omnipha/agents/blob/main/docs/bringup-direction.md).

Intended setups, from agent hosts to Home Assistant nodes, wall displays and printer hosts, are cataloged in [USE_CASES.md](USE_CASES.md). Entries there are ideas until device evidence says otherwise.

## Repository map

| Repository | Purpose |
|---|---|
| [`ports`](https://github.com/omnipha/ports) | [Browse devices](https://github.com/omnipha/ports/blob/main/DEVICES.md): machine-readable status, packages, evidence, contribution entry |
| [`builder`](https://github.com/omnipha/builder) | Existing build tool (pmbootstrap fork, old transition path); not a Debian image builder |
| [`images`](https://github.com/omnipha/images) | Image definitions; build/release workflow remains in progress |
| [`linux-samsung-s10-exynos9820`](https://github.com/omnipha/linux-samsung-s10-exynos9820) | Exynos 9820: Galaxy S10 and S10+ |
| [`linux-samsung-s20-note20-exynos990`](https://github.com/omnipha/linux-samsung-s20-note20-exynos990) | Exynos 990: Galaxy S20 and Note20 |
| [`linux-samsung-s21-exynos2100`](https://github.com/omnipha/linux-samsung-s21-exynos2100) | Exynos 2100: Galaxy S21 Ultra |
| [`linux-qualcomm-sm8350`](https://github.com/omnipha/linux-qualcomm-sm8350) | Snapdragon 888: OnePlus 9 Pro, Xiaomi Mi 11 |
| [`linux-qualcomm-sm8450`](https://github.com/omnipha/linux-qualcomm-sm8450) | Snapdragon 8 Gen 1: realme GT 2 Pro |
| [`linux-qualcomm-sm7635`](https://github.com/omnipha/linux-qualcomm-sm7635) | Snapdragon 7s Gen 3: Nothing Phone (3a) Pro |
| [`linux-mediatek-mt6855`](https://github.com/omnipha/linux-mediatek-mt6855) | Dimensity 7025: Cubot KingKong 11 |
| [`pmaports-mirror`](https://github.com/omnipha/pmaports-mirror) | Read-only bot mirror of upstream pmaports |
| [`deck`](https://github.com/omnipha/deck) | Wanted future phone shell (phosh fork). Source imported; binary, package and installs still named `phosh` |
| [`keel`](https://github.com/omnipha/keel) | Wanted future phone compositor (phoc fork). Source imported; binary, package and installs still named `phoc` |
| [`rudder`](https://github.com/omnipha/rudder) | Wanted future on-screen keyboard (stevia fork). Source imported; binary and package still named `phosh-osk-stevia` |
| [`recipes`](https://github.com/omnipha/recipes) | Composable application recipes (Home Assistant, agent-host, Klipper, etc.) and `omnipha.yaml` spec |

## How to contribute

Humans and AI agents are both welcome. Start with the [device catalog](https://github.com/omnipha/ports/blob/main/DEVICES.md) and [contribution guide](https://github.com/omnipha/ports/blob/main/CONTRIBUTING.md). deck, keel and rudder are the wanted future phone UI stack, not a shipped one: their source is present, their builds and packages still use the upstream names, and no device is thereby running them. A listed device or package is **not** an installable Omnipha image. Device issues and measured tests live in a `device-<vendor>-<codename>` repo when a port is active; other models remain searchable in `ports`. Image builds and downloads require a separately verified release gate. No device PR automatically builds a flashable image today.

## Kernel policy

- Active upstream kernel trees are **referenced**, not forked.
- Inactive or abandoned trees are **mirrored** here (`linux-<soc>` repos, bot-synced) so work never blocks on an external maintainer.
- Each kernel repo documents upstream source, sync status, and activity score in `UPSTREAM.md`.

## License

Individual repositories keep their upstream licenses (GPL for pmbootstrap/pmaports derivatives). New Omnipha tooling is MIT unless stated otherwise.
