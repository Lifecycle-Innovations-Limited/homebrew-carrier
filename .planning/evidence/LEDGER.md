# Demand Evidence — Homebrew Carrier Tap

One section per milestone. Evidence entries are append-only; verdicts update in place with a date. Facts only — every entry names its source. Maintained under `ops-pmf`.

## v1.2 — Growth + Operator Acquisition

- Payer: Carrier operators and developer teams adopting Carrier CLI / `carrier-mcp` on macOS (distribution channel only; billing occurs on the Carrier platform via Clerk Billing / Stripe MoR, not through the tap)
- First euro: UNVERIFIED in this repo — distribution tap only; no payment or install-to-paid attribution records live in this repository
- Evidence tier: E0
- Verdict: EVIDENCE-PENDING (gate run: 2026-12-06)

### Evidence (counted facts only, each with a source)

| Date | Type | Tier | Fact | Source |
| ---- | ---- | ---- | ---- | ------ |
| 2026-12-04 | distribution baseline | E0 | Tap formula maintained by upstream `@carrierllc/mcp` release workflow; GSD `.planning` seed landed at `1a918a9a` with no counted tap install or paid conversion data in repo | `.planning/PROJECT.md`, PR #69 (`1a918a9a`) |
| 2026-12-05 | release freshness | E0 | Formula updated to `@carrierllc/mcp@0.13.102` via generated PR #72 (`dccc60a2`); `release-freshness` confirmed `0.13.102 is current` | PR #72 (`dccc60a2`), `carrier.llc` Actions run `47570723138`, Linear `CAR-642` |

### Evidence plan (while verdict is EVIDENCE-PENDING)

- Test: Complete Phase 1 release-integrity verification and link macOS operator onboarding/activation counts from Carrier platform telemetry (`carrier.llc` v1.2 Growth + Operator Acquisition).
- Owner: Carrier coordinator
- Deadline: 2026-12-20
- Pass threshold: Counted macOS operator installs/activations or linked Carrier platform E2/E3 demand proof recorded here with source, or explicit update of this verdict.

### Gate notes

- 2026-12-06 — Seeded from `.planning/PROJECT.md`, `.planning/ROADMAP.md`, `.planning/STATE.md`, and verified release receipts (`1a918a9a`, `dccc60a2`, `CAR-642`).
