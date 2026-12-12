---
name: thanos-snap
description: Take a big swing at dead code and needless layers while preserving behavior.
---

# Thanos Snap

**Delete half the codebase without breaking anything.** Half is the ambition. Preserving every supported behavior is the hard requirement.

## Go after whole layers

- Audit the whole repo unless the user narrows scope. Trace public exports, routes, commands, jobs, and build or release scripts. Check dynamic imports, config, side effects, generated code, and external callers before calling a path dead.
- Start with the biggest plausible cuts. Delete dead modules, unused dependencies, and scaffolding for futures that never arrived. Collapse pass-through layers and single-use abstractions when they own no policy, lifecycle, or contract. Consolidate paths only when they behave the same across supported inputs.
- Follow each cut through to newly unused imports, types, fixtures, and config. Reuse the simplest existing implementation.

## Prove behavior survives

- Run relevant checks before editing. For each cut, show why the code is unreachable or where its responsibilities go. Keep code when reachability or equivalence is uncertain.
- Compare live paths through their normal entry points. Check outputs, errors, defaults, side effects, ordering, retries, and compatibility with existing data and configs. Capture uncovered behavior before editing with a focused test or reproducible check.
- Make coherent batches. Update tests that reference removed internals and keep their behavior assertions. Exercise runtime wiring and packaged entry points when static checks miss them.
- Run affected tests and applicable build, type, lint, and unused-code checks. Review the diff and fix or revert any behavior change. Report the net reduction, the evidence that behavior survived, and the biggest cuts you ruled out.
