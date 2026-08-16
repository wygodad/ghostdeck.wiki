# What's new in GhostDeck 1.34.0

*2026-08-16* · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md) · [Full page documentation](https://github.com/wygodad/ghostdeck/blob/main/docs/FAN-CURVE.md)

This is the largest single change the Fan curve tab has had. The curve itself did not change - the same six temperature points and six speed points per fan, the same presets, the same per-profile assignment. What changed is that there are now **four ways to look at it and grab it**, and one of them finally answers the question the editor never could: *does my laptop actually do what the curve says?*

---

## One curve, four views

The four sub-tabs are four views of the **same** numbers, not four features. Edit in any of them and the others already show it. Whichever one you used last is the one that opens next time.

### Chart - the editor, with everything it was missing

![Fan curve - Chart](images/v134-fan-curve-chart.png)

The familiar drag-the-points graph, now surrounded by things that used to require guessing:

- **The live operating point.** The bright dot sits at your current temperature, on the curve line, and its label says what the fan is really doing right now - percentage and RPM. Watch it move up the line as the machine warms.
- **Audibility zones.** Three faint bands behind the plot: below 30% barely audible, 30-60% audible, above 60% loud. They are indicative thresholds, not per-model measurements - they exist so you can see at a glance which part of your curve is the part you will hear.
- **Intent tiles** - Quiet, Balanced, Cool, Max. Each is derived from your own model family's factory curve, not invented: Quiet is the factory curve minus 12 points, Cool is plus 10, Max ramps to full speed by 70 °C. One click loads the shape; the tile matching your current shape stays lit until you drag something.
- **Comparison layers.** The chips above the charts draw the factory default and any of your saved presets as dashed lines over your curve - up to three at once. They only draw, they never change anything, so "how does my quiet curve compare to the factory one" is one click.
- **The points table.** One table under both charts: temperature, percentage, which audibility band that point falls in, and what MSI's default has at the same point. Hovering a row highlights that point on **both** charts. Click a percentage and type it - for people who would rather enter 62 than aim for it with a mouse.

Every one of these can be switched off; the page remembers what you chose.

### Equalizer - one fader per point

![Fan curve - Equalizer](images/v134-fan-curve-equalizer.png)

The same six points as vertical faders, one column per point, temperature underneath and the value on top. Drag them, or hover one and use the mouse wheel for single-point steps. The bands tint the tracks, so a fader sitting in the red is a point you will hear. A fader can never be dragged past its neighbours - the curve cannot dip, whatever you do to it.

### Deck - dials and a crossfader

![Fan curve - Deck](images/v134-fan-curve-deck.png)

The same points as rotary dials: the needle angle is the temperature of that point, the filled ring is the speed, and the faint mark inside each dial is where MSI's factory curve sits, so you can see how far you have moved from stock without leaving the view.

Under the dials is a **crossfader**. Pick a shape for pole A and one for pole B - the four intents, or any preset you saved - and the fader blends the entire curve between them, point by point. All the way left is pure A, all the way right is pure B, and everything in between is a real curve you can apply. "Quiet, but not quite that quiet" stops being trial and error.

### In action - what the fans really did

![Fan curve - In action](images/v134-fan-curve-in-action.png)

This view never edits anything. It answers a different question.

**The top card is your curve with the last hour of reality drawn over it.** One dot per reading: where the temperature was, and what the fan was actually doing at that moment. Newer dots are brighter. Hover one for its values, click to pin the label, or switch **Values** on to label them all at once. Dots sitting on the line mean the laptop is following your curve. Dots consistently above or below it mean the firmware has its own opinion - which is worth knowing before you spend an evening tuning points. Under the chart: what the machine is doing right now, and the range of the whole hour. On the right, the airflow indicator moves at the speed of your **real** fan duty, not an animation.

**The bottom panel measures how the fans answer commands.** More on that below.

---

## The fan sweep: a measurement, not a guess

Open **Show diagnostics** in the In-action view and you get **Run the sweep**. It holds the fans at 30, 45, 60, 80 and 100 % for six seconds each and writes down what the tachometers report at every step, plus how long each level took to settle.

Before it writes anything, it tells you exactly what it will write:

![The consent dialog before the sweep](images/v134-sweep-consent.png)

That is the whole philosophy of the app in one dialog. The sweep needs the custom-curve fan mode, which the Silent profile cannot hold (its power cap lives in the same EC register), so the test borrows Balanced for its duration and **puts Silent back when it finishes**. A second dialog names the exact register addresses it will write. Say no to either one and nothing changes - the laptop stays exactly as it was.

When it ends - normally, cancelled, or after an error - your curve, your fan mode and your profile all come back.

### What the numbers say, in words

Under the results table the app states what it found, in plain language and in your own language:

- whether each fan **followed the command** (and from what speed to what speed), or where it did not;
- whether a fan has a **floor** - "even at the lowest step it spun 3577 rpm, the laptop does not let this fan go slower than that" is a genuinely useful thing to learn about your own machine;
- whether the two fans are **wildly apart** at some step;
- whether any step was **slow to settle** (fans normally reach a new level in about a second);
- what the CPU temperature range was during the test, because a sweep at 45 °C and a sweep at 85 °C are not the same experiment.

These are **facts derived from the numbers, nothing else**. No advice, no guesses about causes, no "try again and report it". The same numbers always produce the same sentences, and a clean run says so in one line rather than saying nothing.

The thresholds behind each sentence - and why each one is where it is - are written down in [docs/FAN-CURVE.md](https://github.com/wygodad/ghostdeck/blob/main/docs/FAN-CURVE.md#8-how-the-findings-are-composed).

### Every run is kept

The last **30** sweeps are stored, listed by date and time. Pick an older one to look at it again or copy its report - and a report re-exported from history carries the firmware and app version **of that run**, not today's. A fan slowly losing speed over months is exactly the kind of thing a single run can never show, and now you have the raw material for it.

**Copy report** puts a plain-text report on the clipboard. Its body stays in English on purpose - these get pasted into issues and read by people who do not share your language - while the conclusions are appended in the language you use the app in, and are trivial to delete before pasting.

---

## Fifteen interface languages

![Settings - language](images/v134-settings-language.png)

Seven new ones: **日本語, 한국어, 中文（繁體）, Türkçe, Tiếng Việt, Bahasa Indonesia, Italiano** - alongside English, Polish, German, French, Spanish, Simplified Chinese, Portuguese (BR) and Russian.

Not a partial translation: every one of the app's 693 strings is translated in all fifteen, with no English fallbacks hiding in corners, and a check in CI refuses any change that leaves a gap. Native-speaker corrections are welcome as pull requests to `Core/Lang.cs` - one file, one line per string.

---

## A Wiki button on every release

![Updates tab with the Wiki button](images/v134-updates-wiki.png)

The Updates tab lists every release with its notes. Each entry now has a **Wiki** button next to Details, which opens the illustrated tour for that version - the page you are reading right now. The in-app note stays short and the long version has somewhere to live.

---

## The interface rebuild behind the scenes

Several pages were quietly coming apart while scrolling or resizing, and it turned out to be two measurable causes rather than sloppiness in one place. Both are fixed, and both are now written down so no future page inherits them.

**Labels did not scroll with the page.** The Windows text function this app draws every label with (`TextRenderer`) ignores the scroll offset the rest of the drawing uses - measured: with the page scrolled 150 pixels, shapes moved 150 pixels and text moved 6. So on a scrolling page the cards, charts and dots moved while every caption stayed exactly where it was, and nothing could stop content painting over the page header. The Report and Scenarios pages now draw their labels through a wrapper that carries the offset, and the new In-action view scrolls by moving its own geometry instead.

**A horizontal scrollbar appeared after clicking maximize and then restore** ([#9](https://github.com/wygodad/ghostdeck/discussions/9) - thanks @its475). Nothing was too wide - at the moment the bar was showing, the content overhung by exactly **0 pixels**. Resizing the contents of a page does not make Windows Forms re-evaluate that page's scrollbars, so the extent worked out while the window was maximized survived the restore. Switching tabs "fixed" it only because that path forces a fresh layout. Every hand-laid page now forces one itself.

Both are documented with their measurements in [docs/RENDERING.md §5.1](https://github.com/wygodad/ghostdeck/blob/main/docs/RENDERING.md).

---

## Smaller things

- **A keyboard shortcut Windows refuses no longer fails in silence** ([#92](https://github.com/wygodad/ghostdeck/issues/92)). When another running app already owns a key combination, Windows rejects it - the shortcut then did nothing at all, indistinguishable from a broken feature. Refused shortcuts now raise a notification once and are marked on their row in Settings → Hotkeys.
- **A fan spinning slower than its sensor can express** is no longer reported as ~9958 RPM ([#92](https://github.com/wygodad/ghostdeck/issues/92)). That register holds a divisor in a single byte, so the slowest speed it can state at all is 1874 RPM; below that, whatever is left in it is not a reading. Anything above 8000 RPM - well past the fastest fan ever logged on any model, 7206 - now shows as `--`. No reading beats a wrong one.
- **New installs default to the Ghost (light) icon.** Existing installs keep whatever you chose.
- **Scene cards** breathe: the setting pills take their height from the font instead of a fixed size, so the text no longer touches their edges at any display scaling.

---

## Model database

- **MSI GE66 Raider / GP66 Leopard (`1543EMS1`)** finally gets its Balanced profile right ([#52](https://github.com/wygodad/ghostdeck/issues/52), thanks **@krystian-pytlik**). Our Balanced sat at a fixed 30 W power limit - the same as Silent - while MSI Center's Balanced held a moving 57-71 W, even though both write the same profile bytes. The owner's per-scenario dump had exactly one configuration byte that differs between the vendor's Silent and its Balanced, and a one-off test build confirmed it by measurement: the limit became dynamic, settling at 55 W under load. GhostDeck now writes that byte with the vendor's own values on this board.
- **MSI Creator M14 A13VE (`14P1IWS1`)** added as experimental ([#91](https://github.com/wygodad/ghostdeck/issues/91), thanks **@otherpartsoftheworld-spec**) - a firmware that appears in no register map anywhere, ours or upstream's.

Both reach your app through the signed model database, without waiting for an app update.

**Full changelog:** [1.34.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)