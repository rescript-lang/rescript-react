# Changelog

> **Tags:**
>
> - :boom: [Breaking Change]
> - :eyeglasses: [Spec Compliance]
> - :rocket: [New Feature]
> - :bug: [Bug Fix]
> - :memo: [Documentation]
> - :house: [Internal]
> - :nail_care: [Polish]

## Unreleased

#### :bug: Bug Fix

- `ReactEvent.Transition.propertyName`, `pseudoElement` and `elapsedTime` no longer return `undefined` in `onTransitionStart`, `onTransitionRun` and `onTransitionCancel` handlers.

#### :memo: Documentation

- Documented that `currentTarget` is only set while the event handler runs, and that `ReactEvent.Toggle.oldState` and `newState` need a browser that dispatches a `ToggleEvent`.

## 0.16.0-beta.2

#### :boom: Breaking Change

- Requires ReScript 13.0.0-alpha.8 or newer.
- Split the bindings into three packages. Module names are unchanged, but the modules now ship in different packages:
  - `@rescript/react`: `React`, `RescriptReactErrorBoundary`, and the new `ReactSyntheticEvent`. It no longer depends on `react-dom`.
  - `@rescript/react-dom`: `ReactDOM`, `ReactDOMServer`, `ReactDOMStatic`, `ReactDOMStyle`, `ReactEvent`, `ReactTestUtils`, and the new `ReactDOMTypes`, `ReactDOMProps` and `ReactDOMStyleProps`. Required for lowercase JSX elements (`<div>`, …). Apart from the type changes below, the existing `ReactEvent` API is unchanged.
  - `@rescript/browser-router`: `RescriptReactRouter`.

  To migrate, install `@rescript/react-dom` and/or `@rescript/browser-router` alongside `@rescript/react`, add them to `dependencies` in `rescript.json`, and upgrade all three packages together. `@rescript/react` must be at least `0.16.0-beta.2`, since older versions contain the same modules.

  Libraries that use lowercase JSX or any of the moved modules must add `@rescript/react-dom` (and/or `@rescript/browser-router`) to their own `rescript.json` `dependencies` and `package.json` `peerDependencies`. An app cannot do this for its dependencies. This includes libraries that only use React DOM's types, like React Native bindings that type react-native-web props with `ReactEvent.Mouse.t`.

  `react-dom` is an optional peer dependency of `@rescript/react-dom`, so npm no longer installs it automatically: web apps must list it in their own dependencies. React Native apps that get `@rescript/react-dom` through a library don't get `react-dom`.

- The element and component types, the event types, the host element props and the style record are now defined by the packages instead of aliasing the compiler's `Jsx`, `JsxEvent`, `JsxDOM` and `JsxDOMStyle` modules, which ReScript 13 removes. Code that names them must switch: `Jsx.element`, `Jsx.component`, `Jsx.componentLike` and the functions in `Jsx` → the same names in `React`, `JsxEvent.X.t` → `ReactEvent.X.t`, `JsxEvent.synthetic` → `ReactEvent.synthetic` (or `ReactSyntheticEvent.synthetic` for the events of other renderers), `JsxDOM.domProps` → `ReactDOM.domProps`, `JsxDOM.domRef` → `ReactDOM.domRef`, `JsxDOM.style` / `JsxDOMStyle.t` → `ReactDOM.Style.t`, and `JsxDOM.popover` / `JsxDOM.popoverTargetAction` → `ReactDOM.popover` / `ReactDOM.popoverTargetAction`. The records are defined in the new `ReactDOMProps` and `ReactDOMStyleProps` modules, so `open ReactDOM` and `open ReactDOM.Style` still don't bring their labels into scope. `ReactDOM` doesn't re-export the popover constructors: write them unqualified where the type is known (`popover=Auto`), or as `ReactDOMProps.Auto`.
- The bindings no longer use open objects (`{..}`) or the compiler's `Dom` module, which ReScript 13 also removes, for DOM values. `@rescript/react-dom` declares the DOM classes it refers to in the new `ReactDOMTypes`, with `@instanceOf`:
  - `Dom.element` → `ReactDOM.element`, and `Dom.eventTarget`, `Dom.window`, … → `ReactDOMTypes.eventTarget`, `ReactDOMTypes.window`, …. For classes that `ReactDOMTypes` doesn't declare, such as `Dom.htmlElement`, use your DOM binding's type or declare the class, e.g. `@instanceOf("HTMLElement") type htmlElement = private ReactDOM.element`. After `open ReactDOM`, write `React.element` for React elements.
  - In `ReactEvent`, `target` and `relatedTarget` return an `eventTarget`, `currentTarget` an `element`, `clipboardData` a `dataTransfer`, the touch lists a `touchList`, and `nativeEvent` the class of the native event, e.g. `mouseEvent` in `ReactEvent.Mouse`. `ReactEvent.Form.target(event)["value"]` no longer compiles: coerce the target to your DOM binding's type, or bind the field with `@get external value: ReactDOMTypes.eventTarget => string = "value"`.
  - `ReactEvent.UI.view`, `ReactEvent.UI.detail` and `ReactEvent.Pointer.view` return an `option`, since some events don't have them. `ReactEvent.Pointer.pointerId` returns an `int`.
