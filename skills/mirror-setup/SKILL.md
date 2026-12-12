---
name: mirror-setup
description: Port a working setup from a reference repository to the target repository.
---

# Mirror Setup

- Trace how the reference setup actually runs. Read the relevant config, scripts, CI jobs, hooks, and dependency versions.
- Match the requested behavior and conventions. Adapt paths, commands, and dependencies to the target's workspace layout, package manager, and supported runtime.
- Verify through the target's normal entry points. For an enforcement check, confirm a valid case passes and a relevant violation fails when practical.
- Summarize what you carried over, any differences the target required, and the checks you ran.
