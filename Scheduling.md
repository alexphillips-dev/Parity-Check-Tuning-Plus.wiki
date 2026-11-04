# Scheduling

> Development channel: **dev** · Version: **2026.11.03.05**

## Two schedules with different jobs

Unraid's Scheduler starts normal scheduled parity checks. Plus controls pause/resume windows after an operation exists. Plus does not normally generate the monthly parity-check start event.

Scheduled, manual, automatic, parity-sync/data-rebuild, and disk-clear categories are configured independently. Extending rebuild/sync or clear work also extends the time before that operation finishes; those choices default off.

## Daily increments

Set resume and pause times. Raw defaults are `00:15` and `07:30`. For three-hour windows, use `00:15` and `03:15`. A 30-hour operation may then span about ten windows, before other pauses and interruptions.

Times use the server's configuration. Windows can span midnight. Editing a schedule does not itself create a new monthly check.

## Weekly increments

Select days as well as clock times. Cron uses Sunday as day `0`. Week-boundary timing remains part of live acceptance testing.

## Custom increments

Use five fields:

```text
minute hour day-of-month month day-of-week
```

For example, `15 0 * * *` represents a daily `00:15` event. Pause/resume entries must not be identical. The UI checks the five-field structure and blocks identical entries.

These checks do not prove arbitrary cron syntax or all scheduling boundaries. Complex schedules, DST/time-zone changes, and inherited active-window logic need focused host testing. Do not edit increment markers as a scheduling method.

## Other pause conditions

Background activity, temperature, manual requests, and restart state affect execution. A background task finishing does not justify resuming a pause that Plus did not own.

## Inspecting schedules

Plus generates `parity.check.tuning.plus.cron` in its configuration directory and invokes Unraid's `update_cron`. Inspect that file during diagnosis. It is regenerated from configuration and is not the authoritative settings source.
