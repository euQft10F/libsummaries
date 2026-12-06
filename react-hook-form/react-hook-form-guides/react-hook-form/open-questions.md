# Open questions

Not linked from the index. Items where sources disagree, features are experimental, behaviour was not verified locally, or the project owner should decide.

## Sources disagree
- **Calling `register` again.** The accessibility page implies re-registering a field replaces its rules; the `register` page and the source merge options (a rule can't be removed by passing `undefined`). This guide follows the source: merge.
- **`as const` for field-array paths.** Older answers and blog posts (not the current docs) recommend `` `items.${index}.name` as const ``; with 7.93 and TS 7.0 the template literal type-checks without it.
- **`<Form>` status.** The docs still label `<Form>` BETA although it has been in 7.x since 7.44 and gained function `action` in 7.84. Treat its API as less settled than `handleSubmit`.
- **`skipRender` in the multi-step example.** `saveDraft(values, { skipRender: true })` there is an option of the example's own store, not of RHF's `subscribe` (whose callback never re-renders). Don't look for it in RHF types.
- **`useFormContext` outside a provider.** Typed as non-null, returns `null` at runtime. Wrap in a typed hook that throws if that matters.

## Experimental or pre-1.0
- `react-hook-form@8.0.0-beta.5` (upgrading.md). The planned `setValue` change for field arrays had not shipped in beta.5.
- `@hookform/lenses` 0.10.0 (`useLens`, typed sub-form focus). API may change; not covered in examples.
- React Compiler support in v7 is partial; the results in state-and-performance.md come from `babel-plugin-react-compiler` 1.0.0 and may differ in later compiler releases.

## Verified locally (Vitest 5.1.2 + jsdom, React 19.3.1, with and without the compiler preset)
- A resolver disables both `register` rules and form-level `validate`.
- Form-level `validate` errors: a string lands at `errors.form` (`type: 'validate'`), an object result at `errors.form.<field>`.
- `handleSubmit(fn)()` resolves to `fn`'s return value.
- `errors.root.*` set by `setError` clears on the next submit, and submission still runs.
- `<Watch name>`, `<FormState>`, `<ErrorMessage>` update under the compiler.
- `useFieldArray` `rules`: `required` and `validate` set `errors.<name>.root` for an empty array; `minLength: 1` does **not** (empty values skip length rules); `minLength: 2` with one row does.
- Zod 4: `z.coerce.number()` parses `''` as `0`; an object `.refine` runs alongside failed `.min()` checks but not after a type error.
- The `InviteForm` tests in tooling-and-testing.md pass.
- Every `ts`/`tsx` block in this guide type-checks (TS 7.0.2, strict) and lints clean (ESLint 10.16, typescript-eslint 8.74 `strictTypeChecked`, react-hooks 7.1.1, with the two rule options in tooling-and-testing.md).

## Not verified
- `progressive: true` with `<Form>` before hydration (needs a real browser and SSR).
- `shouldUseNativeValidation` message display (browser UI).
- `<Activity>` [7.85] behaviour when a hidden form keeps its state.
- `DevTool` rendering (only its export and types were checked).
- React Native specifics (none are covered here).
- Performance claims beyond re-render counts (no profiling).

## Decisions for the project owner
- **ESLint rule options.** Adding `allowNumber: true` to `restrict-template-expressions` and `checksVoidReturn.attributes: false` to `no-misused-promises` is required for idiomatic RHF code under `strictTypeChecked`. Alternatives are per-line disables or `void handleSubmit(fn)(e)` wrappers.
- **Schema or built-in rules.** This guide recommends a schema (Zod) for anything beyond a few fields or anything the server re-validates; small forms can use `register` rules. Pick one per project.
- **React Compiler.** If enabled, ban `watch`, render-time `getValues`, and `useFormContext().formState` reads in review, or wait for v8.
- **v8 adoption.** Stay on 7.x until v8 is stable and `@hookform/resolvers` and UI libraries declare support.
