# What's new in GhostDeck 1.36.0

*2026-08-24* · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

The headline is fan-curve speeds above 100 % - but this release also carries a week of model-database work (six machines promoted to tested, a brand-new board, and a stack of verified curves and tachometers), a smarter experimental switch, and a truthful tray menu.

---

## The speed scale now ends at 150 %

The fan-curve editor used to cap every speed at 100 %. That cap was ours, not the hardware's: MSI Center's own Advanced sliders go up to **150 %**, MControlCenter hard-codes the same 150 % maximum for every model it supports, and some boards even ship factory values above 100. We proved it on the project's reference GE78HX by watching the EC while MSI Center saved a 150 % slider: the byte lands in the curve table as `0x96` (150), and the fans audibly spin past their "100 %" level when it applies.

So from this release the editor's scale ends where the vendor's does:

![Fan curve at the 150 % scale](images/v1360-fan-curve-150.png)

- **All four views** (Chart, Equalizer, Deck, In action), the points table and the presets take the full range - the axis now runs to 150 %.
- **Live fan readings above 100 % show as themselves.** A boost reading like 120 % used to be displayed as 100 %; now you see the real number, on the chart's operating point and everywhere else.
- **The fan sweep gains a 150 % step** on these boards, so the duty → rpm table it measures covers the range above "full speed" too - and its description lists the exact steps it will run on your machine.

What deliberately did not change: **built-in presets and the intent tiles never exceed 100 %**. The range above is reached only when you drag a slider there yourself - nothing quietly speeds your fans up. The ceiling is **per model in the signed database** (150 % wherever a curve is supported today), so if any board ever proves to misbehave it can be lowered with a database update, no release needed.

