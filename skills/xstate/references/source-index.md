# Source Index

Canonical sources and version pins for vendored content.

## Provenance

| Source                                              | Ref    | Resolved       | Date       |
| --------------------------------------------------- | ------ | -------------- | ---------- |
| [statelyai/docs](https://github.com/statelyai/docs) | `main` | `577911e8ae62` | 2026-12-07 |
| [xstate npm](https://www.npmjs.com/package/xstate)  | `5`    | `5.33.5`       | 2026-12-07 |

## External references (not vendored)

- [jsdocs.io/package/xstate](https://www.jsdocs.io/package/xstate) — rendered API browser
- [stately.ai/docs](https://stately.ai/docs) — official docs site

## Re-sync

```bash
# Update to latest
bash scripts/sync-docs.sh

# Pin specific versions
bash scripts/sync-docs.sh --xstate-version 5.33.5 --docs-ref 577911e8ae62
```

## Vendored layout

- `docs/` — narrative MDX from statelyai/docs (142 files)
- `api/` — TypeScript declarations from xstate npm (59 .d.ts files)
- `api/package.json` — package exports map

## Freshness rule

Guidance is pinned to versions above. When user asks about newer APIs:

1. Answer with pinned guidance first
2. State version limit
3. Recommend checking latest docs
