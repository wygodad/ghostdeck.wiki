# What's new in GhostDeck 1.36.0

*2026-08-24* · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

One feature release: fan-curve speeds above 100 %.

---

## The speed scale now ends at 150 %

The fan-curve editor used to cap every speed at 100 %. That cap was ours, not the hardware's: MSI Center's own Advanced sliders go up to **150 %**, MControlCenter hard-codes the same 150 % maximum for every model it supports, and some boards even ship factory values above 100. We proved it on the project's reference GE78HX by watching the EC while MSI Center saved a 150 % slider: the byte lands in the curve table as `0x96` (150), and the fans audibly spin past their "100 %" level when it applies.

So from this release the editor's scale ends where the vendor's does:

![Fan curve at the 150 % scale](images/v1360-fan-curve-150.png)

- **All four views** (Chart, Equalizer, Deck, In action), the points table and the presets take the full range - the axis now runs to 150 %.
- **Live fan readings above 100 % show as themselves.** A boost reading like 120 % used to be displayed as 100 %; now you see the real number, on the chart's operating point and everywhere else.
- **The fan sweep gains a 150 % step** on these boards, so the duty → rpm table it measures covers the range above "full speed" too.

## What deliberately did not change

- **Built-in presets and the intent tiles never exceed 100 %.** The range above is reached only when you drag a slider there yourself - nothing quietly speeds your fans up.
- The ceiling is **per model in the signed database** (150 % wherever a curve is supported today), so if any board ever proves to misbehave it can be lowered with a database update, no release needed.

## The Prestige 16 Studio / Summit E16 Flip gets the curve editor

This board ships a factory top slider of a genuine **130 %** - above the old cap, which is exactly why its curve editor stayed off until now: a capped editor would have shown that 130 as 100 and written the downgrade back on Apply. With the scale raised, the editor turns on for `1594EMS1` (marked unverified until a full tracer run).

---

*Requests that led here: [#43](https://github.com/wygodad/ghostdeck/issues/43), [#115](https://github.com/wygodad/ghostdeck/issues/115), [#129](https://github.com/wygodad/ghostdeck/issues/129).*
