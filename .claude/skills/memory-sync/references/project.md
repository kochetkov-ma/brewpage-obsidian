---
claude_line: "CLAUDE.md"
doc_type: llm
generated_by: "brewdoc:memory-sync-setup"
last_updated: "2026-12-26"
files_cksum: "writer.md:2068134966 checker.md:3712371119 docs-guide.md:2333789094 memory-guide.md:140935594 agent-audit.md:2171476681 prompting-guide.md:1497128404 hard-sync.md:1296415813 verify.sh:2827807113 SKILL.md:2379782963"
---
# What /memory-sync knows about this project

Documentation: context only
Language: English; other languages only as trigger words in descriptions
Emphasis: none

## Files

The first row that matches a file counts; a file without a row is edited by `general-purpose`.

| Files | Treatment | Owner | Why |
|---|---|---|---|

## Facts

| Claim | How to verify |
|---|---|
| test and build commands | `node -p "const s = require('./package.json').scripts; s.test + ' ; ' + s.build"` |
| Node version | `cat .nvmrc` |
| pinned Obsidian typings | `node -p "require('./package.json').devDependencies.obsidian"` |
| oldest supported Obsidian | `node -p "require('./manifest.json').minAppVersion"` |
| the build writes `main.js`, which Git ignores | `rg -n 'outfile' esbuild.config.mjs && git check-ignore main.js` |
| default namespace is unlisted | `rg -n 'DEFAULT_NAMESPACE =' src/api.ts` |
| `src/api.ts` does not import `obsidian` | `rg -n "from 'obsidian'" src` lists `src/main.ts` only |
| the type check covers `src/` only | `rg -n '"include"' tsconfig.json` |
| no CI | `git ls-files .github` prints nothing |
| release tags have no `v` | `git tag` |
| README sections that `AGENTS.md` links to | `rg -n '^## (Commands\|Network use\|Install)$' README.md` |

## House rules

| What | Rule |
|---|---|
| `CLAUDE.md` | stays a pointer to `AGENTS.md`; shared instructions go into `AGENTS.md`, which other assistants read too |
| public repository | no private data, vault content, owner tokens or paths of one machine in any file |
