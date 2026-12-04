# Feature Landscape

**Domain:** Minimal Homebrew tap for the Carrier CLI and stdio MCP server
**Researched:** 2026-12-04
**Confidence:** Medium. Official Homebrew documentation confirms tap, trust, install, and formula guidance. Exact trust behavior on Homebrew 5.x was not verified.

## Table Stakes

| Capability | Status | Complexity | Dependencies |
|---|---|---:|---|
| Install `carrier` and `carrier-mcp` from the tap | Explicit in the idea | Medium | Formula exposes both executables from `@carrierllc/mcp`; supported macOS and Homebrew versions |
| Explain tap, applicable trust, and install steps | Explicit in the idea | Low | Correct commands for each supported Homebrew version |
| Document npm global-install fallback | Explicit in the idea | Low | Published package name and install command |
| Keep formula version and SHA-256 aligned with the published npm tarball | Explicit in the idea | Medium | Existing upstream release workflow and verified tarball bytes |
| Explain upgrade and uninstall | Expected for a complete install guide | Low | Standard Homebrew commands |
| Show how to verify the installed version and find CLI help | Expected for a usable CLI install | Low | Package's actual version and help behavior |
| Explain how to launch the stdio MCP server | Expected because the tap distributes an MCP server | Low–Medium | Verified `carrier-mcp` invocation; client-specific config can remain in package documentation |

## Trust and Install Flow

The idea's blanket wording around Homebrew 5+ needs verification. Homebrew 6.0.0 (released June 11, 2026) made explicit trust for third-party taps the default. Official documentation supports trusting one formula with `brew trust --formula owner/tap/formula`, trusting the whole tap with `brew trust owner/tap`, or installing a fully-qualified formula name. The sources checked did not establish the same default for Homebrew 5.x. Keep the supported-version policy and trust instructions version-aware until 5.x behavior is verified.

Trusting the whole tap grants trust to current and future formulae, casks, and commands. Prefer formula-scoped trust when practical. The documented user sequence should use the actual tap and formula names, include the trust step for applicable Homebrew versions, and show the npm fallback.

## Differentiators

| Capability | Value | Complexity | Dependencies |
|---|---|---:|---|
| Short first-run examples for `carrier` and `carrier-mcp` | Helps users confirm executable names and get started | Low–Medium | Verified package behavior |
| Troubleshooting for stale formula metadata or install failures | Helps separate Homebrew state from package failures | Low | Accurate commands and known failure cases |
| Links to canonical package docs and releases | Keeps the tap README brief | Low | Stable public URLs |

These are useful documentation additions, not all explicit project requirements. Keep product usage documentation in the package repository where possible.

## Anti-Features

| Avoid | Reason | Prefer |
|---|---|---|
| Duplicating Carrier product features or full documentation in the tap | Product behavior belongs in `carrier-mcp` and `carrier-go` | Link to canonical package documentation |
| Extra tap tooling, distribution channels, or wrappers | The repository is intentionally minimal | Keep the path to tap, install, use, upgrade, and uninstall |
| Manual formula edits outside the release workflow | They create version/SHA drift and violate the stated operating model | Treat the upstream package release workflow as the formula update path |
| Trusting the whole tap by default in user instructions | Whole-tap trust covers future formulae, casks, and commands | Recommend formula-scoped trust where practical |
| Claiming Homebrew 5 has the same trust behavior as 6 without evidence | The checked official sources confirm the Homebrew 6 default only | State the verified support boundary or validate 5.x behavior |

## Dependencies

```text
Published npm package and executable names
  → Formula exposes `carrier` and `carrier-mcp`
  → Accurate install and first-run instructions

Homebrew support policy
  → Version-correct trust guidance
  → Reliable tap and install walkthrough

Package release workflow
  → Formula version and SHA-256 match the public tarball
  → Users can upgrade to each published release
```

Homebrew's Node guidance recommends installing npm applications into `libexec` and linking executables from `libexec/bin`. Formula test guidance favors a basic noninteractive behavior check. These are release-quality and implementation concerns, not additional product features.

## MVP Recommendation

Prioritize the explicit release and installation path: formula version and checksum match, both executable names install, trust instructions match the supported Homebrew versions, and the npm fallback is clear. Add concise usage, upgrade, uninstall, and MCP launch guidance as needed for an end-to-end install journey. Defer extra tools, distribution channels, and duplicated product documentation.

This supports Carrier adoption by reducing installation friction. The available evidence does not support a dollar estimate.

## Sources

- [Homebrew 6.0.0 release notes](https://brew.sh/2026/06/11/homebrew-6.0.0/)
- [Homebrew Tap Trust](https://docs.brew.sh/Tap-Trust)
- [Homebrew Taps](https://docs.brew.sh/Taps)
- [Homebrew manpage](https://docs.brew.sh/Manpage)
- [Homebrew Language-Specific Formulae](https://docs.brew.sh/Language-Specific-Formulae)
- [Homebrew Formula Cookbook](https://docs.brew.sh/Formula-Cookbook)
