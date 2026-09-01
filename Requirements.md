# Requirements

Use this page to confirm that your printer and Klipper or Kalico configuration are compatible before installing the plugin.

## Hardware

The plugin requires both of these Z references:

- A physical Z endstop that is triggered by the tip of the nozzle, similar to the standard Voron V1/V2 endstop.
- A magnetic switch-based probe mounted on the printhead, such as [Annex Quickdraw Probe](https://github.com/Annex-Engineering/Quickdraw_Probe) or [Klicky Probe](https://github.com/jlas1/Klicky-Probe).

> **Warning:** A virtual probe pin cannot take the place of the switch the nozzle triggers. The nozzle has to close a real contact.

That switch does not have to be the endstop that homes Z. If the probe homes Z through `probe:z_virtual_endstop`, name the switch pin with `endstop_pin` in `[z_calibration]` and the plugin sets up its own endstop on it. See [Configuration: Calibration Endstop](https://github.com/protoloft/klipper_z_calibration/wiki/How-To-Configure-It#calibration-endstop).

<!-- UNRELEASED:v1.2.0 -->
> **Unreleased in v1.2.0:** `endstop_pin` is new in v1.2.0 and is only available from the testing branch. Earlier releases require the switch to be the endstop of the Z rail.
<!-- /UNRELEASED:v1.2.0 -->

The printer does not need to be a Voron, but it must use this style of nozzle-contact Z switch.

## Firmware

Supported firmware setups:

- Klipper installations that load external modules from `klippy/extras`.
- Kalico installations that load external plugins from `klippy/plugins`.

Kalico users must enable plugin overrides:

```text
[danger_options]
allow_plugin_override: True
```

Unsupported probe/endstop setups:

- BLTouch-style probes.
- Beacon-style probes.
- Other non-dockable or virtual probe implementations.
- Virtual Z endstops for the Z calibration endstop.
- Kinematics without a Z rail endstop, such as delta printers.

## Kinematics

By default the plugin measures with the physical Z endstop that the Z rail registers with Klipper. That works with the classic kinematics which build the Z axis from a `[stepper_z]` section, for example `cartesian`, `corexy`, `corexz`, and `hybrid_corexz`.

Klipper's `generic_cartesian` kinematics is supported as well. It builds the Z axis from a `[carriage]` section instead of `[stepper_z]`, so the plugin asks the kinematics for the Z carriage and uses the endstop of its rail. `generic_cartesian` exists only in current Klipper; Kalico does not ship it.

<!-- UNRELEASED:v1.2.0 -->
> **Unreleased in v1.2.0:** `generic_cartesian` support is new in v1.2.0 and is only available from the testing branch. Earlier releases could not find that endstop, see [issue #169](https://github.com/protoloft/klipper_z_calibration/issues/169).
<!-- /UNRELEASED:v1.2.0 -->

Delta kinematics is not supported. A delta homes its towers through `[stepper_a]`, `[stepper_b]`, and `[stepper_c]`, so there is no Z rail endstop that the nozzle can trigger.

## Klipper Setup

Before configuring `[z_calibration]`, make sure the normal printer setup is already reliable:

- Z homing works, either with the physical Z endstop or with the probe.
- The magnetic probe attaches, docks, and triggers correctly.
- Quad gantry leveling, Z tilt, or any similar leveling routine already works if your printer uses one.
- The probe is configured as a normally closed contact. This lets macros detect whether the probe is attached or released, and lets the plugin stop before probing if the probe is not attached.

If the probe is not already reliable, fix that first. For Klicky-style probes, the [Klicky Probe documentation](https://github.com/jlas1/Klicky-Probe) is a good starting point. There is also a detailed example configuration from [zellneralex](https://github.com/zellneralex/klipper_config/tree/master).

## Next Step

After confirming the requirements, read [Known Limitations](https://github.com/protoloft/klipper_z_calibration/wiki/Known-Limitations), then continue with [Installation](https://github.com/protoloft/klipper_z_calibration/wiki/How-To-Install-It).
