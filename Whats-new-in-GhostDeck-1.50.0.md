# What's new in GhostDeck 1.50.0

*2026-12-23* · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

> **Missed 1.48.0?** It came out on 2026-12-05: **Status → Disks** shows how much is written to each drive and which programs, folders and files it goes to, a **disk write alert** tells you about a program that writes a lot, **three Dashboard widgets** show the same figures, and the **dark theme** reaches the title bar and the scroll bars. Its tour is **[here](Whats-new-in-GhostDeck-1.48.0)** - everything in it is in this version too. There was no 1.49.

Most of what is new is in **Status → Disks**. The view as it looks now, on one sheet:

![Eight pictures on one sheet: the drives, the week map, the average day, the widgets, the programs, who writes, the single files, one week back](images/v1500-disks-overview.png)

## Before you update: this version runs on .NET 10

GhostDeck runs on Microsoft's .NET Desktop Runtime. Up to now that was .NET 8, which Microsoft stopped supporting on 10 November 2026. This version runs on **.NET 10**, which gets fixes until November 2028. What you do depends on the version you have now:

- **1.47 or 1.48:** update from the *Updates* tab as usual. If the app finds .NET 10 on your computer, nothing else happens. If not, a card asks first: install it together with the update, download it yourself, or cancel and keep the version you have.
- **1.46 or earlier:** the updater in these versions opens the release page. Download `GhostDeck-win-x64-net10.exe` there by hand. If a Microsoft window then says that .NET is missing, install the [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0) and start GhostDeck again.

![The card an update shows when the computer has no .NET 10 yet](images/v1500-net-update-card.png)

