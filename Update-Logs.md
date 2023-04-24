> If something in [Roadmap](https://github.com/carefree0910/carefree-drawboard/wiki/Roadmap) is finished, or I fixed some bugs/implemented some new features/wrote some Wiki, I'll put them here.

# 2023-04-30

* Some nice `CircularProgress` are introduced at `pending` status & `working` status ([6899641](https://github.com/carefree0910/carefree-drawboard/commit/68996415503d5d34273731e162c3696287b825bd)).
* Internal plugins (e.g., `sync`) can now bypass the [`RequestQueue`](https://github.com/carefree0910/carefree-drawboard/wiki/Details#requestqueue) and be executed immediately ([5f60042](https://github.com/carefree0910/carefree-drawboard/commit/5f6004267d9e293d8b7ec54a670f9772f2ad77c8)).

# 2023-04-23

* [Hosting](https://github.com/carefree0910/carefree-drawboard/wiki/Hosting) is now supported.
* [Google Colab](https://colab.research.google.com/github/carefree0910/carefree-drawboard/blob/dev/examples/server.ipynb) example is now provided.
* [Tornado](https://github.com/carefree0910/carefree-drawboard/wiki/Hosting#--tornado) integration is now supported.
* Removed `tornado` stuffs and replaced them with `FastAPI`.
> Rapid changes, huh?
* `http` stuffs are deprecated, `socket` stuffs are ready.
* [`RequestQueue`](https://github.com/carefree0910/carefree-drawboard/wiki/Details#requestqueue) is implemented (pretty nicely).

# 2023-04-16

* Implemented `SyncSocketPlugin` &  `useSyncPython` ([4c06392](https://github.com/carefree0910/carefree-drawboard/commit/4c063924e7e5e3d82c241488edde92091fe2347c)).
    * Now we can send Definitions & Settings from `Python` to `React` via WebSocket instead of file system.
    * This also ease the migration from `Python` to other programming languages, because all communications between frontend and backend are now based on a static set of APIs (see [Extensibility](https://github.com/carefree0910/carefree-drawboard/wiki/Design-Philosophy#extensibility) for more details).
* Somehow wrote a brief guide on how to write plugins in other programming languages (the [Extensibility](https://github.com/carefree0910/carefree-drawboard/wiki/Design-Philosophy#extensibility) section).
* Supported `Hide All` / `Show All` plugins ([516b0f3](https://github.com/carefree0910/carefree-drawboard/commit/516b0f3e937042f8e3754adaddc5a31a105d6a6d)).
