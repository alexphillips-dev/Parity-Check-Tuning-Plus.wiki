# Background tasks and notifications

> Development channel: **dev** · Version: **2026.11.03.04**

## Detection

Mover detection validates `/var/run/mover.pid`, reads `/proc/<pid>/cmdline`, checks executable/script identity, and rechecks PID-file ownership. It recognizes native `mover`, the older mover script identity, and known `age_mover`/`share_mover` script names.

An unrelated grep, editor, Python command, or shell command string mentioning mover is insufficient. Missing, malformed, overflowing, stale, or unrelated PIDs are rejected.

Backup/restore detection uses the supported appdata backup marker paths in the current implementation. Other backup applications are not automatically supported because their names contain “backup”.

## Polling

Default intervals are 17 minutes for idle monitoring, 6 for active operations, 7 for temperature-oriented monitoring, and 1 for partial checks. A short task beginning and ending between observations may not produce a transition.

## Pause ownership

Background markers store JSON:

| Field | Meaning |
| --- | --- |
| `paused` | Plus owns the background pause for the observed blocker. |
| `notified` | Plus sent the start notification. |

Mover and backup are observed together under a background-state lock. Ownership can transfer through overlapping tasks. Finishing mover while backup remains active cannot cause an early resume.

A pre-existing manual pause is not acquired as a background pause. An explicit CLI pause releases background ownership. Temperature, partial-check, restart, and increment-window restrictions are checked before resume. Hot disks can transfer the pause to temperature handling.

## Notifications

Fresh informational background notifications default to **No**. Pause preferences remain independent. Updates preserve an existing saved choice.

Enabled task start/finish messages are paired through recorded state, avoiding repeated announcements on each poll. Unraid system notifications must also allow delivery.

Increment, heat, and informational background notifications are separate controls. Turning off delivery is not a way to disable the underlying pause policy.

## Diagnose a mismatch

Record task states, whether the operation was already paused, the increment window, and temperature conditions. Preserve state before changes; do not delete ownership markers to force resume. See [diagnostics](Diagnostics-and-Support).
