# What's new in GhostDeck 1.41.0

<!-- DRAFT, not published: the date, the "Missed 1.40.0?" teaser, the intro and the other sections (Models tab, model database) are added at release. -->

---

## When Windows stops answering the hardware readings

GhostDeck reads the temperatures and fans through a Windows service every few seconds. Now and then that service does not answer for a while: after sleep, or when Windows restarts it. A single missed reading changes nothing. Until now, a longer gap left the **last numbers frozen on screen**: the tray icons and the overlay kept showing the old temperatures as if they were live.

Now, when the readings have been missing for **more than 10 seconds**, every place that shows them says so. The tray temperature icons show a dash in a faint colour. The SSD icon has its own reading and stays live.

![The tray temperature icons: before, the last values stayed; now a dash until the readings come back](images/v1410-hw-lost-tray.png)

The gaming overlay shows a dash for the CPU and GPU temperatures, the fan speeds and the curve target. Everything that does not come from the controller (FPS, loads, clock, memory, battery, SSD) keeps updating.

![The overlay with working readings and with the readings lost](images/v1410-hw-lost-overlay.png)

Status shows dashes in the temperature and fan rings and one line that says what happened and that the values come back on their own.

![Status while the hardware readings are unavailable](images/v1410-hw-lost-status.png)

The change log gets one entry when the readings go and one when they come back, so a gap is visible later too.

![Status, Change log: the readings went at 14:30:12 and came back at 14:31:48](images/v1410-hw-lost-changelog.png)

Nothing else changes: profiles, the fan curve and every other setting keep working as before.
