<!-- GSD:project-start source:PROJECT.md -->

## Project

**Homebrew Carrier Tap**

This repository is the Homebrew tap for the Carrier CLI and `carrier-mcp` stdio server, distributed as `@carrierllc/mcp`. macOS users can add the tap and install `carrier`; trust guidance follows the Homebrew version in use, and the npm package remains available as a fallback.

**Core Value:** Every `@carrierllc/mcp` release is installable through Homebrew with a formula version and SHA that match the published npm tarball.

### Constraints

- **Compatibility**: Support the stated macOS and Homebrew versions and document trust behavior accurately for each supported Homebrew version.
- **Release integration**: Preserve the existing `@carrierllc/mcp` release-workflow contract.
- **Scope**: Keep this tap minimal; product behavior belongs in the Carrier product repositories.
- **Integrity**: Formula version and SHA must be derived from and verified against the published npm tarball.

<!-- GSD:project-end -->

<!-- GSD:stack-start source:research/STACK.md -->

## Technology Stack

## Recommended Stack

### Core Formula

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| Homebrew Formula Ruby DSL | Homebrew 7.0.19 current at research date | Describe and install `carrier` | A single standard formula fits the tap's distribution-only scope. Homebrew 7.0.0 introduced the current major line on 2026-09-13. |
| npm registry tarball | Match the published `@carrierllc/mcp` release | Formula source archive | The immutable version URL plus checked SHA-256 keeps the formula tied to the published release artifact. Keep version and SHA derived together by the existing upstream release workflow. |
| Homebrew `node` dependency | `node` (26.14.0 current stable at research date) | Runtime for the JavaScript CLI and stdio server | Use the unversioned `node` formula when the package's declared Node engine range supports current Node. Confirm `engines.node` before pinning to a versioned formula; Homebrew also lists `node@24`, `node@22`, and `node@20`. |

### Formula Structure and Validation

| Technology | Purpose | Recommendation |
|------------|---------|----------------|
| `std_npm_args` | Install npm package content into Homebrew's `libexec` layout | Keep `system "npm", "install", *std_npm_args`; this is Homebrew's documented npm formula pattern. Standard arguments ignore lifecycle scripts by default. Enable them only if the package demonstrably needs them and their actions are reviewed. |
| Explicit executable symlinks | Expose intended commands in the user's `PATH` | Keep linking only `carrier` and `carrier-mcp`. This avoids adding npm's generic `mcp` alias to `PATH`. |
| Formula `test do` | Smoke-check the installed formula | Exercise a useful user-visible command without network access or prompts. Homebrew's cookbook says a `--version`-only test is insufficient; augment the current version check with a stable functional assertion such as CLI help or another predictable behavior. |
| `brew audit` | Check formula metadata and conventions | Run `brew audit --formula --tap=Lifecycle-Innovations-Limited/carrier carrier`; use `--strict --online` where the environment supports online checks. |
| `brew test` / `brew test-bot` | Run formula test / broader CI validation | Use `brew test carrier` for the formula test. Use `brew test-bot --tap=Lifecycle-Innovations-Limited/carrier carrier` in CI when validating install, test, and bottle behavior. Keep this repository free of extra validation frameworks. |

### Trust and Install Interface

| Technology | Purpose | Recommendation |
|------------|---------|----------------|
| Homebrew Tap Trust | Authorize loading code from a third-party tap | The trust requirement began in Homebrew 6.0.0 (2026-06-11), not Homebrew 5. For one formula, prefer `brew trust --formula Lifecycle-Innovations-Limited/carrier/carrier`. To trust every current and future item in the tap, the documented command is `brew trust Lifecycle-Innovations-Limited/carrier`. Current official docs do not document `brew trust --tap`; do not publish that spelling as the supported interface. |
| Fully qualified installation | Install and trust only the selected formula | `brew install Lifecycle-Innovations-Limited/carrier/carrier` is the narrow install path. For the short-name flow, tap first, trust the formula, then install `carrier`. |

### macOS Compatibility

| Platform | Current Homebrew status | Implication |
|----------|------------------------|-------------|
| Apple Silicon, macOS 15+ | Tier 1 in current support guidance | Treat this as the primary supported Homebrew environment, subject to the npm package's own Node requirements. |
| Intel macOS | Tier 3; Homebrew is phasing out Intel bottle support | Do not promise consistent prebuilt bottles or equal support with Apple Silicon. Users may need a source install, depending on Homebrew and Node availability. |
| macOS 10.15 and older | Unsupported by current Homebrew | Do not advertise these systems as supported through this tap. |

## Alternatives Considered

| Category | Recommended | Alternative | Why Not |
|----------|-------------|-------------|---------|
| Distribution | Formula installing the published npm tarball | Rebuild the Carrier application inside this tap | The project contract is to consume the existing npm release. A second build path would add drift and release machinery. |
| Node runtime | Homebrew `node` dependency | Pin `node@24`, `node@22`, or `node@20` | Pin only if the package's declared engine range requires it; unnecessary version pinning adds compatibility and maintenance burden. |
| Tap trust instructions | Per-formula trust | Tap-wide trust | Tap-wide trust authorizes all current and future code in the tap. Formula-level trust is narrower for users installing only Carrier. |
| Validation | Homebrew audit, formula test, and test-bot as needed | Add a custom test framework or local formula generator | The existing repository is intentionally minimal; Homebrew's interfaces cover formula validation. |

## Installation

# Preferred narrow trust and install flow

# Optional full-tap trust, only when the user intends to trust all tap items

# Formula checks

## Confidence

## Sources

- [Homebrew Tap Trust](https://docs.brew.sh/Tap-Trust) — trust semantics and supported commands.
- [Homebrew 6.0.0 release](https://brew.sh/2026/06/11/homebrew-6.0.0/) — trust requirement introduction and date.
- [Homebrew 7.0.0 release](https://brew.sh/2026/09/13/homebrew-7.0.0/) — current major line introduction.
- [Homebrew releases](https://github.com/Homebrew/brew/releases) — latest release, 7.0.19 at research date.
- [Formula Cookbook](https://docs.brew.sh/Formula-Cookbook) — formula structure, audit, and tests.
- [Language-Specific Formulae: Node.js](https://docs.brew.sh/Language-Specific-Formulae#nodejs) — npm formula conventions and `std_npm_args`.
- [Homebrew Support Tiers](https://docs.brew.sh/Support-Tiers) — macOS and architecture support.
- [Homebrew Installation](https://docs.brew.sh/Installation) — installation platform requirements.
- [Homebrew Manpage](https://docs.brew.sh/Manpage) — audit, test, test-bot, and trust commands.
- [Homebrew Node formula](https://formulae.brew.sh/formula/node) — current Node version and bottle availability.
- [npm package metadata](https://github.com/npm/registry/blob/main/docs/responses/package-metadata.md) — published tarball and integrity fields.
- [npm registry signatures](https://docs.npmjs.com/about-registry-signatures/) — distinction between byte checksum and registry signature.

<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->

## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->

## Architecture

Architecture not yet mapped. Follow existing patterns found in the codebase.
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->

## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.github/skills/`, or `.codex/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->

## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `/gsd-fast` for a trivial task inline, with no subagents and no PLAN.md
- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->

<!-- GSD:profile-start -->

## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
