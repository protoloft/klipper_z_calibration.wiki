# Troubleshooting

This page collects common problems and warnings that are easy to miss when reading the setup pages separately.

## Errors at Klipper Startup

These errors are reported while Klipper loads the configuration, before any command can run.

| Message | Cause and fix |
| --- | --- |
| `No z-endstop found for z_calibration` | Klipper has no endstop registered under a Z rail name. The message lists the endstops Klipper did register, which shows under which name your Z endstop actually appears. Check that the Z rail has a physical `endstop_pin`, or configure `endstop_pin` in `[z_calibration]` if the probe homes Z. See [Requirements: Kinematics](https://github.com/protoloft/klipper_z_calibration/wiki/Requirements#kinematics). |
| `A virtual endstop for z is not supported for z_calibration` | The Z rail uses `probe:z_virtual_endstop` and `[z_calibration]` has no `endstop_pin`. Either home Z from a physical endstop, or name the pin of the switch the nozzle triggers with `endstop_pin`. See [Configuration: Calibration Endstop](https://github.com/protoloft/klipper_z_calibration/wiki/How-To-Configure-It#calibration-endstop). |
| `A probe is needed for z_calibration` | No `[probe]` section is configured. The dockable probe must be set up before the plugin can load. |
| `Unable to parse <option> in z_calibration` | A position option is not a valid `x,y` pair, or a numeric option is `nan` or `inf`. All values have to be finite numbers. |
| `<option> in z_calibration cannot be blank` | `offset_gcode:` or `error_gcode:` is configured with an empty value. Remove the option or give it G-code. |
| `Klipper compatibility check failed for z_calibration: z_endstop_steppers` | No Z stepper is attached to the calibration endstop. Such an endstop cannot stop a probing move, so the plugin refuses to start rather than drive the nozzle into the bed. |
| `Klipper compatibility check failed for z_calibration: <topic>` | A live Klipper or Kalico object does not have the shape the plugin expects. This usually means an unsupported probe type is configured, or the firmware changed an API. Report the message together with the firmware version and the probe section. |

<!-- UNRELEASED:v2.0.0 -->
> **Unreleased in v2.0.0:** The registered endstop names in the missing-endstop message, the `endstop_pin` fix for both endstop errors, the blank-hook error, and the `z_endstop_steppers` check are new in v2.0.0 and are only available from the testing branch.
<!-- /UNRELEASED:v2.0.0 -->

## Errors While Running a Command

| Message | Cause and fix |
| --- | --- |
| `must home axes first` | Klipper does not report Z as homed. Run `G28` before `CALIBRATE_Z`. |
| `the z rail settings are unknown!` | The plugin could not read the Z rail's homing settings from the kinematics or a homing event. Configure `probing_speed`, `probing_second_speed`, `probing_retract_dist`, and `position_min` explicitly, or report the kinematics as an issue. |
| `probe switch not closed - probe not attached?` | See [The Probe Is Reported as Not Attached](#the-probe-is-reported-as-not-attached). |
| `probe samples exceed tolerance` | The samples at one position differ by more than `samples_tolerance` and the retries are used up. Check for nozzle ooze, a loose probe, or a sticking endstop pin, and see [Ooze Mitigation](https://github.com/protoloft/klipper_z_calibration/wiki/Ooze-Mitigation). |
| `offset ... is outside the configured range` | The calculated offset left `offset_margins`. See [The Offset Is Large or Outside the Margins](#the-offset-is-large-or-outside-the-margins). |
| `cannot find a bed position!` | Configure `bed_xy_position`, configure the mesh `zero_reference_position`, or pass `BED_POSITION` to `CALIBRATE_Z`. |
| `cannot find a nozzle position!` | Configure `nozzle_xy_position`, configure `[safe_z_home]`, or pass `NOZZLE_POSITION` to `CALIBRATE_Z`. With `endstop_pin` configured, `[safe_z_home]` is not a source: it positions the probe over the bed, not the nozzle over the switch. |
| `cannot find a switch position!` | Configure `switch_xy_position` or `switch_xy_offsets`, or pass `SWITCH_POSITION` to `CALIBRATE_Z`. |
| `cannot find a switch offset!` | Configure `switch_offset`, or pass `SWITCH_OFFSET` to the command. |
| `unable to parse <parameter>` | A position parameter is not a valid `x,y` pair of finite numbers. |
| `probe does not expose an MCU endstop` | The probe uses the legacy probing path and does not provide an endstop the plugin can probe with. Report this together with the firmware version and the `[probe]` section. |
| `probe did not return a result` | The probe session ran but returned no sample. Report this together with the firmware version and the `[probe]` section. |
| `probe does not support endstop queries` | The probe cannot be asked whether it is attached. Check that the probe is configured as a normally closed contact. |
| `must run CALIBRATE_Z first` | `CALCULATE_SWITCH_OFFSET` compares against the last calibration result. Run `CALIBRATE_Z` in the same session first. |

## The Calibrated G-Code Offset Disappears

> **Warning:** With the default offset path, do not run `CALIBRATE_Z` inside `SAVE_GCODE_STATE` and `RESTORE_GCODE_STATE`.

`RESTORE_GCODE_STATE` restores the previous G-code offset, so it also removes the offset that `CALIBRATE_Z` just applied.

## The First Layer Changes After Homing

> **Warning:** Do not home Z after `CALIBRATE_Z`. Homing Z establishes a new reference point, so the calibration must be run again after any later Z home.

## The Offset Is Large or Outside the Margins

Start from a reasonable manual Z offset and a safe Z `position_endstop`, which is `stepper_z:position_endstop` in classic kinematics. The plugin is intended to make a small automatic correction, not compensate for a badly configured Z reference.

If `CALIBRATE_Z` reports a possible new `position_endstop`, treat it as a suggestion only. Verify the setup mechanically and with slow manual moves before changing the configuration.

> **Note:** Use `offset_margins` to keep unexpected calculated offsets from being applied.

## The Probe Is Reported as Not Attached

The probe should be configured as normally closed so Klipper can detect whether it is attached. If calibration stops before probing with the magnetic probe, check:

- The attach macro.
- `start_gcode` and `before_switch_gcode`.
- Probe wiring and trigger state.
- Whether the probe is physically attached before magnetic probe probing starts.

## `CALCULATE_SWITCH_OFFSET` Reports a Negative Result

`switch_offset` must be positive. A negative calculated value usually means the nozzle is still too far from the bed or the switch body measurement is wrong.

Check the Z endstop, the endstop rod, and the position where the switch body touches the endstop.

> **Warning:** Do not drive the endstop pin directly onto the switch actuator. Touch the switch body in a repeatable way instead.

## The Installer Reports No Moonraker Configuration

Moonraker manages updates; it does not run the plugin. If neither
`~/printer_data/config/moonraker.conf` nor `~/klipper_config/moonraker.conf`
exists, the installer says so, skips the update manager section, and installs
the plugin anyway.

If Moonraker is installed somewhere else, rerun the installer with the path:

```bash
./klipper_z_calibration/install.sh -m /path/to/moonraker.conf
```

A path given with `-m` has to exist. The installer stops with exit status `1`
if it does not, instead of silently skipping the step you asked for.

<!-- UNRELEASED:v2.0.0 -->
> **Unreleased in v2.0.0:** Installing without Moonraker is new in v2.0.0 and is only available from the testing branch. Earlier versions stopped with an error and installed nothing.
<!-- /UNRELEASED:v2.0.0 -->

## The Installer Stops With a Backup Error

The installer writes a backup of `moonraker.conf` before it changes the update manager section, and it never overwrites an existing backup.

Backups go to `moonraker.conf.bak`, then `moonraker.conf.bak.001`, `.002`, and so on. When all 20 slots are in use, the installer stops with `all 20 backup slots are in use` and changes nothing. Remove or archive the old backup files, then run the installer again.

<!-- UNRELEASED:v2.0.0 -->
> **Unreleased in v2.0.0:** Numbered backup slots and this error are new in v2.0.0 and are only available from the testing branch.
<!-- /UNRELEASED:v2.0.0 -->

## Adaptive Mesh Results Look Wrong

When using bed mesh, calibrate at the mesh `zero_reference_position` or pass the correct `BED_POSITION` to `CALIBRATE_Z`.

> **Warning:** Adaptive mesh macros may change the mesh area and zero reference at runtime. Make sure the calibration point matches the mesh that will be used for the print.

## Nozzle Probing Is Inconsistent

Check for nozzle ooze before changing calibration math. Material on the nozzle can affect any nozzle-contact endstop.

See [Ooze Mitigation](https://github.com/protoloft/klipper_z_calibration/wiki/Ooze-Mitigation).

For setup constraints that are not specific to one failure message, see [Known Limitations](https://github.com/protoloft/klipper_z_calibration/wiki/Known-Limitations).

## Probe Docking Fails After Calibration

If the probe docks to the bed and the default offset path is used, a large applied G-code offset can affect the docking height.

Reset the G-code offset inside the attach or dock macro, then restore the previous state:

```text
SAVE_GCODE_STATE NAME=YOUR_MACRO_NAME
SET_GCODE_OFFSET Z=0.0

your macro content here...

RESTORE_GCODE_STATE NAME=YOUR_MACRO_NAME
```

## offset_gcode Macro Does Not See the Offset

`offset_gcode` receives the calculated correction as `params.Z`. If the hook calls another macro, that value is not forwarded automatically.

Use:

```text
[z_calibration]
offset_gcode:
    _APPLY_Z_CALIBRATION_OFFSET Z={params.Z}
```

Not:

```text
[z_calibration]
offset_gcode:
    _APPLY_Z_CALIBRATION_OFFSET
```

The same rule applies to `error_gcode`: pass `ERROR="{params.ERROR}"` when calling another macro that needs the error text.

## Reset Does Not Work With Custom offset_gcode

`SET_GCODE_OFFSET Z=0.0` resets the default G-code offset path. If `offset_gcode` changes another state, such as kinematic position, reset that custom state with a matching printer-specific procedure.
