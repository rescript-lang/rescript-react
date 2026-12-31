## @rescript/react-dom

> The Official [ReScript](https://rescript-lang.org) Bindings for [React DOM](https://react.dev/reference/react-dom)

React DOM bindings: client and server rendering, DOM elements and props (lowercase JSX), synthetic events, styles, form APIs, resource preloading and test utilities.

Modules: `ReactDOM`, `ReactDOMServer`, `ReactDOMStatic`, `ReactDOMStyle`, `ReactEvent` (DOM events such as `ReactEvent.Mouse`, built on `ReactSyntheticEvent` from `@rescript/react`), `ReactTestUtils`. `ReactDOMTypes` declares the DOM classes these modules refer to, which [convert to the types of a DOM binding](https://github.com/rescript-lang/rescript-react#dom-types) with `:>`. `ReactDOMProps` and `ReactDOMStyleProps` hold the records behind `ReactDOM.domProps` and `ReactDOM.Style.t`. Use them through `ReactDOM`.

Requires [`@rescript/react`](https://github.com/rescript-lang/rescript-react/tree/master/packages/react).

### Installation

```sh
npm install @rescript/react @rescript/react-dom react react-dom
```

`react-dom` is an optional peer dependency, so npm doesn't install it for you: list it in your app's own dependencies, as above. This lets libraries that only use this package's types, such as React Native bindings, depend on it without installing `react-dom` into native apps.

Always install matching versions of the `@rescript/*` React packages. For a prerelease, use the `next` tag on all of them, e.g. `npm install @rescript/react@next @rescript/react-dom@next`.

`rescript.json`:

```json
{
  "jsx": { "version": 4 },
  "dependencies": ["@rescript/react", "@rescript/react-dom"]
}
```

- [Documentation](https://rescript-lang.org/docs/react/latest/introduction)
- [Changelog](https://github.com/rescript-lang/rescript-react/blob/master/CHANGELOG.md)
