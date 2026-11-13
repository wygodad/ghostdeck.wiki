# What's new in GhostDeck 1.46.0

*2026-11-13* · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

> **Missed 1.45.0?** It came out on 2026-11-11: **settings for every Dashboard widget** (colours, labels, dials, thresholds, what a widget shows), the **same widget several times**, three **history widgets**, **layouts** under names and as files to share, and a catalogue that lists what you have not added yet first. Its tour is **[here](Whats-new-in-GhostDeck-1.45.0)** - everything in it is in this version too.

## Processor power in watts

Your processor keeps count of its own energy, and Windows publishes that count as the *Energy Meter* performance counters. GhostDeck now reads it the way it reads the CPU clock, with no driver, and shows the **package power**, the whole chip: cores, cache, memory controller and the integrated graphics. That is exactly the figure a power profile caps.

![The CPU power widget in its three looks](images/v1460-cpu-power-widgets.png)

- **On the Dashboard**, a new widget, *CPU power*, in the catalogue. It has three looks (⋯ → *Settings…* → *Look*): a **number**, a **dial** lit to the value's share of a scale, or a **trail** of the last 2, 5, 15 or 30 minutes, drawn like the history widgets: a scale in watts on the left, grid lines, the time under the plot, and the reading at the cursor in a bubble. A profile switch or a load shows as a shape, not a flicker of digits. The dial and the trail take a scale of 45 to 250 W, or *Auto*: the highest value in view, rounded up to 25 W, so an idle laptop is not a sliver on a 250 W dial. The trail fills for as long as GhostDeck runs, window open or not.
- **On Status**, a box under the battery time, with a ? bubble that says where the figure comes from.
- **In the overlay**, a *CPU power* row, off until you pick it in Settings → Gaming.
- **In the power test**, a new **CPU W** column: a run now shows in watts what each profile lets the processor draw, next to the clocks and the work done.
- **In `--status`**, the field `cpuWatts`.

| | |
|:---:|:---:|
| ![CPU power on Status](images/v1460-status-cpu-power.png) | ![The overlay with the CPU power row](images/v1460-overlay-cpu-power.png) |

