# What's new in GhostDeck 1.38.0

*2026-10-07* · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

> **Missed 1.37.0?** It came out only three days earlier, on 2026-10-04, and it was a big one: the **Windows power card** (a CPU turbo boost switch and the Windows power mode), the **Apex switch**, fan RPM on twelve more boards, a **startup profile**, your **own profile order**, a **microphone switch**, small editors redrawn as GhostDeck cards, a faster Settings page and **20 more machines tested**. If you skipped it, start with **[What's new in GhostDeck 1.37.0](Whats-new-in-GhostDeck-1.37.0)** - everything there is in this version too.

This release puts the profiles where your mouse already is: a **right-click on the taskbar** lists them, together with the scenes and Fan Boost, and **`ghostdeck://` links** drive the app from a Stream Deck, AutoHotkey or a browser. Every message from the tray is now a **GhostDeck card**. From [discussion #101](https://github.com/wygodad/ghostdeck/discussions/101) comes the **integrated graphics card** on Status and in the overlay, and with it a fix: "GPU load" now describes the discrete card alone. From [discussion #150](https://github.com/wygodad/ghostdeck/discussions/150) come an **SSD temperature icon** in the tray, a **colour marker** that tells the temperature icons apart, the **CPU model** in the overlay and **clearer overlay labels**. Scenes can switch **CPU turbo boost** and the **microphone**, the fan rings say what they show, and a command-line bug as old as the command line is gone.

---

## Profiles from the taskbar: a jump list and ghostdeck:// links

Right-click the GhostDeck button on the taskbar - or the icon once you pin GhostDeck there - and a list opens: your profiles in the order you set, every scene, Fan Boost on and off, and the panic reset. One click, no aiming at the tray. The button is there while the main window is open; pin GhostDeck (right-click the button → *Pin to taskbar*) and the list is one right-click away at any time, also through Win+Alt+<the button's position>. A pinned GhostDeck now carries the icon style you chose in Settings, not the plain exe icon.

![The jump list on the pinned GhostDeck icon](images/v1380-jumplist.png)

The same commands work as links: `ghostdeck://scene/Gaming`, `ghostdeck://profile/silent`, `ghostdeck://fanboost/on/300`, `ghostdeck://refresh/max`, `ghostdeck://panic`. Put one behind a Stream Deck key, an AutoHotkey line, a desktop shortcut or a browser bookmark; no plugin needed. Settings → System → *ghostdeck:// links* switches the registration off. The commands that write files or only print (`--status`, `--diag`) are deliberately not reachable from a link. A link that cannot be carried out (a scene that does not exist, say) answers with a GhostDeck card, since a link has no console to print into.

![The card a refused link shows](images/v1380-link-card.png)

Both of these needed one change underneath: GhostDeck.exe no longer demands administrator rights the moment it is launched. The app asks for them itself when it really starts (one UAC prompt, exactly as before; none from the Start-with-Windows task), and a launch that only hands a command to the already running app - a jump-list entry, a link, a script, a second double-click on the exe - runs with no prompt at all. A scene, the overlay or the Windows-key lock asked for from the command line while the app is not running now starts the app instead of refusing.

![Settings → System: the ghostdeck:// links switch](images/v1380-settings-links.png)

A pin made with an older version keeps the plain icon and may show up next to the running window as a second button until your next sign-in; GhostDeck brings such a pin under its new identity when it starts. Unpinning and pinning again does it at once.

## Messages from the tray are GhostDeck cards

Everything GhostDeck used to say through a Windows notification bubble now comes as a GhostDeck card: an available update, an announcement, the end of travel mode, a charge limit changed outside the app, the temperature and SSD alerts, a shortcut Windows refused and a link that could not be carried out. The cards appear without taking the focus, so one that arrives while you play does not pull you out of the game; the on-screen toast you see in a game is unchanged. Windows notifications could be silenced by Focus Assist, and they looked like someone else's.

![The eight cards](images/v1380-cards.png)

For the temperature and SSD alerts you choose the channels yourself: Settings → Automation has a switch for the on-screen message and one for the card, both on by default. The update card's **Install** opens the Updates tab with the download already running, progress bar and restart included.

![Settings → Automation: the two channels of each alert](images/v1380-settings-alerts.png)

## The integrated graphics card

From [discussion #101](https://github.com/wygodad/ghostdeck/discussions/101) (thanks **@M-Essa11**). Most gaming laptops have two graphics cards: an integrated one inside the processor that handles the desktop, and the discrete one for games. Until now GhostDeck showed one "GPU" number.

On a laptop with two cards, Status now shows the integrated card next to the GPU load: how busy it is and how much system memory it uses (it has no memory of its own). The gaming overlay can show it too, as **iGPU%**, an item you switch on in Settings → Gaming. It is off by default and only offered on laptops that have an integrated card.

![The integrated card on Status](images/v1380-status-igpu.png)

**Which card is which** comes from Windows itself. The graphics driver tells Windows whether a card is integrated or discrete, and GhostDeck reads that answer instead of guessing from memory sizes. Memory sizes would mislead on some AMD laptops, where the integrated chip can be given 8, 16 or even 32 GB of "dedicated" memory, more than the discrete card has.

**"GPU load" now means the discrete card.** The Windows counters behind "GPU load" and "VRAM" were added up across every graphics adapter, including the integrated chip and Windows' own software renderer. With the discrete card asleep, the integrated chip's work showed up as "GPU load". Status, the overlay and the power test now read the discrete card alone, the same card the GPU clock tile names. The power test also puts its graphics load on that card.

A laptop with one card, or with the MUX switched to the discrete card, looks exactly as before. There is no temperature or power reading for the integrated chip: it sits inside the processor and shares its temperature.

## Turbo boost and the microphone in scenes

A scene can now switch **CPU turbo boost** in the active Windows plan (plugged in and on battery) and **mute or unmute the microphone**. "Work = Silent + turbo off" is one click.

![The scene editor with the turbo and microphone rows](images/v1380-scene-turbo-mic.png)

Turbo goes through the same path as the Windows power card, so the saved values and "comes back: ..." keep working. A scene that turns turbo on leaves an already working mode alone.

## Temperature in the tray: SSD, and a marker for each icon

From [discussion #150](https://github.com/wygodad/ghostdeck/discussions/150) (thanks **@r7v9r4hmm8-png**).

**SSD temperature** joins the CPU and GPU icons as a third tray icon. On a laptop with two drives it shows the hottest one.

**Each icon says what it measures.** Three icons with bare digits look alike, so each one now carries a small mark in its own colour. By default it is a bar under the digits, in the profile colours: blue for CPU (Silent), pink for GPU (Extreme), green for SSD (Super Battery). You can pick a dot, a corner or no mark instead, and change the colours.

![The four marker styles, magnified and at real size](images/v1380-tray-marker-styles.png)

The bar is the default because it covers nothing: two digits are wider than tall, so there is room under them. At 16 pixels the dot and the corner cover a sliver of a digit, which some people will not mind.

Everything sits in Settings → System, card **Temperature in the tray**:

![Settings → System → Temperature in the tray](images/v1380-tray-temperature-settings.png)

## The overlay: CPU model and clearer labels

Also from [discussion #150](https://github.com/wygodad/ghostdeck/discussions/150). The overlay has a new **CPU model** item that shows the processor the way people name it: "i9-13980HX", "Ultra 9 185H", "Ryzen AI 9 HX 370".

The labels now say what they show: **CPU%** next to GPU% (was "Load"), **Frametime** (was "Frame"), **CPU clock** (was "CPU clk"), **Battery** (was "Bat"), **Time left** (was "Left") and **Charge limit** (was "Limit"). They stay in English in every language, the usual convention for gaming overlays.

![The overlay with every item switched on](images/v1380-overlay-labels.png)

## The fan rings show the curve target, not the fan speed

The two fan rings on Status are now labelled **CPU curve target** and **GPU curve target** (they were "CPU fan" / "GPU fan"), and the same name is used in the history chart, the overlay item and the EC view, in all 15 languages. The number is what the fan curve asks for at the current temperature; the chosen profile can cap the real speed below it. On a GE76 the ring reads 85 % in every profile while the fan actually runs 2800, 3580 and 5065 rpm in Silent, Balanced and Extreme. The measured speed is the rpm readout under the rings, which matches HWiNFO64 on every board checked.

Each ring has a help dot with this explanation, the ring scale runs to 150 % (MSI's own fan scale) instead of filling up at 100 %, a target of 0 reads "0 %" instead of a dash, and the history chart uses the same 0-150 scale. The value itself is unchanged. A new entry in the [FAQ](https://github.com/wygodad/ghostdeck/blob/main/docs/FAQ.md) tells the two numbers apart.

## Settings and tabs without the pauses

A single change in Settings - a schedule rule, the charge limit switched to Custom, travel mode, a custom Fan Boost time, the two "Defaults" buttons - used to rebuild the whole page, which froze the window for about 0.4 s on a busy desktop. Each of them now refreshes only its own card, in about 0.05 s, and the page keeps its scroll position. Switching tabs is faster too: the app no longer asks Windows about autostart on every repaint of the tab strip, and the disk list and the Windows counters are read in the background, so the Status and Fan curve tabs open without a pause.

## Smaller things

- **Command line, a bug since 1.21:** with GhostDeck running, every command you sent it was carried out twice - once by the app and once more by the calling process straight against the hardware. You could see it as two "CLI" entries in the history for one profile switch, `--status` printing two reports, and `--scene` ending with "needs the app running" although the scene had been applied. The calling process closed its connection in the wrong order and took its own error for "nobody is listening". Fixed: one run, one answer.
- **Settings card titles keep their "&":** the "Startup & tray" heading showed as "Startup  tray".
- **Changing the language no longer leaves the old Settings controls behind** - every rebuild of the Settings page kept the replaced cards alive in the background. They are released now.
- **Windows power card:** "turbo is off, no saved values" is now an amber note like the card's other notes, not a red one. It is information, not an error.

## Model database

Shipped through the signed model database as it happened (`DataVersion 20261011`), so nothing here waited for this release:

- **Katana 15 B13VGK** - the sixth retail line on the `1585EMS1` board ([#235](https://github.com/wygodad/ghostdeck/issues/235), thanks **@sefouhi3400-hash**): the Tested entry gains the name; the owner's clean Power test records Silent at 83 % of Balanced's work at 79 °C against 94 °C.
- **Raider GE68 HX 14VIG / Vector 16 HX A13V (`15M1IMS2`)** - a second owner confirmation ([#234](https://github.com/wygodad/ghostdeck/issues/234), thanks **@alinayzIr**): every recipe byte and the fan-curve tables match again.
- **Cyborg 15 (`15Q3EMS1`) and Pulse A16 AI+ (`15PKIMS1`)** - fan RPM readouts confirmed against HWiNFO64 ([#145](https://github.com/wygodad/ghostdeck/issues/145), [#228](https://github.com/wygodad/ghostdeck/issues/228), [#236](https://github.com/wygodad/ghostdeck/issues/236)).
