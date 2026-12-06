# Forms, `register` and built-in validation

Read when: creating a form, choosing `useForm` options, registering native inputs, writing validation rules, or showing errors.

## `useForm` options
| Option | Default | Notes |
|---|---|---|
| `defaultValues` | `{}` | Object or `async () => values`. Read **once** (cached); change later with `reset`. Included in submit data. Avoid class instances (Moment, Luxon) unless registered as opaque types (see schema-validation.md). |
| `values` | | Reactive: deep-compared, and a change **resets the form** (user edits lost unless `resetOptions: { keepDirtyValues: true }`). See loading-and-submitting.md. |
| `mode` | `'onSubmit'` | `onSubmit`, `onBlur`, `onChange` (re-renders a lot), `onTouched` (first blur, then every change), `all`. Reactive [7.56]. |
| `reValidateMode` | `'onChange'` | After a submit: `onChange`, `onBlur`, `onSubmit`. |
| `criteriaMode` | `'firstError'` | `'all'` collects every failed rule in `errors.x.types`. |
| `shouldFocusError` | `true` | Focuses the first invalid field (registration order) on failed submit. Needs a ref on a real element. |
| `delayError` | | ms before an error shows; fixing the value clears it at once. |
| `shouldUnregister` | `false` | `true`: unmounted inputs lose their value and leave submit data; `defaultValues` are not merged into the result. Breaks field arrays and wizards. |
| `shouldUseNativeValidation` | `false` | Browser bubbles via `setCustomValidity`/`reportValidity`; messages must be strings; `onSubmit`/`onChange` modes only. |
| `progressive` | `false` | Adds `required`, `min`, `max`, `minLength`, `maxLength`, `pattern` as HTML attributes (pre-hydration validation with `<Form>`). |
| `disabled` | `false` | Disables every input; disabled values submit as `undefined`; `isValid` not computed. |
| `errors` | | Reactive external (server) errors. Must be reference-stable (memoize) or it loops. |
| `validate` [7.72] | | Form-level check, see below. Ignored when `resolver` is set. |
| `resolver`, `context` | | Schema validation, see schema-validation.md. |
| `formControl` [7.55] | | Control from `createFormControl`, see state-and-performance.md. |

## `register`
- `{...register('path', options)}` returns `onChange`, `onBlur`, `name`, `ref` (plus validation attributes with `progressive`, and `disabled` when set). The `ref` must reach the real `<input>`: a custom component that drops it loses its value and focus.
- Submit shape follows the path: `register('name.first')` -> `{ name: { first } }`, `register('tags.0')` -> `{ tags: [v] }`.
- Rules: `required`, `min`, `max`, `minLength`, `maxLength`, `pattern`, `validate`; each takes a value, or `{ value, message }`, or (for `required`) a message string. `required` is for scalar inputs; check arrays/objects with `validate`.
- `validate: (value, formValues) => true | undefined | string | false`, or an object of named functions (each becomes an error `type`). May be async; debounce network checks.
- `deps: 'other' | [...]` re-validates those fields when this one validates (e.g. confirm password). Manual `trigger()` ignores `deps`.
- `valueAsNumber` (empty -> `NaN`, which passes `required`: check `Number.isNaN`), `valueAsDate`, `setValueAs` (ignored if either is set; also receives the default value). They run before validation and don't transform defaults.
- `disabled: true` -> value `undefined`, rules skipped, left out of submit data. To show a value read-only and still submit it, use `readOnly`.
- `onChange`/`onBlur` options run your handler as well as RHF's; never overwrite the returned handlers.
- Calling `register` again for a name **merges** options; you cannot remove a rule by passing `undefined`.
- Radio group / checkbox group: same name on each input. Call `register` once and spread the result onto every input, so all share the rules. Several checkboxes sharing a name submit an array of the checked `value`s (default it to `[]`). A single checkbox submits `true`/`false`; if it has a `value` attribute it submits that string when checked and `false` when not.
- Values stay after an input unmounts (default). Use `shouldUnregister: true` on the field, or `unregister` **after** the input is unmounted, to drop them.
- File inputs give a `FileList`; check size/type in `validate`. File inputs can't be dirty-tracked reliably.

## Form-level `validate` [7.72]
`useForm({ validate: ({ formValues, formState, eventType, name }) => ... })` returns `true`, a string (shown at `errors.form.message`), or `{ field: { type, message } }` (shown at `errors.form.field`). It can be async. It does **not** run when a `resolver` is set.

