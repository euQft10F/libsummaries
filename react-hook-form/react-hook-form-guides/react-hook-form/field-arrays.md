# Field arrays

Read when: rendering repeatable rows (line items, addresses, questions), nested lists, or validating list length.

## `useFieldArray({ name, control?, rules?, keyName?, shouldUnregister?, disabled? })`
- `name`: a path to an array of **objects** (`items: { sku: string }[]`). Primitive arrays (`string[]`) are not supported in v7: wrap them (`{ value: string }[]`). Dynamic `name`s are not supported. The form root must be an object.
- Returns `fields` plus `append`, `prepend`, `insert(index, …)`, `remove(index? | index[])` (no argument removes all), `swap(a, b)`, `move(from, to)`, `update(index, row)`, `replace(rows)`.
- `fields[i].id` is a generated key that exists only in `fields`, never in form values. If rows have their own `id`, it is shadowed in `fields` (form values keep it): read it via `getValues`, or set `keyName` (removed in v8, see upgrading.md).
- `rules` [7.34]: `required`, `minLength`, `maxLength`, `validate(rows, formValues)`; built-in validation only (with a resolver, validate the array in the schema). Errors land at `errors.<name>.root`. An empty array skips `minLength`/`maxLength` (like an empty string): use `required` for "at least one row", `minLength` for counts of 2+.
- `disabled` [7.79]: every `fields[i].disabled` becomes `true` and all mutation methods are no-ops. You must still pass `disabled={field.disabled}` to inputs yourself.
- `append`/`prepend`/`insert` focus the new row by default; options `{ shouldFocus, focusIndex, focusName }`.

## Rules
- `key={field.id}`, never `key={index}`.
- Pass **complete** rows: `append({ sku: '', qty: 1 })`, never `append()` or `append({})`.
- Register inputs by index: ``register(`items.${index}.sku`)``. Template literal names type-check without `as const` when `index` is a `number`.
- One `useFieldArray` per `name`. Don't call two mutations in the same handler (`append` then `remove`): the second sees stale state.
- No `shouldUnregister: true` (form or field level) with field arrays: rows lose values on re-render and reorder.
- `update` remounts the row; to change one property use ``setValue(`items.${i}.qty`, 2, { shouldDirty: true })``. To overwrite the whole array use `replace` (preferred over `setValue('items', …)`).
- Rows loaded later: `fields` come from `defaultValues` on first render. Use `useForm({ values })` or `reset(data)`; don't `append` in an effect.
- Show live totals with `useWatch({ control, name: 'items', compute })` in a child, not `watch` in the parent.

## Example
```tsx
import { useFieldArray, useForm, useWatch, type Control } from 'react-hook-form';

interface LineItem { sku: string; qty: number; price: number }
interface InvoiceValues { customer: string; items: LineItem[] }

const emptyItem: LineItem = { sku: '', qty: 1, price: 0 };

function Total({ control }: { control: Control<InvoiceValues> }) {
  const total = useWatch({
    control,
    name: 'items',
    compute: (items: LineItem[]) => items.reduce((sum, i) => sum + (i.qty || 0) * (i.price || 0), 0),
  });
  return <p>Total: {total.toFixed(2)}</p>;
}

export function InvoiceForm({ onSave }: { onSave: (v: InvoiceValues) => Promise<void> }) {
  const { control, register, handleSubmit, formState: { errors } } = useForm<InvoiceValues>({
    defaultValues: { customer: '', items: [emptyItem] },
  });
  const { fields, append, remove, move } = useFieldArray({
    control,
    name: 'items',
    rules: { required: 'Add at least one item' }, // minLength: 1 never fires on an empty array
  });

  return (
    <form onSubmit={handleSubmit(onSave)}>
      <input aria-label="Customer" {...register('customer', { required: 'Enter a customer' })} />
      <ul>
        {fields.map((field, index) => (
          <li key={field.id}>
            <input aria-label={`SKU ${String(index + 1)}`} {...register(`items.${index}.sku`, { required: 'Enter a SKU' })} />
            <input type="number" aria-label={`Quantity ${String(index + 1)}`}
              {...register(`items.${index}.qty`, { valueAsNumber: true, min: { value: 1, message: 'At least 1' } })} />
            <input type="number" step="0.01" aria-label={`Price ${String(index + 1)}`}
              {...register(`items.${index}.price`, { valueAsNumber: true })} />
            {errors.items?.[index]?.sku && <p role="alert">{errors.items[index].sku.message}</p>}
            <button type="button" onClick={() => { remove(index); }}>Remove</button>
            {index > 0 && <button type="button" onClick={() => { move(index, index - 1); }}>Up</button>}
          </li>
        ))}
      </ul>
      {errors.items?.root && <p role="alert">{errors.items.root.message}</p>}
      <button type="button" onClick={() => { append(emptyItem); }}>Add item</button>
      <Total control={control} />
      <button type="submit">Save</button>
    </form>
  );
}
```

## `<FieldArray>` component [7.81]
Same props as `useFieldArray` plus `render={(fieldArray) => …}`. Use it where a hook can't be called: a conditionally rendered array, or nested arrays rendered in a loop.
```tsx
import { FieldArray, useForm } from 'react-hook-form';

interface Survey { sections: { title: string; questions: { text: string }[] }[] }

export function SurveyEditor() {
  const { control, register } = useForm<Survey>({ defaultValues: { sections: [{ title: '', questions: [] }] } });
  return (
    <FieldArray control={control} name="sections" render={({ fields }) => (
      <>
        {fields.map((section, s) => (
          <fieldset key={section.id}>
            <input aria-label="Section title" {...register(`sections.${s}.title`)} />
            <FieldArray control={control} name={`sections.${s}.questions`} render={({ fields: questions, append }) => (
              <>
                {questions.map((q, i) => (
                  <input key={q.id} aria-label="Question" {...register(`sections.${s}.questions.${i}.text`)} />
                ))}
                <button type="button" onClick={() => { append({ text: '' }); }}>Add question</button>
              </>
            )} />
          </fieldset>
        ))}
      </>
    )} />
  );
}
```
- `render` runs on every render: no side effects in it.
- The hook form of nested arrays works too: a child component calls ``useFieldArray({ control, name: `sections.${index}.questions` })``.

## Large lists
Virtualized rows unmount: values stay (keep `shouldUnregister: false`), but built-in rules of unmounted rows don't run and focus can't reach them. Validate with a schema resolver and scroll to the first invalid row in `handleSubmit`'s `onInvalid`.

## Sources
- https://react-hook-form.com/docs/usefieldarray
- https://react-hook-form.com/docs/usefieldarray/fieldarray
- https://react-hook-form.com/advanced-usage/virtualized-lists
- `react-hook-form@7.93.0` source: `src/types/fieldArray.ts`, `src/fieldArray.tsx`
