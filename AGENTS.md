# AGENTS.md

## Cloud-specific instructions

This is a single-page React (Create React App) Todo application using Mantine v4 for UI components. No backend, database, or external services are required.

### Quick reference

- **Dev server**: `npm start` (runs on port 3000 with hot-reload)
- **Lint**: `npx eslint src/` (ESLint config is in `package.json` under `eslintConfig`)
- **Tests**: `npm test` (Jest + React Testing Library; note: no test files exist yet — use `--passWithNoTests` to avoid exit code 1)
- **Build**: `npm run build`

### Non-obvious notes

- The project has peer dependency warnings between `@radix-ui` packages (used by Mantine v4) and React 18. These are harmless and do not affect functionality.
- Data is persisted in browser `localStorage` — there is no server-side state.
- The `homepage` field in `package.json` is set for GitHub Pages deployment (`/todo_react_app/`); the dev server is unaffected, but production builds assume that base path.
