# What's new in GhostDeck 1.28.0

*2026-08-05 · [Download](https://github.com/wygodad/ghostdeck/releases/latest) · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)*

This one comes almost entirely from [discussion #9](https://github.com/wygodad/ghostdeck/discussions/9), where @its475 has been pushing for a cleaner, lighter app for months and reporting the rough edges that came with each new feature. 1.28 answers that list: a temperature readout in the notification area, two layout bugs traced to their actual cause and fixed, and a pass over what the app costs while it sits in the background.

## Temperature next to the clock

![CPU and GPU temperature as tray icons](images/v128-tray-temps.png)

CPU and GPU temperature can now sit in the notification area as their own icons, no window to open. They are **off by default** and each can be switched on separately in Settings → System, card **Temperature in the tray**, together with the two thresholds (70 °C and 85 °C by default) and the three colours.

Two icons rather than one combined readout, because a tray icon is 16x16 px at 100 % scaling: that is room for two bold digits, not for two values. Values of 100 °C and above show as `99+`.

![Settings System - the new Temperature in the tray card](images/v128-settings-system.png)

Fair warning, and it is Windows doing it, not the app: newly registered notification icons go into the hidden overflow area behind the `^` arrow. Drag them onto the taskbar once and they stay.

## Two layout bugs, and what was actually behind them

**The horizontal scrollbar in Settings.** Reported on smaller screens: moving from Start to another sub-tab put a scrollbar under the whole page. The sub-tab strip simply does not fit at the minimum window size. Measured against the 811 px the page can give it, the full strip needs 842 px in English, 863 in Polish, 895 in Russian, 899 in German, 925 in French. Chinese is the only language that fits.

So the strip now shrinks instead of overflowing: below its budget it drops to icons, the tab you are on keeps its label, and the one under the cursor expands in place.

![The sub-tab strip in compact mode](images/v128-subtabs-compact.png)

**Content drawn in the wrong place after scrolling.** On the Scenarios and Report pages, cards and buttons could land shifted, and overlap, once the page had been scrolled. The cause: a page that scrolls has two coordinate systems. Painted parts are translated by the scroll offset, while a child control's position is already in view coordinates, because Windows has moved the child. Writing a content coordinate there shifts it a second time, by exactly how far the page is scrolled. Both pages now convert properly.

## Getting out of the way in the background

The same discussion raised memory and background cost. There was no leak, but there were real fixed costs, and three of them are gone:

- **One WMI session instead of one per call.** Every read from the Embedded Controller used to open its own connection to the MSI WMI interface, several times per 3-second tick, for as long as the app ran. There is now a single shared session. It heals itself: any failure drops it and retries on a fresh one, so a WMI provider restart or waking from sleep still recovers without a restart.
- **The Status page's offscreen buffer is released when the page is hidden.** It is sized to the whole scrollable content, about 6 MB at 1600x980, and it used to stay allocated for the rest of the session after one visit. Reopening Status now costs one render.
- **Tray mouse-wheel actions are opt-in on new installs.** The feature needs a system-wide mouse hook, which means every mouse event in Windows passes through it. Existing settings are untouched; Settings → System → Tray menu switches it on.

## Smaller things from the same list

![Settings General - the new Navigation card](images/v128-settings-general.png)

- **Clicking the tab you are already on resets the page.** Settings goes back to Start, Status back to its first sub-tab. There is now always a one-click way home.
- **Settings can always open on Start** instead of resuming the sub-tab you left, in Settings → General, card **Navigation**. Off by default.
- **Hotkeys uses both columns.** Per-scene shortcuts moved into their own card on the right, so the page is no longer one tall list next to empty space.

![Settings Hotkeys - actions and scene shortcuts side by side](images/v128-settings-hotkeys.png)

## Under the hood

Every `Lang.T` key is now checked in CI: 537 keys, 8 languages each, no duplicates, verified on every push instead of by whoever remembered.

**Full changelog:** [1.28.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)
