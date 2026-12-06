# Reading values and state, re-renders, React Compiler

Read when: showing a live value or form state, conditional fields, autosave, sharing a form across components (`FormProvider`), performance work, or any form in a project with React Compiler on.

## How RHF renders
Registered inputs write to RHF's store, not React state, so typing re-renders nothing by default. A component re-renders only for what it **subscribes** to. Put each subscription in the component that displays it.

| API | Re-renders | Use for |
|---|---|---|
| `useWatch({ control, name })` | only the calling component | showing a value; conditional fields |
| `useWatch({ name, compute })` [7.61] | only when the computed result changes (deep compare) | totals, flags (`age >= 18`) |
| `<Watch name render>` [7.65] | only the `render` output | inline, conditional or in a list (hooks can't be) |
| `useFormState({ control, name? })` | only the calling component, for keys it reads | errors, `isDirty`, `isSubmitting` in a leaf |
| `<FormState render>` [7.68] | only the `render` output | inline submit button state |
| `formState` from `useForm` | the whole form component, for keys it reads | small forms |
| `watch()` / `watch('a')` | the whole form component | small forms only |
| `subscribe({ name?, formState, callback, exact? })` [7.55] | nothing | side effects: autosave, analytics, external stores |
| `getValues()` / `getErrors()` [7.86] / `getFieldState(name)` | nothing, never subscribes | event handlers and effects |

- Watch the narrowest path (`items.0.price`, not `items`). `useWatch()` with no `name` watches everything.
- `exact` (default `false` for `useWatch`/`useFormState`/`subscribe`): `false` matches parents and children by prefix; `true` matches the path itself and its ancestors being set [7.81].
- `useWatch` returns the default before the field registers: provide `defaultValues` (or `defaultValue`). A `setValue` that runs **before** a `useWatch` subscription in the same render is missed.
- `useWatch` and `watch` results are for rendering, not effect dependencies. React to changes with `subscribe`.
- `getValues` returns raw input values (not resolver output) and shared objects: don't mutate them. `getValues(undefined, { dirtyFields: true })` [7.63] returns only dirty fields.
- `getFieldState(name, formState?)`: pass a `formState` (e.g. from `useFormState({ name })`) unless this component already reads `dirtyFields`/`touchedFields`/`errors`.
- `formState.isReady` [7.56] becomes `true` once subscriptions are set up; children that call `setValue` in their own mount effect should wait for it.

## `formState` is a Proxy
- Only keys read **during render** subscribe. Destructure at the top: `const { isDirty, isValid } = formState;` then `disabled={!isDirty || !isValid}`. Writing `!formState.isDirty || !formState.isValid` may never read `isValid`.
- A key read only in a handler or effect is never subscribed (stale). In `useEffect`, depend on the whole `formState` object, not `formState.errors`.
- `isValid`: with the default `mode: 'onSubmit'` and no resolver it may be `false` while `errors` is empty, until validation first runs. `setError` forces it `false` until the next validation.
- `isDirty` compares current values with `defaultValues` (deep). Fields without a default stay dirty after being cleared. `dirtyFields` marks changed leaves; adding/removing array rows can change `isDirty` without any leaf in `dirtyFields`.
- `isSubmitting` stays `true` until the `onSubmit` promise settles.
- Other keys: `isLoading` (async `defaultValues`), `isSubmitted`, `isSubmitSuccessful`, `submitCount`, `touchedFields`, `validatingFields`, `isValidating`, `defaultValues`, `disabled`, `errors`.

## React Compiler
Verified with `babel-plugin-react-compiler` 1.0.0 and RHF 7.93.0:
| Pattern in a compiled component | Result |
|---|---|
| `useWatch`, `<Watch>`, `useFormState`, `<FormState>`, `<ErrorMessage>` | updates |
| `const { formState: { errors } } = useForm()` | updates |
| `getFieldState(name, formStateFromUseFormState)` | updates |
| `useForm().watch('x')` in render | updates, because the compiler **skips the whole component** (known-incompatible library; `react-hooks/incompatible-library` warns) |
| `getValues('x')` in render | **stale** |
| `getFieldState(name)` without `formState` | **stale** |
| `useFormContext().watch('x')` in render | **stale** |
| `useFormContext().formState.errors` | **stale** |

- In compiled code: values via `useWatch`/`<Watch>`; state via `useFormState`/`<FormState>`/`<ErrorMessage>`; `getValues` only in handlers. Remove `watch` in render rather than leaving the component uncompiled.
- If a component must keep an incompatible pattern, add `'use no memo';` as its first statement and say why.
- Don't add `useMemo`/`useCallback` around RHF methods; they are stable for the life of the form (v7).

## `FormProvider` and `useFormContext`
- `<FormProvider {...methods}>` (spread the **whole** `useForm` return). `useFormContext<FormValues>()` returns it (`null` outside a provider, though typed non-null). The generic is an unchecked assertion: wrap it in a typed hook per form.
- `useController`, `useWatch`, `useFormState`, `useFieldArray`, `<ErrorMessage>`, `DevTool` read `control` from the provider when `control` is omitted.
- The host component's re-render re-renders every `useFormContext` consumer, even inside `memo`. Keep the host free of `formState`/`watch` reads; subscribe in leaves. Leaves should take `register`/`control` from context and read state with `useFormState`.
- Don't nest providers (inner consumers only see the inner form). Two forms on a page: sibling providers; a dialog form inside a page form goes in a portal outside the outer `<form>`.
- A field rendered under a different `useForm` call than the one submitting is missing from the submit data: call `useForm` once per form.

## Example: isolated subscriptions
```tsx
import { useEffect } from 'react';
import { FormProvider, FormState, useForm, useFormContext, useFormState, useWatch } from 'react-hook-form';

interface NoteValues { title: string; body: string }
declare function saveDraft(values: NoteValues): void;

function useNoteForm() {
  return useFormContext<NoteValues>();
}

function BodyCounter() {
  const length = useWatch<NoteValues, 'body', NoteValues, number>({ name: 'body', compute: (body) => body.length });
  return <p>{length}/500</p>;
}

function TitleError() {
  const { errors } = useFormState<NoteValues>({ name: 'title' });
  return errors.title ? <p role="alert">{errors.title.message}</p> : null;
}

function Fields() {
  const { register } = useNoteForm();
  return (
    <>
      <input aria-label="Title" {...register('title', { required: 'Add a title' })} />
      <TitleError />
      <textarea aria-label="Body" {...register('body', { maxLength: { value: 500, message: 'Too long' } })} />
      <BodyCounter />
    </>
  );
}

export function NoteForm({ onSave }: { onSave: (v: NoteValues) => Promise<void> }) {
  const methods = useForm<NoteValues>({ defaultValues: { title: '', body: '' } });
  const { subscribe, handleSubmit, control } = methods;

  useEffect(() => {
    let timer: ReturnType<typeof setTimeout> | undefined;
    const unsubscribe = subscribe({
      formState: { values: true },
      callback: ({ values }) => {
        clearTimeout(timer);
        timer = setTimeout(() => { saveDraft(values); }, 500);
      },
    });
    return () => { unsubscribe(); clearTimeout(timer); };
  }, [subscribe]);

  return (
    <FormProvider {...methods}>
      <form onSubmit={handleSubmit(onSave)}>
        <Fields />
        <FormState control={control} render={({ isDirty, isSubmitting }) => (
          <button type="submit" disabled={!isDirty || isSubmitting}>Save</button>
        )} />
      </form>
    </FormProvider>
  );
}
```
`NoteForm` and `Fields` render once; typing in the body re-renders only `BodyCounter`; the title error re-renders only `TitleError`; drafts save without renders.

## `createFormControl` [7.55]
`createFormControl(useFormProps)` creates a form outside React and returns `formControl`, `control`, `subscribe` and all `useForm` methods. Connect it with `useForm({ formControl })`; don't also use `FormProvider`. Create it **once per form instance** (`useState(() => createFormControl({...}))`): a module-level control is shared by every component and, under SSR, every request. Useful for toolbars outside the form tree and for tests.

## Measuring
Measure with the React DevTools Profiler (or a temporary `console.count`) before optimizing. `DevTool` subscribes to everything: remove it before measuring.

## Sources
- https://react-hook-form.com/faqs (watch vs useWatch vs subscribe vs getValues; React Compiler)
- https://react-hook-form.com/advanced-usage/isolating-subscriptions
- https://react-hook-form.com/advanced-usage/formprovider-performance
- https://react-hook-form.com/docs/usewatch
- https://react-hook-form.com/docs/useformstate
- https://react-hook-form.com/docs/useform/formstate
- https://react-hook-form.com/docs/useform/subscribe
- https://react-hook-form.com/docs/useform/getfieldstate
- https://react-hook-form.com/docs/createFormControl
- `babel-plugin-react-compiler@1.0.0` `DefaultModuleTypeProvider` (react-hook-form entry)
- Local test: vitest 5.1.2 + jsdom, React 19.3.1, with and without the compiler preset
