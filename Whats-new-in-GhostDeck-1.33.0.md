# What's new in GhostDeck 1.33.0

*2026-08-12* · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

## Travel mode for the charge limit

![Travel mode, not active](images/v133-travel-off.png)

If you keep a daily charge limit (60% or 80%) to spare the battery, every trip used to be the same ritual: lift the limit the night before, charge to full, then remember to bring the limit back a week later - usually you don't. Travel mode is that ritual in one click: pick the length (3 / 7 / 14 / 30 days), press **Start travel mode**, and the battery charges to 100%.

![Travel mode, active](images/v133-travel-on.png)

After the chosen number of days the previous limit returns **on its own**, and the return is built to survive real life:

- The days are counted as full days from the moment you start, not calendar midnights - "1 day" started at 23:50 does not end ten minutes later.
- If the laptop was off when the date passed, the revert catches up at the next start (a tray balloon tells you it happened). Even a one-shot CLI call catches it up.
- Any manual limit change - the Settings segments, the Scenarios brick, a scene you run yourself, the CLI - cancels the pending return: you took over, the app respects that. The cancellation is recorded in the change log.
- Scenes applied automatically (schedule, battery rules) do NOT defeat an active trip: their charge-limit field is skipped until the trip ends.
- The **?** bubble next to the row explains all of this inside the app.

Scripts and scheduled tasks get the same power: `GhostDeck.exe --travel 7` (1-90 days) and `--travel off`.

A companion fix shipped with it: the charge limit is now re-applied after every wake from sleep or hibernation - some boards could silently lose it.

## SSD temperature alert

![Settings - Notifications](images/v133-settings-notifications.png)

Status and the overlay have shown per-disk temperatures for a while; now the app can watch them for you. Opt in under **Settings → Notifications**, pick a threshold (55-80 °C, default 70), and when the hottest drive stays above it for 30 seconds you get the same OSD + tray notification pair as the CPU/GPU alert, with a 5-minute cooldown - a long file copy is one alert, not a siren.

The readings come from Windows storage APIs (S.M.A.R.T. / NVMe health log), not the EC, so this works on **every** machine, including models GhostDeck cannot control.

The Notifications card also grew up alongside: the CPU/GPU alert, the SSD alert and the OSD time are visually separated groups now, and a **Restore defaults** button puts the whole card back to stock.

## Smaller things

- **Tray temperature icons:** when the discrete GPU is asleep and reports no temperature, its icon shows `--` instead of disappearing - a vanishing icon read as a bug and made the other tray icons jump around.
- **Settings → Power** shows the travel row's state live even when it changes from the CLI, a scene or the expiry itself.

**Full changelog:** [1.33.0](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)
