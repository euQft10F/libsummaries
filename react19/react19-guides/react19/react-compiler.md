# React Compiler (1.0)

Read when: deciding about memoization, fixing a performance problem, or a component misbehaves or is skipped.

First check `vite.config.ts` for `reactCompilerPreset` or `react({ compiler })`. It is **not** on by default (nor in the Vite template). Setup: tooling-setup.md.

## What it changes
- At build time, memoizes values, callbacks and JSX inside components and Hooks, including inline arrows.
- Applies the equivalent of `memo` to components, so unrelated parent updates skip children.
- Default `compilationMode: 'infer'`: compiles `"use memo"` functions, plus PascalCase or `use*` functions that create JSX or call Hooks.

## What it does not change
- Plain utility functions are not memoized.
- Caches are not shared between components or Hooks: the same costly call in two places runs twice.
- It does not make impure code correct. Rules of React still apply.
- It does not replace good structure: derive in render, keep state local, no needless Effects.
- Code it cannot safely compile is skipped silently by default; the build still passes.

## Rules
- Do: write plain code. Don't: wrap new values in `useMemo`/`useCallback`/`memo` by reflex.
- Do: keep manual memoization where you need exact control, typically a value used as an Effect dependency.
- Do: leave existing memoization alone unless asked; removing it can change compiled output, so test.
- Don't: rely on memoization for correctness (Effects that only work if a reference is stable, reference-equality caching).
- Profile before adding manual memoization or a module-level cache.
- Compiler off: add memoization only for measured problems.

```tsx
import { useState } from 'react';

interface Row { id: string; label: string }

export function Search({ rows, onPick }: { rows: readonly Row[]; onPick: (id: string) => void }) {
  const [query, setQuery] = useState('');
  const matches = rows.filter((row) => row.label.includes(query)); // no useMemo
  return (
    <>
      <input aria-label="Search" value={query} onChange={(e) => { setQuery(e.target.value); }} />
      {matches.map((row) => (
        <button key={row.id} onClick={() => { onPick(row.id); }}>{row.label}</button>
      ))}
    </>
  );
}
```

## Skips and lint
Fix these `react-hooks/*` reports instead of suppressing them; the compiler skips the offending component or Hook:
- `refs`, `purity`, `immutability`, `globals`: render must be pure.
- `static-components`: no component definitions inside components.
- `set-state-in-render`, `set-state-in-effect`: derive or move to a handler.
- `preserve-manual-memoization`: fix the deps of existing `useMemo`/`useCallback`.
- `incompatible-library`: e.g. react-hook-form `watch()` (use `useWatch`), TanStack Table `useReactTable`.

MobX `observer` is also incompatible and the linter does not detect it.

## Directives
- First statement in the function (or file); ordinary quotes, not backticks.
- `"use memo"`: opt in. Needed in `annotation` mode; rarely otherwise (fix the naming instead).
- `"use no memo"`: temporary opt-out that beats every mode. Always add the reason.

```tsx
export function LegacyChart({ points }: { points: readonly number[] }) {
  'use no memo'; // TODO(#123): mutates chart instance during render
  return <svg aria-label={`${String(points.length)} points`} />;
}
```

## Verify and debug
- React DevTools shows a "Memo ✨" badge; build output imports `react/compiler-runtime`.
- Suspected miscompile: add `"use no memo"`. If the bug disappears, look for a Rules of React violation the linter missed.
- To list skipped functions, pass a `logger` temporarily:

```ts
import { reactCompilerPreset } from '@vitejs/plugin-react';

export const compilerPreset = reactCompilerPreset({
  logger: {
    logEvent(filename, event) {
      if (event.kind === 'CompileError') console.warn('Compiler skipped', filename);
    },
  },
});
```

## Options worth knowing
- `compilationMode`: `'infer'` (default), `'annotation'` (gradual adoption), `'all'` (not recommended), `'syntax'` (Flow only).
- `panicThreshold`: keep the default `'none'` (skip, don't fail the build).
- `target`: only for React 17/18 (with `react-compiler-runtime`). Not needed here.

## Sources
- https://react.dev/learn/react-compiler/introduction
- https://react.dev/learn/react-compiler/installation
- https://react.dev/learn/react-compiler/debugging
- https://react.dev/reference/react-compiler/configuration
- https://react.dev/reference/react-compiler/compilationMode
- https://react.dev/reference/react-compiler/directives/use-no-memo
- https://react.dev/reference/eslint-plugin-react-hooks
- https://react.dev/reference/react/memo
