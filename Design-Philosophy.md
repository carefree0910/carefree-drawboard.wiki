> 🚧🚧 WIP 🚧🚧

`carefree-drawboard` 🎨 made assumptions that:

* It is a painful process to spend time thinking and designing the layout of various UIs.
* Most user interactions can be abstracted into "send something to server" & "receive something to server".
* A completely decoupled system is what we dreamed of, because it can be easily customized, extended and maintained.
* An infinite drawboard is capable of building (almost) all the desired applications.

So we derived the following design principles:

* Everything is a plugin on an infinite drawboard.
* Plugin Styles should be fully declarative and should contain a smart layout system (which should also be declarative).
* Plugin Logics should only have access to the data from:
    * Itself (e.g., some input fields declared by the Styles).
    * The selecting [`Node`](https://github.com/carefree0910/carefree-drawboard/wiki/Terminology#node)(s).

Under these principles, no matter what programming languages (even **JSON**, if your plugins contain no logics) you are using, you can easily extend the functionality of `carefree-drawboard` 🎨 by writing plugins.

And since:

* We love `Python`.

So (currently) we provide a python binding, the `cfdraw` package, for you to write plugins (both styles and logics) using `Python`.

We'll dive into the details of these principles in the following sections.

# Plugins

In order to achieve the principles, `carefree-drawboard` 🎨 designs a universal plugin paradigm which balanced functionality and flexibility. Specifically, our plugins will:

1. Use declarative way to craft itself. More specificly, **EVERY** plugin should be able to be constructed from a **JSON** data.

> In this case, not only `Python`, but also any programming languages can access to `carefree-drawboard` 🎨!

2. Be presented on the drawboard 🎨 in the form of an icon button (or text button, if necessary). When we click on it, it will either trigger an event directly or expand a panel for further interactions.

> Typically, the panel expanded here will be contain some input fields used to send some data to `Python`.

3. Control their own position and determine whether they need to be displayed based on [`Pivot`](https://github.com/carefree0910/carefree-drawboard/wiki/Terminology#pivot) and [`Node`](https://github.com/carefree0910/carefree-drawboard/wiki/Terminology#node). Here are two typical examples:
* For some "global" plugins (such as the "Settings" plugin), we will anchor it in a corner [`Pivot`](https://github.com/carefree0910/carefree-drawboard/wiki/Terminology#pivot) of the drawboard 🎨 (such as the upper right corner, `rt`) and keep it displayed no matter what.
* For some "specific" plugins (such as plugins that can perform image processing), we want it to be displayed only when an `ImageNode` is selected, and we want it to `follow` a corner of the `ImageNode` (such as the upper right corner, `rt`).

> See [Plugin Positioning](https://github.com/carefree0910/carefree-drawboard/wiki/Plugin-Positioning) for more details.

4. Will have a [Middleware](https://github.com/carefree0910/carefree-drawboard/wiki/Middleware) system that can facilitate our use. In short, [Middleware](https://github.com/carefree0910/carefree-drawboard/wiki/Middleware) can convert our 'raw' results (e.g., `str`, `PIL.Image`, or list of them) into data structure we actually need.
