# Plugins & Extensions

SSH Pilot isn't just a static application; it has a powerful Python-based Plugin SDK that allows you to extend its functionality.

---

## 1. What Can Plugins Do?

The Plugin SDK allows community developers to hook into the core event loop and the GTK4 user interface. Plugins can:
- **Add new Protocol Backends**: Want to support telnet, serial ports, or a custom internal API? You can write a protocol adapter.
- **Add UI Pages**: You can create new tabs, side panels, or dialog windows.
- **Add Identity Providers**: If you use a niche password manager, you can write an identity provider plugin so SSH Pilot's Askpass helper can fetch passwords from it.
- **Automate Workflows**: Run specific scripts upon connection or disconnection.

---

## 2. Managing Plugins

Ordinary users don't need to write code to enjoy plugins.

**To Install a Plugin:**
1. Open **Preferences > Plugins**.
2. Click **Install from File** and select a provided `.zip` or `.py` plugin package.
3. The plugin will appear in the list. You can toggle the switch to enable or disable it instantly.

**Security Warning:**
Plugins execute arbitrary Python code with your user permissions. **Only install plugins from sources you explicitly trust.** 

---

## 3. Developing Your Own Plugins

If you know a bit of Python and PyGObject (GTK4), writing a plugin is surprisingly simple.

### The Basic Structure
A plugin is a Python class that inherits from `sshpilot.plugin.BasePlugin`.

```python
from sshpilot.plugin import BasePlugin

class MyCustomPlugin(BasePlugin):
    name = "My Custom Plugin"
    description = "Does something awesome when I connect."
    version = "1.0.0"

    def on_app_ready(self, app_context):
        # The GUI is loaded. Add your custom menu items here.
        pass

    def on_connection_opened(self, host_model):
        # A new SSH connection just succeeded!
        print(f"Connected to {host_model.hostname}!")
```

### Developer Documentation
For comprehensive tutorials on the API context, UI hooks, and protocol backends, check out the `docs/plugins/` directory in the main [SSH Pilot GitHub repository](https://github.com/mfat/sshpilot). It includes copy-paste templates to get you started in minutes.
