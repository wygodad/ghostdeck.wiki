# What's new in GhostDeck 1.27.0

*2026-08-04 · [Download](https://github.com/wygodad/ghostdeck/releases/latest) · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)*

A small release with one structural change: **model support no longer waits for releases.**

## The model database updates itself

Until now the list of supported laptops - EC addresses, profile recipes, verified fan
curves - was baked into the exe, so every newly verified model reached you only with the
next release. From 1.27.0 the app also fetches that list as a **digitally signed data file**
on its existing daily check (same opt-out switch, same plain-download privacy footprint)
and uses it from the next start when it is newer than the built-in tables.

What that means in practice: when an owner's report verifies a new model or a fan curve,
the update can reach **every user within a day** - no reinstall, nothing to click.

Because this data drives EC writes, it is guarded in layers:

- the file is signed with a key that exists **only on the maintainer's machine** - the app
  embeds just the public half and refuses anything else (a compromised server or repo
  cannot produce an acceptable file);
- the signature is re-checked **on every launch**, not only at download time;
- an **older** file is never accepted, even correctly signed (no rollback);
- a structurally invalid file is rejected like a bad signature, and any failure quietly
  falls back to the built-in tables - a bad download can never break the app.

The only visible trace is deliberate and small: Settings → System → Updates shows the
database version in effect ("Model database"), plus one change-log line when a new database
arrives.

## Models

- **Modern 14 C12M promoted to Tested** ([#61](https://github.com/wygodad/ghostdeck/issues/61),
  thanks @ping-myildirim) - all three hardware checks confirmed on real hardware, and the fan
  curve is hardware-verified as a **single-fan board**
  ([#60](https://github.com/wygodad/ghostdeck/issues/60)): the test curve sits exactly at the
  shipped CPU table and the CPU fan RPM register is live. **17 models tested.**

*GhostDeck is an unofficial, independent project - not affiliated with MSI. "MSI" and
"MSI Center" are trademarks of Micro-Star International Co., Ltd., used descriptively.*
