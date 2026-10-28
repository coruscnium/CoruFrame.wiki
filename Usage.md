# Usage

## First run

```sh
coruframe doctor                 # what this system can do
coruframe itemdb update          # build the item database cache
coruframe catalog update         # build the market catalog
coruframe-app                    # open the app; Settings → Reward HUD → Choose source…, then enable
```

`doctor` prints the session and desktop, Wayland state, package flavour, portal version/sources and backend, PipeWire, OCR readiness, layer-shell support, Secret Service presence, Tesseract, snapshot state, capture-token presence and the cache/config/data modes. It is the first thing to include in a bug report.

## The app

The desktop app has Collection, Inventory, Relic Planner, Rivens, Trading and Settings. Run the production build rather than the Vite dev runtime; the dev build is much slower on large inventories.

Settings → Reward HUD has the enable toggle. Turning it on starts one `coruframe probe --hud` child through the CLI resolver: `CORUFRAME_CLI`, the package's `usr/bin/coruframe`, a sibling binary, then `PATH`. The app keeps the child running while it is open and remembers the choice. Turning the toggle off kills the probe's process group, which also ends an HUD that is already on screen. A start failure or a probe that exits shows the log tail and can open `~/.cache/coruframe/probe.log`. The toggle is disabled when the capabilities panel reports no layer-shell or no Tesseract.

## Display and input

The HUD is drawn with `wlr-layer-shell`. Its input is one portal ScreenCast source, granted once. These are separate: the HUD is not a portal window, and it does not capture anything.

In the app, Settings → Reward HUD → **Choose source…** opens the picker; the CLI equivalent is `coruframe capture-source`. Choose the monitor the game fills or the fullscreen game window.

The grant is stored as a restore token, so the picker does not appear again until the grant expires or is revoked. The portal does not name the output, so the HUD cannot remap the frame: grant the source you play on and pick the same monitor in Settings → Reward HUD.

Each reward capture restores the grant, opens a ScreenCast session, copies one PipeWire frame and closes. CoruFrame captures only around a detected reward; it is not a continuous recorder.

## Reward HUD

The probe tails `EE.log` every 250 ms. A `RelicExtraction` line arms it, and `AddSquadMember squadCount=N` fixes the expected card count. It captures the portal source (or the command in `CORUFRAME_CAPTURE_CMD`), crops the reward row, OCRs each card and draws a layer-shell panel for 20 seconds.

- Each visible card is drawn. A card is priced only when the OCR consensus reaches the high confidence tier; everything else shows `?`.
- The first capture is at 4 s and only opens the HUD when every expected card is high confidence. A retry a second later accepts unknown cards, and the probe keeps trying every second for up to 20 s if the frame has no cards.
- Prices fill asynchronously; the cards are already on screen.
- Mini part counts read `owned/required`, so a barrel shows `x0/2` rather than a bare `x0`.

The probe appends a timestamped stage log (start line, arm, each capture, OCR text and matches, HUD pid, expiry) to `~/.cache/coruframe/probe.log`. Pass `--log-file PATH` to move it. The app's HUD toggle uses the same log and can show its tail or open the file when the probe exits with an error.

KDE Plasma Wayland is the verified setup: KWin for layer-shell and `xdg-desktop-portal-kde` for the capture. Other compositors with `wlr-layer-shell` (sway, Hyprland) are best-effort and need their own ScreenCast portal. GNOME/Mutter has no layer-shell and gets no HUD. X11/XWayland is refused for the app and HUD; a Proton game may still render through XWayland. The English UI at 100% scale is the only calibrated setup.

A HUD that does not appear is covered in [Troubleshooting](Troubleshooting).

## Commands

```sh
coruframe logpath
coruframe scan  --log PATH/TO/EE.log --db /tmp/cf.db
coruframe watch --db /tmp/cf.db --json
coruframe probe --hud                     # the app's live probe: portal capture + OCR + layer-shell HUD
coruframe probe --image FRAME             # OCR a saved frame, print each card and confidence
coruframe capture-source                  # pick the portal ScreenCast source
coruframe capabilities --json             # machine-readable capabilities
coruframe monitors --json                 # GDK monitor connectors
coruframe doctor                          # session, portal, wallet, OCR, snapshot, modes
coruframe install-desktop                 # KWin ScreenShot2 allowlist (debug capture and HUD shot)
coruframe ocr-eval --corpus DIR --manifest FILE  # score OCR against a local corpus
coruframe ocr-crops --frame FRAME         # export card/name-strip PNGs and payload
coruframe catalog update
coruframe itemdb update                    # full WFCD item database cache
coruframe itemdb audit                     # resolve the snapshot against the item DB
coruframe price "Fulmin Prime Barrel"
coruframe relic "Axi A5" --price
```

### Debug capture commands

These are developer tools; the app never calls them. They can use compositor-specific backends instead of the portal:

```sh
coruframe probe --now                     # capture immediately
coruframe capture --out DIR               # capture one frame and print its path
coruframe capture --backend kwin|wlr|x11|portal
```

`kwin` needs `kdotool` plus the `install-desktop` allowlist; `wlr` needs `grim` plus `swaymsg` or `hyprctl`; `x11` needs `xdotool` plus `maim` or ImageMagick `import`; `portal` uses the one-shot screenshot portal. `--backend` is Wayland-only for `capture`, and `CORUFRAME_CAPTURE_CMD` overrides them all.

`watch` tails `EE.log` every 250 ms, survives the truncation on every game launch, and dedupes against a later `scan` of the same log using the launch timestamp in the log header.

## Signing in

The warframe.market account is optional and only needed for orders and presence. See [Market-account](Market-account).

## Inventory and mastery

The full inventory and mastery need the opt-in snapshot, which is off for fresh installs. See [Data-and-privacy](Data-and-privacy) for the setup and what it reads.
