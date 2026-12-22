# Changelog — Greenglass Terrarium — Biomes

## 2.0.0-falconhub.1 — 2026-12-21
- Save export/import JSON (download + file/paste import, validated, reloads after import) for `greenglass-save-v1`
- Offline gains verified in code (not playtested): the save carries `savedAt`; on load, away time over 60 s runs `catchUp(away, true)` — capped at (2 + 2×roots) hours (24 h with Eternal), scaled by 0.25 + 0.1×roots efficiency (1.0 with Eternal), with a welcome-back modal. No change needed; documented here so it is no longer 'unverified' at code level

### Deferred
- Offline-gain balance still needs a real playtest with an aged save; exact amounts were not simulated

## v1 — original upload

- As uploaded; see README for the original description.
