# What's new in GhostDeck 1.47.0

*2026-11-24* · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

> **Missed 1.46.0?** It came out on 2026-11-13: **processor power in watts** (on Status, in the overlay and as a Dashboard widget), an **extended power test** for laptops that heat up during a run, and **MSI's own fan-speed formula** on every model. Its tour is **[here](Whats-new-in-GhostDeck-1.46.0)** - everything in it is in this version too.

## An update that needs a newer .NET asks first

GhostDeck runs on Microsoft's .NET Desktop Runtime, which most computers already have because other programs installed it. The next step for GhostDeck is .NET 10, Microsoft's long-term support release, and this version prepares for it: when an update needs a newer .NET than the one on your computer, the update no longer goes ahead on its own. A card asks first:

- **Install with .NET** downloads Microsoft's own installer, checks that it is genuine (the file's hash from Microsoft's release list and Microsoft's signature), installs .NET and then updates GhostDeck.
- **Download .NET myself** opens Microsoft's download page. After you install it, press Install again and the update goes through.
- **Cancel** keeps your current version exactly as it is.

![The card an update shows when it needs a newer .NET, and the card shown if installing .NET did not succeed](images/v1470-net-update-cards.png)

If installing .NET does not succeed, nothing else changes: your current version keeps working, and a second card offers Microsoft's page. This is the only case in which GhostDeck installs anything, and it only happens after that click. More in the FAQ: [Does GhostDeck install anything on my computer?](https://github.com/wygodad/ghostdeck/blob/main/docs/FAQ.md#does-ghostdeck-install-anything-on-my-computer)

## Six small things at a glance

![The six small things of 1.47 on one sheet](images/v1470-six-things-sheet.png)

## Right-click menus in GhostDeck's colours

The tray icon's menu and the menu of a scene card used to be drawn in the light Windows style, whatever theme you had picked. They now follow the dark or light theme like the rest of the app, submenus included. The on / off dots and the profile colour chips are drawn at the menu's size, so they stay readable at high display scaling. Thanks @ymg2006 for the idea.

