# SimpleApp adoption checks

Use a disposable clone at `1ffbcae` based on `origin/v4-jpa-SNAPSHOT`, with Git, Python 3, Bash, Codex and Pi.
Discard the test clone and temporary profiles after verification.

## MT-1 — Standalone skills

**Given** a fresh application clone with empty trusted profiles and no global Causeway skills, start both harnesses at the clone root.
**When** requesting `skills/list` for the root after initializing `codex app-server`, compare the response with `{"type":"get_commands"}` from `pi --approve --mode rpc --no-session`.
**Then** expect each of the nine names from `ls .agents/skills/*/SKILL.md` once, with paths inside this clone.
Compare all 17 lock entries with `shasum -a 256` and `git ls-files -s` and check the workflow and commit standard links.

Result:

## MT-2 — Application-owned verification

**Given** the root POM, README and AGENTS.md, compare the guidance with the actual application.
**When** checking the Java version and module layout, inspect the build commands and linked files.
**Then** expect guidance for JDK 21 and the module-simple-tests and webapp-tests modules.
Compare with the base using `git diff --name-status HEAD~2 HEAD` at the implementation revision.
Only new agent guidance, managed files and OpenSpec artifacts should appear.

Result:

## MT-3 — Repeat the pinned update

**Given** the [shared source](https://github.com/apache/causeway-agent-skills) at `55d9a3a451f65ca50c9bae48f88ee7e0e3ee1c59`, set `tool` to its absolute `scripts/sync.sh` path and `revision` to that ID.
**When** running `"$tool" --revision "$revision" --apply` from the clean application root, inspect `git status --porcelain`.
**Then** expect `Already up to date` and empty status.

Result:

## Recorded checks

Codex 0.178.0 and Pi 1.6.1 each returned nine distinct local skills without using a model.
The inventory, modes, links and branch-specific guidance checks passed.
The repeat application left the clone clean.
Application execution was outside this documentation and tooling change.
