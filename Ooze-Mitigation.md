# Ooze Mitigation

Nozzle-contact probing is sensitive to material on the nozzle. Oozed filament can leak, deform, or build up during repeated probes and make the measured nozzle position less consistent.

Use these approaches when ooze affects calibration repeatability.

## Reduce Pressure Before the Next Print

A slow, long retraction at the end of a print can reduce ooze before the next print. Retractions up to 15 mm have been used for this purpose.

> **Warning:** Retractions longer than 5 mm have been associated with clogging in many hotends, especially the Rapido. Treat long retracts as a last resort for hardware and filaments that tolerate them.

If you retract at the end of the print, add a matching extrusion near the start of the next print to bring plastic back to the nozzle tip.

## Heat, Drain, and Wipe

Heating the nozzle for about one minute before scrubbing can let remaining plastic drain from the nozzle. A purge bucket or brush can then remove the material with a wipe.

> **Note:** When using this approach, do not purge filament at this stage. The goal is to remove remaining material from the nozzle, not add new material.

## Use a Firm Endstop

An endstop that requires more activation force can help squash remaining ooze and improve consistency. Examples include a spring-loaded sexbolt or an unklicky Z setup.

## Probe Below Print Temperature

You can calibrate at a nozzle temperature below the final print temperature. For example, if printing at 250 °C, you might preheat to 180 °C, run calibration, then heat to the final temperature.

The effect depends on the printer, hotend, filament, and chosen temperatures, so verify the result on your own setup.

> **Note:** Probe temperature changes can affect individual printers differently. Verify the final first layer after changing this sequence.

## Minimize Delay After Cleaning

Consider attaching the probe before wiping the nozzle. That lets calibration probe the nozzle immediately after cleaning, reducing the time available for new ooze to form.
