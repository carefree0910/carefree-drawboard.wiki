Currently, the most commonly used plugin should be the `PythonHttpFieldsPlugin`. It assumes that:

* After user clicks it, it pops up a panel (or a modal, depends on the `useModal` argument) with several input fields.
* Each field should be one of the pre-defined fields, so we can render some nice components for you with just a few setups.

> This paradigm is already powerful enough to handle complicated applications such as the famous [Stable Diffusion](https://github.com/carefree0910/carefree-drawboard/tree/dev/examples/stable_diffusion)!

In `Python`, we can access to this plugin with the pre-defined `IHttpFieldsPlugin` binding. Here's a brief template of it:

```python
from cfdraw import *

class MyFancyPlugin(IHttpFieldsPlugin):
    @property
    def settings(self) -> IPluginSettings:
        return IPluginSettings(
            w=200,
            h=100,
            nodeConstraint=NodeConstraints.IMAGE,
            pivot=PivotType.RT,
            follow=True,
            pluginInfo=IHttpFieldsPluginInfo(definitions={}),
        )

    def process(self, data: IHttpPluginRequest) -> Image.Image:
        return self.load_image(data.nodeData.src).convert("L")
```

As we can see, there are only two methods that we need to implement for each plugin: the `settings` property (which is used to write styles) and the `process` method (which is used to write logics. Here are some detailed explanations on the `settings` property:

* `w`, `h`: the width and height of the expanded panel.
> If we need to specify the button's wh, we can use `iconW` and `iconH`.
* `nodeConstraint`: control whether this plugin will be displayed. By specifying `NodeConstraints.IMAGE`, it means that this plugin will only occur when an `ImageNode` is selected.
> See [`Node`](https://github.com/carefree0910/carefree-drawboard/wiki/Terminology#node) and [`Plugin Positioning`](https://github.com/carefree0910/carefree-drawboard/wiki/Plugin-Positioning) for more details.
* `pivot`, `follow`: positioning settings of this plugin.
> See [`Pivot`](https://github.com/carefree0910/carefree-drawboard/wiki/Terminology#pivot) and [`Plugin Positioning`](https://github.com/carefree0910/carefree-drawboard/wiki/Plugin-Positioning) for more details.
* `pluginInfo`: specify some behaviors of the expanded panel.
> See [`IHttpFieldsPluginInfo`](#IHttpFieldsPluginInfo) for more details.

And some detailed explanations on the `process` method:

* The incoming argument, `data`, contains all necessary information from the drawboard 🎨. There are two common properties that you may need:
    * `nodeData`, it is an [`INodeData`](#INodeData) instance.
    * `extraData`, it is a `dict` that aligns to the `definitions` field defined in the [`IHttpFieldsPluginInfo`](#IHttpFieldsPluginInfo).
* The `load_image` is a build-in method that can load a `PIL.Image` for further processing.
> We will add more build-in methods in the future based on your needs!
* The `process` method can directly return an `str`, or a `PIL.Image`, or a `list` of them. This is because some `Middleware` in `carefree-drawboard` 🎨 will convert them to the data structure we actually need.
> See [Middleware](https://github.com/carefree0910/carefree-drawboard/wiki/Middleware) for more details.

# `IHttpFieldsPluginInfo`

# `IFieldDefinition`

# `INodeData`

> Codes are worth thousands of words!

```python
class INodeData(BaseModel):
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
        description="Image url of the node, will be `None` if the node is not an image node",
    )
```
