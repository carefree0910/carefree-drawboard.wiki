This page will explain some of the implementation details of `carefree-drawboard` 🎨.

# `PythonFieldsPlugin`

Currently, the most commonly used plugin should be the `PythonFieldsPlugin`. It assumes that:

* After user clicks it, it pops up a panel (or a modal, depends on the `useModal` argument) with several input fields.
* Each field should be one of the pre-defined fields, so we can render some nice components for you with just a few setups.

> This paradigm is already powerful enough to handle complicated applications such as the famous [Stable Diffusion](https://github.com/carefree0910/carefree-drawboard/tree/dev/examples/stable_diffusion)!

In `Python`, we can access to this plugin with the pre-defined `IFieldsPlugin` binding. Here's a brief template of it:

```python
from cfdraw import *

class MyFancyPlugin(IFieldsPlugin):
    @property
    def settings(self) -> IPluginSettings:
        return IPluginSettings(
            w=200,
            h=100,
            nodeConstraint=NodeConstraints.IMAGE,
            pivot=PivotType.RT,
            follow=True,
            pluginInfo=IFieldsPluginInfo(definitions={}),
        )

    async def process(self, data: ISocketRequest) -> Image.Image:
        image = await self.load_image(data.nodeData.src)
        return image.convert("L")
```

As we can see, there are only two methods that we need to implement for each plugin: the `settings` property (which is used to write styles) and the `process` method (which is used to write logics). Here are some detailed explanations on the `settings` property:

* `w`, `h`: the width and height of the expanded panel.
> If we need to specify the button's wh, we can use `iconW` and `iconH`.
* `nodeConstraint`: control whether this plugin will be displayed. By specifying `NodeConstraints.IMAGE`, it means that this plugin will only occur when an `ImageNode` is selected.
> See [`Node`](https://github.com/carefree0910/carefree-drawboard/wiki/Terminology#node) and [`Plugin Positioning`](#plugin-positioning) for more details.
* `pivot`, `follow`: positioning settings of this plugin.
> See [`Pivot`](https://github.com/carefree0910/carefree-drawboard/wiki/Terminology#pivot) and [`Plugin Positioning`](#plugin-positioning) for more details.
* `pluginInfo`: specify some behaviors of the expanded panel.
> See [`IFieldsPluginInfo`](#IFieldsPluginInfo) for more details.

Apart from the above fields, there are also some other useful fields that we can use to customize the styles:

* `src`: should be a url of the icon's image/svg, which will be displayed on the plugin button.
* `tooltip`: should be a short description of your plugin, it will be displayed when user hovers on the plugin button.

> See source codes of [`IPluginSettings`](https://github.com/carefree0910/carefree-drawboard/blob/dev/cfdraw/schema/plugins.py#L77) for more details.

And some detailed explanations on the `process` method:

* The incoming argument, `data`, contains all necessary information from the drawboard 🎨. There are two common properties that you may need:
    * `nodeData`, it is an [`INodeData`](#INodeData) instance.
        * If no nodes are selected, this field will be empty.
        * If multiple nodes are selected, this field will be empty and please use `nodeDataList` instead.
    * `nodeDataList`, it is a list of [`INodeData`](#INodeData) instance.
        * If no nodes are selected, this field will be empty.
        * Please use this field if multiple nodes are selected.
        * If only one node is selected, this field will be empty and please use `nodeData` instead.
    * `extraData`, it is a `dict` that aligns to the `definitions` field defined in the [`IFieldsPluginInfo`](#IFieldsPluginInfo).
* The `load_image` is a build-in async method that can load a `PIL.Image` from `src` for further processing.
> We will add more build-in methods in the future based on your needs!
* The `process` method can directly return an `str`, or a `PIL.Image`, or a `list` of them. This is because some `Middleware` in `carefree-drawboard` 🎨 will convert them to the data structure we actually need.
> See [Middleware](https://github.com/carefree0910/carefree-drawboard/wiki/Middleware) for more details.

## `IFieldsPluginInfo`

### Common `IPluginInfo` Fields

* `retryInterval`: If not None, the plugin will retry in `retryInterval` ms when exception occurred.
* `updateInterval`: If not None, the plugin will be called every `updateInterval` ms.
* `closeOnSubmit`: Whether close the expanded panel when the submit button is clicked.
* `toastOnSubmit`: Whether trigger a toast message when the submit button is clicked.
* `toastMessageOnSubmit`: The message of the toast, only take effect when `toastOnSubmit` is `True`.

### Specific Fields

* `header`: Header of the plugin.
* `definitions`: Field definitions, it is a `Dict[str, IFieldDefinition]`, and is what we customize most.
> See [`IFieldDefinition`](#IFieldDefinition) for more details.
* `numColumns`: Number of columns.

## `IFieldDefinition`

In `carefree-drawboard` 🎨, we pre-defined many input fields so you can utilize them easily by setting up corresponding Definitions. For instance, we can use:

```python
definitions=dict(
    size=INumberField(
        default=3,
        min=1,
        max=10,
        step=1,
        isInt=True,
        label="Size",
    )
)
```

To declare that:

* We need a parameter called `size`, it is a number (`INumberField`).
* Its min value is `1` and its max value is `10`.
* Its default value is `3` and its slider step is `1`. It should also be an integer.
* Let's use `"Size"` as the slider's label.

After which, in the `process` method, we can access to this parameter in the `extraData` field:

```python
async def process(self, data):
    size = data.extraData["size"]
    ...
```

> See [Stable Diffusion](https://github.com/carefree0910/carefree-drawboard/tree/dev/examples/stable_diffusion) example for more details.

### Supported `IFieldDefinition`

* `ITextField`
* `INumberField`
* `ISelectField`
* `IBooleanField`

> More Fields may be supported in the future, see [Roadmap](https://github.com/carefree0910/carefree-drawboard/wiki/Roadmap#features).

## `INodeData`

> Codes are worth thousands of words!

```python
class INodeData(BaseModel):
    """This should align with `INodeData` at `cfdraw/.web/src/schema/_python.ts`"""

    type: Optional[INodeType] = Field(None, description="Type of the node")
    x: Optional[float] = Field(None, description="X of the node")
    y: Optional[float] = Field(None, description="Y of the node")
    w: Optional[float] = Field(None, description="Width of the node")
    h: Optional[float] = Field(None, description="Height of the node")
    transform: Optional[Matrix2D] = Field(
        None,
        description="Transform matrix of the node",
    )
    text: Optional[str] = Field(
        None,
        description="Content of the (text) node, will be `None` if the node is not a text node",
    )
    src: Optional[str] = Field(
        None,
        description="""
Image url of the node, will be `None` if the node is not intended to be converted to image.
> Currently only `ImageNode` and `PathNode` will have this field defined.
""",
    )
    meta: Optional[Dict[str, Any]] = Field(None, description="Meta of the node")
    children: Optional[List["INodeData"]] = Field(
        None,
        "Will be a list of `INodeData` if and only if the node is a `Group` (i.e. `type` == 'group')",
    )
```

# `RequestQueue`

> Source codes: [`cfdraw/app/endpoints/queue.py`](https://github.com/carefree0910/carefree-drawboard/blob/dev/cfdraw/app/endpoints/queue.py).

In order to manage the tasks submitted by users properly, `carefree-drawboard` 🎨 implements `RequestQueue`, which can assign resources to each user in a fair way. In short:

* The `RequestQueue` maintains many `UserRequestQueue`s, and each `UserRequestQueue` holds the tasks submitted by a user.
* The `RequestQueue` run through all the tasks in the following way:
    * If there aren't any tasks in the `RequestQueue`, exit.
    * Otherwise, it calls the `next` method to get the next target task, execute it, and then remove it from the `RequestQueue`.

Here's the core (pseudo) code of the `next` method:

```python
# cfdraw/utils/data_structures.py - QueuesInQueue

def next(self) -> Task | None:
    if self.queues.is_empty:
        return None
    self.cursor %= len(self.queues)
    # get the `UserRequestQueue` at the current cursor
    queue = self.queues.get_index(self.cursor)
    # get the next task in the `UserRequestQueue`.
    # A queue should be first-in-first-out (FIFO), so we use `queue.data.first`
    task = queue.data.first
    if task is None:
        # if the first `task` is `None`, which means the `UserRequestQueue` is not empty,
        # remove the entire `UserRequestQueue` from the `RequestQueue`
        self.queues.remove(queue.key)
        return self.next()
    # otherwise, move the cursor to the next `UserRequestQueue` before returning the `task`
    self.cursor += 1
    return task
```

As you can see, even if a `UserRequestQueue` holds hundreds of tasks, only the first task will be executed, and the `cursor` will move to the next `UserRequestQueue`. This indicates that users can get their tasks done in a more 'even' way.

> * Yes, this is the round-robin scheduling.
>
> * You may also check [this section](https://github.com/carefree0910/carefree-drawboard/wiki/Features#queueing-system) for some demo videos.

# Plugin Positioning

The positioning of the plugins in `carefree-drawboard` 🎨 is relatively simple. We only need to keep three things in mind:

1. Should the plugin always be displayed, or should the plugin be displayed if and only if certain [`Node`](https://github.com/carefree0910/carefree-drawboard/wiki/Terminology#node)(s) are selected?
2. Should the plugin 'follow' the selected [`Node`](https://github.com/carefree0910/carefree-drawboard/wiki/Terminology#node)(s), or should it stick at the edge of the drawboard 🎨?
3. Which [`Pivot`](https://github.com/carefree0910/carefree-drawboard/wiki/Terminology#pivot) should we place our plugin?

These three things correspond to three settings in the `IPluginSettings`: `nodeConstraint`/`nodeConstraintRules`/`nodeConstraintValidator`, `follow` & `pivot`.

Let's show three examples below!

---

```python
dict(
    nodeConstraint=NodeConstraints.IMAGE,
    follow=True,
    pivot=PivotType.RT,
)
```

* The plugin will be displayed if and only if the `ImageNode` is selected.
* The plugin will follow the right top corner of (the bounding box of) the `ImageNode`.

[Demo Video](https://user-images.githubusercontent.com/15677328/231755350-0e805ea4-2977-43ce-9332-6e0cb5528f93.mp4)

---

```python
dict(
    nodeConstraint=NodeConstraints.NONE,
    follow=False,
    pivot=PivotType.RT,
)
```

* The plugin will always be displayed.
* The plugin will be placed at the right top corner of the entire drawboard 🎨.

[Demo Video](https://user-images.githubusercontent.com/15677328/231756113-8f812860-c7af-44da-9afd-17b5f469f7f6.mp4)

---

```python
dict(
    nodeConstraintRules=NodeConstraintRules(
        exactly=[NodeConstraints.IMAGE, NodeConstraints.PATH]
    )
    follow=True,
    pivot=PivotType.RT,
)
```

* The plugin will be displayed if and only if (exactly) an `ImageNode` & a `PathNode` are selected.
* The plugin will follow the right top corner of (the bounding box of) the selected `Node`s.

[Demo Video](https://user-images.githubusercontent.com/15677328/235454904-65a383e8-ef7c-46f8-9e94-fb576b762222.mp4)

---
