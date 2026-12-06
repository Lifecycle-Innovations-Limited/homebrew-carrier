# Milestones — Homebrew Carrier Tap

| Milestone | Scope | Status (2026-12-06) | Evidence |
|---|---|---|---|
| v1.2 Growth + Operator Acquisition | Thin macOS distribution tap for `@carrierllc/mcp`: release integrity, verified formula install, and version-correct install guide (Phases 1–3) | Executing (Phase 1: Release Integrity; 0/3 phases complete = 0%, 0/0 plans defined) | `.planning/ROADMAP.md`, `.planning/STATE.md`, PR #69 (`1a918a9a`, merged 2026-12-04), PR #72 (`dccc60a2`, merged 2026-12-05; formula at `0.13.102`), `carrier.llc` release-freshness run `47570723138` green, Linear `CAR-640` / `CAR-642` |

## Active Milestone: v1.2 — Growth + Operator Acquisition

- **Goal:** Every published `@carrierllc/mcp` release is installable through Homebrew with a formula version and SHA-256 matching the published npm tarball, updated only through the upstream release workflow.
- **Current phase:** Phase 1 — Release Integrity (executing; 0 plans defined; 0/3 phases complete = 0%).
- **Delivery receipts on `main`:**
  - `301972f` (PR #67): formula bumped to `0.13.98`.
  - `dedd5ec` (PR #68): formula bumped to `0.13.99`.
  - `1a918a9a` (PR #69, 2026-12-04): GSD `.planning` seed landed under `CAR-640`.
  - `dccc60a2` (PR #72, 2026-12-05, `CAR-642`): formula bumped to `0.13.102`; `carrier.llc` release-freshness run `47570723138` confirmed `Homebrew tap: 0.13.102 is current`.
- **Archive note:** Completed milestone summaries move here when v1.2 closes.
