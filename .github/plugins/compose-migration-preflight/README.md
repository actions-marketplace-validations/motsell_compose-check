# Docker Compose migration preflight

Renaming a Compose project can change the physical volume names even when the YAML stays the same. A database may start against an empty replacement volume, leaving the original data untouched.

The `compose-migration-preflight` skill reviews two sanitized, normalized Compose configurations. It checks project and resource names, host paths, images, ports and dependencies, then records what still needs operator verification. It does not deploy containers, move data or verify a restored database.

Before sharing configurations, remove credentials in local copies. Use the resulting checklist alongside a separate restore test and application-level checks.

[Skill](skills/compose-migration-preflight/SKILL.md) · [Source project](https://github.com/motsell/compose-check) · [MIT license](LICENSE).
