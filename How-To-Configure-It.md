# Configuration

This page explains the `[z_calibration]` section, the required coordinates, bed mesh behavior, G-code hooks, and `switch_offset` tuning.

Start with a reasonable manual Z offset before enabling automatic calibration. The plugin should only need to make a small correction; if the calculated offset is large, fix the base printer configuration first.

> **Note:** A smaller `switch_offset` moves the nozzle farther away from the bed. A larger `switch_offset` moves the nozzle closer to the bed.

For copyable starting points, see [Configuration Examples](https://github.com/protoloft/klipper_z_calibration/wiki/Configuration-Examples).

## Terminology

| Term | Meaning |
| --- | --- |
| Nozzle endstop | A physical Z endstop triggered by the nozzle tip. This is required. |
| Magnetic probe | A detachable switch-based probe mounted on the printhead. |
| Probe trigger point | The internal point where the magnetic probe switch changes state. |
| `switch_offset` | Distance from the probed switch body to the probe trigger point. |
| G-code Z offset | The runtime Z adjustment applied with Klipper's `SET_GCODE_OFFSET` when no custom `offset_gcode` is configured. |
| Bed mesh zero reference | The `[bed_mesh]` position that becomes Z=0 for the mesh. |

## Preconditions

Before adding `[z_calibration]`, confirm that:

- The requirements are met. See [Requirements](https://github.com/protoloft/klipper_z_calibration/wiki/Requirements).
- The magnetic probe works reliably.
- Homing works reliably.
- QGL, Z tilt, or any equivalent leveling routine works reliably if your printer uses one.
- The probe has realistic X, Y, and Z offsets configured in Klipper.

The probe Z offset does not need to be the final calibrated value, but it must be close enough to keep moves safe.

> **Warning:** The Z `position_endstop` value, `stepper_z:position_endstop` in classic kinematics, does not need to be exact for this plugin, but it should still be safe. By default, the plugin only changes the G-code Z offset, and the nozzle can still be moved beyond that offset.

## Calibration Endstop

<!-- UNRELEASED:v1.2.0 -->
> **Unreleased in v1.2.0:** `endstop_pin` is new in v1.2.0 and is only available from the testing branch.
<!-- /UNRELEASED:v1.2.0 -->

By default the plugin measures with the endstop that the Z rail registered, which is `[stepper_z] endstop_pin` in classic kinematics. Nothing has to be configured for that.

Configure `endstop_pin` only if the probe homes Z:

```text
[stepper_z]
endstop_pin: probe:z_virtual_endstop

[z_calibration]
endstop_pin:          <pin of the Z switch the nozzle triggers>
```

| Setting | Default | Description |
| --- | --- | --- |
| `endstop_pin` | Not set | Pin of the Z switch the nozzle triggers, when that switch is not the endstop of any stepper. Accepts the usual `^`, `~`, and `!` prefixes. |

With this option the plugin creates its own endstop on that pin and attaches the Z steppers to it, so `CALIBRATE_Z` can probe against a switch Klipper otherwise knows nothing about. The endstop appears in `QUERY_ENDSTOPS` as `z_calibration`.

The switch still has to be physical and triggered by the nozzle. Only the Z *homing* endstop may be the virtual probe pin.

`nozzle_xy_position` is required in this setup, or the position has to be passed as `NOZZLE_POSITION` to every `CALIBRATE_Z`. The plugin does not fall back to `[safe_z_home]` here: with the probe homing Z, `home_xy_position` is a position over the bed picked for the probe, and probing for the calibration switch there would drive the nozzle into the bed.

<!-- UNRELEASED:v1.2.0 -->
> **Unreleased in v1.2.0:** `endstop_pin` and this behavior are new in v1.2.0 and are only available from the testing branch.
<!-- /UNRELEASED:v1.2.0 -->

The homing settings still come from the rail that homes Z, so `probing_speed`, `probing_second_speed`, `probing_retract_dist`, and `position_min` keep their usual defaults.

What changes in this setup is when the probe has to be attached. `G28 Z` homes through the probe, so it has to be attached before homing rather than in `start_gcode`. `CALIBRATE_Z` then runs with the probe attached from start to finish: the nozzle touches the switch at a different X,Y than the probe hangs at, so the attached probe is not in the way. Dock it in `end_gcode` as usual. See [Usage: When the Probe Homes Z](https://github.com/protoloft/klipper_z_calibration/wiki/How-To-Use-It#when-the-probe-homes-z).

Docking for the nozzle probe and attaching again in `before_switch_gcode` is only needed if the attached probe cannot be there while the nozzle touches the switch, for example because it would collide with the printhead or the endstop bracket.

To share the pin, the plugin permits multiple uses of it. That also switches off Klipper's own "pin used multiple times" error for this pin, so a typo naming a pin that something else already owns is no longer reported. Check the pin name against your wiring.

The same pin may already be used by another section, for example a toolchanger `[tools_calibrate]` or `[axiscope]`. Klipper allows that and gives each section its own endstop, but the pin settings come from whichever section it read first. A `^`, `~`, or `!` written in the section it read second is ignored, in either direction: an `endstop_pin` without `!` that is read first also drops the `!` of the other section. Configure the polarity identically in both sections.

## Minimal Configuration

A minimal starting configuration looks like this:

```text
[z_calibration]
#nozzle_xy_position:   <X,Y position where the nozzle touches the Z endstop>
switch_xy_offsets:    <X,Y offset from nozzle_xy_position to the probe switch body>
#bed_xy_position:      <X,Y bed position to probe>
switch_offset:        <positive switch trigger offset>
start_gcode:          <G-code or macro call to attach the probe>
#before_switch_gcode: <G-code or macro call before probing with the magnetic probe>
end_gcode:            <G-code or macro call to dock the probe>
```

`nozzle_xy_position` can be omitted if `[safe_z_home]` provides the nozzle position. `bed_xy_position` can be omitted if `[bed_mesh]` provides a `zero_reference_position`.

For repeatability, use more than one probe sample and consider `samples_result: median` in the normal `[probe]` configuration.

See [Configuration Examples](https://github.com/protoloft/klipper_z_calibration/wiki/Configuration-Examples) for templates that include bed mesh and probe attach/dock variants.

## Position Settings

| Setting | Default | Description |
| --- | --- | --- |
| `nozzle_xy_position` | `home_xy_position` from `[safe_z_home]` | X,Y coordinate where the nozzle touches the Z endstop. |
| `switch_xy_position` | None | X,Y coordinate where the magnetic probe switch body touches the Z endstop. Optional when `switch_xy_offsets` is used. |
| `switch_xy_offsets` | None | X,Y offset added to the nozzle position to calculate the switch body position. Optional when `switch_xy_position` is used. |
| `bed_xy_position` | `zero_reference_position` from `[bed_mesh]` | X,Y coordinate where the print surface is probed. The plugin adjusts this by the probe X/Y offsets before probing. For legacy configurations only, the plugin can still fall back to the deprecated `relative_reference_index` when Klipper exposes it. |
| `wiggle_xy_offsets` | Not set | Optional X,Y movement after nozzle probing and retracting. This can help if the Z endstop pin sticks to the nozzle. Use carefully so the nozzle stays in range. |

## Offset and Safety Settings

| Setting | Default | Description |
| --- | --- | --- |
| `switch_offset` | Required unless `SWITCH_OFFSET` is passed to `CALIBRATE_Z` | Positive offset from the probed switch body to the switch trigger point. See [Switch Offset](#switch-offset). |
| `offset_margins` | `-1.0,1.0` | Minimum and maximum allowed calculated offset. A single value such as `1.0` becomes `-1.0,1.0`. Calibration stops if the result is outside the range. |
| `safe_z_height` | `2 * probe:z_offset`; values below 3 mm fall back to 20 mm | Absolute Z position used before moving to the next XY position. |
| `position_min` | Z rail `position_min` | Minimum valid Z position used for probing moves. |

`offset_margins` must be either one numeric value or a `min,max` pair. A `min,max` pair must contain exactly two values, and the minimum must not be greater than the maximum.

When `safe_z_height` falls back to 20 mm because the configured or derived value is below 3 mm, the plugin writes a warning to `klippy.log`.

All numeric options must be finite numbers; `nan` and `inf` are rejected while the configuration is read. This covers the positions, the offsets, and every speed and distance.

<!-- UNRELEASED:v1.2.0 -->
> **Unreleased in v1.2.0:** The fallback warning and the rejection of `nan` and `inf` are new in v1.2.0 and are only available from the testing branch.
<!-- /UNRELEASED:v1.2.0 -->

> **Warning:** From version 1.2.0, the implementation no longer supports `max_deviation` or `clearance`. Remove them from `[z_calibration]`; use `offset_margins` and `safe_z_height` instead.

## Probing Settings

These settings default to the corresponding `[probe]` or Z rail values when omitted. The Z rail is the rail that homes Z, which is `[stepper_z]` in classic kinematics and the rail of the Z `[carriage]` under `generic_cartesian`. Its homing settings are read when Klipper homes the axis.

The plugin identifies that rail by the endstop it registered, not by the axis its steppers report. See [Known Limitations](https://github.com/protoloft/klipper_z_calibration/wiki/Known-Limitations#z-homing-settings-come-from-the-z-rail).

<!-- UNRELEASED:v1.2.0 -->
> **Unreleased in v1.2.0:** Identifying the rail by its endstop is new in v1.2.0 and is only available from the testing branch. It changes the defaults on `corexz` and `hybrid_corexz`, where the X rail answered for Z before.
<!-- /UNRELEASED:v1.2.0 -->

| Setting | Default | Description |
| --- | --- | --- |
| `samples` | `probe:samples` | Number of samples to take at each probing point. |
| `samples_tolerance` | `probe:samples_tolerance` | Maximum allowed Z difference between samples. |
| `samples_tolerance_retries` | `probe:samples_tolerance_retries` | Number of retries after samples exceed tolerance. |
| `samples_result` | `probe:samples_result` | Sampling result method. For `[probe]`, Klipper documents `median` and `average`. In `[z_calibration]`, `none` may also be used to inherit the probe setting. |
| `speed` | `50` | XY move speed in mm/s. |
| `lift_speed` | `probe:lift_speed` | Z lift speed between samples and safe moves. |
| `probing_speed` | Z rail `homing_speed` | Fast probing speed used when `probing_first_fast` is enabled. |
| `probing_second_speed` | Z rail `second_homing_speed` | Slower speed used for recorded samples. |
| `probing_retract_dist` | Z rail `homing_retract_dist` | Retract distance before the next sample. If sensorless Z homing uses `homing_retract_dist: 0`, set this to a value greater than zero. |
| `probing_first_fast` | `false` | When `true`, performs a faster first probe to reach the surface, then records samples with `probing_second_speed`. |

## G-Code Hooks

| Setting | Description |
| --- | --- |
| `start_gcode` | G-code run before each `CALIBRATE_Z` command. Commonly used to attach the probe. |
| `before_switch_gcode` | G-code run during `CALIBRATE_Z`, after nozzle probing and before probing with the magnetic probe. Useful when the probe should be attached only after nozzle probing. |
| `end_gcode` | G-code run after each `CALIBRATE_Z` command. Commonly used to dock the probe. |
| `offset_gcode` | Optional G-code run instead of the built-in `SET_GCODE_OFFSET` application path. Receives the calculated offset as `params.Z`. Use it when the correction has to go somewhere other than Klipper's G-code offset. A toolchanger does not need it by itself; see [Custom Offset Hook](https://github.com/protoloft/klipper_z_calibration/wiki/How-To-Use-It#custom-offset-hook). |
| `error_gcode` | Optional G-code run when `CALIBRATE_Z` raises an error. Receives the error text as `params.ERROR`. Typical uses include sounding a buzzer or sending a notification. |

These hooks are used by `CALIBRATE_Z`. They are not used by `PROBE_Z_ACCURACY` or `CALCULATE_SWITCH_OFFSET`.

`offset_gcode` and `error_gcode` must not be configured with an empty value. An empty hook is a configuration error instead of a hook that silently does nothing.

Hook parameters are passed as a single line, so a multi-line error text in `params.ERROR` does not split the generated G-code into several commands.

<!-- UNRELEASED:v1.2.0 -->
> **Unreleased in v1.2.0:** Rejecting an empty hook and passing hook parameters as a single line are new in v1.2.0 and are only available from the testing branch.
<!-- /UNRELEASED:v1.2.0 -->

These values use Klipper command template syntax. They can contain a macro call such as `ATTACH_PROBE` or `DOCK_PROBE`.

When `offset_gcode` is not configured, the plugin resets the previous G-code Z offset and applies the calculated offset through `SET_GCODE_OFFSET`.

When `offset_gcode` is configured, the plugin does not run the built-in `SET_GCODE_OFFSET` path. The template must apply the calculated result itself. This is mainly useful for multiple-toolhead or toolchanger systems where the correction must be applied to tool-specific state, kinematic position, or another custom offset mechanism. Use `params.Z` inside the template:

```text
[z_calibration]
offset_gcode:
    SET_GCODE_OFFSET Z=0.0
    SET_GCODE_OFFSET Z_ADJUST={params.Z|float}
```

If the hook only calls another macro, pass the value explicitly. A bare macro call does not receive the hook parameter.

```text
[z_calibration]
offset_gcode:
    APPLY_Z_CALIBRATION_OFFSET Z={params.Z}
error_gcode:
    _Z_CALIBRATION_ERROR ERROR="{params.ERROR}"
```

See [Configuration Examples](https://github.com/protoloft/klipper_z_calibration/wiki/Configuration-Examples#custom-offset_gcode) for complete examples, including a kinematic-position variant.

`error_gcode` runs as an error hook; it does not replace the original `CALIBRATE_Z` error. If the error happens after the calibration run has started, normal cleanup such as `end_gcode` still runs before the error hook. That includes a failure inside `start_gcode` itself, so an attach macro that aborts halfway is still followed by the dock macro.

<!-- UNRELEASED:v1.2.0 -->
> **Unreleased in v1.2.0:** Running `end_gcode` after a failed `start_gcode` is new in v1.2.0 and is only available from the testing branch. Earlier releases skipped it and left the probe attached.
<!-- /UNRELEASED:v1.2.0 -->

> **Warning:** `end_gcode` starts where bed probing ended, which is the trigger height above the print surface. The plugin does not lift after the last bed sample. A dock macro has to raise Z itself before it moves in X or Y.

## Bed Mesh

When using `[bed_mesh]`, use `zero_reference_position` for new configurations. That position becomes Z=0 for the mesh, so it is a good position for Z calibration.

If `bed_xy_position` is omitted, the plugin reads the mesh zero reference position when `CALIBRATE_Z` starts. This allows macros to change the zero reference position at runtime. For old configurations, the plugin can still read the deprecated `relative_reference_index` when Klipper exposes it, but new configurations should use `zero_reference_position`.

Adaptive mesh macros can use this by changing the mesh zero reference position, or by passing `BED_POSITION` to `CALIBRATE_Z`.

> **Warning:** Some adaptive mesh macros use Klipper's mesh behavior in unsupported ways. Make sure Z calibration happens at the correct point for the mesh that will be used for the print.

## Switch Offset

`z_calibration:switch_offset` is the distance from the probed switch body to the actual switch trigger point. It must be greater than `0.0`.

A starting value can often be taken from the switch data sheet:

- Omron D2F-5: about `0.5` mm
- Omron SSG-5H: about `0.7` mm

Start a little lower if you prefer less first-layer squish. For example, `0.46` mm can be a reasonable D2F-5 starting point.

The D2F-5 data sheet example:

![D2F switch offset example](https://user-images.githubusercontent.com/28778989/221305269-a68a013b-6456-4689-ad25-3f62968951bb.png)

The base calculation is:

```text
offset base = OP (operation position) - switch body height
     0.5 mm = 5.5 mm - 5 mm
```

Fine-tune `switch_offset` with first-layer tests after verifying the calibration. Decrease it to move the nozzle farther away from the bed. Increase it to move the nozzle closer.

## Negative Switch Offset

> **Warning:** `switch_offset` cannot be negative. If tuning suggests a negative value, something is wrong with the measurement or setup.

Check:

- The physical Z endstop.
- The Z endstop rod.
- The position where the switch body touches the endstop.

![Negative switch offset](https://user-images.githubusercontent.com/28778989/221305211-55783c0e-4a54-4e40-9683-93e36ead6bb9.png)

> **Warning:** Do not drive the endstop pin directly onto the switch actuator. That makes the measured height depend on changing forces in the mechanism and is not supported.

Touch the switch body in a safe and repeatable way instead.

## Probe Dock Position

If the probe docks to the bed instead of the gantry, docking can depend on the current Z height. With the default offset path, a large applied G-code offset after calibration may make docking fail.

As a workaround, reset the G-code offset only inside the attach or dock macro, then restore the previous state:

```text
SAVE_GCODE_STATE NAME=YOUR_MACRO_NAME
SET_GCODE_OFFSET Z=0.0

your macro content here...

RESTORE_GCODE_STATE NAME=YOUR_MACRO_NAME
```

This saves the calibrated offset, runs the attach or dock routine at a zero G-code Z offset, and restores the calibrated offset afterwards. If `offset_gcode` changes another state instead, use a matching printer-specific workaround.

## Next Step

After configuration, verify the result with [Testing and Tuning](https://github.com/protoloft/klipper_z_calibration/wiki/How-To-Test-It), then add calibration to your print flow with [Usage](https://github.com/protoloft/klipper_z_calibration/wiki/How-To-Use-It).
