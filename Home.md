Welcome to the material wiki!

## Comments on RenderStoredChild

For complex applications with multiple components, beyond the demo applications demonstrated in the
vecty repository, some understanding of the rendering process is required. Rendering converts
`vecty.Component`s  to `vecty.*HTML` recursively, then reconciles that `vecty.*HTML` with the dom.
Reconciliation matches existing dom nodes with `vecty.*HTML`, removes those that are present in the
dom but not in the `vecty.*HTML`, inserts those that are present in the `vecty.*HTML` but not in the
dom, and updates those that are present in both.

The principle rule in this process is that `vecty.*HTML` must not be presented more than once to vecty.
In practice, this means that `vecty.*HTML` cannot be stored in any global variable. However, material
provides an exception: `vecty.*HTML` can be stored in material `vecty.Component`s, provided that such
`vecty.*HTML` is not updated. If further updates are required, then a `vecty.Component` must be passed.