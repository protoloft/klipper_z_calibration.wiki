# Known Limitations

This page lists constraints and behaviors that are important before using automatic Z calibration in a print start macro.

## Firmware Support

The plugin supports Klipper and Kalico. Kalico installations use the external plugin mechanism in `klippy/plugins`.

> **Warning:** Kalico users must enable `[danger_options] allow_plugin_override: True` before loading the plugin.

## Repository Checkout Required

The installer links only `z_calibration.py` into Klipper or Kalico. Helper modules load from the repository checkout through that symlink target.

> **Warning:** Keep the cloned `klipper_z_calibration` repository in place after installation.

## Moonraker Channel Migration

New installer-created Moonraker update manager sections use `channel: stable`.

Normal Moonraker updates do not rerun the installer, so existing `[update_manager z_calibration]` sections without a `channel` are not migrated automatically. Rerun `install.sh` or manually add `channel: stable` to `moonraker.conf` and restart Moonraker.

Moonraker itself is optional. Without a `moonraker.conf` the installer skips the update manager section and installs the plugin anyway; updates then have to be pulled manually with `git pull` in the repository checkout.

<!-- UNRELEASED:v2.0.0 -->
> **Unreleased in v2.0.0:** Installing without Moonraker is new in v2.0.0 and is only available from the testing branch.
<!-- /UNRELEASED:v2.0.0 -->

## Physical Z Endstop Required

The plugin requires a physical switch triggered by the nozzle. A virtual probe pin cannot take its place, because the nozzle has to close a real contact.

That switch does not have to be the endstop that homes Z. With `endstop_pin` configured in `[z_calibration]`, the probe may home Z through `probe:z_virtual_endstop` while the plugin measures against its own endstop on the named pin. Without `endstop_pin`, a virtual Z endstop is rejected at startup.

<!-- UNRELEASED:v2.0.0 -->
> **Unreleased in v2.0.0:** `endstop_pin` is new in v2.0.0 and is only available from the testing branch.
<!-- /UNRELEASED:v2.0.0 -->

