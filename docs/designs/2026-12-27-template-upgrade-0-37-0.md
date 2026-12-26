# Template upgrade to 0.37.0

- **Status**: implemented
- **Date**: 2026-12-27
- **Scope**: files delivered by the workspace upgrade tool, and the project files named below.

## Context

The workspace released template 0.37.0. This project takes it through the upgrade tool.

## Decision

Apply the upgrade and keep project-specific content. Per-file decisions are listed in the pull
request and in `.claude/last-upgrade-delivery.json`.

## Verification

`bun scripts/audit.ts` and `bun scripts/verify-scripts.ts --verify` pass after the upgrade.
