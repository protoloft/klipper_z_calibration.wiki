# Changelog

Release notes for `klipper_z_calibration`.

Action-needed notes in this changelog are historical. They apply when upgrading from the listed version, not as current setup instructions. Release dates are the GitHub release publish dates, which can differ from the tag creation dates by a day or two.

## v1.2.0 (Unreleased: testing/z-calibration-refactor)

<!-- UNRELEASED:v1.2.0 -->
> **Note:** This version is not released yet. It is available from the `testing/z-calibration-refactor` branch for testing. Pages in this wiki mark its newest changes with *Unreleased in v1.2.0*.
<!-- /UNRELEASED:v1.2.0 -->

New:

- Optional `endstop_pin` in `[z_calibration]`: names the pin of a Z switch that is no stepper's endstop, so a dockable probe can stay the Z homing endstop via `probe:z_virtual_endstop` while `CALIBRATE_Z` still measures against the switch. The probe must then be attached for `G28 Z` and can stay attached for the whole calibration. In this mode `[safe_z_home]` is no longer a nozzle position fallback - its position is over the bed, and probing there would drive the nozzle into the bed - so `nozzle_xy_position` or the `NOZZLE_POSITION` parameter is required, and the position endstop suggestion names the probe `z_offset` (or nothing for routed per-tool probes).
- `offset_gcode` applies the calculated offset through a custom G-code template instead of the built-in `SET_GCODE_OFFSET` path, mainly for multi-toolhead and toolchanger systems.
- `error_gcode` reacts to `CALIBRATE_Z` failures, for example with a buzzer or a notification.

Calibration and safety fixes:

- Support current Klipper's probe-session Z homing: the Z rail settings are read from the kinematics at startup and "is Z homed" comes solely from Klipper's `homed_axes` status. On Klipper builds newer than 2026-05, `CALIBRATE_Z` refused with `must home axes first` although Z was homed through the probe; Kalico and Klipper v0.13.0 were not affected.
- Refuse to start when no Z stepper is attached to the calibration endstop - such an endstop cannot stop a probing move, and the nozzle would be driven into the bed.
- Take the Z homing settings from the rail that registered the Z endstop. On `corexz` and `hybrid_corexz` the X rail answered before, so probing used the X homing speed and the X `position_min` unless configured explicitly.
- Retract after bed probing on Klipper, and between the fast bed probe and the samples when `probing_first_fast` is enabled, so both firmwares end at the same height and the slow probe never starts on a still-pressed probe.
- Warn when `CALIBRATE_Z` or `PROBE_Z_ACCURACY` runs with a `[toolchanger]` tool that has per-tool offsets. The positions are toolhead coordinates and the result is the absolute correction for the nozzle that touched the switch, which the toolchanger transform shifts by the tool offsets again.
- Harden error handling and validation: `end_gcode` runs when `start_gcode` fails, a failing `end_gcode` no longer hides the calibration error, `nan`/`inf` are rejected for every numeric option, blank `offset_gcode`/`error_gcode` hooks are rejected, hook parameters stay a single line, and diagnostics improved (registered endstop names are listed when no Z endstop is found, a `safe_z_height` fallback to 20 mm is logged).

Compatibility:

- Klipper's `generic_cartesian` kinematics ([issue #169](https://github.com/protoloft/klipper_z_calibration/issues/169)), wrapped probe endstops on new Klipper (#177), every pin modifier on `endstop_pin`, the primary Z endstop when several registered names match, and Kalico installs through `klippy/plugins`. Helper modules load from the repository checkout through the linked `z_calibration.py`, so the clone has to stay in place.

Installer and Moonraker:

- Moonraker is now optional, new updater sections get `channel: stable`, and rerunning `install.sh` migrates an existing no-channel section (`channel:` and `channel =` forms; explicit channels stay untouched). `moonraker.conf` backups are kept instead of overwritten.
- More robust runs: exact systemd unit matching, a failed service restart is reported instead of aborting the install, `-u` works without a reachable Klipper service, warns about files a moved checkout left behind, and skips the restart when nothing was uninstalled; `-h` prints the usage and exits successfully, and error paths use exit status `1`.

Removed:

- The old `max_deviation` and `clearance` options.

Action needed:

- Replace `max_deviation` with `offset_margins`.
- Replace `clearance` with `safe_z_height`.
- Keep the cloned repository in place after installation.
- On Kalico, enable `[danger_options] allow_plugin_override: True`.
- If your existing `[update_manager z_calibration]` section has no `channel`, rerun `~/klipper_z_calibration/install.sh` or manually add `channel: stable` and restart Moonraker. Normal Moonraker updates do not migrate this automatically.
- If `offset_gcode` or `error_gcode` calls another macro, forward the hook parameter explicitly, for example `Z={params.Z}` or `ERROR="{params.ERROR}"`.
- On `corexz` and `hybrid_corexz` printers, check the probing behavior after updating. If `probing_speed`, `probing_second_speed`, `probing_retract_dist`, or `position_min` were not configured explicitly, they now come from the Z rail instead of the X rail.
- If your `start_gcode` attaches the probe, check that running `end_gcode` after a failed attach is safe on your printer. It did not run in that case before.

