---
name: thanos-tests
description: Purge low-signal tests to make CI faster, quieter, and better at catching real bugs.
---

# Thanos Tests

**Purge every test that gives CI no useful signal.** Cutting half the suite or more is an ambition. Preserving coverage for bugs you'd actually fix is mandatory.

## Pick the cuts

- Audit every test file unless the user narrows scope. Include browser, integration, and script tests. Split large suites into batches and track what you've covered. Use parallel reviewers when available and give each batch the same rubric.
- Use reliable timings and failure history to decide where to start. Record baseline counts, wall time, and failures when practical.
- Read the assertions and code. Name the plausible bug the case would catch. Ask whether it matters and whether a surviving test catches the same failure through a comparable path.
- Cut tests that repeat type guarantees or basic language and DOM behavior, mirror mock calls, assert incidental UI details, or repeat cases across tests and table rows. Cut smoke checks and timer-heavy tests that miss meaningful breakage.
- Check whether a flaky or slow case previously caught a real regression. Keep distinct boundaries, failure modes, compatibility cases, and deterministic checks for races, retries, or expiry.
- Protect sole coverage for auth and isolation, data loss, persistence and migrations, protocol contracts, orchestration, and documented budgets.

## Apply the cuts

- Take a second pass before deleting whole files, sensitive cases, or large chunks of a suite. Check what coverage will survive after all the cuts. Keep cases when coverage is uncertain.
- Preserve shared setup and file directives. Use syntax-aware tooling for bulk edits. Identify cases by file, suite, title, and occurrence. Restore table rows if trimming breaks type inference.
- Clean up orphaned test code and stale CI references, including explicit test lists, browser setup, shard weights, and test dependencies. Preserve production behavior and CI gates.

## Finish with a PR-ready diff

- Run affected CI test commands and relevant type, lint, and unused-code checks. Confirm the surviving tests still run through normal discovery and compare failures against the baseline.
- Apply the cuts across the audited scope before handing back. Report the before and after test counts and comparable wall time when measured, the important coverage that survived, and any remaining failures.