- The host element props now match the last version of the compiler's `JsxDOM`, so the deprecated `begin_`, `end_` and `to_` props are removed. Use `begin`, `end` and `to`.

#### :rocket: New Feature

- DOM values can be used with any DOM binding that declares its types with `@instanceOf` and states their superclasses, without a dependency between the two: `:>` converts between two declarations of a class, e.g. `(event->ReactEvent.Mouse.currentTarget :> DOM.element)` or `ReactDOM.createPortal(children, (body :> ReactDOM.element))`. They can also be cases of untagged variants, which check them with `instanceof`.
- Added `ReactSyntheticEvent` to `@rescript/react`: the part of the synthetic event API that React DOM and React Native share (`preventDefault`, `stopPropagation`, `currentTarget`, `nativeEvent`, `timeStamp`, …), usable without depending on React DOM. `ReactEvent` in `@rescript/react-dom` builds on it: `ReactEvent.Synthetic` adds the members that React DOM always sets. The `ReactSyntheticEvent` functions accept the events of every renderer, while the `ReactEvent` functions only accept React DOM's.
- Added the host element props that the compiler's `JsxDOM` gained after 13.0.0-alpha.6: the `on*Capture` handlers, `onCancel`, `onClose`, `onFullscreenChange` and `onFullscreenError` (React 19.3 and later), `onBeforeToggle`, `onToggle`, `onAuxClick`, `onScrollEnd`, `onResize`, `onTransitionStart`, `onTransitionRun` and `onTransitionCancel`. Added `ReactEvent.Toggle` (`oldState`, `newState`, `source`) for the toggle events.

#### :bug: Bug Fix

- `ReactTestUtils.DOM.findBySelector` returns `None` instead of `Some(null)` when nothing matches, and `ReactTestUtils.prepareContainer` no longer throws when the document has no body.

#### :house: Internal

- Moved the repository to an npm workspaces monorepo (`packages/*`) that is built from a ReScript monorepo root.

## 0.16.0-beta.1

#### :boom: Breaking Change

- Requires ReScript 13.0.0-alpha.5 or newer.
- Corrected the `ReactDOM.FormData.append`, `set`, and `has` signatures. The methods now receive the `FormData` value correctly, and `append` and `set` require the value being written. https://github.com/rescript-lang/rescript-react/pull/156
- Corrected `ReactDOM.useFormStatus` to represent non-pending `data`, `method`, and `action` values as nullable. Its action now accepts one `FormData` argument and preserves synchronous and asynchronous results. https://github.com/rescript-lang/rescript-react/pull/161
- Corrected `ReactDOMServer.resumeToPipeableStream` to synchronously return its `pipe` and `abort` controller instead of a promise. https://github.com/rescript-lang/rescript-react/pull/161

#### :bug: Bug Fix

