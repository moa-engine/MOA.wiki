## Core Modules

The **core** directory includes the following files:

- **base_engine.py**
- **base_plugin.py**
- **config_loader.py**
- **engine_loader.py**
- **plugin_loader.py**
- **search_modes** directory

These modules are responsible for interacting with engines and executing various API modes, which will be detailed below.


### base_engine.py and base_plugin.py

These two modules are structurally similar. In summary, both contain the base classes **BaseEngine** and **BasePlugin**, which define the framework for all engines and plugins. All engines and plugins inherit from these two classes.


### engine_loader.py and plugin_loader.py

The purpose of these two modules is to load and categorize engines and plugins. Their tasks include identifying engines and plugins from the **engines** and **plugins** directories and checking their health. Then, based on their configurations, they are categorized into their specific types, and a comprehensive list for execution is created.


### config_loader.py

This module returns the content of **configs/config.yaml**.


### search_modes

As mentioned, the modules in this directory correspond to the API parameter modes, which include three modes:

- **normal** → **normal.py**
- **merged** → **results_merger.py**
- **stream** → **stream.py**


### normal.py

The **normal_search** function in this module performs the following actions in order: it executes the **pre** engines and plugins in parallel, then executes the **post** plugins in parallel, and finally returns their results.


### results_merger.py

Unlike the other two modules, this module does not directly interact with engines or plugins. Instead, in **main.py**, **normal.py** is executed first, and its output is sent to this module. This is where processing is done on the results: