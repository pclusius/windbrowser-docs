# Settings

All settings are in the hamburger menu.

![Menu](img/menu.png){ width=320 }

| Setting | Meaning |
|---|---|
| **Add new forecast tile**, tile rows | See [First start](first-start.md) and [Tiles](tiles.md) |
| **Update all active areas** | Starts an update now (shown once there is a tile) |
| **Routing** | Routes, passage plans and saved plans; see [Routing](routing.md) |
| **Show the no-go zone of weather routing** | Tick to draw the zone (land and the coast next to it) that weather routing will not cross; see [Routing](routing.md) |
| **Export GRIB2 of active tiles to Downloads** | Copies the newest raw GRIB2 of every active tile to Downloads, with the tile number in the name |
| **Sync with another device…** | Sends your tiles, forecast history, routes, tracks and plans to another device as one file, or receives such a file; see [Sync](sync.md) |
| **kn / m/s** | Speed unit, default knots. Barbs are always in knots |
| **AIFS and ICON-EU in the charts (Open-Meteo)** | Tick to add ECMWF-AIFS and DWD ICON-EU runs for the tapped place to the charts; off by default because the place is sent to open-meteo.com; see [AIFS and ICON-EU](open-meteo.md) |
| **MEPS ensemble spread in the charts (MET Norway)** | Tick to show the mean and spread of the 30 MEPS ensemble members as a shaded band in the charts; off by default because the tapped place is sent to MET Norway; see [MEPS](meps.md) |
| **Wind colours**, **Wind barbs** | Tick each layer on or off |
| **Grey land** | Untick to show only the shoreline |
| **UI Color theme** | Automatic, light or dark; tap to cycle. The offline manual follows it |
| **Data limit** | 1–5 GB (default 2) |
| **History kept** | 1–14 days of runs to keep, set with a slider (applied when you close the dialog) |
| **ARPEGE key** | Your Météo-France key, needed for ARPEGE; see [ARPEGE](arpege.md) |
| **Update log…** | See [Updates](updates.md) |
| **Manual** | This manual, stored in the app, so it works without a connection |
| **About WindBrowser** | Credits, version, and links to the online manual and the PDF |
| **Clear all tiles** | Removes everything; always asks first |

The boat and routing settings are not in the menu: they belong to each plan and are in **Plan a passage…** ([Routing](routing.md)).

## Backup

The app takes part in Android's backup, so a new phone restored from your Google backup gets your settings, areas (the tile list), routes, polars, saved plans and routing settings back. The downloaded forecast runs and the update log are not backed up; they are fetched again, but the history starts over.
