# Homebrew Carrier Tap

## What This Is

This repository is the Homebrew tap for the Carrier CLI and `carrier-mcp` stdio server, distributed as `@carrierllc/mcp`. macOS users can add the tap, trust it in Homebrew 5+, and install `carrier`; the npm package remains available as a fallback.

## Core Value

Every `@carrierllc/mcp` release is installable through Homebrew with a formula version and SHA that match the published npm tarball.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Every published `@carrierllc/mcp` release updates the tap formula automatically through the existing release workflow.
- [ ] The formula records the published package version and a verified SHA-256 for its public npm tarball.
- [ ] Users can install the current release on supported macOS and Homebrew 5+ after completing Homebrew's tap trust step.
- [ ] The tap documents the trust step and the npm global-install fallback.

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

- **Compatibility**: Support the existing macOS and Homebrew distribution contract, including Homebrew 5+'s trust requirement.
- **Release integration**: Preserve the existing `@carrierllc/mcp` release-workflow contract.
- **Scope**: Keep this tap minimal; product behavior belongs in the Carrier product repositories.
- **Integrity**: Formula version and SHA must be derived from and verified against the published npm tarball.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| One GSD project per repository | This tap needs its own requirements and phase tracking while remaining part of Carrier's broader milestone. | — Pending |
| Update the formula only through the package release workflow | Avoids manual drift and keeps version and checksum aligned with each npm release. | — Pending |
| Keep this repository distribution-only | Product features belong in `carrier-mcp` and `carrier-go`. | — Pending |
| Treat Homebrew 5+ tap trust as part of the install path | Homebrew requires an explicit trust step for third-party formulae. | — Pending |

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