![The tray menu, two submenus and the scene card's menu in the dark theme](images/v1470-themed-menus.png)

![The same menus in the light theme](images/v1470-themed-menus-light.png)

## Fan Boost until the laptop has cooled

Settings → Power has a second rule next to the Fan Boost timer: *Turn Fan Boost off once cooled*. Pick a temperature from 55 to 80 °C; Fan Boost then stays on until the hotter of the processor and the graphics card has held below it for about ten seconds, and hands the fans back to the profile. Both chips are watched, so Fan Boost does not stop while the graphics card is still hot; the "?" next to the setting says so. The timer still works beside it and is the upper limit when both are set.

![Settings, Power: the timer and the rule under it](images/v1470-fan-boost-cooled.png)

## The temperature alert card has buttons

When the temperature alert shows its card, the card now offers the two things that cool the laptop: *Turn on Fan Boost* and *Switch to Silent*. Each appears only where it applies. The cross in the corner closes the card without doing either.

![The temperature card with its two buttons](images/v1470-thermal-card-actions.png)

## Automation pause

Going away for a few days, or presenting for two hours? Settings → Automation has a new card that puts the scene schedule and the battery rules to sleep: for 2 hours, until tomorrow morning, for 3 to 30 days, or for a number of days of your own. They come back on their own, and *Resume now* ends the pause early. Temperature alerts, travel mode, Fan Boost and the profile switch on AC / battery keep working; the amber note on the card lists what is paused, what keeps working and what happens when the pause ends.

| Before | While a pause runs |
|---|---|
| ![The automation pause card: a length and the Pause button](images/v1470-automation-pause.png) | ![The card while a pause runs: the end time and Resume now](images/v1470-automation-paused.png) |

## Scenes to a file and back

The Scenarios tab has *Import…* and *Export…* next to *Add scene*, and the right-click menu of a scene card exports that one scene. The file is plain JSON, so a set of scenes moves to another computer or to a friend. Imported scenes are added next to yours, never over them; hotkeys are not carried over, and a fan-curve or crosshair preset the other computer does not have is left out of the scene.

![The scene cards with Add scene, Import and Export under them](images/v1470-scenes-import-export.png)

## History charts as a picture

Status → History has a *PNG* button next to *Export…*. It saves the charts as you see them, in your theme and time range, under one line with the app version, model, firmware and time: ready to attach to a report or a forum post.

| The button | The saved picture |
|---|---|
| ![Status, History: PNG next to Export](images/v1470-history-png-button.png) | ![A saved History picture](images/v1470-history-png-export.png) |

## Older laptops on the backup WMI path

Laptops of the Dragon Center era are reached through the firmware's data blocks instead of the controller's registers. Four fixes for them:

- **A cold boot without Dragon Center no longer shows the laptop as unsupported.** The model is now settled by the BIOS version, the EC version and the Windows model name alone, so the laptop is recognised with whatever the firmware boots with. Nothing is written at start ([#230](https://github.com/wygodad/ghostdeck/issues/230), thanks **@scorvus99**).
- **The fan curve is checked after it is applied, and written again if the controller replaced it.** On a Delta 15 the controller put its factory tables back seconds after GhostDeck applied the owner's curve. GhostDeck now reads the tables back at 2, 4 and 8 seconds and writes them again when they differ, at most twice; the change history names a curve that had to be written again ([#48](https://github.com/wygodad/ghostdeck/issues/48), [#352](https://github.com/wygodad/ghostdeck/issues/352)).
- **Report my model → Fan curve explains itself** instead of ending in "Couldn't read the EC": on these laptops the curve is checked by the backup path test, and the card opens it with one click ([#354](https://github.com/wygodad/ghostdeck/issues/354), thanks **@bankarbengt**).
- **The two-table test says "changed", not "lowered"**, when a table of zeros raised a fan's speed ([#352](https://github.com/wygodad/ghostdeck/issues/352)).

## Models

Most of these reached the app earlier through the signed model database; this version carries them built in. Model database 20261221: **164 models recognised, 61 tested**.

- **GS66 Stealth is a tested model**: its path test passed on the backup WMI path, and the owner confirmed Silent quieter and switching stable ([#291](https://github.com/wygodad/ghostdeck/issues/291), thanks **@MyatThuyaAung** and **@SFIsaksen**).
- **Raider A16 HX B8WH is new, and tested**: the capture matched the standard recipes, the fan curve is verified on both fans, and the power test is clean; Silent caps the board at 84 W against 105 W at half the fan speed, Extreme adds 7 % at 136 W ([#360](https://github.com/wygodad/ghostdeck/issues/360), [#361](https://github.com/wygodad/ghostdeck/issues/361), thanks **@warenbe**).
- **Vector GP77 13VG is new**, experimental, with the fan curve verified on both fans ([#372](https://github.com/wygodad/ghostdeck/issues/372), [#373](https://github.com/wygodad/ghostdeck/issues/373), thanks **@stimul14**).
- **GS66 Stealth 10UE / 10UH on the backup WMI path**: the path test passed, fan-curve step included, so the curve editor is on ([#354](https://github.com/wygodad/ghostdeck/issues/354), thanks **@bankarbengt**).
- **GL65 / GP65 Leopard 10S and GL65 Leopard 9SD on the backup WMI path**: no longer shown as unsupported; profile switching unlocks after the path test ([#362](https://github.com/wygodad/ghostdeck/issues/362), thanks **@nogitjusthub**).
- **Prestige 16 AI+ MercedesAMG B2VMG** is recognised as an experimental model, from msi-ec ([#359](https://github.com/wygodad/ghostdeck/issues/359)).
- **Crosshair 17 HX AI D2XW**: the fan curve is verified by a second owner, whose power test is clean ([#356](https://github.com/wygodad/ghostdeck/issues/356), thanks **@juniorventer1200-byte**).
- **Delta 15 A5EFK**: the two-table test and the fan sweep measured on the backup path ([#352](https://github.com/wygodad/ghostdeck/issues/352), thanks **@stilnovina30**).
- **Crosshair A16 HX D7W / D8W** confirmed by a fourth owner ([#351](https://github.com/wygodad/ghostdeck/issues/351), thanks **@PaulRohan63**).

## Smaller things

- **Dashboard, Profiles widget**: the SELECT / ACTIVE line no longer runs past the tile's bottom edge in a short widget at 150 % and up.
