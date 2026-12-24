# nullstack

| Skill                                          | What it does                                                          |
| ---------------------------------------------- | --------------------------------------------------------------------- |
| [agent-success](skills/agent-success/SKILL.md) | Sets up a repo so agents can run, use, test, and debug it end to end. |
| [deploy-check](skills/deploy-check/SKILL.md)   | Checks whether a specific revision is ready to deploy.                |
| [mirror-setup](skills/mirror-setup/SKILL.md)   | Ports a working setup from a reference repository.                    |
| [slop-audit](skills/slop-audit/SKILL.md)       | Audits code for unnecessary complexity.                               |
| [thanos-snap](skills/thanos-snap/SKILL.md)     | Cuts dead code and needless layers while preserving behavior.         |
| [thanos-tests](skills/thanos-tests/SKILL.md)   | Prunes low-value tests to reduce CI noise.                            |

## Install

Install all skills.

```sh
npx skills add https://github.com/includenull/nullstack
```

Install a single skill by name.

```sh
npx skills add https://github.com/includenull/nullstack --skill thanos-snap
```

## License

[MIT](LICENSE)
