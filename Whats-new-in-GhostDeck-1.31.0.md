# What's new in GhostDeck 1.31.0

*2026-08-10 · [Download](https://github.com/wygodad/ghostdeck/releases/latest) · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)*

1.30 taught the Power test to measure. 1.31 makes sure it measures the right thing, on both chips, and tells you when it did not.

## The Power test loads the graphics chip too

A processor-only load answers only half the question. On a thin machine the processor never reaches the ceiling the top profile already grants, so a mode above that one has nothing left to show - and a power budget the **two chips share** stays invisible when only one of them is asking. That is not a theory: a Stealth 16 AI+ ran Silent, Extreme and its fourth mode all within noise of Balanced on a CPU-only load, while its registers said the top mode raises a limit by forty units.

So the test now loads the **discrete GPU alongside the processor**, for the whole run, identically in every phase. Nothing is drawn and nothing is read back - it is a compute dispatch into a buffer nobody reads, sized at startup so one dispatch takes ~30 ms on that specific card, with the feeding thread costing 0.02 of one core so it cannot compete with the measurement. If the card refuses (no discrete GPU, odd driver), the run simply continues on the processor alone, and the report header states which of the two you are reading:

```
Graphics load: ON, NVIDIA GeForce RTX 4080 Laptop GPU
```

On the reference board the profiles became **more** distinguishable, not less - Extreme against Silent went from 1.82× to 1.98× once both chips were asking for power. The thermal stop now watches both temperatures.

## The baseline is measured twice

Every comparison in the report is normalised to Balanced. But what if the machine itself changed during the run - heat soak, a background updater, thermal throttling that only kicked in by phase three?

BALANCED now runs **twice**: once at the start, once at the end, with every other phase in between. The repeat is normalised to the first, so its work column *is* the drift of the whole run, and a new **Baseline check** section says the verdict in words:

```
--- Baseline check ---
Measured: the run ended 2 % SLOWER than it started.
That is small, so the comparison above is not being carried by the running order.
```

A run that sat at 95 °C throughout and read Silent above Balanced - a real report, that is why this exists - now convicts itself instead of pretending to be data. The work meter itself was also steadied: the load kernel now does identical work every block, where before its throughput drifted over a long internal cycle and could move a phase's figure by a few points depending on where the averaging window fell.

## The Report page explains itself

![The Report start screen](images/v1310-report-start.png)

Report / verify now opens on a **start screen**: three tiles, one per test, each saying what question it answers, what it needs and whether it writes anything. The two capture wizards need MSI Center installed as an independent reference; the Power test needs nothing. New reporters kept asking exactly this in issues, so now the page answers before the first click. The sub-tab strip gained icons and a Start segment to bring the overview back.

## The GPU clock on Status, without vendor software

![The GPU clock tile with its help bubble](images/v1310-status-gpu-clock.png)

Status now shows the graphics core clock **against its own ceiling** - "GPU clock: 2280 MHz · 73 %". The share is the interesting part: a busy card sitting well under its ceiling is the firmware holding it there, and that hold is exactly what a performance profile moves. It is read from Windows itself (the same interface Task Manager uses), so it works with nothing installed and ships no kernel driver. Watts are deliberately absent: the field Windows exposes is not a wattage, and PL1/PL2 live behind kernel-mode MSR reads - the line this project does not cross.

The **?** on the tile opens a help bubble naming the adapter and explaining the figure. Those bubbles are new app-wide: click to open, click to dismiss, drawn in the app's own theme, and they stay up until you close them - replacing the system tooltip that styled itself and vanished mid-sentence. You will find them on the Scenarios bricks and the Models table too.

## A 19th tested model - promoted by a measurement

**MSI Vector 16 HX AI A2XWHG / A2XWIG** (`15M3EMS1`) is now **Tested** - the first model promoted on Power-test numbers rather than an owner's impression: Silent delivers 84 % of Balanced's work at 4728 vs 5432 MHz and 56 vs 69 °C (so Silent genuinely caps power there), Extreme reaches 111 %, and the dumps showed both tachometers alive, so real fan RPM is on. Fan curve verified at the shipped addresses. Thanks **@xulu19861102-hub** ([#74](https://github.com/wygodad/ghostdeck/issues/74)).

## Also in this release

- **Switching the UI language now updates everything in place** - the main tab strip, the sub-tab bars and captured button captions used to keep the old language until a restart.
- The consent card before a Power test names both chips and the honest duration (about seven minutes).
- 146 models recognised: 19 tested, 127 experimental.
