<p align="center"><img src="https://raw.githubusercontent.com/wygodad/ghostdeck/main/docs/images/banner-terminal.png" alt="GhostDeck" width="720"></p>

# GhostDeck wiki

Quiet, low-power **profile switching for MSI laptops**: it brings back the **Silent** power cap that MSI Center 2.0 removed, adds a fan-curve editor, scenes, a gaming overlay and a crosshair, and reads the controller live. Unofficial project, not affiliated with MSI.

This page lists **every page of this wiki**. New pages are added here and in the sidebar.

## Start here

| | Page | What it is for |
|:---:|---|---|
| ⬇️ | **[Download the latest build](https://github.com/wygodad/ghostdeck/releases/latest)** | One portable, signed `GhostDeck.exe`; no installer, no services. |
| 🗞️ | **[Release notes](Releases)** | What changed in each version, newest first, with a link to the illustrated tour of each one. |
| 🧭 | **[Older MSI laptops: the backup WMI path](https://github.com/wygodad/ghostdeck/blob/main/docs/BACKUP-PATH.md)** | For the Dragon Center generation (Delta 15, GF65 Thin, GS75 and relatives): what you will see, what to do, and how it works. |
| 🕘 | **[The change history](https://github.com/wygodad/ghostdeck/blob/main/docs/CHANGE-HISTORY.md)** | Where every change the app made is kept, what Status → Change log shows, how to clear it with a copy first. |
| 💻 | **[Supported models](https://github.com/wygodad/ghostdeck/blob/main/docs/SUPPORTED_MODELS.md)** | Every recognised firmware with its support tier, generated from the code. |
| ❓ | **[FAQ](https://github.com/wygodad/ghostdeck/blob/main/docs/FAQ.md)** | The questions people actually ask, with sources: fans, Silent, MSI Center, "unsupported", safety. |
| ⌨️ | **[Automating GhostDeck with the CLI](Automating-GhostDeck-with-the-CLI)** | The command line, `ghostdeck://` links and the taskbar jump list, for Stream Deck, AutoHotkey and scripts. |
| 🔐 | **[Security](Security)** | What the project signs, what the app verifies before it acts, what it writes to your hardware, and how to report a problem. |
| 📎 | **[Attachment policy](Attachment-policy)** | What you can and cannot attach to issues and discussions. |
| 🔬 | **[How it works](https://github.com/wygodad/ghostdeck/blob/main/docs/TECHNICAL.md)** | The technical reference: EC registers, recipes, measurements, one numbered section per shipped change. |

## What's new, release by release

Each version has an illustrated tour. Every tour starts with a short recap of the version before it, so you can read only the latest one and still see everything.

| Version | Date | In short |
|---|---|---|
| **[1.50.0](Whats-new-in-GhostDeck-1.50.0)** | 2026-12-23 | More answers about disk writes, a weekly summary, and .NET 10 |
| **[1.48.0](Whats-new-in-GhostDeck-1.48.0)** | 2026-12-05 | See what writes to your SSD, a disk write alert, and a dark title bar |
| **[1.47.0](Whats-new-in-GhostDeck-1.47.0)** | 2026-11-24 | Ready for .NET 10, menus in GhostDeck's colours, and six small things |
| **[1.46.0](Whats-new-in-GhostDeck-1.46.0)** | 2026-11-13 | Processor power in watts, an extended power test, and MSI's own fan-speed formula |
| **[1.45.0](Whats-new-in-GhostDeck-1.45.0)** | 2026-11-11 | Settings for the Dashboard's widgets, history charts, and layouts to save and share |
| **[1.44.0](Whats-new-in-GhostDeck-1.44.0)** | 2026-11-08 | The Dashboard: your own screen of widgets, and what the community uses |
| **[1.43.0](Whats-new-in-GhostDeck-1.43.0)** | 2026-10-30 | The two-table fan test, a switch for single-fan laptops, and how even the frames were |
| **[1.42.0](Whats-new-in-GhostDeck-1.42.0)** | 2026-10-24 | A verified updater, real command results, text that fits at any display scale |
| **[1.41.0](Whats-new-in-GhostDeck-1.41.0)** | 2026-10-20 | Pick the exact turbo mode, a rebuilt Models tab, autostart on battery |
| **[1.40.0](Whats-new-in-GhostDeck-1.40.0)** | 2026-10-18 | A crosshair, MSI True Color, and the backup WMI path for older laptops |
| **[1.38.0](Whats-new-in-GhostDeck-1.38.0)** | 2026-10-07 | Profiles from the taskbar, ghostdeck:// links, GhostDeck cards, the integrated GPU |
| **[1.37.0](Whats-new-in-GhostDeck-1.37.0)** | 2026-10-04 | Windows power, Apex, and 20 more machines tested |
| **[1.36.0](Whats-new-in-GhostDeck-1.36.0)** | 2026-08-24 | Fan curves up to 150 % |
| **[1.35.0](Whats-new-in-GhostDeck-1.35.0)** | 2026-08-17 | GPL, a 2.5 MB download, and one manual update |
| **[1.34.0](Whats-new-in-GhostDeck-1.34.0)** | 2026-08-16 | Four views of your fan curve, and a sweep that measures the fans |
| **[1.33.0](Whats-new-in-GhostDeck-1.33.0)** | 2026-08-12 | Travel mode for the charge limit, and an SSD temperature alert |
| **[1.32.0](Whats-new-in-GhostDeck-1.32.0)** | 2026-08-11 | Refresh controls follow your panel, and "unsupported" says why |
| **[1.31.0](Whats-new-in-GhostDeck-1.31.0)** | 2026-08-10 | The Power test loads the GPU too, and checks itself |
| **1.30.1 ([notes](Releases#v1301))** | 2026-08-07 | What the first power test on real hardware found |
| **[1.30.0](Whats-new-in-GhostDeck-1.30.0)** | 2026-08-07 | Measure your profiles instead of guessing |
| **[1.29.0](Whats-new-in-GhostDeck-1.29.0)** | 2026-08-07 | Model updates that do not wait for a restart |
| **[1.28.0](Whats-new-in-GhostDeck-1.28.0)** | 2026-08-05 | Temperature in the tray, two layout bugs fixed, lighter in the background |
| **[1.27.0](Whats-new-in-GhostDeck-1.27.0)** | 2026-08-04 | Model support without waiting for releases |
| **[1.26.0](Whats-new-in-GhostDeck-1.26.0)** | 2026-08-04 | Scenes on a schedule, battery rules, HDR, and the input switches |
| **[1.25.0](Whats-new-in-GhostDeck-1.25.0)** | 2026-08-01 | Scenes, a smarter tray icon, keyboard backlight and a camera switch |
| **[1.24.1](Whats-new-in-GhostDeck-1.24.1)** | 2026-07-29 | Boost timer, deeper monitoring, and a first for unsupported firmware |
| **[1.24.0](Whats-new-in-GhostDeck-1.24.0)** | 2026-07-28 | Settings redesign, signed builds, in-app release notes |
| **[1.23.1](Whats-new-in-GhostDeck-1.23.1)** | 2026-07-27 | Single-curve boards done right |
| **[1.23.0](Whats-new-in-GhostDeck-1.23)** | 2026-07-26 | FPS counter, game-session reports, 12 tested models |
| **[1.22.0](Whats-new-in-GhostDeck-1.22)** | 2026-07-15 | Automatic refresh-rate switching on AC / battery |
| **[1.21.0](Whats-new-in-GhostDeck-1.21)** | 2026-07-15 | Fan-curve presets, history charts, CLI |
| **[1.20.0](Whats-new-in-GhostDeck-1.20)** | 2026-07-14 | Settings backup, temperature alert, panic reset |
| **1.19.0 ([notes](Releases#v1190))** | 2026-07-13 | Interface options, faster window, tidier tables |
| **1.18.1 ([notes](Releases#v1181))** | 2026-07-13 | Icon choice, report restart, small fixes |
| **1.18.0 ([notes](Releases#v1180))** | 2026-07-13 | In-app updates & a full visual refresh |
| **1.17.1 ([notes](Releases#v1171))** | 2026-07-12 | Dark-theme dropdowns |
| **1.17.0 ([notes](Releases#v1170))** | 2026-07-12 | Shortcut toggles, tray trimming, overlay tweaks |
| **1.16.6 ([notes](Releases#v1166))** | 2026-07-12 | Clearer fan-curve wizard |
| **1.16.5 ([notes](Releases#v1165))** | 2026-07-12 | Easier dump pasting |
| **1.16.4 ([notes](Releases#v1164))** | 2026-07-12 | GE67 HX 12U fan curve verified |
| **1.16.3 ([notes](Releases#v1163))** | 2026-07-12 | More models verified by their owners |
| **1.16.2 ([notes](Releases#v1162))** | 2026-07-05 | First fan curve verified via the wizard |
| **1.16.1 ([notes](Releases#v1161))** | 2026-07-05 | Sword 16 HX fan RPM |
| **1.16.0 ([notes](Releases#v1160))** | 2026-07-05 | Sub-tabs, fan-curve verification, and a tidier top bar |
| **1.15.3 ([notes](Releases#v1153))** | 2026-07-05 | MSI Sword 16 HX verified |
| **1.15.2 ([notes](Releases#v1152))** | 2026-07-04 | MSI Crosshair A16 HX verified |

Older versions (1.19 and earlier) are listed in [CHANGELOG.md](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md).

## Help add your model

Own an MSI laptop that is marked *experimental* or unrecognised? In the app, open **Report my model** (tray menu, or the button on Status): a two-minute read-only capture in each scenario of your MSI app is what promotes a model to **Tested**. The **Power test** on the same tab needs no MSI software at all and measures what each profile does in numbers. On a laptop of the Dragon Center generation the same wizard captures the device's data blocks; the [backup path guide](https://github.com/wygodad/ghostdeck/blob/main/docs/BACKUP-PATH.md) explains what happens next.

<!-- Maintainers: this page and _Sidebar.md are the index of the wiki. When a page is added
     (a What's new page at every release, or any other page), add it to the table above; the
     What's new table is generated from Releases.md by DOC/tools (gen_home.py) and must list
     every Whats-new-in-GhostDeck-* page in this repository. -->
