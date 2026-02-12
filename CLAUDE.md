# CLAUDE.md

## Project Overview

**Blueprint** is a construction management application with a Node.js/Express backend and a React/TypeScript frontend. The repository is structured as a monorepo.

**Current status:** Early initialization phase. The project scaffolding (package.json, README) exists but source code directories, dependencies, and tooling have not yet been set up.

## Repository Structure

```
blueprint/
├── package.json          # Root NPM package (v1.0.0)
├── README.md             # Project description
└── CLAUDE.md             # This file
```

### Planned Architecture

The project is intended to be a monorepo containing:
- **Backend:** Node.js + Express (REST API)
- **Frontend:** React + TypeScript (SPA)

No `backend/` or `frontend/` directories exist yet. These need to be created as the project is built out.

## Development Setup

### Prerequisites
- Node.js (version TBD — not yet specified in `engines` field or `.nvmrc`)
- npm (ships with Node.js)

### Getting Started
```bash
npm install
```

> **Note:** No dependencies are currently listed in package.json. This command will become relevant once dependencies are added.

## Commands

| Command      | Description                          | Status         |
|-------------|--------------------------------------|----------------|
| `npm test`  | Run tests                            | Placeholder only — exits with error |

No build, lint, format, or dev server scripts are configured yet.

## What's Not Yet Configured

The following are expected for a project of this type but do not exist yet:

- **Source code** — No `src/`, `backend/`, or `frontend/` directories
- **Dependencies** — No `dependencies` or `devDependencies` in package.json
- **TypeScript** — No `tsconfig.json` despite React/TypeScript being the stated frontend stack
- **Build tooling** — No Webpack, Vite, or similar bundler configuration
- **Testing** — No test framework (Jest, Vitest, etc.) installed or configured
- **Linting/Formatting** — No ESLint or Prettier configuration
- **CI/CD** — No GitHub Actions workflows or other CI pipelines
- **Environment config** — No `.env.example` or environment variable documentation
- **.gitignore** — No ignore rules (should be added before `node_modules/` or build artifacts appear)

## Conventions

### Git
- Default branch: `master`
- Commit messages: imperative mood, descriptive (e.g., "Initialize monorepo structure for backend and frontend")

### Code Style
Not yet established. When setting up, the project should define:
- ESLint configuration for both JS (backend) and TSX (frontend)
- Prettier for consistent formatting
- Shared config at the monorepo root with per-package overrides if needed

## Notes for AI Assistants

- This is a greenfield project. Most infrastructure and source code still needs to be created.
- When adding new features or structure, follow the monorepo pattern described in the README (backend + frontend in one repo).
- Always check whether tooling/config files have been added since this document was last updated — the project is actively being scaffolded.
- There are no tests to run yet. The `npm test` script is a default placeholder.
- No `.gitignore` exists — be careful not to commit `node_modules/`, `.env`, or build output.
