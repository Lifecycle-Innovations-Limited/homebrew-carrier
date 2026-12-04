# Architecture Patterns

**Domain:** Generated Homebrew formula backed by the published `@carrierllc/mcp` npm package  
**Researched:** 2026-12-04  
**Confidence:** HIGH for the observed workflow and formula contract; MEDIUM for operational behavior beyond the inspected workflow source.

## Recommended Architecture

Keep the existing split between the npm source of truth and the Homebrew tap as a generated distribution target. The formula template belongs in `carrier.llc`; the tap contains the rendered `Formula/carrier.rb` at the path Homebrew expects. The release workflow supplies the exact package version and a SHA-256 computed from the bytes served by npm, then opens a reviewed tap PR. The tap should remain formula-only and should not gain a second release implementation.

```text
merge release change to carrier.llc/main
  └─ Release workflow (serialized; never canceled mid-flight)
      ├─ gate: package.json version + npm registry lookup
      └─ publish job
          ├─ install/build/type-check/test and package checks
          ├─ publish exact version to npm (or skip if already present)
          ├─ confirm exact version is visible on registry
          └─ fetch published tarball; validate registry SHA-512 + SHA-1
             and emit SHA-256
               ├─ tag_and_release: create/retain mcp-v<version> tag and GitHub Release
               └─ homebrew: render template with version + SHA-256
                   └─ push release/v<version> branch and open tap PR
                       └─ human review/merge makes formula available in tap
```

The `tag_and_release` and `homebrew` jobs both depend on `gate` and `publish`, so both start after npm verification and hash generation. They are parallel with each other; the workflow does not require the GitHub Release to finish before it opens the Homebrew PR. The tap update is not live until its PR merges.

### Component Boundaries

| Component | Responsibility | Communicates With |
|-----------|---------------|-------------------|
| `apps/mcp-stdio/package.json` | Canonical package version, package metadata, runtime engine, and executable names | Release gate; npm package build/publish |
| `.github/workflows/release.yml` in `carrier.llc` | Release orchestration, ordered gates, outputs, generated-formula publication | npm registry, GitHub Releases, tap repository |
| `scripts/hash-published-tarball.mjs` | Resolve exact registry metadata and tarball, verify published bytes, emit SHA-256 | npm registry; workflow `GITHUB_OUTPUT` |
| `apps/mcp-stdio/homebrew/carrier.rb.tmpl` | Authoritative formula body with version and SHA placeholders | Release renderer |
| `homebrew-carrier` tap `Formula/carrier.rb` | Homebrew-discoverable rendered formula | Homebrew clients; generated tap PR |
| `scripts/request-release-pr.sh` | Push the version branch and create/reuse a PR without merging it | Tap Git remote and GitHub PR API |
| Tap `.github/workflows/tests.yml` | Run Homebrew cleanup/setup and formula syntax checks on pushes and PRs | Homebrew test-bot |
| Homebrew and npm clients | Install package and expose the named executables | npm tarball, Node, local Homebrew prefix |

The tap's existing README documents `brew tap`, Homebrew 5+ trust, upgrade steps, and npm fallback. Keep user-facing distribution guidance here; product behavior remains in the product repositories.

### Data Provenance and Flow

1. A change to the configured source paths on `carrier.llc/main` starts the release workflow. The gate reads `apps/mcp-stdio/package.json` and takes its exact `x.y.z` version. A manual forced run is explicitly a repair path.
2. Unless forced, the gate asks npm whether `@carrierllc/mcp@<version>` already exists. npm is authoritative for what shipped; a Git tag is not used as proof of publication. If already published, the ordinary run stops. A forced run proceeds to repair downstream release artifacts.
3. The publish job runs the source build and checks before publication. It skips publishing if that exact version is already on npm; otherwise it publishes. It then reads the exact version back from `registry.npmjs.org`, retrying for registry propagation before allowing dependent jobs to proceed.
4. The hash script fetches version metadata and the exact metadata-declared tarball URL. It requires the metadata name, version, canonical tarball URL, SHA-512 SRI, and SHA-1 shasum to match. It checks the downloaded bytes against both registry digests and only then calculates SHA-256 for Homebrew. It does not hash a local `npm pack`/`pnpm pack` artifact.
5. The Homebrew job validates the output as exactly 64 lowercase hexadecimal characters. It strips the source-only template header first, substitutes the gate's version and verified SHA, and checks that both expected values appear in the rendered result.
6. It replaces the tap's `Formula/carrier.rb` on a `release/v<version>` branch and requests a PR against `main`. The PR body and commit identify the source template. If the rendered tree already matches, it exits without opening a redundant change. The PR is the approval boundary; it is not merged by this workflow.
7. The formula URL embeds the version, and its `sha256` pins the same npm tarball bytes. Homebrew derives the formula version from that URL. At install time, `npm install` installs into Homebrew's standard `libexec`; the formula links `carrier` and `carrier-mcp` into `bin`, omitting the generic npm-only `mcp` alias.

