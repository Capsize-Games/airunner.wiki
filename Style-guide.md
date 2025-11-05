## Python Style Guide

This Python style guide outlines best practices for code consistency, readability, and maintainability. All developers and bots should adhere to this guide.

### 1. Adherence to PEP 8
- **PEP 8 Compliance:** Follow PEP 8 (https://www.python.org/dev/peps/pep-0008/) standards strictly.
- **Line Length:** Limit lines to 79 characters.
- **Indentation:** Use 4 spaces per indentation level, never tabs.
- **Whitespace:** Avoid unnecessary whitespace inside parentheses, brackets, or braces.

### 2. Naming Conventions
- **Variables:** Use snake_case (e.g., `user_name`).
- **Functions:** Use snake_case (e.g., `calculate_sum`).
- **Classes:** Use PascalCase (e.g., `DataProcessor`).
- **Constants:** Use uppercase with underscores (e.g., `MAX_LIMIT`).

### 3. Imports
- Group imports in the following order:
  1. Standard library imports
  2. Third-party library imports
  3. Local application imports
- Separate each group with a blank line.
- Use absolute imports whenever possible.

### 4. Comments and Docstrings
- **Inline Comments:** Keep inline comments minimal and to the point.
- **Docstrings:**
  - Include docstrings for all modules, classes, methods, and functions.
  - Use triple-double quotes for docstrings (`"""This is a docstring."""`).
  - Follow the Google-style format for detailed descriptions.

### 5. Code Structure
- Limit function length to 20 lines or less whenever practical.
- Limit class length to fewer than 200 lines.
- Maintain a logical order:
  - Class attributes first, then methods.
  - Public methods first, followed by protected (`_`) and private (`__`) methods.

### 6. Error Handling
- Use specific exceptions (`ValueError`, `KeyError`) rather than generic ones (`Exception`).
- Clearly document exceptions in function docstrings.

### 7. Readability and Simplicity
- Write clear, self-explanatory code.
- Prefer list comprehensions and generator expressions over loops where appropriate.
- Avoid overly clever or complex expressions.

### 8. Testing

**CRITICAL:** The top-level `tests/` directory is DEPRECATED and should NOT be used.

- Include unit tests for all modules and key functions.
- **Place tests in component-specific `tests/` directories** within each component folder.
- Follow consistent naming: test files as `test_module.py` and test methods as `test_functionality()`.
- Use `pytest` for running tests.

**Test Directory Structure:**
```
src/airunner/components/
├── llm/
│   ├── managers/
│   │   └── llm_manager.py
│   └── tests/
│       ├── __init__.py
│       └── test_llm_manager.py
└── model_management/
    ├── model_resource_manager.py
    └── tests/
        ├── __init__.py
        └── test_model_resource_manager.py
```

**Examples:**
- ✅ `src/airunner/components/llm/tests/test_llm_manager.py`
- ✅ `src/airunner/components/model_management/tests/test_model_resource_manager.py`
- ❌ `tests/test_llm_manager.py` (WRONG - deprecated top-level location)

### 9. File and Directory Structure
- Follow a consistent project structure:
  ```
  project/
  ├── src/
  │   └── airunner/
  │       └── components/
  │           └── my_component/
  │               ├── __init__.py
  │               ├── module1.py
  │               ├── module2.py
  │               └── tests/
  │                   ├── __init__.py
  │                   ├── test_module1.py
  │                   └── test_module2.py
  ├── docs/  (git-ignored - use wiki instead)
  └── README.md
  ```

### 10. Version Control
- Write clear and descriptive commit messages.
- Follow the Git flow model (feature branches, merge requests, main/develop branches).

### 10. Testing Guidelines

- Ensure all classes and methods are covered by unit tests.
- Place tests in a separate `tests/` directory within the corresponding module.
- Use descriptive test names that clearly indicate the purpose of the test.
- Mock external dependencies to isolate the functionality being tested.

### 11. Documentation Updates

**CRITICAL:** The top-level `docs/` directory is DEPRECATED and git-ignored. Do NOT write documentation there.

- **ALL user-facing and architectural documentation goes in the wiki repository:** `/home/joe/Projects/airunner.wiki`
- Component-level `README.md` files within `src/airunner/components/*/` are acceptable for internal developer documentation
- Update the wiki to reflect changes in the codebase
- Include examples and usage instructions for new or modified classes and methods
- Ensure consistency in terminology and formatting across all documentation

**Examples:**
- ✅ Update `/home/joe/Projects/airunner.wiki/Architecture.md`
- ✅ Create `src/airunner/components/my_component/README.md`
- ❌ Create `docs/my_feature.md` (git-ignored)

Adhering to these guidelines will ensure code clarity, maintainability, and collaborative efficiency across your team and automated systems.

