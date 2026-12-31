# Charybdis + Trackball (PMW3610) Setup Notes

> This repo already includes the PMW3610 driver module and a trackball node on the **right half** (central).  
> Below are the missing/optional pieces to make it fully functional.

---

## Current state ✅

| File | Status |
|------|--------|
| `config/west.yml` | Pulls `DoctorWangWang/zmk-pmw3610-driver` |
| `config/boards/shields/charybdis/charybdis_right.overlay` | Trackball on SPI0 (`pixart,pmw3610`), IRQ P0.06, CS P0.20, `zmk,input-listener` |
| `config/boards/shields/charybdis/charybdis_right.conf` | PMW3610 Kconfigs: CPI=400, orientation 90°, invert X, scroll tick 70, 125 Hz polling |
| `config/charybdis.conf` | `CONFIG_ZMK_POINTING=y` (global) |
| `config/build.yaml` | Right = central (has `studio-rpc-usb-uart`) |

---

## Required changes

### 1. Enable pointing on the central (right) half

**File:** `config/boards/shields/charybdis/charybdis_right.conf`

```diff
+ CONFIG_ZMK_POINTING=y
```

> Without this, the sensor data isn't translated into mouse HID reports.

---

### 2. Uncomment snipe / auto-mouse layers in overlay

**File:** `config/boards/shields/charybdis/charybdis_right.overlay` (inside `trackball@0` node)

```diff
-    //snipe-layers = <2>;
+    snipe-layers = <2>;
-    // automouse-layer = <3>;
+    automouse-layer = <3>;
```

Then add usable bindings on **layer 2** (snipe) and **layer 3** (auto-mouse) in `charybdis.keymap`. Currently those layers are empty (`&trans`).

---

### 3. (Optional) Trackball click buttons

If your trackball module has physical left/right click GPIOs, add them to the overlay:

```dts
trackball: trackball@0 {
    ...
    click-gpios = <&gpio0 5 GPIO_ACTIVE_LOW>, <&gpio0 7 GPIO_ACTIVE_LOW>;
};
```

Then bind `&mkp MB1` / `&mkp MB2` in the keymap (already present on thumb cluster).

---

### 4. (Optional) Runtime CPI / scroll control via Studio

With ZMK Studio already enabled (`CONFIG_ZMK_STUDIO=y` + `ZMK_STUDIO_RPC`), you get `ZMK_BEHAVIOR_LOCAL_IDS` and `ZMK_BEHAVIOR_METADATA`. This lets you expose behaviors like:

- `&trackball_cpi_inc` / `&trackball_cpi_dec`
- `&trackball_scroll_tick_inc` / `&trackball_scroll_tick_dec`

No extra Kconfig needed — just assign them to keys in the keymap.

---

## Build & flash

```bash
west build -b nice_nano_v2 -- -DSHIELD=charybdis_left
west build -b nice_nano_v2 -- -DSHIELD=charybdis_right
```

Flash both halves. The right (central) half handles trackball → mouse HID.

---

## Verify

1. Cursor moves → trackball works.
2. Layer 1 + trackball = scroll (already configured via `scroll-layers = <1>`).
3. Layer 2 = snipe (precision aim).
4. Layer 3 = auto-mouse (tap-to-move).
5. ZMK Studio (https://zmk.studio) can remap layers/macros live after adding `&studio_unlock` key.

---

## Files to edit (summary)

| File | Change |
|------|--------|
| `config/boards/shields/charybdis/charybdis_right.conf` | Add `CONFIG_ZMK_POINTING=y` |
| `config/boards/shields/charybdis/charybdis_right.overlay` | Uncomment `snipe-layers` & `automouse-layer` |
| `config/charybdis.keymap` | Populate layers 2 & 3; add `&studio_unlock` key |
| `config/boards/shields/charybdis/charybdis_right.overlay` | (Optional) Add `click-gpios` if hardware has buttons |