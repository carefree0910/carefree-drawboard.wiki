> 🚨🚨 Hosting is not fully tested yet and may not work as expected. 🚨🚨

# tl;dr

```bash
export CFDRAW_API_URL=https://your-url.com
cfdraw run --tornado
```

And you can visit `https://your-url.com` to see your app.


# Stages

In order to fully explain the hosting mechanism, we need to break down our development 'Stages'. In `carefree-drawboard` 🎨, there are typically three stages, which will be explained in the following sections.

## Development

In this stage, you are developing your app locally, and you can use `cfdraw run` to start the app. The default frontend port is `5123` and the default backend port is `8123`. So after `🎉 Backend Server is Ready!` is printed, you can:

1. Visit your app (with hot reload) at `http://localhost:5123`.
2. Visit the API documentation at `http://localhost:8123/redoc`.

This is the most comfortable stage to get start with. No extra requirements, just `cfdraw run` and everything is ready!

## Preview

> This stage can be safely skipped if you are not dealing with large projects.

When you finished developing and want to publish it, it will be safer if you check the production build first. Since you as a developer can be hard to recognize some tricky bugs, you may want to share it with your friends / collaborators in a LAN environment. In this case, you'll need to find out your ip address and assign it to the `CFDRAW_API_URL` env variable:

```bash
export CFDRAW_API_URL=http://your-ip-address:8123
cfdraw run --prod
```

By setting `CFDRAW_API_URL`, `carefree-drawboard` 🎨 will know it should send requests to this specific (**backend**) url instead of local host, which makes LAN hosting possible. After some time, the console will printed out a bunch of (**frontend**) urls. Try them out and there should be one of them that can work in your LAN environment.

## Production

Now everything is ready and you want to expose your app to the public. There are two ways to do it.

### `--prod`

When using `--prod` for hosting, the behaviour will be exactly the same as the [Preview](#preview) stage, and the performance should be great.

However it is not very convenient, because you'll need to prepare two public URLs to finish hosting: one for the backend and one for the frontend. Here's a brief introduction of how to do it (suppose using the default ports):

1. bind the frontend url to `5123` port of your frontend server.
2. bind the backend url to `8123` port of your frontend server.
3. launch your server with the following commands:

```bash
export CFDRAW_API_URL=https://your-backend-url
cfdraw run --prod
```

Again, after a bunch of urls are printed, you will be able to visit your app publicly at the configured `https://your-frontend-url`.

### `--tornado`

In order to make hosting more convenient, `carefree-drawboard` 🎨 also implements a proxy server based on [`tornado`](https://github.com/tornadoweb/tornado). It will send the frontend assets to the web browser and also proxy the `FastAPI` backend server. By doing so, we can now prepare only one public URL and bind it to the `tornado` server and everything will be OK:

1. bind your url to `8234` (the default `tornado` port) port of your server.
2. launch your server with the following commands:

```bash
export CFDRAW_API_URL=https://your-url.com
cfdraw run --tornado
```

And you can visit `https://your-url.com` to see your app.

> Beware that there are drawbacks: since `tornado` serves as a proxy, it will not be as performant as the `--prod` approach.

# Supplementary

* Apart from setting `CFDRAW_API_URL`, you can also set the api url with the `Config` object located at the `cfconfig.py` file:

```python
# `cfconfig.py`

from cfdraw.config import Config

config = Config(
    backend_hosting_url="https://your-backend-url.com",
)
```

* Beware that the `CFDRAW_API_URL` in `--tornado` mode should bind to the `tornado_port` (default: `8234`) and not the `backend_port`.

* The [Google Colab](https://colab.research.google.com/github/carefree0910/carefree-drawboard/blob/dev/examples/server.ipynb) example demonstrates all the concepts mentioned in this page. It utilizes `ngrok` to get public URLs. Here are the core codes:

---

```python
# development stage

import os
from pyngrok import ngrok

fe_url = ngrok.connect(5123, bind_tls=True).public_url
be_url = ngrok.connect(8123, bind_tls=True).public_url
print(f"You app will be running at: {fe_url}")
os.environ["CFDRAW_API_URL"] = be_url
os.system("cfdraw run")
```

---

```python
# --prod mode

import os
from pyngrok import ngrok

fe_url = ngrok.connect(5123, bind_tls=True).public_url
be_url = ngrok.connect(8123, bind_tls=True).public_url
print(f"You app will be running at: {fe_url}")
os.environ["CFDRAW_API_URL"] = be_url
os.system("cfdraw run --prod")
```

---

```python
# --tornado mode

import os
from pyngrok import ngrok

url = ngrok.connect(8234, bind_tls=True).public_url
print(f"You app will be running at: {url}")
os.environ["CFDRAW_API_URL"] = url
os.system("cfdraw run --tornado")
```
