---
title: 'Structurelint vs ls-lint vs eslint-plugin-project-structure'
sidebar_label: 'Compared with others'
sidebar_position: 1.5
description: 'How Structurelint compares with ls-lint and eslint-plugin-project-structure for linting a project folder structure: what each checks, config, and when to pick which.'
keywords:
  [
    ls-lint alternative,
    eslint-plugin-project-structure alternative,
    folder structure linter,
    directory structure lint,
    file naming convention lint,
  ]
---

Three tools lint a JavaScript/TypeScript project's layout, and each answers a different question:

- **ls-lint**: _is every file and directory name in the right case?_
- **eslint-plugin-project-structure**: _is the structure, and what imports what, right, inside ESLint?_
- **Structurelint**: _may this file or folder exist here at all, and is everything required present?_

|                              | structurelint                                    | ls-lint                                  | eslint-plugin-project-structure                          |
| ---------------------------- | ------------------------------------------------ | ---------------------------------------- | -------------------------------------------------------- |
| What it validates            | which files and folders may exist at each level  | file and directory names                 | folder structure, imports between modules, file contents |
| Required files and folders   | yes, `required: true`                            | counts per directory with `exists:N`     | yes, when a related file exists                          |
| Reusable and recursive rules | yes, with a recursion limit                      | glob keys and parent-folder substitution | yes, with a depth limit                                  |
| Needs ESLint                 | no                                               | no                                       | yes                                                      |
| Config                       | `structure.config.ts` (or `.js`, `.mjs`, `.cjs`) | `.ls-lint.yml`                           | ESLint config                                            |

## Which one to pick

- **Only naming matters**, across many languages, as a fast single binary: **ls-lint**.
- **The structure check should live inside ESLint**, next to rules about imports between layers: **eslint-plugin-project-structure**.
- **The layout itself is the contract**: every entry must be allowed by a rule, some must exist, and the result should be a clean gate for CI and AI coding agents outside the ESLint run: **Structurelint**.

Structurelint was extracted from an ESLint structure rule so the check runs **in parallel** with the rest of your tooling. It never scaffolds or generates code; it only reads what is on disk.

## The same rule, two ways

"Components are PascalCase `.tsx` files, and `src/index.ts` must exist":

```ts
// structure.config.ts
import type { IStructureConfig } from '@ladamczyk/structurelint';

export default {
  structureRoot: 'src',
  structure: [
    { name: 'index.ts', required: true },
    { name: 'components', children: [{ name: '{PascalCase}.tsx' }] },
  ],
} satisfies IStructureConfig;
```

With Structurelint, a stray `src/components/helper_old.js` fails because **no rule allows it**, not only because of its case. ls-lint checks the names of the files that are there. See [Rules](./rules.md) for templates and recursion, and [Recipes](./recipes.md) for full layouts.

## Benchmark

Measured on December 27, 2026 against synthetic valid trees (`src/index.js` plus `N` component folders, each containing `index.js`, `<Name>.js`, and `<Name>.spec.js` with one-line JS files). Direct binary execution (no `npx`), 2 warmup runs, median of 10 runs (5 runs for ESLint on the medium and large fixtures):

- **Machine:** Intel Core i7-8650U (8 CPUs), Linux 7.0.0-48-generic x86_64, Node.js `v24.15.0`
- **Versions:** `@ls-lint/ls-lint` `v2.3.2` (native Go binary `ls-lint-linux-amd64`), `@ladamczyk/structurelint` `1.1.6`, `eslint` `10.17.0` + `eslint-plugin-project-structure` `3.14.7`

| Tool                                                      | 301 files (100 components) | 1,501 files (500 components) | 4,501 files (1,500 components) |
| --------------------------------------------------------- | -------------------------: | ---------------------------: | -----------------------------: |
| `ls-lint` (`v2.3.2`, native Go binary)                    |                      16 ms |                        42 ms |                         127 ms |
| `structurelint` (`1.1.6`, `.mjs` config)                  |                      99 ms |                       159 ms |                         242 ms |
| `structurelint` (`1.1.6`, `.ts` config)                   |                     128 ms |                       197 ms |                         271 ms |
| `eslint` + `project-structure` (`projectStructureParser`) |                     426 ms |                     1,119 ms |                       2,242 ms |
| `eslint` + `project-structure` (default JS parser)        |                     464 ms |                     1,224 ms |                       2,517 ms |

### Depth-5 recursive tree

Same rules nested via `components/{PascalCase}/nested/{PascalCase}/...` (branching factor 2, `folderRecursionLimit: 6` for `structurelint` and `eslint-plugin-project-structure`; idiomatic recursive `src/components:` without `**/*` for `ls-lint`):

| Tool                                                      | 1,861 files (620 components) | 4,651 files (1,550 components) |
| --------------------------------------------------------- | ---------------------------: | -----------------------------: |
| `ls-lint` (`v2.3.2`, native Go binary, no `**/*` glob)    |                        93 ms |                         220 ms |
| `structurelint` (`1.1.6`, `.mjs` config)                  |                       164 ms |                         221 ms |
| `structurelint` (`1.1.6`, `.ts` config)                   |                       192 ms |                         253 ms |
| `eslint` + `project-structure` (`projectStructureParser`) |                     1,362 ms |                       2,635 ms |
| `eslint` + `project-structure` (default JS parser)        |                     1,412 ms |                       3,138 ms |

Notes:

- **On flat trees, `ls-lint` is fastest at every size** (6.1× faster than `structurelint` on 301 files, narrowing to 1.9× on 4,501 files as Node startup becomes less of the total). It is a compiled Go binary checking names and casing, not an allowlist with `required` entries.
- **On the depth-5 recursive tree (4,651 files), `structurelint` (`.mjs`) effectively tied the native Go binary** (221 ms vs 220 ms; with a `src/components/**/*` glob, `ls-lint` took 267 ms).
- **`structurelint` (`.mjs`) was 4.3× to 9.3× faster than standalone ESLint + `eslint-plugin-project-structure` on flat trees, and 8.3× to 11.9× faster on the depth-5 recursive tree**, even with `projectStructureParser` (which returns an empty AST stub to skip parsing). Using a `.ts` config adds about 28–38 ms for config transpilation.
- **Depth-5 violation check:** a stray PascalCase file directly at `src/components/HelperOld.js` passed `ls-lint`'s recursive `src/components:` rule, while both `structurelint` and `eslint-plugin-project-structure` rejected it because no rule allows a file there. Removing a required `index.js` at depth 5 failed `structurelint` via `required: true`.
- If `eslint-plugin-project-structure` runs inside an ESLint pass you already execute, you avoid paying ESLint startup twice. Structurelint's gain is running as a separate parallel check with `--json` output and a JS API.
- Fixtures use minimal one-line `.js` files; on real TypeScript/React codebases, ESLint's default parser also parses source code contents.
