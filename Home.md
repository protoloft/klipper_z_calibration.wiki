# Automatic Z-Calibration for Klipper

This wiki documents the `z_calibration` plugin for Klipper and Kalico. The plugin measures the relationship between a nozzle-contact Z endstop, a detachable magnetic switch probe, and the print surface, then applies the result. By default it uses Klipper's `SET_GCODE_OFFSET`; custom setups can use `offset_gcode` to apply the result differently.

The goal is to make the first layer less sensitive to nozzle changes, flex plate changes, printhead changes, temperature changes, and small shifts in the Z endstop position. You should still start from a reasonable manual Z offset before relying on automatic calibration.

<!-- UNRELEASED:v1.2.0 -->
> **Version note:** This wiki documents `v1.2.0`, which is not released yet. Sections marked *Unreleased in v1.2.0* describe the newest changes and are only available from the testing branch. See the [Changelog](https://github.com/protoloft/klipper_z_calibration/wiki/Changelog) for the full list.
<!-- /UNRELEASED:v1.2.0 -->

## Start Here

Use this path if you are setting up the plugin for the first time:

| Step | Page | Goal |
| --- | --- | --- |
| 1 | [Requirements](https://github.com/protoloft/klipper_z_calibration/wiki/Requirements) | Confirm the printer has the required endstop and probe setup. |
| 2 | [How It Works](https://github.com/protoloft/klipper_z_calibration/wiki/What-It-Does) | Understand what the plugin measures. |
| 3 | [Installation](https://github.com/protoloft/klipper_z_calibration/wiki/How-To-Install-It) | Install the plugin and update manager entry. |
| 4 | [Configuration](https://github.com/protoloft/klipper_z_calibration/wiki/How-To-Configure-It) | Add and tune `[z_calibration]`. |
| 5 | [Configuration Examples](https://github.com/protoloft/klipper_z_calibration/wiki/Configuration-Examples) | Adapt a short template to your printer. |
| 6 | [Testing and Tuning](https://github.com/protoloft/klipper_z_calibration/wiki/How-To-Test-It) | Verify the calculated offset safely. |
| 7 | [Usage](https://github.com/protoloft/klipper_z_calibration/wiki/How-To-Use-It) | Add `CALIBRATE_Z` to the print start flow. |

If calibration behaves unexpectedly, check [Known Limitations](https://github.com/protoloft/klipper_z_calibration/wiki/Known-Limitations) and [Troubleshooting](https://github.com/protoloft/klipper_z_calibration/wiki/Troubleshooting) before changing multiple settings at once.

## Quick Setup Checklist

- Hardware uses a physical nozzle-contact Z endstop.
- Magnetic probe attaches, docks, and triggers reliably.
- Normal homing works.
- QGL, Z tilt, or the equivalent leveling routine works if the printer uses one.
- Plugin is installed and Klipper or Kalico has been restarted.
- `[z_calibration]` has a valid switch position, bed position, and positive `switch_offset`.
- `CALIBRATE_Z` has been verified with slow manual moves before printing.
- Print start macro does not home Z after `CALIBRATE_Z`.

## Main Concepts

The plugin needs two independent references:

- The nozzle touches a physical Z endstop. This records the nozzle height.
- The magnetic probe touches the print surface. This records the bed height.

The plugin also probes the body of the magnetic probe switch on the Z endstop. With the configured `switch_offset`, it can calculate the current nozzle-to-bed correction and apply it through the default G-code offset path or a custom `offset_gcode` hook.

The most important tuning rule is:

> A smaller `switch_offset` moves the nozzle farther away from the bed. A larger `switch_offset` moves the nozzle closer to the bed.

## Safety

Use this plugin at your own risk. Incorrect printer configuration can damage hardware.

Before using automatic calibration in a print:

- Make sure normal homing works.
- Make sure the probe attaches, docks, and triggers reliably.
- Verify the result slowly with manual moves.
- Remove other offset commands that would conflict with calibration.
- Do not leave the printer unattended while printing.

For constraints that affect setup and print start macros, read [Known Limitations](https://github.com/protoloft/klipper_z_calibration/wiki/Known-Limitations).

## Wiki Map

- [Why this plugin exists](https://github.com/protoloft/klipper_z_calibration/wiki/Why-This)
- [Requirements](https://github.com/protoloft/klipper_z_calibration/wiki/Requirements)
- [How it works](https://github.com/protoloft/klipper_z_calibration/wiki/What-It-Does)
- [Installation](https://github.com/protoloft/klipper_z_calibration/wiki/How-To-Install-It)
- [Configuration](https://github.com/protoloft/klipper_z_calibration/wiki/How-To-Configure-It)
- [Configuration examples](https://github.com/protoloft/klipper_z_calibration/wiki/Configuration-Examples)
- [Usage and commands](https://github.com/protoloft/klipper_z_calibration/wiki/How-To-Use-It)
- [Testing and tuning](https://github.com/protoloft/klipper_z_calibration/wiki/How-To-Test-It)
- [Ooze mitigation](https://github.com/protoloft/klipper_z_calibration/wiki/Ooze-Mitigation)
- [Known limitations](https://github.com/protoloft/klipper_z_calibration/wiki/Known-Limitations)
- [Troubleshooting](https://github.com/protoloft/klipper_z_calibration/wiki/Troubleshooting)
- [Changelog](https://github.com/protoloft/klipper_z_calibration/wiki/Changelog)
