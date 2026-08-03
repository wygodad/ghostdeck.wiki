# What's new in GhostDeck 1.26.0

*2026-08-04 · [Download](https://github.com/wygodad/ghostdeck/releases/latest) · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)*

1.25 taught GhostDeck to bundle settings into scenes. 1.26 teaches it **when** to run them - on a schedule, or when the battery crosses a level - and hands scenes four new things to control: screen brightness, HDR, a Windows-key lock and the touchpad. The CLI catches up with all of it, and ~10 more models are recognised.

## Scenes run themselves now

**Scene schedule** (Settings → Power): different settings for work hours, nights and weekends. A rule is a scene, a set of weekdays and a time window - overnight ranges like 22:00-07:00 are fine and belong to their start day. The scene applies when its window begins, and also right after boot, so a laptop started at 9:00 lands straight in your work setup.

Two things the engine deliberately does NOT do: it never re-applies the scene inside a window (your manual tweaks are respected until the next window starts), and when windows overlap, the first matching rule from the top wins - the ↑ ↓ arrows next to each rule set that priority.

![Settings Power - scene schedule and battery rules](images/v126-settings-power.png)

Each rule opens in a small editor: pick the scene, tap the weekday chips, choose the times on a 30-minute grid.

![Schedule rule - scene, weekday chips, time window](images/v126-schedule-rule.png)

**Battery-level rules** (same page): e.g. below 30 % switch to Super Battery, above 80 % back to Balanced - each slot can run any profile or scene. The rules are direction-aware: the lower one fires only while discharging, the upper one only while charging, once per crossing, and a rule re-arms only after the level moves 3 pp away from its threshold - so a 30 ↔ 31 % wobble never switches back and forth. A master switch keeps the whole feature off until you want it.

## Scenes control more, and show everything

Scene cards now display **every setting as a chip**, with the profile pill wearing that profile's color - the whole scene is readable at a glance, and cards in a row stay the same height.

![Scene cards - every setting as a chip](images/v126-scenes.png)

The editor gained four rows (each optional, like everything in a scene): **screen brightness** (5-100 %), **HDR** (on HDR-capable displays), **Windows-key lock** and **touchpad**.

![Scene editor - brightness, HDR, Windows key lock, touchpad](images/v126-scene-editor.png)

Scenes also sit one right-click away, in the tray menu:

![Tray menu - Scenes submenu](images/v126-tray-scenes.png)

## New switches: Windows key, touchpad, Fn/Win swap

![Settings System - Windows key lock, touchpad, keyboard layout](images/v126-settings-system.png)

- **Windows-key lock** - blocks both Win keys so a game never loses focus to an accidental Start menu. A software hook, works on any laptop. Honest fine print: Win+L is blocked too while active, Ctrl+Alt+Del never is, and a **panic reset always unlocks**. Brick, scene field, Settings card, `Ctrl+Alt+F8` (shipped disabled) and `--winlock`.
- **Touchpad switch** - enables/disables the precision touchpad at the device level, the same thing Device Manager does. The hotkey (`Ctrl+Alt+F9`, shipped disabled) works from the keyboard and a **panic reset always re-enables it**, so there is always a way back.
- **Fn / Windows key swap** - on boards where the EC register is documented (162 firmware families), pick which side the Fn key sits on: Settings → System → Keyboard layout, or `--fnswap left|right`. The setting lives in the EC itself and survives reboots.
- **HDR** - besides the scene field there's a plain toggle in Settings → Power → Display, and `--hdr on|off` - the same switch as Windows Settings, one keystroke closer.
- **Screen brightness** - as a scene field and `--brightness <0-100>`; driver-free WMI, internal panel.

## The Scenarios tab, your way (a reminder)

The Scenarios tab has grown - profile tiles, ten kinds of bricks, scenes - and not everyone wants all of it. **Settings → General → "Scenarios tab" decides exactly what shows there**: every brick and the whole Scenes section can be hidden with one toggle. New in 1.26: the **gear button** on the Scenarios tab jumps straight to that card and highlights it with a colored frame, so the switches are easy to find.

![Settings General - the Scenarios tab card, highlighted after the gear jump](images/v126-settings-general.png)

![Scenarios - tiles, bricks, gear and scenes](images/v126-scenarios.png)

## The command line caught up

Everything the recent releases added is now scriptable: `--refresh <hz|max>`, `--charge <60|80|100|off>`, `--brightness <0-100>`, `--hdr on|off`, `--touchpad on|off`, `--winlock on|off`, `--fnswap left|right`, `--fanboost on <seconds>` (a one-off auto-off timer) and `--diag [path.zip]` - the diagnostic package built headlessly, even when the UI won't start. `--status` returns much more JSON: battery percent/charging/time/wear, per-disk temperatures, charge limit, keyboard backlight, webcam, Fn-key side, HDR, touchpad and Windows-key lock states, plus a `telemetry` flag on monitoring-only boards. Full reference: [docs/CLI.md](https://github.com/wygodad/ghostdeck/blob/main/docs/CLI.md).

## Models

- **Cyborg 15 A13VF hardware-verified** ([#57](https://github.com/wygodad/ghostdeck/issues/57), thanks @M-Essa11) - all checks confirmed, including the classic Silent cap that MSI Center 2.0.7x no longer offers on this model (its "Silent" is the super-battery state), plus live fan RPM.
- **10 new experimental models** from the weekly [msi-ec](https://github.com/BeardOverflow/msi-ec) sync ([#59](https://github.com/wygodad/ghostdeck/issues/59)) - recognition grows to **~145 firmware ids** (16 tested, 129 experimental).

*GhostDeck is an unofficial, independent project - not affiliated with MSI. "MSI" and "MSI Center" are trademarks of Micro-Star International Co., Ltd., used descriptively.*
