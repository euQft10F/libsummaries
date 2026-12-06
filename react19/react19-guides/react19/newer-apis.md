# Newer APIs

Read when: adding animation, acting on DOM without wrappers, keeping hidden UI alive, or setting document metadata.

## `<ViewTransition>`, `addTransitionType` [19.3, stable, DOM only]
- Import from `react`. Never call `document.startViewTransition` yourself.
- Animates only for `startTransition`, Suspense reveals and `useDeferredValue`; a plain `setState` does not.
- For enter/exit, no DOM node may sit between the added/removed tree's root and the boundary.
- `enter`, `exit`, `update`, `share`, `default`: `"auto"`, `"none"`, a CSS class, or `{ [type]: class, default: class }`. Style with `::view-transition-new(.from-right)`.
- `name` only for shared elements; unique among mounted boundaries.
- `onEnter` etc. get `(instance, types)`; return a cleanup that cancels your animation.
- Reduced motion is **not** automatic: add a `prefers-reduced-motion` media query.
- Call `addTransitionType` inside `startTransition`. Types reset each commit, so a later Suspense reveal lacks them.
- Back-button (`popstate`) transitions don't animate unless the router uses the Navigation API.

```tsx
import { addTransitionType, startTransition, useState, ViewTransition } from 'react';

export function Pager({ pages }: { pages: readonly string[] }) {
  const [index, setIndex] = useState(0);
  const go = (step: 1 | -1) => {
    startTransition(() => {
      addTransitionType(step === 1 ? 'forward' : 'back');
      setIndex((i) => Math.min(Math.max(i + step, 0), pages.length - 1));
    });
  };
  return (
    <>
      <button onClick={() => { go(-1); }}>Back</button>
      <button onClick={() => { go(1); }}>Next</button>
      <ViewTransition key={index} enter={{ forward: 'from-right', back: 'from-left', default: 'auto' }}>
        <p>{pages[index]}</p>
      </ViewTransition>
    </>
  );
}
```

## Fragment refs [19.3]
- `<Fragment ref={...}>` (not `<>`) gives a `FragmentInstance`, not an element, without adding a wrapper.
- Listeners, observers and `getClientRects` target **first-level** DOM children; `focus`/`focusLast` search deeply.
- `scrollIntoView` takes only a boolean (an options object throws). `observeUsing` ignores text nodes.
- Types: the methods are declared by `@types/react-dom`. If TS says they don't exist, add `import type {} from 'react-dom'`.

```tsx
import { Fragment, useEffect, useEffectEvent, useRef, type FragmentInstance, type ReactNode } from 'react';
import type {} from 'react-dom';

export function InView({ onChange, children }: { onChange: (visible: boolean) => void; children: ReactNode }) {
  const ref = useRef<FragmentInstance>(null);
  const report = useEffectEvent(onChange);
  useEffect(() => {
    const fragment = ref.current;
    if (!fragment) return;
    const visible = new Set<Element>();
    const observer = new IntersectionObserver((entries) => {
      for (const entry of entries) {
        if (entry.isIntersecting) visible.add(entry.target);
        else visible.delete(entry.target);
      }
      report(visible.size > 0);
    });
    fragment.observeUsing(observer);
    return () => {
      fragment.unobserveUsing(observer);
      observer.disconnect();
    };
  }, []);
  return <Fragment ref={ref}>{children}</Fragment>;
}
```

## `<Activity>` [19.2]
- `mode="visible" | "hidden"`: use instead of `{open && <Panel />}` when state or DOM must survive hiding.
- Hidden: `display: none`, Effects cleaned up, state/DOM kept, re-renders at lower priority. Shown: Effects re-run.
- DOM side effects continue (`<video>`, `<audio>`, `<iframe>`): stop them in a `useLayoutEffect` cleanup.
- Hidden trees pre-render Suspense data (e.g. `use`); Effect fetches don't run.

```tsx
import { Activity, useLayoutEffect, useRef } from 'react';

function Player({ src }: { src: string }) {
  const ref = useRef<HTMLVideoElement>(null);
  useLayoutEffect(() => {
    const video = ref.current;
    return () => { video?.pause(); };
  }, []);
  return <video ref={ref} src={src} controls />;
}

export function VideoTab({ active, src }: { active: boolean; src: string }) {
  return <Activity mode={active ? 'visible' : 'hidden'}><Player src={src} /></Activity>;
}
```

## Metadata and resources [19.0]
- `<title>`, `<meta>`, `<link>` in components are hoisted to `<head>`.
- One mounted `<title>`, with a single string child: ``<title>{`Order ${id}`}</title>``, not `<title>Order {id}</title>`.
- `<link rel="stylesheet" href="…" precedence="default">`: React orders, dedupes and waits for it.
- `preload`, `preinit`, `preconnect`, `prefetchDNS` come from `react-dom`.

## Other 19.3 changes
- Independent Transitions render separately; a slow one no longer holds up unrelated ones.
- Trusted Types objects reach DOM sinks without string coercion.
- New `onFullscreenChange`/`onFullscreenError`; `submit` events include `submitter`.

## Not for this app
- `browser()` (`react-dom`, 19.3): `use(browser())` only affects **server** rendering. No use in a client-rendered app.
- Server only: Server Components/Functions, `cache`, `cacheSignal`, `react-dom/server`, `prerender`/`resume*`.
- Experimental: `<Suspense defer>`, `react@experimental`/`@canary`.

## Sources
- https://react.dev/blog/2026/09/09/react-19-3
- https://react.dev/reference/react/ViewTransition
- https://react.dev/reference/react/addTransitionType
- https://react.dev/reference/react/Fragment
- https://react.dev/reference/react/Activity
- https://react.dev/reference/react-dom/browser
- https://react.dev/reference/react-dom/components/title
- https://github.com/react/react/blob/main/CHANGELOG.md
