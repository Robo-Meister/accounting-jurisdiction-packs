# Accounting jurisdiction pack manifest standard

This folder defines a manifest standard for layered accounting rollout packs.

## Design goals
- Represent layered rollout: **country -> federal -> state -> entity overlays (later)**.
- Keep dependencies explicit so pack installation order is deterministic.
- Support internal-first rollouts, maturity staging, and TODO-driven expansion.
- Stay country-agnostic so PL/EU/other jurisdictions fit the same model.

## Manifest file format
Each pack manifest is a JSON object using `manifest.schema.json`.

### Required fields
- `packageKey` - unique package ID (`acc.us.base`, `acc.us.state.wy`, etc.)
- `name` - human-readable title.
- `countryCode` - ISO-like country code (`US`, `PL`, ...).
- `scopeLevel` - one of `country | federal | state`.
- `module` - owning module (for now `accounting`).
- `supportedEntityTypes` - company/entity types the pack supports.
- `capabilities` - declared capability surface.
- `requiresPackages` - hard dependencies.
- `maturity` - one of `planned | alpha | beta | ga`.
- `rolloutStatus` - one of `internal_showcase | pilot | limited_public | public`.
- `internalOnly` - rollout visibility gate.
- `todo` - explicit deferred items.
- `store` - Robo Store distribution metadata envelope:
  - `title`
  - `summary`
  - `jurisdictionScope`
  - `maturity`
  - `includedCapabilities`
  - `subscriptionRelation`
  - `roadmap`

### Optional fields
- `stateCode` - required when `scopeLevel = state`.
- `notes` - operator notes.
- `version` - manifest version (default `1.0.0`).

## Layering rules
1. State packs SHOULD depend on country base and (if used) federal pack.
2. Federal packs SHOULD depend on country base.
3. Future entity overlays SHOULD depend on the most specific jurisdiction pack available.

## Starter manifests included
- `us-base.manifest.json`
- `us-federal.manifest.json`
- `us-wy.manifest.json`
- `us-ca.manifest.json`
- `us-tx.manifest.json`
- `us-fl.manifest.json`

These cover the requested U.S. base/federal/state rollout and demonstrate explicit dependencies.

## Future PL/EU fit
The same model supports PL/EU by changing:
- `countryCode`
- `scopeLevel`
- `capabilities`
- dependency graph

No schema change is required to add PL or EU country-level packs.

## Operational release train
- Shared U.S. state-pack release cadence artifact: `releases/us-state-pack-release-train.v1.json`.
- Tracks staged promotion (`internal_then_pilot_then_external`) with per-state next-gate evidence requirements.
