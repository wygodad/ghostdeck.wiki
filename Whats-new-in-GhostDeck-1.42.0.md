# What's new in GhostDeck 1.42.0

*2026-10-24* · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

> **Missed 1.41.0?** It came out on 2026-10-20: pick the **exact CPU turbo mode** Windows offers, plugged in and on battery, and per profile; the **Models tab** rebuilt into five sub-tabs; and a clear notice when **Windows stops answering the hardware readings**. Its tour is **[here](Whats-new-in-GhostDeck-1.41.0)** - everything in it is in this version too.

## Security hardening

The code behind the updater, the command channel and the settings backup went through an independent security review in October 2026. The fixes are in this release:

- **The updater verifies what it downloads.** Before anything is replaced, the downloaded file must carry a valid signature from the GhostDeck release identity, and the version inside that signed file must be the one the release announced and newer than the one you run. A file that fails is deleted and the Updates tab tells you why; it is never started. The signature check has its own line ("Checking the signature…"), so the tab never looks stuck between the download and the restart.
- **A swap that fails tries to put the previous version back.** Each step of the replacement is checked. When the new program cannot be put in place or cannot be started, the app restores and starts the old one, and the tab says which step failed on the next start. When even that restore fails, the old program is left as `.bak` in the program's folder, nothing is started, and the tab says it has to be put back by hand; a new program that starts and dies at once is not detected. The update also works in folders with national letters in the path (`C:\Users\Łukasz\...`), where it used to stop without a word.
- **The command channel has limits.** A program that connects to the running app's command pipe and then says nothing, floods it or stops reading the answer no longer holds the channel for every later command. A command the app did not answer in time is reported as failed instead of being run a second time outside the app.
- **Commands report the real result.** `--profile`, `--fanboost`, `--curve`, `--scene`, `--charge`, `--panic` and the rest return exit code 1 with the reason when a write failed, instead of "done". A scene and the panic reset apply what they can and name the steps that failed. A charge limit the app could only remember, not write (a laptop on the backup path, or hardware writes paused), says so.
- **Settings backups are imported all or nothing.** A file that is missing a part is refused before any setting changes; before, it could change the language and clear the shortcuts and then fail. The crosshair picture inside the backup is checked (format, size) before the import starts. Settings are saved through a temporary file, so a crash during a save cannot leave an empty settings file.
- **The model database comes from two places only.** The tables built into the program and the signed file the app fetches from the repository. The developer override (`MSIPS_MODELS_JSON`) is honoured only for a file next to `GhostDeck.exe`.
- **Release workflow pinned.** Every GitHub action in the build and release workflows is referenced by its commit, not by a tag.

