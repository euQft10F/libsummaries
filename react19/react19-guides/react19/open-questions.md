# Open questions, unverified and experimental items (2026-12-05)

Not linked from the index on purpose. Do not treat anything here as a rule.

## Sources disagree
- react.dev `useTransition`/`useActionState` pages say concurrent Transitions/Actions are batched together; the 19.3 CHANGELOG says Transitions now render independently (#37290). The guide follows the CHANGELOG for rendering; Action batching was not tested.
- react.dev lists `component-hook-factories` among `recommended` lint rules; neither preset in `eslint-plugin-react-hooks` 7.1.1 enables it.
- react.dev and the plugin README point to `recommended-latest` for compiler rules; the 7.1.1 package shows `recommended` already enables them. The guide follows the package.
- react.dev documents `FragmentInstance.compareDocumentPosition`; `@types/react-dom` 19.3.0 does not declare it (nor the `reactFragments` element property).

## Experimental or moving
- Native compiler (`react({ compiler: true })`, `oxc-transform-react`): experimental. oxc lists `config`, `gating`, `fbt`, `memoized-effect-dependencies` as not implemented.
- `@vitejs/plugin-react` 6.3.1 peers `oxc-transform-react >=0.152.0 <0.157.0`; npm latest is 0.158.0, so installing `@latest` fails with ERESOLVE.
- `<Suspense defer>`: experimental.
- TypeScript 7.1 may bring a new API; recheck the 6.0 alias once typescript-eslint supports TS 7 (issue 12518).
- React docs say `forwardRef` and `Context.Provider` will be deprecated later; no date verified.

## Not verified
- Runtime behaviour of the examples: they type-check (TS 7.0.2) and pass the ESLint config in tooling-setup.md, but were not run in a browser or tests.
- The Vite + Babel 8 compiler config was build-tested with a trivial component only.
- Oxlint compiler-rule setup comes from the oxc blog; not run.
- react-doctor was not executed. Flags, rule ids, severities and config keys come from its docs and a static read of the 0.9.23 packages. Exactly what the score API and crash reports send was not checked.
- Reports that Meta's Rust compiler port is work in progress and that Rolldown withdrew an integration (InfoQ, July 2026) were not checked against primary sources.
- 19.3.1 has no entry in CHANGELOG.md; the research notes (GitHub releases) describe it as an RSC-only transport change.
- React 19.1 release blog was not read.

## Decisions for the project owner
- react-doctor's licence is a modified MIT that requires permission for some uses (including as input to automated ML training pipelines, and resale as a service). Check it before adopting in CI.
- react-doctor's bundled agent skill fetches instructions from react.doctor at run time. Decide whether agents may install it at all.
- No testing guide was written (only: import `act` from `react`).
