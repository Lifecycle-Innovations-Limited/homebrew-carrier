# Project Research Summary

**Project:** Homebrew Carrier Tap  
**Domain:** Minimal Homebrew tap distributing a published npm CLI and stdio MCP server  
**Researched:** 2026-12-04  
**Confidence:** MEDIUM

## Executive Summary

This repository is a narrow distribution layer for `@carrierllc/mcp`, exposing the `carrier` CLI and `carrier-mcp` stdio server on macOS. The researched architecture keeps npm and its release workflow upstream as sources of truth: after publishing and verifying the exact npm tarball, upstream renders the formula and opens a tap PR. The formula becomes available from the tap only after that PR merges.

Keep this repository formula-only, with concise install, version-aware trust, upgrade, uninstall, and npm fallback instructions. Preserve the generated formula contract: version and SHA-256 must match the published npm tarball bytes. Official research confirms Homebrew 6.0.0 introduced explicit trust as the default; the checked sources do not confirm the same behavior for Homebrew 5.x. Documented trust forms are `brew trust owner/tap` and `brew trust --formula owner/tap/formula`.

The main risks are inaccurate trust guidance, a version/checksum mismatch, and users assuming a successful upstream release means the tap is already current. Validate the generated PR against the published artifact and explain that merge is the availability boundary. This work reduces installation friction; research provides no revenue or support-cost data to quantify its financial effect.

## Key Findings

### Recommended Stack

Use Homebrew's Ruby Formula DSL to install the published npm tarball with the standard `std_npm_args` layout, depending on Homebrew `node` after confirming package engine compatibility. Link only `carrier` and `carrier-mcp`. Keep checks within Homebrew's built-in audit, formula test, and test-bot tooling; do not add a second generator or validation framework.

**Core technologies:**
- Homebrew Formula DSL: standard interface for the single formula.
- Published `@carrierllc/mcp` npm tarball: distribution artifact; version and integrity derive from exact published bytes.
- Homebrew `node`: runtime dependency; verify `engines.node` before relying on the current Node formula.
- Homebrew `std_npm_args`, audit, test, and test-bot: conventional install and validation mechanisms.

The stack research records Homebrew 7.0.19 and Node 26.14.0 as current on the research date; these are observations, not permanent pins.

### Expected Features

The MVP is a reliable install and release-integrity path, not additional Carrier product behavior.

**Must have (table stakes):**
- Install both `carrier` and `carrier-mcp` from the tap.
- Keep formula version and SHA-256 aligned with the exact published npm tarball.
- Explain tap, applicable trust, install, upgrade, uninstall, and npm fallback steps.
- Give verified version/help and MCP server invocation guidance; link to canonical package docs where usage is broader.

**Should have (useful additions):**
- Short first-run examples for both commands.
- Brief troubleshooting for stale metadata and common install failures.
- Links to package documentation and release notes.

**Defer:**
- Extra tap tooling, wrappers, or distribution channels.
- Duplicated product documentation or product features.
- Tap-side manual formula editing or a second release implementation.

### Architecture Approach

The upstream `carrier.llc` package repository owns the formula template and release orchestration; this tap contains only the generated formula, concise README, and narrow syntax validation workflow. Upstream verifies npm registry metadata and downloaded tarball bytes, derives Homebrew SHA-256, renders the formula, and requests a versioned tap PR. Human review and merge make that version available. The tap consumes this contract rather than recreating it.

**Major components:**
1. Upstream npm package and release workflow: build, publish, verify registry visibility and artifact integrity, generate tap PR.
2. Upstream formula template and hash script: authoritative formula source and SHA derivation.
3. Tap formula, README, and syntax CI: served formula, install guidance, and narrow checks.
4. Homebrew clients: install into `libexec` and expose only `carrier` and `carrier-mcp`.

### Critical Pitfalls

1. **Trust docs overstate version behavior** — Homebrew 6.0.0 confirms the new default; research does not establish this for 5.x. State a verified support boundary and use documented command forms.
2. **Version and checksum drift** — verify the exact published version and canonical registry tarball; do not hash a local package artifact.
3. **Release PR mistaken for a live update** — the generated PR must merge before the tap serves the new version.
4. **Syntax-only CI mistaken for install proof** — syntax checks do not prove installation or both executables work; validate audit, install, and formula behavior on macOS.
5. **Runtime and platform assumptions outrun evidence** — confirm Node engine and install scripts; state tested macOS/CPU coverage.

## Implications for Roadmap

### Phase 1: Accurate Installation and Support Guidance
**Rationale:** Trust and support claims shape the first install and have an unresolved Homebrew 5.x boundary.  
**Delivers:** Concise, version-aware install, trust, npm fallback, upgrade, uninstall, and first-run guidance.  
**Addresses:** The install path for CLI and MCP users.  
**Avoids:** Unsupported Homebrew 5.x claims, undocumented trust syntax, and untested macOS promises.