Your settings, scenes and Dashboard stay as they are. The FAQ has the details: [Why does GhostDeck 1.50 need .NET 10?](https://github.com/wygodad/ghostdeck/blob/main/docs/FAQ.md#why-does-ghostdeck-150-need-net-10) and [what to do when a Microsoft window asks for .NET](https://github.com/wygodad/ghostdeck/blob/main/docs/FAQ.md#after-updating-a-microsoft-window-asks-me-to-install-net-instead-of-starting-ghostdeck).

## Status → Disks answers six more questions

The Disks view that came with 1.48.0 shows how much is written to each drive and what writes it. Six new parts read more from the same history. They are numbered in this picture:

![Status → Disks: the six new parts, each with a yellow number and a frame](images/v1500-disks-new-parts.png)

1. **Is it more than last week?** Under a drive's bars stands the change against the week before, in percent. Only whole days count, so a day that is still running does not make a week look better than it is.
2. **What was the worst day?** The *record* is the day the drive was written to most since GhostDeck started counting, with its date.
3. **At what hour is the most written?** A card with 24 columns shows an average day of the last seven, all connected drives together. The highest hour carries its figure.
4. **Who writes to this drive?** A bar per drive with three parts: programs, Windows itself (the file system, background copies, the registry), and what no program could be tied to. Together they make up what the drive's own counter says (or the sum of the files, when that is a little larger).
5. **What is new today?** In the list for the last hour and for today, a program that was not among yesterday's ten, although it has written enough to be, is marked *new*.
6. **Which file is it?** A card under the list names the eight single files written to most in seven days, each with its program and folder. The ⋯ menu opens the file's location or copies its path.

![Under a drive's bars: 34 % less than the week before, and the record day](images/v1500-disks-week-record.png)

![The average day with its highest hour, and who writes to each drive](images/v1500-disks-hours-who.png)

![Eight files, each with its program, its folder and its seven days](images/v1500-disks-single-files.png)

The first three work with file tracking off. "Who writes", the *new* mark and the files need **Track files and programs**. Nothing more is collected or stored for any of this, and the history still stays on your computer.

## Disk writes: seven small additions

Status → Disks, the gaming overlay and the report after a game got seven more additions, numbered in this picture:

![Seven additions around the disk writes, each with a yellow number](images/v1500-disks-seven-additions.png)

**1. The temperature of each drive.** When the drive reports it, it stands on the drive's card, beside the rate of writing, and turns amber from 70 °C.

**2. The last seven days hour by hour.** One square for every hour: the more was written, the brighter the square. The steps are fixed amounts, so the same colour means the same amount on every drive. Point at a square to read its day, hour and amount.

![The last seven days hour by hour on two drives](images/v1500-disks-week-map.png)

**3. Save or copy this view.** One button makes a picture (PNG) or copies the main figures as text, ready for a report or a forum post. Your Windows user name is replaced by "…" in the folder paths. Other folder names and the names of programs stay as they are, so look at the result before you post it.

![The picture the button saves](images/v1500-disks-saved-picture.png)

For one drive only, press the camera in the corner of its card. The arrows to earlier weeks have a new look as well:

![Two drives' cards: the arrows, the camera, and the buttons under the cards](images/v1500-disks-card-buttons.png)

**4. A daily limit for a whole drive.** The disk write alert could watch one program at a time. Now it can also watch a whole drive: everything written to it since midnight, by all programs together. Pick 30 GB to 1000 GB in Settings → Automation → *Disk write alert*. This limit works without file tracking; with tracking on, the card names the three programs that wrote most.

![The card for a whole drive](images/v1500-disks-alert-disk-card.png)

**5. Last week in one card.** After a week ends, a card shows what was written to each drive, the change against the week before, the seven days and the three programs that wrote most. It takes no focus and waits while a game or another program fills the whole screen. Turn it on in Settings → Automation → *Weekly disk summary*, or look at last week right away with *Last week's summary* in Status → Disks. The camera on the card saves it as a picture.

![The weekly card](images/v1500-disks-week-card.png)

This is what the two cameras save, one drive and one week:

![One drive's card and the weekly card as pictures](images/v1500-disks-card-pictures.png)

**6. What was written during a game.** The report after a game has the amount and the average per second. It counts everything that ran in that time: the game, a recording, a download, Windows itself.

![The report after a game](images/v1500-session-popup-disk.png)

**7. Disk writes in the gaming overlay.** A new row in MB/s, all drives together: Settings → Gaming → *Disk writes (MB/s)*.

![The overlay with every item on](images/v1500-overlay-disk-write.png)

The limit for a whole drive, the weekly card and the overlay's row are **off until you turn them on**. Nothing is sent anywhere, and the history stays on your computer.

The columns of the disk charts have rounded tops now, here and in the Dashboard widget *Disk writes, hours*:

![The three disk widgets on the Dashboard](images/v1500-disks-dash-widgets.png)

## Updates say what happened

- **Check now without a connection** says that GitHub could not be reached. It used to say "You're on the latest version". Such a check no longer counts as the day's check: when one is due, the next start of the app tries again.
- **A download that stops halfway** ends with an error after a minute without data, instead of staying at the same percent.
- **When Microsoft's .NET installer asks for a Windows restart**, an update started from this version waits for it. A card says so, your current version keeps running, and after the restart *Check now* and *Install* go straight through.

![The card shown when .NET is installed and Windows has to restart first](images/v1500-net-update-restart-card.png)

## Fan curves on laptops with one fan

- **The switch *Write to both fan tables (experimental)* keeps the second table safe** when the laptop does not answer once. If the second table cannot be read first, or its copy cannot be saved in the settings file, the switch stays off, a message says why and nothing is written to the laptop. If putting it back fails, the saved copy is kept, and switching on and off again tries once more.
- **The two-table test and the fan sweep give the fans back even when the laptop refuses a write.** The fan curves and the fan mode go back separately, in up to three tries. If something could not be put back, a message says so and what to do.
- **Both tests put back what the laptop held**, not the points drawn in the editor, when your own curve is off. They do not start when the laptop does not answer first.
- **The fan sweep** no longer reports a missing reading for fan 2 on a laptop that has no fan 2.
- **GF63 Thin 9SC** is now treated as a single-fan laptop: one curve in the editor, and the same switch under it as on the other single-fan models ([#368](https://github.com/wygodad/ghostdeck/issues/368)).

## Older laptops on the backup WMI path

- **GS66 Stealth 10UH with a BIOS named `E16V3INV`** showed as unsupported, because GhostDeck read the board code only from BIOS versions ending in `MS`. It is recognised now ([#415](https://github.com/wygodad/ghostdeck/issues/415), thanks **@paehler**).
- **GS66 Stealth 10UE / 10UH is a tested model**: the owner confirmed Silent noticeably quieter than Balanced and stable switching ([#354](https://github.com/wygodad/ghostdeck/issues/354), thanks **@bankarbengt**).
- **GF63 Thin 9SC: the fan curve is on.** A second owner's path test passed after a cold boot without MSI software, and the fan followed the raised table ([#368](https://github.com/wygodad/ghostdeck/issues/368), thanks **@kilimon**).
- **Now recognised, profile switching unlocks after the path test:** Bravo 15 B5DD ([#453](https://github.com/wygodad/ghostdeck/issues/453), thanks **@merdow**), GF65 Thin 9SE / 9SD ([#458](https://github.com/wygodad/ghostdeck/issues/458), thanks **@paiva310-del**) and Alpha 15 A3DDK, a new model ([#403](https://github.com/wygodad/ghostdeck/issues/403)).

What the backup path is and how its test works: [Older MSI laptops: the backup WMI path](https://github.com/wygodad/ghostdeck/blob/main/docs/BACKUP-PATH.md).

## Models

Most of these reached the app earlier through the signed model database; this version carries them built in. Model database 20270126: **168 models recognised, 68 tested**.

- **Raider GE78 HX Smart Touchpad 13V is a tested model**, with the fan curve verified and the fan speeds shown ([#449](https://github.com/wygodad/ghostdeck/issues/449), [#450](https://github.com/wygodad/ghostdeck/issues/450), [#451](https://github.com/wygodad/ghostdeck/issues/451), thanks **@necrospiritus**).
- **Prestige A16 AI+ A3HMG / Summit A16 AI+ A3HMTG is a tested model**: Silent ran at 31 W, Balanced at 41-52 W, Extreme at 68 W ([#425](https://github.com/wygodad/ghostdeck/issues/425), thanks **@Khamigen**).
- **Crosshair A16 HX E8WGXK is a tested model**: Silent did 95 % of Balanced's work at 76 W instead of 85 W on slower fans ([#426](https://github.com/wygodad/ghostdeck/issues/426), thanks **@kern068**).
- **Katana 17 B12UCXK / B12VGK / B12VEK is a tested model**: Silent did 90 % of Balanced's work at 30 W instead of 37 W ([#419](https://github.com/wygodad/ghostdeck/issues/419), [#420](https://github.com/wygodad/ghostdeck/issues/420), [#421](https://github.com/wygodad/ghostdeck/issues/421), thanks **@AiM-lab-owl**).
- **Crosshair 16 HX E14WGK is new**: the owner's capture matches the standard recipes and both fan curves are at the usual addresses; experimental until a power test ([#428](https://github.com/wygodad/ghostdeck/issues/428), [#430](https://github.com/wygodad/ghostdeck/issues/430), thanks **@AiM-lab-owl**).
- **Stealth A18 AI+ A3XWHG / A3XWJG is new**, with its fan speeds in rpm; experimental until a power test ([#369](https://github.com/wygodad/ghostdeck/issues/369), thanks **@D4rXiD3**).
- **Creator Z17 A12UGST**: Extreme writes the value MSI Center Pro uses, and a second owner confirmed the fan-curve addresses ([#456](https://github.com/wygodad/ghostdeck/issues/456), [#461](https://github.com/wygodad/ghostdeck/issues/461), thanks **@ZuwaiiVR**).
- **Raider GE77 HX 12UGS / Vector GP76HX 12UHS** shows its fan speeds, and the Vector's name is in the list ([#460](https://github.com/wygodad/ghostdeck/issues/460), thanks **@MasonHXTI**).
- **More names in the list**: Thin GF63 12VF and 12UCX, GF65 Thin 10SER, Titan 18 HX AI A2XWJG.
- More owners confirmed the **Bravo 15 C7V / Katana A15 AI B8VG**, **Vector A18 HX A9WHG**, **Stealth 18 HX AI A2XW**, **Raider GE78HX 13V**, **Delta 15 A5EFK**, **Stealth 15M A11UEK**, **Titan GT77HX 13VH**, **Thin GF63 12VE**, **Titan 18 HX**, **Pulse A16 AI+ C3HWFKG** and **GS66 Stealth 10UE / 10UH**; each is named with its owner in the [changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md).

## Smaller things

- **Settings → Automation** is about equally long in both columns: the alerts and the automation pause on the left; the scene schedule, the disk write alert and the weekly summary on the right.
- **The report after a game** no longer writes its last line under the buttons when the figures are long.
- **The *Report fan curve* button** is no longer covered by the switch under the fan curve where the switch's label is long.
- **Status → Disks**: a disk without a drive letter stands after the others; at 125, 140, 150 and 175 % scaling the tails of letters such as g, p and y are no longer cut by a pixel; and the dates over an earlier week's bars are no longer cut in a narrow window.
- **A disk write alert's card** that waited behind another card past midnight says the date, not only the time.
- **A new FAQ answer:** [why a custom fan curve can't run in Silent](https://github.com/wygodad/ghostdeck/blob/main/docs/FAQ.md#why-cant-i-use-my-own-fan-curve-in-silent), with a table of the values and an animation.
