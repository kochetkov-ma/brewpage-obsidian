---
last_updated: "2026-12-13"
update_every: 10d
---

# BrewPage Publisher · Obsidian

- Edit `src/main.ts` for plugin behavior and `src/api.ts` for the API layer. The [build](esbuild.config.mjs) generates `main.js`. For version changes keep [manifest](manifest.json), `versions.json` and package metadata aligned.
- Preserve [note cleanup and publish semantics](README.md#commands): repeat note publishes update the same page; selections create new ones. Keep sharing unlisted by default. Use synthetic fixtures; never commit vault content, plugin data or owner tokens. See [network use](README.md#network-use).
- Use the Node version in `.nvmrc`. Run `npm test`; for type checking and bundling run `npm ci` then `npm run build`. See [installation](README.md#install) for manual checks.
