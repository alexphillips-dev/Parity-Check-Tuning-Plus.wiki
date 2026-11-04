# Release notes

> Development channel: **dev** · Version: **2026.11.04.03**

## 2026.11.04.03

- Prepare distinct stable/main and development/dev self-update and package-download channels without changing plugin identity, saved preferences, native hooks, or installed runtime code.
- Reject unknown, mixed, or foreign channel URLs before writing package artifacts.
- Add build previews and isolated candidate roots, plus channel-aware package/documentation validation.
- Verify dev/main package identity, historical artifact preservation, failure-before-write behavior, and settings/native-backup preservation during explicit channel changes.
- Document both installation URLs, stable availability after promotion, explicit switching and native reinstall/downgrade controls, and owner-reported live acceptance.

This update is published on dev. Main promotion and public release remain separate authorized actions. See the [channel guide](https://github.com/alexphillips-dev/Parity-Check-Tuning-Plus/blob/dev/docs/STABLE-CHANNEL.md).

Local qualification passed: 134 Python tests, dev and isolated-main package/documentation validation, 17 focused installer cases, all language catalogs, and matching Windows/Linux archive bytes. Installed runtime source/package bytes are unchanged; the owner reports completing the prior runtime's discussed host acceptance checks.

## 2026.11.04.02

- Fix Settings submission so Defaults can recover invalid schedules and a canceled reset cannot turn a later Apply into another reset. Actual browser submitter selects the command on every attempt.
- Pin the original upstream repository/package and compare defaults, operation policies, native state, cron output, formatting, and notification arguments with current source.
- Add an offline checker with 602 executable comparisons and a negative control that detects a changed setting binding.
- Add 48 legacy-progress cases across four version branches, six operation/correction variants, and both delimiter representations; verify timing, native actions, history fields, and one delivered summary.

See the [original-plugin compatibility review](https://github.com/alexphillips-dev/Parity-Check-Tuning-Plus/blob/dev/docs/UPSTREAM-COMPATIBILITY.md) for the pinned baseline, intentional differences, exact evidence, and remaining live-host acceptance.

Local qualification passed: 124 Python tests including 48 legacy-input subcases, 225 browser page cases, 945 native-grid layouts, 42 catalogs, and source parity for 114 packaged files. The offline upstream checker passed all 602 comparisons on Windows and Linux.

## 2026.11.04.01

- Remove the unfinished Docker/container settings, empty selection callback, unused container-list helper, and experimental UI initialization. Normal updates preserve saved retired values; the runtime ignores them. Defaults intentionally resets to the current defaults.
- Remove the inert refresh page and nine no-op event dispatchers from the package. Upgrade cleanup removes those files from existing installations. Retain six operational lifecycle dispatchers.
- Remove uncalled suffix, inverse-temperature, and severity helpers; the unimplemented CLI history handler/help entry; never-produced starting/spinup marker constants; discarded assignments; and obsolete commented-out implementations.
- Remove duplicate page state reads/initialization, redundant Assistant forwarding code, repeated native configuration imports, an already-aligned restart adjustment, and one-iteration ownership lookup scaffolding.
- Preserve native parser/Markdown compatibility, current/legacy native history dialogs, live notification coordination, original notices, and valid older progress annotations.
- Keep marker-lost partial progress diagnostic-only so it cannot generate a full-check history row, completion summary, or completion shutdown.
- Replace the historical design-notes document with source-grounded kernel units and progress fields in the architecture/state guides.
- Add structural runtime-reference validation, installation cleanup regressions, and browser assertions for retired controls and retained compatibility paths.

Local qualification passed: 122 Python tests, 225 browser page cases, 945 native-grid layouts, 42 catalogs with 336 active messages each, and source parity for 114 packaged files. Windows/Linux package bytes match; the cleanup report records the SHA256 and acceptance limits.

See the [cleanup report](https://github.com/alexphillips-dev/Parity-Check-Tuning-Plus/blob/dev/docs/CLEANUP-2026.11.04.md), [architecture](Architecture), [configuration/state protocol](Configuration-and-State), and [installation cleanup](Installation-Hooks-and-Removal).

## 2026.11.03.07

- Verify native pause, resume, full-check, partial-check, cancellation, and restart outcomes before announcing success or transferring ownership.
- Correct CLI correction-mode mapping, automatic-check classification, and scheduled/restarted trigger metadata.
- Separate critical-temperature shutdown from completion shutdown; use native temperature inheritance and monitor idle, stopped, partial, and pool disks.
- Validate restart state and disk identities, bound restart polling, and scope canceled-history cleanup to its operation.
- Repair weekly/overnight increment windows and validate cron expressions before atomically replacing working schedules.
- Bind partial checks to a kernel operation and immutable range; preserve retry state after failed transitions.
- Prevent duplicate progress accounting, preserve correction labels, and keep native notifications available for corrupt progress.
- Escape saved fields and history text, tolerate malformed history, and align Assistant settings in the native grid.
- Retire the nonfunctional native-button scaffold and extend synthetic and browser regressions.

## 2026.11.03.06

- Keep the final progress/kernel result and finish time when replacing stale canceled history; merge errors before the summary.
- Serialize analysis and matching native finish delivery; guard duplicates with operation identity and a delivered-summary receipt.
- Preserve cancellations, errors, new/unowned runs, unrelated notifications, and delivery fallback.
- Back up and restore the notification hook; expand the synthetic suite to 62 tests.

## 2026.11.03.05

- Separate inline help from Markdown setting rows so Scheduler labels and controls remain paired in the native responsive grid.
- Keep action buttons in the control column and close custom-schedule field wrappers.
- Add 810 native-stylesheet layout cases across both settings routes, all locale codes, three widths, and daily/weekly/custom schedules, with conditional fields, expanded help, and a malformed-row negative control.

## 2026.11.03.04

- Restore a compact, normal-size bold plugin-name header above the short Plugins-page description.

## 2026.11.03.03

- Condense the installed Plugins-page description to a feature summary, settings location, and documentation link.
- Remove the large Markdown heading and broken relative image from that description.

## 2026.11.03.02

- Safe archive paths/types/permissions and deterministic ownership; failure-safe staged replacement.
- Validated PID-based mover identity.
- Informational background notifications off by default; saved preferences retained.
- Pause ownership, overlap, manual-pause preservation, temperature/window/restart/partial restrictions.
- Correct assistant setting selection, button references, range validation, endpoint help, and escaped popup output.
- Server-side partial validation and stored end bounds.
- Safe version fallback and stable history identity across languages.
- Defaults/config reload and active/idle status repairs exposed by connected tests.
- 42 offline catalogs, 368 messages each, and three native aliases.
- Actual native parser fixtures, 40 synthetic tests, 225 browser cases.
- Detailed README/wiki and explicit dev publishing policy.

Live install/lifecycle/mover/temperature acceptance and native-speaker review are separate.

## 2026.11.03.01 local baseline

Established Plus runtime/configuration/CLI/UI/translation identities, replaced active project metadata, removed historical distributions/editor sessions from the active tree, and retained required notices/history. The current development candidate supersedes that local baseline.
