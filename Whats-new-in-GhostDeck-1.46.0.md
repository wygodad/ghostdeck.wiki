<!-- DRAFT started 2026-11-12: complete, date and remove this line before the v1.46.0 tag -->
# What's new in GhostDeck 1.46.0

*2026-11* · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

> **Missed 1.45.0?** It came out on 2026-11-11: **settings for every Dashboard widget** (colours, labels, dials, thresholds, what a widget shows), the **same widget several times**, three **history widgets**, **layouts** under names and as files to share, and a catalogue that lists what you have not added yet first. Its tour is **[here](Whats-new-in-GhostDeck-1.45.0)** - everything in it is in this version too.

## Processor power in watts

Your processor keeps count of its own energy, and Windows publishes that count as the *Energy Meter* performance counters. GhostDeck now reads it the way it reads the CPU clock, with no driver, and shows the **package power**, the whole chip: cores, cache, memory controller and the integrated graphics. That is exactly the figure a power profile caps.

![The CPU power widget in its three looks](images/v1460-cpu-power-widgets.png)

- **On the Dashboard**, a new widget, *CPU power*, in the catalogue. It has three looks (⋯ → *Settings…* → *Look*): a **number**, a **dial** lit to the value's share of a scale, or a **trail** of the last 2, 5, 15 or 30 minutes, drawn like the history widgets: a scale in watts on the left, grid lines, the time under the plot, and the reading at the cursor in a bubble. A profile switch or a load shows as a shape, not a flicker of digits. The dial and the trail take a scale of 45 to 250 W, or *Auto*: the highest value in view, rounded up to 25 W, so an idle laptop is not a sliver on a 250 W dial.
- **On Status**, a box under the battery time, with a ? bubble that says where the figure comes from.
- **In the overlay**, a *CPU power* row, off until you pick it in Settings → Gaming.
- **In the power test**, a new **CPU W** column: a run now shows in watts what each profile lets the processor draw, next to the clocks and the work done.
- **In `--status`**, the field `cpuWatts`.

| | |
|:---:|:---:|
| ![CPU power on Status](images/v1460-status-cpu-power.png) | ![The overlay with the CPU power row](images/v1460-overlay-cpu-power.png) |

The widget, the box and the overlay row appear only on processors that expose the counter; on the others there is simply nothing to show. The figure is what the processor reports about itself, not a reading at the wall: the discrete graphics card and the rest of the laptop are not in it. More in [TECHNICAL.md §89](https://github.com/wygodad/ghostdeck/blob/main/docs/TECHNICAL.md) and the [FAQ](https://github.com/wygodad/ghostdeck/blob/main/docs/FAQ.md).

## Power test: the extended run, and processor only

Some laptops heat up or change state during any five-minute run. The standard power test then reports **drift**, says the comparison is not safe to read, and running it again gives the same answer, because the shape of the run is what such a machine trips over: Silent goes first on a cold heatsink, Balanced is repeated only once at the end, a minute is shorter than some firmware's power windows, and the graphics chip is always loaded too.

![The power test with the extended run selected](images/v1460-power-test-extended.png)

- **Run length → Extended** (about twelve minutes): two minutes of **warm-up** on Balanced that nobody scores, then Balanced measured **before and after every profile**: Warm-up, Balanced (1), Silent, Balanced (2), Extreme, Balanced (3), and on a board with a fourth mode the probe and Balanced (4), 90 s per phase. Each profile is read against its own two neighbours, so a machine that slows down over the run cancels out, and the report says **per profile** whether its figure is readable.
- **Processor only** leaves the graphics chip idle: the way to tell a limit that comes with the graphics load from one that is there regardless.
- A standard run that drifted now says so in its verdict and has the extended run selected for *Start over*. The step list shows every phase, the repeated Balanced included.

## Fan speed: MSI's own formula, and every model reads the pair

<!-- complete before the tag: 480000 (thanks @bengervais, #347 - the DSDT excerpt and the divisor question started it), the 33 models moved to byte pairs (database 20261209), the Creator 16 AI Studio readout, the MSI_AP pair on the backup path, 0.4 % against HWiNFO64 -->

## Message cards are easier to read, and a long title wraps

<!-- complete before the tag: 15 px semibold body (owner's "shimmering" text), the heading wraps (#348, thanks @M-Essa11) -->

## Fan sweep and the two-table test on the backup path

<!-- complete before the tag: the tachometers of the MSI_AP pairs, the Delta 15 and GF65 no longer judged by duty alone -->

## Statistics: which colours and dial styles people pick

<!-- complete before the tag: from DOC/GhostDeck-1.46-przekazanie-statystyki-stylow.md -->

## Smaller things

<!-- complete before the tag: GF63 Thin 9SC tested (#344, thanks @Heroofdarkness7788), Raider A18 HX A7VIG second owner (#349/#350, thanks @Shadeqrn), model database 20261208-20261211 -->
