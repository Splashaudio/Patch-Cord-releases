# Patch Cord

Patch Cord is a Mac and Windows app for routing video on a Blackmagic Videohub. Connect to a Videohub on your network, drag from an input to an output to patch it, and see every route at a glance. Rename inputs and outputs, colour them, and undo or redo changes.

**Download the Mac or Windows version from [Releases](../../releases/latest).**

Patch Cord is free. If you find it useful, you can [support it on Ko-fi](https://ko-fi.com/adamd9922).

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/adamd9922)

![Patch Cord connected to a 20x20 Videohub](screenshots/main-window.png)

## Mac

- Needs macOS 14 (Sonoma) or later.
- Download `Patch-Cord-mac-<version>.zip`, unzip it, and move **Patch Cord.app** to Applications.
- The app is signed with an Apple Developer ID and notarized by Apple, so it opens with a double-click. macOS may ask you to confirm it was downloaded from the internet: click **Open**.
- The first time you connect, macOS asks for **Local Network** access. Click **Allow**, or Patch Cord can't reach the Videohub.

## Windows

- Needs 64-bit Windows 10 or 11. Nothing else to install.
- Download `Patch-Cord-windows-<version>.zip`, unzip it, and run **Patch Cord.exe**. You can keep it anywhere.
- The app isn't code-signed yet, so Windows SmartScreen may say it protected your PC. Click **More info**, then **Run anyway**.
- Settings (recent Videohubs, open windows and their positions, colours) are saved in `%APPDATA%\Patch Cord`.

![Patch Cord for Windows connected to a 20x20 Videohub](screenshots/windows-main-window.png)

## Windows

- Needs Windows 10 or 11 (64-bit). Nothing else to install.
- Download `Patch-Cord-windows-<version>.zip`, extract it (right-click the zip, choose **Extract All**), and run **Patch Cord.exe**.
- If Windows SmartScreen warns about an unknown publisher, click **More info** ▸ **Run anyway**.
- The first time you connect, Windows may ask to allow network access. Click **Allow**.

## Using Patch Cord

1. Type your Videohub's IP address (for example `192.168.1.50`) and click **Connect**. Patch Cord talks to the Videohub on TCP port 9990.
2. Drag from an input to an output to patch it. Dragging near the top or bottom edge scrolls the list.
3. Rename an input or output to change its label on the Videohub.
4. Each window has its own connection, so you can control several Videohubs at once.

## Updates

Patch Cord checks this repository once a day for a newer version and shows a strip in the window when there is one. The only thing it sends is its own version number. You can also check by hand from the window footer.

[splashaudio.co.nz](https://www.splashaudio.co.nz)
