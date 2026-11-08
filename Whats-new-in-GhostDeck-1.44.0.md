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

## Smaller things

- **Fan sweep findings** ([#299](https://github.com/wygodad/ghostdeck/discussions/299), thanks **@maestory**): "rising with every step" now appears only when every step really rose; a new line says when the top step adds nothing, for example "Fan 1 (CPU): no gain above 100 % (about 4960 rpm)"; the panel grows to fit all its lines, and the small chart next to the findings has its legend above the plot, so the lines no longer run through the labels at large display scales.
- **Two-table test on two-fan laptops** ([#310](https://github.com/wygodad/ghostdeck/issues/310), [#317](https://github.com/wygodad/ghostdeck/issues/317)): the test answers a question only single-fan laptops have, so on a model with two fans the start button opens a card first, with Cancel and Run anyway. A fan that switches off at 25 % now counts as a low reading, so such a run reads "follows table 1 only" / "follows table 2 only" instead of "fits none of the simple rules".
- **Backup WMI path, older laptops:** the GE66 Raider 10SF (thanks **@chopin312**) and the Delta 15 A5EFK (thanks **@FabioBros28** and **@SavAlexander**) passed the path test, so the fan-curve editor is open for them; the GF65 Thin 10SD / 10SDR / 10SE joins the path (thanks **@thangktv2**), and because that board has two EC lines the app now tells them apart by the laptop's own model name; the keyboard backlight works through the data blocks on the GF65 Thin 10UE (thanks **@scorvus99**); the firmware number is read from the MSI_Software block, so reports and issue forms on these laptops no longer say it is unknown; and the per-model extras (backlight, webcam, Fn/Win) are found again on this path, where the BIOS version inside the firmware string used to cut the model prefix short.
- **Model database 20261203**, 160 recognised and 58 tested: the Cyborg 15 C13WEO / C2WF is now tested (thanks **@SlikeynesIn480p** and **@Achillesfeel**), the Monster Tulpar T7 V25.1 joins as experimental (thanks **@mrhozudogru**), the Katana GF76 11UC / 11UD has its fan curve verified (thanks **@SHAFIJAN** and **@VictorNIK-ghost**), the Titan 18 HX Dragon Edition reads its fan speed from both bytes (thanks **@stream-posts-spec**), and further owners' captures added credits on the Sword 16 HX, GE66 Raider / GP66 Leopard, Raider GE66 12UGS, Katana 17 B12, Thin GF63 12VE, GF65 Thin 10UE, Vector 16 HX AI / Raider 16 HX AI and Crosshair A16 HX entries (thanks **@Allsoon**, **@hjka007**, **@Lukanlos**, **@bel5656**, **@xXSonicSoundsXx**, **@OpenFlameDmitry**, **@Kamiliukass**, **@raikohsan**, **@pumpkin-bot** and **@maestory**).
- **Settings → System:** the tray icon's left and middle button lists show all their actions at once instead of eight rows with the rest behind a scroll, and the *Open:* entries follow the tab order.
