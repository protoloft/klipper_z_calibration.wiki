# Configuration Examples

This page provides short templates for common setups. Treat them as starting points, not complete printer configurations.

Replace every placeholder with values from your printer, then verify the behavior with [Testing and Tuning](https://github.com/protoloft/klipper_z_calibration/wiki/How-To-Test-It).

> **Warning:** Do not copy coordinates from another printer. Wrong endstop, switch, or bed positions can move the nozzle into unsafe areas.

## Minimal Z Calibration

Use this when `[safe_z_home]` provides the nozzle endstop position and `[bed_mesh]` provides `zero_reference_position`.

```text
[z_calibration]
switch_xy_offsets:    <X,Y offset from nozzle position to probe switch body>
switch_offset:        <positive switch trigger offset>
start_gcode:          ATTACH_PROBE
end_gcode:            DOCK_PROBE
```

If no bed mesh zero reference is configured, add `bed_xy_position`.

```text
bed_xy_position:      <X,Y bed position to probe>
```

## Attach Probe After Nozzle Probing

Use `before_switch_gcode` when the probe should be attached only after the nozzle has touched the Z endstop.

```text
[z_calibration]
switch_xy_offsets:    <X,Y offset from nozzle position to probe switch body>
bed_xy_position:      <X,Y bed position to probe>
switch_offset:        <positive switch trigger offset>
before_switch_gcode:  ATTACH_PROBE
end_gcode:            DOCK_PROBE
```

## Probe as Z Endstop

<!-- UNRELEASED:v2.0.0 -->
> **Unreleased in v2.0.0:** This example needs `endstop_pin`, which is new in v2.0.0 and is only available from the testing branch.
<!-- /UNRELEASED:v2.0.0 -->

Use `endstop_pin` when the dockable probe homes Z and the switch the nozzle triggers is not an endstop of any stepper.

```text
[stepper_z]
endstop_pin: probe:z_virtual_endstop

[z_calibration]
endstop_pin:          <pin of the Z switch the nozzle triggers>
nozzle_xy_position:   <X,Y position where the nozzle touches the switch>
switch_xy_offsets:    <X,Y offset from nozzle position to probe switch body>
bed_xy_position:      <X,Y bed position to probe>
switch_offset:        <positive switch trigger offset>
end_gcode:            DOCK_PROBE
```

The probe has to be attached for `G28 Z`, so attach it before homing instead of in `start_gcode`. It then stays attached for the whole `CALIBRATE_Z` - the nozzle touches the switch at a different X,Y than the probe hangs at - and is docked in `end_gcode`.

`nozzle_xy_position` is required here, because `[safe_z_home]` positions the probe over the bed, not the nozzle over the switch.

Add `start_gcode: DOCK_PROBE` and `before_switch_gcode: ATTACH_PROBE` only if the attached probe cannot be there while the nozzle touches the switch.

## Toolchanger With Per-Tool Z Offsets

A toolchanger has two independent Z corrections: the absolute distance from the nozzle to the print surface, and the difference between the tools. `CALIBRATE_Z` measures the first one for a reference tool. A per-tool calibration such as [Axiscope](https://github.com/nic335/Axiscope) or `[tools_calibrate]` measures the second one by touching the same Z switch with every nozzle.

They do not conflict, because the two results live in separate layers that add up:

```text
toolhead Z = G-code Z
           + G-code offset                       <- CALIBRATE_Z
           + gcode_z_offset of the active tool   <- per-tool calibration
```

`klipper-toolchanger` applies the per-tool offset as its own move transform, not through `SET_GCODE_OFFSET`, and a tool change saves the G-code offset and restores it afterwards. So use the built-in offset path and do not route the result into the per-tool offset with `offset_gcode`; those offsets belong to the per-tool calibration.

Both can share the pin of the Z switch. Klipper gives each section its own endstop, but the polarity comes from whichever section it reads first, so write it identically in both:

```text
[axiscope]
pin: !PG15
zswitch_x_pos: <X position of the Z switch>
zswitch_y_pos: <Y position of the Z switch>
zswitch_z_pos: <Z position of the Z switch plus clearance>

[z_calibration]
endstop_pin:          !PG15
nozzle_xy_position:   <X,Y position where the nozzle touches the Z switch>
switch_xy_offsets:    <X,Y offset from nozzle position to probe switch body>
bed_xy_position:      <X,Y bed position to probe>
switch_offset:        <positive switch trigger offset>
end_gcode:            DOCK_PROBE
```

The probe homes Z here too, so attach it before `G28` and leave it attached through `CALIBRATE_Z`.

`endstop_pin` is only needed when the probe homes Z through `probe:z_virtual_endstop`, which is what a per-tool probe setup does. With a physical Z endstop, leave it out.

Run the per-tool calibration once after mechanical changes, and `CALIBRATE_Z` from `PRINT_START` with the reference tool active. The reference tool is the tool whose per-tool offsets are zero. `CALIBRATE_Z` measures the nozzle that touches the switch, so with another tool the result already contains that tool's Z delta, and the toolchanger transform adds it again.

> **Warning:** `nozzle_xy_position` is a toolhead coordinate, while `zswitch_x_pos` and `zswitch_y_pos` are G-code coordinates. The numbers are the same only while the active tool has no G-code X/Y offsets, which is the case for the reference tool. See [Known Limitations](https://github.com/protoloft/klipper_z_calibration/wiki/Known-Limitations#positions-are-toolhead-coordinates).

<!-- UNRELEASED:v2.0.0 -->
> **Unreleased in v2.0.0:** `endstop_pin` is new in v2.0.0 and is only available from the testing branch. Everything else in this section applies to earlier releases as well.
<!-- /UNRELEASED:v2.0.0 -->

### Calibrating With Any Tool Active

The reference tool is the simple case. A toolchanger that homes, calibrates, and starts a print with whatever tool happens to be on the carriage needs to undo what the transform adds. Both effects described above are known, so both can be compensated from the configuration:

- The Z result of `CALIBRATE_Z` already contains the active tool's Z difference, and the toolchanger adds `gcode_z_offset` again on every move. Subtract it once after the result has been applied.
- The configured positions are toolhead coordinates for the reference tool. For another tool, pass positions shifted by that tool's X/Y offsets, so its nozzle lands on the switch and its probe on the bed site.

`end_gcode` runs after the offset has been applied and is the place for the Z part. It also runs after a failed `CALIBRATE_Z`, so guard the adjustment with `last_query`, which is only `True` after a successful run; without the guard a failed calibration would shift the Z offset:

```text
[z_calibration]
...
end_gcode:
    DOCK_PROBE
    {% set tool = printer.toolchanger.tool %}
    {% if tool and printer.z_calibration.last_query %}
        SET_GCODE_OFFSET Z_ADJUST={printer[tool].gcode_z_offset * -1} MOVE=1
    {% endif %}
```

The X/Y part goes into the `PRINT_START` macro that calls `CALIBRATE_Z`. The transform adds the tool offsets to the G-code coordinate, so the toolhead coordinate that puts this tool's nozzle on the switch is the configured position plus the tool's offsets:

```text
{% set tool = printer.toolchanger.tool %}
{% if tool %}
    {% set dx = printer[tool].gcode_x_offset %}
    {% set dy = printer[tool].gcode_y_offset %}
    CALIBRATE_Z NOZZLE_POSITION={nozzle_x + dx},{nozzle_y + dy} SWITCH_POSITION={switch_x + dx},{switch_y + dy} BED_POSITION={bed_x + dx},{bed_y + dy}
{% else %}
    CALIBRATE_Z
{% endif %}
```

Skip the X/Y part when every tool's nozzle reaches the switch and every probe reaches its bed site from the configured positions anyway, which is the case for small offsets and a switch with a generous contact plate. `CALIBRATE_Z` still reports the tool offset warning with a non-reference tool; with both compensations in place it is expected. This setup was contributed by a multi-tool user; thanks for sharing it.

## Bed Mesh Zero Reference

For new bed mesh configurations, prefer `zero_reference_position`. If `bed_xy_position` is omitted, `CALIBRATE_Z` uses this mesh position.

```text
[bed_mesh]
zero_reference_position: <X,Y mesh reference position>

[z_calibration]
switch_xy_offsets:       <X,Y offset from nozzle position to probe switch body>
switch_offset:           <positive switch trigger offset>
start_gcode:             ATTACH_PROBE
end_gcode:               DOCK_PROBE
```

> **Legacy:** `relative_reference_index` is deprecated in Klipper. The plugin can still read it when Klipper exposes it, but new configurations should use `zero_reference_position`.

## Current Option Names

Current refactored releases use these option names:

```text
[z_calibration]
offset_margins:  -1.0,1.0
safe_z_height:   20
#offset_gcode:   <optional custom offset application G-code>
#error_gcode:    <optional error handling G-code>
```

Remove the old `max_deviation` and `clearance` options from `[z_calibration]`.

> **Warning:** Do not leave removed options in the configuration as active legacy settings. From version 2.0.0 on, the implementation no longer reads them.

## Explicit Positions

Use explicit positions when `[safe_z_home]` or `[bed_mesh]` cannot provide the needed coordinates.

```text
[z_calibration]
nozzle_xy_position:   <X,Y position where the nozzle touches the Z endstop>
switch_xy_position:   <X,Y position where the probe switch body touches the Z endstop>
bed_xy_position:      <X,Y bed position to probe>
switch_offset:        <positive switch trigger offset>
start_gcode:          ATTACH_PROBE
end_gcode:            DOCK_PROBE
```

`switch_xy_offsets` can be used instead of `switch_xy_position` when the switch body position is easier to express as an offset from the nozzle position.

## Custom offset_gcode

By default, `CALIBRATE_Z` resets the old G-code Z offset and applies the calculated value with `SET_GCODE_OFFSET`. Configure `offset_gcode` only when another system needs to apply the result differently. The main use case is a multiple-toolhead or toolchanger printer where the correction must be applied to tool-specific state.

The calculated offset is available as `params.Z`.

```text
[z_calibration]
switch_xy_offsets:    <X,Y offset from nozzle position to probe switch body>
bed_xy_position:      <X,Y bed position to probe>
switch_offset:        <positive switch trigger offset>
start_gcode:          ATTACH_PROBE
end_gcode:            DOCK_PROBE
offset_gcode:
    SET_GCODE_OFFSET Z=0.0
    SET_GCODE_OFFSET Z_ADJUST={params.Z|float}
```

This example matches the built-in behavior. It is useful as a starting point before replacing the offset application with printer-specific commands.

## Passing Hook Values to Macros

`offset_gcode` and `error_gcode` are G-code templates. If they call another macro, pass the received hook parameter to that macro explicitly.

```text
[z_calibration]
offset_gcode:
    _APPLY_Z_CALIBRATION_OFFSET Z={params.Z}
error_gcode:
    _Z_CALIBRATION_ERROR ERROR="{params.ERROR}"

[gcode_macro _APPLY_Z_CALIBRATION_OFFSET]
gcode:
    {% set offset = params.Z|float %}
    SET_GCODE_OFFSET Z=0.0
    SET_GCODE_OFFSET Z_ADJUST={offset}

[gcode_macro _Z_CALIBRATION_ERROR]
gcode:
    RESPOND TYPE=error MSG="Z calibration failed: {params.ERROR}"
```

Do not use only `_APPLY_Z_CALIBRATION_OFFSET` as the `offset_gcode` value unless that macro does not need the calculated offset. Without `Z={params.Z}`, the called macro has no `params.Z`.

## error_gcode Buzzer

Use `error_gcode` when the printer should react to a failed `CALIBRATE_Z`. One common use is sounding an internal buzzer, then printing the error message.

```text
[z_calibration]
error_gcode:
    _Z_CALIBRATION_ERROR ERROR="{params.ERROR}"

[gcode_macro _Z_CALIBRATION_ERROR]
gcode:
    M300 S880 P300
    M300 S440 P300
    RESPOND TYPE=error MSG="Z calibration failed: {params.ERROR}"
```

`M300` is a common buzzer macro name, but it is not guaranteed to exist on every Klipper configuration. Replace it with the buzzer or notification macro used by your printer.

## Kinematic Position offset_gcode

Some toolchanger or custom kinematic setups may need the calibration result to change the toolhead kinematic position instead of Klipper's G-code offset.

> **Warning:** Klipper documents [`SET_KINEMATIC_POSITION`](https://www.klipper3d.org/G-Codes.html#set_kinematic_position) as a low-level position-tracking command. Use this only when the printer architecture requires it and verify the behavior with slow moves before printing.

```text
[z_calibration]
switch_xy_offsets:    <X,Y offset from nozzle position to probe switch body>
bed_xy_position:      <X,Y bed position to probe>
switch_offset:        <positive switch trigger offset>
start_gcode:          ATTACH_PROBE
end_gcode:            DOCK_PROBE
offset_gcode:
    {% set offset = params.Z|float %}
    {% set current_z = printer.toolhead.position.z|float %}
    SET_KINEMATIC_POSITION SET_HOMED= Z={current_z - offset}
```

The empty `SET_HOMED=` is intentional. Without it, Klipper's command default changes the homed-axis state.

## Multiple Klipper Instances

The installer can check and restart numbered Klipper services:

```bash
./klipper_z_calibration/install.sh -n 2
```

The installer expects services named `klipper-1`, `klipper-2`, and so on.

> **Note:** The Moonraker update manager block written by the installer still uses `managed_services: klipper`. If your Moonraker setup uses numbered or custom service names, adjust that line in `moonraker.conf`.

## Next Step

After adapting a template, continue with [Testing and Tuning](https://github.com/protoloft/klipper_z_calibration/wiki/How-To-Test-It).
