AI Runner uses PyQT6. 

If you intend to modify the AI Runner templates I recommend [installing PyQT6 Tools](https://pypi.org/project/pyqt6-tools/) and using the PyQT6 designer app pictured below (or PySide6).

![image](https://user-images.githubusercontent.com/25737761/229390877-3f6b7fc0-8103-4c92-995d-6beb731bf160.png)

Templates have a `.ui` extension are located the `src/airunner/pyqt` directory.

---

- Launch designer `pyside6-designer`
- Create Python files from UI templates `pyuic6 -o <file_name>.py <file_name>.ui`
- Build resources file `pyside6-rcc -o resources.py resources.qrc`