- Use ReScript 13's `%component_identity` primitive for component conversion, fixing interface mismatches for components with generic prop types on ReScript 13.0.0-alpha.5 or newer. https://github.com/rescript-lang/rescript-react/pull/159
- Preserve the complete callback signature returned by `React.useEffectEvent`, including its arguments and return value. https://github.com/rescript-lang/rescript-react/pull/157
- Added the missing `onAllReady`, `onShellReady`, and `onShellError` options to `ReactDOMServer.resumeToPipeableStream`. https://github.com/rescript-lang/rescript-react/pull/161

#### :house: Internal

- Added automated preview-package publishing with pkg.pr.new and npm publishing for release tags. https://github.com/rescript-lang/rescript-react/pull/158 https://github.com/rescript-lang/rescript-react/pull/160

## 0.15.0

#### :boom: Breaking Change

- Requires ReScript 12.0.0 or newer https://github.com/rescript-lang/rescript-react/pull/154

## 0.14.2

#### :rocket: New Feature

- Bindings for React 19.2 APIs. https://github.com/rescript-lang/rescript-react/pull/149

## 0.14.1

#### :rocket: New Feature

- Bindings for React 19.1 API (`captureOwnerStack`). https://github.com/rescript-lang/rescript-react/pull/146

## 0.14.0

#### :nail_care: Polish

- Keep `useTransition` backward compatibility and add `startTransition`. https://github.com/rescript-lang/rescript-react/pull/142

## 0.14.0-rc.1

#### :rocket: New Feature

- Bindings for new React 19 APIs. https://github.com/rescript-lang/rescript-react/pull/133

#### :boom: Breaking Change

- Bumped React peer dependency to 19.0. https://github.com/rescript-lang/rescript-react/pull/139
- Removed legacy JSX v3 modules and deprecated functions. https://github.com/rescript-lang/rescript-react/pull/129
- Removed support for curried mode. https://github.com/rescript-lang/rescript-react/pull/131

## 0.13.1

#### :boom: Breaking Change

- Deprecate JSX 3. https://github.com/rescript-lang/rescript-react/pull/120
- Deprecate ReactDOMStyle.make. https://github.com/rescript-lang/rescript-react/pull/127

#### :nail_care: Polish

- ReScriptReactRouter: get rid of pipe last. https://github.com/rescript-lang/rescript-react/pull/126

## 0.13.0

#### :boom: Breaking Change

- Replace usages of `%external` by binding to `globalThis`. This is to support upcoming ReScript 12 versions. For older browsers, it may be necessary to polyfill `globalThis`.

#### :bug: Bug Fix

