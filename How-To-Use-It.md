# Usage and Commands

This page explains how to run calibration, how to add it to `PRINT_START`, and what commands the plugin provides.

> **Warning:** With the default offset path, do not wrap `CALIBRATE_Z` in `SAVE_GCODE_STATE` and `RESTORE_GCODE_STATE`. Restoring the previous G-code state also restores the previous G-code offset, so the calibrated offset will be lost.

## CALIBRATE_Z

Run the calibration with:

```text
CALIBRATE_Z [NOZZLE_POSITION=<X mm, Y mm>] [SWITCH_POSITION=<X mm, Y mm>] [BED_POSITION=<X mm, Y mm>] [SWITCH_OFFSET=<offset>]
```

All parameters are optional when the corresponding values can be read from configuration.

`SWITCH_OFFSET` lets you test a different switch offset without editing the configuration and restarting Klipper.

Expected output:

```text
CALIBRATE_Z: measured bed=5.602 - (switch=7.366 - nozzle=2.202 + switch_offset=0.440) --> new_offset=-0.002750
```

The important value is `new_offset`. By default, the plugin resets the previous G-code Z offset and applies this value as the new offset. If `offset_gcode` is configured, that template receives the value as `params.Z` and is responsible for applying it.

## Position Priority

When a position can be provided in more than one place, the plugin uses this order:

| Priority | Nozzle position | Switch position | Bed position |
| ---: | --- | --- | --- |
| 1 | `NOZZLE_POSITION` parameter | `SWITCH_POSITION` parameter | `BED_POSITION` parameter |
| 2 | `nozzle_xy_position` | `switch_xy_position` | `bed_xy_position` |
| 3 | `home_xy_position` from `[safe_z_home]` | `switch_xy_offsets` added to nozzle position | `zero_reference_position` from `[bed_mesh]` |

