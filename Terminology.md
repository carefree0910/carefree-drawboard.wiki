# `Node`

Every object on the drawboard is a `Node`. Typical `Node`s are:
* `ImageNode`, which represents an image.
* `TextNode`, which represents a piece of text.
* `Group`, which represents a group of `Node`.

## `SingleNode`

In the context of `carefree-drawboard` 🎨, a `SingleNode` represents one single `Node` which is not a `Group`. Which means:
* Multiple `Node`s is NOT `SingleNode`.
* `ImageNode` is `SingleNode`.
* `TextNode` is `SingleNode`.
* `Group` is NOT `SingleNode`.

# `Pivot`

`Pivot` is an important concept when we need to position our plugins. All supported `Pivot`s are:

* `lt`: left top corner.
* `top`: top center.
* `rt`: right top corner.
* `left`: middle left.
* `center`: middle center.
* `right`: middle right.
* `lb`: left bottom corner.
* `bottom`: bottom center.
* `rb`: right bottom corner.

# Definition

In `carefree-drawboard` 🎨, a 'Definition' is often a key-value pair, which represents a parameter used in a [`PythonHttpFieldsPlugin`](https://github.com/carefree0910/carefree-drawboard/wiki/PythonHttpFieldsPlugin) (or also in `PythonSocketFieldsPlugin` in the future). Its key represents the parameter's name, and its value is an [`IFieldDefinition`](https://github.com/carefree0910/carefree-drawboard/wiki/PythonHttpFieldsPlugin#ifielddefinition).

> See [`PythonHttpFieldsPlugin`](https://github.com/carefree0910/carefree-drawboard/wiki/PythonHttpFieldsPlugin) for more details.