### Ordering and Failure Handling

| Stage | Must precede | Failure behavior / recovery |
|-------|--------------|-----------------------------|
| Release gate | Publish | Existing npm version ends an ordinary release successfully; `force=true` permits repair. |
| Source build, type-check, tests, package guard | npm publish | A failure stops the job before publication. The frozen lockfile keeps dependency resolution tied to the committed workspace lock. |
| npm publish or already-published check | Registry verification | Publish errors are not swallowed. Only an exact version already visible on npm (including a concurrent run that won the race) is treated as benign. |
| Registry visibility verification | Hash, tag, GitHub Release, Homebrew | Bounded backoff handles registry propagation. If the version remains unavailable, the workflow fails before creating downstream release pointers. A forced rerun repairs later steps. |
| Published-tarball verification | Homebrew render | Bounded retries cover transient registry errors. Wrong metadata, redirects, corrupt or empty bytes, missing output, and persistent failures fail closed without emitting a SHA; there is no local-tarball fallback. |
| Render validation and tap token check | Tap branch/PR operations | Missing token, malformed digest, missing substitutions, or invalid render stops before opening/updating the tap PR. |
| Tap PR creation | Formula becoming current in Homebrew | The release job can succeed with review pending. The tap serves the new version only after merge; a separate freshness workflow checks delayed mirror updates. |

The formula render ordering is part of the contract. The template's source-header end marker contains the placeholders; substitution before stripping changes that marker and can cause the strip to delete the whole formula. The upstream release test extracts and runs the workflow's actual render pipeline to guard against this regression.

The tap workflow currently checks syntax with `brew test-bot --only-tap-syntax`; the formula's own `test do` runs `carrier --version` and matches the formula version when formula tests are run. The observed CI workflow does not run a full package installation test.

### Build and Runtime Dependencies

| Context | Dependency | Role |
|---------|------------|------|
| Release runner | Node.js 22 | Build, test, npm metadata access, tarball hashing, and release scripts |
| Release runner | pnpm 10.33.0 | Workspace install and package scripts |
| Workspace install | `pnpm install --frozen-lockfile` | Reproducible dependency graph from committed lockfile |
| Release build | `@carrierllc/mcp` type-check and build | Produce package artifacts before tests and publication |
| Release build | `@carrier/brand` and `@carrier/ocs-client` builds, then `@carrierllc/mcp-server` build | Required by the CLI/server parity test; the server build is deliberately ordered after these workspace dependencies |
| Release checks | Package tests; storefront template dependency install, tests, and Cloudflare build; `check:pack` | Validate shipped package and prevent invalid or oversized npm tarballs |
| Formula install | Homebrew `node` dependency plus npm | Install the published package into `libexec`; package declares Node `>=22` |
| Tap validation | macOS runner and Homebrew setup/test-bot | Formula syntax validation on pushes and PRs |

The formula itself does not build Carrier from source. Product compilation is upstream release work; Homebrew installs the published npm artifact. This keeps the tap's dependency surface to Node and Homebrew.

## Patterns to Follow

### One Authoritative Formula Template
**What:** Keep the editable formula template in the npm source repository and treat the tap formula as generated output.  
**When:** A package release must update a separate package-manager repository whose file layout is fixed by that manager.  
**Example:** Render `__VERSION__` and `__SHA256__` into the template and open one versioned tap PR. The tap commit itself records the source template path and warns against manual edits.

