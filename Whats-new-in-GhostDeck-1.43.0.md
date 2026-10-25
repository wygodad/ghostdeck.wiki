# What's new in GhostDeck 1.43.0

*DATE* · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

> **Missed 1.42.0?** It came out on 2026-10-24: the in-app updater **verifies the signature and the version** of what it downloads and puts the previous version back when a swap fails, every command **reports its real result**, settings backups import all or nothing, and the whole interface was gone through at **100 to 250 % display scale**. Its tour is **[here](Whats-new-in-GhostDeck-1.42.0)** - everything in it is in this version too.

## Fan curve "In action": readings that crowd share one label

The **In action** view draws the last hour of real readings over your curve. With the **Values** switch on, every dot carried its own label, and two everyday situations made that unreadable: a laptop idling at the same temperature for twenty minutes puts twenty dots on one spot, and a slow warm-up puts a row of dots one degree apart along the curve. Their labels painted on top of each other.

Readings whose labels would touch now form one group: a bigger, ringed dot at the newest reading (the others stay as faint dots, so the spread is still visible) and one label with the fan, the temperature range, the duty and the count, like `CPU 45-50°/0% (14)`. Hover a group, or click a dot to pin it, and the row under the chart lists every reading in it with its count (`57°/48% ×13 · 58°/48% ×7 · 59°/48% ×9`). Labels say which fan they belong to and are larger than before.

![In action: a pile of idle readings and three rows along the curve, each as one group with its range and count](images/v1430-in-action-groups.png)

The report came from [issue #172](https://github.com/wygodad/ghostdeck/issues/172) (thanks **@UzaydaGezen**).

## Models tab: your own variant marked in the entry name

Several retail models often share one firmware and so one entry in the database, such as *Vector A18 HX A9WHG, Raider A18 HX A9WIG / A9WJG*. The entry keeps its full name on purpose (one name per firmware, the same in the app and in the docs), but the **Your laptop** card now marks the variant your machine is, using the model name Windows reports.

![Models - Start: the Your laptop card with A9WJG marked in the shared entry name](images/v1430-models-own-variant.png)

Entry names also follow one rule now: a slash separates variants of one model line (*Raider A18 HX A9WIG / A9WJG*), a comma separates different lines on the same board. Thirteen entries were renamed to match.

## Smaller things

- **Panic reset keeps its language.** After switching the interface language in Settings, the Panic reset button on the Scenarios tab kept its old caption while everything around it changed. Fixed, together with the scene buttons and the backlight segments on that tab ([#172](https://github.com/wygodad/ghostdeck/issues/172)).
- **Turkish:** the Extreme tile says *en yüksek · gürültülü* instead of *maks*.
- **Model database.** Cyborg 15 AI A1VFK / A1VEK is the 55th tested model (thanks **@Jur15**: profiles, fan RPM and the single fan curve). The Cyborg 15 A12VF / A13VF / A13VE has one fan, so its curve editor shows a single curve ([#224](https://github.com/wygodad/ghostdeck/issues/224), thanks **@DeimosCreator**). Credits: **@XereJay** (Stealth 16 Studio A13VG, [#279](https://github.com/wygodad/ghostdeck/issues/279)), **@HardFlakeCZ** (Katana 15 HX, [#280](https://github.com/wygodad/ghostdeck/issues/280)). The database reaches every version on its own, no update needed.
- **FAQ:** [Will there be a Linux version?](https://github.com/wygodad/ghostdeck/blob/main/docs/FAQ.md#will-there-be-a-linux-version) - no, and the two Linux projects worth your time instead: [msi-ec](https://github.com/BeardOverflow/msi-ec) and [MControlCenter](https://github.com/dmitry-s93/MControlCenter).
