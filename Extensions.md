## More information coming soon

Extensions are a work in progress. Keep an eye on this page for updates on how to create extensions.

---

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