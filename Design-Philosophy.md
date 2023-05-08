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

> To see the design details of our plugins, see [Design Details](#design-details).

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

`carefree-drawboard` 🎨 is designed to be extensible. It should be easy to migrate from `Python` to other (backend) programming languages, because all communications between frontend and backend are based on a static set of APIs.

In order to guide you to write your own plugins with your favorite programming languages, we'll first show you the design details of our plugins (see [Design Details](#design-details)), and then we'll give you some references (see [References](#references)).

## Design Details

In this section, we will introduce the design details of the plugin system, so you can know about why we can write plugins from backend side.

1. The backend should wrap the '**styles**' (e.g., our [`IPluginSettings`](https://github.com/carefree0910/carefree-drawboard/blob/54c9821b13f25b124e465cbc2acd83c5bd1e607e/cfdraw/schema/plugins.py#L113)) and '**logics**' (e.g., our [`__call__`](https://github.com/carefree0910/carefree-drawboard/blob/54c9821b13f25b124e465cbc2acd83c5bd1e607e/cfdraw/schema/plugins.py#L402) method) into a single **class** / **struct** (e.g., our [`PythonFieldsPlugin`](https://github.com/carefree0910/carefree-drawboard/wiki/Details#pythonfieldsplugin)).
   1. The '**styles**' should be **JSON** serializable.
   2. The '**logics**' should be asynchronous functions that are responsible for sending intermediate progress / final results to the frontend.
2. The backend should then '**register**' this class / struct to a global '**factory**' (e.g., our [`PluginFactory`](https://github.com/carefree0910/carefree-drawboard/blob/54c9821b13f25b124e465cbc2acd83c5bd1e607e/cfdraw/plugins/factory.py#L25)).
   1. You should assign the class / struct itself, not an instance of it. Instances should be created on the fly, so we don't suffer from data sharing issues.
   2. You should assign a unique `identifier` when registering.
3. The backend should launch a WebSocket server, and a long-lasting connection will be established from the frontend to the backend. This connection will do the following things:
   1. The frontend will send a one-time '**sync**' request to the backend, and the backend should use the '**factory**' to generate a JSON data (e.g., our [`to_plugin_settings`](https://github.com/carefree0910/carefree-drawboard/blob/54c9821b13f25b124e465cbc2acd83c5bd1e607e/cfdraw/plugins/base.py#L49) method) which tells the frontend how to render the plugins on the drawboard 🎨.
   2. The frontend will send a task request to the backend once users interact with the plugins. The task request is statically typed (see [`ISocketRequest`](https://github.com/carefree0910/carefree-drawboard/blob/54c9821b13f25b124e465cbc2acd83c5bd1e607e/cfdraw/schema/plugins.py#LL264C7-L264C21) for its definition) and will contain the `identifier` of the plugin, so the backend knows which plugin's '**logics**' should be executed.
   3. During the execution, the backend will send intermediate progress / final results messages to the frontend. The messages should follow specific interface (see [`ISocketMessage`](https://github.com/carefree0910/carefree-drawboard/blob/54c9821b13f25b124e465cbc2acd83c5bd1e607e/cfdraw/schema/plugins.py#L328)), so it might be better to:
      1. Introduce a [Middleware](https://github.com/carefree0910/carefree-drawboard/wiki/Middleware) system.
      2. Introduce some helper methods (e.g., our [`send_progress`](https://github.com/carefree0910/carefree-drawboard/blob/54c9821b13f25b124e465cbc2acd83c5bd1e607e/cfdraw/plugins/base.py#L110) method).
   4. The frontend will then render the progress / results on the drawboard 🎨.

## References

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
