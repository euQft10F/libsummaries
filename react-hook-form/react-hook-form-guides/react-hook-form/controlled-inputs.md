# Controlled inputs: `Controller` and `useController`

Read when: wiring a UI-library component (select, date picker, slider, switch, rich text), building a reusable typed field component, or fixing focus/ref problems.

## Which API
| Component | Use |
|---|---|
| Native `input`/`select`/`textarea` | `register` |
| Your component that passes `ref` and change events to a native input | `register` (React 19: `ref` is a normal prop, no `forwardRef`) |
| Exposes the native input under another prop (`inputRef`) | `const { ref, ...rest } = register('x')`, then `inputRef={ref} {...rest}` |
| Only accepts `value`/`onChange`, or calls `onChange(value)` | `useController` (reusable) or `<Controller render>` (inline) |

To push outside data into the form you don't need `Controller`: use `useForm({ values })` (loading-and-submitting.md).

## `useController(props)` / `<Controller {...props} render={...} />`
Props:
- `name` (required, reactive [7.66]), `control` (optional under `FormProvider`).
- `rules`: `required`, `min`, `max`, `minLength`, `maxLength`, `pattern`, `validate` (no `valueAsNumber`/`valueAsDate`/`setValueAs`: convert in `onChange`). Ignored with a resolver.
- `defaultValue`: only read on first registration; prefer `useForm({ defaultValues })`. Never `undefined`.
- `disabled` [7.46]: value omitted from submit data, exposed as `field.disabled`.
- `shouldUnregister`: avoid inside field arrays.
- `exact` (default **true** here, unlike `useWatch`/`useFormState`) [7.67]: reacts to its own path and ancestors being set (`setValue('users.0', …)` updates `users.0.name`) [7.81].

Returns:
- `field`: `value`, `onChange`, `onBlur`, `name`, `ref`, `disabled`. `onChange` accepts an event (reads `target.checked` for checkboxes, `target.files` for files, else `target.value`; any object with `target` counts as an event) or a plain value. Never call it with `undefined`: use `null` or `''`.
- `fieldState`: `invalid`, `isTouched`, `isDirty`, `isValidating`, `error`.
- `formState`: the whole form state (Proxy; reading a key subscribes this component).

Rules:
- Wire `onBlur`: touched state and `onBlur`/`onTouched` modes depend on it.
- Pass `field.ref` to the focusable element so error focus and `setFocus` work. If the component has no DOM ref, pass an object: `ref={(i) => field.ref(i && { focus: () => i.focusInput() })}`.
- Don't also `register` the same name. Don't mirror the value in `useState` (except a text draft, below).
- One `useController` per component; rename `field` if you need two (`const { field: start } = …`), or use `Controller`.
- No `defaultValue` -> `field.value` is `undefined` on first render -> React's "uncontrolled to controlled" warning.

