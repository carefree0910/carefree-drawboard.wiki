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
  "type": "python.fields",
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
        "url": "http://localhost:8123/.images/23570666906718eeb8c1fa2da20275de.png"
      }
    },
    "elapsedTimes": {
      "createTime": 1682397542.9439876,
      "startTime": 1682397542.9439876,
      "endTime": 1682397543.0616572,
      "pending": 0,
      "executing": 0.11766958236694336,
      "total": 0.11766958236694336
    },
    "from": {
      "type": "upload",
      "data": {
        "w": 512,
        "h": 512,
        "url": "http://localhost:8123/.images/9da5f2d8137b42a943213c99dd1a1411.png",
        "isDrag": false,
        "alias": "upload.233880267",
        "elapsedTimes": {
          "endTime": 1682397540616
        }
      }
    },
    "alias": "python.fields.blur.-363986496"
  }
}
```

As you can see, there's a `from` field in `data`, which represents the `Node`'s 'origin'. In this case, the `Node` is blurred from an image uploaded by the user.

It's worth mentioning that the ability to trace every `Node`'s history is essential for:
* Knowing exactly how every beautiful creation is generated step by step, thus make it possible to re-use some of the steps to create new ones.
* Much more potential possibilities, such as making [Games](https://github.com/carefree0910/carefree-drawboard/wiki/Brainstorm-%F0%9F%A7%A0#games) with it.

To illustrate the most basic usage of `meta`, our internal `Meta` plugin (locates at `cfdraw/.web/src/plugins/MetaPlugin.tsx`) can show you the simplified 'history' of each `Node`:

![image](https://user-images.githubusercontent.com/15677328/233593425-61f3ee3d-0148-4cf9-960d-6676e76576ac.png)

## `elapsedTimes`

If you are using the [`PythonFieldsPlugin`](https://github.com/carefree0910/carefree-drawboard/wiki/PythonFieldsPlugin) or its derivatives, you will find an `elapsedTimes` field in the `meta` data of the result `Node`s:

```json
{
  "type": "python.fields",
  "data": {
    "elapsedTimes": {
      "createTime": 1682397542.9439876,
      "startTime": 1682397542.9439876,
      "endTime": 1682397543.0616572,
      "pending": 0,
      "executing": 0.11766958236694336,
      "total": 0.11766958236694336
    }
  }
}
```

* `createTime`: timestamp that you create/submit the task.
* `startTime`: timestamp that the task starts.
* `endTime`: timestamp that the task ends.
* `pending`: the pending/waiting duration, should be `startTime - createTime`.
* `executing`: the executing duration, should be `endTime - startTime`.
* `total`: total times spend on the task, should be `endTime - createTime`.

With the help of `elapsedTimes`, we can analyze the performance of the plugin, the server, or even analyze the user experience, if needed.

# Definition

In `carefree-drawboard` 🎨, a 'Definition' is often a key-value pair, which represents a parameter used in a [`PythonFieldsPlugin`](https://github.com/carefree0910/carefree-drawboard/wiki/PythonFieldsPlugin). Its key represents the parameter's name, and its value is an [`IFieldDefinition`](https://github.com/carefree0910/carefree-drawboard/wiki/PythonFieldsPlugin#ifielddefinition).

> See [`PythonFieldsPlugin`](https://github.com/carefree0910/carefree-drawboard/wiki/PythonFieldsPlugin) for more details.