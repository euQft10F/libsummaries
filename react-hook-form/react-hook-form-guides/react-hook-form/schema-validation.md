# Schema validation and resolvers

Read when: validating with Zod, Yup, Valibot, ArkType or another schema library, typing transformed output, writing a custom resolver, or sharing validation with the server.

## Choosing
- Use the project's existing schema library. New project: Zod 4 with `zodResolver`. Simple forms with no server-shared rules can use built-in `register` rules (forms-and-validation.md).
- With a resolver, **all** rules live in the schema: `register` rules and `useForm({ validate })` are ignored.
- The resolver always validates the **whole value object**, including fields whose inputs are unmounted (hidden steps, virtualized rows, conditional fields). Express conditions in the schema (discriminated union, `.optional()`).
- Reuse the same schema on the server (`schema.safeParse(input)` in the route handler or Server Action). Client validation is not a security boundary.

## Install
```bash
npm install react-hook-form@^7.93.0 @hookform/resolvers@^7.0.12 zod@^4.6.7
```
- One package, many entry points: `@hookform/resolvers/zod`, `/yup`, `/valibot`, `/arktype`, `/standard-schema`, `/joi`, `/ajv`, `/typebox`, `/effect-ts`, `/vest`, `/superstruct`, `/class-validator`, `/vine` and more. Install the schema library yourself (optional peers).
- Resolvers 6.0 (Effect v4 only) and 7.0 (`typebox` 1.x replaces `@sinclair/typebox`) were the only breaking majors since 5.x; Zod/Yup/Valibot users are unaffected.

## Zod 4 example
```tsx
import { zodResolver } from '@hookform/resolvers/zod';
import { useForm } from 'react-hook-form';
import * as z from 'zod';

export const profileSchema = z.object({
  name: z.string().trim().min(1, 'Enter your name'),
  age: z.coerce.number<string>().int('Whole years only').min(18, 'You must be 18 or older'),
  website: z.union([z.literal(''), z.url('Enter a full URL')]),
  newsletter: z.boolean().default(false),
});
export type ProfileInput = z.input<typeof profileSchema>; // what the inputs hold
export type Profile = z.output<typeof profileSchema>; // what onSubmit receives

declare function saveProfile(profile: Profile): Promise<void>;

export function ProfileForm() {
  // No generics: input and output types are inferred from the resolver.
  const { register, handleSubmit, formState: { errors, isSubmitting } } = useForm({
    resolver: zodResolver(profileSchema),
    defaultValues: { name: '', age: '', website: '', newsletter: false },
  });

  return (
    <form noValidate onSubmit={handleSubmit(async (profile) => { await saveProfile(profile); })}>
      <label htmlFor="name">Name</label>
      <input id="name" {...register('name')} aria-invalid={errors.name ? true : undefined} />
      {errors.name && <p role="alert">{errors.name.message}</p>}

      <label htmlFor="age">Age</label>
      <input id="age" inputMode="numeric" {...register('age')} />
      {errors.age && <p role="alert">{errors.age.message}</p>}

      <label htmlFor="website">Website</label>
      <input id="website" type="url" {...register('website')} />
      {errors.website && <p role="alert">{errors.website.message}</p>}

      <label><input type="checkbox" {...register('newsletter')} /> Newsletter</label>
      <button type="submit" disabled={isSubmitting}>Save</button>
    </form>
  );
}
```
- `handleSubmit` receives the **parsed output** (`age` is a number, `name` trimmed). `getValues`/`watch` return the raw input.
- Numeric inputs: either `register('n', { valueAsNumber: true })` with `z.number()`, or keep the string and use `z.coerce.number<string>()` as above. Plain `z.coerce.number()` has input type `unknown`. `z.coerce.number()` turns `''` into `0`: guard empty strings if they must fail.
- Declaring generics yourself: pass **all three**, `useForm<z.input<typeof s>, unknown, z.output<typeof s>>`. A single generic `useForm<Profile>` breaks whenever input and output differ (`.default()`, `.transform()`, `z.coerce`).
- `zodResolver(schema, schemaOptions?, { mode: 'async' | 'sync', raw?: boolean })`: `async` is default; `sync` only for schemas with no async refinements; `raw: true` submits the unparsed input instead of the output.
- Messages come from the schema. `criteriaMode: 'all'` fills `errors.x.types` (supported by Zod, Yup, Valibot, Standard Schema, Joi, AJV; not ArkType).
- Cross-field rules: `.refine(fn, { path: ['confirmPassword'], message })` or `.superRefine`. In Zod 4 an object refinement still runs when fields fail checks like `.min()`, so both errors show together; it is skipped only when a field has the wrong type or is missing. The refinement option `when: (payload) => boolean` controls this.
- Errors for nested paths are nested objects (`errors.address?.city`), array items `errors.items?.[2]?.name`. An array-level issue (e.g. `.min(1)`) lands at `errors.items?.root` when rows are registered, otherwise at `errors.items`; check both.
- Keep the schema (and `zodResolver(...)` if you build it separately) at module level, or memoize it.

