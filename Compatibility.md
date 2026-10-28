# Compatibility

CoruFrame runs on Wayland. The app, the HUD, `coruframe capture` and `coruframe launch` refuse an X11 or XWayland startup; a Proton game or a gamescope client may still render through XWayland, which is fine.

## Supported setup

- **Verified:** KDE Plasma Wayland. The HUD uses `wlr-layer-shell`, and the reward crop is calibrated live at 3440x1440.
- **Best-effort:** other compositors with `wlr-layer-shell` (sway, Hyprland). The capture code and the layout parsers exist and are unit-tested, but there is no live sign-off; treat them as unsupported when something breaks.
- **Not supported:** GNOME/Mutter (no `wlr-layer-shell`, so no HUD), X11/XWayland for the app and HUD, and compositors without a working ScreenCast portal for the live HUD.
- **Game UI:** English at 100% scale. That is the only calibrated setup.

## What each part needs

| Requirement | Needed by |
|---|---|
| Wayland session | app, HUD, `capture`, `launch` |
| `wlr-layer-shell` | HUD |
| Tesseract with `eng` | OCR and HUD |
| xdg-desktop-portal ScreenCast and PipeWire | live HUD capture |
| English UI at 100% scale | OCR calibration |
| A frame wide enough for the card row | reward crop |

The reward row scales with frame height and is centered on the width. The live calibration is 3440x1440; the geometry is unit-tested at 1920x1080, 2560x1440, 2560x1600 and 3440x1440, so 16:9, 16:10 and ultrawide frames work as long as the row fits.

## Capture backends

These are used by `coruframe capture` and `coruframe probe --now`. The live HUD normally uses the portal source you grant instead, unless `CORUFRAME_CAPTURE_CMD` replaces it.

| Session | Backend | Needs | Notes |
|---|---|---|---|
| KDE Plasma Wayland | KWin `ScreenShot2` | `kdotool` and the `install-desktop` allowlist entry | captures the verified game window at native resolution |
| sway | `swaymsg` geometry + `grim -o` | `swaymsg`, `grim` | captures the output, crops to the window |
| Hyprland | `hyprctl` geometry + `grim -o` | `hyprctl`, `grim` | same crop, from the compositor layout |
| Any Wayland | portal screenshot | `xdg-desktop-portal` | explicit `--backend portal` only; auto-detection does not pick it |
| X11 | `xdotool` + `maim`/`import` | those tools | `probe --now` only; the app, HUD and `capture` are gated |

Auto-detection order: KDE with `kdotool`, else sway with `swaymsg` and `grim`, else Hyprland with `hyprctl` and `grim`, else X11 with `xdotool` and `maim` or `import`, else nothing.

Every window backend verifies the process behind the window through `/proc/<pid>/cmdline` or `environ` (a Warframe executable or Steam AppID 230410) before capturing, so a same-titled window is not used. The portal source is whatever you granted; it is not PID-checked.

`--backend` only affects `capture`. `CORUFRAME_CAPTURE_CMD` replaces both the capture backend and the live HUD capture for debugging: it runs through `sh -c`, receives the output path in `CORUFRAME_OUT`, and must write a PNG. The screenshot tools and the KWin reply time out after 8 s, the override after 10 s and the screenshot portal after 15 s; the ScreenCast dialog for the HUD can wait up to 120 s.

## Portals

The live HUD asks xdg-desktop-portal for a ScreenCast source (monitor or window) and stores the grant; if the grant expires, the picker appears again. Choose the Warframe window or the monitor it fills. The portal response does not name the output, so the HUD cannot remap a capture to another monitor; grant the right one.

## Text and prices

The OCR is calibrated for the English UI at 100% scale. A card is priced only when the name matches the catalog with high confidence; otherwise it shows `?` or no price rather than a plausible wrong price.

## Tools

| Tool | Needed by |
|---|---|
| `kdotool` | KWin capture and the `install-desktop` allowlist |
| `grim` | sway and Hyprland capture |
| `swaymsg`, `hyprctl` | the matching compositor's window geometry |
| `xdotool` + `maim` or ImageMagick `import` | the X11 debug backend |
| `tesseract` (with `eng`) | OCR and the HUD |
| `curl` | all HTTP (market, catalog, worldstate) |
| GTK4, `gtk4-layer-shell`, PipeWire | the HUD and the CLI |

The devshell provides Rust, Node, pnpm, `tesseract`, `kdotool`, `grim`, GTK4, `gtk4-layer-shell` and PipeWire. It does not provide `swaymsg`, `hyprctl`, `xdotool`, `maim` or ImageMagick. The Nix `coruframe` package puts Tesseract on its PATH; the `coruframe-app` package installs both binaries. `nix run .#probe` runs an already-built CLI with the HUD libraries in place.

## Wallet

The market token lives in the freedesktop Secret Service (`org.freedesktop.secrets`) as service `xyz.coruscnium.coruframe`, user `warframe.market`, through `keyring` 4.2 with the zbus Secret Service store and Rust crypto. The file store (`~/.config/coruframe/market-token`, 0600) is used only when the Secret Service is absent or when `CORUFRAME_TOKEN_STORE=file` pins it. A locked or cancelled wallet is retried from Settings and never falls back to the file.

## Debug switches

| Variable | Effect |
|---|---|
| `CORUFRAME_CAPTURE_CMD` | Replaces the capture command and the live HUD capture; receives `CORUFRAME_OUT`, runs via `sh -c` |
| `CORUFRAME_TOKEN_STORE=file` | Pins the token to the 0600 file store |
| `CORUFRAME_UNSAFE_WEBKIT_SANDBOX=1` | Disables the WebKit sandbox (driver workaround; logs a warning) |
| `WEBKIT_DISABLE_DMABUF_RENDERER=1` | Software renderer for a DMA-BUF white screen |
| `CORUFRAME_SNAPSHOT_DEBUG=1` | Keeps memory snippets in snapshot diagnostics |
| `CORUFRAME_KEEP_OCR_SESSION=1` | Keeps the HUD session crops |
| `CORUFRAME_KEEP_OCR_FRAMES=all` or `miss` | Keeps full OCR frames |

## Doctor

`coruframe doctor` prints the session and desktop, Wayland state, package flavour, portal version/sources and backend, PipeWire, OCR readiness, layer-shell support, Secret Service presence, Tesseract version, snapshot state, capture-token presence, and the cache/config/data paths with their modes. It does not inventory installed tools or pick a capture backend; run `capture` or `probe --now` for that. `coruframe capabilities --json` is the machine-readable form.
