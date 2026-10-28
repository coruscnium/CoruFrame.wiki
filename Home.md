# CoruFrame

![CoruFrame](images/coruframe-icon.png)

A Linux-native Warframe companion: a relic-reward HUD, an inventory ledger, a relic planner and warframe.market tools. Rust, GPL-3.0-only, no telemetry, no server.

Current release: 1.0.1.

![Collection browser](images/app-collection.png)

## Start here

- [Installation](Installation): NixOS, home-manager, other distributions and a manual build.
- [Usage](Usage): first run, the command list, the portal grant and the reward HUD.
- [Compatibility](Compatibility): sessions, compositors, the layer-shell HUD and the portal capture.
- [Troubleshooting](Troubleshooting): a HUD that does not appear, a blank window, log paths and common questions.

## Supported setup

- KDE Plasma Wayland is the verified setup. Other compositors with `wlr-layer-shell` (sway, Hyprland) can run the HUD but have no live sign-off; treat them as best-effort.
- The HUD is drawn with `wlr-layer-shell`; the frame is captured through `xdg-desktop-portal` ScreenCast and PipeWire. No compositor screenshot tools are used.
- English game UI at 100% scale.
- Tesseract with `eng` for the reward OCR.
- A frame wide enough for the card row. The row scales with height and is centered; the live calibration is 3440x1440, and the geometry is unit-tested at 1920x1080, 2560x1440, 2560x1600 and 3440x1440.

GNOME/Mutter has no `wlr-layer-shell` and gets no HUD. X11 and XWayland are not supported for the app; a Proton game may still run under XWayland.

## Is this safe?

CoruFrame is unofficial and not affiliated with Digital Extremes. It never injects, writes game memory, synthesizes input or modifies game files. The opt-in inventory snapshot is a read-only memory read, off by default and named on its consent screen. Digital Extremes' policy is that third-party software is used at your own risk; reading `EE.log` is what WFInfo and AlecaFrame have done for years, which is an observation, not a guarantee.

Read [Safety](Safety) before enabling the snapshot.

## Other pages

- [Market-account](Market-account): token storage, sign-in and disconnect.
- [Data-and-privacy](Data-and-privacy): what is read, where it is stored and how to remove it.
- [Development](Development): contributor entry points.
