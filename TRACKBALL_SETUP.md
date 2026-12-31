# Charybdis + Trackball (PMW3610) Setup Notes

> This repo now uses **cormoran's ZMK fork and modules**, matching the setup from `zmk-keyboard-dya2`, adapted for the Charybdis split.
> The trackball lives on the **right half** (central) and is configured through the `right-trackball` snippet.

---

## Right-side unique settings

| File | Purpose |
|------|---------|
| `config/west.yml` / `config/west-dependency.yml` | Pulls cormoran's ZMK fork, custom Zephyr, and the module set used by DYA2 (default-layer, runtime-input-processor, runtime-macro/tapdance/combo, custom settings, PMW3610 driver with Studio RPC, etc.) |
| `snippets/right-trackball/right-trackball.overlay` | SPI + PMW3610 definition for the Charybdis right half pins (SCK P0.08, MOSI/MISO P0.17, CS P0.20, IRQ P0.06) using the `cormoran,pmw3610` driver |
| `snippets/right-trackball/right-trackball.conf` | Enables `CONFIG_ZMK_POINTING`, `CONFIG_PMW3610`, Studio RPC and custom settings for the PMW3610 |
| `config/boards/shields/charybdis/charybdis.dtsi` | Defines a disabled `trackball_listener` wired to `mouse_runtime_input_processor` + `scroll_runtime_input_processor`, and a `cormoran,physical-layout-trackball` node |
| `config/boards/shields/charybdis/charybdis_right.conf` | Central-half cormoran feature flags (Studio, default-layer, OS detection, split relay, custom RPC buffers, etc.) |
| `config/charybdis.keymap` | Configures auto-mouse temp-layer, scroll active-layer, and adds Auto-mouse / Scroll layers |
| `build.yaml` | Right-half build now appends the `right-trackball` snippet alongside `studio-rpc-usb-uart` |

---

## Build & flash

After switching to cormoran's manifest, re-initialize west from the repo root:

```bash
rm -rf dependencies
west init -l config --mf west-standalone.yml
west update --narrow
west zephyr-export
```

Then build:

```bash
west zmk-build -d build/left -q -b nice_nano_v2 -- -DSHIELD=charybdis_left
west zmk-build -d build/right -q -b nice_nano_v2 -- -DSHIELD=charybdis_right -DSNIPPET="studio-rpc-usb-uart\;right-trackball"
```

Flash both halves.

---

## Keymap layers

- **Base** (0) — normal typing, trackball left/right click on bottom-center keys.
- **Win** (1) — F-row, arrows, RGB controls, BT pair/clear.
- **Mac** (2) — swapped GUI/Alt for macOS.
- **Config** (3) — BT profile select/clear, bootloader, output toggle, `studio_unlock`, default-layer next.
- **Mouse** (4) — auto-mouse layer: trackball keys emit mouse clicks; activated automatically by trackball movement.
- **Scroll** (5) — trackball scroll mode; enter via sticky layer from the Mouse layer.

---

## Notes

- The PMW3610 is now driven by `cormoran,pmw3610` instead of the `pixart,pmw3610` driver. Scrolling and auto-mouse are handled by runtime input processors, not driver properties.
- Split transport remains BLE by default. The cormoran split-relay / custom-settings infrastructure is enabled on the central half so Studio and runtime features can talk to the peripheral half.
