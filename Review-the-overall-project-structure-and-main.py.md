## General Overview of Project Structure

```
.
├── configs
│   ├── config.yml
│   ├── engine_params.yml
│   └── plugin_params.yml
├── core
│   ├── base_engine.py
│   ├── base_plugin.py
│   ├── config_loader.py
│   ├── engine_loader.py
│   ├── plugin_loader.py
│   └── search_modes
│       ├── normal.py
│       ├── results_merger.py
│       └── stream.py
├── engines
│   ├── bing.py
│   ├── brave.py
│   ├── duckduckgo.py
│   └── google.py
├── LICENSE
├── main.py
├── plugins
├── README.md
├── requirements.txt
└── static
    ├── favicon.ico
    └── MOAfull.png
```

The main directories include **configs**, **core**, **engines**, and **plugins**. The **static** directory is used for storing logos and favicon icons.

### `main.py` File

The main executable file of the project is `main.py`, which is responsible for interacting with other modules and controlling the search process. The main function, `search()`, is located in this file.

The first lines of `main.py` include loading configurations, setting up logging, automatically calculating `max_threads`, loading engines and plugins, and finally preparing proxy settings.

#### Functions in `main.py`

- **get_proxy_config()**  
  This function is responsible for checking the validity of proxy formats.

- **search()**  
  This is the main function of the project, executed by sending a request to the `/search` endpoint. The sections of this function are generally described as follows:
  - **Function Inputs**: Determines the input parameters for the search, which are explained on the [API Structure](https://github.com/moa-engine/MOA/wiki/API-Structure) page. The default values for these parameters are obtained from:
    ```python
    configs = load_config()
    ```
    which extracts values from `/configs/config.yml`. (User API inputs take precedence over these settings).

  - **Subsequent sections** include modifying the input `q` and determining the required engines and plugins in the variables `selected_engines`, `selected_pre_plugins`, and `selected_post_plugins`. Then, the final values needed to send to the engines are constructed in the `search_params` variable. Finally, requests are sent to the search engines, and results are returned. This section depends on the value of `api_mode`. The expected values for `api_mode` include `normal`, `stream`, and `merged`, which will be explained in detail in the following sections of the documentation.

- **favicon()**  
  This function is responsible for returning `static/favicon.ico` for display in the user's browser.

- **root()**  
  This function determines the content of the root URL.