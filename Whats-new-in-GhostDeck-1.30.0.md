# What's new in GhostDeck 1.30.0

*2026-08-07 · [Download](https://github.com/wygodad/ghostdeck/releases/latest) · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)*

Every model report GhostDeck has ever received ends with the same three questions, and the first one is this: does **Silent** noticeably lower power or fan noise compared to Balanced? The form offers two ways to answer: look in HWiNFO64, or listen. Plenty of good reports have come back with a shrug, and a shrug is not something a register map can be built on.

1.30 answers it with numbers.

## Power test

There is a third wizard under **Report / verify (⚑)**, beside the two that read your Embedded Controller. This one measures.

It applies the Silent, Balanced and Extreme register recipes in turn, lets each settle for fifteen seconds, then runs the **same synthetic all-core load** for a minute while sampling once a second: CPU and GPU temperature, both fan duty values, both tachometers, an estimate of the CPU clock, GPU load, and the number of load iterations the processor actually completed in that second. The last twenty-five seconds of each phase are averaged into one table.

```
Profile        shift fan  CPU C  GPU C  CPU%  GPU%  CPU rpm  GPU rpm  CPU MHz  work
Silent         C1    1D      78     61    62    55     3100     2900     2850     72
Balanced       C1    0D      86     64    71    60     3600     3200     3900    100
Extreme        C4    0D      93     68    88    75     4400     4100     4550    117
```

That last column is the interesting one, and it is the only figure in the table that is not a sensor. Its absolute value means nothing; the **ratio between profiles** is a direct measure of delivered compute, normalised to Balanced = 100. A board whose Silent row shows the same clock and the same work as Balanced has a Silent value that does not cap power, whatever the fans are doing, and that is the tier question answered rather than asked.

Package power would be cleaner still, and it is deliberately absent: reading it needs MSR access, which needs a kernel driver, which is the line this project does not cross. The clock estimate and the work ratio are the driver-free stand-ins.

**It needs no MSI Center.** The other two wizards use MSI Center as the reference for what a scenario should look like. This one drives the registers itself, so it works on a machine that never had MSI Center installed, which several reporters do not.

### What it does to your machine, stated plainly

This is the only part of GhostDeck that writes an Embedded Controller value outside a profile recipe, so nothing about it is implicit:

- **Every address it may write is printed on the page before you start**, computed from your own model's entry, not from a general list.
- It needs **mains power**. On battery the firmware caps power by itself and every measurement would be meaningless, so the test refuses rather than producing a bad report.
- It needs an **explicit tick**. The machine gets hot and the fans get loud for about five minutes. That is the measurement, not a fault.
- Your profile is **restored at the end, and by Cancel**, through the same path the tray menu uses, so an assigned fan curve comes back too. Controller writes are volatile in any case, so a restart returns firmware defaults.
- Five consecutive samples at 99 °C stop the run and mark the report incomplete, instead of holding the ceiling for another minute.

At the end the full report goes to your clipboard, is saved to a file, and a **Power test result** issue opens prefilled.

## A fourth performance mode

The register that selects your profile takes three values: comfort, turbo and eco. Some newer boards accept a fourth, and their MSI Center build presents it as a **switch inside the top scenario** rather than as a scenario of its own.

The signed model database can now carry that value per model, because it is not the same value on every board. Recording it does two things immediately: the app reports that state as Extreme instead of misreading it, so the three-second poll stops logging a profile change every time the vendor software sets it; and the Power test knows what to probe.

The probe is where the care went. Whether a value that appears in a capture can be **set from outside** the vendor software is not something a capture can show, so the test asks it as a sequence. In Extreme, after settling, it takes two idle dumps three seconds apart. Everything that differs between those two is drifting on its own: sensors, tachometers, timers. Only then does it write the value, wait, and dump again. The addresses that changed **minus the drift set** are what the write actually moved. Without that control pair the answer is buried under a dozen sensor readings.

Then it reads the register back (accepted, or refused), runs the same load, writes the original value, and reads back once more (cleared, or still set).

**Nothing writes that value as a feature yet.** This release gathers the evidence that would justify one.

## More hardware recognised

**MSI Stealth 16 AI+ B3WI** (`2631EMS1`) joins the database as experimental ([#66](https://github.com/wygodad/ghostdeck/issues/66), [#67](https://github.com/wygodad/ghostdeck/issues/67), thanks @SteppinStone). Its fan curve is hardware-verified at the shipped addresses, its fan tachometers are live so Status shows real RPM, and it is the first board in the database to carry a fourth performance value. **146 models recognised.**

If you are already on 1.29.0 you did not need this release for the model itself: it reached you through the signed database, which is the point of that feature. You do need it for the Power test.

**Full changelog:** [1.30.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)
