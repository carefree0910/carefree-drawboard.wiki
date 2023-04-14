> 🚧🚧 WIP 🚧🚧. If you encountered any problems, feel free to open an issue/a discussion!

The best way to get started is probably going for the [examples](https://github.com/carefree0910/carefree-drawboard/tree/dev/examples), especially the [Stable Diffusion](https://github.com/carefree0910/carefree-drawboard/tree/dev/examples/stable_diffusion) example. However, if you want a step-by-step guidance, this is the right place to go!

# Installation

`carefree-drawboard` 🎨 requires the following to get started:

* Python 3.8+
* [Node.js 12.22.0+](https://nodejs.org/en/)

```bash
pip install carefree-drawboard
npm install --global yarn
```

# Your first `carefree-drawboard` 🎨 App

Create a folder (e.g., `my_fancy_app`) wherever you like, get into it, and run

```bash
cfdraw init
```

> When you run this command for the first time, we will use `yarn` to install the JavaScript dependencies for you, which may be quite slow!

This command will write two files to your folder (`my_fancy_app`). After which you can run the app in development mode:

```bash
cfdraw run
```

And you should see your app running at http://localhost:5123. Now you can play with the generated `app.py` file and see warm reload (yeah, not hot enough because we rely on the `reload` provided by `uvicorn` 🤣).

> Notice that the generated template implements a Gaussian Blur plugin, which requires an image to pop up. You can upload an image either by dropping on directly to the drawboard 🎨, or by clicking the `Plus` button at the top right corner and select `Upload Image`.

# Adjust Styles

Styles are maintained under the `settings` property, which should return an `IPluginSettings` instance. The easiest and (maybe) also the most important thing we need to do is assigning a nice-looking icon to our plugin. We can achieve this by specifying an `src` argument to the returned `IPluginSettings` instance:

```python
class Plugin(IHttpFieldsPlugin):
    @property
    def settings(self) -> IPluginSettings:
        return IPluginSettings(
            src="..."
            ...
```

Here, the `src` should be a url of the desired image. If you don't have one in hand, you may try use [this one](https://ailab-huawei-cdn.nolibox.com/upload/images/c60613dcaf514975a211a75535a5b81b.png).

After saving the modifications, you should be able to see the icon of your plugin changes, cool!

> You can play with other fields in `IPluginSettings` to see what will happen!

