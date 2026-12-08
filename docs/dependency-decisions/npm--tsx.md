---
package: tsx
ecosystem: npm
verdict: remove
decided: 2026-12-07
source_version: 4.23.15
license: MIT
replacement: bun src/cli.ts (the existing `dev` script)
revisit: if a Node-only TypeScript runner is needed for development again
---

tsx was a dev dependency used only by the `dev:tsx` script and a README
fallback (`npx tsx src/cli.ts`); no code, config, CI workflow or shell script
invoked it, and the `dev` script already runs the CLI with bun. Removing it
drops 28 lockfile entries (tsx, esbuild with its install script, and 26
`@esbuild/*` platform binaries) and the `esbuild@0.28.1` allowScripts entry.
Reconsider if contributors need to run the TypeScript sources directly on
Node without bun or a build.
