# The map

![Map overview](img/map.png)

## What you see

- **Wind layer**: colours show wind speed, from blue (calm) through green, yellow, orange and red to purple and black (40 knots and more). Wind barbs show direction and speed in knots. The layer is opaque.
- **Colour bar** with the numbers inside it.
- **Temperature map**: choose **Temp** on the toggle in the speed chart and the colours show the 2 m air temperature from -20 °C (black) through purple, blue, cyan, green, yellow and orange to red and light grey at 40 °C and above (the `nipy_spectral` scale), with its own colour bar in °C. The wind barbs stay. HARMONIE, MEPS, ARPEGE and ECMWF-IFS all have temperature, so the colours and the barbs come from the topmost model, as in the wind layer. A run stored before HARMONIE's temperature was added (app build 227) has none: that layer shows barbs only, and the colours below it show through, until the next HARMONIE run has been downloaded. The grey land setting is kept as it is, so with grey land on, the temperature shows over the sea only. Choose **Speed** to go back to the wind layer.

![Temperature map with wind barbs](img/map-temperature.png)
- **Coastline**: grey land with a black shoreline, drawn from a bundled vector map, so no map tiles are needed and the map works offline.
- **Place names**: small names of larger towns; more appear as you zoom in.
- **Station dots**: orange dots are observation stations ([Stations](stations.md)); small when zoomed out, larger when zoomed in.
- **Tile outlines**: the borders of your areas, with a number badge. Solid means active, dashed means paused or stopped. Blue is HARMONIE, pink is MEPS, green is ARPEGE, purple is ECMWF-IFS.

Zoom runs from level 5 to 15. Drag to pan, pinch to zoom. With a mouse, the wheel zooms about the pointer.

## The caption

The caption (shown with the small (i) button in the time box at the top of the map) reads, below that box,, for example, `ECMWF-IFS · Sat 7 20:00 UTC+02 · run 4 Nov 02:00 `: the model, the forecast time shown and the model run it comes from. In the temperature map it also says "2 m temperature" and, where the barbs come from another model, "wind barbs FMI-HARMONIE". For a tapped point it names the model that covers the point, and adds "also ECMWF-IFS" when a second model reaches it too. Two taps on the time box or on the scrubber's handle put the map and the chart cursor at the actual time.

## Old data fades

A tile whose newest run is more than 24 hours old fades to grey, fully grey at 48 hours. Grey means the data is stale, usually because downloads are paused or failing.

## Two models together

The finest model is drawn on top: ECMWF-IFS below ARPEGE below MEPS below HARMONIE, so you see the fine model where it exists and the coarser ones around it. To look at a layer that is covered, hide the ones above it by tapping their names in the chart legend ([Charts](charts.md)).

## Tools button

The round hammer button at the top right of the map holds three tools. Tap it and the radar, routing and location buttons fan out round it; tap one to use it. Tap the hammer again, or anywhere else on the map, to fold them away. The menu button at the top left stays where it is.

- **Rain radar**: switches the rain radar layer on and off (see below).
- **Routing** (a zigzag route with a dot at each end): opens the same window as **Routing** in the menu: your routes, saved plans and "Plan a passage" ([Routing](routing.md)).
- **Location**: finds your position (one fix; GPS if you allowed precise location), centres the map there and puts a red **location pin** on it, and also selects that point as if you had tapped it (the charts show its forecast). The pin stays on the map when you tap elsewhere. Tap the pin to select its point again and open a label with the position and the forecast for the time on the map (for example `33.8 kn, gust 41.4 kn, 299° WNW, 09:55`; it follows the time as you scrub); a round close button appears beside the pin, and tapping it removes the pin. Tapping the pin again, or any other point or station on the map, closes the label and leaves the pin. Tapping **Location** again moves the pin to the new position. The position is not stored or sent anywhere, and the pin is gone when the app is restarted.

## Rain radar

The radar button is blue while the layer is on and grey while it is off. Switching it on shows the FMI rain radar (Finland and its surroundings) for the time on the clock, and moves the time to now. While the radar is shown it replaces the wind or temperature layer and its colour bar, and the time cannot be moved past now; switch the radar off to get the forecast back. The pictures of the last 6 hours are downloaded when you switch it on (one every 15 minutes), so scrubbing the time needs no network. Colours go from blue to dark red as the rain gets heavier (0.1 mm/h and up to 5 mm/h and more); a greyer tone with a thin line marks where the radars do not reach. Where there is no rain the picture is the sea colour: pale in the light theme and mid-grey in the dark one.

## The time box and the scrubber

The time of the map and the charts, which are always the same, is shown in a faintly see-through box at the top of the map: the day and time large and the UTC offset small beside it. The box turns yellow when the time is more than a minute from now. **Double tap** it to go to now. The small (i) button inside the box shows the caption of the map (below the box); the caption hides again when you tap the map or the charts.

The scrubber at the bottom of the map has an arrow button near each edge of the screen, a faint line between them and a handle in the middle. The box is at the top so that your finger does not hide the time while you scrub.

- The arrow at each end runs the time forward or back by itself (a quarter of an hour every quarter second); the running arrow becomes a pause sign. Press the other arrow to turn the direction round.
- **Pull the handle** to the right or left to change the time: it runs forward or back for as long as you hold the handle away from the middle, and faster the further you pull (up to 60 dp; the speed ranges from 20 minutes of forecast per second to four times that). The handle springs back to the middle when you let go. The buttons and the line stay where they are. In light mode the handle has a thin grey outline, and a tiny "tap twice for now" above it reminds you of the double tap.
- **Pull the handle all the way to either end of the line** and it jumps to that end: the time then steps in 6-hour jumps, one a second, onto the marks 00:00, 06:00, 12:00 and 18:00 of the phone's time (from 16:34 going forward the steps are 18:00, 00:00, 06:00 and so on; from 20:32 the first is 00:00). Move the finger back toward the middle and the handle returns to its normal range and the normal speed; let go and it springs back to the middle and the time stops. This works with the forecast; the radar's scrubber has no spring.
- **Double tap** the handle to go to now.

## Divider

Between map and charts there is a drag handle. Portrait: map above, charts below. Landscape: map on the left, charts on the right. Each orientation remembers its own split. On a tablet, or in any window at least 840 dp wide (also an unfolded foldable or a split screen), the map and the charts are side by side, as in landscape.
