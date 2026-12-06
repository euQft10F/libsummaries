# Upgrading: 7.x changes, retired packages, v8 beta

Read when: a project is on an older 7.x, uses `@hookform/devtools` or `@hookform/error-message`, mentions v8, or code here does not match what the project's installed version accepts.

## Rules
- Check the installed version first (`npm ls react-hook-form`). Features tagged `[7.x]` in this guide need at least that version; on an older one, use the fallback below or ask before upgrading.
- Upgrading within 7.x is safe (semver minor; the changelog shows fixes and additions only). Upgrade `@hookform/resolvers` alongside it: resolvers 5+ require `react-hook-form ^7.55.0`.
- Do **not** move to `8.0.0-beta.*` unless asked. It is a beta; `@hookform/resolvers` and UI-library wrappers target v7.

## 7.x additions and their fallbacks
| Added | Feature | On an older 7.x |
|---|---|---|
| 7.55 | `createFormControl`, `subscribe` | `watch(callback)` in an effect |
| 7.56 | `formState.isReady`; reactive `mode`/`reValidateMode` | remount with a `key` to change mode |
| 7.60 | `reset(…, { keepFieldsRef })` | — |
| 7.61 | `useWatch({ compute })` | `useWatch`, then derive (re-renders on every change) |
| 7.63 | `getValues(undefined, { dirtyFields, touchedFields })` | filter with `formState.dirtyFields` |
| 7.65 / 7.69 | `<Watch>` (prop `name` from 7.69; `names` is deprecated) | a small child component with `useWatch` |
| 7.66 | `useWatch`/`useController` react to `name` changes | `key` the component by name |
| 7.67 / 7.81 | `useController` `exact` (default `true`), ancestor matching | — |
| 7.68 | `<FormState>` (alias `FormStateSubscribe`) | child component with `useFormState` |
| 7.72 | form-level `validate` | resolver, or `validate` on one field + `deps` |
| 7.74 | `setValues` | several `setValue` calls |
| 7.77 | `resetDefaultValues` | `reset(saved)` in an effect on `isSubmitSuccessful` |
| 7.79 / 7.80 | `useFieldArray` `disabled` (whole array / per row) | `disabled` on each input |
| 7.81 | `<FieldArray>` | `useFieldArray` |
| 7.82 | `setValue(…, { delayError })` | `useForm({ delayError })` |
| 7.84 | `handleSubmit` resolves to `onValid`'s result; `<Form action={fn}>` | return via a closure variable |
| 7.85 | React `<Activity>` support | — |
| 7.86 | `getErrors` | `getFieldState(name).error` or `formState.errors` |
| 7.87 | `trigger(…, { shouldTouch })`; `OpaqueTypes` | `setValue` with `shouldTouch` |
| 7.88 | built-in `<ErrorMessage>` | `@hookform/error-message` |
| 7.89 | optional `@types/react` peer dependency | — |
| 7.93 | built-in `DevTool` (`react-hook-form/devtools`) | `@hookform/devtools` |

Older items still worth knowing: `resetField` 7.19, `getFieldState` 7.25, `useFieldArray` `rules` 7.34, `values` and async `defaultValues`/`isLoading` 7.41, `<Form>` 7.44, `Controller` `disabled` 7.46, `useForm({ disabled })` 7.48, `errors` prop 7.49.

## Retired packages
| Package | Replace with | Notes |
|---|---|---|
| `@hookform/devtools` 4.4.0 | `import { DevTool } from 'react-hook-form/devtools'` | same `control`/`placement`/`id`/`styles` props |
| `@hookform/error-message` 2.0.1 (last release 2022) | `import { ErrorMessage } from 'react-hook-form'` | keeps `name`/`as`/`render`; drop the `errors` prop: it reads `control` (or `FormProvider`) |
| `NestedValue` type | `OpaqueTypes` [7.87] or a plain type | deprecated since 7.33, still exported in 7.93 |

When you replace one, swap the import and delete the dependency; behaviour differences are minor (the built-in `ErrorMessage` subscribes to its own field).

## `@hookform/resolvers`
- 5.x: three-generic inference (`useForm` infers input/output from the schema); Zod 4 support (also Zod 3 via `zod/v3`).
- 6.0: breaking only for the Effect resolver (Effect v4). 7.0: breaking only for the TypeBox resolver (TypeBox 1.x). Other resolvers are unchanged, so 5 -> 7 is a version bump for Zod/Yup/Valibot users.

## v8 beta (8.0.0-beta.5)
Install: `npm install react-hook-form@beta`. Changes:
| Area | v7 | v8 |
|---|---|---|
| React Compiler | partly unsupported (see state-and-performance.md) | supported: `register`, `watch`, `getValues`, `getErrors`, `getFieldState` get a **new reference on every form-state update** |
| Effects | `useEffect(() => register('x'), [register])` runs once | runs again on every update: register during render; react to values with `subscribe` |
| Primitive field arrays | rows must be objects (`{ value: string }[]`) | `string[]` works; each row is `{ value, key }` |
| Row identity | `fields[i].id`, `keyName` option | `fields[i].key`; `keyName` removed; `id`/`key` in data no longer collide |
| `<Watch>` | `names` (deprecated) or `name` | `name` only |
| `watch(callback)` | supported | removed (with `WatchObserver`): use `subscribe` |
| Types | `any` in callbacks, `TContext = any` | `unknown`: annotate `setValueAs`/`onChange`/`onBlur` params, type resolver context |
| Controller ref | RHF stores a proxy | stores the element passed to `field.ref` (affects `FieldError.ref`, `setFocus`) |
| `valueAsDate` empty | `Invalid Date` | `null` |
| `setValue` on a field array | updates rows | unchanged in beta.5 (a change is planned); use `replace` in both |

Writing v7 code that ports cleanly: use `fields[i].id` only as the React `key`; use `subscribe`, not `watch(callback)`; use `<Watch name>`; annotate callback parameters; check `valueAsDate` results with `instanceof Date && !Number.isNaN(d.getTime())`; never list `register`/`getValues` in effect dependencies you expect to run once.

## Sources
- https://github.com/react-hook-form/react-hook-form/blob/master/CHANGELOG.md
- https://react-hook-form.com/migrate-v7-to-v8 (documentation repo `src/content/migrate-v7-to-v8.mdx`)
- https://github.com/react-hook-form/resolvers/releases
- https://www.npmjs.com/package/react-hook-form?activeTab=versions (`latest` 7.93.0, `beta` 8.0.0-beta.5)
- https://www.npmjs.com/package/@hookform/devtools, https://www.npmjs.com/package/@hookform/error-message