If you run a version older than 1.42.0, install this one by hand from the [releases page](https://github.com/wygodad/ghostdeck/releases/latest): the updater in older versions does not verify what it downloads. What the project signs and what the app checks, in one place: the [Security](Security) page.

---

The rest of this release is about **display scaling**. On a laptop set to about 200 % in Windows, parts of GhostDeck cut their text off: the window grew, but a few boxes and buttons kept their 100 % size. Every page has been gone through at 100, 150, 200 and 250 %, so text and icons fit at any scale. The report came from a Turkish Windows at about 200 % in [issue #172](https://github.com/wygodad/ghostdeck/issues/172) (thanks **@UzaydaGezen**).

![Turkish Windows at 200 %, before and after: the heading keeps its dotted and dotless capitals, and the switches grow with the text next to them](images/1_41_1_before_after_200.png)

---

## Text that fits at any display scale

At about 200 % the text inside some boxes was cut at the bottom or ended in "...": the shortcut fields, the Fan curve buttons, the RAM, VRAM and disk rows, the Gaming tiles, the Settings tab strip and several drop-down lists. Now:

- **Boxes, rows and buttons grow with their text**, so nothing is cut at the bottom.
- **Lists are as wide as their longest value**, and a column of lists keeps one width so it still lines up.
- **Long labels wrap** onto a second line instead of ending in "...".
- The **icon buttons** in the window header (Models, updates, report, theme), the **help dots**, colour swatches, slider handles and list arrows grow with the scale, so their icons are whole.
- The **crosshair sliders** show their whole value, the **scene cards** show their actions in full, and the **Deck view** draws bigger dials with the labels clear of the curve.
- The **"Report my model" wizard**, the **live EC view** and the **help bubbles** scale with the display too.

![Settings, Hotkeys tab at 200 %: every label, switch and shortcut field in full](images/1_41_1_hotkeys_200.png)

### Switches and gauges grow, but not too much

Two drawn parts were tried side by side at a real 200 % and set to grow by only part of the scale:

- The **on/off switches** on Settings, Scenarios and the overlay settings grow by a quarter of the scale's growth (65 x 35 px at 200 %, 57 x 31 px at 140 %). At the full scale they looked oversized next to their labels; at their old size they looked tiny.
- The **Status gauges** grow by half of the scale's growth (up to 360 px at 200 %). The boxes under them (fan speeds, battery, GPU clock, RAM, disks) keep the full width of their column, so their text always fits.

At 100 % both look exactly as they did in 1.41.0.

![Status at 200 %: the gauges, and the boxes under them with their text in full](images/1_41_1_status_200.png)

### Turkish headings in capitals

Card headings are written in capitals. Turkish has a dotted and a dotless i, and the capitals used to follow English rules, which left the dotless "ı" lower-case: "PİL SAĞLıĞı". The headings now follow the rules of the language you picked in GhostDeck: "PİL SAĞLIĞI", "UYGULAMA SİMGESİ".

![Settings in Turkish at 200 %: the EKRAN and PİL SAĞLIĞI cards](images/1_41_1_turkish_headings_200.png)

### Notifications at 125-150 %

GhostDeck's on-screen notifications size themselves to the display scale like their text. A short title such as "SSD running hot" no longer breaks onto two lines, "75°C" is never split after the degree sign, and the title and the message start in the same column. Long messages still wrap, at spaces only.

### One more clean-up

Every long dash in the app's texts, in all 15 languages, became a short dash or a comma.

---

## Updates tab

- A long message (a refused update, a report about the previous one) wraps beside the buttons or goes under them on a narrow window; the release history moves down to make room. The buttons grow with the display scale and their text, so "Check now" at 200 % is whole.
- The download block keeps one place while the percentage counts up, and "Checking the signature…" follows the download before the restart.

---

## Settings

- The results of a settings backup import or export, and of saving the diagnostics package, are GhostDeck cards now, like every other message of the app. A refused backup says what was wrong with the file.
- **Copies of your settings, kept by the app.** GhostDeck keeps copies of its settings file in its own folder: one at start whenever a preference changed, one before every import, one when you click *Save a copy now*, and one of a file it could not read. Settings → System → Backup lists them with the date and the reason, *Restore* puts the chosen one back and *Delete* removes one; you choose how many stay (50 to 150), the oldest go when there are more. A settings file the app cannot read is no longer replaced by defaults without a word: it is kept as a copy, the reason goes to the error log, and the last good copy is one Restore away.
- After an import or a restore every page of the window is built again, so the imported scenes, presets and the rest show up at once instead of after a restart.
![Settings → System → Backup: the copies kept by the app, with Restore, Save a copy now and Delete, and how many stay](images/1_41_1_backup_copies.png)

![The question before a restore: Restore / Cancel, as a GhostDeck card](images/1_41_1_backup_restore_card.png)


---

## Change history

Status → Change log now holds **everything the app ever logged**, not the last 300 entries: every entry also goes to a text file per year in the app folder, which the app never trims, and the sub-tab reads it back. Above the table: the range (today, 7 days, 30 days, all), the count, and a search field that filters as you type over the time, the source, the written bytes and the readback; a click on a column header sorts. Rows alternate two tints and light up under the mouse like the Models tab, and the time shows in full. The newest 200 rows are on screen and the next 200 come in on their own as you scroll, so a history of thousands never draws at once. *Copy shown* copies the rows on screen, *Open history file* opens the year's file, and *Clear the history* copies everything to the app's backups folder before it empties the list. The separate "Full log" window is gone; the tray's *Change log* entry opens this sub-tab. Guide: [docs/CHANGE-HISTORY.md](https://github.com/wygodad/ghostdeck/blob/main/docs/CHANGE-HISTORY.md).

![Status → Change log: search, range, sortable columns, the time in full](images/1_41_1_change_log.png)

Where an entry goes and what the sub-tab reads:

```mermaid
flowchart LR
    subgraph E["An event"]
        E1[Panel, tray, hotkey]
        E2[Scene, schedule, battery rule]
        E3[CLI: in the app or one-shot]
        E4[External change, alert, firmware]
    end
    E1 & E2 & E3 & E4 --> ADD[ChangeLog.Add]
    ADD --> MEM[(In-app list: the last 300)]
    MEM --> CJ[(changelog.json<br/>the whole list, rewritten)]
    ADD --> HL[(history-year.log<br/>one line appended, never trimmed)]
    MEM --> TRAY[Tray menu, diagnostics package]
    MEM --> MERGE{{ChangeLog.Everything<br/>one entry per time-to-the-second + source + detail}}
    HL --> MERGE
    MERGE --> VIEW[Status → Change log<br/>range, search, sort, 200 rows + more on scroll]
    HL --> OPEN[Open history file]
    START[Start] -.BackfillHistory: entries the files lack.-> HL
    CLR[Clear the history] -.copy to backups/history-moment/ first.-> HL
```


---

## Commands and scenes

- A command sent to the running app (`GhostDeck.exe --profile silent`, a `ghostdeck://` link, the jump list) gets the real result: exit code 0 when the requested state is in force (written now, or already so), exit code 1 with the reason for a refusal, an error or an uncertain outcome after a broken connection.
- A scene applies every step it can and reports the ones that failed, on screen and to the command line, instead of stopping at the first or reporting success.
- The panic reset does the same: every step runs, and the ones that failed are named.

---

## Older laptops: recognised in every scenario

Some older MSI laptops do not answer the usual MSI interface, and GhostDeck reads them through the [backup path](https://github.com/wygodad/ghostdeck/blob/main/docs/BACKUP-PATH.md). A laptop that is not in the database yet is recognised by the layout of its data blocks, checked against a few values. One of them follows the MSI Center scenario ([#268](https://github.com/wygodad/ghostdeck/issues/268)), so a laptop started in Balanced or Extreme showed temperatures only, without fan readings and without the offer to send a report. The check no longer uses that value ([#257](https://github.com/wygodad/ghostdeck/issues/257)).

---

## Crosshair presets from the tray

Once you have saved a crosshair preset, the tray's **Crosshair** entry becomes a submenu like *Scenes*: the on/off switch on top, then one entry per preset with a dot on the active one. Picking a preset loads it and shows the crosshair, the same as `--crosshair preset "Name"` on the command line. Settings → System → *Tray menu* has two more switches, for the gaming overlay entries and for the crosshair entry, so the menu shows only what you use.

![Settings → System → Tray menu: the switches for every entry, with the gaming overlay and the crosshair at the bottom](images/1_41_1_tray_menu_settings.png)

---

## Model database

Shipped as it happened, through the signed database, without waiting for this release:

- **MSI Vector GP68 HX 13V** (`15M1IMS1`) promoted to **Tested**: the scenario capture matches a real Silent 1:1, the fan curve is confirmed a second time and the power test is clean (Silent did 81 % of Balanced's work, Extreme 7 % more) ([#262](https://github.com/wygodad/ghostdeck/issues/262), [#263](https://github.com/wygodad/ghostdeck/issues/263), [#264](https://github.com/wygodad/ghostdeck/issues/264), thanks **@mara-zhu**).
- **MSI Katana 17 HX B14WGK** (`17L7EMS1`): fan curve verified ([#266](https://github.com/wygodad/ghostdeck/issues/266), thanks **@kaszaslevi04**).
- **MSI Katana 17 HX B14WFK** added to the B14WGK entry, the same board ([#269](https://github.com/wygodad/ghostdeck/issues/269), thanks **@brnxt0**).
- **MSI Thin 15 B12UCX / B12VE** (`16R8IMS2`): a third owner's clean power test confirms stable switching ([#271](https://github.com/wygodad/ghostdeck/issues/271), thanks **@skinthread**).
- **MSI Bravo 15 C7V / Katana A15 AI B8VG** (`158NIMS1`) promoted to **Tested**: the snapshot and the fan curve are confirmed again and the power test is clean (Extreme 8 % more work; Silent keeps the speed on clearly slower fans, the same as in an earlier owner's runs) ([#274](https://github.com/wygodad/ghostdeck/issues/274), [#275](https://github.com/wygodad/ghostdeck/issues/275), [#276](https://github.com/wygodad/ghostdeck/issues/276), thanks **@PedroElBigo**, and **@dmas-dll** and **@Lofre** for the earlier reports).
- An eighth owner confirms the **Vector 16 HX AI / Raider 16 HX AI** ([#272](https://github.com/wygodad/ghostdeck/issues/272), thanks **@nicosergia08-cyber**), and a second owner the **Vector A16 HX A8WIG** fan curve ([#273](https://github.com/wygodad/ghostdeck/issues/273), thanks **@harunomar54**).
