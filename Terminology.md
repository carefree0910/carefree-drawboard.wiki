# `Node`

Every object on the drawboard is a `Node`. Typical `Node`s are:
* `ImageNode`, which represents an image.
* `TextNode`, which represents a piece of text.
* `PathNode`, which represents the path you draw (with the help of the [`Brush`](https://github.com/carefree0910/carefree-drawboard/wiki/Features#sketch) plugin) on the drawboard 🎨.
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

# `meta`

`meta` is an important design in `carefree-drawboard` 🎨. It not only contains the necessary parameters to construct every `Node`, but also records where did every `Node` 'comes from'.

Typical meta looks like:

```json
{
  "type": "python.httpFields",
  "data": {
    "identifier": "blur",
    "parameters": {
      "size": 3
    },
    "response": {
      "type": "image",
      "value": {
        "w": 512,
        "h": 512,
        "url": "http://localhost:8123/.images/7a0c03ee49826346d8a14d286a47bec4.png"
      }
    },
    "duration": 0.255584716796875,
    "from": {
      "type": "upload",
      "data": {
        "w": 512,
        "h": 512,
        "url": "http://localhost:8123/.images/15f6953b5392bd6970bafd1e7a30641e.png",
        "isDrag": false,
        "timestamp": 1681536118280
      }
    },
    "timestamp": 1681536121263
  }
}
```

As you can see, there's a `from` field in `data`, which represents the `Node`'s 'origin'. In this case, the `Node` is blurred from an image uploaded by the user.

It's worth mentioning that the ability to trace every `Node`'s history is essential for:
* Knowing exactly how every beautiful creation is generated step by step, thus make it possible to re-use some of the steps to create new ones.
* Much more potential possibilities, such as making [Games](https://github.com/carefree0910/carefree-drawboard/wiki/Brainstorm-%F0%9F%A7%A0#games) with it.

To illustrate the most basic usage of `meta`, our internal `Meta` plugin (locates at `cfdraw/.web/src/plugins/MetaPlugin.tsx`) can show you the simplified 'history' of each `Node`:

![image](https://user-images.githubusercontent.com/15677328/233593425-61f3ee3d-0148-4cf9-960d-6676e76576ac.png)

# Definition

In `carefree-drawboard` 🎨, a 'Definition' is often a key-value pair, which represents a parameter used in a [`PythonHttpFieldsPlugin`](https://github.com/carefree0910/carefree-drawboard/wiki/PythonHttpFieldsPlugin) (or also in `PythonSocketFieldsPlugin` in the future). Its key represents the parameter's name, and its value is an [`IFieldDefinition`](https://github.com/carefree0910/carefree-drawboard/wiki/PythonHttpFieldsPlugin#ifielddefinition).

> See [`PythonHttpFieldsPlugin`](https://github.com/carefree0910/carefree-drawboard/wiki/PythonHttpFieldsPlugin) for more details.