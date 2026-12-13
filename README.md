# Tarsier Skin Analysis

An AI skin analysis app prototype: onboarding, a guided skin scan flow, a results report, a personalised routine, product suggestions, and progress tracking.

> **Status:** early prototype. The scan flow is currently simulated and authentication is mocked; a real skin-analysis model/API is on the roadmap (see below). This project is not a medical device and does not provide medical advice.

## Features

- Onboarding flow for new users
- Guided scan experience (simulated camera flow in the current prototype)
- Skin report screen summarising the analysis
- Daily routine recommendations
- Product suggestions matched to the report
- Progress tracking over time

## Tech stack

- TypeScript, pnpm workspace (monorepo)
- React + Vite front end
- Express 5 API server
- Drizzle ORM, Zod validation
- OpenAPI-based API code generation

## Project structure

- `artifacts/` — applications in the workspace
- `lib/` — shared libraries

## Getting started

Prerequisites: Node.js and pnpm.

```bash
pnpm install
pnpm run typecheck
pnpm run build
```

## Roadmap

- Replace the simulated scan with a real skin-analysis API/model
- Replace mock authentication with real accounts
- Add automated tests and CI
- Add screenshots and a live demo link
- Add a contributing guide

## Licence

MIT — see [LICENSE](LICENSE).