The widget, the box and the overlay row appear only on processors that expose the counter; on the others there is simply nothing to show. The figure is what the processor reports about itself, not a reading at the wall: the discrete graphics card and the rest of the laptop are not in it. More in [TECHNICAL.md §89](https://github.com/wygodad/ghostdeck/blob/main/docs/TECHNICAL.md) and the [FAQ](https://github.com/wygodad/ghostdeck/blob/main/docs/FAQ.md).

## Power test: the extended run, and processor only

Some laptops heat up or change state during any five-minute run. The standard power test then reports **drift**, says the comparison is not safe to read, and running it again gives the same answer, because the shape of the run is what such a machine trips over: Silent goes first on a cold heatsink, Balanced is repeated only once at the end, a minute is shorter than some firmware's power windows, and the graphics chip is always loaded too ([#210](https://github.com/wygodad/ghostdeck/issues/210), twice).

![The power test with the extended run selected](images/v1460-power-test-extended.png)

- **Run length → Extended** (about twelve minutes): two minutes of **warm-up** on Balanced that nobody scores, then Balanced measured **before and after every profile**: Warm-up, Balanced (1), Silent, Balanced (2), Extreme, Balanced (3), and on a board with a fourth mode the probe and Balanced (4), 90 s per phase. Each profile is read against its own two neighbours, so a machine that slows down over the run cancels out, and the report says **per profile** whether its figure is readable.
- **Processor only** leaves the graphics chip idle: the way to tell a limit that comes with the graphics load from one that is there regardless.
- A standard run that drifted now says so in its verdict and has the extended run selected for *Start over*. The step list shows every phase, the repeated Balanced included.

## Fan speed: MSI's own formula, and every model reads the pair

An owner of a Creator 16 AI Studio sent the fan routine from his laptop's firmware description and asked why GhostDeck divides by 478000 when the firmware's own numbers give 480000 ([#347](https://github.com/wygodad/ghostdeck/issues/347), thanks **@bengervais**). He was right, and the question went further than one model:

- **480000 on every path.** The tachometer registers hold the time between two pulses of the fan; MSI Center's own fan routine turns that into revolutions per minute as 480000 divided by the register value, and so does GhostDeck now. Each readout is about 0.4 % higher than before (3380 instead of 3366 rpm at the same value); HWiNFO64 keeps showing the lower figure, so a small gap between the two is expected. The Linux kernel's `msi-wmi-platform` driver documents the same registers.
- **The pair on every model** (model database 20261209). MSI Center reads every board's tachometer as a 16-bit pair, high byte then low byte. GhostDeck read 33 models as a single byte, which is right only while the high byte is zero, above roughly 1880 rpm; a fan slowed below that by a flat curve showed an impossible number. Those 33 models now carry the pair too, and the Katana GF76 11UC / 11UD gains its GPU fan ([#325](https://github.com/wygodad/ghostdeck/issues/325)).
- **The backup WMI path too.** On the older laptops GhostDeck reaches through the device's data blocks the tachometer is now the byte pair `MSI_AP[3]:[2]` / `[5]:[4]`, as the vendor's app reads it; the **fan sweep**, the **two-table test** and the *In action* view see those tachometers as well, so a Delta 15 or GF65 Thin is no longer judged by its duty readback alone.
- **Creator 16 AI Studio A1VHG**: fan RPM on, as the pair at `0xC8:C9` / `0xCA:CB`.

## Message cards are easier to read, and a long title wraps

- The body text of every GhostDeck card (the firmware guard, the Apex and statistics consents, the test consents, the settings-copy questions, alerts) is **15 px semibold** instead of 13.5 px regular. A card is a translucent layered window, which only allows grey-scale anti-aliasing, and the thin strokes of the regular face read as shimmering at 125-150 %. The card grows with the text, about 6 % taller.
- **A long card title no longer runs past the card's edge** ([#348](https://github.com/wygodad/ghostdeck/issues/348), thanks **@M-Essa11**). The heading was drawn on one line, and the title of the 1.45.0 announcement did not fit; it now wraps like the body.

## Statistics: which colours and dial styles people pick

With the anonymous statistics on, the weekly report now says two more things about each widget type on the Dashboard: the main **colour** of its first copy (one of the twelve palette colours, or the default) and, for a ring, whether its **dial** is segmented or continuous. Nothing else of a widget's settings is sent: no label, scale, threshold, or picked profile, switch, scene or disk. The consent card names the two fields, and *Show what will be sent* (Settings → System) shows them beside each widget's size, the colour as a disc and the dial in words.

**If you turned the statistics on before this version, you are asked again.** A consent is to a text, and the text now names two more things, so about half a minute after the first start of 1.46.0 the card comes back with a short note on what changed and two buttons, *Keep sharing* and *Stop sharing*. No report goes out until you answer, and the community numbers (the Statistics view, the catalogue's Popular badges, the Community tile) wait with it: they come with the report, not without it. Closing the card with the ✕ only postpones the question to the next start; the Statistics view offers the same *Keep sharing* button meanwhile.

![The consent card, asked again: what the report gained, Keep sharing or Stop sharing](images/v1460-stats-reconsent.png)

![What will be sent: each widget with its size, colour and dial](images/v1460-stats-styles.png)

## Smaller things

- **GF63 Thin 9SC is a tested model** (model database 20261211): its path test passed on the backup WMI path, and the owner confirmed Silent audibly quiet and switching stable ([#344](https://github.com/wygodad/ghostdeck/issues/344), thanks **@Heroofdarkness7788**). The fan-curve editor stays off for this model.
- **Raider A18 HX A7VIG confirmed by a second owner** (model database 20261210): the capture matches the entry byte for byte and the power test is clean; on this board Silent keeps the processor's speed and runs the fans far slower ([#349](https://github.com/wygodad/ghostdeck/issues/349), [#350](https://github.com/wygodad/ghostdeck/issues/350), thanks **@Shadeqrn**).
- Model database 20261208 to 20261211: 160 models recognised, 59 tested.
