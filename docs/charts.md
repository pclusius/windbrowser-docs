# Charts

![Charts](img/charts.png)

**Tap anywhere on the map** to select a point (a red crosshair marks it), or tap an orange station dot; the title then shows the station name or the coordinates. The charts show the forecast at that point from **every stored run** of every area that covers it, whether the tile is active or not.

## Reading the charts

- **Speed chart** (top): each run is one line. HARMONIE is blue and solid; MEPS is pink with short dashes; ARPEGE is green with long and short dashes; ECMWF-IFS is purple and dashed. Older runs are paler, the newest is darkest.
- **AIFS and ICON-EU**: with **AIFS and ICON-EU in the charts (Open-Meteo)** ticked in the menu, ECMWF-AIFS (orange) and ICON-EU (ochre) runs for the tapped place join the charts; see [AIFS and ICON-EU](open-meteo.md).
- **Ensemble band**: with **MEPS ensemble spread in the charts** ticked in the menu, a pink shaded band shows the mean of the 30 MEPS members and one standard deviation on each side; see [MEPS](meps.md).
- **Direction chart**: shown as dots, never lines, because 359 and 1 degrees are neighbours.
- **Speed / Gust / Temp toggle**: small switch in the corner of the speed chart. Gust exists for HARMONIE, MEPS and ARPEGE and temperature (2 m air temperature, in °C) for HARMONIE, MEPS, ARPEGE and ECMWF-IFS (HARMONIE runs downloaded before build 227 have none); each option is greyed out where no run has it. Choosing **Temp** also turns the map's colours to temperature (see [The map](map.md)). If you tap a point that no temperature forecast covers, the chart and the map go back to speed.
- **Observed wind** from a tapped station is drawn in orange. With **Temp** chosen it is the observed air temperature (FMI, SMHI, DMI and Marine Helsinki stations).

If the runs lie close together the forecast is consistent. A wide fan means uncertainty.

## The cursor and the readout

Touch a chart with **one finger** to move the cursor. The map follows the cursor in time. The line above each chart reads, for example:

`HARMONIE: 12.2 (11.1-13.0)  ARPEGE: 13.4 (12.0-14.1)  ECMWF-IFS: 15.2 (11.1-15.2)  Observed: 13.2`

Before you touch the chart the models show a dash (–).

For each model it shows the value of the newest run covering that time, and in brackets the lowest and highest of all runs covering it, then the observation.

## Legend

The legend shows each model's name in bold and in the colour of its lines, with its number of runs, and "Observed" in orange. **Tap a name** to hide that model: its lines, dots and readout leave the charts, and its **map layer, wind barbs and caption leave the map**, which is the way to see a layer that lies under another one. Tap again to show it. The names turn grey while a model is hidden. Choosing another point shows everything again.

## Evaluation

The link **Evaluation** at the right end of the title row opens a pop-up that puts numbers on how the models have done lately at the chosen point. It covers the lower part of the screen, the charts included, so the map stays visible above it; tapping another point or a station on the map closes it, and so does the close button (**X**). Drag the grip in its **top right** corner to move its top and right edges and the grip in its **bottom left** corner to move its bottom and left edges. The contents scroll.

![Evaluation](img/evaluation.png){ width=320 }

All windows end now, at the moment of the calculation (shown in the title), and the numbers are kept for 15 minutes before they are calculated again.

**Lead at least.** A model that is run often has a newest run that is hours, not days, old, so judging it by its latest forecast for each moment flatters it. The row of choices at the top therefore sets the minimum **lead time**: for each time, only the newest run issued at least that many hours earlier is used. **12 h** (the default, and what the app remembers) answers "how good was the forecast I had the evening before?"; **6 h** and **24 h** move that point, and **none** uses the newest run that reaches each time, which is closest to an analysis. The setting applies to every model table, the ranking and the box plots, not to the observations. The footnote under the ranking table gives each model's **mean lead** (it is longer than the minimum, by up to the interval between runs, so models with rare runs are tested at a longer lead) and warns when a model has too few old enough runs; then keep more days of history ([Settings](settings.md)). Lead is counted from the nominal time of the run; the run reached the phone a few hours later.