## Conditional fields with a discriminated union
```tsx
import { zodResolver } from '@hookform/resolvers/zod';
import { useForm, useWatch } from 'react-hook-form';
import * as z from 'zod';

const accountSchema = z.discriminatedUnion('kind', [
  z.object({ kind: z.literal('personal') }),
  z.object({ kind: z.literal('business'), company: z.string().min(1, 'Enter the company name') }),
]);
type AccountInput = z.input<typeof accountSchema>;
type Account = z.output<typeof accountSchema>;

declare function createAccount(account: Account): Promise<void>;

export function AccountForm() {
  const { register, handleSubmit, control, formState: { errors } } = useForm<AccountInput, unknown, Account>({
    resolver: zodResolver(accountSchema),
    defaultValues: { kind: 'personal' },
  });
  const kind = useWatch({ control, name: 'kind' });
  const companyError = 'company' in errors ? errors.company : undefined;

  return (
    <form onSubmit={handleSubmit(createAccount)}>
      <select {...register('kind')}>
        <option value="personal">Personal</option>
        <option value="business">Business</option>
      </select>
      {kind === 'business' && (
        <>
          <input aria-label="Company" {...register('company', { shouldUnregister: true })} />
          {companyError && <p role="alert">{companyError.message}</p>}
        </>
      )}
      <button type="submit">Create</button>
    </form>
  );
}
```
- Zod strips unknown keys, so a stale `company` never reaches `onSubmit` for a personal account. `shouldUnregister: true` also drops it from the form values.
- `register` accepts names from any union member; narrow `errors` (or `onSubmit` data) by the discriminant before reading branch-only keys.

## Standard Schema
`standardSchemaResolver(schema)` from `@hookform/resolvers/standard-schema` accepts any Standard Schema v1 library (Zod 3.24+/4, Valibot 1, ArkType 2, …) with inferred input/output. It has no schema options. Prefer the library-specific resolver when you need its options (e.g. Yup `context`).

## Context
`useForm({ resolver, context })` passes `context` as the resolver's second argument (and to Yup's `context`). Type it: `useForm<Input, MyContext, Output>`, `Resolver<Input, MyContext, Output>`.

## Custom resolver
```ts
import { set, type FieldErrors, type Resolver } from 'react-hook-form';

interface Values { email: string; address: { city: string } }
interface Issue { path: string; message: string } // e.g. from a validator shared with the server
declare function check(values: Values): Issue[];

export const resolver: Resolver<Values> = (values) => {
  const issues = check(values);
  if (issues.length === 0) return { values, errors: {} };
  const errors: FieldErrors<Values> = {};
  for (const { path, message } of issues) set(errors, path, { type: 'custom', message }); // nested, not flat keys
  return { values: {}, errors };
};
```
- Return `{ values, errors: {} }` on success (those values go to `onSubmit`) and `{ values: {}, errors }` on failure.
- Errors must be **nested** (`{ address: { city: {…} } }`); a flat `'address.city'` key is never shown. `set`/`get` are exported by `react-hook-form`; `toNestErrors` and `validateFieldsNatively` by `@hookform/resolvers`.
- Third argument `options` has `criteriaMode`, `names` (fields being validated by `trigger`), `fields`, `shouldUseNativeValidation`.

## Rich value types [7.87]
To keep `Dayjs`, `Decimal`, Luxon `DateTime` etc. as single leaf fields in `Path`, `DeepPartial` and `FieldErrors` (and avoid "excessively deep" type errors), register them once:
```ts
// rhf-opaque.d.ts (must be part of the TS program)
import type { Dayjs } from 'dayjs';
declare module 'react-hook-form' {
  interface OpaqueTypes { dayjs: Dayjs }
}
```
Types only; at runtime instances are stored by reference. Use `Controller` for them and convert to a wire format before sending.

## Sources
- https://github.com/react-hook-form/resolvers (README, `zod/src/zod.ts`, release commits for 6.0.0 and 7.0.0)
- https://react-hook-form.com/docs/useform#resolver
- https://react-hook-form.com/integrations/zod
- https://react-hook-form.com/integrations/resolvers
- https://react-hook-form.com/advanced-usage/custom-hook-with-resolver
- https://react-hook-form.com/advanced-usage/conditional-fields
- https://react-hook-form.com/advanced-usage/opaque-types
- https://zod.dev/api#coercion
- https://registry.npmjs.org/@hookform/resolvers/7.0.12
