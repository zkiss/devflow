# Git and stamped evidence

## Candidate and results

An `advance` records HEAD as a task's candidate. It follows the implementation commit and
normally requires a newer descendant commit. `ratchet advance --no-commit` records an existing
HEAD when no implementation commit is needed.

Each ledger entry captures the current Git SHA. Gate and review results apply to the candidate
they stamp. A later advance makes both results stale, even if the correction affects only part
of the increment.

## Review diff

The task's latest advance supplies the diff head. Ledger sequence numbers determine the order of
advances across all tasks.

- **Work task:** The fixed base is the SHA of the last advance before the task's first advance,
  or the task creation SHA if there was no earlier advance. Commits made by other tasks while the
  task is suspended can appear in this diff.
- **Checkpoint:** The base is the creation SHA of `deliverable-1`, preserving the cumulative
  branch scope across follow-ups.
