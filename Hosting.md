> 🚨🚨 Hosting is not fully tested yet and may not work as expected. 🚨🚨

To enable hosting in `carefree-drawboard` 🎨, you need to:

1. Have a public availabel URL.


2. Tell `carefree-drawboard` 🎨 to use this URL as the backend api url, there are two ways to achieve this:

* set `CFDRAW_API_URL` environment variable to the URL.

```python
import os

os.environ["CFDRAW_API_URL"] = "https://your-url.com"
```

* initialize the `Config` object (located at the `cfconfig.py` file) with `backend_hosting_url` set to the URL.

```python
# `cfconfig.py`

from cfdraw.config import Config

config = Config(
    backend_hosting_url="https://your-url.com",
)

```

A good example for hosting is the [Google Colab](https://colab.research.google.com/github/carefree0910/carefree-drawboard/blob/dev/examples/server.ipynb) example, which utilizes `ngrok` to get a public URL.
