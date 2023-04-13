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
    def process(self, response: Any) -> Any:
        """ Postprocess the response """

    def before(self, request: Any) -> None:
        """ Prepare something, if needed """

    def __call__(self, plugin: IPlugin, response: Any) -> Any:
        if plugin.type not in self.subscriptions:
            return response
        return self.process(response)
```

And here's an example of how we use it:

```python
def __call__(self, data):
    middlewares = [...]
    for middleware in middlewares:
        middleware.before(data)
    response = ...
    for middleware in middlewares:
        response = middleware(self, response)
    return response
```

To define your own middleware, you can goto `cfdraw/plugins/middlewares` and create a file to implement it. After which, you may goto `cfdraw/plugins/base.py` and add your middleware to the `middlewares` property of the `IHttpPlugin`.
