# Async data, Suspense, Actions and forms

Read when: loading data, handling pending/error states, submitting forms or mutating data.

## `use` and Suspense [19.0]
- If the project has a data library (e.g. TanStack Query, `useSuspenseQuery`), use it; don't hand-roll a second cache.
- `use(promise)` needs the *same* Promise across renders: cache it outside render. Never `use(fetch(url))`.
- `use` works in conditions and loops, only in a component or Hook, never inside `try`/`catch`. Rejections go to an Error Boundary.
- Don't branch on a Promise's `status` to skip `use`. Suspense ignores fetches made in Effects or handlers.
- Check `response.ok` (`fetch` resolves on 4xx/5xx). Update inside `startTransition` to keep revealed content.

```tsx
import { Component, Suspense, use, type ReactNode } from 'react';
interface User { name: string }
declare function parseUser(json: unknown): User; // validate, don't cast
const cache = new Map<string, Promise<User>>(); // evict on explicit retry/mutation
function getUser(id: string): Promise<User> {
  let promise = cache.get(id);
  if (!promise) {
    promise = fetch(`/api/users/${encodeURIComponent(id)}`).then(async (res) => {
      if (!res.ok) throw new Error(`HTTP ${String(res.status)}`);
      return parseUser(await res.json());
    });
    cache.set(id, promise);
  }
  return promise;
}
// or use the project's existing boundary
class ErrorBoundary extends Component<{ children: ReactNode }, { failed: boolean }> {
  override state = { failed: false };
  static getDerivedStateFromError() { return { failed: true }; }
  override render() { return this.state.failed ? <p role="alert">Load failed.</p> : this.props.children; }
}
function UserName({ id }: { id: string }) { return <p>{use(getUser(id)).name}</p>; }

export function UserCard({ id }: { id: string }) {
  return <ErrorBoundary key={id}><Suspense fallback={<p>Loading…</p>}><UserName id={id} /></Suspense></ErrorBoundary>;
}
```

## Actions and Transitions [19.0]
- An Action is a (possibly async) function run in a transition. `useTransition` gives `isPending`.
- After **each** `await`, wrap further state updates in another `startTransition`. `setTimeout` updates also escape.
- Don't update a controlled input's own state in a transition.
- Concurrent async Actions can finish out of order: use `useActionState`/form actions (queued), or sequence them.
- Errors from a `useTransition` Action reach Error Boundaries; errors from the standalone `startTransition` don't.

## `useActionState` and form `action` [19.0]
- `const [state, dispatch, isPending] = useActionState(reducerAction, initialState)`; `reducerAction(previous, payload)`.
- Pass `dispatch` to `action`/`formAction`, or call it inside `startTransition`.
- Return expected errors as state. A throw cancels queued calls and hits the Error Boundary.
- A plain `action` function receives `FormData` and returns `void | Promise<void>`. Skip `permalink` (server only).
- A function `action` resets uncontrolled fields on success, **including when you return a validation error**: feed the submitted value back via `defaultValue`.
- `useFormStatus` (`react-dom`) sees only a parent `<form>`: call it in a child component.

```tsx
import { useActionState } from 'react';
import { useFormStatus } from 'react-dom';
declare function saveName(name: string): Promise<void>;
interface FormState { error: string | null; draft: string }
async function submit(_previous: FormState, data: FormData): Promise<FormState> {
  const name = data.get('name');
  if (typeof name !== 'string' || !name.trim()) return { error: 'Name is required', draft: '' };
  try {
    await saveName(name);
    return { error: null, draft: '' };
  } catch {
    return { error: 'Save failed', draft: name };
  }
}
function SaveButton() {
  return <button type="submit" disabled={useFormStatus().pending}>Save</button>;
}

export function NameForm() {
  const [state, formAction] = useActionState(submit, { error: null, draft: '' });
  return (
    <form action={formAction}>
      <input name="name" aria-label="Name" defaultValue={state.draft} />
      <SaveButton />
      {state.error && <p role="alert">{state.error}</p>}
    </form>
  );
}
```

## `useOptimistic` [19.0]
- Call the setter only inside an Action. Reducers and updaters must be pure.
- The optimistic value lasts while the Action is pending, then the real value renders: update the source of truth on success.
- Use a reducer or updater if the base value can change mid-flight.

```tsx
import { useOptimistic, useTransition } from 'react';
// `save` handles its own errors and updates `liked` in the parent on success
export function Like({ liked, save }: { liked: boolean; save: (next: boolean) => Promise<void> }) {
  const [optimistic, setOptimistic] = useOptimistic(liked);
  const [isPending, startTransition] = useTransition();
  const toggle = () => { startTransition(async () => { setOptimistic(!liked); await save(!liked); }); };
  return <button onClick={toggle} disabled={isPending} aria-pressed={optimistic}>Like</button>;
}
```

## `useDeferredValue`
- Lags an expensive subtree behind input. Pass primitives or objects created outside render.
- It does not debounce or cancel requests. Without the compiler, `memo` the slow child.

## Sources
- https://react.dev/reference/react/use
- https://react.dev/reference/react/Suspense
- https://react.dev/reference/react/useTransition
- https://react.dev/reference/react/useActionState
- https://react.dev/reference/react/useOptimistic
- https://react.dev/reference/react/useDeferredValue
- https://react.dev/reference/react-dom/components/form
- https://react.dev/reference/react-dom/hooks/useFormStatus
- https://github.com/TanStack/query/blob/main/docs/framework/react/guides/suspense.md
