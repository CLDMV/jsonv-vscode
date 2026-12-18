# JSONV Language Support (VS Code)

VS Code language support for `.jsonv` files (JSON5 + JSONV extensions).

If you want the JSONV language specification and examples, see the main JSONV repository:
https://github.com/CLDMV/jsonv

## ✨ What's New

### Latest: v0.1.13 (December 2026)

- **Test runner bump, no runtime change** — `@cldmv/vitest-runner` moves to 2.2.2, which loads `flatted` from its own dependencies and passes a `--config` through to the coverage merge ([#77](https://github.com/CLDMV/jsonv-vscode/pull/77), [#78](https://github.com/CLDMV/jsonv-vscode/pull/78)). Dev dependency only; no runtime code changed.
- [View full v0.1.13 Changelog](https://github.com/CLDMV/jsonv-vscode/blob/master/docs/changelog/v0/v0.1.13.md)

### Recent Releases

- **v0.1.12** (December 2026) — dev-tooling refresh and header restamp; the grammar, language configuration and icons are unchanged ([Changelog](https://github.com/CLDMV/jsonv-vscode/blob/master/docs/changelog/v0/v0.1.12.md))
- **v0.1.11** (October 2026) — test-toolchain bump: `@cldmv/vitest-runner` 1.5.3 and `vitest` 5.0.3; contributors need Node.js 22.12 or later to run the tests, and the extension is unchanged ([Changelog](https://github.com/CLDMV/jsonv-vscode/blob/master/docs/changelog/v0/v0.1.11.md))
- **v0.1.10** (October 2026) — dev-tooling dependency bump: `@cldmv/fix-headers` 2.2.0 and `@cldmv/configs` 1.2.4 for the repository's header maintenance; the grammar and language configuration are unchanged ([Changelog](https://github.com/CLDMV/jsonv-vscode/blob/master/docs/changelog/v0/v0.1.10.md))
- **v0.1.9** (October 2026) — CI only: the in-repo PR mirror job now always runs and reports under a non-required name instead of being skipped ([Changelog](https://github.com/CLDMV/jsonv-vscode/blob/master/docs/changelog/v0/v0.1.9.md))

## What this extension provides

- Language registration for `.jsonv`
- Syntax highlighting via TextMate grammar
- Comment toggling for `//` and `/* */`
- Auto-closing pairs for braces, brackets, quotes, and backticks

## What this extension does not provide

- Linting or validation (use eslint-plugin-jsonv in your project ESLint config: https://github.com/CLDMV/jsonv-eslint-plugin-jsonv)

## Local development

1. Open this folder in VS Code.
2. Press `F5` to launch the Extension Development Host.
3. Open a `.jsonv` file and verify the language mode is **JSONV**.

## Packaging and install

These npm scripts are defined in [package.json](package.json):

- `npm run build` — packages the extension to a `.vsix` in the repo root.
- `npm run clean` — removes generated `.vsix` files.
- `npm run install` — builds and installs the latest `.vsix` via the VS Code CLI.

## Repo layout

- [package.json](package.json) — extension manifest and contribution points.
- [language-configuration.json](language-configuration.json) — comment syntax, brackets, and auto-closing pairs.
- [syntaxes/jsonv.tmLanguage.json](syntaxes/jsonv.tmLanguage.json) — TextMate grammar for JSONV.
- [icons/](icons/) — language icons referenced by the manifest.
