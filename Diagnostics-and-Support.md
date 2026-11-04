# Diagnostics and support

> Development channel: **dev** · Version: **2026.11.03.02**

Use the [Plus issue tracker](https://github.com/alexphillips-dev/Parity-Check-Tuning-Plus/issues). No support replies or host diagnostics are uploaded automatically by this development update.

## Report contents

- Plus and Unraid versions.
- Mover/backup integration version when relevant.
- Selected language and entry route for UI/translation problems.
- Exact steps, expected result, and observed result.
- Operation category, relevant settings, and timestamps.
- Whether the operation was running, paused, completing, restarting, or idle.
- Relevant sanitized logs and state details.

## Logging levels

| Level | Intended use |
| --- | --- |
| Basic | Major operational events. |
| Debug | Additional activity/context useful during diagnosis. |
| Testing | Detailed internal observations for focused investigation. |

The UI restricts non-Testing modes to syslog. The raw default target is separate; inspect effective settings rather than assuming raw-file and UI-enforced values are identical. Testing logs can grow substantially. Do not leave flash logging enabled without a reason and file-size management.

## Preserve evidence

Capture state before refreshing, reinstalling, applying Defaults, or deleting markers. Those actions can discard the evidence needed to explain a mismatch. Success notifications alone do not establish correct persistence or native behavior.

## Sanitize before public sharing

Logs and disk snapshots can contain hostnames, serials, device identifiers, addresses, private paths, and unrelated application messages. Remove private/unrelated material while retaining relevant timestamps, error text, settings, and event order.

## Focused examples

- Pause/resume: window, mover/backup observations, heat state, and whether the pause was manual.
- Assistant: method, endpoints, reported size, correction choice, validation result.
- Installation: manifest version, checksum, preflight/post-install output, hook/backup ownership.
- Translation: locale code, route, exact phrase, suggested correction, and a sanitized screenshot.
