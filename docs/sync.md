# Sync between devices

Sync copies your tiles, with the forecast history, and your routes, tracks, saved plans, polars and boat settings from one device to another, for example from the phone to a tablet. Both devices go on downloading forecasts as usual. A sync is made by hand, in either direction, with one file.

What is **not** sent: the display settings (unit, theme, data limit, days of history), the Météo-France key, the chart models switched on in the menu, and the update log.

## Sending

1. Open the menu and choose **Sync with another device…**.
2. Choose **History to include**: everything stored, or the last days. The size of the forecasts is shown. A shorter history makes a smaller file.
3. Choose **Share…** and pick how the file travels: Drive or e-mail when you are online, **Bluetooth** or **Quick Share** (Nearby Share) when you are not, or a cable. **Save to Downloads** keeps the file in the Downloads folder instead, to move by hand.

Bluetooth is slow: a few hundred megabytes can take over an hour. Quick Share (Wi-Fi Direct) or a cable is much faster, and a short history helps.

## Receiving

Open the file from the share sheet, a file manager or Drive (WindBrowser offers to open `.wbsync` files), or choose **Sync with another device… > Receive from a file…**. The app first reads and checks the file and shows what it would do; nothing is changed before you tap **Receive**.

- **Forecasts are replaced.** For each tile in the file, the device's runs of that area become exactly those in the file: missing runs are copied and the others are removed. If the device has runs newer than the file's newest, the dialog says so; they are lost.
- **Tiles follow the file**: their numbers, states (active, paused, stopped) and forecast lengths. A tile that only the device has is **kept** (and renumbered if its number is taken) unless you untick **Keep tiles that are not in the synced data**; then it and its forecasts are deleted.
- **Routes, tracks and plans are added**, never deleted. Ones you already have are recognised and not copied again, so you can sync repeatedly. Polars are added if the name is new; a polar with the same name is left as it is.
- **Boat and routing settings** are replaced if **Replace my boat and routing settings** is ticked.

Afterwards the device applies its own history and data limits, so a tablet with a smaller limit may keep less than the phone sent, and starts an update to catch up with the newest runs.

## If it fails

If the file comes through Google Drive and the app reports an error from Drive (for example "Cello error 2"), download the file to the device's Downloads folder first and choose it there. Drive's "Make available offline" copy cannot always be read by other apps. Receiving needs free space of about three times the file's size.

A damaged or unfinished file (for example a Bluetooth transfer that stopped) is refused with a message, and nothing is changed. A file made by a newer version of the app asks you to update the app first.
