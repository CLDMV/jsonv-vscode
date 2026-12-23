# JSONV Language Support (VS Code)

VS Code language support for `.jsonv` files (JSON5 + JSONV extensions).

If you want the JSONV language specification and examples, see the main JSONV repository:
https://github.com/CLDMV/jsonv

## ✨ What's New

### Latest: v0.1.14 (December 2026)

- **Dev tooling only** — `@cldmv/fix-headers` 2.9.0, `@cldmv/configs` 1.8.1 and `@cldmv/vitest-runner` 2.2.4 ([#81](https://github.com/CLDMV/jsonv-vscode/pull/81), [#83](https://github.com/CLDMV/jsonv-vscode/pull/83), [#84](https://github.com/CLDMV/jsonv-vscode/pull/84), [#85](https://github.com/CLDMV/jsonv-vscode/pull/85), [#87](https://github.com/CLDMV/jsonv-vscode/pull/87)). The extension itself is unchanged.
- [View full v0.1.14 Changelog](https://github.com/CLDMV/jsonv-vscode/blob/master/docs/changelog/v0/v0.1.14.md)

### Recent Releases

- **v0.1.13** (December 2026) — `@cldmv/vitest-runner` 2.2.2 (dev dependency only); no runtime change ([Changelog](https://github.com/CLDMV/jsonv-vscode/blob/master/docs/changelog/v0/v0.1.13.md))
- **v0.1.12** (December 2026) — dev-tooling refresh and header restamp; the grammar, language configuration and icons are unchanged ([Changelog](https://github.com/CLDMV/jsonv-vscode/blob/master/docs/changelog/v0/v0.1.12.md))
- **v0.1.11** (October 2026) — test-toolchain bump: `@cldmv/vitest-runner` 1.5.3 and `vitest` 5.0.3; contributors need Node.js 22.12 or later to run the tests, and the extension is unchanged ([Changelog](https://github.com/CLDMV/jsonv-vscode/blob/master/docs/changelog/v0/v0.1.11.md))
- **v0.1.10** (October 2026) — dev-tooling dependency bump: `@cldmv/fix-headers` 2.2.0 and `@cldmv/configs` 1.2.4 for the repository's header maintenance; the grammar and language configuration are unchanged ([Changelog](https://github.com/CLDMV/jsonv-vscode/blob/master/docs/changelog/v0/v0.1.10.md))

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
