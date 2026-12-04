# Phase 1: Release Integrity - Context

**Gathered:** 2026-12-04
**Status:** Ready for planning

<domain>
## Phase Boundary

Prove that the tap formula's URL version and SHA-256 match the exact published `@carrierllc/mcp` npm tarball, and show that the upstream generated release PR is the sole formula update path. Validation stays in this tap repository; it must not generate or rewrite the formula or change the upstream release contract.

</domain>

<decisions>
## Implementation Decisions

The following choices were auto-selected as the recommended defaults under `/gsd-discuss-phase 1 --auto`.

### Formula provenance validation
- **D-01:** Run a tap-side macOS CI check for formula pull requests. Check the current formula and incoming `release/v<version>` changes against the exact public npm tarball. Keep the check separate from formula generation and rewriting.
- **D-02:** Compare the formula's package version and URL with the exact published npm version; calculate SHA-256 from the registry-served tarball bytes. Keep the source of truth in npm and the existing upstream release workflow.

### Mismatch and lookup failures
- **D-03:** Fail the PR check closed when the exact npm version is unavailable or the formula URL/version/SHA does not match. Report which condition failed. Do not silently skip the check, substitute another version, or repair the generated formula in the tap.

### Release freshness
- **D-04:** State that the generated tap PR must merge before the new formula is available to Homebrew users. Point maintainers to the existing upstream release-freshness signal; do not add duplicate release automation or a second tap-side monitor.

### Claude's Discretion
- The exact script and CI-step implementation for the provenance check, provided it verifies published bytes, runs on relevant formula pull requests, fails closed with a clear reason, and does not edit the formula.
- How to present the upstream freshness signal, provided maintainers can distinguish a pending tap PR from a merged, available release.

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Project scope and acceptance
- `.planning/PROJECT.md` — core value, repository scope, constraints, and project decisions.
- `.planning/REQUIREMENTS.md` — REL-01 and REL-02 acceptance requirements.
- `.planning/ROADMAP.md` — Phase 1 goal and success criteria.
- `.planning/research/SUMMARY.md` — research synthesis, roadmap implications, and unresolved evidence gaps.
- `.planning/research/ARCHITECTURE.md` — upstream release sequence, version/SHA provenance, PR flow, and freshness workflow.
- `.planning/research/PITFALLS.md` — release mismatch and workflow failure modes.
- `.planning/research/STACK.md` — Homebrew formula and validation guidance.

### Existing tap implementation
- `Formula/carrier.rb` — generated formula URL, checksum, Node dependency, executable links, and current formula test.
- `.github/workflows/tests.yml` — current macOS syntax-only CI and job summary.
- `README.md` — current install and upgrade instructions; contains trust syntax and version claims that research flagged for correction in Phase 3.

### Upstream release contract
- `carrier.llc/.github/workflows/release.yml` — upstream release orchestration, referenced by `ARCHITECTURE.md`; resides outside this repository and is not changed by this phase.
- `carrier.llc/scripts/hash-published-tarball.mjs` — published tarball verification and SHA-256 derivation, referenced by `ARCHITECTURE.md`; resides outside this repository.
- `carrier.llc/.github/workflows/release-freshness.yml` — existing freshness signal, referenced by `ARCHITECTURE.md`; verify its usefulness before documenting it.

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- `.github/workflows/tests.yml`: existing macOS Homebrew setup and test-bot job can host or accompany the formula provenance check.
- `Formula/carrier.rb`: the canonical generated output in this repository exposes the exact URL, SHA-256, and formula version to validate.

### Established Patterns
- Formula updates arrive on versioned `release/v<version>` branches as upstream-generated tap PRs.
- The current formula installs the published npm package with Homebrew's `std_npm_args` and links `carrier` plus `carrier-mcp`; it intentionally omits the generic npm-only `mcp` alias.
- Tap CI currently runs `brew test-bot --only-tap-syntax`; it does not validate npm tarball provenance.
- Formula generation and release orchestration belong to the upstream package repository. Tap-side validation must remain read-only toward the generated formula.

### Integration Points
- Pull requests changing `Formula/carrier.rb` are the point to compare formula metadata to the published npm artifact.
- The upstream release-freshness workflow can provide status for a pending or stale generated tap PR; inspect it before adding any new mechanism.

</code_context>

<specifics>
## Specific Ideas

- Validate the published tarball bytes and formula SHA-256 for each exact package version.
- Preserve both public executable names: `carrier` and `carrier-mcp`.
- Keep generated formula maintenance and the package release-workflow contract upstream.

</specifics>

<deferred>
## Deferred Ideas

None — discussion stayed within Phase 1 scope.

</deferred>

---

*Phase: 1-Release Integrity*
*Context gathered: 2026-12-04*
