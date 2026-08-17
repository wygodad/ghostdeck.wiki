# What's new in GhostDeck 1.35.0

*2026-08-17* · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md) · [Third-party notices](https://github.com/wygodad/ghostdeck/blob/main/THIRD-PARTY-NOTICES.md)

This release has two large changes underneath: the licence the code is published under, and the way the download is put together. There are two functional improvements as well, but the distribution change is the reason you are probably reading this page, so it comes first.

---

## You have to install this one by hand

**If you are on 1.34.0 and pressed Install, you saw a red "download failed" message and the release page opened instead.** Nothing is broken and your installed copy was not touched. Here is what happened.

The release file used to be called `GhostDeck.exe`. It is now **`GhostDeck-win-x64.exe`**. Your copy of 1.34.0 goes looking for a file by the old name, does not find it, and rather than guessing it stops and points you at the release page. That is deliberate, and it is the safe behaviour: the new build needs something your machine may not have yet, so replacing your working copy without asking would have been the wrong move.

**What to do, once:**

1. Install the **[.NET 8 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/8.0)** if you do not already have it. Many machines do, and Windows will offer the download if it is missing.
2. Download **`GhostDeck-win-x64.exe`** from the [releases page](https://github.com/wygodad/ghostdeck/releases/latest).
3. Close GhostDeck completely, from the tray icon.
4. To keep your existing shortcuts and startup entry working, rename the downloaded file to **`GhostDeck.exe`** and put it where the old one was.

Updates after this one install normally again. The new name only matters on the releases page: the updater replaces whichever file you are actually running, whatever you called it.

## Why the download went from 160 MB to 2.5 MB

GhostDeck used to carry the entire .NET runtime inside the executable. That is what made a small tray application a 160 MB download, and it meant every update pushed 160 MB down your connection to change a few hundred kilobytes of actual program.

It now uses the runtime installed on your system, the same way most Windows applications do. The download is about **2.5 MB**, roughly sixty times smaller, and updates are correspondingly quicker.

The trade is the one-time runtime install. It is a Microsoft component used by a great deal of software, and once it is there you will not think about it again.

---

## The licence is now GPL-3.0-or-later

GhostDeck releases through v1.34.x were published under the MIT licence for material the project had the right to license under those terms, and existing MIT grants to such material remain in effect. From v1.35.0 onward GhostDeck is distributed under **[GPL-3.0-or-later](https://github.com/wygodad/ghostdeck/blob/main/LICENSE)**.

**For ordinary use, the licence change does not restrict how you run GhostDeck.** You can use it at home or at work without asking anyone. It remains free, with no account, no telemetry and no paid tier, as it was before.

What changes is what happens downstream. Under MIT, material validly covered by that licence could be folded into proprietary software. Under the GPL people can still fork GhostDeck and even sell copies, but when they distribute a GPL-covered modified version they have to license it on the same terms and make the corresponding source available to whoever receives it. Improvements stay available rather than disappearing into someone's private build.

Project branding is handled separately from the code licence. The GhostDeck name is covered by the project's [trademark policy](https://github.com/wygodad/ghostdeck/blob/main/TRADEMARK.md), and the original logo, icons and other visual assets have their own [asset terms](https://github.com/wygodad/ghostdeck/blob/main/LICENSE-ASSETS.md). Forks are welcome and always were; what those documents prevent is a modified build presenting itself as the official one.

Official release binaries are digitally signed. Right-click the exe, Properties, Digital Signatures, and you should see *WYGODA DAWID FENIX INSPIRE*.

## Where the hardware knowledge came from

MSI does not document the registers this application writes to. Much of what GhostDeck knows about specific laptops was worked out by community projects that published their findings, and this release writes that down properly in **[THIRD-PARTY-NOTICES.md](https://github.com/wygodad/ghostdeck/blob/main/THIRD-PARTY-NOTICES.md)**.

It names the projects, the specific upstream files that were referenced, what hardware information was used from each, and when that information entered GhostDeck:

- **[msi-ec](https://github.com/BeardOverflow/msi-ec)**, a Linux kernel module for MSI laptop embedded controllers, for the EC register addresses, mode values and which firmware families they apply to. The keyboard-backlight and Fn/Windows swap maps were generated from its per-configuration blocks.
- **[MControlCenter](https://github.com/dmitry-s93/MControlCenter)** for the fan and temperature register layout, cross-checked against ours.

GhostDeck does not copy source files from either project; what it uses is the hardware mapping information they documented.

The file also separates two things that are easy to conflate: **where a mapping came from**, and **whether it has since been confirmed on real hardware**. A model verified by an owner in 2026 does not stop having been derived from someone else's research in 2025, and the notices say so.

Owners whose hardware reports resulted in a verified model are credited in the device table and the changelog.

---

## Also in this release

- **Any charge limit between 20 and 100 %**, instead of the three fixed steps. Intermediate values go through the same EC register as the 60 / 80 / 100 presets; the presets remain the values verified on real hardware, and some firmware may not honour every intermediate value exactly.
- **GhostDeck notices when something else changes the charge limit** - MSI Center, or another tool - and follows the hardware value instead of quietly disagreeing with it.
- The README banners are raster images now. The generator used to convert every letter into vector outlines, which put Windows font shapes into the repository; it draws to a bitmap instead, at twice the resolution.
- The weekly upstream comparison no longer treats two different battery-charge registers as interchangeable. The exemption never actually applied and could only have hidden a real mistake.
