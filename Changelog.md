# Changelog

Release notes for `klipper_z_calibration`.

Action-needed notes in this changelog are historical. They apply when upgrading from the listed version, not as current setup instructions. Release dates are the GitHub release publish dates, which can differ from the tag creation dates by a day or two.

## v1.2.0 (Unreleased: testing/z-calibration-refactor)

<!-- UNRELEASED:v1.2.0 -->
> **Note:** This version is not released yet. It is available from the `testing/z-calibration-refactor` branch for testing. Pages in this wiki mark its newest changes with *Unreleased in v1.2.0*.
<!-- /UNRELEASED:v1.2.0 -->

- Do not fall back to `[safe_z_home]` for the nozzle position when `endstop_pin` is configured. The probe homes Z in that setup, so `home_xy_position` is a position over the bed and probing for the calibration switch there would drive the nozzle into the bed. `nozzle_xy_position` or the `NOZZLE_POSITION` parameter is now required.
- Retract by `probing_retract_dist` after bed probing on Klipper, so `end_gcode` starts from the same height as on Kalico. The two probing paths ended at different heights before.
- Retract between the fast bed probe and the recorded samples when `probing_first_fast` is enabled. Without it the slow probe started on the trigger point of the fast one and either failed with "Probe triggered prior to movement" or repeated the fast result. Klipper only; Kalico probes the bed through a path that already retracts.
- Accept every Klipper pin modifier on `endstop_pin`. A `~` prefix was not stripped before the pin was shared, so Klipper rejected it with "Invalid pin description" at startup.
- Run `end_gcode` when `start_gcode` fails. An attach macro that aborts halfway is now followed by the dock macro, the way a failure later in the run already was.
- Report the calibration error instead of the `end_gcode` error when both fail. The docking attempt still runs and its failure is logged to `klippy.log`.
- Read the Z rail settings from the kinematics at startup instead of waiting for a homing event, and decide "is Z homed" solely from Klipper's `homed_axes` status. Klipper homes a `probe:z_virtual_endstop` Z through a probe session since 2026-05 and no longer fires `homing:home_rails_end` for it, so `CALIBRATE_Z` refused with `must home axes first` on current Klipper although Z was homed. Kalico and Klipper v0.13.0 were not affected.
- Install without Moonraker. A missing `moonraker.conf` skips the update manager section instead of stopping the installer; a path given with `-m` still has to exist.
- Recognize `channel = stable` as well as `channel: stable` in an existing updater section. Moonraker accepts both, and the missing case appended a duplicate option that stopped Moonraker.
- Do not restart Klipper when `install.sh -u` found nothing to uninstall.
- Match systemd unit names exactly in the installer, continue with a notice when a service restart fails - multi-instance setups often have no plain `moonraker` unit - and uninstall without a reachable Klipper service.
- Warn when uninstalling leaves a plugin file behind that belongs to a moved or renamed checkout, instead of reporting a clean tree.
- Print the usage and exit successfully on `install.sh -h`.
- Reject `nan` and `inf` for every numeric option, not only for positions. Klipper's own bounds let `inf` through.
- Use the primary Z endstop when more than one registered name matches.
- Pass the nested MCU endstop to the legacy probing move when Klipper wraps the probe endstop (#177).
- Name the probe `z_offset` in the position endstop suggestion when the probe homes Z, and name no option at all when a routed per-tool probe does not report the homing reference as its own `z_offset`.
- Add an optional `endstop_pin` to `[z_calibration]`. It names the pin of a Z switch that is not the endstop of any stepper, so the dockable probe can stay the Z homing endstop via `probe:z_virtual_endstop` while `CALIBRATE_Z` still measures against the switch. The probe must then be attached for `G28 Z`, so it is attached before homing rather than in `start_gcode`; it can stay attached for the whole calibration.
- Refuse to start when no Z stepper is attached to the calibration endstop. Such an endstop cannot stop a probing move, so the nozzle would be driven into the bed.
- Find the Z endstop under Klipper's `generic_cartesian` kinematics, which builds the Z axis from a `[carriage]` section instead of `[stepper_z]` ([issue #169](https://github.com/protoloft/klipper_z_calibration/issues/169)).
- Take the Z homing settings from the rail that registered the calibration endstop. On `corexz` and `hybrid_corexz`, the X rail answered for Z before, so probing used the X homing speed and the X `position_min` unless the options were configured explicitly.
- List the registered endstop names when no Z endstop is found.
- Warn in `klippy.log` when `safe_z_height` falls back to 20 mm.
- Reject an empty `offset_gcode` or `error_gcode` instead of accepting a hook that silently does nothing.
- Pass G-code hook parameters as a single line, so a multi-line error text no longer splits the generated G-code.
- Name `BED_POSITION` instead of `NOZZLE_POSITION` in the error about a missing bed position.
- Keep older `moonraker.conf` backups instead of overwriting them, and stop the installer with a clear message when all backup slots are in use.
- Stop the installer with exit status `1` instead of `exit -1`, which the shell reported as `255`.
- Add Klipper/Kalico compatibility helpers.
- Support Kalico installs through `klippy/plugins`.
- Load helper modules from the repository checkout through the linked `z_calibration.py` path.
- Add Moonraker update manager `channel: stable` for new installer-created sections.
- Keep existing explicit Moonraker update channels (`stable`, `beta`, or `dev`) unchanged.
- Allow rerunning `install.sh` to add `channel: stable` to an existing `[update_manager z_calibration]` section that has no channel.
- Add `offset_gcode` for applying the calculated offset through a custom G-code template. The main use case is multiple-toolhead or toolchanger systems that need printer-specific offset handling instead of the built-in `SET_GCODE_OFFSET` path.
- Add `error_gcode` for reacting to `CALIBRATE_Z` failures through a custom G-code template, for example by sounding an internal buzzer or sending a notification.
- Remove support for old `[z_calibration]` options `max_deviation` and `clearance`.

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
