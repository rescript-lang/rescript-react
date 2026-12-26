## ReScript React

> The Official [ReScript](https://rescript-lang.org) Bindings for [ReactJS](https://react.dev/)

- [Introduction](https://rescript-lang.org/docs/react/latest/introduction)
- [Installation](https://rescript-lang.org/docs/react/latest/installation)

### Packages

This repository is a monorepo. The bindings are split into three packages, mirroring how React itself is distributed:

| Package                                               | Modules                                                                                                                                                 | Binds to            |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| [`@rescript/react`](packages/react)                   | `React`, `ReactSyntheticEvent`, `RescriptReactErrorBoundary`                                                                                            | `react`             |
| [`@rescript/react-dom`](packages/react-dom)           | `ReactDOM`, `ReactDOMServer`, `ReactDOMStatic`, `ReactDOMStyle`, `ReactEvent`, `ReactTestUtils`, `ReactDOMTypes`, `ReactDOMProps`, `ReactDOMStyleProps` | `react-dom`         |
| [`@rescript/browser-router`](packages/browser-router) | `RescriptReactRouter`                                                                                                                                   | browser History API |

`@rescript/react` has no DOM dependency, so it can be used on its own with other React renderers (e.g. React Native). `@rescript/react-dom` and `@rescript/browser-router` both require `@rescript/react`.

Events are split the same way. `ReactSyntheticEvent` (in `@rescript/react`) binds the part of the synthetic event API that React DOM and React Native share: `preventDefault`, `stopPropagation`, `currentTarget`, `nativeEvent`, `timeStamp`, … `ReactEvent` (in `@rescript/react-dom`) builds on it: `ReactEvent.Synthetic` adds the members that React DOM always sets (`target`, `type_`, `bubbles`, …), and `ReactEvent.Mouse`, `ReactEvent.Keyboard`, … add the DOM event types.

The `ReactSyntheticEvent` functions accept the events of every renderer, including React DOM's. The `ReactEvent` functions only accept React DOM's, since many of them return DOM values. To pass a DOM event to a function that takes a `ReactSyntheticEvent.t`, convert it with `ReactSyntheticEvent.toSyntheticEvent`.

`@rescript/react-dom` also defines the props of host elements (`ReactDOM.domProps`) and the style record (`ReactDOM.Style.t`). These used to come from the compiler. The records live in the `ReactDOMProps` and `ReactDOMStyleProps` modules, so that `open ReactDOM` doesn't bring their labels into scope. Refer to them through `ReactDOM`.

### DOM types

`@rescript/react-dom` doesn't depend on a DOM binding. It declares the DOM classes its API refers to in `ReactDOMTypes` (`element`, `eventTarget`, `mouseEvent`, `file`, …), each with [`@instanceOf`](https://github.com/rescript-lang/rescript/blob/master/compiler/typing/UntaggedVariants.md) and all its superclasses. `ReactDOM.element` is short for `ReactDOMTypes.element`.

To use the values with a DOM binding that declares its types the same way, coerce them with `:>`. This has no runtime cost, and works in both directions:

```rescript
// `DOM` stands for any DOM binding
module DOM = {
  @instanceOf("EventTarget") type eventTarget
  @instanceOf("Node") type node = private eventTarget
  @instanceOf("Element") type element = private node
  @instanceOf("HTMLElement") type htmlElement = private element

  @send external scrollIntoView: element => unit = "scrollIntoView"
  @val external body: htmlElement = "document.body"
}

@react.component
let make = () => {
  let handleClick = event =>
    (event->ReactEvent.Mouse.currentTarget :> DOM.element)->DOM.scrollIntoView

  ReactDOM.createPortal(
    <button onClick=handleClick> {React.string("Scroll here")} </button>,
    (DOM.body :> ReactDOM.element),
  )
}
```

`:>` converts a class to the same class or to a superclass, and the source type must state the target's class and all its superclasses. If a binding declares its types another way, for example as records, convert them with an `external toBinding: ReactDOM.element => Binding.element = "%identity"`.

To go down to a subclass, match on an untagged variant. It compiles to an `instanceof` check:

```rescript
@instanceOf("HTMLInputElement") type input = private ReactDOM.element
@get external value: input => string = "value"

@unboxed type target = Input(input) | Other(ReactDOMTypes.eventTarget)

let getValue = event =>
  switch Other(event->ReactEvent.Form.target) {
  | Input(input) => Some(input->value)
  | Other(_) => None
  }
```

### Installation

For a typical web app:

```sh
npm install @rescript/react @rescript/react-dom react react-dom
```

`react-dom` is an optional peer dependency of `@rescript/react-dom`, so npm doesn't install it for you: list it in your app's own dependencies, as above.

Always install matching versions of the `@rescript/*` React packages. For a prerelease, use the `next` tag on all of them, e.g. `npm install @rescript/react@next @rescript/react-dom@next`.

Add the packages you use to `rescript.json`:

```json
{
  "jsx": { "version": 4 },
  "dependencies": ["@rescript/react", "@rescript/react-dom"]
}
```

Add `@rescript/browser-router` (to both `package.json` and `rescript.json`) if you use `RescriptReactRouter`.

### Migrating from a single `@rescript/react` package

Up to `0.16.0-beta.1`, all modules shipped in `@rescript/react`. Existing module names are unchanged, and so are their APIs, apart from the [type changes](#types-that-no-longer-come-from-the-compiler) described below. All packages require ReScript 13.0.0-alpha.8 or newer. The main change is which package provides each module:

1. Install `@rescript/react-dom` if you use lowercase JSX elements (`<div>`, …) or any of `ReactDOM`, `ReactDOMServer`, `ReactDOMStatic`, `ReactDOMStyle`, `ReactEvent` or `ReactTestUtils`.
2. Install `@rescript/browser-router` if you use `RescriptReactRouter`.
3. Add the new packages to `dependencies` in `rescript.json`.
4. Upgrade all `@rescript/*` React packages together to the same version.

Without step 1, lowercase JSX fails to compile with `The module or file ReactDOM can't be found`.

`@rescript/react` must be at least `0.16.0-beta.2` when used with `@rescript/react-dom` or `@rescript/browser-router`. Older versions contain the same modules, and if both copies are installed (for example with `--legacy-peer-deps`), the ReScript build fails with `Duplicate module name`.

#### Types that no longer come from the compiler

The element and component types, the event types, the host element props, the style record and the DOM types used to come from the compiler's `Jsx`, `JsxEvent`, `JsxDOM`, `JsxDOMStyle` and `Dom` modules. The packages now define them, and ReScript 13 removes the four `Jsx*` modules. If your code names the compiler modules, switch to the React ones:

| Before                                              | After                                                     |
| --------------------------------------------------- | --------------------------------------------------------- |
| `Jsx.element`, `Jsx.component`, `Jsx.componentLike` | `React.element`, `React.component`, `React.componentLike` |
| `Jsx.string`, `Jsx.array`, `Jsx.null`, …            | `React.string`, `React.array`, `React.null`, …            |
| `JsxEvent.Mouse.t`, `JsxEvent.Keyboard.t`, …        | `ReactEvent.Mouse.t`, `ReactEvent.Keyboard.t`, …          |
| `JsxEvent.synthetic<'a>`, `JsxEvent.Synthetic.t`    | `ReactEvent.synthetic<'a>`, `ReactEvent.Synthetic.t`      |
| `JsxDOM.domProps`                                   | `ReactDOM.domProps`                                       |
| `JsxDOM.domRef`                                     | `ReactDOM.domRef`                                         |
| `JsxDOM.style`, `JsxDOMStyle.t`                     | `ReactDOM.Style.t`                                        |
| `JsxDOM.popover`, `JsxDOM.popoverTargetAction`      | `ReactDOM.popover`, `ReactDOM.popoverTargetAction`        |
| `Dom.element`                                       | `ReactDOM.element`                                        |
| `Dom.eventTarget`, `Dom.window`, …                  | `ReactDOMTypes.eventTarget`, `ReactDOMTypes.window`, …    |

For the events of another renderer, such as React Native, use `ReactSyntheticEvent.synthetic<'a>` and `ReactSyntheticEvent.t` instead of the `ReactEvent` types. They are different types: a host element's handler, such as `onClick`, gets a `ReactEvent` type.

`ReactDOMTypes` only declares the classes that React DOM's API refers to. For any other `Dom` type, such as `Dom.htmlElement`, use your DOM binding's type or declare the class, e.g. `@instanceOf("HTMLElement") type htmlElement = private ReactDOM.element`.

`ReactDOM` doesn't re-export the popover constructors. Write them unqualified where the type is known (`popover=Auto`, `let p: ReactDOM.popover = Hint`), or qualify them as `ReactDOMProps.Auto`, `ReactDOMProps.Toggle`, ….

The host element props match the last version of the compiler's `JsxDOM`. Compared with 13.0.0-alpha.5 and alpha.6, that adds the `on*Capture` handlers, dialog, fullscreen and toggle events, and a few others. It also removes the deprecated `begin_`, `end_` and `to_` props: use `begin`, `end` and `to`.

#### Event targets are no longer open objects

`target`, `currentTarget`, `relatedTarget`, `nativeEvent`, `clipboardData` and the touch lists in `ReactEvent` used to return `{..}`, so any field could be read from them. They now return the [DOM types](#dom-types) above, and `ReactEvent.Form.target(event)["value"]` no longer compiles. Coerce the value to your DOM binding's type, or bind the field you need:

```rescript
@get external value: ReactDOMTypes.eventTarget => string = "value"

let handleChange = event => Console.log(event->ReactEvent.Form.target->value)
```

Like `["value"]` before, this doesn't check that the target is an input. The `Input(input)` match [above](#dom-types) does. For an element, `ReactDOM.domElementToObj(element)["value"]` still works.

`target` is an `eventTarget` and `currentTarget` an `element`, so comparing them needs a coercion:

```rescript
let isOwnClick = event =>
  event->ReactEvent.Mouse.target ===
    (event->ReactEvent.Mouse.currentTarget :> ReactDOMTypes.eventTarget)
```

`view` in `ReactEvent.UI` and `ReactEvent.Pointer`, and `detail` in `ReactEvent.UI`, now return an `option`, since some events don't have them. `ReactEvent.Pointer.pointerId` returns an `int`.

#### For library authors

ReScript only lets a package use the dependencies listed in its own `rescript.json`, so an app cannot fix this for its dependencies. If your library uses lowercase JSX or any of the modules above, add `@rescript/react-dom` (and/or `@rescript/browser-router`) to your library's `rescript.json` `dependencies` and `package.json` `peerDependencies`, and publish a new release. A library that is otherwise DOM-free and only uses the members of `ReactEvent.Synthetic` that `ReactSyntheticEvent` also has can switch to `ReactSyntheticEvent` and keep depending on `@rescript/react` alone. Raise its `@rescript/react` peer range to at least `0.16.0-beta.2`, the first version with `ReactSyntheticEvent`.

Switching changes the type of the events your library passes to its users: a handler that takes a `ReactEvent.Synthetic.t` doesn't fit a prop of type `ReactSyntheticEvent.t => unit`. The handler has to take a `ReactSyntheticEvent.t`, or a `ReactSyntheticEvent.synthetic<_>` to accept both. It can no longer use the members that only `ReactEvent` has, such as `target`. If your users need those, keep `ReactEvent` and depend on `@rescript/react-dom`.

A library that only needs React DOM's types also depends on `@rescript/react-dom`. For example, React Native bindings that type react-native-web props such as `onMouseEnter` with `ReactEvent.Mouse.t`. Using only types adds no JavaScript import, and `react-dom` is an optional peer of `@rescript/react-dom`, so native apps neither bundle nor install `react-dom`. The compiler's `JsxEvent` and `JsxDOM` are not an alternative: ReScript 13 removes them.

Apps that see `The module or file ReactDOM can't be found` reported inside `node_modules/<library>` need a version of that library that has made this change.

### Versions

| @rescript/react | ReScript                           | ReactJS | Documentation                                                     |
| --------------- | ---------------------------------- | ------- | ----------------------------------------------------------------- |
| 0.16.x          | 13.0+                              | 19      |                                                                   |
| 0.15.x          | 12.0+                              | 19      |                                                                   |
| 0.14.x          | 11.0+ (JSX4 + uncurried mode only) | 19      |                                                                   |
| 0.12.x, 0.13.x  | 11.0+                              | 18      | [Link](https://rescript-lang.org/docs/react/latest/introduction)  |
| 0.11.0          | 10.1                               | 18      | [Link](https://rescript-lang.org/docs/react/v0.11.0/introduction) |
| 0.10.3          | 8.3                                | 16.8.1+ | [Link](https://rescript-lang.org/docs/react/v0.10.0/introduction) |

All packages in this repository are versioned and released together.

### Development

The packages live in [`packages/`](packages) and are managed with npm workspaces. The root `rescript.json` is a ReScript monorepo root that builds all of them. Until ReScript 13.0.0-alpha.8 is on npm, `rescript` is installed from a [pkg.pr.new](https://pkg.pr.new) build of [rescript-lang/rescript#9615](https://github.com/rescript-lang/rescript/pull/9615), which async components need. To try the packages in an app before then, install both the compiler and its runtime from there, since npm and pnpm look for the `@rescript/runtime` peer dependency on npm otherwise:

```sh
npm install https://pkg.pr.new/rescript@36a9096 https://pkg.pr.new/rescript-lang/rescript/@rescript/runtime@36a9096
```

To work on this repository:

```sh
npm install

# Builds all packages
npm run build

# Starts the ReScript compiler in watch mode
npm start
```

### Releasing

1. Set the same `version` in every `packages/*/package.json` (e.g. `npm version <version> --workspaces --no-git-tag-version`). Make sure the `@rescript/react` peer dependency range in `@rescript/react-dom` and `@rescript/browser-router` accepts the new version (a `^0.x` range does not cover the next minor), then run `npm install` to update `package-lock.json`.
2. Update [`CHANGELOG.md`](CHANGELOG.md).
3. Push a `vX.Y.Z` (or `vX.Y.Z-prerelease`) tag. Before publishing anything, CI checks that the tag matches every package version and that every package already exists on npm. It then publishes all packages that aren't published yet, prereleases with the `next` dist-tag.

Packages are published with [npm trusted publishing](https://docs.npmjs.com/trusted-publishers), which cannot create a new package. When a package is added to this repository (as `@rescript/react-dom` and `@rescript/browser-router` were in `0.16.0-beta.2`), a maintainer has to do this once before tagging:

1. Publish its first version by hand, e.g. `npm publish --workspace packages/react-dom --access public --tag next`. The registry also points `latest` at a package's first version; move it with `npm dist-tag` if needed.
2. Configure a trusted publisher for it on npmjs.com (repository `rescript-lang/rescript-react`, workflow `publish.yml`).

CI skips versions that are already on npm, so publishing the release version by hand is fine.

### Acknowledgements

This project is the next evolution of the original [reason-react](https://github.com/reasonml/reason-react) bindings.
