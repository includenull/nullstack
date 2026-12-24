---
name: agent-success
description: Set up a repo so agents can run, use, test, and debug the project end to end.
---

# Agent Success

## Audit the path to a working project

- Trace setup from a clean checkout through a real user flow. Find missing runtimes, generated files, package builds, services, credentials, migrations, and test data.
- Check how an agent can drive the real interface and inspect results. Use the tools that fit the project, such as browser automation, API clients, CLI commands, or a local device simulator.

## Build the missing pieces

- Reuse the repo's tooling. Make setup and startup repeatable with documented prerequisites. Scope seeding and resets to isolated test state.
- Use disposable local fixtures and synthetic test accounts. For real integrations, use existing authorized credentials through the project's secret mechanism. Keep secret values out of source, logs, and test artifacts.
- Add any missing tools or commands for focused checks and a full end-to-end flow. Make failures inspectable through logs, traces, screenshots, or state checks as appropriate.
- Document exact setup, run, test, debug, and reset commands where contributors look for setup. Call out any step that still needs access, hardware, or a person.

## Prove it from scratch

- Follow the documented steps in a fresh checkout or isolated environment. Start the project, drive a real flow, verify the outcome, and confirm you can inspect failures and reset state for the next run.
- Report what an agent can now run and verify, the commands exercised, and any remaining blockers.
