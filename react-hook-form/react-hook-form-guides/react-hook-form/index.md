# React Hook Form 7.93 guide (React 19 + TypeScript)

Read this file, then **only** the file(s) your task needs. Versions checked 2026-12-06.

## Target versions
| Package | Version |
|---|---|
| `react-hook-form` | 7.93.0 (`latest`; 8.0.0-beta.5 is on `beta`) |
| `@hookform/resolvers` | 7.0.12 (needs `react-hook-form` >= 7.55) |
| `zod` | 4.6.7 (resolver accepts `^3.25 \|\| ^4`) |
| `react` / `@types/react` | 19.3.1 / 19.3.3 (RHF peer: `^16.8 \|\| ^17 \|\| ^18 \|\| ^19`) |
| TypeScript | 7.0.2 (RHF itself is tested against 6.x) |

Check `package.json` first. If the project pins an older 7.x, follow it and say so; many APIs here carry a `[7.xx]` tag with the version that added them. Do not upgrade unasked, and never move to the v8 beta unasked.

## Always
1. Give **every** field a default in `useForm({ defaultValues })` (`''`, `0`, `null`, `[]`), never `undefined`. Dirty state, `reset` and controlled inputs depend on it.
2. Type the form once: `useForm<FormValues>()`, or let a resolver infer it. With a transforming schema, use all three generics `<Input, Context, Output>`.
3. Native `input`/`select`/`textarea` -> `register`. Components that only take `value`/`onChange` -> `Controller`/`useController`. Never both for one name.
4. One validation source per form: a `resolver` **or** `register`/`rules` rules. With a resolver, `register` rules and `useForm({ validate })` do not run.
5. Render values with `useWatch`/`<Watch>`, state with `useFormState`/`<FormState>`, in the leaf that shows them. `getValues`/`getErrors` are for handlers and effects only.
6. React Compiler on: never render from `getValues()`, `getFieldState(name)` without a `formState` argument, `useFormContext().watch()` or `useFormContext().formState` (they go stale). Use the hooks in rule 5.
7. `formState` is a Proxy: destructure what you render at the top of render, not conditionally or in callbacks.
8. `await` the work in `onSubmit` (keeps `isSubmitting` true), catch failures, `setError('root.server', …)`. Re-validate on the server.
9. Field arrays: `key={field.id}`, complete row objects on `append`/`insert`/`update`, no `shouldUnregister`.
10. Names are dot paths (`items.0.name`), never brackets. Don't name fields `ref`, `_f`, `root`, `form`, `type`, `types` or `message`.
11. Load saved data with `values`, `reset(data)` or by rendering the form after the data arrives, not with `setValue`.
12. Effect dependencies list destructured methods (`[reset]`), never the whole `useForm()` return.
13. Before finishing, run type-check, lint and tests.

## Task -> file
| Task | Read |
|---|---|
| New form, `useForm` options, `register`, built-in rules, modes, error display, accessibility | [forms-and-validation.md](forms-and-validation.md) |
| Zod/Yup/Valibot/Standard Schema resolvers, input vs output types, custom resolver | [schema-validation.md](schema-validation.md) |
| UI-library inputs, `Controller`, `useController`, reusable typed inputs, refs and focus | [controlled-inputs.md](controlled-inputs.md) |
| Dynamic rows, `useFieldArray`, `<FieldArray>`, nested arrays | [field-arrays.md](field-arrays.md) |
| `watch`/`useWatch`/`subscribe`/`getValues`, `formState`, `FormProvider`, re-renders, React Compiler, `createFormControl` | [state-and-performance.md](state-and-performance.md) |
| Loading/editing saved data, submitting, server errors, `reset`/`setValue`/`setValues`, Server Actions, `<Form>` | [loading-and-submitting.md](loading-and-submitting.md) |
| Install, TypeScript/ESLint setup, `DevTool`, testing | [tooling-and-testing.md](tooling-and-testing.md) |
| Upgrading within 7.x, deprecated packages, v8 beta | [upgrading.md](upgrading.md) |