## Example
```tsx
import { useForm } from 'react-hook-form';

interface InviteValues {
  email: string;
  seats: number;
  role: 'viewer' | 'editor';
  password: string;
  confirmPassword: string;
}
export function InviteForm({ sendInvite }: { sendInvite: (values: InviteValues) => Promise<Response> }) {
  const {
    register,
    handleSubmit,
    setError,
    formState: { errors, isSubmitting },
  } = useForm<InviteValues>({
    mode: 'onTouched',
    defaultValues: { email: '', seats: 1, role: 'viewer', password: '', confirmPassword: '' },
  });
  const role = register('role', { required: 'Choose a role' }); // one call, spread on each radio

  const onSubmit = async (values: InviteValues) => {
    try {
      const response = await sendInvite(values);
      if (!response.ok) setError('root.server', { type: String(response.status), message: 'Could not send the invite.' });
    } catch {
      setError('root.server', { type: 'network', message: 'Check your connection and try again.' });
    }
  };

  return (
    <form noValidate onSubmit={handleSubmit(onSubmit)}>
      <label htmlFor="email">Email</label>
      <input
        id="email"
        type="email"
        autoComplete="email"
        aria-invalid={errors.email ? true : undefined}
        aria-describedby={errors.email ? 'email-error' : undefined}
        {...register('email', {
          required: 'Enter an email address',
          pattern: { value: /^[^\s@]+@[^\s@]+$/, message: 'Enter an email like name@example.com' },
        })}
      />
      {errors.email && <p id="email-error" role="alert">{errors.email.message}</p>}

      <label htmlFor="seats">Seats</label>
      <input
        id="seats"
        type="number"
        {...register('seats', {
          valueAsNumber: true,
          validate: (n) => (Number.isInteger(n) && n >= 1) || 'Enter a whole number of at least 1',
        })}
      />
      {errors.seats && <p role="alert">{errors.seats.message}</p>}

      <fieldset>
        <legend>Role</legend>
        <label><input type="radio" value="viewer" {...role} /> Viewer</label>
        <label><input type="radio" value="editor" {...role} /> Editor</label>
      </fieldset>

      <label htmlFor="password">Password</label>
      <input id="password" type="password" autoComplete="new-password"
        {...register('password', { required: 'Enter a password', minLength: { value: 12, message: 'Use at least 12 characters' }, deps: 'confirmPassword' })} />
      {errors.password && <p role="alert">{errors.password.message}</p>}

      <label htmlFor="confirmPassword">Repeat password</label>
      <input id="confirmPassword" type="password" autoComplete="new-password"
        {...register('confirmPassword', { validate: (v, all) => v === all.password || 'Passwords do not match' })} />
      {errors.confirmPassword && <p role="alert">{errors.confirmPassword.message}</p>}

      {errors.root?.server && <p role="alert">{errors.root.server.message}</p>}
      <button type="submit" disabled={isSubmitting}>Send invite</button>
    </form>
  );
}
```
- `required: true` creates an error with **no message**: always give rules a message string.
- `noValidate` keeps one set of messages (RHF's). RHF still validates.

## Errors
- `errors` mirrors the path: `errors.address?.city?.message`. Each error has `type` (the rule) and `message`; `types` holds all failures with `criteriaMode: 'all'`.
- `errors.root.<key>`: errors not tied to a field (`setError('root.server', …)`); cleared on the next submit. Field-array rules land in `errors.<array>.root`. Form-level `validate` lands in `errors.form`.
- `<ErrorMessage name="email" />` [7.88] is built in (replaces `@hookform/error-message`). Props: `name` (field path or `root`/`root.*`), `control` (or `FormProvider`), `as`, `render={({ message, messages }) => …}`. Use `render` to add `id`/`role`. It subscribes only to its own field.
- In large forms render each message in a leaf with `useFormState({ name })` instead of destructuring `errors` in the form component (see state-and-performance.md).
- `setError(name, { type, message }, { shouldFocus })`: sets `isValid` to false until validation runs again. An error on a registered field is cleared when that field passes its rules again; one on an unregistered name stays until `clearErrors`. `setError` never blocks submission: put blocking checks in rules.
- `clearErrors()` / `clearErrors('a')` / `clearErrors('root')` don't re-validate; use `trigger` to re-check.
- `trigger(name?, { shouldFocus, shouldTouch [7.87] })` returns `Promise<boolean>`: always `await` it. Only registered (mounted) fields are checked by built-in rules.

## Accessibility
- Visible `<label htmlFor>`; `aria-invalid` on the input; `aria-describedby` to the message only while it exists; `role="alert"` on messages that appear after an action; `autoComplete` on known fields.
- Long forms: set `shouldFocusError: false` and focus an error summary (`tabIndex={-1}`) when `submitCount` changes.
- Prefer `onTouched`/`onBlur` over `onChange` so screen readers aren't interrupted while typing.

## Sources
- https://react-hook-form.com/docs/useform
- https://react-hook-form.com/docs/useform/register
- https://react-hook-form.com/docs/useform/seterror
- https://react-hook-form.com/docs/useform/trigger
- https://react-hook-form.com/docs/useformstate/errormessage
- https://react-hook-form.com/advanced-usage/accessibility
- https://react-hook-form.com/advanced-usage/error-messages
- https://github.com/react-hook-form/react-hook-form/blob/master/CHANGELOG.md
- `react-hook-form@7.93.0` source: `src/types/form.ts`, `src/types/validator.ts`, `src/types/errors.ts`
