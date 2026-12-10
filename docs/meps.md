# MEPS and the ensemble

**MEPS** is the forecast of MET Norway and its MetCoOp partners (Norway, Sweden, Finland, Estonia). Its deterministic run has a grid of **2.5 km**, like HARMONIE, and gives wind, **gusts** and **2 m air temperature**, a new run every **3 hours**, 66 hours ahead. The domain covers the Nordic countries and the whole Baltic Sea, from about 18°W to 54°E and 50°N to 73°N. MEPS is related to HARMONIE (both come from the same family of models), but they are run and tuned separately, and they can differ, most over Norway and Denmark. Comparing them shows how far a forecast can be trusted there. No key or account is needed.

## Add a MEPS area

Choose **MEPS** (pink) when you add an area ([First start](first-start.md)). An area can hold at most 16 square degrees, as with HARMONIE, and a stored run takes about 240 kB per square degree. MEPS is fetched from MET Norway's server, which cuts out your area, so a small area downloads quickly (about 20 seconds for two square degrees). The server is sometimes slow; the update is repeated at the next hour if it fails. The map keeps no raw GRIB2 file for MEPS, so **Export GRIB2** leaves MEPS tiles out.

On the map MEPS lies **between ARPEGE and HARMONIE**: where a MEPS and a HARMONIE tile overlap, HARMONIE is on top. To look at MEPS underneath, hide HARMONIE by tapping its name in the chart legend ([Charts](charts.md)). MEPS has a pink outline, and pink lines and dots in the charts, drawn with short dashes. Gust and temperature work as for the other models.

## The ensemble band

MET Norway also runs MEPS as an **ensemble** of 30 members, each with a slightly different start and physics. If they agree, the forecast is firm; if they spread, it is uncertain. Because the members are many, WindBrowser does not draw them. It shows their **mean** as a line and **one standard deviation** on each side as a shaded band. About two thirds of the members lie inside the band.

Tick **MEPS ensemble spread in the charts (MET Norway)** in the menu to turn it on. It is **off by default**, because it sends the place you tap (as a grid cell of 2.5 km) to MET Norway. It works anywhere in the MEPS domain, with or without a MEPS tile, and nothing is stored on the phone.

- The band is drawn in the speed, gust and temperature charts, in pink under the lines. The legend names it **MEPS ens**. The readout line says, for example, `MEPS ens: 12.1 ±0.6` (the mean and one standard deviation).
- Speed is the mean of the members' speeds, not the speed of the mean wind, so that the band belongs to it. The direction chart shows the direction of the mean wind.
- Only the newest ensemble run is used (a new file every hour).
- The server needs from a second to a minute for each variable. The wind appears first, then gust and temperature. A thin ring turns around the tools button while it loads. Tapping another place cancels the unfinished request.
