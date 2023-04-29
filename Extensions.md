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

You can modify various GUI elements by adding specific injection methods to your `Extension` class.

### Generator tab

`Generator tab` refers to widget which contains all of the elements found in each generator section

Use the `generator_tab_injection` function to manipulate the `Generator tab`

**Example**
```
def generator_tab_injection(self, tab: QWidget, tab_name: str = None):
   # modifications here
   ...
```

See the [LoRA extension for an extensive example](https://github.com/Capsize-Games/airunner-lora/blob/master/main.py)

![generator_injection](https://user-images.githubusercontent.com/25737761/235323929-d0439860-7256-4ca7-a911-d0d3fe05a16f.png)

---

### Menubar

The menubar sits at the very top of the main window.

Use the `menubar_injection` function to manipulate the menubar.

**Example**
```
class Extension(BaseExtension):
    def menubar_injection(self, menubar: QMenu):
        menubar.addMenu("Menu Example")
```
![menubar_injection](https://user-images.githubusercontent.com/25737761/235321864-80a16262-f513-47cd-ae30-bd35888da4b4.png)

---

### Toolbar

The toolbar sits just under the menubar and contains various buttons such as Undo and Redo.

Use the `toolbar_injection` function to manipulate the toolbar.

**Example**
```
def toolbar_injection(self, toolbar: QFrame):
    self.example_button = QPushButton("Button Example")
    toolbar.layout().addWidget(self.example_button)
```
![toolbar_injection](https://user-images.githubusercontent.com/25737761/235323621-4511d030-179d-4620-92ea-5d485de6d9dc.png)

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