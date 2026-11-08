# What's new in GhostDeck 1.44.0

*2026-11-08* · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

> **Missed 1.43.0?** It came out on 2026-10-30: the **two-table fan test** that measures which fan-curve table your firmware follows, an experimental switch for **single-fan laptops** that writes the curve into both tables, and after a game a view of **how even the frames were**, with an FPS snapshot key and a low-FPS alert. Its tour is **[here](Whats-new-in-GhostDeck-1.43.0)** - everything in it is in this version too.

## The Dashboard: your own screen, built from widgets

GhostDeck's pages were laid out by the app. The new **Dashboard** tab is laid out by you. It is a grid of widgets: the four profile tiles, CPU and GPU temperature rings, CPU and GPU fan rings with RPM, CPU usage and clock, the fan curve with its live operating point, your scenes, the quick toggles, memory and disks, the charge limit, and the Community tile described below.

![The Dashboard with the shipped layout and the Community tile](images/v1440-dashboard.png)

**Edit layout** frames every widget. Drag a card to move it, the pill in its corner cycles through the sizes the widget allows (a ring is 1x1 or 2x2, the fan curve 2x2 or 4x2), the cross removes it, the panel on the right adds one, and *Restore default* brings the shipped layout back. A **Columns** row picks how dense the grid is: Auto follows the window width, or 4, 5, 6 and 8 columns if you like your tiles small. The layout is saved as the order and the sizes only, so it reflows by itself when the window gets narrower, and a widget that a newer version adds stays in place as a grey card if you ever go back.

![Edit mode: frames, size pills, the Columns row and the panel](images/v1440-dashboard-edit.png)

Outside edit mode every tile shows a small **⋯** while the cursor is on it, with a menu: details and rating, the next size, remove, edit the layout.

![The tile menu](images/v1440-dashboard-tile-menu.png)

The fan curve widget shows the operating point of each fan with a bubble, `64°C · fan 60%`, and the last three minutes as a trail of amber dots along the curve, the way the Fan curve page's *In action* view does. The quick toggles carry the Scenarios page's icons. The Dashboard is now the first tab and the one GhostDeck opens on; Settings → General brings Scenarios back as the start tab.

Under the hood the tab is one painted surface: no child windows, and a 1.5 second tick that repaints only the widgets whose value changed. A dozen widgets cost the machine what one page used to.

## Catalogue, the widget card and ratings

The header of the tab switches between three views. **Catalogue** shows every widget as a card: its picture painted by the same code as on the Dashboard, a description, five stars and an Add button. Click a card, a tile's ⋯ or a row of the edit panel and the **widget card** opens: the widget itself, the description, your rating and, when the statistics are on, how the community rates it and how many dashboards carry it.

![The Catalogue view](images/v1440-dashboard-catalog.png)

![The widget card of the CPU temperature ring](images/v1440-dashboard-widget-card.png)

Your ratings go out with the weekly report described next, so with the statistics off a star first asks whether to turn them on. The same star again clears a rating.

## Anonymous statistics: one small report a week, and what you get back

GhostDeck never sent anything about your machine. It still does not, unless you say so. About half a minute after a start a card asks once whether you want to **share anonymous usage statistics**: what is sent, what is never sent, what you get back, and a button that shows the exact report as it would go out now. Closing the card is a no, and it never comes back; the switch, *What we collect* and *Show what will be sent* live in Settings → System.

![The consent card](images/v1440-stats-consent.png)

The report is one small file a week: the app version, the language, the board family, the Windows version, the screen scale, which features you use, which widgets are on your Dashboard and how you rate them, how often you switch profiles and the share of time in each, and your CPU and GPU model. It holds **no identifier, no address, no names, no file or game names**. The country is read by the server from the connection at the moment of sending, and the address is not kept; there is nothing in the report to tell two laptops of the same model apart or to tie two weeks of the same laptop together. *Show what will be sent* lists it as readable tiles or as the raw JSON, coloured.

![What will be sent: the readable tiles](images/v1440-stats-report.png)

![What will be sent: the JSON tab](images/v1440-stats-report-json.png)

What comes back is a weekly summary that the server **signs**; the app checks the signature before it shows a single number, so nobody can feed it made-up results. The first report goes out right after you agree, the summary is refreshed every few hours and when you open the Statistics view, so the first numbers show up within hours of the release, not a week later. With the statistics on, the catalogue sorts **Popular / A-Z**, marks the three most placed widgets, and shows each widget's average rating, its votes and "in X % of dashboards".

## Statistics: what the community uses, on a map

The **Statistics** view puts the summary on one page: active installs this week with the change against last week, how many widgets a dashboard typically has against yours, the most placed widget and the fastest rising one, 26 weeks of installs as bars, a **dot map of the world** with the countries list, and the languages and laptop models people run. The view enters with a short motion and answers the mouse: hover a bar for its week and count, a country for its name. Countries with only a few installs are left out on purpose, so nobody is a dot of their own.

![The Statistics view on sample numbers](images/v1440-dashboard-stats.png)

The **Community tile** (4x1 or 4x2) brings the four headline numbers, and on the taller size the bars, onto the Dashboard; a click opens the view. It is listed in the catalogue only while the statistics are on. The numbers in these pictures are a built-in sample; `GhostDeck.exe --stats-demo` shows the same sample in your own copy, so you can look at the views before the server has a week worth showing.

