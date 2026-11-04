# Architecture

> Development channel: **dev** · Version: **2026.11.03.07**

## Runtime responsibilities

| File | Responsibility |
| --- | --- |
| `parity.check.tuning.plus.php` | CLI/event/cron entry point, operation orchestration, progress/history, native actions. |
| `parity.check.tuning.plus.helpers.php` | Configuration, observed Unraid state, descriptions, logging, utilities. |
| `parity.check.tuning.plus.completion.php` | Completion lock, native protocol and operation/receipt ownership. |
| `parity.check.tuning.plus.notify.php` | Narrow native notification guard with pass-through. |
| `parity.check.tuning.plus.temperature.php` | Shared native-compatible temperature inheritance and critical classification. |
| `parity.check.tuning.plus.background.php` | PID detection and coordinated background pause ownership. |
| `parity.check.tuning.plus.assistant.php` | Partial-range validation and stored monitor bounds. |
| `parity.check.tuning.plus.i18n.php` | Offline locale lookup, encoding, help, and version validation. |
| `Parity.check.tuning.plus.page` | Settings. |
| `Parity.check.tuning.plus.problems.page` | Assistant. |
| `parity.check.tuning.plus.entries.php` | Escaped kernel-entry popup. |
| `parity.check.tuning.plus.history.php` | History presentation. |
| `parity.check.tuning.plus.mdcmd` | Native command wrapper. |
| `event/` | Unraid event dispatchers. |
| `default.cfg` | Raw shipped defaults. |

## State flow

1. Load configuration and observed host state.
2. Interpret the event/cron/CLI request.
3. Apply operation settings, lifecycle markers, background ownership, increment, and temperature constraints.
4. Invoke native commands when permitted.
5. Reconcile later observations, progress, history, and notifications.

A notification is not proof that the host reached its intended state. Synthetic transitions and physical host observations are separate evidence.

## Background coordination

A locked handler observes both supported task classes together. It records whether Plus caused the pause and sent the start message. Ownership transfers through overlap and is not assigned to a pre-existing manual pause.

## Localization boundary

Plus lookup occurs during plugin evaluation, independently of native early inline parsing. Dialog values are JSON literals; labels are escaped; help is rendered after lookup. Native `.txt` exports support host integration.

State/protocol identity is not translated. Display descriptions can change language while stored history remains stable.

## Packaging

The builder reads installed source, catalogs, and notices; applies deterministic metadata; validates the staged archive; and replaces the final artifact only after completion. Source parity and root/snapshot manifest checksums are checked separately.

## Native command sequencing

The Bash wrapper preserves argument quoting and returns native write failures. A preparation callback reconciles old inactive progress before a new check; a separate callback observes state after the native write. Pause/resume/full/partial/cancel/restart paths verify command status and observed native state. Restart polling is bounded to six five-second observations per wait. The inherited button-refresh scaffold emits no script or form; native Unraid owns button updates.