### Phase 2: Formula and Release Contract Validation
**Rationale:** Validate the artifact and executable contract while consuming the existing upstream release flow.  
**Delivers:** Version/SHA provenance checks, checks for both executable links, and informative Homebrew validation.  
**Uses:** Formula DSL, `std_npm_args`, Node after engine confirmation, Homebrew audit/test tooling.  
**Avoids:** Local tarball hashing, syntax-only confidence, and manual formula updates.

### Phase 3: Release Freshness and Operational Clarity
**Rationale:** Users receive a new formula only after an upstream generated PR merges.  
**Delivers:** Clear release status expectations and lightweight identification of a pending or stale generated formula, using existing upstream signals where possible.  
**Avoids:** Duplicating upstream release logic or implying npm publication immediately updates the tap.

### Phase Ordering Rationale

- Settle support and trust wording first because it governs install instructions.
- Validate artifact and executable behavior next; documentation depends on what the formula installs.
- Clarify release freshness after establishing formula correctness; upstream owns generation and merged PRs determine availability.
- Keep changes within the tap's minimal formula, README, and validation scope.

### Research Flags

Phases likely needing deeper research during planning:
- **Phase 1:** Verify intended minimum Homebrew version and 5.x trust behavior before making compatibility claims.
- **Phase 2:** Confirm upstream `engines.node`, lifecycle scripts, both command behaviors, and available macOS validation.
- **Phase 3:** Check that upstream freshness monitoring is sufficient before proposing tap-side mechanisms.

Phases with standard patterns:
- **Phase 2:** Homebrew formula DSL, `std_npm_args`, audit, and test are documented; only Carrier-specific behavior needs validation.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | MEDIUM | Official Homebrew docs checked; Node engine metadata was not independently checked and versions are date-sensitive. |
| Features | MEDIUM | Official docs ground install/trust conventions; Homebrew 5.x trust behavior remains unresolved. |
| Architecture | HIGH for inspected contract; MEDIUM operationally | Upstream workflow, template, hash script, and tap flow were inspected; install outcomes were not exercised. |
| Pitfalls | MEDIUM | Supported by Homebrew, npm, and GitHub docs plus workflow inspection; live failures were not tested. |

**Overall confidence:** MEDIUM

### Gaps to Address

- **Homebrew 5.x behavior and support boundary:** Verify behavior and decide whether 5.x remains supported; avoid asserting its default while unverified.
- **Package runtime/install metadata:** Confirm `engines.node`, lifecycle scripts, and both binaries against formula installation.
- **macOS/CPU coverage:** Define and verify a tested matrix; Homebrew support tiers alone do not prove formula support.
- **Release freshness:** Confirm upstream monitoring catches pending/stale tap PRs and identify the operational owner without duplicating automation.

## Sources

### Primary
- [Homebrew Tap Trust](https://docs.brew.sh/Tap-Trust) — trust semantics and command forms.
- [Homebrew 6.0.0 release](https://brew.sh/2026/06/11/homebrew-6.0.0/) — explicit trust default.
- [Homebrew Formula Cookbook](https://docs.brew.sh/Formula-Cookbook) — formula conventions and validation.
- [Homebrew Language-Specific Formulae](https://docs.brew.sh/Language-Specific-Formulae#nodejs) — npm formula layout.
- [Homebrew Support Tiers](https://docs.brew.sh/Support-Tiers) and [Installation](https://docs.brew.sh/Installation) — platform support context.
- [Upstream release workflow](https://github.com/Lifecycle-Innovations-Limited/carrier.llc/blob/main/.github/workflows/release.yml), [tarball hash script](https://github.com/Lifecycle-Innovations-Limited/carrier.llc/blob/main/scripts/hash-published-tarball.mjs), [formula template](https://github.com/Lifecycle-Innovations-Limited/carrier.llc/blob/main/apps/mcp-stdio/homebrew/carrier.rb.tmpl), and [release test](https://github.com/Lifecycle-Innovations-Limited/carrier.llc/blob/main/apps/mcp-stdio/test/homebrew-release.test.js) — upstream release and rendering contract.

### Secondary
- [Homebrew releases](https://github.com/Homebrew/brew/releases) and [Node formula](https://formulae.brew.sh/formula/node) — versions at research time.
- [npm registry signatures and integrity](https://docs.npmjs.com/about-registry-signatures/) — artifact integrity.
- [GitHub Actions events](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows) and [workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) — automation risks.

---
*Research completed: 2026-12-04*  
*Ready for roadmap: yes*