### Derive Integrity from the Published Artifact
**What:** Hash the exact tarball downloaded from the public registry, after verifying npm's SHA-512 integrity and SHA-1 shasum.  
**When:** The package registry may transform or repack files relative to local build output.  
**Example:** The published tarball's computed SHA-256 is the only value passed to the formula renderer; any inability to prove the bytes stops the release path.

### Make Release Dependencies Explicit
**What:** Gate all public release pointers on a confirmed registry artifact, and explicitly build workspace prerequisites before consumers.  
**When:** One source release produces several distribution records or mirrors.  
**Example:** `tag_and_release` and `homebrew` both need the successful `publish` job; the Homebrew PR uses the verified hash output rather than recalculating or guessing it.

## Anti-Patterns to Avoid

### Hand-Editing the Tap Formula
**What:** Changing `Formula/carrier.rb` directly as the durable source of a release update.  
**Why bad:** The next release overwrites it and the version/SHA may drift from npm.  
**Instead:** Change the authoritative template or release integration in its source repository; keep this tap focused on the generated formula and install documentation.

### Hashing a Local Package Instead of Registry Bytes
**What:** Computing Homebrew's SHA from the workspace build or local pack.  
**Why bad:** Local pack output can differ from the published tarball, producing a checksum Homebrew cannot verify.  
**Instead:** Verify and hash bytes downloaded from the canonical npm registry URL.

### Publishing Downstream Pointers Before npm Is Proven Live
**What:** Creating a tag, release, or tap update after a publish command returns success but before the registry serves the exact version.  
**Why bad:** The tap can point users at a missing tarball, or npm and Homebrew can report different current versions.  
**Instead:** Keep exact-version registry verification and successful hash generation as required dependencies.

## Scalability Considerations

This is a single formula and a single release stream; the existing serial release concurrency and one versioned tap PR are appropriate. No additional database, service, or tap-side automation is needed. If more packages are added later, first preserve per-package version/hash provenance and isolate each formula's generated output and PR; the current workflow contract covers `@carrierllc/mcp` only.

## Sources

- Project requirements and scope: [`.planning/PROJECT.md`](../PROJECT.md)
- Tap formula and install contract: [`Formula/carrier.rb`](../../Formula/carrier.rb), [`README.md`](../../README.md)
- Tap syntax workflow: [`.github/workflows/tests.yml`](../../.github/workflows/tests.yml)
- Formula introduction and generated-file provenance: [tap commit dedd5ec](https://github.com/Lifecycle-Innovations-Limited/homebrew-carrier/commit/dedd5ec25b7c8c4b457501815f4bf8a7602fef86)
- Upstream release orchestration: [`carrier.llc/.github/workflows/release.yml`](https://github.com/Lifecycle-Innovations-Limited/carrier.llc/blob/main/.github/workflows/release.yml)
- Published tarball hash verification: [`carrier.llc/scripts/hash-published-tarball.mjs`](https://github.com/Lifecycle-Innovations-Limited/carrier.llc/blob/main/scripts/hash-published-tarball.mjs)
- Formula source template: [`carrier.llc/apps/mcp-stdio/homebrew/carrier.rb.tmpl`](https://github.com/Lifecycle-Innovations-Limited/carrier.llc/blob/main/apps/mcp-stdio/homebrew/carrier.rb.tmpl)
- Render and tap PR contract: [`carrier.llc/apps/mcp-stdio/test/homebrew-release.test.js`](https://github.com/Lifecycle-Innovations-Limited/carrier.llc/blob/main/apps/mcp-stdio/test/homebrew-release.test.js), [`carrier.llc/scripts/request-release-pr.sh`](https://github.com/Lifecycle-Innovations-Limited/carrier.llc/blob/main/scripts/request-release-pr.sh)
- Tap freshness monitoring: [`carrier.llc/.github/workflows/release-freshness.yml`](https://github.com/Lifecycle-Innovations-Limited/carrier.llc/blob/main/.github/workflows/release-freshness.yml)
