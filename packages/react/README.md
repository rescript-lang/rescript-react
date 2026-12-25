## @rescript/react

> The Official [ReScript](https://rescript-lang.org) Bindings for [React](https://react.dev/)

Core React bindings: elements, components, hooks, context, `Suspense`, transitions and more. This package has no DOM dependency and can be used with any React renderer.

Modules: `React`, `ReactSyntheticEvent` (the synthetic event API that React DOM and React Native share: `preventDefault`, `stopPropagation`, …), `RescriptReactErrorBoundary`.

For web apps, you'll also want [`@rescript/react-dom`](https://github.com/rescript-lang/rescript-react/tree/master/packages/react-dom) (required for lowercase JSX elements such as `<div>`).

### Installation

```sh
npm install @rescript/react react
```

Always install matching versions of the `@rescript/*` React packages. For a prerelease, use the `next` tag on all of them, e.g. `npm install @rescript/react@next`.

`rescript.json`:

```json
{
  "jsx": { "version": 4 },
  "dependencies": ["@rescript/react"]
}
```

- [Documentation](https://rescript-lang.org/docs/react/latest/introduction)
- [Changelog](https://github.com/rescript-lang/rescript-react/blob/master/CHANGELOG.md)
