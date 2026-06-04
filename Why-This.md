# Why This Plugin Exists

Manual Z-offset tuning is easy to disturb. A nozzle change, flex plate change, printhead modification, bed change, or Z endstop adjustment can all affect the first layer.

Two common probing methods solve different parts of that problem.

## Nozzle Endstop

With a physical Z endstop where the nozzle tip presses the switch, a nozzle change does not require the same manual offset work because the nozzle itself is used as the reference.

![Nozzle endstop offset](https://user-images.githubusercontent.com/28778989/221303355-56e262dd-b4c5-4671-868f-c63aca2b605b.png)

## Magnetic Probe

With a magnetic probe, the probe can measure the print surface. This helps when the flex plate changes, but the probe's trigger point is still offset from the nozzle.

![Probe offset](https://user-images.githubusercontent.com/28778989/221303519-47f76396-1db3-44f9-8892-d0e77e3997fd.png)

## Combining Both References

This plugin combines the nozzle endstop and magnetic probe measurements. It uses the nozzle endstop to locate the nozzle, uses the magnetic probe to locate the bed, and applies the calculated result. The default application path is a Klipper G-code Z offset.

That combination is what makes the calibration less sensitive to hardware changes that would otherwise require manual first-layer tuning.

For the detailed measurement sequence, read [How It Works](https://github.com/protoloft/klipper_z_calibration/wiki/What-It-Does).

## Modern Probe Alternatives

Beacon and Cartographer probes are a newer option for many printers. Their contact or touch feature can detect when the nozzle itself touches the bed, so they can automatically handle Z offset changes from nozzle swaps, plate changes, and toolhead changes without a separate nozzle-contact endstop.

These probes can also be very precise when installed correctly, and their scan workflows include temperature-aware behavior to  reduce thermal drift. For many modern printers, that may be the simpler hardware choice than combining a mechanical nozzle endstop with a dockable switch probe.

This plugin still fits printers that already use a physical nozzle endstop and a dockable magnetic probe, and it can remain useful where a simple mechanical switch is preferred. On very high-temperature printers, a dump mechanical switch may still be the bette choice than an electronic probe near the hot hot bead or chamber.
