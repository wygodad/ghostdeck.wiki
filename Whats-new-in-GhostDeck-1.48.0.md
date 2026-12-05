# What's new in GhostDeck 1.48.0

*2026-12-05* · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

> **Missed 1.47.0?** It came out on 2026-11-24: an **update that needs a newer .NET asks first**, **right-click menus in GhostDeck's colours**, **Fan Boost until the laptop has cooled**, buttons on the temperature alert card, an **automation pause**, scenes to a file and History charts as a picture. Its tour is **[here](Whats-new-in-GhostDeck-1.47.0)** - everything in it is in this version too.

## Status → Disks: how much is written to each drive

An SSD wears with every byte written to it, and Windows does not show in one place how much that is. The Status page has a sixth view for it, *Disks*, with a card per physical drive:

- the rate right now and the last hour as a line, minute by minute;
- the figures for the **last hour**, **today** and **since the drive was new**;
- **seven days as bars**: the two arrows move them back a week at a time, as far as the first day GhostDeck counted;
- the drive's own **wear figure**, and a sentence that says how many terabytes are left until that figure reaches 100 %, the maker's rated endurance.

A day's figure is coloured by how much it is: up to 30 GB is typical, 30 to 100 GB is a lot, above that is very much. The colours say "how much", not "how healthy": for health, read the wear figure.

![Status → Disks: a card per drive, the legend of the levels, the list by folder with one folder open](images/v1480-disks-view.png)

This part is always on and costs next to nothing: every three seconds GhostDeck reads the counter Windows keeps for the drive, and once an hour the drive's health page.

![The bars one week back: the caption names the days, Today brings the window back](images/v1480-disks-week-back.png)

On a real laptop with two internal drives, an external SSD and an e-reader plugged in:

![Four drives on the author's laptop](images/v1480-disks-live-four-drives.png)

## ... and what writes it

Turn on **Track files and programs** on the same view (off by default) and GhostDeck also answers the second question: where do the bytes go? It lists

- the **ten programs that wrote most**, all disks together, each with the two folders it writes to most;
- **drive by drive, the folders** written to most: a click opens a folder's largest files, and the ⋯ menu of a row opens the file's location or copies its path;
- a row for the **Windows registry**: its files are written by Windows for whoever changes the registry, so the row names the programs that change it, each with its share and the key it changes most. The shares come from short samples, not a full measurement, and the row's card says so.

Pick the range in the list's header: the last hour, today, 7 days, 30 days, a year or all time.

![The programs that wrote most today, with where each writes](images/v1480-disks-programs.png)

How it works: GhostDeck listens to Windows' own events about disk writes (ETW, the mechanism the FPS counter uses for frames). Nothing is injected into any program. A file's program is learned once the file has written enough to be worth a look, so a row *Program not identified* shows what is not attributed yet instead of hiding it.

**The history stays on your computer.** Thirty days are kept in detail (files, folders, programs); older days move to a small file per month with folders only, with no time limit. The card *Stored data* under the list shows what the history takes on the disk, deletes it month by month, and exports the range you picked as CSV. The history is not in the weekly statistics, not in the model report and not in the diagnostic package.

The numbers will not match Task Manager's "I/O write bytes" column, and they should not: that column also counts data passed between programs and network traffic. The FAQ explains it: [Why do the numbers differ from Task Manager?](https://github.com/wygodad/ghostdeck/blob/main/docs/FAQ.md#why-do-the-numbers-differ-from-task-manager)

## Disk write alert

Settings → Automation has a new card, off by default. With it on, GhostDeck tells you when **one program writes more than a limit to one disk**: 5 GB in the last hour or 20 GB since midnight, unless you set other limits.

![Settings → Automation: the alert's card with its limits and the list of exceptions](images/v1480-disks-alert-settings.png)

The message names the program, the disk and the file written to most. It comes as the on-screen message, as a card, and always as a line in the change history. The card has *Show details*, which opens Status → Disks, and *Don't alert for this program*.

![The alert's card for a program: the sentence, the file written to most, two buttons](images/v1480-disks-alert-card.png)

A program or a folder you do not want to hear about goes on a list of exceptions: from the card, from the ⋯ menu of a row on Status → Disks, or in the settings, where *+ Add* offers the programs GhostDeck has seen writing, so nobody has to guess a name. The same program is reported once a day at most. The alert needs file tracking, stops nothing and sends nothing.

## Three Dashboard widgets

- **Disk writes** - what was written to a disk since midnight, in the colour of the day's level.
- **Disk writes, hours** - a bar per clock hour for the last 6, 12, 24 or 48 hours; the cursor over a bar names its hour and figure.
- **Writes the most** - the programs that wrote most in the last hour, today or seven days.

The first two work without file tracking. A click on any of them opens Status → Disks.

![The three widgets: today's figure, the programs, the hours in two sizes](images/v1480-disks-dash-widgets.png)

## The dark theme reaches the title bar and the scroll bars

The title bar of the main window, the report window, the EC view and the test dialog is now dark in the dark theme, and scrolling pages have Windows' dark scroll bars. The light theme keeps the system's look.

![The main window before and after: the title bar and the scroll bar in the dark theme](images/v1480-dark-chrome-before-after.png)

## GhostDeck asks the hardware less often

The tray, the overlay, the Status page and the live fan view each used to read the same sensor bytes on their own. They now share one reading (at most 2.5 seconds old), and the pages of a minimized window stop their periodic reads altogether.

This came out of the Disks view itself. On Windows 11 every such read makes Windows change a value in the registry, and when the new view was pointed at the author's laptop, GhostDeck's own reads turned out to be behind almost all changes to the registry's `SOFTWARE` file. Fewer reads means fewer writes to the system drive. Writes to the hardware and the tests still read it every time.

## Older laptops on the backup WMI path

- **The backup path test starts after a cold boot without Dragon Center.** Before its first write the test reads the profile setting, and it used to accept only a value that a Dragon Center or MSI Center scenario leaves there. After a cold boot with no MSI software, the firmware holds its own start value (`0x80`), so on such a laptop the test stopped at once, with nothing written. It now accepts that value too and, like any value it finds, puts it back at the end. No MSI software has to be installed for the test ([#368](https://github.com/wygodad/ghostdeck/issues/368), thanks **@kilimon**).

## A long power-test report fits GitHub's form

The extended power test on a laptop with a fourth performance mode (Apex) wrote a report of about 75,000 characters, and GitHub accepts at most 65,536 in an issue, so the report could not be pasted into the form. The file the test saves on your Desktop still holds the whole report. The copy on the clipboard now leaves out the per-second samples of the warm-up and of the repeated Balanced phases when the report would not fit; their results stay in the report's tables, and the copy says which samples are missing and names the file. The page shows a short note when this happens, and you can drag the file into the issue as well. Shorter reports, which is every standard run and every extended run without a fourth mode, are copied exactly as before ([#376](https://github.com/wygodad/ghostdeck/issues/376), thanks **@AiM-lab-owl**).

![A finished extended run whose copy for the form was shortened](images/v1480-power-test-shortened-copy.png)

## Models

Most of these reached the app earlier through the signed model database; this version carries them built in. Model database 20270105: **165 models recognised, 63 tested**.

- **Vector GP77 13VG is a tested model**: clean power tests from two owners, the recipes measured on the board itself, and the fan curve found at the shipped addresses ([#380](https://github.com/wygodad/ghostdeck/issues/380), [#390](https://github.com/wygodad/ghostdeck/issues/390), [#392](https://github.com/wygodad/ghostdeck/issues/392), thanks **@stimul14** and **@fabrika41rus**).
- **Katana 17 HX B14WGK / B14WFK is a tested model**: a third owner confirms all three hardware checks (Silent quieter or lower power than Balanced, Extreme full power, stable switching), and the curve addresses are confirmed a third time ([#409](https://github.com/wygodad/ghostdeck/issues/409), [#410](https://github.com/wygodad/ghostdeck/issues/410), thanks **@AiM-lab-owl**).
- **Crosshair A16 HX E8WGXK is new**: the owner's capture matches the standard recipes, real Silent included, and the fan curve is verified on both fans; experimental until a power test ([#404](https://github.com/wygodad/ghostdeck/issues/404), thanks **@kern068**).
- **GF63 Thin 11UC / 11SC**: the fan curve is verified ([#407](https://github.com/wygodad/ghostdeck/issues/407)).
- **Cyborg 15 C13WEO / C2WF**: the profiles measured under one load (Silent 18.2 W, Balanced 32.9 W, Extreme 71.4 W) and a two-table test ([#387](https://github.com/wygodad/ghostdeck/issues/387), thanks **@Achillesfeel**).
- More owners confirmed the **Stealth A16 AI+**, **Bravo 15 C7V / Katana A15 AI B8VG**, **GS66 Stealth**, **Stealth 16 AI+ B3WI / B3WH**, **GE66 Raider / GP66 Leopard**, **Pulse A16 AI+ C3HWFKG**, **Alpha 17 C7VF / C7VG** and **Raider 16 Max HX B2WJ / B2WI**; each is named in the [changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md).

## Smaller things

- **Right-click menus have taller lines** and a slightly larger font, so a line is easier to hit.
- **Fan Boost off hands the fans back also when the first write fails**: the fan mode that brings the fans down is tried again instead of being reported as done.
- **The SSD temperature alert follows one drive**: another drive of the same model that takes its number does not inherit the time above the limit.