## Reusable typed field
```tsx
import type { ComponentProps } from 'react';
import { useController, useForm, type FieldValues, type UseControllerProps } from 'react-hook-form';

// A third-party controlled component (stand-in for a UI library select).
declare function Select(props: {
  id: string;
  value: string | null;
  options: readonly string[];
  onChange: (value: string | null) => void;
  onBlur: () => void;
  ref: (instance: { focus: () => void } | null) => void;
  disabled?: boolean;
}): React.JSX.Element;

type SelectFieldProps<T extends FieldValues> = UseControllerProps<T> & {
  label: string;
  options: readonly string[];
};

export function SelectField<T extends FieldValues>({ label, options, ...controllerProps }: SelectFieldProps<T>) {
  // Take `ref` out of `field`: reading `field.x` after passing `field.ref` trips react-hooks/refs.
  const { field: { ref, ...field }, fieldState } = useController(controllerProps);
  return (
    <div>
      <label htmlFor={field.name}>{label}</label>
      <Select
        id={field.name}
        options={options}
        value={field.value}
        onChange={field.onChange}
        onBlur={field.onBlur}
        ref={ref}
        disabled={field.disabled}
      />
      {fieldState.error && <p role="alert">{fieldState.error.message}</p>}
    </div>
  );
}

// A design-system input that works with `register`: React 19 passes `ref` through props.
export function TextInput(props: ComponentProps<'input'>) {
  return <input className="text-input" {...props} />;
}

interface ShippingValues { country: string | null; postcode: string }

export function ShippingForm({ onSave }: { onSave: (v: ShippingValues) => Promise<void> }) {
  const { control, register, handleSubmit } = useForm<ShippingValues>({
    defaultValues: { country: null, postcode: '' },
  });
  return (
    <form onSubmit={handleSubmit(onSave)}>
      <SelectField control={control} name="country" label="Country" options={['NL', 'DE', 'FR']}
        rules={{ required: 'Choose a country' }} />
      <TextInput aria-label="Postcode" {...register('postcode', { required: 'Enter a postcode' })} />
      <button type="submit">Save</button>
    </form>
  );
}
```
- `name` is checked against the form that owns `control`. A prop typed `Control<FieldValues>` won't accept a specific form's control: make the component generic as above.
- In a generic component `field.value` is not narrowed (it is assignable to anything): the component's own prop types are the only check, so keep them honest.
- Lint (`eslint-plugin-react-hooks` 7.1.1): `ref={field.ref}` makes the compiler treat `field` as a ref, so any `field.value`/`field.name` read in render is a `react-hooks/refs` error (and the compiler skips the component). Spread `{...field}`, or destructure `ref` out first as above.

## Inline `Controller`
```tsx
import { Controller, useForm } from 'react-hook-form';

interface Order { quantity: number | null; giftWrap: boolean }

export function OrderForm({ onSave }: { onSave: (o: Order) => void }) {
  const { control, handleSubmit } = useForm<Order>({ defaultValues: { quantity: null, giftWrap: false } });
  return (
    <form onSubmit={handleSubmit(onSave)}>
      <Controller
        control={control}
        name="quantity"
        rules={{ validate: (q) => (q !== null && q >= 1) || 'Enter at least 1' }}
        render={({ field, fieldState }) => (
          <>
            <input
              type="number"
              aria-label="Quantity"
              name={field.name}
              ref={field.ref}
              onBlur={field.onBlur}
              value={field.value ?? ''}
              onChange={(e) => { field.onChange(e.target.value === '' ? null : e.target.valueAsNumber); }}
            />
            {fieldState.error && <p role="alert">{fieldState.error.message}</p>}
          </>
        )}
      />
      <Controller
        control={control}
        name="giftWrap"
        render={({ field: { value, ...field } }) => (
          <label><input type="checkbox" {...field} checked={value} /> Gift wrap</label>
        )}
      />
      <button type="submit">Order</button>
    </form>
  );
}
```
- Checkboxes: pass `checked={value}`, not `value`; `field.onChange(event)` reads `target.checked`.
- Formatted inputs (currency, `12.5` while typing): keep the typed text in local state and send the parsed value with `field.onChange`; re-sync the text (or remount with a `key`) after `reset`/`setValue`.

## UI libraries
- MUI `TextField`: `inputRef={field.ref}` (with `register`: `inputRef={ref}`).
- shadcn/ui `Form`/`FormField` wraps `FormProvider` + `Controller`; it is not RHF's submitting `<Form>` component. Spread `field` onto the control and keep every field in `defaultValues`.
- File input via `Controller`: `onChange={(e) => field.onChange(e.target.files)}` and don't pass `value`.

## Sources
- https://react-hook-form.com/docs/usecontroller
- https://react-hook-form.com/docs/usecontroller/controller
- https://react-hook-form.com/advanced-usage/controlled-and-uncontrolled
- https://react-hook-form.com/advanced-usage/transform-and-parse
- https://react-hook-form.com/integrations/shadcn-ui
- https://react-hook-form.com/faqs
- `react-hook-form@7.93.0` source: `src/types/controller.ts`, `src/useController.ts`
