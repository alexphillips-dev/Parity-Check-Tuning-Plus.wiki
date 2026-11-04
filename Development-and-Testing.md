# Development and testing

> Development channel: **dev** · Version: **2026.11.03.07**

Inspect intended files, callers, state owners, and tests before editing. Work/publish on `dev` unless another action is explicitly authorized. Local agent instructions and workspace configuration are not public repository inputs.

## Offline catalog check

```text
python -B scripts/build_i18n.py --check
```

Checks extraction, coverage, protected markup/links, positional printf placeholders, unsafe markup, and unchanged prose. Neither this check nor installed lookup contacts a translation service.

## Package checks

```text
python -B scripts/build_package.py
python -B scripts/check_branding.py
```

The builder validates a staged archive before final replacement. Checks include canonical dev URLs, source parity, checksums, modes/ownership, case-sensitive references, settings/help connections, and PHP/page syntax.

## Synthetic suite

Run on Linux/WSL:

```text
python3 -B -m unittest discover -s scripts -p 'test_*.py' -v
```

The suite has 114 tests covering installer/remover ownership, root metadata, failed-build preservation, mover identity, manual/overlap/temperature pause state, partial bounds, versions, defaults/status/history, locale switching, printf execution, escaping, parser-fixture integrity, all-language Testing-mode CLI help, and publication boundaries.

Completion tests execute the parity section of the verbatim, blob-verified `tests/fixtures/unraid/monitor`. A temporary notifier captures delivery without contacting external services. A barrier holds the real analyzer during delivery while a native snapshot attempts to emit: it must wait and then suppress its duplicate. Other cases preserve cancellation/errors, resolve stale terminal progress, retain native fallback on failure, preserve unrelated history, and check notifier install/update/removal and pass-through behavior.

## Browser fixtures

```text
npm ci --ignore-scripts
npx playwright install chromium
python -B tests/render_fixtures.py
npm run test:ui
```

The 225 cases combine 42 canonical locales and three aliases with Settings, Plugins, assistant, popup, and history routes. Settings/assistant also receive mobile overflow checks. Actual Unraid Markdown/translation parsers reproduce translation-before-evaluation order. An unrelated Scheduler Apply control is a negative control.

The additional `tests/settings-layout.cjs` matrix uses the official native stylesheet recorded in the fixture registry. Its 945 layout cases cover Scheduler, Plugins, and Assistant routes, all 45 locale codes, widths 1920/1280/390, and daily/weekly/custom schedules. Optional backup, temperature, critical-temperature, background, and experimental-container fields are exercised; disabled groups, expanded help, unrelated native controls, and a malformed-row negative control are checked.

## Translation authoring

```text
python -B scripts/build_i18n.py --translate
```

This maintainer operation contacts a translation service, uses resumable caches, protects literal markup/protocol components, rejects damaged output, and regenerates native exports. Review overrides and wording. Passing tests is not native-speaker review.

## Publication validation

After staging explicit reviewed paths, run `python -B scripts/check_publish_files.py`. It checks exact index bytes and packaged members rather than trusting ignore rules or later worktree edits. Regressions verify force-added local instructions, unexpected files, staged secrets, workstation paths, and archive bypass attempts. Use a secret scanner for broader detection and review findings locally; do not publish raw scan reports. See [packaging and publishing](Packaging-and-Publishing).

## Live acceptance

Do not label fixtures as physical install/reboot/mover/temperature validation. Record host, theme, language, integration versions, and operation category during live testing.

## Comprehensive audit

The [source audit report](https://github.com/alexphillips-dev/Parity-Check-Tuning-Plus/blob/dev/docs/AUDIT-2026.11.03.md) maps findings to regressions. Added tests cover real fixture CLI execution, accepted and failed native commands, critical protection, inherited temperature limits, restart validation and bounded waits, operation identity, corrupted state, and duplicate progress. Browser checks reject invalid custom schedules, honor weekly days, recover Apply after valid edits, and preserve unrelated Scheduler controls.
