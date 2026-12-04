# Homebrew Carrier Tap

## What This Is

This repository is the Homebrew tap for the Carrier CLI and `carrier-mcp` stdio server, distributed as `@carrierllc/mcp`. macOS users can add the tap and install `carrier`; trust guidance follows the Homebrew version in use, and the npm package remains available as a fallback.

## Core Value

Every `@carrierllc/mcp` release is installable through Homebrew with a formula version and SHA that match the published npm tarball.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Every published `@carrierllc/mcp` release updates the tap formula automatically through the existing release workflow.
- [ ] The formula records the published package version and a verified SHA-256 for its public npm tarball.
- [ ] Users can install the current release on the supported macOS and Homebrew versions after following version-correct tap trust guidance.
- [ ] The tap documents the supported Homebrew versions, applicable trust steps, and npm global-install fallback.

### Out of Scope

- Carrier CLI or MCP product features — those belong in `carrier-mcp` and `carrier-go`.
- Changes to the release-workflow contract with `@carrierllc/mcp` — this tap must consume that contract.
- Additional tap tooling or distribution channels — keep this repository focused on its formula and release integration.
- Manual formula edits outside the release workflow — they would break the single, verifiable release path.

## Context

- Repository: `Lifecycle-Innovations-Limited/homebrew-carrier`.
- The tap distributes `carrier` from the public npm package `@carrierllc/mcp`.
- At initialization on 2026-12-04, the formula is at version `0.13.99`.
- The formula is rewritten automatically by the npm release workflow; the intended operating model has no manual formula edits.
- This repository's work supports Carrier's v1.2 Growth + Operator Acquisition milestone by reducing friction for operators and users installing the current CLI/MCP server.
- The npm global install (`npm i -g @carrierllc/mcp`) is the fallback distribution route.

## Constraints

- **Compatibility**: Support the stated macOS and Homebrew versions and document trust behavior accurately for each supported Homebrew version.
- **Release integration**: Preserve the existing `@carrierllc/mcp` release-workflow contract.
- **Scope**: Keep this tap minimal; product behavior belongs in the Carrier product repositories.
- **Integrity**: Formula version and SHA must be derived from and verified against the published npm tarball.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| One GSD project per repository | This tap needs its own requirements and phase tracking while remaining part of Carrier's broader milestone. | — Pending |
| Update the formula only through the package release workflow | Avoids manual drift and keeps version and checksum aligned with each npm release. | — Pending |
| Keep this repository distribution-only | Product features belong in `carrier-mcp` and `carrier-go`. | — Pending |
| Make tap trust guidance version-aware | The research confirms a default trust change in Homebrew 6 and does not establish the same behavior for Homebrew 5.x. | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Move invalidated requirements to Out of Scope with a reason.
2. Move validated requirements to Validated with a phase reference.
3. Add new active requirements and key decisions.
4. Update this description if the product or repository role has changed.

**After each milestone** (via `/gsd-complete-milestone`):
1. Review all sections and confirm the core value remains the right priority.
2. Audit Out of Scope and update Context with the current release and user feedback.

---
*Last updated: 2026-12-04 after project initialization*