With `endstop_pin` configured, priority 3 does not apply to the nozzle position: `[safe_z_home]` then positions the probe over the bed, so `CALIBRATE_Z` reports an error instead of falling back to it. See [Calibration Endstop](How-To-Configure-It#calibration-endstop).

A position can be omitted from configuration when it will always be provided as a command parameter.

## Probe Attach and Dock

If the probe is configured as normally closed and is not attached to the printhead, calibration stops before probing with the magnetic probe. The printer may already have moved to the switch or bed probing position before this check fails.

You can handle probe attach and dock in either of these ways:

- Prefer `start_gcode`, `before_switch_gcode`, and `end_gcode` in `[z_calibration]`.
- Or wrap the base command with a macro.

Example wrapper macro:

```gcode
[gcode_macro CALIBRATE_Z]
rename_existing: BASE_CALIBRATE_Z
gcode:
    {% set nozzle_position = params.NOZZLE_POSITION|default("") %}
    {% set switch_position = params.SWITCH_POSITION|default("") %}
    {% set bed_position = params.BED_POSITION|default("") %}
    {% set switch_offset = params.SWITCH_OFFSET|default("") %}
    G28
    M117 Z-Calibration..
    ATTACH_PROBE
    BASE_CALIBRATE_Z NOZZLE_POSITION={nozzle_position} SWITCH_POSITION={switch_position} BED_POSITION={bed_position} SWITCH_OFFSET={switch_offset}
    DETACH_PROBE
    M117
```

### When the Probe Homes Z

If the probe homes Z through `probe:z_virtual_endstop` and the switch is configured with `endstop_pin` in `[z_calibration]`, `G28 Z` needs the probe **attached**. Attach it before homing instead of in `start_gcode`, then leave it attached for the whole `CALIBRATE_Z` and dock it in `end_gcode`:

```gcode
[gcode_macro CALIBRATE_Z]
rename_existing: BASE_CALIBRATE_Z
gcode:
    ATTACH_PROBE
    G28
    M117 Z-Calibration..
    BASE_CALIBRATE_Z
    M117
```

```text
[z_calibration]
end_gcode:            DETACH_PROBE
```

The nozzle probe works with the probe attached: the nozzle touches the switch at a different X,Y than the probe hangs at. Only if the attached probe cannot be there during nozzle probing do you need to dock it in `start_gcode` and attach it again in `before_switch_gcode`.

The wrapper macro above passes no positions; add the `NOZZLE_POSITION`, `SWITCH_POSITION`, `BED_POSITION`, and `SWITCH_OFFSET` parameters the same way as in the example before it if you need them.

<!-- UNRELEASED:v2.0.0 -->
> **Unreleased in v2.0.0:** `endstop_pin` is new in v2.0.0 and is only available from the testing branch. Earlier releases cannot calibrate when the probe homes Z.
<!-- /UNRELEASED:v2.0.0 -->

## Print Start Order

Add `CALIBRATE_Z` to your `PRINT_START` flow after the printer is homed and mechanically leveled.

Remove other Z-offset commands that would conflict with calibration, especially unconditional `SET_GCODE_OFFSET` commands before or during calibration. If you use a custom `offset_gcode`, make sure the print start flow does not also apply the same correction another way.

A typical sequence is:

| Step | Action | Why |
| ---: | --- | --- |
| 1 | Home all axes. | Establish the printer reference positions. |
| 2 | Heat the bed, nozzle, and chamber as needed. | Put the printer near the state used for printing. |
| 3 | Attach the probe, run QGL or Z tilt, then dock the probe if needed. | Level the gantry or bed before final Z calibration. |
| 4 | Purge and clean the nozzle if available. | Reduce nozzle ooze before nozzle-contact probing. |
| 5 | Attach the probe if needed, run `CALIBRATE_Z`, then dock the probe if needed. | Calculate and apply the current calibration result. |
| 6 | Apply any intentional final adjustment, such as a textured-plate offset. | Add material- or plate-specific tuning after calibration. |
| 7 | Create or load the bed mesh if used. | Apply surface compensation for the print area. |
| 8 | Print the intro line. | Prime the nozzle after calibration and mesh setup. |
| 9 | Start the print. | Begin printing with the calibration result active. |

> **Warning:** Do not home Z again after `CALIBRATE_Z`. If you home Z again, run `CALIBRATE_Z` again.

## Optional Slicer Adjustment

With the default G-code offset path, textured plates or other intentional first-layer adjustments can be applied as a relative adjustment after calibration:

```text
SET_GCODE_OFFSET Z_ADJUST={params.Z_ADJUST|default(0.0)|float} MOVE=1
```

Then pass a value from the slicer, for example:

```text
PRINT_START Z_ADJUST=0.0
```

This adjusts the calibrated G-code offset. It does not reset it.

## Custom Offset Hook

Use `offset_gcode` when the calculated Z correction must be applied by custom G-code instead of the built-in `SET_GCODE_OFFSET` path, for example on a machine that tracks its own kinematic position.

A toolchanger does not need it by itself. `klipper-toolchanger` applies the per-tool `gcode_z_offset` as its own move transform on top of Klipper's G-code offset, and a tool change saves the G-code offset and restores it afterwards, so the two add up and the built-in path already works. See [Toolchanger With Per-Tool Z Offsets](https://github.com/protoloft/klipper_z_calibration/wiki/Configuration-Examples#toolchanger-with-per-tool-z-offsets).

The hook receives:

| Hook | Parameter | Meaning |
| --- | --- | --- |
| `offset_gcode` | `params.Z` | Calculated Z correction from `CALIBRATE_Z`. |
| `error_gcode` | `params.ERROR` | Error text from a failed `CALIBRATE_Z`; commonly used for buzzer or notification macros. |

When a hook calls another macro, forward the parameter:

```text
[z_calibration]
offset_gcode:
    _APPLY_Z_CALIBRATION_OFFSET Z={params.Z}
error_gcode:
    _Z_CALIBRATION_ERROR ERROR="{params.ERROR}"
```

See [Configuration: G-Code Hooks](https://github.com/protoloft/klipper_z_calibration/wiki/How-To-Configure-It#g-code-hooks) and [Configuration Examples](https://github.com/protoloft/klipper_z_calibration/wiki/Configuration-Examples#custom-offset_gcode) for full examples.

## Reset the Calibration

Reset the applied G-code Z offset with:

```text
SET_GCODE_OFFSET Z=0.0
```

With the default path, running `CALIBRATE_Z` again also resets the previous G-code Z offset before applying the new one.

This reset command only applies to the default `SET_GCODE_OFFSET` path. If `offset_gcode` changes a custom state, such as kinematic position, use the matching reset procedure for that custom state.

## Status Reference

The plugin exposes its last result through Klipper's status API as `printer.z_calibration`:

| Key | Meaning |
| --- | --- |
| `last_query` | `True` after a successful `CALIBRATE_Z` in the current session, `False` before the first run and after a failed run. |
| `last_z_offset` | The Z correction calculated by the last successful `CALIBRATE_Z`, or `None` if there was none yet. |

Both keys are also visible in Mainsail and Fluidd, and `last_z_offset` is what `CALCULATE_SWITCH_OFFSET` compares the current Z position against.

## Conditional Calibration

If you only want to calibrate when there is no successful calibration in the current session, check `printer.z_calibration.last_query`:

```text
{% if printer.z_calibration.last_query != True %}
  CALIBRATE_Z
{% endif %}
```

## Position Endstop Suggestion

When the calculated offset is larger than `0.2` mm, `CALIBRATE_Z` also prints a possible new Z `position_endstop` value, which is `stepper_z:position_endstop` in classic kinematics:

```text
CALIBRATE_Z: the z homing reference is off by 0.210000. It is position_endstop in the z stepper section: current 1.500 --> suggested 1.290
```

With `endstop_pin` configured in `[z_calibration]`, the suggestion names the probe `z_offset` instead. Klipper takes the Z `position_endstop` from the probe when the probe homes Z, so there is no `stepper_z:position_endstop` to change in that setup. The number and the arithmetic are the same:

```text
CALIBRATE_Z: the z homing reference is off by 0.210000. Z homes on the probe, so it is the z_offset of the probe: current 3.345 --> suggested 3.135
```

The `current` value is the configured homing reference. It is not the same thing as `measured bed=` in the formula line above it: that is the Z position where the probe triggered on the bed in this run, and the small difference between the two is part of what `CALIBRATE_Z` measures.

If the probe does not report that value as its own `z_offset`, no option is named at all and only the deviation is reported. Toolchangers that route several tool probes through one probe object behave that way, because the reference then belongs to the active tool and not to a single configured offset.

<!-- UNRELEASED:v2.0.0 -->
> **Unreleased in v2.0.0:** The probe `z_offset` wording is new in v2.0.0 and is only available from the testing branch.
<!-- /UNRELEASED:v2.0.0 -->

Use this only as a reference. Verify the printer mechanically and with slow moves before changing the configuration.

## PROBE_Z_ACCURACY

Use this command to measure Z endstop repeatability at the configured nozzle endstop position:

```text
PROBE_Z_ACCURACY [NOZZLE_POSITION=<X mm, Y mm>] [PROBE_SPEED=<mm/s>] [LIFT_SPEED=<mm/s>] [SAMPLES=<count>] [SAMPLE_RETRACT_DIST=<mm>]
```

It reports maximum, minimum, range, average, median, and standard deviation for multiple samples.

Optional parameters default to the corresponding `[z_calibration]` settings:

| Parameter | Default |
| --- | --- |
| `PROBE_SPEED` | `probing_second_speed` |
| `LIFT_SPEED` | `lift_speed` |
| `SAMPLES` | `samples` |
| `SAMPLE_RETRACT_DIST` | `probing_retract_dist` |

Expected output:

```text
PROBE_Z_ACCURACY: probe z accuracy results: maximum 2.375000, minimum 2.370000, range 0.005000, average 2.372500, median 2.372500, standard deviation 0.002500
```

The range and standard deviation are the useful repeatability indicators.

## CALCULATE_SWITCH_OFFSET

Use this command to estimate `switch_offset` after a manual Z-offset check:

```text
CALCULATE_SWITCH_OFFSET [SWITCH_OFFSET=<offset>]
```

Workflow:

1. Set `switch_offset` to a positive starting value, such as `0.5`.
2. Restart Klipper.
3. Run `CALIBRATE_Z`.
4. Without the probe, move the nozzle to the center of the bed.
5. Manually move the nozzle down step by step until it barely touches the print surface.
6. Run `CALCULATE_SWITCH_OFFSET`.
7. If the result looks valid, set that value as `switch_offset`.
8. Verify it with [Testing and Tuning](https://github.com/protoloft/klipper_z_calibration/wiki/How-To-Test-It), then fine-tune with first-layer prints.

If the calculated value would be negative, the command prints a warning. That means the nozzle is still too far from the surface or something else is wrong with the setup.

Remember: decreasing `switch_offset` moves the nozzle farther away from the bed.

Expected output:

```text
CALCULATE_SWITCH_OFFSET: switch_offset=0.500 - (current_z=0.020 - z_offset=-0.010) --> new switch_offset=0.470
```

Use the reported `new switch_offset` as a starting point, then verify it with slow moves and first-layer tests.
