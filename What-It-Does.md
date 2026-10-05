# How It Works

This page explains the calibration sequence and the values used to calculate the final Z correction.

The important idea is that the plugin does not depend on one absolute Z value. It measures several related positions during the same calibration sequence and uses the differences between them.

## Calibration Sequence

1. Klipper homes all axes normally, using the physical Z endstop for Z. This gives the printer a Z reference point. A later Z home can change that reference slightly, so run `CALIBRATE_Z` again after homing Z.

2. The nozzle touches the Z endstop. This measures the current nozzle height at the endstop.

   ![Nozzle position](https://user-images.githubusercontent.com/28778989/221304410-21439073-023c-474f-bcf8-0866a8ee4d4b.png)

3. The magnetic probe switch body touches the Z endstop. This measures the probe switch body height at the same endstop.

   ![Switch position](https://user-images.githubusercontent.com/28778989/221304459-a0b864e3-7af3-46c8-ab76-5535110f7144.png)

4. The plugin calculates the relationship between the nozzle and the magnetic probe trigger point:

   ```text
   nozzle_switch_offset = switch_height - nozzle_height + switch_offset
   ```

   ![Switch offset](https://user-images.githubusercontent.com/28778989/221304654-1bbe52f5-72d2-4b41-a6ba-b78dfe3da72c.png)

5. The magnetic probe probes the configured bed position.

6. The plugin calculates the final offset:

   ```text
   probe_offset = probed_bed_height - nozzle_switch_offset
   ```

7. The plugin applies the new result. By default, it resets any previous G-code Z offset and applies the new result with `SET_GCODE_OFFSET`. If `offset_gcode` is configured, that template applies the result instead.

## The Remaining Manual Offset

The magnetic probe trigger point cannot be probed directly by the Z endstop. The plugin probes the switch body instead, then uses `switch_offset` to account for the distance between the switch body and the actual trigger point.

This is the one value you still need to determine and tune. It can often start from the switch data sheet, and then be fine-tuned with first-layer tests.

Important rule:

> A smaller `switch_offset` moves the nozzle farther away from the bed. A larger `switch_offset` moves the nozzle closer to the bed.

See [Configuration: Switch Offset](https://github.com/protoloft/klipper_z_calibration/wiki/How-To-Configure-It#switch-offset) for setup details.

### Why Not Probe the Trigger Point Directly

Probing the endstop pin with the probe itself, instead of pressing it with the switch body, is deliberately not supported.

Every measurement presses one switch against a rigid counterpart: the nozzle and the switch body against the endstop pin, the probe against the bed. With the probe on the endstop pin, two spring-loaded switches push against each other. How far the pin moves before the probe triggers then depends on the ratio of their spring forces, on friction, and on wear, and nothing monitors that movement. The result is not repeatable.

It also does not remove `switch_offset`. The nozzle still presses the pin until the endstop triggers, but the probe no longer does, so the pre-travel of the endstop no longer cancels out. A tuning value is still needed. It only means something different, and it would usually have to be zero or negative.

## Why Absolute Values Can Vary

The absolute numbers reported by calibration can vary. That is expected. The plugin cares about the relationship between the measured positions.

Temperature and humidity are less problematic because the nozzle height, switch body height, and bed height are measured close together in time. The nozzle may also be probed again at a different temperature than the original homing move, which is why the calibration should be treated as relative to the current homed state.

## Example Output

The calibration output shows the measured values and the final offset:

```text
CALIBRATE_Z: measured bed=5.602 - (switch=7.366 - nozzle=2.202 + switch_offset=0.440) --> new_offset=-0.002750
```

The `new_offset` value is the calculated correction. By default, it becomes the applied G-code Z offset.

The output uses shorter names for the same values as the sequence above: `nozzle` is the nozzle height from step 2, `switch` the switch body height from step 3, `bed` the probed bed height from step 5 - all three are measured trigger positions, not settings, and `new_offset` the `probe_offset` from step 6.

## Thermal Frame Expansion

Klipper also has a separate feature for adjusting Z height based on thermal frame expansion: [z_thermal_adjust](https://www.klipper3d.org/Config_Reference.html#z_thermal_adjust).

JiMcNulty built a related development from this approach: [FDC](https://github.com/JiMcNulty/FDC).
