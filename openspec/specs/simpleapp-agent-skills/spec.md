# simpleapp-agent-skills Specification

## Purpose

Provide the reviewed OpenSpec workflow in each SimpleApp clone while keeping application verification and adoption decisions local.

## Requirements

### Requirement: Standalone skills

SimpleApp SHALL ship ordinary copies of the nine reviewed skills, workflow standards, resources and notices with a reproducible source lock.

#### Scenario: Discover local skills

- **WHEN** Codex or Pi starts in a fresh clone without global Causeway skills
- **THEN** each shared skill appears once with a local source path and its shared references resolve

### Requirement: Application-owned verification

SimpleApp SHALL keep repository instructions independent of the shared distribution.

#### Scenario: Select local checks

- **WHEN** a contributor consults AGENTS.md
- **THEN** it separates documentation checks from application verification and covers JDK 21 and the module-simple-tests and webapp-tests modules
- **AND** existing build and launch procedures remain available without OpenSpec

#### Scenario: Repeat the pinned update

- **WHEN** the maintainer reapplies the locked source revision
- **THEN** managed files, local instructions and unrelated files remain unchanged
