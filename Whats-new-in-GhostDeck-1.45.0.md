# What's new in GhostDeck 1.45.0

*2026-11-11* · [Full changelog](https://github.com/wygodad/ghostdeck/blob/main/CHANGELOG.md)

> **Missed 1.44.0?** It came out on 2026-11-08: the **Dashboard**, a tab you build yourself from widgets on a grid (profiles, temperature and fan rings, the fan curve with its live operating point, scenes, quick toggles, memory, the charge limit), and opt-in **anonymous statistics** that show what other GhostDeck users run: popular widgets and their ratings, a Statistics view with a dot map of the world, and a Community tile. The full tour is **[here](Whats-new-in-GhostDeck-1.44.0)**; everything in it is in this version too.

1.44.0 let you decide **where** the widgets stand. 1.45.0 lets you decide **what each of them looks like and shows**, puts the same widget on the Dashboard several times, and adds three new ones.

![A Dashboard built from copies of widgets with their own settings](images/v1450-dashboard-custom.png)

## Widgets have their own settings

Hover a tile, click the **⋯** in its corner and pick **Settings…**. A card opens with the widget on it, painted by the same code as on the Dashboard, and the picture follows every change at once. Nothing on the Dashboard moves until you press Save, and *Defaults* puts the widget back as it comes.

![The tile menu with Settings and Duplicate](images/v1450-tile-menu.png)

What you can set depends on the widget:

- **Temperature, fan and CPU usage rings:** the colour of the dial (twelve colours, or the default that follows the value), a segmented or a continuous dial, your own label and its colour. Temperature rings also have a scale (say 30 to 100 °C) and two warning thresholds, each with its own colour; the fan rings have the RPM line under the dial. The CPU usage ring now turns red from 90 %, and *No warnings* switches any of this off.
- **CPU clock:** MHz or GHz.
- **Fan curve:** which of the two lines to draw and their colours, and the trail of the last minutes with its colour.
- **Memory and disks:** which rows, the colour of the bars.
- **Every widget with a title:** your own label.

The Community tile is the one widget with nothing to set.

![The settings card of the CPU temperature ring](images/v1450-widget-settings.png)

An empty field means the default, shown in grey, so you always see what you would get. A number out of range marks its field red and the card does not save until it is fixed.

## The same widget, several times

**Duplicate** in the ⋯ menu puts a copy right after the original, with the same settings and size; the catalogue's **Add** works for a widget that is already there too. Every copy has its own settings, and a Dashboard holds up to 200 widgets in all. Two CPU temperatures, one small in teal and one large in orange with a narrower scale, are simply two tiles.

That pairs with a new **Show** list in four widgets. **Profiles** can show only the profiles you tick, **Quick toggles** only some switches, **Scenes** only some scenes, **Memory and disks** only some rows. A widget with a single profile or a single switch fits one cell of the grid, so a Silent button, a Balanced button and a Fan Boost switch can each be a tile of their own, wherever you want them.

## New looks: Scenes and the Charge limit

**Scenes** come in three looks now (*Layout* in the widget's settings). The **list** is the one you know. **Tiles** give each scene a large icon and its name, with the profile as a coloured line at the bottom. **Buttons** are compact pills with the profile as a dot, and fit twice as many scenes. Tiles and buttons also come in a wide 4x1 size. A scene name too long for one line takes a second one, and three dots only when two lines are not enough.

![Scenes as a list, as tiles and as buttons, in several sizes](images/v1450-scenes-looks.png)

![The settings card of the Scenes widget](images/v1450-scenes-settings.png)

The **Charge limit** has three looks as well: the **segments**, a **battery bar** that shows the charge of the moment with a mark at the limit, and a **single cell** that steps to the next value on a click.

![The settings card of the Charge limit with its three looks](images/v1450-charge-settings.png)

## Three history widgets

**Temperature history**, **Fan target history** and **Fan speed history** are the charts of Status → History, as widgets. Each draws the last 5, 15, 30 or 60 minutes with a line for the CPU and one for the GPU; you choose the range, which lines to draw and their colours. They come wide (4x2) or square (2x2).

![The three history widgets, wide and square, with their settings changed](images/v1450-history.png)

Move the cursor over a chart and it shows the moment and the values there, as the Status charts do. A gap in a line is a reading that was not there: a graphics card that slept, or the laptop itself.

![The reading at the cursor](images/v1450-history-pointer.png)

These widgets add **no read of the hardware**. GhostDeck already keeps the last sixty minutes of these readings in memory while it runs, one sample every three seconds, for the History view; the widgets draw from that. The history is never written to disk and starts empty at every launch, so a chart fills up as time passes.

![The settings card of a history widget](images/v1450-history-settings.png)

## Layouts with names, and files to share

**Edit layout → Layouts…** keeps the Dashboard of the moment under a name (up to twelve), loads one back from the list, and writes a layout to a `.json` file or reads one. After a load, **Undo the load** brings back the layout you had. A widget's settings card does the same for the style of that one widget: *Export style…* and *Load style…*.

![The Layouts card](images/v1450-layouts.png)

A file holds **data only**: widget types, sizes and settings, your own labels among them. There is no code in it, no path and nothing about your computer. GhostDeck reads a file whole before it changes anything, and a file that fails any check changes nothing at all. A pick of scenes made on another computer names scenes of that computer: when none of them is on yours the widget shows all your scenes, and when some are it shows those. The format is described in [DASHBOARD-FILES.md](https://github.com/wygodad/ghostdeck/blob/main/docs/DASHBOARD-FILES.md).

## A catalogue that shows what is still to add

The **Add widget** panel in edit mode and the **Catalogue** view now list the widgets you have **not added yet** first, under their own caption, and the ones already on the Dashboard after them. A widget that is there carries a badge with a tick and the number of copies, and its Add button is an outline; the filled buttons are the ones still to add.

![The Add widget panel in edit mode](images/v1450-catalog-panel.png)

![The Catalogue view](images/v1450-catalog.png)

## Under the hood

- **How often the Dashboard refreshes** is yours to pick in edit mode: 1.5, 3 or 5 seconds. Slower means fewer reads of the controller while the tab is open (40, 20 or 12 a minute).
- **Memory no longer grows with the layout.** The tab keeps pictures only of the part the window shows, so a Dashboard of two hundred widgets costs what one screenful costs.
- **A settings file that cannot be written is said.** When Windows refuses to write `settings.json` (a full disk, a locked file), a card says so with the system's reason. Before, a change made in that state worked until the app closed and was gone at the next start.

## Smaller things

- **8 columns on a new installation.** The Columns switch in edit mode starts at 8; an existing installation keeps what it has.
- **Cards on low screens.** A card taller than the screen is drawn smaller, and a long list inside a card goes on pages, so Save and Cancel stay in reach.
- **Statistics:** with copies allowed, the weekly report names each widget type once and carries none of a widget's settings. The Statistics view has a **Refresh** button, and the map and the countries list now point at each other.
- **Fan sweep:** when the controller holds a fan at one value through every step, the findings say so instead of calling the run clean ([#329](https://github.com/wygodad/ghostdeck/issues/329), thanks **@SorgZZ**).
- **Backup path (model database 20261207):** the **GF63 Thin 9SC** joins the older laptops GhostDeck reaches through the device's data blocks, and its owner's path test passed: every profile read back as written, Super Battery at 42 % of Extreme's work ([#344](https://github.com/wygodad/ghostdeck/issues/344), thanks **@Heroofdarkness7788**). The **GF63 Thin 10U / 10SC / 10UC** joins the same path; profile switching unlocks there after the path test ([#345](https://github.com/wygodad/ghostdeck/issues/345)).
- **Models:** the Crosshair A16 HX D7W / D8W ([#341](https://github.com/wygodad/ghostdeck/issues/341), thanks **@dennyblr1-hash**), the Vector A16 HX A8WIG / A8WHG ([#342](https://github.com/wygodad/ghostdeck/issues/342), thanks **@CollKamm**) and the Stealth 14 Studio A13VF / A13VE ([#343](https://github.com/wygodad/ghostdeck/issues/343), thanks **@kalenwilson87-lab**) each have another owner's report behind them.
