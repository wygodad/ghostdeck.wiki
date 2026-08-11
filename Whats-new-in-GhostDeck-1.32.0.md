# What's new in GhostDeck 1.32.0

*2026-08-11 · [Download](https://github.com/wygodad/ghostdeck/releases/latest) · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)*

Two threads meet in this release: a bug report about the wrong screen being retuned, and an investigation into why a freshly installed Windows shows "unsupported". Both ended with the app understanding its environment better - and saying so.

## Refresh controls follow YOUR panel

With an external monitor set as **primary**, every refresh-rate control used to act on that monitor: the Power card listed the HP screen's 50/59/60 Hz instead of the panel's 60/240, and a scene or the AC/battery auto-switch would happily retune the wrong display ([#69](https://github.com/wygodad/ghostdeck/issues/69)).

Now every control resolves the **built-in panel** first: among the active display paths, the one whose connector is *embedded* (internal / eDP / LVDS) names the device, freshly on every call so docking cannot stale it. Only when no internal panel is active (lid closed, desktops) does the primary display take over - and the card says which case you are in:

![The Display card names the display it controls](images/v1320-settings-power-display.png)

The card and the Scenarios rate brick also follow **display-mode switches live** - dock, undock, "second screen only", back again - instead of waiting for an app restart.

## Scenes remember which display their rate was for

A rate stored in a scene now carries the **identity of the physical display** it was chosen for. Windows gives every monitor a stable identifier (`monitorDevicePath` - it encodes the panel maker and model from EDID plus the connector it sits on), and the scene editor stamps it next to the Hz value whenever you set the row. When the scene runs, the rate is applied only if the display being controlled is *that* display - otherwise it is skipped and the rest of the scene continues.

In practice: a scene saved with "60 Hz" while only your external monitor was active will never drop your laptop panel to 60 Hz after you unplug - and a panel scene will not retune an external screen in second-screen-only mode. Scenes saved by older versions have no identity yet; open and save them once to bind it. The same identifier stays valid across reboots and re-plugs of the same port; move the monitor to a different port and the scene simply skips its rate until you re-save it.

## "Unsupported" finally says why

One generic message used to cover completely different situations. The startup probe now tells them apart, on the OSD and in the logs:

- **MSI WMI interface is not registered** - the fresh-Windows case: Windows lacks the MSI schema and the class GhostDeck talks to does not exist. The message points to the fix (install MSI Center **once** - it can be uninstalled afterwards).
- **Interface present but refused by this firmware** - the [#48](https://github.com/wygodad/ghostdeck/issues/48) case.
- **Access denied** - run as administrator.
- **A momentary WMI failure** - now retried automatically for about half a minute; one hiccup at logon no longer leaves the app dead until a restart. When the retry succeeds, the app comes alive by itself.
- **Unknown model** - the only case that really means "unsupported".

Hard startup failures are recorded in `errors.log`, and the diagnostic package (Settings → System → Save diagnostics, or `--diag`) gained **`wmi-interface.txt`**: the probe verdict, whether the schema is registered and where Windows says it comes from, the schema file's version and signer, and the ACPI-WMI devices - the questions that used to take a round of scripts per report, answered from one zip.

## Where the interface comes from (the #56 story)

A clean Windows install on an MSI laptop does not have the `MSI_ACPI` class at all. The class description (schema) is not in the firmware - MSI ships it only with its own software, as a small signed file that arrives with MSI Center. That is why [discussion #56](https://github.com/wygodad/ghostdeck/discussions/56)'s reporter saw "unsupported" after reinstalling Windows, and why installing MSI Center fixed it instantly.

The dependency is now documented end to end - with measurements showing that MSI Center does **not** need to run, and that a **one-time installation is enough** (the schema survives uninstalling every MSI package, and even MSI's own cleanup tool): **[docs/MSI-WMI-SCHEMA.md](https://github.com/wygodad/ghostdeck/blob/main/docs/MSI-WMI-SCHEMA.md)**.

## Model database

- **`158NIMS1` now names both machines MSI ships that board in: Bravo 15 C7V and Katana A15 AI B8VG** ([#80](https://github.com/wygodad/ghostdeck/issues/80), thanks @Lofre) - and gained live fan-RPM addresses (`0xC9`/`0xCB`). Reaches every install through the signed model database, no update needed.
- The report forms gained an optional **"Actual model (if different)"** field for exactly this situation.
