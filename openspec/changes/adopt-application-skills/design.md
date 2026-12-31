## Context

This checkout starts from origin/v4-jpa-SNAPSHOT at db82f3d.
The core and viewer pilot established direct discovery from .agents/skills.

## Goals / Non-Goals

Support Codex and Pi immediately after cloning.
Leave branch naming, framework upgrades and release preparation to separate changes.

## Decisions

Use the [reviewed source](https://github.com/apache/causeway-agent-skills/commit/55d9a3a451f65ca50c9bae48f88ee7e0e3ee1c59) already adopted by core.
Run scripts/sync.sh from the consumer root with --revision and the full commit, preview first and then use --apply without --harness.
Keep AGENTS.md outside the lock to preserve local instructions for JDK 21 and the module-simple-tests and webapp-tests modules.

## Risks / Trade-offs

Global installations may hide missing resources, so check resolved source paths in isolated profiles.
Verify a second application leaves the tree clean.
Each repository can defer later updates or revert its own adoption independently.
