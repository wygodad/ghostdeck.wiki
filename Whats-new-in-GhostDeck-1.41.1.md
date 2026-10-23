<!-- DRAFT, not published. Working version number 1.41.1: rename the file and the title to the real
version, set the date and add the Releases.md row (then gen_home.py) when the release is tagged. -->

# What's new in GhostDeck 1.41.1

*Draft* · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

> **Missed 1.41.0?** It came out on 2026-10-20: pick the **exact CPU turbo mode** Windows offers, plugged in and on battery, and per profile; the **Models tab** rebuilt into five sub-tabs; and a clear notice when **Windows stops answering the hardware readings**. Its tour is **[here](Whats-new-in-GhostDeck-1.41.0)** - everything in it is in this version too.

This release is about **display scaling**. On a laptop set to about 200 % in Windows, parts of GhostDeck cut their text off: the window grew, but a few boxes and buttons kept their 100 % size. Every page has been gone through at 100, 150, 200 and 250 %, so text and icons fit at any scale. The report came from a Turkish Windows at about 200 % in [issue #172](https://github.com/wygodad/ghostdeck/issues/172) (thanks **@UzaydaGezen**).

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
