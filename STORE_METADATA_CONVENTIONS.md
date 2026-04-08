# Robo Store alignment conventions for accounting packs

Each accounting pack manifest should carry a `store` object (jurisdiction manifests) or `storeMetadata` object (standalone package manifests) with:

- `title` / `storeTitle`
- `summary` / `storeSummary`
- `jurisdictionScope`
- `maturity`
- `includedCapabilities`
- `subscriptionRelation`
- `roadmap` / `roadmapTodo`

These fields make future Robo Store cards and package detail pages renderable without redesigning manifest structures.

## Mapping intent

- **Store title** → listing headline.
- **Summary** → one-line package pitch.
- **Jurisdiction scope** → country/federal/state badge.
- **Maturity** → release confidence marker.
- **Included capabilities** → quick checklist in card/detail view.
- **Subscription relation** → entitlement gating and upgrade prompts.
- **Roadmap TODO** → transparent rollout planning for pilot users.
