# Phase 1: Release Integrity - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in `01-CONTEXT.md` — this log preserves the alternatives considered.

**Date:** 2026-12-04
**Phase:** 1-Release Integrity
**Areas discussed:** Formula provenance validation, Mismatch and lookup failures, Release freshness signal

---

## Formula provenance validation

| Option | Description | Selected |
|--------|-------------|----------|
| Tap-side PR CI check | macOS CI compares formula data with the published npm tarball on formula PRs | ✓ |
| Maintainer-run command only | A person runs the integrity check manually | |
| New tap-side release automation | Tap owns a second release/update mechanism | |

**Choice:** Auto-selected recommended default.
**Notes:** Keep validation separate from formula generation; include the current formula and incoming `release/v<version>` changes.

---

## Mismatch and lookup failures

| Option | Description | Selected |
|--------|-------------|----------|
| Fail closed with a precise reason | Fail when npm metadata/version or the tarball checksum does not match | ✓ |
| Warn but allow the PR | Report the mismatch without blocking | |
| Automatically rewrite the formula | Repair mismatches in the tap | |

**Choice:** Auto-selected recommended default.
**Notes:** Do not silently skip, substitute a version, or edit generated formula output.

---

## Release freshness signal

| Option | Description | Selected |
|--------|-------------|----------|
| Use the existing upstream freshness signal | Explain the merge boundary and point to the current upstream signal | ✓ |
| Add a new tap-side monitoring workflow | Duplicate freshness monitoring in this repository | |
| Treat npm publication as proof the tap is current | Assume the formula is available as soon as npm publishes | |

**Choice:** Auto-selected recommended default.
**Notes:** The formula becomes available to Homebrew users after the generated tap PR merges.

---

## Claude's Discretion

- Choose the smallest CI/script implementation that checks registry-served bytes and reports failures clearly.
- Use the existing upstream freshness signal if it can distinguish pending and stale tap updates; do not duplicate it.

## Deferred Ideas

None.
