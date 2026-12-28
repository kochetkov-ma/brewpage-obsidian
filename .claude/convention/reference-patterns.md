---
doc_type: llm
version: "8.6.0"
content_version: "8.6.0"
generated_by: "brewcode:convention-setup"
last_updated: "2026-12-26"
code_read: "2026-12-26"
update_every: 7d
---
# Reference patterns

## Plugin code

| Work | Copy from | Keep / trap |
|---|---|---|
| Send a request | `src/main.ts::http` | only network exit; `throw: false` stays: without it a 404 throws before `publishMarkdown` can create the page again |
| Add a setting that holds an object | `src/main.ts::loadSettings` | copy it there and in the `settings` field like `publications`; the spread is shallow and would change `DEFAULT_SETTINGS` |
| Save the owner token from a reply | `src/main.ts::publish` | `readResult` gives `''` when the reply has no token: never overwrite the saved one with it |

## Do not copy

| Seen in | Why | Instead |
|---|---|---|
| `src/main.ts::BrewPageSettingTab` | constructor parameter property: Node cannot load it, so it breaks `npm test` in tested files | in `src/api.ts` declare the field and assign it |
