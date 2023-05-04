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

Under these principles, no matter what programming languages (even **JSON**, if your plugins contain no logics) you are using, you can easily extend the functionality of `carefree-drawboard` 🎨 by writing plugins (see [Extensibility](#Extensibility) for more details).

And since:

* We love `Python`.

So (currently) we provide a python binding, the `cfdraw` package, for you to write plugins (both styles and logics) using `Python`.

We'll dive into the details of these principles in the following sections.

# Plugins

In order to achieve the principles, `carefree-drawboard` 🎨 designs a universal plugin paradigm which balanced functionality and flexibility. Specifically, our plugins will:

1. Use declarative way to craft itself. More specificly, **EVERY** plugin should be able to be constructed from a **JSON** data.

> In this case, not only `Python`, but also any programming languages can access to `carefree-drawboard` 🎨 (see [Extensibility](#Extensibility) for more details)!

2. Be presented on the drawboard 🎨 in the form of an icon button (or text button, if necessary). When we click on it, it will either trigger an event directly or expand a panel for further interactions.

> Typically, the panel expanded here will be contain some input fields used to send some data to `Python`.

3. Control their own position and determine whether they need to be displayed based on [`Pivot`](https://github.com/carefree0910/carefree-drawboard/wiki/Terminology#pivot) and [`Node`](https://github.com/carefree0910/carefree-drawboard/wiki/Terminology#node). Here are two typical examples:
* For some "global" plugins (such as the "Settings" plugin), we will anchor it in a corner [`Pivot`](https://github.com/carefree0910/carefree-drawboard/wiki/Terminology#pivot) of the drawboard 🎨 (such as the upper right corner, `rt`) and keep it displayed no matter what.
* For some "specific" plugins (such as plugins that can perform image processing), we want it to be displayed only when an `ImageNode` is selected, and we want it to `follow` a corner of the `ImageNode` (such as the upper right corner, `rt`).

> See [Plugin Positioning](https://github.com/carefree0910/carefree-drawboard/wiki/Details#plugin-positioning) for more details.

4. Will have a [Middleware](https://github.com/carefree0910/carefree-drawboard/wiki/Middleware) system that can facilitate our use. In short, [Middleware](https://github.com/carefree0910/carefree-drawboard/wiki/Middleware) can convert our 'raw' results (e.g., `str`, `PIL.Image`, or list of them) into data structure we actually need.

# Extensibility

`carefree-drawboard` 🎨 is designed to be extensible. It should be easy to migrate from `Python` to other (backend) programming languages, because all communications between frontend and backend are based on a static set of APIs. Here are some references:
* The OpenAPI specification can be found at `http://localhost:8123/openapi.json`, if you start this project locally at `8123` port.
* The [websocket](https://github.com/carefree0910/carefree-drawboard/blob/dev/cfdraw/app/endpoints/websocket.py) source codes and the [`SyncSocketPlugin`](https://github.com/carefree0910/carefree-drawboard/blob/dev/cfdraw/plugins/sync.py) source codes. You can also see [Sync](#Sync) for a brief introduction of the underlying mechanism.
* The plugins are designed to use `ISocketMessage` to communicate between frontend and backend through an everlasting WebSocket connection, so once your backend can return such (JSON) data structure to the frontend it should be all fine.
    * [Here](https://github.com/carefree0910/carefree-drawboard/blob/ceab3d4ac45e866df17571821e60e043b7b15779/cfdraw/schema/plugins.py#L261)'s the `Python` source codes and [Here](https://github.com/carefree0910/carefree-drawboard/blob/ceab3d4ac45e866df17571821e60e043b7b15779/cfdraw/.web/src/schema/_python.ts#L127)'s the `React` source codes of the schema definition of the `ISocketMessage`.
    * [Here](https://github.com/carefree0910/carefree-drawboard/wiki/Details#pythonfieldsplugin) introduces the important `PythonFieldsPlugin`, which we find it powerful and flexible enough for most use cases. It might be a good choice to migrate it first.
    * [Here](https://github.com/carefree0910/carefree-drawboard/wiki/Details#requestqueue) explains how `carefree-drawboard` 🎨 implements its queueing system, but maybe a simple FIFO queue is already adequate.

# Sync

One of the main difficulties of building `Python` (or, other backend programming languages) based web frameworks is the communication between frontend and backend. `carefree-drawboard` 🎨 tackles this problem by using WebSocket to communicate:

1. The frontend will maintain a WebSocket connection to the backend, and poll for the settings. If the backend is dead, the frontend will also poll until the backend is alive again.
2. Once the settings are fetched, the frontend will check the hash of the settings. If the hash is different from the current one, the frontend will update the settings and re-render the drawboard 🎨.

> I have to admit: Until 2023-04-15, I was using file system for the communication. It can start up fast but it was a terrible development experience.
