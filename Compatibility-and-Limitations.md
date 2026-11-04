# Compatibility and limitations

> Development channel: **dev** · Version: **2026.11.03.04**

## Declared platform

The manifest declares Unraid `6.9.2` or later and supports current/legacy history hook locations. Source support does not establish acceptance on every Unraid version, controller, disk, theme, or plugin combination.

## Current evidence

Local source, synthetic filesystem/runtime, browser, catalog, package-integrity, and Windows/Linux reproducibility checks are available. Official parser fixtures include source blob identifiers.

Tests do not execute real Unraid `upgradepkg`, reboot an array, exercise physical disk temperatures, or run mover against storage. Those remain host acceptance work.

## Inherited areas needing focused qualification

- Restart attempts after array stop/start, shutdown, or reboot.
- Complex cron and active-window boundary behavior.
- DST/time-zone transitions.
- Native notification/lifecycle timing.
- Additional mover/backup variants and hook combinations.
- Spun-down disk temperature assumptions.

## Experimental surfaces

Docker-container pausing is disabled and unfinished. CLI `history` is a placeholder. The assistant remains a diagnostic/experimental workflow and stops through periodic monitoring rather than an exact endpoint interrupt.

## Localization

All 42 catalogs are bundled and checked, with three aliases. Machine-authored wording has not received native-speaker review. Coverage/browser success and wording quality are distinct.

## Channels

Completed development updates publish on `dev`. They do not automatically promote `main`, create a stable release, or add a Community Applications listing.
