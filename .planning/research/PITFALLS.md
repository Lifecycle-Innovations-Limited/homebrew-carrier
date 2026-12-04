# Domain Pitfalls

**Domain:** npm-backed Homebrew tap
**Researched:** 2026-12-04
**Confidence:** Medium. Homebrew, npm, and GitHub documentation support these findings. The upstream package release workflow was inspected through the architecture research, but operational outcomes not directly exercised remain risks to validate.

| Pitfall and early warning signs | Prevention | Phase |
|---|---|---|
| **Trust docs name the wrong Homebrew version.** The README says Homebrew 5+ requires `brew trust`. Homebrew 5.0.0 dates from November 2025, while the trust change arrived in Homebrew 6.0.0 on June 11, 2026. | State supported versions and verify `brew tap` → applicable trust command → `brew install` on them. Avoid claiming the same default for 5.x without evidence. | Install path and compatibility |
| **Formula version and tarball bytes drift apart.** The formula pins a version, URL, and SHA-256; a workflow that mixes registry metadata or hashes local output can create a formula that cannot fetch the intended bytes. | Use the exact published npm version and registry-declared tarball; verify npm's SHA-512/SHA-1 against downloaded bytes, then derive the Homebrew SHA-256. Confirm the rendered formula carries that version and checksum. | Release integrity |
| **Release automation misses or races an update.** Event differences, token permissions, overlapping releases, or downstream errors can leave npm published while the tap still serves the previous formula. | Keep release jobs serialized, make the publish and registry-verification gates explicit, confirm the generated tap PR matches the published artifact, and surface failed downstream updates. The formula is current only after its PR merges. | Release integration |
| **Syntax-only CI gives false confidence.** Tap CI runs `brew test-bot --only-tap-syntax`; that does not prove the formula installs from npm or that all exposed executables work. The formula test checks only `carrier --version`. | Verify formula audit, install, and formula test on macOS; check both `carrier` and `carrier-mcp`, while keeping the tap-side checks small. | Formula validation |
| **npm install behavior differs from package assumptions.** Homebrew's `std_npm_args` disables lifecycle scripts by default; a package that relies on postinstall or generated files can fail. Node major changes can expose runtime incompatibility. | Check package install scripts and engine requirements against the Homebrew npm pattern; exercise the installed executables on the declared support matrix. | Formula validation and compatibility |
| **“macOS supported” exceeds tested coverage.** Homebrew support tiers and a formula's actual compatibility are different. | State the tested macOS/CPU matrix and keep the npm fallback accurate for unsupported setups. | Compatibility and documentation |

The workflow template and release scripts live in the upstream `carrier.llc` repository, outside this tap. Changes to those files are out of scope for this repository's phase unless separately authorized; this tap can verify the generated artifact, document its boundary, and report mismatches.

These failure modes can block installation and create support churn, undermining the tap's role in reducing adoption friction. Available project context contains no support-cost or revenue data to quantify that effect.

## Sources

- [Homebrew 5.0.0 release notes](https://brew.sh/2025/11/12/homebrew-5.0.0/)
- [Homebrew 6.0.0 release notes](https://brew.sh/2026/06/11/homebrew-6.0.0/)
- [Homebrew Tap Trust](https://docs.brew.sh/Tap-Trust)
- [Homebrew Formula Cookbook](https://docs.brew.sh/Formula-Cookbook)
- [Homebrew Language-Specific Formulae](https://docs.brew.sh/Language-Specific-Formulae)
- [npm registry signatures and integrity](https://docs.npmjs.com/about-registry-signatures/)
- [GitHub Actions events](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)
- [GitHub Actions workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
