# Install, TypeScript, ESLint, DevTool, testing

Read when: adding React Hook Form to a project, fixing type or lint errors, inspecting form state, or writing tests for forms.

## Install
```bash
npm install react-hook-form@^7.93.0
npm install @hookform/resolvers@^7.0.12 zod@^4.6.7   # only if you validate with a schema
```
- No other packages are needed: `DevTool` [7.93] and `ErrorMessage` [7.88] are built in. Remove `@hookform/devtools` and `@hookform/error-message` when you touch code that uses them (upgrading.md).
- `@hookform/lenses` (0.10.0, pre-1.0) adds `useLens` for typed nested sub-forms; use it only if the project already does.
- Node `>=18` for the package; React `^16.8 || ^17 || ^18 || ^19`.

## TypeScript
- Type the values once (`interface FormValues`), pass `useForm<FormValues>()` or let a resolver infer; three generics when a schema transforms (schema-validation.md).
- Field names are template-literal paths: `register(\`items.${index}.qty\`)` type-checks with a `number` index, no `as const`. Typos are type errors; prefer `getFieldState(name)` over hand-walking `errors` for nested paths.
- Useful types: `SubmitHandler<T>`, `SubmitErrorHandler<T>`, `FieldErrors<T>`, `FieldPath<T>`, `FieldPathByValue<T, V>`, `Control<T>`, `UseControllerProps<T>`, `UseFormReturn<T>`, `Resolver<In, Ctx, Out>`, `FieldArrayWithId<T, 'items'>`, `DefaultValues<T>`.
- `Control<FormValues>` is not assignable to `Control<FieldValues>`: make reusable components generic (`<T extends FieldValues>`).
- Recursive path types stop at 10 levels [7.83]. Very deep or class-heavy forms: register classes in `OpaqueTypes` (schema-validation.md). Circular types are unsupported.
- Avoid `any` in callbacks: annotate `setValueAs: (v: string) => …` (v8 changes these from `any` to `unknown`).

## ESLint (typescript-eslint `strictTypeChecked` + `eslint-plugin-react-hooks` 7.1.1)
Add these to the project's TypeScript rules (needed by every example in this guide):
```ts
// eslint.config.js (inside the config object for **/*.{ts,tsx})
const rules = {
  // onSubmit={handleSubmit(fn)} passes a promise-returning handler to a JSX attribute
  '@typescript-eslint/no-misused-promises': ['error', { checksVoidReturn: { attributes: false } }],
  // `items.${index}.name` needs a number index; String(index) breaks the path type
  '@typescript-eslint/restrict-template-expressions': ['error', { allowNumber: true }],
};
export default rules;
```
- `react-hooks/incompatible-library` warns on `useForm().watch`: replace with `useWatch` (state-and-performance.md); don't disable it.
- `react-hooks/refs` errors on `field.value` etc. once `ref={field.ref}` is used: spread `field` or destructure `ref` (controlled-inputs.md).
- Don't silence `react-hooks/exhaustive-deps` for RHF methods: they are stable, list them.

## DevTool [7.93]
```tsx
import { lazy, Suspense } from 'react';
import { FormProvider, useForm } from 'react-hook-form';

// Dev-only and lazy: the panel shows every value (passwords included) and adds bundle weight.
const DevTool = import.meta.env.DEV
  ? lazy(() => import('react-hook-form/devtools').then((m) => ({ default: m.DevTool })))
  : null;

export function DebuggableForm() {
  const methods = useForm<{ email: string }>({ defaultValues: { email: '' } });
  return (
    <FormProvider {...methods}>
      <form>
        <input aria-label="Email" {...methods.register('email')} />
      </form>
      {DevTool && <Suspense><DevTool placement="bottom-right" /></Suspense>}
    </FormProvider>
  );
}
```
- Props: `control` (optional inside `FormProvider`), `placement` (`'top-left' | 'top-right'` (default) `| 'bottom-left' | 'bottom-right'`), `id` (separate saved panel state per DevTool), `styles: { button?, panel? }`.
- It subscribes to the whole form and re-renders on every change; remove it before profiling.
- `import.meta.env.DEV` is Vite's; use the project's own dev flag elsewhere.

## Testing (Vitest or Jest + Testing Library)
- Setup: `jsdom` environment, `@testing-library/react`, `@testing-library/user-event`, `@testing-library/jest-dom` (`/vitest` entry for Vitest).
- Query by role and label (`getByRole('textbox', { name: 'Email' })`); a failing query usually means a missing label.
- Validation and submission are async: `await user.click(...)`, then `findBy*`/`waitFor`. Never wrap `render` in `act`. An "update … not wrapped in act" warning after render means the test ended before RHF's initial async validation: await something visible.
- Assert what users see (messages, `aria-invalid`, focus via `toHaveFocus()`) and what was sent (mock arguments), not `formState` internals or render counts.
- Resolvers are plain functions: test them without rendering.
- Components using `useFormContext`: render them inside a wrapper that calls `useForm` and `FormProvider`.

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { expect, test, vi } from 'vitest';
import { InviteForm } from './InviteForm'; // the example in forms-and-validation.md

test('blocks an empty submit, shows errors and focuses the first invalid field', async () => {
  const user = userEvent.setup();
  const sendInvite = vi.fn<() => Promise<Response>>();
  render(<InviteForm sendInvite={sendInvite} />);

  await user.click(screen.getByRole('button', { name: 'Send invite' }));

  expect(await screen.findByText('Enter an email address')).toBeInTheDocument();
  expect(screen.getByLabelText('Email')).toHaveAttribute('aria-invalid', 'true');
  expect(screen.getByLabelText('Email')).toHaveFocus();
  expect(sendInvite).not.toHaveBeenCalled();
});

test('submits typed values and shows a server failure', async () => {
  const user = userEvent.setup();
  const sendInvite = vi.fn(() => Promise.resolve(new Response(null, { status: 500 })));
  render(<InviteForm sendInvite={sendInvite} />);

  await user.type(screen.getByLabelText('Email'), 'ada@example.com');
  await user.clear(screen.getByLabelText('Seats'));
  await user.type(screen.getByLabelText('Seats'), '3');
  await user.click(screen.getByLabelText('Editor'));
  await user.type(screen.getByLabelText('Password'), 'correct horse battery');
  await user.type(screen.getByLabelText('Repeat password'), 'correct horse battery');
  await user.click(screen.getByRole('button', { name: 'Send invite' }));

  expect(await screen.findByText('Could not send the invite.')).toBeInTheDocument();
  expect(sendInvite).toHaveBeenCalledWith({
    email: 'ada@example.com', seats: 3, role: 'editor',
    password: 'correct horse battery', confirmPassword: 'correct horse battery',
  });
});
```

## Verify
```bash
npx tsc -b          # or the project's type-check script
npx eslint .
npx vitest run      # or the project's test script
```

## Sources
- https://react-hook-form.com/ts
- https://react-hook-form.com/dev-tools (documentation repo `src/data/devtools.tsx`)
- https://react-hook-form.com/advanced-usage/testing
- https://react-hook-form.com/docs/useform/control
- https://typescript-eslint.io/rules/no-misused-promises/
- https://typescript-eslint.io/rules/restrict-template-expressions/
- https://registry.npmjs.org/react-hook-form/7.93.0 (`exports["./devtools"]`, `dist/devtools/devTool.d.ts`)
- Local check: TS 7.0.2, ESLint 10.16 + typescript-eslint 8.74 `strictTypeChecked` + react-hooks 7.1.1, Vitest 5.1.2
