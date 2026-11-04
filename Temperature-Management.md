# Temperature management

> Development channel: **dev** · Version: **2026.11.03.05**

## Relative thresholds

Settings are offsets from Unraid warning/critical limits, not absolute temperatures. With a warning limit of `45°C`:

| Setting | Offset | Result |
| --- | --- | --- |
| Pause | 3 | `42°C` |
| Resume | 8 | `37°C` |

The resume offset should exceed the pause offset so its resulting temperature is lower. This hysteresis avoids repeatedly switching near one threshold.

Per-drive overrides and disabled native limits affect calculations. The implementation uses Celsius internally and converts display values where required.

## Pause/resume

Monitoring is disabled by default. When enabled, the heat marker identifies a temperature pause. Cooling must satisfy configured resume conditions. Background handling cannot override an existing heat pause, and cooling cannot resume while a background blocker remains active.

Spun-down disks may lack readable current temperatures. The inherited handling includes assumptions for that case and has not been qualified on every physical disk/controller combination.

## Critical shutdown

This is separate and disabled by default. The default offset is 2 below the configured critical limit: a `55°C` limit gives `53°C`.

Shutdown affects more than parity performance. Review built-in help and validate the intended policy on a test host before enabling it.

## Excessive pause notification

The raw `parityTuningPlusHeatTooLong` default is 30 minutes. A heat pause remaining above the resume threshold can produce the corresponding notification when heat notifications are enabled.

## Reporting

Include native warning/critical limits, per-drive overrides, Plus offsets, temperature units, observed disk temperatures, and pause/background/cooling order. One later temperature screenshot does not establish the state during an earlier transition.
