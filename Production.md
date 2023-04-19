`carefree-drawboard` 🎨 is not designed to be production ready out of the box, because Infinite Drawboard is so powerful that it contains many business logics which may vary from project to project. Currently we implement these logics based on local file system to make it easy for quick start and development, but in order to put it into production, you'll need to implement some core interfaces and replace the default implementations with your own. This page is to guide you through the process.

> Good news is `carefree-drawboard` 🎨 already abstracted the core interfaces into a single folder - `cfdraw/app/endpoints`, and each logic is implemented in a single file, so your modifications can be organized easily.

# `upload`

> `cfdraw/app/endpoints/upload.py`

This is a good starting point, because it is important, not complicated, and you often have already implemented the related SDKs already.

## `upload_image`

The default `add_upload_image` function implements three endpoints:

1. `/upload_image`, to 'upload' the image to the local file system, and get the image URL (based on the saved path).
2.  `/fetch_image`, which is used in `Download` plugin in `carefree-drawboard` 🎨. It accepts an image URL and some parameters and should return the corresponding image.
3.  `get_image`, to accept the image URL as a `GET` request and return the image (by parsing the image path from the URL and then read it from the local file system). This is used when we set the `src` property of an `<img>` HTML tag.

If you want to put it into production, you can:

1. Choose your cloud storage service, and implement the `/upload_image` endpoint based on the SDKs.
2. Based on the corresponding SDKs, implement the `/fetch_image` endpoint.
> You can also simply download the image from the given image URL and returns it directly.
1. **Ignore** the `GET` request (`get_image`), because the image URL will now point to the cloud storage, so you don't need to parse it yourself.

> The input/output schema of each endpoint is defined in the `Python` file with `pydantic`.

# `project`

> `cfdraw/app/endpoints/project.py`

`carefree-drawboard` 🎨 supports project management, which makes it easy to save/load/share/rename your projects. The default implementations are again based on the local file system, so in order to put it into production, you may need to replace it with a database based one.

Here are the endpoints that you need to consider:

1. `/save_project`, to save the given project to your database. Every project in `carefree-drawboard` 🎨 is guaranteed to be JSON-serializable and the fields are rather static, so you can either use Relational Database or Document Database (or other kinds of database you like) to store it.
2. `/get_project/{uid}`, to get a project based on the given `uid`.
3. `/all_projects`, to get all available projects. Notice that only meta information of each project will be returned here to reduce the response size.

> The input/output schema of each endpoint is defined in the `Python` file with `pydantic`.

# Hosting

Currently `carefree-drawboard` 🎨 is using `uvicorn.run` to start the backend server no matter what, which might no be sufficient for production. Here's the corresponding code:

```python
# cfdraw/utils/exec.py

def run_backend(module: str, *, log_level: constants.LogLevel) -> None:
    console.rule("[bold green]Launching Backend")
    config = get_config()
    # I'm not familiar with production stuffs of `uvicorn`, so currently
    # only the `reload` flag is different.
    uvicorn.run(
        f"{module}:{config.entry}.{constants.API_VAR}",
        host=constants.DEV_BACKEND_HOST,
        port=int(config.backend_port),
        log_level=log_level,
        reload=not config.prod,
    )
```

Unfortunately, as the comment says, I'm not familiar with production stuffs of `uvicorn`. So if you are an expert, you can modify these codes based on the `config.prod` flag.

> Also see [Hosting](https://github.com/carefree0910/carefree-drawboard/wiki/Hosting) for more details.
