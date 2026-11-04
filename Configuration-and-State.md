# Configuration and state

> Development channel: **dev** · Version: **2026.11.03.07**

## Locations

| Item | Location |
| --- | --- |
| Runtime | `/usr/local/emhttp/plugins/parity.check.tuning.plus/` |
| Persistent configuration/state | `/boot/config/plugins/parity.check.tuning.plus/` |
| Configuration | State-directory `parity.check.tuning.plus.cfg` |
| Displayed version | Runtime-directory `parity.check.tuning.plus.version` |
| Shared history | `/boot/config/parity-checks.log` |
| Native catalogs | `/usr/local/emhttp/languages/<locale>/paritychecktuningplus.txt` |
| Bundled catalog data | Runtime `locales/` directory |

## State suffixes

These use the `parity.check.tuning.plus.` prefix in the state directory.

| Suffix | Purpose |
| --- | --- |
| `cfg` | Saved settings. |
| `cron` | Generated schedules. |
| `progress`, `progress.save` | Observations and saved analysis input. |
| `restart`, `disks` | Restart information and disk-identity snapshot. |
| `scheduled`, `manual`, `automatic` | Trigger classification. |
| `increment` | Increment-window state. |
| `mover`, `backup` | Background observation/pause-ownership JSON. |
| `background.lock` | Serializes background-state handling. |
| `completion.lock` | Serializes history/notification analysis and matching native finish requests. |
| `completion.json` | Delivered-summary receipt: kernel start/end/status, category, reported errors, and creation time. New identities do not reuse it. |
| `partial` | Validated running partial range. |
| `hot`, `critical` | Temperature state. |
| `starting`, `stopping`, `tidy` | Lifecycle observations. |
| `shutdown` | Completion shutdown policy marker. |
| `log` | Flash-target log when configured. |
| `history` and diagnostic suffixes | Copies/evidence around history processing. |

## Preserve relationships

Markers express decisions from different lifecycle stages. Removing one can discard ownership or evidence. Progress, restart information, and disk snapshots must describe the same operation. Do not copy markers from another installation or use deletion to force resume.

Use the UI for settings and collect evidence before changing state. Updates preserve configuration; Defaults replaces it and regenerates schedules; removal deletes the state directory.

## Language boundary

Keys, state identity, filenames, and protocol values are stable. Locale changes affect presentation. An empty Unraid session locale selects English.

## Validation and ownership

Kernel numeric fields must fit the host integer range; unavailable, incomplete, or corrupt state cannot create an active-operation claim. Reloading state refreshes displayed descriptions. Explicit scheduled/manual/automatic trigger markers are mutually exclusive. Restart state validates action, bounds, integer overflow, and correction flag; removed, added, or replaced array assignments prevent offset restart. Pool-only assignment changes do not invalidate the array snapshot. Canceled-history cleanup must match the saved operation, never just the latest canceled row.