See [Requirements](https://github.com/protoloft/klipper_z_calibration/wiki/Requirements) before installing.

## Supported Kinematics

Unless `endstop_pin` is configured, the calibration endstop must be registered by the rail that homes Z. Classic kinematics do that through `[stepper_z]`. Delta kinematics has no such rail, so it is not supported.

With several Z steppers, the plugin measures with the endstop of the Z rail itself. Extra endstops of `stepper_z1`, `stepper_z2`, and so on are used by Klipper for homing, not by this plugin.

Under Klipper's `generic_cartesian`, the plugin uses the primary endstop of the Z carriage rail. An `[extra_carriage]` on the Z axis registers a further endstop that the plugin does not use, even when that section is named `z`.

<!-- UNRELEASED:v2.0.0 -->
> **Unreleased in v2.0.0:** `generic_cartesian` support and `endstop_pin` are new in v2.0.0 and are only available from the testing branch.
<!-- /UNRELEASED:v2.0.0 -->

## Z Homing Settings Come From the Z Rail

`probing_speed`, `probing_second_speed`, `probing_retract_dist`, and `position_min` default to the homing settings of the Z rail, read when Klipper homes.

The Z rail is the one that registered the endstop homing Z. That rail exists in every supported setup, including one where the probe homes Z through `probe:z_virtual_endstop`, so these defaults latch as usual and `endstop_pin` makes no extra option mandatory.

Up to v1.1.3 the defaults came from the first homed rail whose steppers reported the Z axis, which `corexz` and `hybrid_corexz` X rails also do. Because `G28` homes X first and the settings latch on the first match, such printers probed with the X homing speed down to the X `position_min` unless the options were configured explicitly. Configured values were never affected.

<!-- UNRELEASED:v2.0.0 -->
> **Unreleased in v2.0.0:** The rail is identified by its endstop from v2.0.0 on, which is only available from the testing branch. On earlier releases the `corexz` and `hybrid_corexz` behavior described above still applies.
<!-- /UNRELEASED:v2.0.0 -->

## Dockable Contact Probe Required

The plugin is intended for dockable contact probes such as Klicky-style probes.

Unsupported probe types include BLTouch-style probes, Beacon-style probes, and other non-dockable or virtual probe implementations.

## Probe Check Timing

When the probe is configured as normally closed, the plugin checks whether the magnetic probe is attached before probing with it.

> **Note:** The printer may already have moved to the switch or bed probing position before this check fails.

## G-Code Offset Scope

Without `offset_gcode`, `CALIBRATE_Z` applies the result with `SET_GCODE_OFFSET`. Commands that restore a previous G-code state can restore the previous offset too.

> **Warning:** With the default offset path, do not wrap `CALIBRATE_Z` in `SAVE_GCODE_STATE` and `RESTORE_GCODE_STATE`; the calibrated offset will be lost when the state is restored.

The same applies to running `CALIBRATE_Z` from inside a tool change hook. A toolchanger saves the G-code offset when the change starts and restores it when the change ends, so a result calculated in between is discarded. Call `CALIBRATE_Z` after the tool change has finished.

## Positions Are Toolhead Coordinates

`nozzle_xy_position`, `switch_xy_position`, `bed_xy_position`, and the `NOZZLE_POSITION`, `SWITCH_POSITION`, and `BED_POSITION` parameters are moved with `manual_move`, which applies neither the G-code offset nor a toolchanger's per-tool transform.

On a single-toolhead printer that makes no difference. On a toolchanger it does: the same toolhead coordinate places the nozzle of a different tool somewhere else, so the configured positions are valid for one tool. Run `CALIBRATE_Z` with the reference tool, the tool whose per-tool offsets are zero. Passing shifted positions as command parameters corrects only X and Y: the result is the absolute correction for the nozzle that touched the switch, and the toolchanger adds that tool's `gcode_z_offset` on top of it again. [Calibrating With Any Tool Active](https://github.com/protoloft/klipper_z_calibration/wiki/Configuration-Examples#calibrating-with-any-tool-active) shows how to compensate both.

`CALIBRATE_Z` and `PROBE_Z_ACCURACY` report a warning when the active `[toolchanger]` tool has non-zero offsets. The command still runs.

<!-- UNRELEASED:v2.0.0 -->
> **Unreleased in v2.0.0:** The toolchanger warning is new in v2.0.0 and is only available from the testing branch.
<!-- /UNRELEASED:v2.0.0 -->

Position options of other plugins are often G-code coordinates instead. The numbers match only while the active tool has no G-code X/Y offsets.

## Custom offset_gcode Scope

When `offset_gcode` is configured, the plugin does not call the built-in `SET_GCODE_OFFSET` path. The hook receives the calculated correction as `params.Z` and must apply the complete correction itself.

> **Warning:** If `offset_gcode` calls another macro, forward the value explicitly, for example `MY_OFFSET_MACRO Z={params.Z}`. A bare macro call does not provide `params.Z` to the called macro.

## Z Homing After Calibration

Z calibration is relative to the current homed Z reference.

> **Warning:** Do not home Z after `CALIBRATE_Z`. If Z is homed again, run `CALIBRATE_Z` again.

## Nozzle Ooze

Nozzle-contact probing can be affected by material on the nozzle. Ooze can change the measured nozzle height during repeated probes.

See [Ooze Mitigation](https://github.com/protoloft/klipper_z_calibration/wiki/Ooze-Mitigation) for practical options.

## Adaptive Mesh Macros

Adaptive mesh macros can change the mesh area and zero reference position at runtime.

> **Warning:** Make sure `CALIBRATE_Z` uses the same reference point as the mesh that will be used for the print. Use `BED_POSITION` when a macro needs to override the configured bed position.

## Removed Configuration Options

From v2.0.0 on, these old plugin configuration options are no longer supported:

- Use `offset_margins` instead of `max_deviation`.
- Use `safe_z_height` instead of `clearance`.

The plugin can still read older Klipper bed mesh relative-reference data when Klipper exposes it, but new configurations should use `zero_reference_position`.

See [Configuration](https://github.com/protoloft/klipper_z_calibration/wiki/How-To-Configure-It) for current configuration guidance.
