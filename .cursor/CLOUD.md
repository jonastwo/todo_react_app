# Cloud Agent Instructions

## Project Overview
React 18 Todo application using Mantine UI v4 for task management. Frontend-only SPA with localStorage persistence.

## Development Commands

| Action | Command |
|--------|---------|
| Start dev server | `npm start` (port 3000) |
| Run tests | `npm test` |
| Lint | `npx eslint src/` |
| Build | `npm run build` |

## Key Notes
- No backend required - uses browser localStorage for persistence
- Dark/light mode toggle available (Cmd/Ctrl+J or click icon)
- Peer dependency warnings from Mantine v4 with React 18 are expected and do not affect functionality
- ESLint configured via react-app preset; existing warnings are cosmetic (unused imports)
