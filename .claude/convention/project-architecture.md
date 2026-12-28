---
doc_type: llm
version: "8.6.0"
content_version: "8.6.0"
generated_by: "brewcode:convention-setup"
last_updated: "2026-12-26"
code_read: "2026-12-26"
update_every: 7d
---
# Project architecture

## Where things live

| Surface | Path | Note |
|---|---|---|
| Logic that needs a test | `src/api.ts` | Node loads it without Obsidian: no runtime import from `obsidian`, no enum or parameter property, relative imports end in `.ts`; the build accepts all three, only `npm test` fails |

## Build, generated code, migrations

| What | Path | Trap |
|---|---|---|
| Obsidian API newer than the supported app | `manifest.json` | typings are 1.14.4, `minAppVersion` is 1.5.0: newer calls compile and break old apps; check `@since` first |
| Release | `manifest.json` | tag equals `version` without a `v`; no CI, so build and attach `main.js` and `manifest.json` by hand |

## Deliberate deviations

| Path | Why it stays |
|---|---|
| `src/main.ts::display` | deprecated since Obsidian 1.13, but its replacement does not exist in the supported 1.5.0 |