And one board benefits immediately: **the Prestige 16 Studio / Summit E16 Flip (`1594EMS1`) gets the curve editor**. Its factory top slider is a genuine **130 %** - above the old cap, which is exactly why its editor stayed off until now: a capped editor would have shown that 130 as 100 and written the downgrade back on Apply. ([#43](https://github.com/wygodad/ghostdeck/issues/43), [#115](https://github.com/wygodad/ghostdeck/issues/115), [#129](https://github.com/wygodad/ghostdeck/issues/129))

## The tray tells the truth about your curve

From [#100](https://github.com/wygodad/ghostdeck/issues/100): the tray's Fan curve submenu listed your presets but never showed which one was running. Now a check mark lands on "Auto (stock)" or on the preset that is actually live in the EC - and it stays truthful, because three things decide it:

![The tray Fan curve submenu with the active state check-marked](images/v1360-tray-active-preset.jpg)

- the **fan byte read at the moment the submenu opens** says whether a custom curve is engaged at all (so the mark survives profile switches);
- the active preset is recognised **by its points**, not its name, so it is marked no matter whether you applied it from the tray or from the Fan curve tab - and a hand-edited curve matches no preset and ticks nothing;
- applying a preset from the tray now **mirrors into the Fan curve tab** - the picker and the chart follow, so both surfaces tell the same story.

## Experimental writes are now per model, not global

The old switch in Settings unlocked every unverified machine in the database at once. The new one appears only when the detected laptop is experimental, names its firmware prefix, and unlocks writes **for that machine alone**. An existing consent migrates to the detected machine automatically, and a firmware change puts the machine back on read-only until it is consented to again.

## Comparison chips get their own row

The Compare chips on the Fan curve chart shared a row with the preset bar, and narrow windows silently clipped them away. They now sit on a full-width row between the preset bar and the built-in curve tiles, every chip fits, and a **Compare** checkbox next to Zones / Tiles / Trail hides the row entirely when you do not need it.

## Smaller things

- **Keyboard backlight and Fn/Windows swap arrive on the Creator M14 A13VE** ([#91](https://github.com/wygodad/ghostdeck/issues/91)) - the owner confirmed both registers by changing them, so both maps now carry `14P1IWS1` even though upstream still lists only the sibling board.
- **Two new FAQ entries** from real cases: Windows 11's Smart App Control blocking a pinned taskbar shortcut ([D#106](https://github.com/wygodad/ghostdeck/discussions/106)), and why PrintScreen seems dead while an elevated window has focus.
- **The chart's audibility-zone labels no longer clip at 140 % display scaling** - the label rectangle now comes from the font's own metrics.

---

## Model database

A busy week: **from 23 to 28 machines tested**, and the database now recognises **148 models**. Everything below reaches your app through the signed model database, without waiting for a release.

**Promoted to tested:**

- **MSI Creator M14 A13VE (`14P1IWS1`)** ([#91](https://github.com/wygodad/ghostdeck/issues/91), thanks **@otherpartsoftheworld-spec**) - Silent measurably drops the fan at unchanged throughput; keyboard backlight and Fn/Win swap verified on the same run.
- **MSI Raider GE68 HX 14VIG / Vector 16 HX A13V (`15M1IMS2`)** ([#104](https://github.com/wygodad/ghostdeck/issues/104), thanks **@dodi6161**) - a real Silent cap measured outright (73 % of Balanced's work at lower clocks); this board's Super Battery writes its own byte, and the entry carries exactly what the vendor writes. Fan RPM enabled.
- **MSI Stealth 14 Studio A13VF (`14K1EMS1`)** ([#107](https://github.com/wygodad/ghostdeck/issues/107)-[#109](https://github.com/wygodad/ghostdeck/issues/109), thanks **@kltk**) - recipes, a verified fan curve and fan RPM, all from one evening of reports.
- **MSI Raider GE78 HX 14VHG (`17S1IMS2`)** ([#102](https://github.com/wygodad/ghostdeck/issues/102)+[#103](https://github.com/wygodad/ghostdeck/issues/103), thanks **@OrbNRG**) - a working Silent well beyond the run's thermal drift, fan RPM enabled.
- **MSI Katana GF66 12U / Sword 15 A12UC (`1584EMS1`)** ([#116](https://github.com/wygodad/ghostdeck/issues/116), [#119](https://github.com/wygodad/ghostdeck/issues/119)+[#120](https://github.com/wygodad/ghostdeck/issues/120), thanks **@messer2212** and **@Error29112002**) - one board behind two retail lines; verified curve and both tachometers.
- **MSI Prestige 16 Studio A13VE / Summit E16 Flip A13VFT (`1594EMS1`)** ([#127](https://github.com/wygodad/ghostdeck/issues/127)+[#128](https://github.com/wygodad/ghostdeck/issues/128), thanks **@Flo827**) - a clean power test (Silent 7 C cooler on slower fans at 95 % of Balanced's work), fan RPM confirmed against HWiNFO64, and - with this release's raised speed scale - the fan-curve editor.

**New model:**

- **MSI Vector A16 HX A8WIG (`15MMIMS1`)** ([#130](https://github.com/wygodad/ghostdeck/issues/130), thanks **@Matt99-sys**) - the first MS-15MM AMD board in the database, reported from a machine the app did not yet recognise; the fan curve was verified byte for byte on the very first capture.

**Verified curves, tachometers and credits:**

- **Vector GP68 HX 13V (`15M1IMS1`)**: curve verified + fan RPM ([#131](https://github.com/wygodad/ghostdeck/issues/131), thanks **@Fanilo-Nantenaina**).
- **Katana GF66 11UE / 11UG (`1581EMS1`)**: curve verified + fan RPM; **@vlf1e** joins the credit ([#121](https://github.com/wygodad/ghostdeck/issues/121)+[#122](https://github.com/wygodad/ghostdeck/issues/122)).
- **Katana 17 B12UCXK / B12VGK (`17L5EMS2`)**: curve verified, entry renamed ([#125](https://github.com/wygodad/ghostdeck/issues/125), thanks **@Dkrimz**).
- **Thin 15 B12UCX / B12VE (`16R8IMS2`)**: curve verified, single-fan layout, CPU fan RPM ([#111](https://github.com/wygodad/ghostdeck/issues/111), thanks **@arcfybrr**).
- **GF63 Thin 11UC / 11SC (`16R6EMS1`)**: CPU fan RPM enabled ([#118](https://github.com/wygodad/ghostdeck/issues/118), thanks **@SrBeans**).
- **Vector 16 HX AI (`15M3EMS1`)** re-confirmed on firmware .113; **@mithril01** joins the credit ([#113](https://github.com/wygodad/ghostdeck/issues/113)+[#114](https://github.com/wygodad/ghostdeck/issues/114)).
- **Raider GE78HX 13V / Vector 17 HX A14V (`17S1IMS1`)** re-confirmed on firmware .114; **@megadude9704** joins the credit ([#115](https://github.com/wygodad/ghostdeck/issues/115)) - his request for speeds above 100 % became this release's headline.
- The **`17S2IMS2`** entry is named "MSI Raider GE78HX 13V / Vector 17 HX A14V" - every report of that firmware on record comes from Vector 17 HX owners ([#32](https://github.com/wygodad/ghostdeck/issues/32)).

**Full changelog:** [1.36.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)
