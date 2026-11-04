# Packaging and publishing

> Development channel: **dev** · Version: **2026.11.03.07**

## Development policy

Commit completed, reviewed updates and push `dev` with:

```text
git push --no-verify origin dev
```

Use `-u` when establishing upstream tracking. `--no-verify` is the maintainer's requested push behavior and does not replace validation. Do not force-push, rewrite history, promote `main`, or create a public release without separate authorization.

## Before committing

1. Verify repository root, branch, remote, and current remote state.
2. Review affected source, callers, and state.
3. Run appropriate synthetic/catalog/browser checks.
4. Rebuild if installed files or the packaged README changed.
5. Verify source parity, dev URLs, checksums, modes/ownership, syntax, and whitespace.
6. Review staged content for credentials, host data, editor sessions, and fixture output.

## Artifacts

The root manifest declares the version. The builder creates matching `.txz`, `.md5`, `.sha256`, and `.plg` snapshots in `archives/`, and updates root hashes.

Metadata is deterministic: root ownership, LF source, fixed timestamps, controlled executable modes. Root entries, unrelated paths, unsafe types, and unsafe permissions are rejected. Failed validation preserves the previous archive.

## After pushing

Verify the remote dev commit and commit-pinned manifest/archive. Confirm public bytes match local and manifest hashes. Raw branch URLs can be cached, so pinned URLs help diagnose mismatches.

A push is not a stable release, main promotion, CA listing, or live host acceptance.

## Wiki

The wiki is a separate Git repository. Reviewed source pages are mirrored in `docs/wiki/`. Inspect wiki state, copy intended pages, validate links, commit, and push its own default branch using `git push --no-verify`.

Wiki/root-documentation-only changes do not rebuild unchanged installed files. A packaged README change changes package bytes and requires rebuilding.
