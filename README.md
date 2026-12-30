# Patch Cord

Patch Cord is a Mac and Windows app for routing video on a Blackmagic Videohub. Connect to a Videohub on your network, drag from an input to an output to patch it, and see every route at a glance. Rename inputs and outputs, colour them, lock patches, save snapshots and salvos, and undo or redo changes.

**Download the Mac or Windows version from [Releases](../../releases/latest).**

No Videohub to hand? [VideoHub Simulator](https://github.com/Splashaudio/VideoHub-Simulator-releases) is a pretend one for macOS and Windows.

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
- The first time you connect, Windows may ask to allow network access. Click **Allow**.
- Settings (recent Videohubs, open windows and their positions, colours) are saved in `%APPDATA%\Patch Cord`.

![Patch Cord for Windows connected to a 20x20 Videohub](screenshots/windows-main-window.png)

## Using Patch Cord

1. Type your Videohub's IP address (for example `192.168.1.50`) and click **Connect**. Patch Cord talks to the Videohub on TCP port 9990.
2. Drag from an input to an output to patch it. Dragging near the top or bottom edge scrolls the list.
3. Rename an input or output to change its label on the Videohub.
4. Each window has its own connection, so you can control several Videohubs at once.
5. Right-click an output and choose **Lock patch** to stop anything changing it, including other controllers. This uses the Videohub's own output lock.

### Snapshots and salvos

Use the stack icon in the toolbar.

- **Save snapshot** stores every current route under a name.
- **New salvo** lets you draw just the wires you want, then **Save as salvo**. Nothing is sent to the router while you build one.
- Picking a snapshot or salvo shows a **preview**: the wires it would change are dashed and nothing is sent until you click **Apply**. **Cancel** discards the preview, and Apply can be undone.
- Snapshots and salvos store routes only, not labels or colours, and are saved per Videohub on your computer.
- Give a salvo a hotkey (⌘1 to ⌘9 on Mac, Ctrl+1 to Ctrl+9 on Windows). While the window is armed the key fires it; otherwise it opens the preview.

### Patch files

**Save patch** keeps names, colours, routes, snapshots and salvos in a `.patchcord` file that opens on Mac or Windows. **Open patch** shows a preview, and nothing changes until you click **Apply**. Routes, names and colours can be undone; added snapshots and salvos can't.

### More

- Find Videohubs on your network from the toolbar, and search inputs and outputs by name or number.
- Export and import names and colours as CSV.
- Control an armed window by OSC, or by serial commands over TCP or UDP.

## Bitfocus Companion

Fire salvos from a Stream Deck with the Companion module. It needs Companion 5.0 or later.

1. Download [`splashaudio-patchcord-1.1.0.tgz`](https://github.com/Splashaudio/Patch-Cord-releases/releases/download/v1.3.1/splashaudio-patchcord-1.1.0.tgz).
2. In Companion, choose **Import module package** and pick the file.
3. In Patch Cord, turn on **Allow serial commands** with protocol **TCP**, then **Arm** the window.
4. In the module's settings, enter the address of the computer running Patch Cord and the serial port (53536 unless you changed it).

## Updates

Patch Cord checks this repository once a day for a newer version and shows a strip in the window when there is one. The only thing it sends is its own version number. You can also check by hand from the window footer.

[splashaudio.co.nz](https://www.splashaudio.co.nz)
