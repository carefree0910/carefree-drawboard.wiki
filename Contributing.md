> 🚧🚧 WIP 🚧🚧

Here's a brief guide to help you contribute to `carefree-drawboard` 🎨.

# Installation

It might be necessary to install `carefree-drawboard` 🎨 from source for development purposes. You can do this by cloning the repository and running `pip install -e .` in the root directory of the repository:

```bash
git clone https://github.com/carefree0910/carefree-drawboard.git
cd carefree-drawboard
pip install -e .
```

# Prerequisites

Well, in fact the followings are not actually 'prerequisites', but knowing them will help you understand the system better and improve your contribution experience:

1. The [Design Details](https://github.com/carefree0910/carefree-drawboard/wiki/Design-Philosophy#design-details) of the plugins.
2. The overall [Design Philosophy](https://github.com/carefree0910/carefree-drawboard/wiki/Design-Philosophy).

# `Python` Developers

`carefree-drawboard` 🎨 abstracted out a powerful plugin paradigm that allows you to craft plugins in a declarative way. So, if you are a `Python` developer, the fastest way to contribute is to write specific plugins in a single file `app.py` (e.g., some fancy `StableDiffusion` plugins, see [this](https://github.com/carefree0910/carefree-drawboard/tree/dev/examples/stable_diffusion), [this](https://github.com/carefree0910/carefree-drawboard/tree/dev/examples/caption_and_diffusion), [this](https://github.com/carefree0910/carefree-drawboard/tree/dev/examples/stable_diffusion_controlnet) and [this](https://github.com/carefree0910/carefree-drawboard/tree/dev/examples/stable_diffusion_inpainting)).

After you are satisfied with your plugins, (currently) you can publish them only by submit a PR to place your `Python` file in the `cfdraw/plugins/community` folder. Notice that:
* You may need to change the name from `app.py` to another name (your username might be a good choice so others can immediately recognize it's your work!)
* It's better to import your plugins with `from xxx import *` at `cfdraw/plugins/community/__init__.py`, so others can use it conveniently.
    * Your plugin names should therefore be unique, otherwise it may suffer from import confliction!
* Your submitted `Python` file should **NOT** contain codes other than the plugin definitions. Typically, if you start your project with `cfdraw init`, you will get these lines at the bottom of `app.py`:

```python
register_plugin("blur")(Plugin)
app = App()
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Remove them before submitting a PR, otherwise unpredictable errors may occur.

* It will be better to have a detailed docstring in your plugins to indicate what models do they use, what do they do, how to use them, why you build them, etc. The more you described them, the better other can understand them and make use of them!

> * In the future, `carefree-drawboard` 🎨 will provide you CLIs to pack/publish them, and other users can also use CLIs to download/install them, see [Roadmap](https://github.com/carefree0910/carefree-drawboard/wiki/Roadmap).
> * The CLI stuffs is pretty engineering-heavy which I'm not super familiar with, so I'll be very grateful if you can help me out!

# `React` Developers

See [Customizations](https://github.com/carefree0910/carefree-drawboard/wiki/Customizations) for more details.

> I know the documentation is pretty poor but since I myself is a newbie in `React` so forgive me 🤣.