The mechanism, field by field, is in [TECHNICAL.md §87](https://github.com/wygodad/ghostdeck/blob/main/docs/TECHNICAL.md); the short version is in the [FAQ](https://github.com/wygodad/ghostdeck/blob/main/docs/FAQ.md#what-does-ghostdeck-send-and-why-anonymous-statistics).

## Fan sweep: it tells you where your fans stop

The fan sweep (Fan curve tab → **In action** → **Curve in action - fan sweep**) holds the fans at fixed levels and measures the real rpm. Two changes to what it says:

- **"Rising with every step" only when it is true.** If two steps came out about the same, the summary now says the fan follows its command, without claiming it rose every time.
- **A new line when the top step adds nothing.** On some laptops the fan curve stops at 100 % and 150 % gives no more speed. The sweep now says so directly, for example *"Fan 1 (CPU): no gain above 100 % (about 4960 rpm)"*. On those laptops, Fan Boost is the way to full speed: it is a separate switch that runs the fans at the controller's maximum and ignores the curve while it is on.

![The fan sweep on a Crosshair A16 HX: both fans stop gaining above 100 %](images/v1440-fan-sweep-no-gain.png)

The result panel also grows to fit every line, so the temperature line and the summary are never cut off at large display scales or in longer languages, and the small chart next to the findings has its legend above the plot, so the lines no longer run through the labels.

Thanks to **@maestory**, whose sweep on a Crosshair A16 HX showed both ([discussion #299](https://github.com/wygodad/ghostdeck/discussions/299)).

## Two-table test: a note on two-fan laptops, and fans that stop

The two-table test (Report → **Two-table test**) answers a question only **single-fan** laptops have: which of the two fan-curve tables that one fan follows. On a laptop with **two fans** each fan follows its own table, and the model database already says so, so a run there cannot add anything. The test stays available on every laptop and the button looks the same as before, but on a two-fan model a click now opens a card first: the test is meant for single-fan laptops and will not give new values on this one, with **Run anyway** and **Cancel**. The Fan curve page (**In action** → diagnostics) shows the same card.

![The card the two-table test shows on a two-fan laptop](images/v1440-two-table-twofan-card.png)

The verdict also reads stopped fans correctly now. Many fans switch off completely at low duty, so a pair at 25 % can read **0 rpm**. The test took that for a missing reading and said the readings "fit none of the simple rules"; a stopped fan now counts as a low reading, so such a run reads "follows table 1 only" / "follows table 2 only" as it should.

Both changes came from reports in [#310](https://github.com/wygodad/ghostdeck/issues/310) and [#317](https://github.com/wygodad/ghostdeck/issues/317) (thanks **@dodi6161** and **@alinayzIr**).

## Backup path: keyboard backlight on the GF65 Thin 10UE, and more laptops

On the older laptops that GhostDeck reaches through the backup path (the device's data blocks), profiles and the fan curve already worked; now the **keyboard backlight** does too on the **GF65 Thin 10UE**. Its owner found the box that holds the backlight level by watching it change with the Fn backlight key, so GhostDeck's backlight control (off / low / mid / high, also from the tray and the hotkey) works there. Like the profiles, it unlocks once the path test has passed on the machine. Other laptops on this path get it once their owners show the same box.

The same report also fixed a bug: on this path the firmware name carries the BIOS version (for example `16W2EMS1 (BIOS E16W2IMS.105)`), and the dot inside it cut the model name short, so per-model features could not find the laptop. Both came from [#230](https://github.com/wygodad/ghostdeck/issues/230) (thanks **@scorvus99**).

The **GF65 Thin 10SD / 10SDR / 10SE** joins this path too. Its board also carries the GF65 Thin 9SE / 9SD, so the app could not tell the two apart and showed the laptop as unsupported. It now reads the firmware number from the laptop's data blocks and, if the number is not there, goes by the model name Windows reports. Reports and issue forms show that number too, instead of "unknown". Profile switching unlocks once the path test has passed, as on the other laptops here ([#339](https://github.com/wygodad/ghostdeck/issues/339), thanks **@thangktv2**).

And two laptops passed the path test, so the fan-curve editor is open for them: the **GE66 Raider 10SF** ([#303](https://github.com/wygodad/ghostdeck/issues/303), thanks **@chopin312**) and the **Delta 15 A5EFK** ([#48](https://github.com/wygodad/ghostdeck/issues/48), thanks **@FabioBros28** and **@SavAlexander**).

## Smaller things

- **Model database 20261203**, 160 recognised and 58 tested: the Cyborg 15 C13WEO / C2WF is now tested (thanks **@SlikeynesIn480p** and **@Achillesfeel**), the Monster Tulpar T7 V25.1 joins as experimental (thanks **@mrhozudogru**), the Katana GF76 11UC / 11UD has its fan curve verified (thanks **@SHAFIJAN** and **@VictorNIK-ghost**), the Titan 18 HX Dragon Edition reads its fan speed from both bytes (thanks **@stream-posts-spec**), and further owners' captures added credits on the Sword 16 HX, GE66 Raider / GP66 Leopard, Raider GE66 12UGS, Katana 17 B12, Thin GF63 12VE, GF65 Thin 10UE, Vector 16 HX AI / Raider 16 HX AI and Crosshair A16 HX entries (thanks **@Allsoon**, **@hjka007**, **@Lukanlos**, **@bel5656**, **@xXSonicSoundsXx**, **@OpenFlameDmitry**, **@Kamiliukass**, **@raikohsan**, **@pumpkin-bot** and **@maestory**).
- **Settings → System:** the tray icon's left and middle button lists show all their actions at once instead of eight rows with the rest behind a scroll, and the *Open:* entries follow the tab order.
