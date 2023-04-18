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

Notice that the explanation above only shows how to make sure your backend is setup correctly. To make your frontend, i.e. your web application, available to the public, you will still need some further efforts  to expose it.

So here comes a good example: the [Google Colab](https://colab.research.google.com/github/carefree0910/carefree-drawboard/blob/dev/examples/server.ipynb) example, it utilizes `ngrok` to get public URLs for both the backend and the frontend, and makes it easy to validate the hosting features. Here are the core codes:

```python
import os
from pyngrok import ngrok

fe_url = ngrok.connect(5123, bind_tls=True).public_url
be_url = ngrok.connect(8123, bind_tls=True).public_url
print(f"You app will be running at: {fe_url}")
os.environ["CFDRAW_API_URL"] = be_url
os.system("cfdraw run")
```
