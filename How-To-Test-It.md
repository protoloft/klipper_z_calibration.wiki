# Testing and Tuning

Use this page after installation and configuration to verify that the calculated offset is physically correct.

Do not focus too much on the absolute numbers printed by calibration. They can vary. What matters is the actual nozzle position relative to the print surface.

## Check the Applied Offset

Run `CALIBRATE_Z`, then inspect the G-code position with `GET_POSITION`:

```text
> CALIBRATE_Z
> CALIBRATE_Z: measured bed=3.093 - (switch=2.370 - nozzle=-0.267 + switch_offset=0.466) --> new_offset=-0.010000
> GET_POSITION
> mcu: stepper_x:17085 stepper_y:15625 stepper_z:-51454 stepper_z1:-51454 stepper_z2:-51454 stepper_z3:-51454
> stepper: stepper_x:552.500000 stepper_y:-47.500000 stepper_z:10.022500 stepper_z1:10.022500 stepper_z2:10.022500 stepper_z3:10.022500
> kinematic: X:252.500000 Y:300.000000 Z:10.022500
> toolhead: X:252.500000 Y:300.000000 Z:10.021472 E:0.000000
> gcode: X:252.500000 Y:300.000000 Z:9.990000 E:0.000000
> gcode base: X:0.000000 Y:0.000000 Z:-0.010000 E:0.000000
> gcode homing: X:0.000000 Y:0.000000 Z:-0.010000
```

In this example, `gcode base` shows the calibrated Z offset from the default `SET_GCODE_OFFSET` path. If `offset_gcode` is configured, verify the state changed by that custom hook instead.

## Move Down Slowly

Test the result by moving the nozzle toward Z=0 in small steps. Use the same coordinate path your print will use:

```gcode
G90
G0 Z5
G0 Z3
G0 Z1
G0 Z0.5
G0 Z0.3
G0 Z0.1
```

Check the distance to the print surface after each move. Continue only while the motion is safe.

## Fine-Tune `switch_offset`

If the nozzle is slightly too close or too far from the print surface, adjust `z_calibration:switch_offset`.

- Decrease `switch_offset` to move the nozzle farther away from the bed.
- Increase `switch_offset` to move the nozzle closer to the bed.

The remaining error should usually be smaller than the switch offset base from the switch data sheet.

After the slow-move check is correct, fine-tune the first layer with actual print tests.

## Useful Related Checks

- Use [`PROBE_Z_ACCURACY`](https://github.com/protoloft/klipper_z_calibration/wiki/How-To-Use-It#probe_z_accuracy) to measure Z endstop repeatability.
- Use [`CALCULATE_SWITCH_OFFSET`](https://github.com/protoloft/klipper_z_calibration/wiki/How-To-Use-It#calculate_switch_offset) to estimate a better switch offset after a manual Z check.
- Read [Ooze Mitigation](https://github.com/protoloft/klipper_z_calibration/wiki/Ooze-Mitigation) if nozzle ooze affects repeatability.
- Read [Troubleshooting](https://github.com/protoloft/klipper_z_calibration/wiki/Troubleshooting) if the result is lost, negative, or outside the configured margins.
