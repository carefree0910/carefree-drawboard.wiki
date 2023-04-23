A `Middleware` is basically an instance that will do something beforehand and postprocess the results afterwards. In `carefree-drawboard` 🎨, we need `Middleware` because:

* We want to define a powerful interface that can handle most of the applications.
* We want to make it convenient to use the framework and let users to do as less things as possible.

And `Middleware` is designed to be the bridge between these two targets. Here's the interface:

```python
class IMiddleWare(ABC):
    hash: str
    send_text: ISendSocketText

    # abstract

    @property
    @abstractmethod
    def subscriptions(self) -> List[PluginType]:
        pass

    @abstractmethod
    async def process(self, response: Any) -> ISocketMessage:
        """
        If `can_handle_message` is `False`, the `response` here could be anything except
        `ISocketMessage`, because in this case if `response` is already an `ISocketMessage`,
        it will be returned directly in the `__call__` method.
        """

    # optional callbacks

    @property
    def can_handle_message(self) -> bool:
        return False

    async def before(self, request: ISocketRequest) -> None:
        self.hash = request.hash

    # api

    def __init__(self, send_text: ISendSocketText) -> None:
        self.send_text = send_text

    async def __call__(self, plugin: IPlugin, response: Any) -> ISocketMessage:
        if plugin.type not in self.subscriptions:
            return response
        if isinstance(response, ISocketMessage) and not self.can_handle_message:
            return response
        return await self.process(response)

    def make_success(self, final: Dict[str, Any]) -> ISocketMessage:
        return ISocketMessage.make_success(self.hash, final)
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

To define your own middleware, you can goto `cfdraw/plugins/middlewares` and create a file to implement it. After which, you may goto `cfdraw/plugins/base.py` and add your middleware to the `middlewares` property of the `ISocketPlugin`.
