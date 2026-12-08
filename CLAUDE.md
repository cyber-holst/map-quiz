# CLAUDE.md

## Project

An interactive web map app that quizzes users on the geography of Sweden, including counties (län), provinces (landskap), cities, lakes and islands.

## Tech stack

* React
* TypeScript
* Vite
* Vitest + React Testing Library for tests.
* Biome for linting and formatting.

## Code conventions

* Format and lint with biome (recommended config).
* TypeScript `strict: true`. No `any`: use `unknown` and narrow it.
* Function components and hooks only. No class components.
* Explicit `interface`/`type` for all component props and exported functions.
* Naming: `camelCase` for functions and variables, `PascalCase` for components, types and interfaces, and `UPPER_SNAKE_CASE` for constants.
* One component per file. The file name matches the component (`QuizPanel.tsx`).
* Code, identifiers, comments and commit messages are in English. User-facing text is in Swedish, with å, ä and ö spelled correctly.

## Architecture

* Data, logic and presentation are kept separate. Geographic data lives in `src/data/`, quiz logic in `src/quiz/` and UI in `src/components/`.
* Quiz logic in `src/quiz/` is pure TypeScript and must never import React or touch the DOM.
* Functions and components do one thing. If a function needs a comment to explain what it does, split it.
* Quizzes are data-driven: new regions or question types are added through data and config, not new components.
* Game state is modeled as a discriminated union (`idle | asking | answered | finished`) and managed with `useReducer`. No global mutable state.
* Randomness is injected (a seedable RNG) so that tests are deterministic.

## Rules

* Do not add or swap dependencies without asking.
* Do not change the tech stack (framework, bundler, test runner, styling approach) without approval.
* Do not use `any`, `@ts-ignore` or `biome-ignore` to silence errors.
* Do not invent geographic data. Borders and facts must come from a licensed source (e.g. Lantmäteriet, SCB, Natural Earth). Record the source and license in `src/data/README.md`.
* Never commit directly to main. Work in feature branches.
* Do not skip or weaken tests to get a green build.
* Tests are written alongside implementation, not after. Test files sit next to the code (`*.test.ts(x)`).

## Project structure

```
/
├── CLAUDE.md
├── index.html
├── src/
│   ├── main.tsx            # Entry point
│   ├── App.tsx             # Root component
│   ├── components/         # React components (Map, QuizPanel, Scoreboard, ...)
│   ├── quiz/               # Pure quiz logic: questions, answer checking, scoring, reducer
│   ├── data/               # GeoJSON and region metadata (+ README with sources/licenses)
│   └── types/              # Shared TypeScript types
├── package.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

## Setup

```bash
npm install
```

## Run

```bash
npm run dev
```

## Verify

```bash
npm test
npm run typecheck
npm run lint
```
