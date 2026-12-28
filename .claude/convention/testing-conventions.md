---
doc_type: llm
version: "8.6.0"
content_version: "8.6.0"
generated_by: "brewcode:convention-setup"
last_updated: "2026-12-26"
code_read: "2026-12-26"
update_every: 7d
---
# Testing conventions

## Bases and helpers

| Need | Copy from | Trap |
|---|---|---|
| Form of every test | `test/api.test.ts` | flat `test()` with the GIVEN/WHEN/THEN sentence as its title, no such comments in the body (4 of 4) |
| Fake BrewPage API | `test/api.test.ts::fakeHttp` | it empties the array it gets: pass a copy; unused replies do not fail, so also compare `calls` |
| Plugin version in a request | `test/api.test.ts::anonymous` | `1.0.1` is a fixture paired with `clientVersion`: leave it on a release |
| Types in test code | `tsconfig.json` | covers `src/` only and Node strips types: a type error in a test shows nowhere |
