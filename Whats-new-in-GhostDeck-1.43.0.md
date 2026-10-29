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

## One fan, two fan-curve tables: the two-table test and a new switch

Every MSI laptop GhostDeck knows keeps **two fan-curve tables** in its controller, one driven by the CPU temperature and one by the GPU temperature - even when the chassis has a **single fan**. On such a laptop the one fan listens to both tables and runs at whichever asks for more. MSI Center shows one slider and writes it into table 1 only; table 2 keeps its factory curve, whose lowest step is about 38 %. That is why a Cyborg 15 would not slow its fan below ~2700 rpm whatever the curve said ([#224](https://github.com/wygodad/ghostdeck/issues/224), [#293](https://github.com/wygodad/ghostdeck/issues/293), thanks **@DeimosCreator** for both captures that settled it).

![One fan, two tables: the firmware follows the higher request](images/v1430-two-fan-tables-higher.png)

**The two-table test** measures this on your own laptop. It has its own sub-tab on the *Report my model* page, the fourth card on its start screen, built like the power test's: what the test is for, the six pairs with what each one separates, a consent box, the progress, then the verdict, the findings and the table of pairs. Six pairs of flat values go into the two tables (25/25, 25/45, 45/25, 45/45, 0/45, 45/0 %), each held for 20 seconds, and the fan is recorded; one table always keeps the fan turning. The verdict says whether the fan follows table 1, table 2 or the higher of the two; on a two-fan laptop it confirms which table drives which fan. Mains only, it refuses to start above 85 °C CPU (a gaming laptop idles at 70-85 °C, so the run is short instead) and stops itself at 92 °C, and it restores both tables and your fan mode at the end. The report lands on your clipboard and on your Desktop, and *Finish & open GitHub* opens the new **Two-table test result** form with the model, the firmware and the verdict filled in. The same run is also on the Fan curve page's **In action** view, next to the fan sweep, and every run stays in that picker, marked 2×.

![The Report start screen with its four tests](images/v1430-report-start-four-tests.png)

![The two-table test sub-tab with a finished run](images/v1430-two-table-subtab.png)

![A finished two-table test on a single-fan board, as the Fan curve page draws it](images/v1430-two-table-test-result.png)

**"Write to both fan tables"** is the new switch for laptops with one fan, next to the curve switch on the Fan curve page. With it on, GhostDeck writes your one curve into both tables, so the fan follows your curve alone and can slow below the factory minimum - or stop. It is **experimental and off by default**: a card explains what has been happening until now, what changes, what it means and that you turn it on at your own risk. Table 2 is saved the moment the switch goes on, and switching it off puts it back.

![The switch next to the curve switch, with the note it adds to the page](images/v1430-both-tables-switch.png)

![The consent card](images/v1430-both-tables-consent.png)

The whole story in plain language, with the technical part at the end: [docs/TWO-FAN-TABLES.md](https://github.com/wygodad/ghostdeck/blob/main/docs/TWO-FAN-TABLES.md); a matching [FAQ entry](https://github.com/wygodad/ghostdeck/blob/main/docs/FAQ.md#my-laptop-has-one-fan-and-it-never-slows-below-2700-rpm-whatever-curve-i-set-why).

## Smaller things

- **Panic reset keeps its language.** After switching the interface language in Settings, the Panic reset button on the Scenarios tab kept its old caption while everything around it changed. Fixed, together with the scene buttons and the backlight segments on that tab ([#172](https://github.com/wygodad/ghostdeck/issues/172)).
- **Turkish:** the Extreme tile says *en yüksek · gürültülü* instead of *maks*.
- **Report page at 200 % display scale:** the step rows of the Profiles and Power test wizards no longer clip their second line or overlap, the "Addresses the test may write" label no longer sits on the list, and the *Finish & open GitHub* button keeps its ampersand ([#172](https://github.com/wygodad/ghostdeck/issues/172)).
- **Model database.** Three more tested models since 1.42.0: Cyborg 15 AI A1VFK / A1VEK (thanks **@Jur15**), Raider GE68HX 13V (thanks **@ctimmons25**) and Creator 16 AI Studio A1VHG (thanks **@bengervais**) - 57 in all, 159 recognised (Modern 15 B11M joined, thanks **@rock3tup**). The Cyborg 15 A12VF / A13VF / A13VE reads its fan RPM as a 16-bit pair now, so a slow fan no longer shows an impossible number ([#293](https://github.com/wygodad/ghostdeck/issues/293)) - and so does the Raider GE78HX 13V / Vector 17 HX A14V, the reference laptop itself: its factory curves never let the fans drop below ~1870 rpm, where the old single-byte read happened to be right, and a flat 25 % curve during the two-table test was the first time they went lower. Fan curves verified on the Stealth 16 Studio A13VG (**@XereJay**), Crosshair A16 HX (**@maestory**), Katana 15 HX (**@HardFlakeCZ**) and Prestige 16 AI Studio B1VGG (**@u9328009**); the GS66 Stealth passed its first backup-path test (**@MyatThuyaAung**). The database reaches every version on its own, no update needed.
- **FAQ:** [Will there be a Linux version?](https://github.com/wygodad/ghostdeck/blob/main/docs/FAQ.md#will-there-be-a-linux-version) - no, and the two Linux projects worth your time instead: [msi-ec](https://github.com/BeardOverflow/msi-ec) and [MControlCenter](https://github.com/dmitry-s93/MControlCenter).
