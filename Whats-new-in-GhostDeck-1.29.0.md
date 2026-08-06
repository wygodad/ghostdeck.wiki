# What's new in GhostDeck 1.29.0

*2026-08-07 · [Download](https://github.com/wygodad/ghostdeck/releases/latest) · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)*

1.27 taught GhostDeck to receive model support without waiting for a release. 1.29 removes the two remaining delays: the app no longer waits a day to look, and it no longer waits for a restart to use what it found.

## Model updates arrive while the app is running

Until now a newly verified laptop reached you on a daily schedule and took effect the next time you started the app. Both are gone.

The signed model database is now checked **at every start**, **when you open the Models tab**, and from a **Check now** button that sits in Settings → System → Updates and in the footer of the Models tab. And when a newer database arrives it goes live immediately: the Models tab, the tier gate that hides writes on unverified boards, the fan RPM readout and the fan-curve layout all follow without closing anything.

That matters most in the case nobody notices until it bites: a **corrected register recipe**. A model promoted from experimental to tested can wait until tomorrow. A fix to bytes that are being written to your Embedded Controller should not.

Two things are worth knowing about how it behaves.

**It waits for a safe moment.** A profile switch is not one write, it is several, and a scene is more than a dozen. Swapping the register tables between two of them would mix addresses from two versions of the database in a single operation. So the app counts the writes it has in flight and holds the update until they finish, which in practice is a fraction of a second.

**It always waits for the fan-curve editor.** If you have the Fan curve tab open with the switch on, every point you drag writes to the controller from the layout the page loaded when you opened it. There is no safe instant during such a session, so the update parks itself and lands when you turn the switch off or leave the page. You are not told to restart, and nothing interrupts your editing.

The release check is untouched and still runs once a day, because it talks to the GitHub API, which allows 60 unauthenticated requests per hour per IP address. The model database is a static file on a content network with no such limit, which is exactly why it can be checked so much more often.

## More hardware confirmed

**MSI Katana 15 HX B14WEK** is now Tested, the **18th model confirmed on real hardware** by its owner ([#63](https://github.com/wygodad/ghostdeck/issues/63), [#64](https://github.com/wygodad/ghostdeck/issues/64), thanks @zajebistylukasz-beep). The per-scenario capture matched the shipped recipe byte for byte, the fan curve is verified on both fans, and the fan tachometers are live, so Status shows RPM for it.

If you were already running 1.28.0, you did not need this release to get that model. It reached you through the signed database, which is the whole point of the feature.

## Smaller things

- The **unassigned-hotkey placeholder** showed Polish text no matter which language you had picked. Settings → Hotkeys now says "(none)" in your own language.
- **Tray temperature colours** ship as brand cyan / amber / red instead of green / amber / red. The digits carry a dark outline, which lets the lighter set stay readable on a light and a dark taskbar alike. Colours you picked yourself are untouched; the "Default colours" button applies the new set.
- **Scene cards** keep a fixed gap under the scene name, so the chips no longer crowd it once a card carries two rows of them.

**Full changelog:** [1.29.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)
