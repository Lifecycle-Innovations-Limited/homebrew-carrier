# Requirements: Homebrew Carrier Tap

**Defined:** 2026-12-04
**Core Value:** Every `@carrierllc/mcp` release is installable through Homebrew with a formula version and SHA that match the published npm tarball.

## v1 Requirements

Requirements for the initial release-integrity and installability scope. Each maps to one roadmap phase.

### Release Integrity

- [ ] **REL-01**: For each published `@carrierllc/mcp` release, the merged tap formula uses that exact package version and the SHA-256 of its published npm tarball.
- [ ] **REL-02**: Maintainers update the tap formula through the existing package release workflow; the tap does not rely on manual formula edits.

### Formula

- [ ] **FORM-01**: User can install the tap formula and run both `carrier` and `carrier-mcp` from their shell.
- [ ] **FORM-02**: Maintainer can run Homebrew formula validation that checks the install and both exposed executables, not only formula syntax or the `carrier` version string.

### Installation Guidance

- [ ] **INST-01**: User can follow README steps to add the tap, complete the trust step applicable to their supported Homebrew version, and install `carrier`.
- [ ] **INST-02**: User can use the documented `npm i -g @carrierllc/mcp` fallback when Homebrew is unavailable or unsupported.
- [ ] **INST-03**: User can find accurate instructions to check the installed CLI version, get help, launch the stdio MCP server, upgrade, and uninstall.

## v2 Requirements

Deferred differentiators; not in the current roadmap.

### Documentation

- **DOC-01**: User can find a troubleshooting guide for stale formula metadata and common installation failures.
- **DOC-02**: User can browse a maintained collection of first-run examples and release notes from the tap README.

## Out of Scope

| Feature | Reason |
|---------|--------|
| Carrier CLI or MCP product behavior | Product features belong in `carrier-mcp` and `carrier-go`. |
| Changes to upstream release workflow contract or its formula template | This tap consumes the existing upstream release contract; upstream changes need their own scope. |
| Extra tap tools, wrappers, or distribution channels | Keep this repository focused on one formula and its install path. |
| Manual formula edits outside the release workflow | They break the single, verifiable release path and risk version/SHA drift. |
| Duplicating full product documentation | Keep product usage details in the canonical package documentation and link to them. |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| REL-01 | Pending | Pending |
| REL-02 | Pending | Pending |
| FORM-01 | Pending | Pending |
| FORM-02 | Pending | Pending |
| INST-01 | Pending | Pending |
| INST-02 | Pending | Pending |
| INST-03 | Pending | Pending |

**Coverage:**
- v1 requirements: 7 total
- Mapped to phases: 0
- Unmapped: 7 ⚠️

---
*Requirements defined: 2026-12-04*
*Last updated: 2026-12-04 after initial definition*
