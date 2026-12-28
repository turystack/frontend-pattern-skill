<div align="center">
  <a href="https://tury.dev"><img src="https://tury.dev/logo.svg" alt="Turystack" width="88" height="88" /></a>
  <h1>@turystack/frontend-pattern</h1>
  <p>An agent skill that says how each layer of a Turystack web app is written.</p>
  <p>
    <a href="https://www.npmjs.com/package/@turystack/frontend-pattern"><img src="https://img.shields.io/npm/v/@turystack/frontend-pattern" alt="npm version" /></a>
    <a href="https://github.com/turystack/frontend-pattern-skill/actions/workflows/validate.yml"><img src="https://github.com/turystack/frontend-pattern-skill/actions/workflows/validate.yml/badge.svg?branch=main" alt="Validate" /></a>
    <a href="https://github.com/turystack/frontend-pattern-skill/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license" /></a>
  </p>
  <p>
    <a href="https://tury.dev/libs/frontend-pattern">Documentation</a> ·
    <a href="https://www.npmjs.com/package/@turystack/frontend-pattern">npm</a> ·
    <a href="https://github.com/turystack/frontend-pattern-skill/issues">Issues</a>
  </p>
</div>

## What it solves

Frontend engineering constitution skill — how each layer and cross-cutting concern is written in a turystack frontend. Installed into .claude/skills and/or .codex/skills via the turystack CLI.

- **Structure:** routes, features, components, client state and server state.
- **Screens:** forms, tables, filters, uploads, and the loading, empty and error states.
- **What every screen owes:** accessibility, translated content, responsive layout and permissions.
- **Testing, telemetry and performance**, one file each.

## Installation

```bash
pnpm add -D @turystack/frontend-pattern
```

## Usage

The Turystack CLI copies the skill into the project, where the agent finds it:

```bash
npx @turystack/cli skills --skills frontend --claude --yes   # .claude/skills
npx @turystack/cli skills --skills frontend --codex --yes    # .codex/skills
```

It lands as `turystack-frontend-pattern` and is rewritten on every install: a project reads it and never edits it. `turystack create` installs it into `.claude/skills` by itself.

## Contents

- [Frontend Engineering Standards](00-overview.md)
- [Project Structure & Ownership](01-project-structure.md)
- [API Contract & Server State](02-sdk.md)
- [Features, Components & Client State](03-components-client-state.md)
- [Routes & App Shell](04-routes-app-shell.md)
- [Forms](05-forms.md)
- [Tables & Detail Surfaces](06-data-surfaces.md)
- [UI States & Feedback](07-ui-states-and-feedback.md)
- [Accessibility](08-accessibility.md)
- [Content & i18n](09-content-i18n.md)
- [Responsive & Density](10-responsive-density.md)
- [Error Handling](11-error-handling.md)
- [Security & Permissions](12-security-permissions.md)
- [Testing](13-testing.md)
- [Telemetry](14-telemetry.md)
- [Performance](15-performance.md)
- [File uploads](16-file-uploads.md)
- [List filters](17-list-filters.md)
- [Skill manifest](SKILL.md)

## Documentation

**https://tury.dev/libs/frontend-pattern**

## Development

```bash
npx @turystack/proof-mode-gates skill .
```

## License

[MIT](https://github.com/turystack/frontend-pattern-skill/blob/main/LICENSE) © Turystack
