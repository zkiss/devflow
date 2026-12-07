# Assurance

A gate and a review are independent checks of the same candidate commit. A candidate requires both
checks to pass.

## Gate

A gate supplies deterministic evidence from the authoritative build, tests, lint, typecheck,
formatting, spec validation, generated-file checks, and equivalents applicable to the project.
Every gate covers the full authoritative project suite at the candidate commit, regardless of
whether the assigned task is a work task or a checkpoint.

PASS means all required checks succeeded. FAIL means any required check failed, could not run
reliably, returned an invalid result, or was weakened or omitted. Gate details identify the
commands and concise diagnostics that support the result.

## Review

A review supplies independent semantic engineering judgment. Its applicable dimensions include
the task's scope and acceptance scenarios, correctness, missing behavior, architecture
consistency, complexity, maintainability, error handling, tests, compatibility, migrations,
security, concurrency, documentation, and unrelated changes.

Assess test effectiveness and proportionality, not merely coverage and passing results. Evaluate
whether the chosen test levels, scope, number of scenarios, and execution and maintenance costs
are justified by the additional confidence they provide.

Identify redundant coverage, unnecessarily broad test scope, and opportunities to obtain equivalent
assurance through cheaper tests. Treat unjustifiably expensive tests as actionable review findings,
even when they pass and improve coverage.

Do not demand additional tests when existing coverage provides sufficient confidence, or sacrifice
meaningful regression protection to reduce execution cost.

A checkpoint review covers the cumulative branch change holistically against the expected outcome
through that checkpoint rather than rechecking tasks in isolation. Passing deterministic checks
does not replace this judgment, and an optional enhancement outside the recorded outcome is not a
failure. Review failure details identify each actionable finding, its impact, and its location.

## Correction loop

After either failure, a corrected candidate is a new committed advance that addresses the recorded
issues and requires both checks again. Repeated or alternating failures are non-convergence and
require a root-cause resolution before another correction cycle.
