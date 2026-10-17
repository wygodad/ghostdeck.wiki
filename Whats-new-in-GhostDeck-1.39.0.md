# What's new in GhostDeck 1.39.0

*DRAFT - date and version to confirm at release* · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

> **Missed 1.38.0?** It came out on 2026-10-07: **profiles and scenes from the taskbar** (a jump list on the pinned icon), **`ghostdeck://` links** for a Stream Deck or a shortcut, fewer administrator prompts, every tray message as a GhostDeck card, and the **integrated graphics card** on Status and in the overlay. Its tour is **[here](Whats-new-in-GhostDeck-1.38.0)** - everything in it is in this version too.

This release puts a **crosshair** on the screen - the request from [discussion #247](https://github.com/wygodad/ghostdeck/discussions/247) (thanks **@arcfybr**) - and, as an experimental option, switches the **MSI True Color** display profile from GhostDeck, the request from [discussion #150](https://github.com/wygodad/ghostdeck/discussions/150) (thanks **@Nasedo111**).

---

## A crosshair over any game

MSI Center draws a crosshair on `Fn+↓`. That key goes from the laptop's controller straight to MSI's service, so no other program can take it over; GhostDeck draws **its own** instead, the way its gaming overlay works: a small window over the screen that never takes the focus and lets every click through. Nothing is injected into the game, nothing reads it.

![The eleven built-in shapes, at 140 % scaling, on a dark and a light strip](images/v1390-crosshair-shapes.png)

Eleven shapes come built in, or load **your own PNG** (transparency kept, up to 512 × 512 px and 1 MB). Every one has a colour, a size, a line thickness, a **dark rim** that keeps it readable on a bright and a dark scene alike, opacity, **softness** (a blur, for the games where a sharp crosshair distracts), **rotation** and an **X / Y offset** for games that aim a little below the centre. The position can also follow the mouse pointer.

![Three looks: the default, a bold rim, a soft rotated one](images/v1390-crosshair-looks.png)

Settings → Gaming now opens on a **Start** view: one tile per feature with its state and a quick switch, the way the Settings Start page works. Behind the same switch sit the *Gaming overlay* view and the *Crosshair* view.

![Settings → Gaming → Start](images/v1390-settings-gaming-start.png)

The crosshair view is three cards: the crosshair itself (the switch, the hotkey with a jump to Shortcuts, the shapes as tiles, your own image, a preview on a dark and a light half), its look (presets, the GhostDeck colour palette or any colour, the sliders, position and click options) and sharing (the code, PNG and SVG export). A preset stays selected while you edit it, marked *(modified)*, and *Save* writes your changes back into it.

![Settings → Gaming → Crosshair](images/v1390-settings-crosshair.png)

Two options watch the mouse buttons, both off until you turn them on: a **click effect** on the left button (spread, pulse or flash, 180 ms) and **hide while aiming** on the right button (held, or toggled per click). They use a low-level hook like the Windows-key lock, installed only while one of them is on.

![The three click effects, frame by frame](images/v1390-crosshair-effects.png)

Save as many **presets** as you like, hand a crosshair to a friend as a short **share code** (`GDX1.…`, *Copy code* / *Paste code*; the picture itself travels as an exported PNG), or export it as **PNG** or **SVG**. Switch the crosshair with a hotkey (`Ctrl+Alt+F12`, enable it under Shortcuts), the tile on Scenarios, the tray menu, a tray-click action, the taskbar jump list, a scene (off / on / on with a preset), `GhostDeck.exe --crosshair on|off|preset "Name"|code GDX1.…` or `ghostdeck://crosshair/on`. The settings backup carries the presets and the picture.

![The scene editor: the Crosshair row is off, on, or on with one of your presets; the MSI True Color row picks a profile](images/v1390-scene-editor.png)

Two honest notes, also on the card itself: a game in **exclusive full-screen** mode may hide any window over the screen, so use windowed or borderless mode; and in **ranked online games** prefer the crosshair built into the game - we found no documented ban for a plain window over the screen, but some anti-cheat clients (FACEIT, for example) block programs they do not recognise, and game rules can be broader than the technology.


---

## MSI True Color profiles, experimental

MSI's own **True Color** application holds the display colour profiles - sRGB, Gamer, Movie, Anti-Blue, Office, AdobeRGB, Display P3 - and MSI Center used to switch them together with its scenario. After a move to GhostDeck that automatic switch was gone, which is what discussion #150 asked about. GhostDeck can now switch the profile too: by hand on a card under **Settings → System**, from a *MSI True Color* submenu in the tray, as a **scene field** (so a *Gaming* scene brings Gamer back and a *Work* scene brings Office), with `GhostDeck.exe --truecolor movie` or a `ghostdeck://truecolor/movie` link.

![Settings → System → MSI True Color](images/v1390-truecolor-card.png)

How it works, honestly: GhostDeck does **not** calculate colours and does not touch True Color's files, calibration or settings. It asks the **running** True Color application to switch, through the same window message True Color's own helper uses, and then reads back the profile True Color recorded. The card shows that record as *Recorded in True Color* (it follows Fn+A and True Color's own window too) and, separately, *Last set by GhostDeck*; neither is a measurement of the panel. True Color has to be installed and running; GhostDeck never starts it for you.

![MSI True Color, first enable: the consent card](images/v1390-truecolor-consent.png)

The feature is **off by default** and marked experimental for a reason, repeated on the card, in the consent card and in the README: there is no guarantee that it works, you use it at your own risk, and the author is not responsible for the effects of using an undocumented MSI interface. It was tested on 17 October 2026 on one MSI Raider GE78HX 13VH with True Color **5.1.24.0** and Windows 11 Home 26H2 (build 26300.9711), built-in display only. On any **other True Color version the switch stays off**. The card offers a one-click test instead: GhostDeck asks for another profile, waits five seconds, asks for the previous one again and then asks you whether the colours visibly changed and came back. A *yes* unlocks the switch on that computer; tell us in a discussion and one line in the confirmed-version list unlocks it for everyone with that version.

![Another True Color version: the switch stays off and the card offers the test](images/v1390-truecolor-unconfirmed.png)

![The question after the test](images/v1390-truecolor-verify.png)

A scene with the field set never waits for True Color and never shows a card for it: the result lands in the change history (and `errors.log` on a failure). A manual switch that fails gets a card with the reason. `--truecolor status` works with the switch off and prints what is installed, whether it is running and confirmed, and the recorded profile. External monitors and HDR were not tested (the message carries no monitor parameter), and True Color's own automatic switching (AppSync) is left alone: one request per action, nothing re-asserted in the background. More in the [FAQ](https://github.com/wygodad/ghostdeck/blob/main/docs/FAQ.md) and [TECHNICAL.md §80](https://github.com/wygodad/ghostdeck/blob/main/docs/TECHNICAL.md).
