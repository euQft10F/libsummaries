# Components, state and effects

Read when: writing or changing components, props, refs, context, state, Effects or store subscriptions.

## React 19 idioms [19.0]
- Take `ref` as a normal prop; no `forwardRef` in new code.
- Render `<Ctx value={...}>`. `use(Ctx)` may follow an `if` or early return; `useContext` may not.
- A ref callback may return a cleanup. Use block bodies: TypeScript rejects implicit returns.
- `useRef` requires an argument: `useRef<T>(null)`, `useRef<number | undefined>(undefined)`.
- Type events with `React.SubmitEvent`, `ChangeEvent`, `InputEvent`; `FormEvent`/`FormEventHandler` are deprecated.
- Use `React.JSX`, not global `JSX`. Gone: function-component `propTypes`/`defaultProps`, string refs, `ReactDOM.render`, `findDOMNode`. `act` is imported from `react`.

```tsx
import { createContext, use, type ComponentPropsWithRef } from 'react';

const DensityContext = createContext<'compact' | 'cozy'>('cozy');
function TextField({ label, ref, ...rest }: ComponentPropsWithRef<'input'> & { label: string }) {
  const density = use(DensityContext);
  return <label className={density}>{label}<input ref={ref} {...rest} /></label>;
}

export function Form() {
  return (
    <DensityContext value="compact">
      <TextField label="Name" ref={(node) => { node?.focus(); return () => { node?.blur(); }; }} />
    </DensityContext>
  );
}
```

## State
- Do compute from props/state in render. Don't mirror or transform them with `useState` + `useEffect`.
- Do store an ID and look the object up. Don't store a copy of the selected item.
- Do reset a subtree with `key`. Don't clear fields in an Effect when a prop changes.
- Use updater functions when the next value depends on the previous; pass a function to `useState` for costly initial values.
- Last resort: a guarded `setState` during render of the *same* component, tracking the previous value.

```tsx
import { useState } from 'react';

interface Item { id: string; name: string }
function Picker({ items }: { items: readonly Item[] }) {
  const [selectedId, setSelectedId] = useState<string | null>(null);
  const selected = items.find((item) => item.id === selectedId); // derived
  return (
    <>
      {items.map((item) => (
        <button key={item.id} onClick={() => { setSelectedId(item.id); }}>{item.name}</button>
      ))}
      <output>{selected?.name ?? 'None'}</output>
    </>
  );
}

export function Panel({ accountId, items }: { accountId: string; items: readonly Item[] }) {
  return <Picker key={accountId} items={items} />; // state resets per account
}
```

## Effects
- First name the external system being synchronized. None means no Effect.
- User-caused work (POST, toast, parent `onChange`) goes in the handler; no Effects chained through state.
- Clean up every listener, timer, observer and connection. Strict Mode double-invokes Effects in development (19.3: also after Fast Refresh).
- App-once initialization: module scope in the entry point, or a module-level flag. Fetching: see async-data-and-forms.md.
- Synchronous `setState` in an Effect is a lint error. Measuring layout from a ref in `useLayoutEffect` is the accepted case.

## `useEffectEvent` [19.2]
For logic fired *by* an Effect that must see the latest values without re-running it.
- Call it only from Effects or other Effect Events of the same component/Hook. Never in render or JSX handlers; don't pass it down.
- Never list it in deps (its identity changes every render).
- Don't use it to hide a value that *should* re-run the Effect.

```tsx
import { useEffect, useEffectEvent } from 'react';

interface Connection { onConnect(fn: () => void): void; connect(): void; disconnect(): void }
type Open = (roomId: string) => Connection;

export function Room({ roomId, muted, open }: { roomId: string; muted: boolean; open: Open }) {
  const onConnected = useEffectEvent((id: string) => {
    if (!muted) console.info(`Connected to ${id}`);
  });
  useEffect(() => {
    const connection = open(roomId);
    connection.onConnect(() => { onConnected(roomId); });
    connection.connect();
    return () => { connection.disconnect(); };
  }, [roomId, open]); // changing `muted` does not reconnect
  return <h2>{roomId}</h2>;
}
```

## External stores: `useSyncExternalStore`
- Declare `subscribe` outside the component (a new function resubscribes).
- `getSnapshot` returns the same (`Object.is`) value until the store changes; no new object per call.
- Store updates can't be non-blocking Transitions; don't suspend on a store value.

```ts
import { useSyncExternalStore } from 'react';
function subscribe(onChange: () => void): () => void {
  const abort = new AbortController();
  for (const type of ['online', 'offline']) window.addEventListener(type, onChange, { signal: abort.signal });
  return () => { abort.abort(); };
}
export function useOnline(): boolean {
  return useSyncExternalStore(subscribe, () => navigator.onLine);
}
```

## Sources
- https://react.dev/blog/2024/12/05/react-19
- https://react.dev/blog/2024/04/25/react-19-upgrade-guide
- https://react.dev/learn/you-might-not-need-an-effect
- https://react.dev/reference/react/useEffectEvent
- https://react.dev/reference/react/useSyncExternalStore
- https://react.dev/reference/eslint-plugin-react-hooks/lints/set-state-in-effect
- https://github.com/react/react/blob/main/CHANGELOG.md
