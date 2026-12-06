# Tooling setup

Read when: creating or upgrading a project, or editing Vite, TypeScript, ESLint or the entry point.

Don't change an existing project's toolchain unasked. The `create-vite` 9.4 `react-ts` template ships Oxlint (not ESLint) and no compiler.

## Install
```bash
npm install react@^19.3.1 react-dom@^19.3.1
npm install -D vite@^8 @vitejs/plugin-react@^6.3 @types/react@^19.3 @types/react-dom@^19.3 @types/node
npm install -D @rolldown/plugin-babel @babel/core babel-plugin-react-compiler
npm install -D typescript@npm:@typescript/typescript6@^6.0.2 @typescript/native@npm:typescript@^7.0.2
npm install -D eslint@^10 @eslint/js@^10 typescript-eslint globals eslint-plugin-react-hooks@^7.1.1 eslint-plugin-react-refresh
```
- Node `^22.18.0 || >=24.11.0` satisfies all of the above including Babel 8; check `engines` if older.
- With Babel 7 and TypeScript, also add `-D @types/babel__core`.

## TypeScript 7 with typescript-eslint [important]
TypeScript 7.0 has no programmatic API and `typescript-eslint` requires `<6.1.0`. The aliases above give `tsc` = 7.0 while tools importing `typescript` get 6.0 (also available as `tsc6`). Don't force-install with `--legacy-peer-deps`.

TS 7 defaults differ: `strict: true`, `module: esnext`, `types: []` (list what you need, e.g. `"vite/client"`). Keep `"jsx": "react-jsx"`, `"moduleResolution": "bundler"`, `"verbatimModuleSyntax": true`. Vite does not type-check: run `tsc` separately.

## Vite + React Compiler (Babel route, plugin-react 6)
```ts
// vite.config.ts
import babel from '@rolldown/plugin-babel';
import react, { reactCompilerPreset } from '@vitejs/plugin-react';
import { defineConfig } from 'vite';

export default defineConfig({
  plugins: [react(), babel({ presets: [reactCompilerPreset()] })],
});
```
- Don't write `react({ babel: { plugins: [...] } })`: that option was removed in plugin-react 6.0.
- The native alternative `react({ compiler: true })` (`oxc-transform-react`) is **experimental**; don't choose it unasked.

## ESLint
- `recommended` in 7.1.1 already includes the compiler rules; `recommended-latest` adds `void-use-memo`.
- Lint compiler rules even if the compiler is off.

```ts
// eslint.config.js
import js from '@eslint/js';
import reactHooks from 'eslint-plugin-react-hooks';
import { reactRefresh } from 'eslint-plugin-react-refresh';
import { defineConfig, globalIgnores } from 'eslint/config';
import globals from 'globals';
import tseslint from 'typescript-eslint';

export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      js.configs.recommended,
      tseslint.configs.strictTypeChecked,
      reactHooks.configs.flat.recommended,
      reactRefresh.configs.vite(),
    ],
    languageOptions: {
      globals: globals.browser,
      parserOptions: { projectService: true, tsconfigRootDir: import.meta.dirname },
    },
  },
]);
```
Oxlint projects: the `react` plugin with `"categories": { "correctness": "error" }` enables most of its React Compiler rules (not `unsupported-syntax`); keep `react/rules-of-hooks` set to `error`.

## Entry point
```tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';

declare function report(error: unknown, componentStack: string | undefined): void;
declare function App(): React.JSX.Element;

const container = document.getElementById('root');
if (!container) throw new Error('Missing #root');

createRoot(container, {
  onUncaughtError: (error, info) => { report(error, info.componentStack); },
  onCaughtError: (error, info) => { report(error, info.componentStack); },
  onRecoverableError: (error, info) => { report(error, info.componentStack); },
}).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```
Providing these handlers replaces the default logging, so make `report` log.

## Upgrading from 18
Upgrade to 18.3 first to surface deprecations, then follow the upgrade guide and its codemods (including `npx types-react-codemod@latest preset-19 ./src` for types). Codemods rewrite files: ask before running.

## Verify
```bash
npx tsc -b        # or: npx tsc --noEmit -p tsconfig.json (match the project)
npx eslint .
npx vite build
```

## Sources
- https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react/README.md
- https://react.dev/learn/react-compiler/installation
- https://github.com/react/react/blob/main/packages/eslint-plugin-react-hooks/README.md
- https://github.com/ArnaudBarre/eslint-plugin-react-refresh
- https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/
- https://github.com/typescript-eslint/typescript-eslint/issues/12518
- https://oxc.rs/blog/2026-08-18-react-compiler-support
- https://react.dev/reference/react-dom/client/createRoot
- https://react.dev/blog/2024/04/25/react-19-upgrade-guide
- https://registry.npmjs.org/
