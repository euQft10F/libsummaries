# Loading data, submitting, server errors

Read when: editing saved data, filling a form from an API, submitting, mapping server errors, resetting after save, updating values programmatically, or using Server Actions / `useActionState` / RHF's `<Form>`.

## Loading saved data
| Approach | Follows later data changes | Use when |
|---|---|---|
| Fetch in the parent, render `<EditForm key={id} defaultValues={data} />` once loaded | no | default choice; the parent owns loading/error UI (or your data library's Suspense) |
| `useForm({ values: data })` | yes: every deep change **resets** the form | data that refetches; add `resetOptions: { keepDirtyValues: true }` to keep edits |
| `defaultValues: async () => …` | no, runs once on mount | simple one-off load; `formState.isLoading` while pending |
| `reset(data)` in an effect | when your effect runs | full control over timing and kept state |
- Never fill a form with `setValue` calls: the defaults don't change, so `isDirty` and `reset()` misbehave.
- `values` doesn't need memoizing (deep compare); don't feed it a new object built from `Date.now()` etc.
- Async `defaultValues` that rejects leaves `isLoading` `true` forever: catch inside and return fallbacks.
- Give the edit form a `key` per record so switching records remounts it.
- Keep server-only fields (`id`, timestamps) out of form values; every key in `defaultValues` is submitted.

## `handleSubmit(onValid, onInvalid?)`
- Returns an event handler `(e?) => Promise<Result | undefined>`: pass it directly, `onSubmit={handleSubmit(fn)}`. `onSubmit={() => handleSubmit(fn)}` never runs it (the page reloads).
- `onValid(data, event)`: `data` is the resolver **output** (transformed), minus disabled fields. The returned promise resolves to `onValid`'s return value [7.84].
- `onInvalid(errors, event)`: analytics, or switch to the wizard step/tab holding the first error.
- `isSubmitting` stays `true` while `onValid`'s promise is pending: `await` your request. It does **not** block a second submit: disable the button with `isSubmitting`.
- If `onValid` throws, `handleSubmit` rethrows, `isSubmitSuccessful` is `false`, and nothing reaches `errors`. Catch and call `setError`.
- Submit from outside the form: `<button type="submit" form="form-id">` or `onClick={handleSubmit(fn)}`. Nested form in a portal: `e.stopPropagation()` before calling `handleSubmit(fn)(e)`.

## Server errors
| Server says | Do |
|---|---|
| field invalid (`email taken`) | `setError('email', { type: 'server', message }, { shouldFocus: true })` |
| request failed / not tied to a field | `setError('root.server', { type: String(status), message })` |
| network failure | `setError('root.server', { type: 'network', message: 'Check your connection…' })` |
- Field server errors clear when that field validates again (user edits it). `root.*` errors clear on the next submit. Neither blocks resubmitting.
- Map only known field names (type-check the keys); show a root error for anything else. Never show raw server messages or stack traces.
- Check `response.ok`: `fetch` resolves on 4xx/5xx.

## After a successful save
- Don't `reset` inside `onValid`: `handleSubmit` updates `isSubmitted`/`isSubmitSuccessful`/`submitCount` after your handler returns, and skips that update if `reset` ran meanwhile. Reset in an effect on `isSubmitSuccessful`, or call `resetDefaultValues` (safe inside `onValid`).
- `reset(saved)`: values and defaults become `saved`, clears errors/touched/dirty/submit state.
- `resetDefaultValues(saved, { keepDirty?, keepIsValid? })` [7.77]: moves only the dirty baseline; inputs, errors, touched and submit state stay. Best for autosave, and keeps edits typed while the request was in flight. Pass what the server actually saved.

```tsx
import { useForm } from 'react-hook-form';

interface Profile { name: string; email: string }
type SaveResult =
  | { ok: true; profile: Profile }
  | { ok: false; fieldErrors: Partial<Record<keyof Profile, string>>; message?: string };
declare function saveProfile(p: Profile): Promise<SaveResult>;

const fieldNames = ['name', 'email'] as const satisfies readonly (keyof Profile)[];

export function EditProfile({ profile }: { profile: Profile }) {
  const {
    register, handleSubmit, reset, resetDefaultValues, setError,
    formState: { errors, isDirty, isSubmitting },
  } = useForm<Profile>({ defaultValues: profile });

  const onSubmit = async (values: Profile) => {
    try {
      const result = await saveProfile(values);
      if (result.ok) {
        resetDefaultValues(result.profile); // saved data is the new baseline; edits typed meanwhile stay dirty
        return;
      }
      let focused = false;
      for (const name of fieldNames) {
        const message = result.fieldErrors[name];
        if (message) {
          setError(name, { type: 'server', message }, { shouldFocus: !focused });
          focused = true;
        }
      }
      if (!focused) setError('root.server', { type: 'server', message: result.message ?? 'Could not save.' });
    } catch {
      setError('root.server', { type: 'network', message: 'Check your connection and try again.' });
    }
  };

  return (
    <form noValidate onSubmit={handleSubmit(onSubmit)}>
      <input aria-label="Name" {...register('name', { required: 'Enter your name' })} />
      {errors.name && <p role="alert">{errors.name.message}</p>}
      <input aria-label="Email" type="email" {...register('email', { required: 'Enter your email' })} />
      {errors.email && <p role="alert">{errors.email.message}</p>}
      {errors.root?.server && <p role="alert">{errors.root.server.message}</p>}
      <button type="submit" disabled={!isDirty || isSubmitting}>Save</button>
      <button type="button" disabled={!isDirty} onClick={() => { reset(); }}>Discard</button>
    </form>
  );
}
```
- `isSubmitSuccessful` is `isEmptyObject(errors) && !threw`, so a handled server error (`setError`) correctly leaves it `false`.
- To also show server-normalized values (trimmed text etc.), call `reset(savedProfile)` from an effect when `isSubmitSuccessful` turns `true`, not inside `onSubmit`.

## `reset`, `resetField`, `setValue`, `setValues`
- `reset(values?, options?)`: `values` may be an object or `(current) => next`. Provide the full shape. Without `values` it returns to the **last** defaults. Keep options: `keepErrors`, `keepDirty`, `keepDirtyValues` (update only untouched fields; subscribe to `dirtyFields`), `keepValues`, `keepDefaultValues`, `keepIsSubmitted`, `keepIsSubmitSuccessful`, `keepTouched`, `keepIsValidating`, `keepIsValid`, `keepSubmitCount`, `keepFieldsRef` [7.60] (no input remount).
- Don't `setFocus` right after `reset`; focus in an effect after the commit.
- `resetField(name, { keepError, keepDirty, keepTouched, defaultValue })`: per-field undo; `defaultValue` also becomes the new default.
- `setValue(name, value, { shouldValidate, shouldDirty, shouldTouch, delayError [7.82] })`: by default it **only** sets the value (no validation, dirty or touched). For values from a custom widget pass all three `should*` flags. Target leaves (`'address.city'`), not parent objects. Value can't be `undefined`. Not during render.
- `setValues(valuesOrUpdater, options)` [7.74]: many fields, one render. Top-level keys merge **shallowly**: `setValues({ address: { city } })` drops `address.street`; use the updater and spread.

## React 19 Actions and Server Actions
Pick one request owner per form.
- **Client validation + Server Action + returned state** (needs JS): `handleSubmit` validates, then dispatch inside `startTransition`; map result errors with the `errors` option (memoized) or `setError`.
- **Progressive enhancement** (works before hydration): RHF's `<Form>` with `progressive: true`, or a native `<form action>` reading `FormData` on the server.
- The action re-validates (same schema), authenticates and authorizes; it returns expected failures as data instead of throwing.

```tsx
'use client';
import { zodResolver } from '@hookform/resolvers/zod';
import { startTransition, useActionState, useMemo } from 'react';
import { useForm, type FieldErrors } from 'react-hook-form';
import * as z from 'zod';

export const signupSchema = z.object({ email: z.email('Enter a valid email'), name: z.string().min(1, 'Enter your name') });
export type Signup = z.infer<typeof signupSchema>;
export type SignupState = { status: 'idle' | 'success' } | { status: 'error'; fieldErrors: Partial<Record<keyof Signup, string>>; message?: string };
declare function signupAction(prev: SignupState, input: Signup): Promise<SignupState>; // 'use server' file

export function SignupForm() {
  const [state, dispatch, isPending] = useActionState(signupAction, { status: 'idle' });
  const serverErrors = useMemo<FieldErrors<Signup> | undefined>(() => {
    if (state.status !== 'error') return undefined;
    const out: FieldErrors<Signup> = {};
    for (const [name, message] of Object.entries(state.fieldErrors)) out[name as keyof Signup] = { type: 'server', message };
    return out;
  }, [state]);

  const { register, handleSubmit, formState: { errors } } = useForm({
    resolver: zodResolver(signupSchema),
    defaultValues: { email: '', name: '' },
    errors: serverErrors,
  });

  return (
    <form noValidate onSubmit={handleSubmit((values) => { startTransition(() => { dispatch(values); }); })}>
      <input aria-label="Email" type="email" {...register('email')} />
      {errors.email && <p role="alert">{errors.email.message}</p>}
      <input aria-label="Name" {...register('name')} />
      {errors.name && <p role="alert">{errors.name.message}</p>}
      {state.status === 'error' && state.message && <p role="alert">{state.message}</p>}
      {state.status === 'success' && <p role="status">Account created.</p>}
      <button type="submit" disabled={isPending}>Sign up</button>
    </form>
  );
}
```
- `isSubmitting` is `false` here as soon as `dispatch` is called; use `isPending` from `useActionState`.
- The action receives the plain validated object, not `FormData`.

## RHF `<Form>` component [7.44, BETA]
`<Form control={control} action={urlOrFn} method encType headers validateStatus onSubmit onSuccess onError render>` renders a native `<form>`, validates like `handleSubmit`, then:
1. `onSubmit({ data, event, method, formData, formDataJson })` (awaited);
2. URL `action`: `fetch(action, { method, headers, body })` (`post` default; `put`, `delete`; no `GET`), `validateStatus` (default 2xx) -> `onSuccess({ response })` or `onError({ response })`. Function `action` [7.84] is called with `FormData`; a throw calls `onError({ error })`;
3. failures set `errors.root.server` (`type` is the status string, `''` for a throw) and `isSubmitSuccessful = false`; `isSubmitting` covers the whole flow.
- Body: default `FormData` (nested keys as `a.b`, `items.0.x`); `encType="application/json"` sends `formDataJson`; also `application/x-www-form-urlencoded`, `text/plain`. For files leave `encType`/`Content-Type` unset.
- `action` **and** a request in `onSubmit` sends two requests. Validation failures never call `onError`.
- `noValidate` is added only after mount, so with `progressive: true` the browser validates before hydration.
- Not the same as shadcn/ui's `Form` (a `FormProvider` wrapper).

## Sources
- https://react-hook-form.com/docs/useform/handlesubmit
- https://react-hook-form.com/docs/useform/reset
- https://react-hook-form.com/docs/useform/resetdefaultvalues
- https://react-hook-form.com/docs/useform/setvalue
- https://react-hook-form.com/docs/useform/setvalues
- https://react-hook-form.com/docs/useform/form
- https://react-hook-form.com/advanced-usage/editing-saved-data
- https://react-hook-form.com/advanced-usage/server-errors
- https://react-hook-form.com/advanced-usage/server-actions
- https://react-hook-form.com/integrations/react-19
- https://react-hook-form.com/integrations/nextjs
- https://react.dev/reference/react/useActionState
