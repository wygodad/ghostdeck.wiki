# Release notes

A running blog of what changed in each GhostDeck release — newest first. Grab the latest build from the **[Releases page](https://github.com/wygodad/ghostdeck/releases/latest)**; the full technical changelog lives in **[CHANGELOG.md](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)**.

---

## v1.50.0 - More answers about disk writes, a weekly summary, and .NET 10
*2026-12-23*

Illustrated tour: **[What's new in GhostDeck 1.50.0](Whats-new-in-GhostDeck-1.50.0)**. Missed 1.48.0? Its tour is **[here](Whats-new-in-GhostDeck-1.48.0)** - everything in it is in this version too. There was no 1.49.

- **Runs on .NET 10** - Microsoft ended support for .NET 8 in November 2026. From 1.47 or 1.48 update in the app: if the computer has no .NET 10 yet, a card asks first and can install it. From 1.46 or earlier download `GhostDeck-win-x64-net10.exe` by hand.
- **Status → Disks answers more** - the week against the one before, the record day, the hour with the most writes, who writes to each drive, programs that are new today, the eight files written to most, the last seven days hour by hour, and each drive's temperature.
- **Save or copy this view** - as a picture or as text, for the whole view or one drive, with your Windows user name left out of the folder paths.
- **A daily limit for a whole drive, a weekly summary card and a disk write row in the gaming overlay** - all three off until you turn them on. The report after a game says how much was written while it ran.
- **Updates say what happened** - no connection, a download that stopped, a Windows restart that .NET asks for.
- **Laptops with one fan** - the switch that writes to both fan tables and the two-table test start only when the tables could be read first, and the fan tests give the fans back even when the laptop refuses a write; GF63 Thin 9SC joins the single-fan models ([#368](https://github.com/wygodad/ghostdeck/issues/368), thanks **@kilimon**).
- **Backup WMI path** - a GS66 Stealth 10UH with a BIOS named `E16V3INV` is recognised ([#415](https://github.com/wygodad/ghostdeck/issues/415), thanks **@paehler**).
- **Models** - Raider GE78 HX Smart Touchpad 13V, Prestige A16 AI+ A3HMG / Summit A16 AI+ A3HMTG, Crosshair A16 HX E8WGXK, GS66 Stealth 10UE / 10UH and Katana 17 B12UCXK / B12VGK / B12VEK tested; Crosshair 16 HX E14WGK, Stealth A18 AI+ A3XWHG / A3XWJG and Alpha 15 A3DDK new; model database 20270126, 168 models, 68 tested.

---

## v1.48.0 - See what writes to your SSD, a disk write alert, and a dark title bar
*2026-12-05*

Illustrated tour: **[What's new in GhostDeck 1.48.0](Whats-new-in-GhostDeck-1.48.0)**. Missed 1.47.0? Its tour is **[here](Whats-new-in-GhostDeck-1.47.0)** - everything in it is in this version too.

- **Status → Disks** - how much is written to each drive: the rate now, the last hour, today, seven days as bars you can move back week by week, the total since the drive was new and the drive's own wear figure. Always on, from the drive's own counter.
- **... and what writes it** - with *Track files and programs* on (off by default), the ten programs that wrote most and, drive by drive, the folders and files, from the last hour to all time. The history stays on your computer: thirty days in detail, older days by folder, delete it month by month, export as CSV.
- **Disk write alert** (Settings → Automation, off by default) - one program above a limit on one disk in an hour or a day: an on-screen message, a card and a line in the change history, with a list of programs and folders to leave out.
- **Three Dashboard widgets** - today's figure, the hours as bars, the programs that write the most.
- **The dark theme reaches the title bar and the scroll bars**, and **GhostDeck asks the hardware less often** (readers share one reading; a minimized window stops reading).
- **Backup WMI path** - the path test starts after a cold boot without Dragon Center ([#368](https://github.com/wygodad/ghostdeck/issues/368), thanks **@kilimon**).
- **Models** - Vector GP77 13VG and Katana 17 HX B14WGK / B14WFK tested, Crosshair A16 HX E8WGXK new, GF63 Thin 11UC / 11SC fan curve verified; model database 20270105, 165 models, 63 tested.

---

## v1.47.0 - Ready for .NET 10, menus in GhostDeck's colours, and six small things
*2026-11-24*

Illustrated tour: **[What's new in GhostDeck 1.47.0](Whats-new-in-GhostDeck-1.47.0)**. Missed 1.46.0? Its tour is **[here](Whats-new-in-GhostDeck-1.46.0)** - everything in it is in this version too.

- **An update that needs a newer .NET asks first** - install .NET with the update (Microsoft's own installer, hash and signature checked), download it yourself, or cancel; the only time GhostDeck ever installs anything. It prepares the move to .NET 10.
- **Right-click menus in GhostDeck's colours** - the tray menu and the scene card's menu follow the dark or light theme (thanks **@ymg2006** for the idea).
- **Fan Boost until the laptop has cooled**, **buttons on the temperature alert card** (*Turn on Fan Boost*, *Switch to Silent*), an **automation pause**, **scenes to a file and back**, and **History charts as a picture**.
- **Older laptops on the backup WMI path** - recognised after a cold boot without Dragon Center ([#230](https://github.com/wygodad/ghostdeck/issues/230), thanks **@scorvus99**), the fan curve checked and written again if the controller replaced it ([#352](https://github.com/wygodad/ghostdeck/issues/352)), and a fan-curve report that explains itself ([#354](https://github.com/wygodad/ghostdeck/issues/354)).
- **Models** - GS66 Stealth and Raider A16 HX B8WH tested, Vector GP77 13VG and Prestige 16 AI+ MercedesAMG B2VMG new, GS66 Stealth 10UE / 10UH and GL65 / GP65 Leopard on the backup path; model database 20261221, 164 models, 61 tested.

---

## v1.46.0 - Processor power in watts, an extended power test, and MSI's own fan-speed formula
*2026-11-13*

Illustrated tour: **[What's new in GhostDeck 1.46.0](Whats-new-in-GhostDeck-1.46.0)**. Missed 1.45.0? Its tour is **[here](Whats-new-in-GhostDeck-1.45.0)** - everything in it is in this version too.

- **Processor power in watts** - from Windows' own Energy Meter counters, no driver: a box on Status, a row in the overlay, a Dashboard widget with three looks (number, dial, a 2-30 minute trail with a scale and the reading at the cursor), the `cpuWatts` field of `--status`, and a **CPU W** column in the power test.
- **Power test: the extended run** - for laptops that heat up or change state during any run: a two-minute warm-up nobody scores, then Balanced before and after every profile, 90 s per phase, so each profile is read against its own two neighbours and the report says per profile whether its figure is readable. A **processor only** box leaves the graphics chip idle. A standard run that drifted now points at the extended one.
- **Fan speed** - MSI Center's own formula (480000 / register) on every path, and the tachometer read as a 16-bit pair on every model, the backup WMI path included; the fan sweep and the two-table test see those tachometers too ([#347](https://github.com/wygodad/ghostdeck/issues/347), thanks **@bengervais**).
- **Message cards** - 15 px semibold body text, and a long title wraps instead of running off the card ([#348](https://github.com/wygodad/ghostdeck/issues/348), thanks **@M-Essa11**).
- **Statistics** - with the anonymous statistics on, the weekly report names each widget type's main colour and dial style; *Show what will be sent* shows both. Anyone who agreed before this version is asked again, and nothing is sent until they answer.
- **Models** - GF63 Thin 9SC tested ([#344](https://github.com/wygodad/ghostdeck/issues/344), thanks **@Heroofdarkness7788**), Raider A18 HX A7VIG confirmed by a second owner ([#349](https://github.com/wygodad/ghostdeck/issues/349), thanks **@Shadeqrn**), Creator 16 AI Studio A1VHG with fan RPM; model database 20261211, 160 models, 59 tested.

---

## v1.45.0 - Settings for the Dashboard's widgets, history charts, and layouts to save and share
*2026-11-11*

Illustrated tour: **[What's new in GhostDeck 1.45.0](Whats-new-in-GhostDeck-1.45.0)**. Missed 1.44.0? Its tour is **[here](Whats-new-in-GhostDeck-1.44.0)** - everything in it is in this version too.

- **Settings for the widgets** - ⋯ → Settings… on a tile (all but the Community tile), with a live picture: colours from a palette of twelve, your own label, a segmented or continuous dial, the scale and warning thresholds of a ring, which lines the fan curve draws, MHz or GHz.
- **Copies** - the same widget several times, each copy with its own settings (up to 200 widgets on a Dashboard); Profiles, Quick toggles, Scenes and Memory show only what you tick, down to one profile or one switch in a single cell.
- **New looks** - Scenes as a list, tiles or buttons; the Charge limit as segments, a battery bar or a single cell.
- **Three history widgets** - temperatures, fan target and fan speed over the last 5 to 60 minutes, with the reading at the cursor; no extra read of the hardware.
- **Layouts** - keep the Dashboard under a name, load it back, write it to a file or read one; a widget's style travels the same way. Data only, checked whole before anything changes.
- **Catalogue** - what you have not added yet comes first; a badge and an outlined button mark what is already there.
- Also: the refresh interval of the Dashboard (1.5, 3 or 5 s), memory that no longer grows with the layout, a card when the settings file cannot be written, 8 columns on a new installation.

---

## v1.44.0 - The Dashboard: your own screen of widgets, and what the community uses
*2026-11-08*

Illustrated tour: **[What's new in GhostDeck 1.44.0](Whats-new-in-GhostDeck-1.44.0)**. Missed 1.43.0? Its tour is **[here](Whats-new-in-GhostDeck-1.43.0)** - everything in it is in this version too.

- **Dashboard tab** - a grid of widgets you arrange yourself: profile tiles, temperature and fan rings, CPU usage and clock, the fan curve with its live operating point and a trail, scenes, quick toggles with icons, memory and disks, the charge limit. Edit layout to drag, resize, remove and add, pick the grid density (Auto, 4, 5, 6 or 8 columns), a ⋯ on every tile for details and size. One painted surface, a 1.5 s tick that repaints only what moved. The first tab and the one GhostDeck opens on; Settings → General brings Scenarios back.
- **Catalogue and widget card** - every widget as a card with its picture, description and rating; the widget card opens from a tile's ⋯, a Catalogue card or the edit panel, with your five stars and the community's numbers.
- **Anonymous weekly statistics, opt-in** - a consent card once after a start, the switch and *What we collect* / *Show what will be sent* in Settings → System. One small report a week with no identifier, no address, no names, no file or game names; a proof of work and a random salt on the way out, a **signed summary** on the way back that the app verifies before showing anything.
- **What the community uses** - with the statistics on: Popular / A-Z in the catalogue, POPULAR badges, ratings and shares; the **Statistics view** with active installs week by week, a dot map of the world, languages and laptop models, a short entrance and hover details; the **Community tile** on the Dashboard. `--stats-demo` shows it all on a built-in sample.
- **Also** - fan sweep findings with a "no gain above N %" line and the legend above the chart; a card before the two-table test on two-fan laptops, and a stopped fan counted as a low reading; the backup WMI path on the GE66 Raider 10SF, Delta 15 A5EFK and GF65 Thin 10SD / 10SDR / 10SE, keyboard backlight on the GF65 Thin 10UE, the firmware number read from the MSI_Software block; model database 20261203 with 160 models and 58 tested; the tray action lists in Settings → System shown whole.

---


## v1.43.0 - The two-table fan test, a switch for single-fan laptops, and how even the frames were
*2026-10-30*

Illustrated tour: **[What's new in GhostDeck 1.43.0](Whats-new-in-GhostDeck-1.43.0)**. Missed 1.42.0? Its tour is **[here](Whats-new-in-GhostDeck-1.42.0)** - everything in it is in this version too.

- **The two-table test** ([#224](https://github.com/wygodad/ghostdeck/issues/224), [#293](https://github.com/wygodad/ghostdeck/issues/293), thanks @DeimosCreator) - every MSI laptop keeps two fan-curve tables even with one fan, and that fan listens to both. A new sub-tab on the Report page (the fourth card on its start screen) writes six pairs of flat values into the two tables, records the fan and says whether it follows table 1, table 2 or the higher of the two; the report goes to the clipboard, to a file you can open with a click, and to a new GitHub form. The same run sits on the Fan curve page's In action view next to the sweep.
- **"Write to both fan tables"** - an experimental, opt-in switch for single-fan laptops: your one curve goes into both tables, so the fan can slow below the factory minimum. A consent card explains what changes, table 2 is saved when the switch goes on and restored when it goes off. The whole story: [docs/TWO-FAN-TABLES.md](https://github.com/wygodad/ghostdeck/blob/main/docs/TWO-FAN-TABLES.md).
- **How even the frames were** - after a game, the session popup shows the median frame time, the 95 % and 0.1 % lows and a strip of frame times; Status → Gaming draws the frame spread of a saved game as a chart with an *All frames visible* switch, bubbles, a help card and one stutter count shared by chart, popup, table and export.
- **FPS snapshot on Ctrl+Shift+F12** - a text file on the Desktop with the last 30 seconds: FPS, 1 % low, frame times, stutters, temperatures, fan speeds and the profile.
- **Low-FPS alert** - Settings → Gaming: pick a threshold and a toast tells you when a game falls below it for three seconds, with the temperatures at that moment.
- **Fan curve, In action** ([#172](https://github.com/wygodad/ghostdeck/issues/172), thanks @UzaydaGezen) - readings whose labels would overlap form one group with a range and a count; the Models tab marks your own variant inside a shared entry name.
- **Fixed:** Report page rows, labels and the progress bar at 200 % display scale; the Panic reset caption after a language switch; the Turkish Extreme tile.
- **Model database** (shipped as it happened, up to 20261119): Cyborg 15 AI A1VFK / A1VEK, Raider GE68HX 13V and Creator 16 AI Studio A1VHG promoted to Tested (57 Tested, 159 recognised); fan RPM as 16-bit pairs on the Cyborg 15 A12VF / A13VF / A13VE and on the Raider GE78HX 13V / Vector 17 HX A14V; curves verified on four more models; GS66 Stealth and GE66 Raider 10SF on the backup path.

---

## v1.42.0 - A verified updater, real command results, text that fits at any display scale
*2026-10-24*

Illustrated tour: **[What's new in GhostDeck 1.42.0](Whats-new-in-GhostDeck-1.42.0)**. Missed 1.41.0? Its tour is **[here](Whats-new-in-GhostDeck-1.41.0)** - everything in it is in this version too.

- **Security hardening** - the in-app updater verifies the signature and the version of the downloaded release before anything is replaced, and a swap that fails puts the previous version back; the command channel reads with a length cap and a deadline, and every command reports its real result; a settings backup is imported all or nothing; the build and release workflows reference every GitHub action by its commit. The code behind these paths went through an independent security review in October 2026. What is signed and what the app checks, on one page: [Security](Security).
- **Text that fits at any display scale** ([#172](https://github.com/wygodad/ghostdeck/issues/172), thanks @UzaydaGezen) - every page gone through at 100, 150, 200 and 250 %: boxes, rows and buttons grow with their text, lists are as wide as their longest value, long labels wrap, the header icon buttons, help dots, swatches, slider handles and list arrows grow with the scale; the on/off switches grow by a quarter and the Status gauges by half of the scale's growth.
- **Turkish headings in capitals** - "PİL SAĞLIĞI" instead of "PİL SAĞLıĞı": headings follow the rules of the selected language.
- **On-screen notifications at 125-150 %** - a short title stays on one line, "75°C" is never split, the title and the message start in the same column.
- **Older laptops recognised in every scenario** ([#257](https://github.com/wygodad/ghostdeck/issues/257), [#268](https://github.com/wygodad/ghostdeck/issues/268)) - the layout check no longer uses a value that follows the MSI Center scenario, so a laptop started in Balanced or Extreme shows its fan readings and gets the offer to send a report.
- **Crosshair presets from the tray** - the tray's *Crosshair* entry becomes a submenu once a preset exists; Settings → System → *Tray menu* gets switches for the gaming overlay entries and for the crosshair entry.
- **Updates tab** - a long status wraps beside the buttons or goes under them, the release history moves down, the buttons grow with the scale and their text; the download block keeps one place while the percentage counts up, and "Checking the signature…" follows the download.
- **Copies of your settings, kept by the app** - up to 150 copies in the app folder (at start when a preference changed, before every import, by hand), *Restore* and *Delete* on the Backup card; a settings file the app cannot read is kept, not replaced.
- **The complete change history on Status** - every entry in a file the app never trims; the Change log tab shows all of it with a range, a search field, sortable columns and rows that come in as you scroll; *Clear the history* copies everything first. Guide: [CHANGE-HISTORY.md](https://github.com/wygodad/ghostdeck/blob/main/docs/CHANGE-HISTORY.md).
- **Settings messages as GhostDeck cards** - backup import and export and the diagnostics package report in cards, like every other message of the app; after an import every page is built again, so scenes and presets show at once.
- **Fixed:** in-app updates in folders with national letters in the path; the power test puts the starting profile back after a partly written profile and reports a failed restore; every long dash in the app's texts became a short dash or a comma.
- **Model database** (`DataVersion 20261029`, shipped as it happened): Vector GP68 HX 13V promoted to Tested ([#262](https://github.com/wygodad/ghostdeck/issues/262), [#263](https://github.com/wygodad/ghostdeck/issues/263), [#264](https://github.com/wygodad/ghostdeck/issues/264)), Katana 17 HX B14WGK fan curve verified ([#266](https://github.com/wygodad/ghostdeck/issues/266)), Katana 17 HX B14WFK added to that entry ([#269](https://github.com/wygodad/ghostdeck/issues/269)), a third clean power test on the Thin 15 B12UCX / B12VE ([#271](https://github.com/wygodad/ghostdeck/issues/271)).

**Full changelog:** [1.42.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.41.0 - Pick the exact turbo mode, a rebuilt Models tab, autostart on battery
*2026-10-20*

Illustrated tour: **[What's new in GhostDeck 1.41.0](Whats-new-in-GhostDeck-1.41.0)**. Missed 1.40.0? Its tour is **[here](Whats-new-in-GhostDeck-1.40.0)** - everything in it is in this version too.

- **Choose the exact CPU turbo mode** ([#221](https://github.com/wygodad/ghostdeck/issues/221), [discussion #141](https://github.com/wygodad/ghostdeck/discussions/141)) - two lists with every mode your Windows offers, plugged in and on battery, each with a plain description and an icon for what it really does (less power, turbo, max turbo, asks for more); the turbo switch, hotkey, scenes and `--turbo` work as before; the **By profile** table sets the turbo modes per GhostDeck profile; a help card explains every mode and autonomous mode. Guide: [docs/WINDOWS-POWER.md](https://github.com/wygodad/ghostdeck/blob/main/docs/WINDOWS-POWER.md).
- **Models tab in five sub-tabs** - Start (your laptop, the database in numbers, growth, closest to tested, recent changes), List (filters, NEW badge, row details), Features, Series and Community, all computed from the signed model database.
- **Hardware readings unavailable** - after more than 10 seconds without readings, the tray, the overlay and Status show a dash instead of frozen numbers, and the change log records the gap.
- **Fixed:** Start with Windows on battery and Fan Boost auto-off for Fan Boost switched on outside the app ([#172](https://github.com/wygodad/ghostdeck/issues/172)); "Show it there" on laptops with Modern Standby; the Windows power state in the power test and backup path test reports ([#236](https://github.com/wygodad/ghostdeck/issues/236), [#230](https://github.com/wygodad/ghostdeck/issues/230)); MSI Center 2.0.49+ "ECO-Silent" note in the diagnostic scripts; CLI help.
- **Model database** (`DataVersion 20261026`, shipped as it happened): GF65 Thin 10UE Tested through the backup WMI path ([#230](https://github.com/wygodad/ghostdeck/issues/230)), dates and report numbers for every model, credits and a verified curve ([#254](https://github.com/wygodad/ghostdeck/issues/254), [#256](https://github.com/wygodad/ghostdeck/issues/256), [#258](https://github.com/wygodad/ghostdeck/issues/258), [#260](https://github.com/wygodad/ghostdeck/issues/260)).

**Full changelog:** [1.41.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.40.0 - A crosshair, MSI True Color, and the backup WMI path for older laptops
*2026-10-18*

Illustrated tour: **[What's new in GhostDeck 1.40.0](Whats-new-in-GhostDeck-1.40.0)**. Missed 1.38.0? Its tour is **[here](Whats-new-in-GhostDeck-1.38.0)** - everything in it is in this version too.

- **Crosshair** ([discussion #247](https://github.com/wygodad/ghostdeck/discussions/247)) - drawn over any game as a small window that never takes the focus: eleven shapes or your own PNG, colour, size, rim, softness, rotation and offset, click effects, presets, share codes (`GDX1.…`), PNG / SVG export; a hotkey (`Ctrl+Alt+F12`, shipped disabled), the tile on Scenarios, the tray, a scene field, `--crosshair` and `ghostdeck://crosshair`. Settings → Gaming opens on a Start view with a tile per feature.
- **MSI True Color profiles, experimental** ([discussion #150](https://github.com/wygodad/ghostdeck/discussions/150), [#204](https://github.com/wygodad/ghostdeck/discussions/204)) - sRGB, Gamer, Movie, Anti-Blue, Office, AdobeRGB, Display P3 switched from a card under Settings → System, the tray, a scene field, `--truecolor` and `ghostdeck://truecolor`. GhostDeck asks the running True Color application and reads the profile it records; off by default, confirmed on True Color 5.1.24.0 only, other versions through a one-click test on your own machine.
- **Backup WMI path for older laptops** ([#48](https://github.com/wygodad/ghostdeck/issues/48), [#117](https://github.com/wygodad/ghostdeck/issues/117), [#230](https://github.com/wygodad/ghostdeck/issues/230)) - firmware of the Dragon Center generation refuses the EC control interface; on a model whose block layout is on record (GF65 Thin 10UE, Delta 15 A5EFK) GhostDeck now works through the device's data blocks: profiles, temperatures, fan duty and RPM, the fan curve on the GF65. A built-in path test unlocks switching on your machine; a laptop with the known layout but no entry runs in monitoring-only mode and "Report my model" captures the blocks. Guide: [Older MSI laptops: the backup WMI path](https://github.com/wygodad/ghostdeck/blob/main/docs/BACKUP-PATH.md).
- **Sliders take the mouse wheel, the arrow keys and a double-click.**
- **An older version no longer erases the settings of a newer one** (from this version on).
- **Fixed:** Settings cards laid out for the width before the scrollbar; the language change left the "Report my model" window half translated; "Report my model" names the tile in MSI Center Pro and 2.0.49+; the power test report names a phase that did not run evenly.
- **Model database** (`DataVersion 20261021`, shipped as it happened): Prestige 16 AI Studio B1VFG Tested on arrival ([#237](https://github.com/wygodad/ghostdeck/issues/237)), Titan 18 HX A14V / Raider 18 HX A14V ([#239](https://github.com/wygodad/ghostdeck/issues/239)) and Raider GE68 HX 14VGG ([#244](https://github.com/wygodad/ghostdeck/issues/244), [#245](https://github.com/wygodad/ghostdeck/issues/245)) promoted to Tested, Vector GP66 12UGS fan curve verified ([#249](https://github.com/wygodad/ghostdeck/issues/249), [#250](https://github.com/wygodad/ghostdeck/issues/250)), block layouts for the GF65 Thin 10UE and the Delta 15.

**Full changelog:** [1.40.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.38.0 - Profiles from the taskbar, ghostdeck:// links, GhostDeck cards, the integrated GPU
*2026-10-07*

Illustrated tour: **[What's new in GhostDeck 1.38.0](Whats-new-in-GhostDeck-1.38.0)**. Missed 1.37.0 three days earlier? Its tour is **[here](Whats-new-in-GhostDeck-1.37.0)** - everything in it is in this version too.

- **Taskbar jump list** - a right-click on the GhostDeck taskbar button, or on the pinned icon, lists the profiles in your order, every scene, Fan Boost on / off and the panic reset; a pinned GhostDeck carries the icon style chosen in Settings.
- **`ghostdeck://` links** - `ghostdeck://scene/Gaming`, `ghostdeck://profile/silent`, `ghostdeck://fanboost/on/300` and every other state-changing command, for a Stream Deck, AutoHotkey, a shortcut or a browser; no plugin, no administrator prompt while the app runs (Settings → System switches the registration off).
- **Fewer administrator prompts** - the exe no longer demands administrator rights at launch; the app asks for them itself when it really starts. A launch that only hands a command to the running app runs without a prompt. A scene, the overlay or the Windows-key lock asked for from the command line with no app running now starts the app.
- **Every message from the tray is a GhostDeck card** - the update, announcements, the end of travel mode, a charge limit changed outside the app, the temperature and SSD alerts, refused shortcuts, a refused link; shown without taking the focus. The temperature and SSD alerts have two switchable channels (on-screen message, card), both on by default. The update card's "Install" opens the Updates tab with the download running.
- **Integrated graphics card** ([discussion #101](https://github.com/wygodad/ghostdeck/discussions/101)) - on Status ("iGPU: 7 % · 1.9 GB") and as an overlay item; "GPU load" and "VRAM" now describe the discrete card alone, and the power test loads that card.
- **CPU turbo boost and the microphone in scenes.**
- **SSD temperature in the tray, and a colour marker on every temperature icon** ([discussion #150](https://github.com/wygodad/ghostdeck/discussions/150)) - bar / dot / corner / none, editable colours.
- **CPU model in the overlay, clearer overlay labels** (CPU%, Frametime, CPU clock, Battery, Time left, Charge limit).
- **The fan rings show the "curve target"** - the fan curve's target for the current temperature on MSI's 0-150 scale, with a help dot; the measured speed is the rpm readout under the rings.
- **Settings refresh one card, not the page** (about 0.05 s instead of 0.4 s) and the tabs open without pauses.
- **Fixed:** a CLI command sent to the running app was carried out twice (since 1.21); card titles keep their "&"; the language change no longer leaves old controls behind.
- **Model database** (`DataVersion 20261011`, shipped as it happened): Katana 15 B13VGK named on `1585EMS1` ([#235](https://github.com/wygodad/ghostdeck/issues/235)), second confirmation of `15M1IMS2` ([#234](https://github.com/wygodad/ghostdeck/issues/234)), RPM readouts confirmed on `15Q3EMS1` and `15PKIMS1` ([#145](https://github.com/wygodad/ghostdeck/issues/145), [#228](https://github.com/wygodad/ghostdeck/issues/228), [#236](https://github.com/wygodad/ghostdeck/issues/236)).

**Full changelog:** [1.38.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

## v1.37.0 - Windows power, Apex, and 20 more machines tested
*2026-10-04*

Illustrated tour: **[What's new in GhostDeck 1.37.0](Whats-new-in-GhostDeck-1.37.0)**.

- **Windows power card** ([discussion #141](https://github.com/wygodad/ghostdeck/discussions/141)) - a **CPU turbo boost** switch (the hidden *Processor performance boost mode* of the active power plan; previous values saved per plan, shown, and restored with one click; the two power sources switchable separately) and the **Windows power mode**, set directly or on *Auto: profile* through an editable mapping. *Restore Windows settings* puts back everything the app changed. Documented Windows APIs, no EC involved - works on any laptop. CLI: `--turbo on|off|status`.
- **Apex switch** ([#226](https://github.com/wygodad/ghostdeck/issues/226)) - on boards with a recorded fourth performance value the Extreme tile carries its own toggle; the first clean measurement came back at +34 % delivered work over Balanced, against +16 % for plain Extreme.
- **Fan RPM on boards with 16-bit tachometers** ([#76](https://github.com/wygodad/ghostdeck/issues/76), [#90](https://github.com/wygodad/ghostdeck/issues/90), [#145](https://github.com/wygodad/ghostdeck/issues/145)) - twelve boards whose readout had to stay off now show their fan speed.
- **Startup profile** ([discussion #178](https://github.com/wygodad/ghostdeck/discussions/178)) - "Last used", or one fixed profile applied at every app start.
- **Your own profile order** ([discussion #101](https://github.com/wygodad/ghostdeck/discussions/101)) - Standard, By power, or any order; the tiles, the tray menu, the profile lists and "next profile" follow it.
- **Microphone switch** ([discussion #231](https://github.com/wygodad/ghostdeck/discussions/231)) - mute the default Windows recording device from a brick, a hotkey (`Ctrl+Alt+F11`, off by default) or `--mic on|off`; works on any laptop.
- **The firmware guard explains itself** ([#212](https://github.com/wygodad/ghostdeck/issues/212)) - after a BIOS update a card says what is paused and restores it with one button.
- **Small editors redrawn as GhostDeck cards** - the scene editor, the schedule rule, the profile mapping and the name prompt: segments visible at once, card-styled lists, the missing part marked instead of a second message window.
- **Drop-down lists drawn by the app** - the system list control is slow where other programs watch window events; on such a machine the Settings page now builds in 0.4 - 0.5 s instead of 2.8 s and the Fan curve page in under 0.05 s instead of 1.6 - 1.9 s.
- **Settings: the Notifications tab is now Automation** and holds the scene schedule; the Start tiles show the Windows power mode, a switched-off turbo and the active schedule rules.
- **Tray temperature icons answer the mouse like the main icon**, and a right-click on one no longer fails after the menu was rebuilt ([#205](https://github.com/wygodad/ghostdeck/issues/205)); long toasts wrap instead of stretching across the screen, and toast titles say "GhostDeck".
- **Power test**: the "machine was not idle" check scales with the processor ([#146](https://github.com/wygodad/ghostdeck/issues/146)). The Super Battery register is written through its mask ([#170](https://github.com/wygodad/ghostdeck/issues/170)).
- **20 machines promoted to tested (28 → 48) and eight new boards recognised (148 → 156)**, with verified curves, tachometers, corrected recipes and new retail names on many more. Details and thanks on the illustrated page; everything shipped through the signed model database as it happened.

**Full changelog:** [1.37.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.36.0 - Fan curves up to 150 %
*2026-08-24*

Illustrated tour: **[What's new in GhostDeck 1.36.0](Whats-new-in-GhostDeck-1.36.0)**.

- **The fan-curve speed scale now reaches 150 %** - the same top MSI Center's own Advanced sliders allow (and MControlCenter permits for every model). Byte-proven on the reference GE78HX: MSI Center's Save stores 150 % as `0x96` in the curve table, and the fans audibly spin past their "100 %" level.
- **All four views, the points table, presets and the fan sweep** cover the new range; the sweep gains a 150 % measurement step.
- **Live fan readings above 100 % show as themselves** - a boost reading like 120 % is no longer displayed as 100 %.
- **Built-in presets and intent tiles still never exceed 100 %** - the higher range is used only when you drag a slider there yourself. The ceiling is per model in the signed database, so a board can be lowered without a release if it ever proves to misbehave.
- **The curve editor turns on for the Prestige 16 Studio / Summit E16 Flip** (`1594EMS1`), whose factory top slider is a genuine 130 %.
- The chart audibility-zone labels no longer clip at 140 % display scaling.
- **Six machines promoted to tested (23 → 28) and a 148th model recognised** - Creator M14 A13VE, Raider GE68 HX 14VIG / Vector 16 HX A13V, Stealth 14 Studio A13VF, Raider GE78 HX 14VHG, Katana GF66 12U / Sword 15 A12UC, Prestige 16 Studio / Summit E16 Flip, plus the new Vector A16 HX A8WIG - with verified curves and tachometers on several more boards. Details and thanks on the illustrated page; everything ships through the signed model database.
- **Experimental writes are per model now** - the switch names the detected machine's firmware prefix and unlocks writes for that machine alone, instead of unlocking every unverified model at once.
- **The tray's Fan curve submenu marks the active preset** ([#100](https://github.com/wygodad/ghostdeck/issues/100)) - decided from the live EC byte and the preset's points, and tray-applied presets mirror into the Fan curve tab.
- **The comparison chips moved to their own full-width row**, with a Compare checkbox that hides the row when unused.

**Full changelog:** [1.36.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.35.0 - GPL, a 2.5 MB download, and one manual update
*2026-08-17*

Illustrated tour: **[What's new in GhostDeck 1.35.0](Whats-new-in-GhostDeck-1.35.0)**.

- **Install this one by hand.** The release file is now `GhostDeck-win-x64.exe`, so the updater in 1.34.0 cannot swap it for you: pressing Install reports a failed download and opens the release page. That is expected, your installed copy is left untouched, and updates after this one work normally again.
- **The download is 2.5 MB instead of 160 MB.** GhostDeck no longer carries the entire .NET runtime inside the executable, so it needs the **[.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0)** installed - most machines already have it. Roughly sixty times smaller, and updates are correspondingly quicker.
- **The code is now [GPL-3.0-or-later](https://github.com/wygodad/ghostdeck/blob/main/LICENSE).** Releases through v1.34.x were published under MIT for material the project had the right to license that way, and those grants remain in effect. For ordinary use nothing is restricted: free, no account, no telemetry. What changes is downstream - a modified version someone distributes has to be licensed on the same terms, with the corresponding source made available.
- **Branding is handled separately from the code licence** ([TRADEMARK.md](https://github.com/wygodad/ghostdeck/blob/main/TRADEMARK.md), [LICENSE-ASSETS.md](https://github.com/wygodad/ghostdeck/blob/main/LICENSE-ASSETS.md)), so a modified build cannot present itself as the official one. Forks are welcome and always were.
- **[THIRD-PARTY-NOTICES.md](https://github.com/wygodad/ghostdeck/blob/main/THIRD-PARTY-NOTICES.md)** records where the hardware knowledge came from: the upstream files referenced in [msi-ec](https://github.com/BeardOverflow/msi-ec) and [MControlCenter](https://github.com/dmitry-s93/MControlCenter), what hardware information was used from each, and the difference between where a mapping originated and whether it has since been confirmed on hardware. No source files are copied from either project.
- **Any charge limit between 20 and 100 %** instead of three fixed steps, and GhostDeck now notices when something else changes the limit and follows it.
- Banners are raster images now, and the weekly upstream comparison no longer treats two different battery-charge registers as interchangeable.

**Full changelog:** [1.35.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.34.0 - Four views of your fan curve, and a sweep that measures the fans
*2026-08-16*

Illustrated tour: **[What's new in GhostDeck 1.34.0](Whats-new-in-GhostDeck-1.34.0)**.

- **The Fan curve tab is now four views of one curve.** **Chart** (the editor, plus a live operating point, audibility zones, intent tiles derived from your model's factory curve, comparison layers and a points table you can type into), **Equalizer** (one fader per point, wheel for single steps), **Deck** (rotary dials with the factory shape as a ghost, and a crossfader that blends the whole curve between two shapes) and **In action**.
- **In action draws the last hour of reality over your curve** - one dot per reading, temperature against what the fan really did - so you can see whether the laptop follows the curve at all. It never edits anything.
- **Fan sweep**: holds the fans at 30/45/60/80/100 % for 6 s each, records the tachometers and the reaction time, and says in plain language what it found - whether each fan followed the command, whether one has a floor, whether they disagree, whether anything was slow to settle. It names the exact registers before writing them, borrows Balanced from Silent for the test and gives Silent back, and restores your curve and fan mode on every exit path. The last 30 runs are kept and can be re-opened and re-exported.
- **Fifteen interface languages** - 日本語, 한국어, 中文（繁體）, Türkçe, Tiếng Việt, Bahasa Indonesia and Italiano join the previous eight, with every string translated and a CI gate that keeps it that way.
- **Every release in Updates has a Wiki button** that opens its illustrated tour.
- **Scrolling and resizing fixed properly** ([#9](https://github.com/wygodad/ghostdeck/discussions/9)): labels now scroll with the page they belong to, and the horizontal scrollbar that appeared after maximize/restore is gone. Both causes were measured, not guessed, and are written down in `docs/RENDERING.md`.
- **A shortcut Windows refuses now says so** ([#92](https://github.com/wygodad/ghostdeck/issues/92)), instead of silently doing nothing; a fan spinning slower than its sensor can express no longer reports ~9958 RPM.
- **Model database:** the GE66 Raider / GP66 Leopard gets its Balanced power limit right ([#52](https://github.com/wygodad/ghostdeck/issues/52), thanks @krystian-pytlik - measured, not assumed), and the Creator M14 A13VE is added as experimental ([#91](https://github.com/wygodad/ghostdeck/issues/91), thanks @otherpartsoftheworld-spec).

**Full changelog:** [1.34.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.33.0 - Travel mode for the charge limit, and an SSD temperature alert
*2026-08-12*

Illustrated tour: **[What's new in GhostDeck 1.33.0](Whats-new-in-GhostDeck-1.33.0)**.

- **Travel mode** (Settings → Power; `--travel <days|off>`): one click charges the battery to 100% for a trip and the previous limit returns on its own after 3/7/14/30 days (CLI: 1-90). The revert survives the app being off - it is caught up at the next start, even by a one-shot CLI call. Any manual limit change cancels the pending return, automatic scenes cannot defeat an active trip, and the charge limit is now re-applied after every wake (hibernation could silently drop it on some boards).
- **SSD temperature alert** (Settings → Notifications, opt-in): watches the hottest drive through Windows storage APIs, so it works on every machine, including models without EC control. 30 s dwell, 5-minute cooldown, OSD + tray notification + change log.
- **Notifications card**: the three groups are visually separated and a one-click **Restore defaults** resets the card.
- **Tray temperature icons**: a sleeping GPU shows `--` instead of its icon vanishing.

**Full changelog:** [1.33.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.32.0 - Refresh controls follow your panel, and "unsupported" says why
*2026-08-11*

Illustrated tour: **[What's new in GhostDeck 1.32.0](Whats-new-in-GhostDeck-1.32.0)**.

- **Every refresh-rate control targets the built-in panel** ([#69](https://github.com/wygodad/ghostdeck/issues/69)): with an external monitor set as primary, the Power card, scenes, the AC/battery auto-switch and `--refresh` no longer retune the wrong screen. The card names the display it controls (EDID name when the panel reports one), and the page follows dock/undock and display-mode switches live.
- **Scenes remember WHICH physical display their rate was chosen for** (via the monitor's stable `monitorDevicePath` identity) and skip it when a different display is being controlled - a scene saved against an external monitor never retunes the panel after undocking. Re-save an older scene once to bind the identity.
- **The startup probe says WHY there is no EC control** instead of one generic "unsupported": a fresh Windows install missing the MSI WMI schema is named as such (fix: install MSI Center once - [the full story with measurements](https://github.com/wygodad/ghostdeck/blob/main/docs/MSI-WMI-SCHEMA.md)), a firmware that refuses the interface, denied access and momentary WMI failures (retried automatically) each get their own message. Hard failures land in `errors.log`, and diagnostics gained `wmi-interface.txt`.
- **Model database:** `158NIMS1` now names both the Bravo 15 C7V and the Katana A15 AI B8VG and gained RPM addresses ([#80](https://github.com/wygodad/ghostdeck/issues/80), thanks @Lofre); the report forms gained an optional "Actual model (if different)" field.

**Full changelog:** [1.32.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.31.0 - The Power test loads the GPU too, and checks itself
*2026-08-10*

Illustrated tour: **[What's new in GhostDeck 1.31.0](Whats-new-in-GhostDeck-1.31.0)**.

- **The Power test loads the discrete graphics chip alongside the processor**, identically in every phase - a CPU-only load cannot see a profile that raises a power budget the two chips share, and on one AI-generation board that made three different modes read the same. The report header states which load the run had; a machine without a usable discrete GPU simply runs processor-only, stated. On the reference board the profiles became more distinguishable (Extreme vs Silent: 1.82x -> 1.98x). The thermal stop watches both chips.
- **The baseline is measured twice**: BALANCED opens and closes the run, the repeat row prints the drift of the whole run, and a new *Baseline check* section says in words whether the comparison stands. A run carried by heat soak or running order now convicts itself. The load kernel was also steadied to identical work per block, removing a drift that could move a phase's figure by a few points.
- **Report / verify opens on a start screen** - three tiles saying what each test answers, what it needs (two need MSI Center as a reference, the Power test needs nothing) and what it writes.
- **Status shows the GPU core clock against its own ceiling** ("2280 MHz · 73 %"), read from Windows itself with no vendor software; a click-open **?** bubble names the adapter and explains the figure. The same themed, stay-until-dismissed bubbles now back every ? in the app.
- **Vector 16 HX AI A2XWHG / A2XWIG (`15M3EMS1`) is Tested** ([#74](https://github.com/wygodad/ghostdeck/issues/74), thanks @xulu19861102-hub) - the **19th model confirmed on real hardware** and the first promoted on a measurement: Silent 84 % of Balanced's work at 4728 vs 5432 MHz, tachometers alive, curve verified.
- **Fixed:** switching the UI language now updates the main tab strip, the sub-tab bars and captured captions in place instead of waiting for a restart.

**Full changelog:** [1.31.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.30.2 and v1.30.3 - Making the power test tell the truth about itself
*2026-08-07*

Six runs on the reference board in one evening, and almost everything below came from watching them fail in ways the report did not admit to.

- **Reports could silently miss the clipboard.** Windows refuses the clipboard outright whenever another program is holding it open, and every report wizard swallowed that: the file was written correctly, the clipboard kept the **previous** report, and the page still told you to paste. That is how a stale run reaches an issue with nobody noticing. The copy now retries, checks what landed, and says so if it failed. It also refuses an empty string, which the old call did for free, so "Copy all" on an empty change log no longer wipes your clipboard.
- **The test refuses to start on a busy machine.** Three seconds of measuring how much of the processor is already spoken for, and above 15 % it stops before writing anything. Catching that up front costs three seconds; catching it afterwards costs five minutes of hot fans and a report to throw away. The warning card now also says plainly to leave the machine alone while it runs, which turns out to be the instruction that decides whether any of the numbers mean anything.
- **The test was starving the service it reads through.** Every controller reading is a WMI call, and that service needs a processor to answer on. With all of them loaded, the phase holding 95 % of the machine waited up to **44 seconds** for one reading and ran for eleven minutes, while the phase that happened to hold 89 % never waited at all. Two logical processors are now left out of the load, the same in every phase, and the longest wait fell to under five seconds. Phases are bounded by the clock, so a slow reading costs samples rather than minutes.
- **It says when the numbers cannot be trusted, and when they can.** A run where the phases got uneven shares of the machine is named along with which way that bends the comparison. A slow controller reading gets its own note saying it is the test's own doing, instead of sending you hunting for other software that is not there.

Smaller ones from a review of all of it: figures are weighted by the interval they were measured over, rejected fan-tachometer readings no longer count as a stopped fan, and the steady window is twenty-five seconds of load rather than twenty-five samples of whatever length.

**Full changelog:** [1.30.3](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.30.1 - What the first power test on real hardware found
*2026-08-07*

Everything here comes from running 1.30.0's new Power test on the reference board within an hour of shipping it ([#72](https://github.com/wygodad/ghostdeck/issues/72)). The headline answer held up: **Silent really does cap power**, to 69 % of Balanced's delivered work and 1.4 GHz less clock, and the two independent measures behind that figure agreed to within three points. The run also broke four things.

- **Fan RPM could read as 239,000.** The tachometer register holds a divisor, so catching it between updates turns into a number no laptop fan can reach. This was never a power-test problem: the same code feeds Status and the gaming overlay, so it could appear there at any moment. Anything past a plausible fan speed is now reported as no reading.
- **The power test's GPU columns counted seconds when there was no GPU to read.** A discrete GPU powers down under a CPU-only load and the controller reports its whole block as zeros, which averaged out to a 34 °C graphics chip. Those seconds are excluded now, and a **gpu** column says how many were counted.
- **The sampler assumed exactly one second between samples.** It waits a second and *then* reads the controller, so a slow read was reported as a burst of computation. Each sample carries its measured gap and the work figure is a rate.
- **The test now says when the machine was not idle.** A second run put Silent at 37 instead of 69 while its clock barely moved, because a virus scan of the freshly downloaded executable was taking the processor: the load threads run below normal priority so anything else wins, the work column collapses and the clock does not. That is a confident wrong answer, which is the one thing this feature exists to prevent. Every second now records how much of the machine the test actually had, and a run that got too little is called out in amber on the results line and above the table.

The steady table also prints the **lowest and highest clock** in the window, because this board cycles between two power states under sustained load and the average otherwise depends on where the window happened to fall.

**Full changelog:** [1.30.1](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.30.0 - Measure your profiles instead of guessing
*2026-08-07*

Illustrated tour: **[What's new in GhostDeck 1.30.0](Whats-new-in-GhostDeck-1.30.0)**.

- **Power test**, a third wizard under Report / verify, runs the same all-core load in SILENT, BALANCED and EXTREME and samples temperatures, both fan duty values, both tachometers, the CPU clock and the work the processor actually completes once a second. The last 25 seconds of each phase become one comparison table, so "does Silent really cap power on this board" stops being something you judge by ear. It needs **no MSI Center**, which matters on 2.0.7x, where there is no Silent scenario left to capture in the first place.
- **Stated before it starts:** every address it may write, computed from your own model. It needs mains power and re-checks it every second, needs an explicit tick, restores your profile at the end and on Cancel, and stops itself if the CPU sits at 99 C. About five minutes, hot and loud, which is the measurement rather than a fault.
- **A fourth performance mode, recorded and probed.** Some newer boards accept a fourth value in the profile register, shown by their MSI Center as a switch inside the top scenario. The signed model database can now carry that value per board, the app stops misreading that state as a profile change, and the Power test probes whether it can be set from outside: write, read back, subtract the sensor drift measured from two idle dumps taken beforehand, load, revert, read back again. Nothing writes it as a feature yet.
- **MSI Stealth 16 AI+ B3WI** (`2631EMS1`) recognised, experimental ([#66](https://github.com/wygodad/ghostdeck/issues/66), [#67](https://github.com/wygodad/ghostdeck/issues/67), thanks @SteppinStone): fan curve hardware-verified, live fan RPM, and the first fourth performance value in the database. **146 models recognised.**

**Full changelog:** [1.30.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.29.0 - Model updates that do not wait for a restart
*2026-08-07*

Illustrated tour: **[What's new in GhostDeck 1.29.0](Whats-new-in-GhostDeck-1.29.0)**.

- **The signed model database applies while the app runs** and is checked far more often: at every start, when you open the Models tab, and from a new **Check now** button in Settings -> System -> Updates and in the Models footer. A newer database goes live immediately, so the Models tab, the tier gate, fan RPM and the fan-curve layout follow without closing anything. It waits for in-flight Embedded Controller writes to finish, and always waits for an open fan-curve editor rather than changing the register layout mid-edit. The release check stays on its daily window because it talks to the rate-limited GitHub API.
- **Katana 15 HX B14WEK is Tested** ([#63](https://github.com/wygodad/ghostdeck/issues/63), [#64](https://github.com/wygodad/ghostdeck/issues/64), thanks @zajebistylukasz-beep), the **18th model confirmed on real hardware**, with a fan curve verified on both fans and live fan RPM.
- **Fixed:** the unassigned-hotkey placeholder showed Polish text in every language; scene cards squeezed the chips against the scene name once a card carried two rows.
- **Changed:** tray temperature colours ship as brand cyan / amber / red; colours you picked yourself are untouched.

**Full changelog:** [1.29.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.28.0 - Temperature in the tray, two layout bugs fixed, lighter in the background
*2026-08-05*

Almost all of it comes from [discussion #9](https://github.com/wygodad/ghostdeck/discussions/9), thanks @its475. Illustrated tour: **[What's new in GhostDeck 1.28.0](Whats-new-in-GhostDeck-1.28.0)**.

- **Temperature in the notification area** - CPU and GPU as their own icons next to the clock, with your own warning/hot thresholds and colours. Two icons because a tray icon fits two digits, not two values. Off by default, Settings -> System, card "Temperature in the tray".
- **The horizontal scrollbar in Settings is gone** - the sub-tab strip does not fit at the minimum window size in 7 of the 8 languages, so it now shrinks to icons instead of overflowing; the tab you are on keeps its label and the hovered one expands in place.
- **Scenarios and Report no longer draw in the wrong place after scrolling** - both pages were positioning child controls in content coordinates on a page Windows had already shifted.
- **Lighter in the background** - one shared WMI session instead of one per Embedded Controller call, the Status page's ~6 MB offscreen buffer released when hidden, and tray mouse-wheel actions (a system-wide mouse hook) now opt-in on new installs.
- **Small ones** - clicking the tab you are already on resets that page, Settings can always open on Start, and per-scene shortcuts moved into their own card so Hotkeys uses both columns.

**Full changelog:** [1.28.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.27.0 - Model support without waiting for releases
*2026-08-04*

One structural change: the model database now updates itself. Details: **[What's new in GhostDeck 1.27.0](Whats-new-in-GhostDeck-1.27.0)**.

- **Signed model-database updates** - newly verified laptops and fan curves reach every user within a day: the daily check fetches a digitally signed `models.json` from the repo and uses it from the next start when newer. The signing key exists only on the maintainer's machine; the signature is re-checked on every launch, older files are never accepted, and anything invalid falls back to the built-in tables - a bad download can never break the app.
- **Modern 14 C12M promoted to Tested** ([#61](https://github.com/wygodad/ghostdeck/issues/61), thanks @ping-myildirim) with a hardware-verified single-fan curve and live CPU fan RPM ([#60](https://github.com/wygodad/ghostdeck/issues/60)) - **17 models tested**.

**Full changelog:** [1.27.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.26.0 - Scenes on a schedule, battery rules, HDR, and the input switches
*2026-08-04*

Scenes learned WHEN to run - and got four new things to control. Illustrated tour: **[What's new in GhostDeck 1.26.0](Whats-new-in-GhostDeck-1.26.0)**.

- **Scene schedule** - different settings for work hours, nights and weekends: weekday + time-window rules apply a scene when the window starts (overnight ranges fine, also applied right after boot). Edge-triggered by design, so your manual changes inside a window are respected; overlaps resolve top-down.
- **Battery-level rules** - below 30 % go Super Battery, above 80 % back to Balanced (or any profile/scene you pick). Direction-aware and fired once per crossing, re-armed 3 pp past the threshold - no back-and-forth switching.
- **Scenes: brightness + HDR** - the internal panel's brightness (5-100 %) and HDR are scene fields now, so "Gaming" can mean 240 Hz, 80 % and HDR on while "Work" turns it all down.
- **Windows-key lock** - block both Win keys while gaming (brick, scene field, `Ctrl+Alt+F8`, `--winlock`); Win+L is blocked too while active, Ctrl+Alt+Del never is, a panic reset always unlocks.
- **Touchpad switch** - device-level on/off (what Device Manager does) from a scene, a brick, `Ctrl+Alt+F9` or `--touchpad`; the hotkey and a panic reset always bring it back.
- **Fn / Windows key swap** - hardware-level, EC-persisted, on 162 documented firmware families: pick the Fn side in Settings → System or with `--fnswap`.
- **Scene cards show chips** - every setting as its own pill, the profile pill in that profile's color; segmented buttons stopped squeezing their labels, and the gear on Scenarios jumps to (and highlights) the card that decides what the tab shows.
- **CLI catch-up** - `--refresh`, `--charge`, `--brightness`, `--hdr`, `--touchpad`, `--winlock`, `--fnswap`, `--fanboost on <seconds>`, headless `--diag`, and a much richer `--status`.
- **Models** - Cyborg 15 A13VF hardware-verified ([#57](https://github.com/wygodad/ghostdeck/issues/57), thanks @M-Essa11) and 10 new experimental models from the msi-ec sync ([#59](https://github.com/wygodad/ghostdeck/issues/59)) - **~145 firmware ids recognised**.

**Full changelog:** [1.26.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.25.0 - Scenes, a smarter tray icon, keyboard backlight and a camera switch
*2026-08-01*

The release where the pieces start working together: one click can now set your profile, fan curve, refresh rate, overlay, charge limit, keyboard backlight and webcam at once. Illustrated tour: **[What's new in GhostDeck 1.25.0](Whats-new-in-GhostDeck-1.25.0)**.

- **Scenes** - a scene is a named macro over everything GhostDeck already controls, and every field is optional, so it only touches what you picked. "Gaming" sets Extreme, 240 Hz and the overlay on; "Work" drops to Silent, 60 Hz, overlay off, 80 % charge limit. Run one from a card on the Scenarios tab, the tray menu, its own global hotkey, the tray scroll wheel or `--scene "Name"` on the command line. One click adds a starter set - Gaming, Work, Travel, plus a **"Current setup"** scene frozen from your machine as it is right now, so you can always get back.
- **The tray icon does more than one thing** - **scroll the wheel** over it to switch profiles (or scenes, or backlight levels), **middle-click** for Fan Boost. Left, middle and wheel are all configurable in Settings → System, from toggling the overlay to opening any tab. Spinning fast is safe: the target is previewed on screen and applied once, when the wheel stops.
- **Keyboard-backlight level** - off / low / mid / high on models where the register is documented (82 firmware families), as a tile, an assignable hotkey, a wheel mode, `--kbd` and a scene field. It follows your Fn key, so both stay in sync. Laptops with per-key RGB keyboards keep using their own Fn key - **[here is why, with the measurements](https://github.com/wygodad/ghostdeck/blob/main/docs/LIGHTING.md)**.
- **Webcam switch** - the same EC-level cut-off the Fn camera key uses: the camera leaves the USB bus entirely, below Windows privacy settings. Available as a tile, a hotkey, `--webcam` and a scene field, plus an advanced **hard camera block** for when nothing should be able to switch it back on. A panic reset always restores the camera.
- **A more useful Scenarios tab** - a refresh-rate switch that works on any laptop, a red panic-reset button, three columns on wide windows, and the ability to hide any tile (or the whole Scenes section) in Settings → General.
- **EC live view** (`Ctrl+Shift+E`) - a read-only window showing all 256 EC bytes refreshed live, with changed registers highlighted and named. Press an Fn key and see instantly which register reacts; built to make model support reports far quicker.
- **Model support: 16 tested** - Vector A18 HX A9WHG promoted to Tested ([#54](https://github.com/wygodad/ghostdeck/issues/54), thanks @Skullkidsrevenge), Raider A18 HX A7VIG fan curve hardware-verified ([#55](https://github.com/wygodad/ghostdeck/issues/55), thanks @afk789), and the GE76 entry renamed to **12UE / 12UGS** ([#47](https://github.com/wygodad/ghostdeck/issues/47), thanks @moragab1993).

**Full changelog:** [1.25.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.24.1 - Boost timer, deeper monitoring, and a first for unsupported firmware
*2026-07-29*

A community-driven release: five of its headline items came straight from user reports filed in the last two days. Illustrated tour: **[What's new in GhostDeck 1.24.1](Whats-new-in-GhostDeck-1.24.1)**.

- **Fan Boost auto-off timer** ([#51](https://github.com/wygodad/ghostdeck/discussions/51), thanks @cesarcamps) - Settings → Power: switch Boost off automatically after 30 s up to 15 min (or your own value up to 2 h). However you turned it on - tray, hotkey, tile, CLI - the fans return to the profile or running curve when the time is up.
- **Fan curves survive a reboot** ([#49](https://github.com/wygodad/ghostdeck/discussions/49), thanks @inokra) - an opt-in switch re-applies your active curve a few seconds after startup and wake, so the EC's factory reset no longer silently discards it.
- **Temperatures on firmware without MSI's EC interface** ([#48](https://github.com/wygodad/ghostdeck/issues/48), thanks @SavAlexander) - a remarkable investigation (the owner decoded his own BIOS) proved some machines, like the Delta 15 A5EFK, simply lack the interface GhostDeck drives. Instead of a dead app, such machines now get live CPU/GPU temperatures from MSI's WMI sensor blocks, clearly labelled "temperatures only". No driver, read-only.
- **Deeper monitoring** - Status → Charts now shows **every disk** with its name, usage bar and S.M.A.R.T. temperature (NVMe health-log fallback included, both disks available in the overlay), a **battery health panel** (wear %, cycles, design vs full capacity) and Windows' **battery-time estimate** in the tray, Status and the HUD.
- **One-click diagnostic package** - Settings → System zips a read-only EC dump, the MSI sensor blocks, settings and logs for bug reports; no personal data.
- **Model support: 15 tested** - Raider GE76 12UE ([#45](https://github.com/wygodad/ghostdeck/issues/45)/[#47](https://github.com/wygodad/ghostdeck/issues/47), thanks @moragab1993) and Raider A18 HX A7VIG ([#50](https://github.com/wygodad/ghostdeck/issues/50), thanks @afk789) promoted to Tested; GP66 Leopard/GE66 Raider fan curve verified ([#52](https://github.com/wygodad/ghostdeck/issues/52)/[#53](https://github.com/wygodad/ghostdeck/issues/53), thanks @krystian-pytlik); both A18 HX boards stop writing a super-battery register MSI Center leaves alone ([#54](https://github.com/wygodad/ghostdeck/issues/54), thanks @Skullkidsrevenge).

**Full changelog:** [1.24.1](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.24.0 - Settings redesign, signed builds, in-app release notes
*2026-07-28*

Settings grew into eleven sections on one long page - 1.24.0 rebuilds the whole tab around **icon sub-tabs with a live Start dashboard**, turns Updates into a real release browser, and puts a **digital signature** on every download. Illustrated tour: **[What's new in GhostDeck 1.24.0](Whats-new-in-GhostDeck-1.24.0)**.

- **Settings sub-tabs + Start dashboard** - six groups behind an icon strip; the Start page shows one tile per group with your **live values** (charge limit, refresh rates, alert threshold, overlay metrics, hotkeys, autostart), **quick master switches** on the Gaming and Notifications tiles, and a status header with a **"new version available" chip**. GhostDeck reopens Settings exactly where you left it, across restarts.
- **Updates tab** - the last **20 releases with download counts**, full release notes readable **inline** (click to expand), a proper Details button, and automatic recovery after a lost connection.
- **Signed releases** - from this version `GhostDeck.exe` carries an Authenticode signature ("WYGODA DAWID FENIX INSPIRE"): verified publisher in file Properties and UAC, tamper-proof file, and SmartScreen warnings fading over time.
- **Crosshair 16 HX AI D2XW promoted to Tested** with a verified fan curve ([#43](https://github.com/wygodad/ghostdeck/issues/43)/[#44](https://github.com/wygodad/ghostdeck/issues/44), thanks @Harsh3456D) - **13 tested models**.
- **Stability** - a refused WMI read (Windows recycling its management service) no longer crashes the app; a hidden overlay no longer polls the EC; Settings always show the live language/theme state; the top bar highlights the active page even when it was opened from an icon-only button.

**Full changelog:** [1.24.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.23.1 - Single-curve boards done right
*2026-07-27*

A small follow-up born from a great community report ([#22](https://github.com/wygodad/ghostdeck/issues/22), thanks @fwbvng). Some budget boards - first confirmed: the **Thin GF63 12VE** - have only **one controllable fan curve**: MSI Center shows a single slider, and the GPU-side tables in the EC are a dead field. Details: **[What's new in GhostDeck 1.23.1](Whats-new-in-GhostDeck-1.23.1)**.

- On such models the **Fan curve tab now shows one full-width plot** (with a note) instead of a dead GPU graph, and GhostDeck **never writes the unused GPU tables** to the EC.
- The **fan-curve wizard reports each fan separately**: finding only the CPU test curve now says exactly that, with the located address, instead of a misleading "not located" - so single-fan boards verify cleanly.
- The GF63 12VE's curve is **verified** (test curve found at the shipped `0x72`), and the preset bar got a bit of breathing room under the hint line.

**Full changelog:** [1.23.1](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.23.0 - FPS counter, game-session reports, 12 tested models
*2026-07-26*

The gaming update. GhostDeck now measures the **FPS and frametime of any game** - driver-free, injection-free, anti-cheat-safe - pairs them with the temperatures and fan data only it can see, and hands you a **session report** when you quit. Illustrated tour: **[What's new in GhostDeck 1.23](Whats-new-in-GhostDeck-1.23)**.

### FPS without touching the game
A private ETW session listens to Windows' own `Present` events (the same source Intel PresentMon uses): no DLL injection, no kernel driver, nothing ever touches the game process. The gaming overlay gains **FPS** and **frametime** metrics, and the monitor runs **only** while the overlay or the new Gaming tab is open - zero idle cost.

### Status → Gaming
A new sub-tab with live FPS / frametime / 1% low / stutter readouts and a 60-second frametime chart (stutter markers included), plus a browsable history of your **last 5-50 game sessions** with per-session JSON/CSV export.

### The session report
Quit a game and a sleek borderless popup appears: duration, average FPS, 1% low, max temperatures, average fan RPM, the profile you played on, and a frametime sparkline. Drag it anywhere, **save it as a PNG** for Discord, export the data, or jump straight to the Gaming tab. Any interaction pins it; visibility time is configurable (20-60 s or until closed).

### Profile restore after sleep *(opt-in)*
Some ECs wake from sleep or hibernation in Super Battery on their own. Settings → Power gains a toggle that re-asserts your chosen profile a few seconds after resume and at startup.

### Community - seven models promoted in one release
Thanks to picture-perfect owner reports, **Thin GF63 12VE**, **Titan 18 HX Dragon Edition**, **Bravo 15 B7ED**, **Bravo 17 C7VE/D7VFK**, **GF63 Thin 11UC/11SC**, **Katana GF66 11UE/11UG** and **Pulse/Katana 17 B13V/GK** are now ✅ Tested - that's **12 tested models**. Fan-curve addresses were verified on the Cyborg 15 and Bravo 15 C7V too. Thank you @fwbvng, @Mung-Bean-Monkey, @AnyTw, @inokra, @Qaron-makaron, @mewmrow, @eaglent1, @dmas-dll and @hengeleng10-tech!

### Also
Fan-curve editor now clamps out-of-range EC values (no more broken UI on boards with exotic tables), the History Export button stopped growing a few pixels per refresh, and the FAQ explains how to verify a download against the release SHA-256 when a lone antivirus engine cries wolf.

**Full changelog:** [1.23.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.22.0 — Automatic refresh-rate switching on AC / battery
*2026-07-15*

A community-requested one ([discussion #18](https://github.com/wygodad/ghostdeck/discussions/18), thanks @alibi90) — and the first GhostDeck feature that works on **every** laptop, because it doesn't touch the EC at all. Full tour: **[What's new in GhostDeck 1.22](Whats-new-in-GhostDeck-1.22)**.

### 240 Hz plugged in, 60 Hz on the go
Settings → Power got an opt-in toggle plus two pickers: your preferred refresh rate **on AC** and **on battery**. Unplug and the panel drops to 60 Hz for battery life; plug back in and your 144/240 Hz comes right back — automatically, with an OSD toast and a change-history entry. The pickers list only the modes your panel actually reports, the switch changes frequency only (resolution stays), and external monitors are left alone. `--status` now reports `refreshHz` too.

### Also fixed
The History **Export** button no longer clips at 125–140% display scale, and the Models tab now shows a **live tested-model count** (it proudly said "1 tested" long after there were five) — plus the whole tab is finally translated into all 8 languages.

**Full changelog:** [1.22.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.21.0 — Fan-curve presets, history charts, CLI
*2026-07-15*

The biggest feature release so far — and half of it grew straight out of community reports. There's an illustrated tour in **[What's new in GhostDeck 1.21](Whats-new-in-GhostDeck-1.21)** and a dedicated deep-dive into the new command line in **[Automating GhostDeck with the CLI](Automating-GhostDeck-with-the-CLI)**.

### Fan curves, finally with memory
Save your curves as **named presets**, switch them from the editor or straight from the tray menu, and **assign a preset per profile** — Balanced, Extreme and Super Battery each apply their own curve automatically on every switch (Silent deliberately stays stock: its power cap lives in the same EC byte a curve needs). Presets export/import as plain JSON, and a **Share…** button builds a ready-to-post GitHub Discussion (new **[Fan curves](https://github.com/wygodad/ghostdeck/discussions/categories/fan-curves)** category) with your model and curve attached.

### See the last hour, not just the last second
Status has a new **History** sub-tab: CPU/GPU temperature, fan duty and fan RPM over the last 5–60 minutes, with a crosshair readout (selected · now). Everything stays in memory — nothing is written or sent anywhere — unless **you** export the window to **CSV/JSON** for your own analysis.

### Scripts, meet GhostDeck
A native **command line**: `GhostDeck.exe --profile Silent`, `--fanboost on`, `--curve "<preset>"`, `--panic`, `--status` (JSON). Commands go to the running app (same safety gates as the UI) or run one-shot when it's closed. Task Scheduler, Stream Deck, AutoHotkey — full reference in [docs/CLI.md](https://github.com/wygodad/ghostdeck/blob/main/docs/CLI.md).

### Community
**MSI Cyborg 15 A12VF is now Tested** (with real fan RPM) thanks to a picture-perfect report — and the Models tab gained a **Thanks column** crediting everyone whose verification carries a model: reports like these are what this project runs on.

**Full changelog:** [1.21.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.20.0 — Settings backup, temperature alert, panic reset
*2026-07-14*

Three quality-of-life features that have been on the wishlist for a while — plus a big internal cleanup. There's a longer illustrated tour in **[What's new in GhostDeck 1.20](Whats-new-in-GhostDeck-1.20)**.

### Take your settings with you
**Settings → Backup** exports every preference — profile colours, hotkeys, AC/battery rules, overlay layout, alert settings — to a single JSON file, and imports it back after a reinstall or on a second machine. Machine-specific state (the firmware-change guard, window position) deliberately stays local, so an imported file never confuses the safety checks on a different laptop.

### Know when it's running hot
A new opt-in **temperature alert** (Settings → Notifications): when the CPU or GPU stays above your chosen threshold (70–100 °C) for a chosen time (5–60 s), you get an OSD toast and a tray notification, and the event lands in the change history. A built-in cool-down keeps a long gaming session from spamming you. The 70/75 °C steps are there so you can see it fire without heating the laptop up first. And since a one-second toast is easy to miss, the **OSD display time is now adjustable** (1–15 s) — alerts always stay up at least 5 s.

### One key back to safety
The new **panic reset hotkey** (default `Ctrl+Alt+F10`) returns the machine to a safe stock state in one press: Fan Boost off, **Balanced** profile, fans back on the automatic curve — even releasing a custom fan curve. Experimenting with curves and something feels wrong? One key, stock behaviour.

### Under the hood
The codebase was reorganized into `Core/`, `UI/` and `Forms/` folders and the largest source file was split into per-class files — no functional changes, but contributions and reviews get much easier. And a reminder, since it's asked about: GhostDeck already ships a **firmware-change guard** — after a BIOS/EC update it pauses automatic writes and asks you to re-verify the model before touching the EC again.

**Full changelog:** [1.20.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.19.0 — Interface options, faster window, tidier tables
*2026-07-13*

A polish pass on top of the visual refresh, plus a proper fix for the tab-loading stutter some people saw.

### Snappier window (fixed at the source)
Opening a tab for the first time used to flash white for a moment and feel sluggish, and it came back every time you reopened the window. That was WinForms creating dozens of native controls on the spot. Now the window is **pre-built hidden a couple of seconds after startup** (every page and control created off-screen), and **closing the window hides it instead of destroying it** — so the first open, every tab switch, and every reopen are instant. Nothing is lost; the app still lives in the tray.

### New "Interface" settings section
- **Background grid** — the faint grid behind every tab can be turned off.
- **Tabs as icons** — any main tab can be moved out of the tab row into an icon-only button on the right of the header (past the version number). Handy if you want, say, **Models** always one click away without it taking a slot in the tab strip.

### Scenarios, restyled
Profile tiles now match the ghostdeck.dev cards: the active profile gets a soft inner glow and an outlined **ACTIVE** chip, the rest a quiet **SELECT** hint. Charge limit and AC/battery auto-switch moved into the same kind of boxes as Fan Boost and Gaming overlay, so every feature reads as one consistent block. The GhostDeck wordmark moved to the left of the tabs, and the tested/experimental badge now sits in the header next to the version.

### Status & tables
The five gauges (and the metric boxes under them) now spread across the full width instead of hugging the left. The EC-byte legend, the live fan-curve table, the change log and the full-log window use the same **colour language** — muted labels, accent keys, per-fan colours — so they're easier to scan. Fan-curve charts gained a translucent gradient fill and node guide lines.

### Also
- A **fifth application-icon** style (cyan ghost on a light tile).
- **Start over** buttons in both report wizards — a capture run in the wrong MSI Center state can be repeated without restarting the app.
- Tabs are clickable across their whole height, not just the text line.

**Full changelog:** [1.19.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.18.1 — Icon choice, report restart, small fixes
*2026-07-13*

Follow-ups from community feedback in [discussion #9](https://github.com/wygodad/ghostdeck/discussions/9):

- **Pick your app icon** (Settings → Application icon): the GhostDeck logo, the ghost on a dark rounded tile (the new default), the ghost on a light tile, or the classic pre-1.18 gauge. The tray icon still changes colour with the active profile in every style.
- **Autostart survives moving the exe.** The scheduled task remembered the exe path from when you enabled autostart, so moving `GhostDeck.exe` into Program Files silently broke it. It now re-points itself on every start.
- **Overlay "Limit"** shows **OFF** when the charge limit isn't managed by the app, instead of a stale percentage.
- **Shortcut boxes** follow the theme now (no more glaring white border in dark mode), clicking an overlay checkbox no longer lights up the Position dropdown, and **"Send feedback"** can be hidden from the tray menu.
- **Status tables** restyled with alternating row shading, and the in-app update download now shows a "Downloading… X%" label above a progress bar.

## v1.18.0 — In-app updates & a full visual refresh
*2026-07-13*

The big one. GhostDeck now looks like its website and can update itself.

### Update from inside the app
When a newer version is found, the **Updates** tab shows an **Install** button: it downloads the new build with a progress bar and restarts on the new version (keeping the old exe as a `.bak`, cleaned up next start). No more downloading from GitHub and swapping files by hand. Falls back to the releases page if anything fails.

### ghostdeck.dev look
The dark theme now matches the site — near-black background, neon-cyan accents for gauges and indicators, blue fills for buttons and toggles (so white text stays readable), and dark mode is the default for new installs. New **ghost logo** everywhere (app / taskbar / window / tray, plus a wordmark in the header), new **scenario icons** (feather / scales / bolt / battery), new default profile colours, and **segmented tick-ring gauges** on Status. Badges became outlined chips; the change-history window got themed rows instead of the white-on-black grid.

### Faster, too
Status and Fan curve did dozens of EC reads on the UI thread when you opened them — now they read in the background and paint instantly from the last snapshot. Settings is pre-built after startup and a language change repaints in one go.

**Full changelog:** [1.18.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.17.1 — Dark-theme dropdowns
*2026-07-12*

The Language, On AC / On battery and overlay-position dropdowns kept a white field, button and list in dark mode (and flashed light on hover). They now use a fully theme-aware combo that paints itself, so they match the theme with no flicker.

## v1.17.0 — Shortcut toggles, tray trimming, overlay tweaks
*2026-07-12*

Mostly driven by [discussion #9](https://github.com/wygodad/ghostdeck/discussions/9):

- **Turn individual shortcuts on/off** (Settings → Keyboard shortcuts), plus a master "All shortcuts" switch — so accidental triggers can be disabled.
- **Trim the tray menu** (Settings → Tray menu): hide *Status*, *Fan curve*, *Models*, *Report/verify* or *Change log*. The tray order now mirrors the tabs, and Fan Boost / Gaming overlay / Lock overlay show a dim marker when off so their state is always visible.
- **Gaming overlay "Bold text"** option for the small metric labels, so they stay readable when the overlay is scaled down.
- **Status → VRAM** shows as a bar under RAM when the total is known, and the Settings layout was tidied (Updates card aligned to the bottom, profile colours on one row). Fixed a big empty gap that could open on the Settings tab after scrolling and resizing.

**Full changelog:** [1.17.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.16.6 — Clearer fan-curve wizard
*2026-07-12*

Two fixes to the fan-curve report flow:

- If a capture comes back empty, the wizard now tells you **why**. When your laptop isn't in the Advanced-curve state (e.g. it's in Silent, so the EC still holds the default curve), it says so and tells you to switch to Extreme, set the Advanced curve, Save, stay in Extreme, and capture again — instead of a vague "couldn't locate the test curve".
- Fixed the button/step label showing "Capture _scan" instead of "Capture & scan".

## v1.16.5 — Easier dump pasting
*2026-07-12*

The report wizards no longer pre-fill the "paste your dump here" field. It used to be seeded with a placeholder, and reopening the report link restored it and wiped whatever you'd pasted — so dumps sometimes arrived empty. Now that field starts empty (the report is on your clipboard and saved to a .txt), so Ctrl+V just works. Every other field is still filled in for you.

## v1.16.4 — GE67 HX 12U fan curve verified
*2026-07-12*

The **MSI Raider GE67 HX 12U** fan curve is now **verified** too — its owner ran the wizard and it found the test curve at the shipped `0x72` (CPU) / `0x8A` (GPU) addresses. So this model is now fully confirmed: profiles, and fan curve.

---

## v1.16.3 — More models verified by their owners
*2026-07-12*

Two more community confirmations landed:

- **MSI Crosshair A16 HX (D7W/D8W)** — its **fan curve is now verified**: the owner ran the wizard and it found the test curve at exactly the addresses GhostDeck ships (`0x72` CPU / `0x8A` GPU).
- **MSI Raider GE67 HX 12U** — **promoted to Tested**: the owner's per-scenario snapshot matched the shipped recipe 1:1 and they hardware-confirmed all three checks (Silent lowers power/noise, Extreme unlocks, switching stable).

That's **4 models tested on real hardware** now, plus growing curve coverage — all driven by owners using the in-app Report / verify flow. Thank you! 🙌

---

## v1.16.2 — First fan curve verified via the wizard
*2026-07-05*

The **MSI Sword 16 HX B13V / B14V** fan curve is now **verified**. Its owner ran the new fan-curve wizard — set a known test curve in MSI Center, and GhostDeck found those exact values at the addresses it ships (`0x72` CPU / `0x8A` GPU), confirming the curve tables on real hardware. The Models tab now shows the curve as *editable/verified* instead of *unverified*. This is the first model verified end-to-end through the wizard — exactly how it's designed to work.

---

## v1.16.1 — Sword 16 HX fan RPM
*2026-07-05*

The **MSI Sword 16 HX B13V / B14V** now shows **CPU fan RPM** instead of "—". The fan-tachometer register wasn't mapped for this model; the owner's earlier EC dump showed plausible, load-varying values at the same address the tested GE78HX board uses (`0xC9`/`0xCB`), so RPM is now read from there. (GPU RPM reads 0 while the discrete GPU's fan is idle.)

---

## v1.16.0 — Sub-tabs, fan-curve verification, and a tidier top bar
*2026-07-05*

A big usability update focused on making the window less cramped and on letting owners verify their own hardware.

### Sub-tabs where they help
A new segmented **sub-tab** control splits busy pages into short, focused views instead of one long scroll:

- **Status** is now **Charts** · **EC bytes** · **Change log**. The change-log view shows the last 16 entries, and each view is sized to its own content (so scrolling stays minimal). Sharpness at high DPI is unchanged — the buffered, DPI-aware canvas still does the drawing.
- **Report** is now **Profiles** · **Fan curve**.

### Verify your fan curve (new)
The **Report → Fan curve** wizard confirms the fan-curve registers for your exact model. It walks you through setting a deliberately distinctive test curve in MSI Center (Extreme → Advanced), reads the EC back **read-only**, and then **scans the dump to find where those values landed** — discovering the per-model curve addresses rather than just guessing them. If they match what the app ships, your model's curve can be marked verified; either way it opens a pre-filled GitHub report. Because the test values are unusual and differ between the two fans, we can tell the CPU table from the GPU table and rule out a coincidental match.

### A tidier top bar
**Report** and **Updates** moved out of the main tab strip into icon buttons (**⚑** and **⟳**) next to the light/dark toggle, freeing space in the strip. (Icon nudging fixed so the glyphs line up — symbol glyphs centre their *cell*, not their ink.)

### Models page
The **Verify my model** button now lives in a fixed white footer alongside the table legend, and the model table scrolls in its own region so nothing overlaps. The **Fan curve** tab gained a matching **Report fan curve** button, and the tray now groups both under **Report / verify**.

### Also
- All new UI text is translated into all 8 languages.
- Docs: new TECHNICAL sections (EN/PL) on sub-tabs and the fan-curve tracer method, plus rendering notes.

**Full changelog:** [1.16.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

---

## v1.15.3 — MSI Sword 16 HX verified
*2026-07-05*

The **MSI Sword 16 HX B13V / B14V** (`15P2EMS1`) was promoted from *experimental* to **Tested** after an owner confirmed it on real hardware: under Cinebench 2026, HWiNFO64 showed each profile hitting its intended CPU package-power limit, and the fan curve behaving on par with MSI Center. Also bumped the CI workflow actions to clear a Node deprecation warning.

---

## v1.15.2 — MSI Crosshair A16 HX verified
*2026-07-04*

The **MSI Crosshair A16 HX (D7W/D8W)** (`15PLIMS1`) was promoted to **Tested** — an owner confirmed with HWiNFO64 that **Silent** measurably lowers CPU package power/clocks versus **Balanced**. The model-support request form also gained an optional hardware-verification section, so recognised-model owners can get verified in a single round.

---

*Older releases: see [CHANGELOG.md](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md).*
