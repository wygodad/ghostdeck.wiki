# What's new in GhostDeck 1.37.0

*2026-10-04* · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

Six weeks of work in one release. The headline is a **Windows power card** - a CPU turbo boost switch and the Windows power mode, next to the profiles they belong with. Beside it: the **Apex switch** on boards with a fourth performance state, **fan RPM on boards with 16-bit tachometers**, a **startup profile**, **your own profile order**, a **microphone switch**, a firmware guard that finally explains itself, and small editors redrawn as GhostDeck cards. The model database had its busiest stretch so far: **20 machines promoted to tested (28 → 48)** and **eight new boards recognised (148 → 156)**.

---

## Windows power: CPU turbo boost and the Windows power mode

From [discussion #141](https://github.com/wygodad/ghostdeck/discussions/141) (thanks **@scorvus99**): a laptop that jumps to 5 GHz for light work, heats up and gets loud - and stays calm at its base clock once turbo boost is off. Windows has a setting for exactly that, but hides it. Settings → Power now has a card with two controls that touch no EC register at all. Both go through documented Windows power APIs, so they work on **any** laptop, including the ones where GhostDeck cannot reach the EC.

![The Windows power card](images/v1370-windows-power.png)

**CPU turbo boost.** The switch edits *Processor performance boost mode* in the active Windows power plan. Off means the processor stays at its base clock: cooler and quieter under load, slower at peak.

- **The change lives in the Windows power plan**, so it survives a reboot and stays in effect when the app is closed - unlike the profiles, which the EC forgets on a cold boot.
- **Nothing is lost.** Before writing "off" the app saves the plan's previous plugged-in and battery values, shows them under *Saved*, and turning the switch back on writes exactly those values. Saved values are kept per power plan.
- **The two power sources can be switched separately** - turbo off on battery only, full speed when plugged in. The card names that mixed state instead of showing a plain "on".
- When turbo was switched off outside the app there is nothing saved, and the card says so in plain words, along with the mode it would write instead.
- The mode names come from Windows itself, in the language of your Windows.

**Windows power mode.** The same choice as Windows 11's *Settings → System → Power → Power mode*, as four segments: best efficiency, balanced, best performance - or **Auto: profile**, which follows the GhostDeck profile. Picking a mode by hand switches Auto off; nothing fights your choice. If Windows itself is applying a different mode for a while (battery saver, for instance), the card says which one.

![Profile mapping](images/v1370-windows-power-mapping.png)

The mapping behind Auto is yours to edit: by default Silent and Super Battery select best efficiency, Balanced the balanced mode and Extreme best performance.

**Restore Windows settings** appears only while the app actually holds something to put back, and lists it before doing anything: the turbo values of each plan, the power mode it found before its first change, and Auto.

![Restore Windows settings](images/v1370-windows-power-restore.png)

A footer link can make the hidden turbo setting visible in the Windows power options as well, and hide it again. That is a change to Windows itself, so it asks first and says what it does:

![Showing the hidden setting in Windows](images/v1370-windows-power-reveal.png)

For scripts: `GhostDeck.exe --turbo on|off|status`.

## The Apex switch

From [#226](https://github.com/wygodad/ghostdeck/issues/226) (thanks **@Giperzvuk**). Some newer boards have one more power state above Extreme's normal turbo - the one some MSI Center versions present as an "Apex" switch inside their top scenario. On boards whose database entry records that value, the Extreme tile now carries an **APEX row with a toggle**:

![The APEX row on the Extreme tile](images/v1370-apex-scenario.png)

While it is on, the Extreme profile writes the Apex value instead of the normal turbo one, the tile and the on-screen display carry an APEX badge, and the choice is remembered for that machine. The first enable shows one card that says what to expect:

![Apex, first enable](images/v1370-apex-modal.png)

Whether Apex buys real performance differs by board, and the app measures rather than promises: the Power test runs Apex as its own step. The first clean measurement, on a Raider 16 Max HX B2WJ, came back at **+34 % delivered work over Balanced, against +16 % for plain Extreme**. On other boards measured so far it only spun the fans faster. A panic reset always returns to plain Balanced.

## Fan RPM on boards with 16-bit tachometers

Some boards report fan speed as a two-byte pair, a format the app could not read, so their RPM readout stayed off (or, worse, would have shown half of the pair). The app now reads the pair, and RPM turns on for:

- Pulse / Katana 17 B13V / GK (`17L5EMS1`) - [#76](https://github.com/wygodad/ghostdeck/issues/76)
- Creator M16 B13VF / Pulse 15 B13VGK / Katana 15 B13 / Crosshair 16 A13V (`1585EMS1`) - [#90](https://github.com/wygodad/ghostdeck/issues/90)
- Katana 15 B12V (`1585EMS2`) - [#184](https://github.com/wygodad/ghostdeck/issues/184)
- Cyborg 15 B13WFKG / B2RWFKG / B2RWEKG (`15Q3EMS1`, single fan) - [#145](https://github.com/wygodad/ghostdeck/issues/145)
- Cyborg 15 C13WEO (`15T1EMS1`, single fan) - [#174](https://github.com/wygodad/ghostdeck/issues/174)
- Raider GE67 HX 12U (`1545IMS1`) - [#164](https://github.com/wygodad/ghostdeck/issues/164)
- Pulse 17 AI C1VGKG / C1VFKG (`17T3EMS1`) - [#195](https://github.com/wygodad/ghostdeck/issues/195)
- Stealth 18 HX AI A2XW (`1833EMS1`) - [#180](https://github.com/wygodad/ghostdeck/issues/180)
- Crosshair 18 HX AI A2XW (`1841EMS1`) - [#183](https://github.com/wygodad/ghostdeck/issues/183)
- Stealth 16 AI+ B3WI / B3WH (`2631EMS1`) - [#205](https://github.com/wygodad/ghostdeck/issues/205)
- Raider 16 Max HX B2WJ (`2651EMS1`) - [#221](https://github.com/wygodad/ghostdeck/issues/221)
- Pulse A16 AI+ C3HWFKG (`15PKIMS1`) - [#228](https://github.com/wygodad/ghostdeck/issues/228)

If you own one of these, a side-by-side with HWiNFO64 is a welcome final check.

## Startup profile

From [discussion #178](https://github.com/wygodad/ghostdeck/discussions/178). Next to "Restore profile after wake / at startup", Settings → Power gains a **Startup profile** picker: *Last used* (the behaviour so far) or one fixed profile applied at every app start, whatever ran last. Waking from sleep still brings back the profile that was active before sleep.

## Your own profile order

From [discussion #101](https://github.com/wygodad/ghostdeck/discussions/101) (thanks **@M-Essa11**). The four profiles no longer have to sit in the order the app picked. A pencil above the profile tiles opens a card with two presets - *Standard*, and *By power* from Super Battery up to Extreme - and an up and a down arrow per profile for anything else:

![Profile order](images/v1370-profile-order.png)

While the rows match neither preset, a note under the presets says that an own order is in use:

![Your own profile order](images/v1370-profile-order-custom.png)

The same order is then used everywhere a profile is picked: the tiles, the tray menu, the profile lists in Settings and in a scene, and "next profile" (the cycle hotkey and the mouse wheel over the tray icon). The per-profile hotkeys keep their keys.

## A microphone switch

From [discussion #231](https://github.com/wygodad/ghostdeck/discussions/231) (thanks **@arcfybrr**). One switch mutes and unmutes the default Windows recording device for every application at once: a brick on Scenarios, a card in Settings → System, a hotkey shipped as `Ctrl+Alt+F11` (off by default, like the other device switches) and `--mic on|off`. It is the Windows mute flag itself, so the switch also shows a mute made elsewhere, and it works on any laptop. When calls use a different default device than ordinary apps, both are switched together.

## The firmware guard explains itself

From [#212](https://github.com/wygodad/ghostdeck/issues/212) (thanks **@Acoustichayes**). When the EC firmware version changes - usually a BIOS update - the app pauses its automatic writes until you confirm the machine still behaves. That state used to announce itself only through a tray balloon that was easy to miss; whoever missed it had to re-enable the fan curve by hand after every boot without knowing why. Now a card opens at startup with the old and the new version, what is paused, and the button that restores it:

![The firmware guard card](images/v1370-firmware-guard.png)

## Small editors, redrawn as GhostDeck cards

The scene editor, the schedule-rule editor, the profile-mapping editor and the name prompt now use the same dark card as the app's messages, instead of a titled dialog with drop-down lists.

![The scene editor](images/v1370-scene-editor.png)

- Every row of a scene keeps its "set this" switch. Values with a few choices are **segments, all visible at once** (on / off, the charge limit, the refresh rate); longer lists (profile, fan curve, brightness) open in a list styled like the card.
- Touching a value of a row that is off switches the row on - one click instead of two.
- A scene without a name, or a schedule rule without a day, keeps the card open with the missing part marked.

![A schedule rule](images/v1370-schedule-rule.png)

Long lists - the hours of a rule, the profiles of a scene, brightness - open as a list in the same style:

![The time list of a schedule rule](images/v1370-schedule-rule-list.png)

And a fan-curve preset name that is already taken is answered right under the field, not in a second message window:

![The name prompt](images/v1370-preset-name-prompt.png)

## Settings: an Automation tab

The Notifications tab is now **Automation** and holds the scene schedule next to the alerts - the things the app does on its own: a scene at a given hour, an alert at a given temperature.

![Settings, Automation](images/v1370-settings-automation.png)

Battery rules stay on the Power tab, where the Windows power card takes the left column and the rest sits on the right:

![Settings, Power](images/v1370-settings-power.png)

The tiles of the Settings Start page follow along: the Power tile shows the Windows power mode and a switched-off turbo, the Automation tile shows the number of active schedule rules and the SSD alert next to the temperature alert.

![Settings, Start](images/v1370-settings-start.png)

## Drop-down lists drawn by the app, and a faster Settings page

Every drop-down list in GhostDeck used to be the system list control. That control is slow to create on a desktop where other programs watch window events - window managers, launchers, accessibility tools - because Windows reports every list, and every item put into it, to each of them. The Settings page holds more than twenty lists, so on such a machine it took seconds to build.

The lists are now drawn by the app itself. Measured on one such machine, minutes apart:

| | before | 1.37.0 |
|---|---|---|
| building the Settings page | 2.8 s | 0.4 - 0.5 s |
| building the Fan curve page | 1.6 - 1.9 s | under 0.05 s |

They look the same as before. One thing behaves better: in an open list the arrow keys only move the highlight and Enter picks, so browsing the language list no longer switches the language on every key.

## Smaller things

- **Tray temperature icons answer the mouse like the main icon** - the same configurable click, middle-click and wheel actions, and a right-click menu that stays current after a language change.
- **Long toast messages wrap instead of stretching across the screen**, a wrapped toast no longer clips its last line, and the temperature alert keeps a duration and its unit together.
- **Toast titles say "GhostDeck"** instead of "MSI" - the app that actually shows them.
- **Right-clicking a tray temperature icon no longer fails after the menu was rebuilt** ([#205](https://github.com/wygodad/ghostdeck/issues/205), thanks **@AiM-lab-owl**) - after a language change or a changed setting the temperature icons could be left with a menu that no longer existed, and the app appeared to hang.

![A wrapped toast](images/v1370-osd-wrapped-toast.png)

- **Power test: the "machine was not idle" check scales with the processor** ([#146](https://github.com/wygodad/ghostdeck/issues/146)) - on a 12-thread machine a perfectly idle run could never pass the old fixed bar, so every report was flagged busy.
- **The Super Battery register is written through its mask** ([#170](https://github.com/wygodad/ghostdeck/issues/170)) - only the bits that mean something to the profile change; a board that keeps a flag of its own in the same register keeps it.

---

## Model database

**From 28 to 48 machines tested, from 148 to 156 models recognised.** Everything below reached your app through the signed model database as it happened, without waiting for a release.

**Promoted to tested:**

- **Vector A16 HX A8WIG (`15MMIMS1`)** ([#133](https://github.com/wygodad/ghostdeck/issues/133)-[#135](https://github.com/wygodad/ghostdeck/issues/135), thanks **@Matt99-sys**)
- **Sword 17 HX B14VGKG (`17T2EMS1`)**, curve verified ([#139](https://github.com/wygodad/ghostdeck/issues/139), thanks **@GalacticPasha**)
- **Crosshair 15 B12UEZ / B12UGSZ (`1583EMS1`)**, with fan RPM ([#142](https://github.com/wygodad/ghostdeck/issues/142), thanks **@VamiCLAY**)
- **Cyborg 15 B13WFKG / B2RWFKG / B2RWEKG (`15Q3EMS1`)** ([#97](https://github.com/wygodad/ghostdeck/issues/97), [#140](https://github.com/wygodad/ghostdeck/issues/140), [#146](https://github.com/wygodad/ghostdeck/issues/146), thanks **@parkisutama** and **@tenduo**)
- **Crosshair 17 HX AI D2XW (`17T4EMS1`)**, a new board, with fan RPM ([#148](https://github.com/wygodad/ghostdeck/issues/148), thanks **@SpeedPlayzz**)
- **Alpha 17 C7VF / C7VG (`17KKIMS1`)**, curve verified, fan RPM ([#152](https://github.com/wygodad/ghostdeck/issues/152), [#153](https://github.com/wygodad/ghostdeck/issues/153), thanks **@Liuwins**)
- **Thin 15 B12UCX / B12VE (`16R8IMS2`)** ([#159](https://github.com/wygodad/ghostdeck/issues/159), [#162](https://github.com/wygodad/ghostdeck/issues/162), thanks **@arcfybrr** and **@pushtamper-nice**)
- **Prestige 14 AI Studio C1UDXG (`14N2EMS1`)**, curve verified, fan RPM ([#156](https://github.com/wygodad/ghostdeck/issues/156)-[#158](https://github.com/wygodad/ghostdeck/issues/158), thanks **@gkyrios**)
- **Vector 17 HX AI A2XWHG (`17S3EMS1`)** ([#171](https://github.com/wygodad/ghostdeck/issues/171), thanks **@A7GoD**)
- **Summit E14 Flip Evo A12MT / Prestige 14 H B13U (`14F1EMS1`)**, curve verified, single fan ([#160](https://github.com/wygodad/ghostdeck/issues/160), thanks **@Acoustichayes**)
- **Stealth 16 AI+ B3WI / B3WH (`2631EMS1`)**, with the first Apex measurement ([#185](https://github.com/wygodad/ghostdeck/issues/185)-[#189](https://github.com/wygodad/ghostdeck/issues/189), thanks **@AiM-lab-owl**, joining **@SteppinStone**)
- **Pulse 17 AI C1VGKG / C1VFKG (`17T3EMS1`)**, a new board, curve verified ([#182](https://github.com/wygodad/ghostdeck/issues/182), [#195](https://github.com/wygodad/ghostdeck/issues/195), [#196](https://github.com/wygodad/ghostdeck/issues/196), thanks **@SorgZZ**)
- **Crosshair 18 HX AI A2XW (`1841EMS1`)**, a new board ([#183](https://github.com/wygodad/ghostdeck/issues/183), [#197](https://github.com/wygodad/ghostdeck/issues/197), thanks **@sw1n3flu80085**)
- **Cyborg A15 AI B2HWGKG / B2HWEKG (`15QLIMS1`)**, a new board ([#198](https://github.com/wygodad/ghostdeck/issues/198), thanks **@ondrapa150**)
- **Stealth A16 AI+ A3XWHG (`15FLIMS1`)** ([#199](https://github.com/wygodad/ghostdeck/issues/199), thanks **@Sagajaz**)
- **Stealth 18 HX AI A2XW (`1833EMS1`)**, a new board, curve verified ([#180](https://github.com/wygodad/ghostdeck/issues/180), [#202](https://github.com/wygodad/ghostdeck/issues/202), thanks **@funcompsition-hash** and **@SorgZZ**)
- **GE76 Raider 11U / 11UH / GP76 Leopard 11UG (`17K3EMS1`)**, curve verified, fan RPM confirmed against HWiNFO64 ([#200](https://github.com/wygodad/ghostdeck/issues/200), [#219](https://github.com/wygodad/ghostdeck/issues/219), thanks **@ezn24**)
- **Stealth 16 Studio A13VG (`15F2EMS1`)** ([#206](https://github.com/wygodad/ghostdeck/issues/206), thanks **@sevi-05**)
- **Raider 16 Max HX B2WJ (`2651EMS1`)**, a new board, curve verified, Apex recorded and measured ([#221](https://github.com/wygodad/ghostdeck/issues/221), [#225](https://github.com/wygodad/ghostdeck/issues/225), [#226](https://github.com/wygodad/ghostdeck/issues/226), thanks **@Giperzvuk**). A board trait is recorded with it: Silent lowers fan speed only, it does not cap power here.
- **Pulse A16 AI+ C3HWFKG (`15PKIMS1`)**, a new board, registration to tested in a day, curve verified, fan RPM ([#228](https://github.com/wygodad/ghostdeck/issues/228), [#229](https://github.com/wygodad/ghostdeck/issues/229), thanks **@Xakson**)

**New model, still experimental:**

- **Cyborg 15 C13WEO (`15T1EMS1`)** - curve verified, single fan, Apex value recorded for the Power test ([#173](https://github.com/wygodad/ghostdeck/issues/173)-[#175](https://github.com/wygodad/ghostdeck/issues/175), thanks **@Achillesfeel**)

**Verified curves and tachometers:**

- **Raider GE68 HX 14VIG / Vector 16 HX A13V (`15M1IMS2`)**: curve verified ([#138](https://github.com/wygodad/ghostdeck/issues/138), thanks **@dodi6161**)
- **Stealth GS66 12UE / 12UGS (`16V5EMS1`)**: curve verified ([#209](https://github.com/wygodad/ghostdeck/issues/209), thanks **@Themazin**)
- **Vector A18 HX A9WHG / Raider A18 HX A9WIG (`182LIMS1`)**: curve verified, fan RPM, and a third retail name, Raider A18 HX A9WJG ([#166](https://github.com/wygodad/ghostdeck/issues/166)-[#168](https://github.com/wygodad/ghostdeck/issues/168), [#172](https://github.com/wygodad/ghostdeck/issues/172), thanks **@bnjhdaskghsnlh** and **@UzaydaGezen**)
- **Katana GF66 11UE / 11UG (`1581EMS1`)**: fan RPM confirmed against HWiNFO64 ([#121](https://github.com/wygodad/ghostdeck/issues/121), thanks **@vlf1e**)
- **Katana GF76 11UC / 11UD (`17L2EMS1`)**: CPU fan RPM enabled ([#165](https://github.com/wygodad/ghostdeck/issues/165))

**Recipes corrected from owners' captures:**

- **Modern 14 B11MOU (`14D3EMS1`)**: Extreme writes the value the vendor's own software writes on this board ([#170](https://github.com/wygodad/ghostdeck/issues/170), thanks **@userman21-d**)
- **Alpha 17 C7VF / C7VG (`17KKIMS1`)** and **Stealth A16 AI+ A3XWHG (`15FLIMS1`)**: Super Battery no longer writes the battery-limiter register - the owners' captures show the vendor leaving it untouched on these AMD boards ([#151](https://github.com/wygodad/ghostdeck/issues/151), [#199](https://github.com/wygodad/ghostdeck/issues/199))
- **Crosshair 15 B12UEZ / B12UGSZ (`1583EMS1`)**: Super Battery recipe confirmed by a second owner's capture ([#154](https://github.com/wygodad/ghostdeck/issues/154), thanks **@SvinoSuper**, who joins the credit)

**Names, re-confirmations and credits:**

- **GF65 Thin 10UE (`16W2EMS1`)**: retail name and the first live capture of a G1-generation board; stays experimental ([#230](https://github.com/wygodad/ghostdeck/issues/230), thanks **@scorvus99**)
- **`1585EMS1`** gains two more retail names, Crosshair 16 A13V and Katana 15 B13VFK ([#190](https://github.com/wygodad/ghostdeck/issues/190), [#227](https://github.com/wygodad/ghostdeck/issues/227), thanks **@GabrielGby** and **@houstonmcknight790-byte**)
- **`15K1IMS1`**: third retail name, Cyborg 15 A13VE; **@qq588849** joins the credit ([#224](https://github.com/wygodad/ghostdeck/issues/224), [#220](https://github.com/wygodad/ghostdeck/issues/220), thanks **@DeimosCreator**)
- **`17L3EMS1`**: second retail name, Katana GF76 12UE ([#217](https://github.com/wygodad/ghostdeck/issues/217), thanks **@knyaz-ostrov**)
- **Katana 15 HX (`1587EMS1`)**: second retail name B14WFK; **@sensini82** and **@DRLOGIC01** join the credit ([#191](https://github.com/wygodad/ghostdeck/issues/191), [#192](https://github.com/wygodad/ghostdeck/issues/192), [#176](https://github.com/wygodad/ghostdeck/issues/176), thanks **@Osanosa**)
- **Vector 16 HX AI / Raider 16 HX AI A2XWHG / A2XWIG (`15M3EMS1`)**: renamed after a Raider owner's report, re-confirmed on firmware .304, unit spread recorded; **@H0tSTUff**, **@girfli** and **@STRIEH** join the record ([#136](https://github.com/wygodad/ghostdeck/issues/136), [#144](https://github.com/wygodad/ghostdeck/issues/144), [#207](https://github.com/wygodad/ghostdeck/issues/207), [#215](https://github.com/wygodad/ghostdeck/issues/215))
- **GF63 Thin 10U / 10SC / 10UC (`16R5EMS1`)**: a third retail name, and the first behavioural confirmation of the older G1 register generation; stays experimental ([#86](https://github.com/wygodad/ghostdeck/issues/86))

**Full changelog:** [1.37.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)
