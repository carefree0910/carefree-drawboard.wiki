> If something in [Roadmap](https://github.com/carefree0910/carefree-drawboard/wiki/Roadmap) is finished, or I fixed some bugs/implemented some new features/wrote some Wiki, I'll put them here.

# 2023-04-16

* Implemented `SyncSocketPlugin` &  `useSyncPython`.
    * Now we can send Definitions & Settings from `Python` to `React` via WebSocket instead of file system.
    * This also ease the migration from `Python` to other programming languages, because all communications between frontend and backend are now based on a static set of APIs (see [Extensibility](https://github.com/carefree0910/carefree-drawboard/wiki/Design-Philosophy#extensibility) for more details).
* Somehow wrote a brief guide on how to write plugins in other programming languages (the [Extensibility](https://github.com/carefree0910/carefree-drawboard/wiki/Design-Philosophy#extensibility) section).
