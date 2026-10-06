# Automating GhostDeck with the CLI, links and the taskbar

*Your fan profiles, scriptable. One exe, twenty commands, `ghostdeck://` links, a jump list on the taskbar - endless combinations.*

Since v1.21 the same `GhostDeck.exe` that sits in your tray is also a **command-line tool**. No companion binary, no API keys, no daemon — arguments in, action out:

```powershell
GhostDeck.exe --profile Silent
```

Since v1.38 the same commands are also **links** (`ghostdeck://profile/silent`) and sit in a **right-click list on the taskbar**. This page shows what's under the hood and what you can build with it. The dry reference (every command, exit codes, the full JSON schema, the link grammar) lives in **[docs/CLI.md](https://github.com/wygodad/ghostdeck/blob/main/docs/CLI.md)**.

---

## The commands

| You type | You get |
|---|---|
| `--profile Silent` *(or Balanced / Extreme / SuperBattery)* | profile switch, incl. your assigned fan-curve preset |
| `--cycle` | next profile, in the order you set |
| `--fanboost on` / `off` / `on 300` | both fans at 100% / back to normal / full speed for 300 s |
| `--curve "Night quiet"` / `--curve auto` | apply a saved curve preset / back to stock fans |
| `--scene "Gaming"` | apply a saved scene - profile, curve, refresh rate, overlay, turbo, microphone and more in one go |
| `--refresh max` / `--refresh 60` | panel refresh rate |
| `--charge 80` / `--travel 7` | battery charge limit / charge to 100% for a week, then the limit returns |
| `--turbo off` / `--mic off` / `--kbd high` / `--brightness 40` | CPU turbo boost, microphone, keyboard backlight, screen brightness |
| `--overlay on` / `off` | gaming overlay |
| `--panic` | the safe-state reset: Fan Boost off, Balanced, fans auto |
| `--status` | the current state as JSON |

A dozen more (`--hdr`, `--touchpad`, `--webcam`, `--fnswap`, `--winlock`, `--diag`) are in the reference. Exit codes are script-friendly: `0` OK, `1` refused/failed, `2` bad usage.

## One CLI, two brains

The clever part is *who executes* the command:

- **App running?** The command travels over a local named pipe to the live instance and runs through the **exact same code paths as the UI** — same safety gates (model tier, experimental opt-in), same on-screen toast, same entry in the change history. Your script can't do anything the buttons can't. Since v1.38 this needs **no administrator rights at all**: the calling process only hands the command over, and the running app already has them. A plain terminal, a browser, a Stream Deck - none of them sees a UAC prompt.
- **App closed?** A one-shot mode loads your settings, applies the same gates, talks to the EC directly and exits. The EC needs administrator rights, so an unelevated caller gets **one** UAC prompt (as the app itself does when you start it). A scheduled task with *"run with highest privileges"* skips the prompt for unattended jobs.
- **App closed, but the command lives inside the app?** `--scene`, `--overlay`, `--winlock` and the Fan Boost timer only exist while GhostDeck runs. Since v1.38 they **start the app** and hand the command over, instead of answering "needs the app running". The app stays in the tray afterwards.

## Links: ghostdeck://

Every state-changing command is also a link, one to one:

| Link | Same as |
|---|---|
| `ghostdeck://profile/silent` | `--profile Silent` |
| `ghostdeck://scene/Gaming%20night` | `--scene "Gaming night"` (spaces as `%20`) |
| `ghostdeck://fanboost/on/300` | `--fanboost on 300` |
| `ghostdeck://refresh/max` · `ghostdeck://charge/80` · `ghostdeck://turbo/off` · `ghostdeck://mic/off` | the matching switch |
| `ghostdeck://panic` | `--panic` |

Where a link works: the **Run dialog** (Win+R), a **desktop shortcut**, a **browser bookmark** (the browser asks once whether to open GhostDeck, as it does for any such link), **AutoHotkey**'s `Run`, a **Stream Deck** *Open* or *Website* action. No path to the exe needed, no plugin. The registration lives in your own Windows user profile and needs no administrator; *Settings → System → ghostdeck:// links* switches it off.

Two things a link can't do, on purpose: print (`--status`, `--help`) and write files (`--diag`, the maintainer commands) - a web page must never be able to make GhostDeck write to your disk. A link the app cannot carry out (a scene that does not exist, say) answers with a GhostDeck card, because a link has no console to print into.

## The taskbar list

Right-click the GhostDeck button on the taskbar and a jump list opens: your profiles in the order you set, every scene, Fan Boost on / off and the panic reset. Each entry is one of the commands above, carried out by the running app. The button is there while the main window is open; **pin GhostDeck** (right-click the button → *Pin to taskbar*) and the list is one right-click away at any time, also through Win+Alt+<the button's position>. A pinned GhostDeck takes the icon style you chose in Settings.

## Recipes to steal

**🌙 Quiet nights, automatically.** Two Task Scheduler entries and your laptop minds its manners:
- 22:00 → `GhostDeck.exe --profile Silent`
- 07:00 → `GhostDeck.exe --profile Balanced`

**🎛️ Stream Deck as a fan console.** One key per profile, one for Fan Boost, a big red one for the panic reset. Either a *System → Open* action with `GhostDeck.exe --fanboost on`, or a *Website* action with `ghostdeck://fanboost/on` - the link needs no path and no elevation while the app runs.

**🔖 A bookmark bar for your laptop.** `ghostdeck://scene/Work`, `ghostdeck://scene/Gaming`, `ghostdeck://turbo/off` as browser bookmarks: scenes one click away while you are in the browser anyway.

**🎮 A game wrapper that cleans up after itself:**
```powershell
GhostDeck.exe --profile Extreme
Start-Process -Wait "C:\Games\game.exe"
GhostDeck.exe --profile Silent
```
Full power for the game, silence the moment you quit.

**📊 Poor man's watchdog.** `--status` returns JSON, so PowerShell can react to anything:
```powershell
$s = GhostDeck.exe --status | ConvertFrom-Json
if ($s.cpuTemp -gt 90) { GhostDeck.exe --fanboost on }
```
(For pure alerting, the built-in temperature alert does this without any script — but now you can also *act* on it your way.)

**⌨️ AutoHotkey, for the keyboard people:**
```ahk
^!F11::RunWait "C:\Tools\GhostDeck.exe --curve ""Night quiet""",, "Hide"
^!F12::Run "ghostdeck://scene/Gaming"
```

## The fine print

- Output is **English-only on purpose** — scripts shouldn't break when you change the UI language.
- `--scene`, `--overlay`, `--winlock` and the Fan Boost timer live in the running app; with the app closed they start it (v1.38).
- Writes on *experimental* models still require the in-app opt-in first — the CLI respects every safety decision you made in Settings.
- Up to v1.37 every launch of the exe asked for administrator rights, so a link or a jump-list entry would have meant a UAC prompt per click; since v1.38 only a real start of the app asks (TECHNICAL §77 explains the mechanism).

---

*Built something neat with it — a Rainmeter panel, a Home Assistant hook, a macro pad layout? Show it off in **[Discussions](https://github.com/wygodad/ghostdeck/discussions)**.* 👻
