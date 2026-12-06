# React 19.3 guide (client-rendered Vite + TypeScript)

Read this file, then **only** the file(s) your task needs. Versions checked 2026-12-05.

## Target versions
| Package | Version |
|---|---|
| `react`, `react-dom` | 19.3.1 |
| `@types/react` / `@types/react-dom` | 19.3.3 / 19.3.0 |
| `vite` / `@vitejs/plugin-react` | 8.x / 6.3.x |
| `babel-plugin-react-compiler` / `eslint-plugin-react-hooks` | 1.0.0 / 7.1.1 |
| TypeScript | 7.0 for `tsc`; 6.0 API for typescript-eslint (see tooling) |

Check `package.json` and `vite.config.ts` first. If the project differs, follow the project and say so; do not upgrade unasked.

## Always
1. Derive values during render. Never copy props or state into state with an Effect.
2. Keep render pure: no mutation of props/state, no `ref.current` reads or writes (lazy init excepted), no `Date.now()`/`Math.random()`.
3. Effects only synchronize with external systems: complete deps, cleanup, no lint suppression. Event logic goes in handlers.
4. Check whether React Compiler is on. If on, do not add `useMemo`/`useCallback`/`memo` by default, and do not strip existing ones.
5. React 19 idioms: `ref` is a prop (no new `forwardRef`), `<Ctx value>` (not `.Provider`), `useRef` takes an argument.
6. Async mutations are Actions (transition, form `action`) with explicit error handling.
7. Never pass `use()` a Promise created during render.
8. Strict types: no `any`. `FormEvent`, `MutableRefObject`, `ElementRef` are deprecated.
9. This app has no server: no Server Components, Server Functions, `cache`, or `react-dom/server` APIs. No canary/experimental builds or props.
10. Before finishing, run type-check, lint, tests and build.

## Task -> file
| Task | Read |
|---|---|
| Components, props, refs, context, state, Effects, external stores | [components-state-effects.md](components-state-effects.md) |
| Data loading, Suspense, errors, forms, mutations, optimistic UI | [async-data-and-forms.md](async-data-and-forms.md) |
| Animation, `ViewTransition`, Fragment refs, `Activity`, `<title>`, `browser()` | [newer-apis.md](newer-apis.md) |
| Memoization, performance, compiler directives or skips | [react-compiler.md](react-compiler.md) |
| New project, Vite/TS/ESLint config, upgrade, entry point | [tooling-setup.md](tooling-setup.md) |
| Auditing code, running or interpreting react-doctor | [react-doctor.md](react-doctor.md) |
