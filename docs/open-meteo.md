# AIFS and ICON-EU (Open-Meteo)

Two more models can be drawn in the **charts**: **ECMWF-AIFS** (the machine-learning forecast of ECMWF, 0.25 degree, no gust) and **DWD ICON-EU** (the German weather service's European model, about 7 km, with gust). They are not downloaded into tiles and are not on the map: whole fields of these models are too large to fetch for a small area. Instead the charts ask a free service, **Open-Meteo** (open-meteo.com), for the runs at the place you tap.

## Turn them on

Menu → tick **AIFS and ICON-EU in the charts (Open-Meteo)**. It is **off by default**, because it sends the **place you tap** to open-meteo.com. Nothing else is sent: no name, no account, no key. Untick it and the two models leave the charts at once.

## What you see

- Tap a point or a station as usual. The charts show the stored runs of your tiles at once, and **ECMWF-AIFS** (orange, short dashes) and **ICON-EU** (ochre, long dashes) join them a moment later, each as soon as it has arrived (about one to five seconds). Each model has its own legend entry, which you can tap to hide it, like the others ([Charts](charts.md)).
- The models give **runs of the last days**, as many as the **History kept** setting allows, four runs a day (00, 06, 12 and 18 UTC; the newest three hours are left out because they may not be complete). Old runs are paler, as for the other models, so the fan of runs shows how steady the forecast is.
- Wind speed, direction and 2 m temperature are there for both; **gust** only for ICON-EU. The **Speed / Gust / Temp** toggle follows what the models have ([Charts](charts.md)).
- The values are taken from the model's grid cells round the place and interpolated, as for the other models.

## What is kept

For a **station** (an orange dot) the runs are kept on the phone, about 5 kB each, at most 60 MB in all, so that tapping the station again asks only for the newest runs. Runs older than the history setting are removed. For any other place nothing is stored and the runs are asked for again at every tap.

## Limits

Open-Meteo is free for non-commercial use, with a daily limit. A tap on a new place costs a few dozen requests (many runs, two models), a repeated tap on a station only a few. If the limit is reached the app says so, and the two models are simply missing from the charts until the next day.

The data are **CC BY 4.0**, credited in **About WindBrowser**: Weather data by Open-Meteo.com.
