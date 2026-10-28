# Compatibility

CoruFrame has two separate paths, and they must not be confused:

- **Display:** the reward HUD is a GTK4 panel drawn with `wlr-layer-shell`. It is an overlay window, not a portal window, and it captures nothing.
- **Input:** the frame the probe OCRs is captured through `xdg-desktop-portal` ScreenCast and PipeWire, using a source you grant once. CoruFrame does not use KWin `ScreenShot2`, `kdotool`, `grim`, `swaymsg`, `hyprctl`, `xdotool` or `maim` for this.

## Supported setup

- **KDE Plasma Wayland:** verified. Plasma provides `xdg-desktop-portal-kde` (ScreenCast) and KWin implements layer-shell.
- **sway / Hyprland:** best-effort, no live sign-off. They implement layer-shell, but the HUD also needs their ScreenCast portal (`xdg-desktop-portal-wlr` or `-hyprland`) and PipeWire.
- **GNOME/Mutter:** no HUD. Mutter does not implement `wlr-layer-shell`, so the panel cannot be created.
- **X11/XWayland:** the app, HUD and `coruframe launch` refuse to start. A Proton or gamescope game may render through XWayland; only CoruFrame's own processes must run on Wayland.
- **Game UI:** English at 100% scale. That is the only calibrated setup.

## What each stage needs

| Stage | Needs |
|---|---|
| HUD display | Wayland, GTK4 4.14+, `gtk4-layer-shell`, a layer-shell compositor |
| Frame input | a ScreenCast portal (version 4+ to persist the grant) and PipeWire |
| OCR | Tesseract with `eng` |
| HTTP | `curl` |
| Reward crop | a frame wide enough for the card row |

The reward row scales with frame height and is centered on the width. The live calibration is 3440x1440; the geometry is unit-tested at 1920x1080, 2560x1440, 2560x1600 and 3440x1440, so 16:9, 16:10 and ultrawide frames work as long as the row fits.

## The portal grant

Choose the source once. In the app that is Settings → Reward HUD → **Choose source…**; the CLI equivalent is `coruframe capture-source`. The ScreenCast picker offers monitor and window sources; choose the monitor the game fills or the fullscreen game window.

The restore token is saved to `~/.config/coruframe/capture-token` (0600), so later rewards open the stream without a dialog. If the grant expires or the picker is cancelled, the next reward asks again. The portal stream does not name the output, so the HUD cannot remap it: grant the right source and pick the same monitor in Settings → Reward HUD.

Each capture is one frame: restore the grant, open the ScreenCast session, rotate the token, copy a single PipeWire frame and close. The probe captures only around a detected relic reward; it is not a continuous recorder.

## Display

The HUD is a layer-shell overlay per reward panel, anchored to the configured corner and monitor. The monitor comes from GDK's monitor list and `overlay.json`, not from the capture source. The HUD draws cards, prices and owned/required counts; it never captures the screen.

## OCR and prices

The OCR is calibrated for the English UI at 100% scale. A card is priced only when the name matches the catalog with high confidence; otherwise it shows `?` or no price rather than a plausible wrong price.

## Wallet

The market token lives in the freedesktop Secret Service (`org.freedesktop.secrets`) as service `xyz.coruscnium.coruframe`, user `warframe.market`, through `keyring` 4.2 with the zbus Secret Service store and Rust crypto. The file store (`~/.config/coruframe/market-token`, 0600) is used only when the Secret Service is absent or when `CORUFRAME_TOKEN_STORE=file` pins it. A locked or cancelled wallet is retried from Settings and never falls back to the file.

## Debug switches

| Variable | Effect |
|---|---|
| `CORUFRAME_CAPTURE_CMD` | Replaces the frame source for the probe and the debug capture; receives `CORUFRAME_OUT`, runs via `sh -c` |
| `CORUFRAME_HUD_SHOT` | Screenshots the HUD window through KWin `ScreenShot2` for visual sign-off |
| `CORUFRAME_TOKEN_STORE=file` | Pins the token to the 0600 file store |
| `CORUFRAME_UNSAFE_WEBKIT_SANDBOX=1` | Disables the WebKit sandbox (driver workaround; logs a warning) |
| `WEBKIT_DISABLE_DMABUF_RENDERER=1` | Software renderer for a DMA-BUF white screen |
| `CORUFRAME_SNAPSHOT_DEBUG=1` | Keeps memory snippets in snapshot diagnostics |
| `CORUFRAME_KEEP_OCR_SESSION=1` | Keeps the HUD session crops |
| `CORUFRAME_KEEP_OCR_FRAMES=all` or `miss` | Keeps full OCR frames |

## Debug capture commands

`coruframe capture` and `probe --now` are developer tools, not part of the app flow. They can use compositor-specific backends:

- `kwin`: `kdotool` window search plus KWin `ScreenShot2`.
- `wlr`: `grim` output capture plus `swaymsg` or `hyprctl` geometry.
- `x11`: `xdotool` plus `maim` or ImageMagick `import`.
- `portal`: the one-shot screenshot portal.

`--backend` chooses one; the default auto-detects. `CORUFRAME_CAPTURE_CMD` overrides them all. The app never invokes these commands, and the Nix package does not bundle their tools.

`CORUFRAME_HUD_SHOT=PATH` is a separate developer hook that screenshots the HUD window through KWin `ScreenShot2`.

## Doctor

`coruframe doctor` prints the session and desktop, Wayland state, package flavour, portal version/sources and backend, PipeWire, OCR readiness, layer-shell support, Secret Service presence, Tesseract version, snapshot state, capture-token presence, and the cache/config/data paths with their modes. It does not inventory installed tools or pick a capture backend. `coruframe capabilities --json` is the machine-readable form.
