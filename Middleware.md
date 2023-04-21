A `Middleware` is basically an instance that will do something beforehand and postprocess the results afterwards. In `carefree-drawboard` 🎨, we need `Middleware` because:

* We want to define a powerful interface that can handle most of the applications.
* We want to make it convenient to use the framework and let users to do as less things as possible.

And `Middleware` is designed to be the bridge between these two targets. Here's the interface:

```python
class IMiddleWare(ABC):
    @property
    @abstractmethod
    def subscriptions(self) -> List[PluginType]:
        """ Specify what kinds of plugins will this middleware apply to """

    @abstractmethod
    async def process(self, response: Any) -> IPluginResponse:
        """ Postprocess the response """

    @property
    def can_inject_response(self) -> bool:
        return False

    async def before(self, request: IPluginRequest) -> None:
        """ Prepare something, if needed """

    async def __call__(self, plugin: IPlugin, response: IPluginResponse) -> IPluginResponse:
        if plugin.type not in self.subscriptions:
            return response
        if isinstance(response, IPluginResponse) and not self.can_inject_response:
            return response
        return await self.process(response)
```

And here's an example of how we use it:

```python
async def __call__(self, data):
    middlewares = [...]
    for middleware in middlewares:
        await middleware.before(data)
    response = ...
    for middleware in middlewares:
        await response = middleware(self, response)
    return response
```

To define your own middleware, you can goto `cfdraw/plugins/middlewares` and create a file to implement it. After which, you may goto `cfdraw/plugins/base.py` and add your middleware to the `middlewares` property of the `IHttpPlugin`.