## v1.1.3 (2025-05-07)

- Fix compatibility with Klipper not getting the Z endstop.

## v1.1.2 (2024-08-01)

- Fix compatibility with Klipper not reading the `zero_reference_position` from the bed mesh.

## v1.1.1 (2024-07-30)

- Revise error messages and other messages.

## v1.1.0 (2024-06-16)

- Fix not reading the `safe_z_home` position.
- Add a G-code parameter for the switch position.
- Add a G-code parameter for the switch offset.

## v1.0.3 (2024-06-10)

- Restore compatibility with Klipper.
- Add a G-code parameter for the nozzle position.
- Use probe session to indicate multiple probes.

## v1.0.2 (2023-06-28)

- Add support for the new bed mesh `zero_reference_position`, which replaces `zero_reference_index`.
- Deprecate `clearance` and `max_deviation`, which were introduced in version `v1.0.0`.

## v1.0.1 (2023-05-08)

- Fix a parsing error when only one value was defined for `offset_margins`.
- Remove the `max_deviation` default value so `offset_margins` can be configured.

## v1.0.0 (2023-04-25)

- Move documentation to the wiki.
- Split movement from dock to endstop into separate X and Y moves.
- Add an option to wiggle after nozzle probing. Thanks to [poernahi](https://github.com/poernahi).
- Make `nozzle_xy_position` optional. It now defaults to the `safe_z_home` position. Inspired by [whi-tw](https://github.com/whi-tw).
- Make `switch_xy_position` optional. It can be replaced by the new `switch_xy_offsets` parameter, which adds offsets to the nozzle position.
- Remove deprecated separate X and Y position parameters.
- Output the offset result with the underlying formula.
- Output a new Z `position_endstop` value based on the current offset. This can be used as a reference when adjusting the configuration.
- Deprecate `clearance` and replace it with `safe_z_height` because the behavior changed. `safe_z_height` is an absolute Z position to move to.
- Deprecate `max_deviation` and replace it with `offset_margins`, which accepts either one symmetric value or two values as `min,max`.
- Add the `CALCULATE_SWITCH_OFFSET` command for manual estimation of `switch_offset`.
- Update the installation script so it can add the Moonraker update manager section and uninstall the plugin.

Action needed:

- Move from `clearance` to `safe_z_height`.
- Move from `max_deviation` to `offset_margins` and fine-tune the values.
- Change to combined position parameters if separate X and Y parameters are still used.

## v0.9.2 (2022-07-08)

- Dock the probe again before throwing an error when `end_gcode` is used. Thanks to top-gun.
- Make probing more consistent by using the probing sequence for bed probing.
- Improve safety by checking for an attached probe after movement to the probing position.

## v0.9.1 (2022-04-06)

- Remove the dummy system service for Moonraker's update manager.

Action needed:

- When upgrading from a version before `v0.9.1`, update this plugin and Moonraker.
- Edit `moonraker.conf`.
- Run the `install.sh` script again.

## v0.9.0 (2022-04-05)

- Merge the X and Y position configurations into combined X,Y parameters.
- Add an optional `CALIBRATE_Z` parameter for the bed probing position.
- Remove the restriction on relative reference index in the `[bed_mesh]` section.
- Merge back small changes from the failed Klipper pull request.
- Remove example configurations because they confused many users.

Action needed:

- Update your configuration for the combined X,Y position parameters.

## v0.8.1 (2022-02-21)

- Read the relative reference index of the bed mesh each time calibration is performed, so adaptive mesh macros can be used.
- Check for homed axes and attached probe just before use.
- Add a new Z tilt macro in the examples.
- Improve documentation for installation, configuration, and `switch_offset`.

## v0.8.0 (2021-08-09)

- Add configuration options for executing G-code commands, useful for Voron V1 users.
- Fix configuring `z_calibration` too early. Thanks to Frix-x.
- Add new example configurations.

Action needed:

- See [Moonraker Update Manager](https://github.com/protoloft/klipper_z_calibration/wiki/How-To-Install-It#moonraker-update-manager) for the Moonraker update.

## v0.7.0 (2021-06-23)

- Add the `PROBE_Z_ACCURACY` command.
- Rename the dummy service. The configuration must be adjusted for this.
- Fix `_SET_ACC` macro.

## v0.6.2 (2021-06-01)

- Add Moonraker update capability.

## v0.5 (2021-05-30)

- Add compatibility with newer versions of Klipper.

## v0.4 (2021-05-17)

- Allow the old `calibrate_z:probe_bed_x` and `calibrate_z:probe_bed_y` settings to be omitted when the bed mesh `relative_reference_index` can be used by default.

## v0.3 (2021-05-13)

- Add an option to quickly probe down before recording probing samples.
- Allow indirect properties from other sections to be customized.

## v0.2 (2021-05-12)

- Improve probing repeatability by using the probing procedure instead of the homing procedure.