- Remove hardcoded `require` so it works in both common js and ES module modes. (https://github.com/rescript-lang/rescript-react/pull/117)

## 0.12.2

- Fix incorrect usage of `@uncurry`.
- bsconfig.json -> rescript.json.

## 0.12.1

- Undeprecate numbered hooks for a smoother upgrading experience.

## 0.12.0

- Requires ReScript 11.0.0 or newer.

## 0.12.0-alpha.3

#### :boom: Breaking Change

- Deprecated use\*N functions in favor of changing the signature of the main hook function.
  - For example, useEffect instead of useEffectN e.g. `useEffect3(f, (a, b, c))` -> `useEffect(f, (a, b, c))`
  - The affected hooks include `useEffect`, `useLayoutEffect`, `useCallback`, `useMemo`, `useImperativeHandle`, `useInsertionEffect`
  - With this change, it is now possible to pass any value as the second argument `'deps`. In case you pass an invalid value, you will get a warning from React at runtime. You should be using one of the following values for the dependency array:
    - 0 dependencies: `[]`
    - 1 dependency: `[a]`
    - more than 1 dependency: `(a, b, ...)`
- For calling `useEffect`, `useLayoutEffect` etc. _without_ a dependency array (meaning that the effect is executed on every render), there are now separate bindings `useEffectOnEveryRender`, `useLayoutEffectOnEveryRender` etc.

## 0.12.0-alpha.2

#### :rocket: New Feature

- Added `React.lazy_`.

#### :boom: Breaking Change

- Requires ReScript 11.0.0-alpha.6 or newer.

#### :bug: Bug Fix

- Fixed children type for `Fragment`, `StrictMode` and `Suspense`.

#### :nail_care: Polish

- Removed experimental `SuspenseList` component.

## 0.12.0-alpha.1

#### :rocket: New Feature

- Compatibility with ReScript 11 uncurried mode.
- Added `gap` prop to `ReactDOMStyle.make`.

#### :boom: Breaking Change

- Removed `React.callback` type.

#### :bug: Bug Fix

- Updated `React_V3` compatibility module to define record field `current` for `ref`.

## 0.11.0

No changes compared to rc.3.

## 0.11.0-rc.3

- Changed `React.jsxKeyed(s)`, `ReactDOM.jsxKeyed(s)` having key as optional argument.
- Changed `React.fragmentProps` children field to optional.
- Removed the helper functions for JSX v4 from `React.res`.
- Made `React.component` conversion function zero cost.

## 0.11.0-rc.2

- Fixed JSX PPX V3 backward compatibility.

## 0.11.0-rc.1

- Added React 18 bindings.
- Added binding for `React.isValidElement`.
- Added backgroundFilter prop in `ReactDOMStyle`.
- Relaxed React version requirement to v18.0.0+.
- `ReactDOM.domProps` is now an alias for `JsxDOM.domProps` (defined in the compiler repo)
- Deprecated types `ReactDOM.props`, `ReactDOM.Props.props`, `ReactDOM.Props.domProps`.
- Deprecated `ReactDOM.stringToComponent`.

## 0.11.0-alpha.1

- `RescriptReactErrorBoundary` component now implemented using `@react.component`, so it is compatible with JSX V4.
- `ReactV3` module added for backward compatibility to JSX V3. See [the V3 compatibility mode](https://github.com/rescript-lang/syntax/blob/master/cli/JSXV4.md)
- Fixed `react-dom/server` and `react-dom/test-utils` imports.
- Fixed `createRoot` bindings.
- Added `Keyboard.code` binding.
- Renamed `Changes.md` to `CHANGELOG.md` to align with the rescript-compiler repo.

**Breaking:**

- **IMPORTANT** The `React` module has been modified in a breaking way to support the new JSX PPX V4.

- Removed the deprecation attribute from apis of the new jsx transform (introduced in React v17).

- New version requirements:

  - ReScript compiler V10.1+
  - ReactJS v18.2.0+

## v0.10.3

- Temporarily remove peerDependency for bs-platform, so we can gracefully do the transition to our new `rescript` package

## v0.10.2

- Added `.js` extension to externals to comply to ES6 module conventions
- Bump peerDependencies versions

## v0.10.1

This is the initial version of `rescript-react`, a port of `reason-react@0.9` that will be almost equivalent, except for a few long needed minor breaking changes.

It is intended to be used with our newest ReScript React-JSX transformations (> JSX v3) and React v16.8.

For history on previous evolution of the code, check out the original [reason-react history](https://github.com/reasonml/reason-react/blob/master/HISTORY.md)

**Breaking:**

- **IMPORTANT:** Currently, old third-party packages that are still dependent on `reason-react` will not mix with other `@rescript/react` based code due to a build system problem. Which means that every third-party dependency needs to be upgraded to `@rescript/react` first to make it compatible. See [this forum discussion](https://forum.rescript-lang.org/t/discussion-reason-react-rescript-react-migration-path/1086) for more details.

- Removed legacy modules ("record api"):

  - `ReasonReactCompat`
  - `ReactDOMServerRe`
  - `ReactEventRe`
  - `ReasonReactOptimizedCreateClass`

- Renamed existing modules:

  - `ReasonReactErrorBoundary` -> `RescriptReactErrorBoundary`
  - `ReasonReactRouter` -> `RescriptReactRouter`
  - (Note: Usually the two only valid styles would be `ReScript` or `rescript`, the latter being the version for technical writing. We are using `Rescript` here, since it is essentially the capitalized version of `rescript`)

- Removed all functionality from `ReasonReact` and `ReactDOMRe` that is not needed for react-jsx v3 compatibility
- Moved `React.SuspenseList` to `React.Experimental.SuspenseList` to be more consistent with our Experimental features

**Misc:**

- Renamed `HISTORY.md` to `Changes.md` (aligning with other core projects, like genType)
