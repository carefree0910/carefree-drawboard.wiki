# 🚨🚨 This section requires writing `React` codes! 🚨🚨

# Create plugins for `Python`

Although the `PythonHttpFieldsPlugin` can handle most of the situations, we may still need to customize some plugins for special needs (e.g., a `PythonSocketFieldsPlugin` that I'm planning to introduce in the future). Here's a brief introduction on how you can build your own `Python` accessible plugin:

1. Define data interface. It is generally recommended to add it to the end of the `// plugin` section in the `src/schema/_python.ts` file, and the data interface must `extends IPythonPlugin`, and only fields in `pluginInfo` are allowed to be added. Taking `IPythonHttpQAPlugin` in that file as an example:

```ts
export interface IPythonHttpQAPlugin extends IPythonPlugin {
  pluginInfo: IPythonPluginInfo & {
    initialText: string;
  };
}
```

2. Complete the types in the `.web/src/schema/plugins.ts` file:
* In `allAvailablePythonPlugins`, add the name of the new component `{name}`.
* In `IPluginProps`, add a key-value pair, where the key is the `{name}` defined above, and the value is the data interface defined in step 1. Here's an example:

```ts
export interface IPluginProps {
  // python plugins
  ...;
  "_python.httpQA": IPythonHttpQAPlugin;
}
```

3. Create a new file (`{file}`) in `.web/src/plugins/_python` to write the component. Once done, register it with the `factory`:

```ts
import { observer } from "mobx-react-lite";

const MyPlugin = (props) => {...}

// `false` here will help you check whether the `name` is duplicated
drawboardPluginFactory.registerPython({name}, false)(observer(MyPlugin));
```

> Note that the `{name}` here must match the `{name}` defined in step 2.

Also, `export` the corresponding component in `.web/src/plugins/index.tsx`:

```ts
export * from "./_python/{file}";
```

> If not `export`ed, the `register` logic will not be triggered.

4. Provide the Chinese and English names of the plugin in `.web/src/lang/plugins.ts`.

> Feel free to use both Chinese / both English!

5. Goto `cfdraw/schema/plugins.py` and:
* Add an enumeration item in the `PluginType` at the beginning of the file.
* Define an interface that inherits from `IPluginInfo` at the end of the file (better with a short comment) to align with the fields added in step 1. Here's an example:

```python
class IHttpQAPluginInfo(IPluginInfo):
    initialText: str = Field(
        ...,
        description="The initial text to be displayed in the text area",
    )
```

6. Goto `cfdraw/schema/plugins.py` and add a corresponding enumeration item in the `PluginType` at the beginning of the file.
7. Goto `cfdraw/plugins/base.py`, define a binding that inherits the corresponding base at the end of the file, and add it to `__all__`.
8. Now you can use a declarative way to apply the corresponding component to the drawboard 🎨 anywhere you like:

```python
from cfdraw import *

class HttpHelloQAPlugin(IHttpPlugin):
    @property
    def type(self) -> PluginType:
        return PluginType.HTTP_QA

    @property
    def settings(self) -> IPluginSettings:
        return IPluginSettings(
            w=500,
            h=200,
            nodeConstraint=NodeConstraints.NONE,
            pivot=PivotType.CENTER,
            pluginInfo=IHttpQAPluginInfo(initialText="Hello, world!"),
        )

    async def process(self, data: IPluginRequest) -> str:
        return f"Hello, {data.extraData['text']}!"
```


# Create plugins in `React`

Sometimes we want more control on the drawboard 🎨, and that's where (internal) `React` plugins come to rescue. Here's a brief introduction on how you can build your own `React` plugin:

1. Define types. In `.web/src/schema/plugins.ts`:
* In `allAvailablePlugins`, add the name of the new component `{name}`.
* In `IPluginProps`, add the data interface corresponding to the new component. The data interface must `extends IPlugin`, and only fields in `pluginInfo` are allowed to be added.

> Generally speaking, internal plugins in `React` do not need additional data interfaces because these plugins usually do one specific thing. Therefore, it may be more reasonable to manage data directly using things like store.

2. Create a new file (`{file}`) in `.web/src/plugins` to write the component. Once done, register it with the `factory`:

```ts
import { observer } from "mobx-react-lite";

const MyPlugin = (props) => {...}

// `false` here will help you check whether the `name` is duplicated
drawboardPluginFactory.registerPython({name}, false)(observer(MyPlugin));
```

> Note that the `{name}` here must match the `{name}` added in step 1.

Also, `export` the corresponding component in `.web/src/plugins/index.tsx`:

```ts
export * from "./{file}";
```

> If not `export`ed, the `register` logic will not be triggered.

3. Provide the Chinese and English names of the plugin in `.web/src/lang/plugins.ts`.

> Feel free to use both Chinese / both English!

4. Use a declarative way to create the corresponding plugin in `reactPluginSettings` (locates at `.web/src/_settings.ts`):

```ts
{
  type: "project",
  props: {
    offsetY: 64,
    nodeConstraint: "none",
    renderInfo: {
      w: 300,
      h: 400,
      pivot: "rt",
      follow: false,
    },
    pluginInfo: {},
  },
}
```

> * Although plugins can be created repeatedly, as mentioned earlier, internal plugins in `React` usually do one specific thing. Therefore, there is generally no need to create them repeatedly.
> * However, in some special cases, such as using this drawboard-plugin 🎨 system to build a game, some repetitive logics (such as the NPC logics) can be managed in the corresponding plugins.
