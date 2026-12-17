# On a Linux computer

WindBrowser is an Android app, but it also runs on a Linux laptop or desktop inside **Waydroid**, which is Android running in your Linux. It opens in a window of its own, and a big screen gives the map and charts a lot of room. An install script sets everything up.

## What you need

- A 64-bit computer with Debian, Ubuntu, Linux Mint or a relative of these. The script also knows Fedora, Arch and openSUSE, but it has not been tried on them.
- A graphical desktop (X11 or Wayland), your password for `sudo`, and about 1 GB of download the first time.

!!! note
    The script is new. It has not yet been tried from start to finish on a freshly installed computer.

## Install

1. Download `install_windbrowser_on_Linux.sh` from the [WindBrowser download folder](https://drive.google.com/drive/folders/1EcoBixc1uRllhd0-ICpuGp1KXwVSADH9).
2. Open a terminal in the folder where you saved it and run:

        bash install_windbrowser_on_Linux.sh

3. The script says what it is going to do and asks whether to continue. It installs Waydroid and Weston (the window it runs in), downloads Android and the newest WindBrowser, and adds **WindBrowser** to the applications menu.

To see what it would do without changing anything, run it with `--check`. If it cannot download the app, download the `.apk` file from the same folder and run the script with `--apk FILE.apk`.

To **update** WindBrowser, run the script again.

## Using it

Start **WindBrowser** from the applications menu. **Closing the window shuts Android down.**

With a mouse, the wheel zooms the map and the time axis of the charts, and Shift + drag pans the charts ([Charts](charts.md), [The map](map.md)).

- **Forecasts are collected only while the window is open.** A run published while it was closed is lost. For a complete history, keep collecting on a phone and bring it over with [Sync between devices](sync.md): get the sync file into Android, for example by downloading it with the browser inside Android, and use **Receive from a file…**.
- If nothing happens when you start it, Android may already be running. Run `waydroid session stop` in a terminal and try again.
- On a computer whose only graphics chip is NVIDIA, Android has to draw in software, which is slower. The script offers to set this up.
- If Android has no network and you use the `ufw` firewall, let the script add its rules (it asks).

## Removing it

    waydroid app remove fi.windbrowser.app
    rm ~/.local/bin/windbrowser ~/.local/share/applications/windbrowser.desktop

Removing the app also removes its stored forecasts. Waydroid and Weston stay; remove them with your package manager if you no longer want them.
