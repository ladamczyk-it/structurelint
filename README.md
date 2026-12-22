# @ladamczyk/structurelint

![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/ladamczyk-it/structurelint/main.yml?logo=github&style=for-the-badge)
![Docusaurus Build Status](https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Fwp.hapi.ovh%2Fapi%2Fbadges%2Fladamczyk-it%2Fstructurelint%2Fcc.xml&query=%2FProjects%2FProject%2F%40lastBuildStatus&style=for-the-badge&logo=docusaurus&label=Docs)
![NPM Downloads](https://img.shields.io/npm/dm/%40ladamczyk%2Fstructurelint?logo=npm&style=for-the-badge)

![NPM Version](https://img.shields.io/npm/v/%40ladamczyk%2Fstructurelint?label=NPM%20version)
![NPM Unpacked Size](https://img.shields.io/npm/unpacked-size/%40ladamczyk%2Fstructurelint?label=Size)
![NPM License](https://img.shields.io/npm/l/%40ladamczyk%2Fstructurelint?label=License&color=blue)

[![Homepage](https://img.shields.io/github/package-json/homepage/ladamczyk-it/structurelint?label=Homepage&color=orange&style=plastic)](https://structurelint.adamczyk.ovh/)
[![Author](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fladamczyk-it%2Fstructurelint%2Frefs%2Fheads%2Fmain%2Fpackage.json&query=%24.author.name&label=Author&color=orange&style=plastic)](https://adamczyk.ovh/)

Lint your project's file and folder structure against rules you define: every stray file and every missing one is flagged, locally, in CI and in code AI agents write. A CLI and a JavaScript API, and an optional check inside [qoq](https://qoq.adamczyk.ovh/).

## Rationale

A standalone linter that validates an existing project's file/folder structure against rules you define — no scaffolding, no code generation. It only inspects what is already on disk and reports anything that does not match.

It was extracted from an ESLint structure rule so structure validation can run **in parallel** with the rest of your tooling instead of being sequenced inside the ESLint pipeline. It is not tied to React (or any framework): the rules describe whatever layout your JS/TS project uses.

Rules are **recursive** — a rule can reference itself or other named rules to describe nested structures (e.g. `components/Button/nested/Icon`, where `nested` reuses the same PascalCase component rules as the root `components`).

## Install

```bash
npm install --save-dev @ladamczyk/structurelint
```

or run it directly:

```bash
npx @ladamczyk/structurelint
```

## Usage

Create a `structure.config.ts` (or `.js`, `.mjs`, `.cjs`) at your project root that default-exports a config (auto-discovered up to the nearest `package.json`; there is no `--config` flag, and `.ts` configs run directly without a build step), then run `structurelint`:

```bash
structurelint              # validate, pretty output
structurelint --json       # machine-readable output (for CI / AI consumption)
structurelint -h           # list all options
```

It exits with code `0` when the structure is valid and `1` when there are violations (`2` on a usage error such as a missing config).

| Option              | Default         | Description                                         |
| ------------------- | --------------- | --------------------------------------------------- |
| `-p, --path <path>` | `structureRoot` | Root folder to validate (overrides `structureRoot`) |
| `--json`            | —               | Emit machine-readable JSON instead of text          |

## Config

The config default-exports an object: an optional `structureRoot` (defaults to `.`), an optional `ignorePatterns` list (supports `*`, `**`, and `?`; `node_modules` and `.git` are always ignored), the `structure` array (allowed children of the root), and an optional `rules` map of reusable named rules referenced via `{ ruleId }`.

A rule is a folder rule when it has `children`, otherwise it is a file rule (use `children: []` for an empty folder). Set `required: true` on a rule to make at least one matching entry mandatory in its parent folder, and `folderRecursionLimit` on a referenced rule to cap recursion depth along a branch. The `name` is a literal or a template:

| Token in `name`          | Matches                            |
| ------------------------ | ---------------------------------- |
| `{PascalCase}`           | `Button`, `ButtonGroup`            |
| `{camelCase}`            | `useStore`, `fetch`                |
| `{kebab-case}`           | `my-feature`                       |
| `{snake_case}`           | `my_module`                        |
| `{SCREAMING_SNAKE_CASE}` | `MAX_VALUE`                        |
| `{anyCase}`              | any single segment                 |
| `(ts\|tsx)`              | one of the listed alternatives     |
| `*`                      | any run of characters in a segment |

```ts
import type { IStructureConfig } from '@ladamczyk/structurelint';

const config = {
  structureRoot: 'src',
  ignorePatterns: ['*.d.ts', '*.stories.tsx'],
  rules: {
    // A single PascalCase component folder, recursive via `nested/`.
    component_folder: {
      name: '{PascalCase}',
      folderRecursionLimit: 5,
      children: [
        { name: 'index.ts' },
        { name: '{PascalCase}.(ts|tsx)' },
        { name: '{PascalCase}.spec.(ts|tsx)' },
        { ruleId: 'nested_folder' },
      ],
    },
    // `nested/` reuses the same component rules — this is the recursion.
    nested_folder: {
      name: 'nested',
      children: [{ ruleId: 'component_folder' }],
    },
  },
  structure: [
    {
      name: 'components',
      children: [{ ruleId: 'component_folder' }],
    },
  ],
} satisfies IStructureConfig;

export default config;
```

With the config above, `components/Button/nested/Icon/Icon.tsx` is valid, while `components/Button/nested/icon` (lowercase) is reported as an unexpected folder.

## JavaScript API

The package also exports an ESM-only JavaScript API, with TypeScript declarations. `lint` runs the same validation and returns structured results without printing or exiting:

```js
import { lint, format } from '@ladamczyk/structurelint';

const result = await lint({ path: 'src', stats: false });

result.passed; // boolean — no violations
result.root; // the validated root folder
result.violations; // Array<{ path, type: 'unexpected' | 'missing', message, expected }>

process.stdout.write(format(result)); // or format(result, true) for JSON
```

Pass `config` to validate against a config object you already hold, skipping discovery of `structure.config.*` entirely:

```js
const result = await lint({ config: { structureRoot: 'src', structure }, stats: false });
```

Additional named exports: `validate`, `loadConfig`, `templateToRegex`, `globToRegex`, `isIgnored`, `DEFAULT_PATH`, `DEFAULT_IGNORE`, `DEFAULT_CONFIG_FILES`, and the TypeScript types (`IStructureConfig`, `IStructureRule`, `IRuleRef`, `TStructureNode`, `IViolation`, `ILintOptions`, `ILintResult`).

Each violation in `result.violations` is `{ path, type, message, expected }`:

- `type: 'unexpected'` — a file or folder matched no rule at its level; `expected` lists the allowed name patterns for that entry kind (folders vs files).
- `type: 'missing'` — a `required` rule had no matching entry; `expected` is `[rule.name]`.

## AI agents and CI

AI coding agents create files wherever the task is easiest; a structure check makes the layout a rule they hit at once. Exit code `1` means violations, `2` a usage error, and `--json` prints `{ passed, root, violations[] }`, where each violation carries `path`, `type` (`unexpected` or `missing`), `message` and `expected`, the names that would have been allowed. Runs with `--json`, `CI=true` or no terminal are never prompted. An `AGENTS.md` snippet is in [AI agents and CI](https://structurelint.adamczyk.ovh/docs/ai-agents-and-ci).

## qoq

[qoq](https://qoq.adamczyk.ovh/) runs Structurelint in-process when `qoq.config.js` has a `structurelint` block (the same keys as `structure.config.ts`); it is off without one. Violations fail `qoq --check`. qoq passes its own block, so `structure.config.*` is not read there, and the whole tree is checked even on staged runs. `--skip-structurelint` skips it for one run. More in [qoq integration](https://structurelint.adamczyk.ovh/docs/qoq).

## Anonymous usage stats

Opt-in, off until a human says yes. A counted run posts one constant to `https://stats.adamczyk.ovh` and nothing else — every run, every flag combination, byte for byte the same body:

```jsonc
{ "tool": "structurelint", "options": [] } // `options` is always empty
```

Where an outbound POST never leaves the network, the same run counts as a plain image GET instead — `https://adamczyk.ovh/img/stats/pixel.png?tool=structurelint` — which carries the same single value and nothing more.

So the only thing a send carries is that a run happened, and CLI and API runs count under the same name. Never sent: your code, file names, paths, config contents, violations, the flags you typed, project or package names, or anything identifying the user or machine. Sends are fire-and-forget with a 2s timeout; a failure is swallowed and never affects the exit code.

- **CLI** — asks the user, once, the first time it runs with a TTY on both stdin and stdout, and stores the answer as `stats` in the `structure.config.*` it already loads (spliced into your own source, so comments and formatting survive):

  | Config state   | Meaning     | Effect                                        |
  | -------------- | ----------- | --------------------------------------------- |
  | `stats: true`  | allowed     | one POST per run                              |
  | `stats: false` | denied      | nothing sent, never asked again               |
  | no key         | never asked | nothing sent, asked again on the next TTY run |

  Edit or delete the key to change the answer; deleting it returns to "never asked". Runs that can't ask — `CI=true`, a pipe, `--json`, or a project with no config file to record the answer in — are never prompted and write nothing, so they leave the question open rather than answering it for the user. While no answer is stored they are never counted; once `stats: true` is stored, CI and `--json` runs that read that config are counted too.

- **API** — never prompts, never reads the consent from the config, and has no default. `stats: boolean` is a **required** option on `lint()`: the caller holds its own user's consent, so it must pass `true` or `false` outright. `false` sends nothing.

  A host that keeps the structure in its own config — QoQ holds it inline in `qoq.config.*` — passes it as `lint({ config, stats })` rather than reaching past `lint()`: sending stays inside this package, so there is exactly one place consent is checked.

## Last 12 months usage statistics (>=1.1.0)

Regenerated on each release, for daily updated numbers click on chart or visit [structurelint.adamczyk.ovh/docs/usage-statistics](https://structurelint.adamczyk.ovh/docs/usage-statistics).

[![Last 12 months usage statistics](https://structurelint.adamczyk.ovh/img/stats/structurelint.png?date=2026-12-06)](https://structurelint.adamczyk.ovh/img/stats/structurelint.png)