- **Observed** (stations only): the mean of the measurements over the last 1, 6 and 24 hours, with the lowest and highest value beside it, for wind, gust, direction and temperature. A direction is a circular mean, and the small number after the Greek letter sigma is its circular standard deviation in degrees.
- **Models against measurements**: choose Wind, Gust, Direction or Temp. The table gives, for every model, the **bias** (mean of model minus measurement) and the **RMSE** (root mean square error) over the last 1 and 24 hours, and under it the length of the data and the number of pairs. A direction difference is taken the short way round, so 359° against 1° is -2°. The **rank** in the circle is the position in the 24-hour RMSE, 1 being the best; the model tables below follow that order, and the rank is by wind speed (or, when there is none, the first variable that has a comparison).
- **Box plot**: the distribution of each model's values at the times of the measurements over the last 24 hours, next to the measurements themselves (for direction the box shows the model minus measurement difference instead). The box spans the quartiles, the bar is the median and the whiskers reach the lowest and highest value.
- **The MEPS ensemble is not evaluated**: the app keeps no history of it (only the newest file is read when you tap), so it has nothing to be judged by.
- **One table per model** with the same means and ranges, from the newest run that is old enough for each time (with **none**, the one the readout shows).

A point that is not a station has no measurements, so it shows only the model tables. Models that are hidden in the legend are still included.

## The LEAD slider

A very narrow vertical slider at the right edge of the charts, marked **LEAD**, chooses which runs the charts draw. The knob starts at the top, and the charts then show every kept run, as above.

- **Top**: all kept runs.
- **Second stop** (a clear distance below the top): only the newest run of each model, so the charts are uncluttered. Both stops hold the knob: you have to move the finger a little past one before the knob leaves it.
- **Further down**: the scale is in days, from now back to the oldest run kept (the ticks are whole days). For each model only the newest run that is at least that many days old is drawn; a model with no run that old drops out of the charts and the legend. At the very bottom you see the oldest run kept.
- **Double tap** the slider to go back to the top.

The time axis and the speed scale stay as they were while you move the slider, so the lines can be compared by eye. The slider changes only the charts: the map, the readouts and the Evaluation pop-up still use all the runs.

## Zoom

**Two fingers** zoom and pan the shared time axis. Speed rescales to what is in view and hourly ticks appear when zoomed in. **Tap for now** resets the axis.

**With a mouse** (a tablet or phone with a mouse, or an Android emulator such as Waydroid): the **wheel** zooms the time axis about the pointer, and **Shift + drag** pans it. A plain drag still moves the cursor. The vertical scale is not changed by the wheel.

## Auto-advance

The two arrows at the ends of the scrubber at the bottom of the map move the cursor, and so the map, forward or back by themselves: a quarter of an hour per quarter second, from the cursor (or from now) to the end of the stored forecasts. Pulling the scrubber's handle, the arrow again (it shows a pause sign while running) or two taps on the time box stop it ([The map](map.md)).

## Sun and moon

The place in the title above the charts, the coordinates or a station's name, is underlined: **tap it** to see the sun and moon for that place.

![Sun and moon](img/solunar.png){ width=320 }

- The pop-up opens on the day of the chart cursor, or on today. The left and right arrows step one day at a time, and **Today** returns to today.
- The **day strip** runs from midnight to midnight and is coloured by how far the sun is below the horizon: night, astronomical, nautical and civil twilight, and day. Red marks show sunrise and sunset, the dot is solar noon, and the bar under the strip shows when the moon is up, with its rise and set marked in red.
- The **table** gives the length of daylight (sunrise to sunset) and of the civil, nautical and astronomical day: the time the sun is more than 6, 12 or 18 degrees below the horizon is the twilight, so the dark time of each kind is the rest of the 24 hours. Where the sun does not cross a level, as on a Baltic summer night, the table says "all day" or "never".
- The **moon** is drawn as it looks that day (flipped in the southern hemisphere), with the phase, the share lit, its age in days, moonrise and moonset, and the next new and full moon.

Everything is calculated from the position and the date, so it works without any forecast or network. The sun is accurate to about 2 minutes and the moon to about 5. The times are on the phone's clock and its UTC offset, and a "day" is the phone's calendar day.

## Units

Speed is shown in knots or m/s ([Settings](settings.md)). Times show the phone's UTC offset, for example `UTC+02`.
