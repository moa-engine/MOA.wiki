The general structure of plugins is similar to engines.
If you can write an engine for **Moa**, then writing a plugin will not be difficult.

All plugins are located in the `/plugins` directory, and their configurations are stored in
`/configs/engine_params.yml`.

---

### 🔹 Types of Plugins

#### 1. Pre Plugins

These plugins do **not** require engine results to function.
Their input only includes the user’s search query, and search results are **not** passed to them.

#### 2. Post Plugins

These plugins work in the opposite way.
They receive **all engine results** as input and are executed **after the engines finish**.
⚠️ Note: Heavy processing in post-plugins may increase **response latency**.

---

### 🔹 Steps to Write a Plugin

1. Create a `.py` file inside the `plugins` directory.
2. Import the base class:

```python
from core.base_plugin import BasePlugin
```

3. Define your plugin class inheriting from `BasePlugin`:

```python
class TextOfFirstResult(BasePlugin):
    def run(self, query: str, results: dict) -> dict:
        # plugin logic here
        return {"processed_results": results}
```

The `run` method is the **core of every plugin**.
Its return value will be the final output of the plugin.

---

### 🔹 Plugin Configuration

After writing your plugin, you need to add its configuration in `engine_params.yml`.

Example:

```yaml
TestPostPlugin:
  type: "post"
  params:
    filter_keywords:
      - "spam"
      - "ads"
      - "clickbait"
    min_score: 0.6
```

* The section name (`TestPostPlugin`) must **exactly** match your plugin class name.
* The `type` field specifies whether your plugin is `pre` or `post`.
* Additional settings are placed inside the `params` block.
