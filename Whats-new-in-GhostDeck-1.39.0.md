# What's new in GhostDeck 1.39.0

*DRAFT - date and version to confirm at release* · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

> **Missed 1.38.0?** It came out on 2026-10-07: **profiles and scenes from the taskbar** (a jump list on the pinned icon), **`ghostdeck://` links** for a Stream Deck or a shortcut, fewer administrator prompts, every tray message as a GhostDeck card, and the **integrated graphics card** on Status and in the overlay. Its tour is **[here](Whats-new-in-GhostDeck-1.38.0)** - everything in it is in this version too.

This release puts a **crosshair** on the screen - the request from [discussion #247](https://github.com/wygodad/ghostdeck/discussions/247) (thanks **@arcfybr**).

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

![The scene editor: the Crosshair row is off, on, or on with one of your presets](images/v1390-scene-editor.png)

Two honest notes, also on the card itself: a game in **exclusive full-screen** mode may hide any window over the screen, so use windowed or borderless mode; and in **ranked online games** prefer the crosshair built into the game - we found no documented ban for a plain window over the screen, but some anti-cheat clients (FACEIT, for example) block programs they do not recognise, and game rules can be broader than the technology.
