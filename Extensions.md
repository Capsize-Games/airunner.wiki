## More information coming soon

Extensions are a work in progress. Keep an eye on this page for updates on how to create extensions.

---

## Extension class

Extensions must contain a `main.py` file which extends the `BaseExtension` class.

**Example**
```
from airunner.extensions import BaseExtension


class Extension(BaseExtension):
    ...
```

## Injection methods

### Menubar

You can modify the menu bar by creating a `do_menubar_injection` method in your Extension

![menubar_injection](https://user-images.githubusercontent.com/25737761/235321864-80a16262-f513-47cd-ae30-bd35888da4b4.png)

**Example**
```
def do_menubar_injection(self):
    for extension in self.settings_manager.settings.active_extensions.get():
        extension.menubar_injection(self.window.menubar)
```

---

### Extension submissions

In order to submit an extension for review, send a email to [extensions@capsize.gg](extensions@capsize.gg) with a link to your extension on github.

- Extensions must be released on Github under the AGPL-3.0 license.
- A setup.py file must exist in the root directory
- You must create a release

_Example setup.py_
```
setup(
    name='airunner-lora',
    version="1.0.0",
    author="Capsize LLC",
    description="LoRA extension for AI Runner",
    license="AGPL-3.0",
    author_email="contact@capsize.gg",
    url="https://github.com/Capsize-Games/airunner-lora",
)
```

See [the airunner-lora extension](https://github.com/Capsize-Games/airunner-lora) for further examples.