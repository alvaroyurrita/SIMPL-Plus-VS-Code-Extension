# Contributing to vscode-crestron-splus

Thanks for your interest in improving the Crestron SIMPL+ VS Code extension! This guide helps you set up the project, make changes safely, and submit high‑quality pull requests.

## Project Overview
- VS Code extension for SIMPL+ authoring and tooling
- Written in TypeScript
- Bundled via Webpack
- Tests run with the VS Code Extension Test Runner

## Prerequisites
- Node.js LTS (v18 or newer recommended)
- npm (comes with Node)
- VS Code (latest stable)
- Git

## Getting Started
1. Fork the repository and clone your fork.
2. Install dependencies:
   ```pwsh
   npm install
   ```
3. Build and package locally:
   ```pwsh
   npm run build
   npm run package
   ```
4. Launch the extension in VS Code:
   - Press `F5` (Run → Start Debugging) to open a new Extension Development Host.

## Workspace Layout
- `src/` extension source (providers, helpers, services)
- `syntaxes/` TextMate grammars (YAML/JSON)
- `support/` static data (keywords, categories)
- `testWorkspace/` sample SIMPL+ files for manual testing
- `src/test/` automated tests
- `coverage/` generated test coverage (when enabled)
- `UML/` UML diagrams and related files

## Common Dev Tasks
- Build (type-check + bundle):
  ```pwsh
  npm run build
  ```
- Watch builds during development:
  ```pwsh
  npm run compileWatch
  npm run bundleWatch
  ```
- Run tests:
  ```pwsh
  npm test
  ```
- Package the extension (produces `.vsix`):
  ```pwsh
  npm run package
  ```
- Lint:
  ```pwsh
  npm run lint
  ```
- Convert yaml Syntax into json and watch for changes:
  ```pwsh
  npm run yaml2json-watch
  ```

## UML
Language mindmap and diagrams are stored in the `UML/` directory. UML was written in PlantUML. Convert to SVG before committing. 
```pwsh
npm run puml-to-svg
```

## Coding Standards
- TypeScript: keep types explicit, avoid `any` unless justified.
- Follow existing file structure and naming conventions.
- Keep changes minimal and focused; avoid unrelated refactors in the same PR.
- Prefer small, pure functions in helpers/services.
- No copyright/license headers unless requested.
- Avoid one-letter variable names.

## Formatting & Linting
- Use the repository ESLint configuration.
- Run `npm run lint` before committing.
- Keep formatting consistent; if unsure, run Prettier via your editor.

## Tests
- Add/adjust tests for any new behavior in `src/test/`.
- Prefer targeted tests around the code you changed.
- If you add new providers or helpers, include unit tests and, when practical, sample files in `testWorkspace/`.

## Commit & PR Guidelines
- Create a feature branch off the latest default branch.
- Write clear, scoped commit messages (imperative mood):
  - `feat(formatter): handle Allman braces with inline comments`
  - `fix(tasks): avoid duplicate build targets on reload`
- Rebase (or merge) regularly to keep changes current.
- Keep PRs small and focused, with:
  - What changed and why
  - Any user-facing impact
  - Testing notes (manual + automated)
  - Screenshots or GIFs for UI changes
- Link related issues.

## Reporting Bugs
- Include VS Code version, OS, extension version.
- Minimal reproducible example (prefer a file in `testWorkspace/`).
- Expected vs actual behavior and logs (if any).

## Feature Requests
- Describe the workflow and value.
- Provide examples or mockups.
- Note performance considerations.

## Release Process (Maintainers)
- Ensure `npm run package` passes.
- Update `CHANGELOG.md` and version in `package.json`.
- Tag release and publish the `.vsix` if applicable.

## Code of Conduct
Be respectful and collaborative. Harassment, discrimination, and toxic behavior are not tolerated.

## License
By contributing, you agree that your contributions will be licensed under the repository’s existing license.
