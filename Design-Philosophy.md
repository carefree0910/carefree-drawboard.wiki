# Plugins

`carefree-drawboard` 🎨 is able to craft plugins in a super easy way under the following assumptions:

* It is a painful process to spend time thinking and designing the layout of various UIs.
* Most user interactions can be abstracted into "send something to server" & "receive something to server".
* An infinite drawboard is capable of building (almost) all the desired applications.
* We love `Python`.

Therefore, `carefree-drawboard` 🎨 provides a versatile and powerful infinite drawboard, and added the ability to write plugins, styles, and logics using `Python`. In order to achieve this, `carefree-drawboard` 🎨 designs a universal plugin paradigm that is highly customizable and can be constructed in a simple and declarative way. Specifically, our plugins:

1. Will use declarative way to craft itself. More specificly, **EVERY** plugin should be able to be constructed from a **JSON** data.

> In this case, not only `Python`, but any programming languages can also access to `carefree-drawboard` 🎨!

2. Will be presented on the drawboard 🎨 in the form of an icon button (or text button, if necessary). When we click on it, it will either trigger an event directly or expand a panel for further interactions.

> Typically, the panel expanded here will be a form used to send some data to `Python`.

3. Will control their own position and determine whether they need to be displayed based on [`Pivot`](https://github.com/carefree0910/carefree-drawboard/wiki/Terminology#pivot) and [`Node`](https://github.com/carefree0910/carefree-drawboard/wiki/Terminology#node). Here are two typical examples:
* For some "global" plugins (such as the "Settings" plugin), we will anchor it in a corner [`Pivot`](https://github.com/carefree0910/carefree-drawboard/wiki/Terminology#pivot) of the drawboard 🎨 (such as the upper right corner, `rt`) and keep it displayed no matter what.
* For some "specific" plugins (such as plugins that can perform image processing), we want it to be displayed only when an `ImageNode` is selected, and we want it to `follow` a corner of the `ImageNode` (such as the upper right corner, `rt`).

> See [Plugin Positioning](https://github.com/carefree0910/carefree-drawboard/wiki/Plugin-Positioning) for more details.

4. Will have a [Middleware](https://github.com/carefree0910/carefree-drawboard/wiki/Middleware) system that can facilitate our use. In short, [Middleware](https://github.com/carefree0910/carefree-drawboard/wiki/Middleware) can convert our 'raw' results (e.g., `str`, `PIL.Image`, or list of them) into data structure we actually need.
