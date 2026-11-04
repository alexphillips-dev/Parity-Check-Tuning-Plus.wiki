# Packaging and publishing

> Development channel: **dev** · Version: **2026.11.04.01**

## Development policy

Commit completed, reviewed updates and push `dev` with:

```text
git push --no-verify origin dev
```

Use `-u` when establishing upstream tracking. `--no-verify` is the maintainer's requested push behavior and does not replace validation. Do not force-push, rewrite history, promote `main`, or create a public release without separate authorization.

## Before committing

1. Verify repository root, branch, remote, and current remote state.
2. Review affected source, callers, and state.
3. Run appropriate synthetic/catalog/browser checks and `python -B scripts/check_runtime_references.py` when runtime functions change.
4. Rebuild if installed files or the packaged README changed.
5. Verify source parity, dev URLs, checksums, modes/ownership, syntax, and whitespace.
6. Stage only explicit reviewed paths. Run `python -B scripts/check_publish_files.py` against the exact Git index, then review the staged diff for credentials, host data, editor sessions, and fixture output.

## Files that belong in Git

Keep product source and defaults, language catalogs and their authoring inputs, licenses/notices, public documentation/wiki sources, build/validation scripts, dependency manifests/lockfiles, and synthetic test sources with their upstream fixtures. Keep published install archives and matching manifests/checksums: they are distribution inputs and support previously published version URLs.

Agent instructions, editor/assistant state, credentials, private host data, runtime directories, diagnostics, downloaded tools, scan reports, caches, dependencies, and generated browser/test output stay local. Ignore rules cover those categories; `AGENTS.md` remains available locally and is not tracked. The publication guard also rejects unexpected paths and checks exact staged content, so an existing tracked file or force-add cannot silently bypass the ignore policy. Deliberate new public file categories require review of the allowlist.

The guard checks common token/private-key patterns, credential-bearing URLs, workstation paths, and packaged contents. It reports filenames and categories without printing matched values. It complements secret scanners and manual review; it is not proof that arbitrary personal data is absent. Keep raw scan reports under ignored `build/`.

Deleting a tracked file removes it from the current tree. Earlier commits can still contain it. History rewriting and force-pushing require separate authorization; do not represent a normal deletion as historical erasure.

## Artifacts

The root manifest declares the version. The builder creates matching `.txz`, `.md5`, `.sha256`, and `.plg` snapshots in `archives/`, and updates root hashes.

Metadata is deterministic: root ownership, LF source, fixed timestamps, controlled executable modes. Root entries, unrelated paths, unsafe types, and unsafe permissions are rejected. Failed validation preserves the previous archive.

## After pushing

Verify the remote dev commit and commit-pinned manifest/archive. Confirm public bytes match local and manifest hashes. Raw branch URLs can be cached, so pinned URLs help diagnose mismatches.

A push is not a stable release, main promotion, CA listing, or live host acceptance.

## Wiki

The wiki is a separate Git repository. Reviewed source pages are mirrored in `docs/wiki/`. Inspect wiki state, copy intended pages, validate links, commit, and push its own default branch using `git push --no-verify`.

Wiki/root-documentation-only changes do not rebuild unchanged installed files. A packaged README change changes package bytes and requires rebuilding.
