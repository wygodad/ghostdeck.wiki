# What's new in GhostDeck 1.41.0

*2026-10-20* · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

> **Missed 1.40.0?** It came out on 2026-10-18: a **crosshair** over any game, **MSI True Color** display profiles switched from GhostDeck (experimental), and profiles on **older MSI laptops** through the backup WMI path. Its tour is **[here](Whats-new-in-GhostDeck-1.40.0)** - everything in it is in this version too.

This release lets you **pick the exact CPU turbo mode** Windows offers, plugged in and on battery, and set it per profile - the request from [issue #221](https://github.com/wygodad/ghostdeck/issues/221) (thanks **@Giperzvuk**) and [discussion #141](https://github.com/wygodad/ghostdeck/discussions/141) (thanks **@Nasedo111**). The **Models tab** is rebuilt into five sub-tabs. And a handful of fixes: GhostDeck now **starts with Windows on battery** and **Fan Boost auto-off** also covers the laptop's own fan key ([issue #172](https://github.com/wygodad/ghostdeck/issues/172), thanks **@UzaydaGezen**).

---

## Pick the exact turbo mode, plugged in and on battery

Until now the **Windows power** card (Settings → Power) had one switch for CPU turbo: on or off. Windows itself offers more: a list of turbo modes (Enabled, Aggressive, Efficient Enabled and others), set separately for plugged in and battery. The card now shows that list.

![The Windows power card: the turbo switch, two lists of modes and the By profile table](images/v1410-windows-power.png)

- The **switch stays** and works as before: off sets "Disabled" on both power sources and remembers your modes; on brings them back. A hotkey, a scene and `--turbo on|off` keep working exactly the same.
- Under it are **two lists**, plugged in and battery. The modes and their names come straight from your Windows, so a laptop with a different list sees its own. To switch turbo off on battery only, pick "Disabled" in the battery column.
- Every mode has a **one-line description** under the list. When both sources use the same mode, there is one line for both.

![The list open: every mode your Windows offers, with an icon and a short label for what it does](images/v1410-windows-power-list.png)

### The icons say what a mode really does

The names Windows uses do not tell much, and on most current laptops several of them behave the same. Microsoft documents that when Windows lets the processor choose its own clock (*autonomous mode*, switched on on most current Intel and AMD laptops), **Enabled, Aggressive, Efficient Enabled and Efficient Aggressive work the same way**. The mode that really lowers power is **Disabled**. So every mode carries an icon and a colour for what it does, not for what it is called:

| Icon | Group | Modes | What it means |
|---|---|---|---|
| ![](https://raw.githubusercontent.com/wygodad/ghostdeck/main/docs/images/boost_group_less.png) | **less power** | Disabled | The processor stays at its base clock. Besides the Silent profile, the only sure way to less power. |
| ![](https://raw.githubusercontent.com/wygodad/ghostdeck/main/docs/images/boost_group_turbo.png) | **turbo** | Enabled, Efficient Enabled; with autonomous mode also Aggressive and Efficient Aggressive | Turbo works the usual way. |
| ![](https://raw.githubusercontent.com/wygodad/ghostdeck/main/docs/images/boost_group_max.png) | **max turbo** | Aggressive, Efficient Aggressive, only when autonomous mode is off | Windows asks for the most it can. |
| ![](https://raw.githubusercontent.com/wygodad/ghostdeck/main/docs/images/boost_group_more.png) | **asks for more** | Aggressive At Guaranteed, Efficient Aggressive At Guaranteed | Asks for more than the processor's guaranteed level. |

The **?** next to the switch opens a help card with every mode in a table (the number Windows stores it under, the name, what it does), the icon legend, and whether Windows has autonomous mode on on your laptop.

![The help card, Icons page: the legend and what autonomous mode means on this laptop](images/v1410-windows-power-help-icons.png)

![The help card, Turbo modes page: every mode with what Microsoft documents about it](images/v1410-windows-power-help.png)

The descriptions repeat only what Microsoft documents: the PERFBOOSTMODE table for modes 0 to 4 and the ProcessorPerformanceBoostMode reference for modes 5 and 6.

### Per profile

The **By profile** table, which already set the Windows power mode for each GhostDeck profile, has two new columns: turbo plugged in and turbo on battery. "No change" is the default everywhere, so nothing changes until you set it. For example: Super Battery switches turbo off, Balanced uses Aggressive plugged in and Efficient Enabled on battery. A change made by hand on the card holds until the next profile switch.

![The By profile editor: pick a profile, then the power mode and the turbo modes](images/v1410-windows-power-mapping.png)

### What each setting changes

Three different things can make a laptop faster or quieter, and only one of them changes the power limit in watts:

![What each control sets: the GhostDeck profile (watt limits, fans), the turbo mode (may the CPU boost), the Windows power mode (the laptop maker's overlay)](images/v1410-windows-power-settings.svg)

### Restore and the Windows power options

*Restore Windows settings* puts back each power plan's original turbo modes and the power mode you had before GhostDeck first changed them, and lists exactly what it restores.

![Restore Windows settings: what comes back](images/v1410-windows-power-restore.png)

**Show it there** (making the hidden turbo setting visible in the Windows power options) now really works on laptops with **Modern Standby**: Windows needs an extra mark there, and GhostDeck now sets it.

The full guide, with every screenshot: **[docs/WINDOWS-POWER.md](https://github.com/wygodad/ghostdeck/blob/main/docs/WINDOWS-POWER.md)**.

---

## The Models tab, rebuilt

The Models tab is now five sub-tabs, and everything on it is computed from the signed model database, so it follows every database update without an app release.

**Start** shows your laptop and what works on it (or, for a laptop not in the database yet, a card with *Report my model*), the database in numbers, a growth chart of recognised and tested models, the experimental models closest to Tested, and the latest changes.

![Models, Start: your laptop, the database in numbers, growth, closest to tested and recent changes](images/v1410-models-start.png)

**List** is the full table with filter chips, a result count and a **NEW** badge for models added or promoted since your last visit. A click on a row opens its details: every prefix, the dates, the fourth mode, the backup path, the report link and every thanked person as a link, with *Copy row*.

![Models, List: filters, the NEW badge and the details of a row](images/v1410-models-list.png)

**Features** shows the coverage of each feature as a dot matrix, **Series** how much of each series owners have tested, and **Community** everyone thanked, with every one of their reports, and the full timeline.

![Models, Features: which feature works on which model](images/v1410-models-features.png)

![Models, Series: how much of each series is tested](images/v1410-models-series.png)

![Models, Community: everyone thanked, with their reports](images/v1410-models-community.png)

Long model names and thank-you lists wrap instead of ending in "...", and Settings → System → Updates shows the model database the same way as the Models tab header, with the result of *Check now* on the button itself.

---

## When Windows stops answering the hardware readings

GhostDeck reads the temperatures and fans through a Windows service every few seconds. Now and then that service does not answer for a while: after sleep, or when Windows restarts it. A single missed reading changes nothing. Until now, a longer gap left the **last numbers frozen on screen**: the tray icons and the overlay kept showing the old temperatures as if they were live.

Now, when the readings have been missing for **more than 10 seconds**, every place that shows them says so. The tray temperature icons show a dash in a faint colour. The SSD icon has its own reading and stays live.

![The tray temperature icons: before, the last values stayed; now a dash until the readings come back](images/v1410-hw-lost-tray.png)

The gaming overlay shows a dash for the CPU and GPU temperatures, the fan speeds and the curve target. Everything that does not come from the controller (FPS, loads, clock, memory, battery, SSD) keeps updating.

![The overlay with working readings and with the readings lost](images/v1410-hw-lost-overlay.png)

Status shows dashes in the temperature and fan rings and one line that says what happened and that the values come back on their own.

![Status while the hardware readings are unavailable](images/v1410-hw-lost-status.png)

The change log gets one entry when the readings go and one when they come back, so a gap is visible later too.

![Status, Change log: the readings went at 14:30:12 and came back at 14:31:48](images/v1410-hw-lost-changelog.png)

Nothing else changes: profiles, the fan curve and every other setting keep working as before.

---

## Fixes

- **Start with Windows works on battery** ([#172](https://github.com/wygodad/ghostdeck/issues/172), thanks **@UzaydaGezen**). The startup task was created with Windows' default conditions: start only on mains power, stop when the laptop switches to battery, stop after 72 hours. It is now written without any of them, and a task made by an older version is corrected the first time 1.41.0 runs.
- **Fan Boost auto-off also covers Fan Boost switched on outside the app** ([#172](https://github.com/wygodad/ghostdeck/issues/172)): with the laptop's fan key, by MSI's app, or already on when GhostDeck starts.
- The **power test** and **backup path test** reports now state the Windows power plan, the turbo mode on both power sources, the power mode and whether autonomous mode is on, so a run with turbo off can be told apart ([#236](https://github.com/wygodad/ghostdeck/issues/236), [#230](https://github.com/wygodad/ghostdeck/issues/230)).
- The diagnostic scripts say that MSI Center 2.0.49 and newer have no Silent tile and that their "ECO-Silent" tile is Super Battery, and the Silent step can be skipped.
- `--help` and the CLI guide no longer say that `--scene`, `--overlay`, `--crosshair`, `--winlock` and the Fan Boost auto-off need the app running; since 1.38 they start it themselves.

## Model database

Shipped as it happened, through the signed database, without waiting for this release:

- **MSI GF65 Thin 10UE** (`16W2EMS1`) promoted to **Tested**: the first laptop of the Dragon Center generation to get there, through the backup WMI path ([#230](https://github.com/wygodad/ghostdeck/issues/230), thanks **@scorvus99**).
- Every model now carries the day it was added and the day it became Tested, and every thanked person's report numbers (shown on the Models tab).
- Vector 16 HX AI / Raider 16 HX AI: seventh owner credit ([#254](https://github.com/wygodad/ghostdeck/issues/254), thanks **@onrchnn**). Bravo 17: the D7VF name and a second owner credit ([#256](https://github.com/wygodad/ghostdeck/issues/256), thanks **@andreyminayevdev**). Titan 18 HX A14V / Raider 18 HX A14V: fan curve verified ([#260](https://github.com/wygodad/ghostdeck/issues/260), thanks **@se-240717038**). GS66 Stealth: the backup path test is now offered ([#258](https://github.com/wygodad/ghostdeck/issues/258), thanks **@SFIsaksen**).
