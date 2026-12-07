# Python Style Guide

This guide defines the formatting, naming, structure, and testing conventions for Python code in `Capsize-Games/airunner`.

## 1. PEP 8 and Formatting

- Follow [PEP 8](https://peps.python.org/pep-0008/).
- Limit lines to 79 characters (configured in root `pyproject.toml` under `[tool.black]`).
- Use 4 spaces per indentation level; never use tabs.
- Format code with `black` and check lint/typing with `flake8` and `mypy`.

## 2. Naming Conventions

- **Variables and functions**: `snake_case` (for example `user_name`, `calculate_sum`).
- **Classes**: `PascalCase` (for example `DataProcessor`).
- **Constants**: `UPPER_SNAKE_CASE` (for example `MAX_LIMIT`).

## 3. Imports

Group imports in order, separated by a blank line:

1. Standard library imports
2. Third-party library imports
3. Local package imports (`airunner_common`, `airunner_services`, `airunner_native`)

Prefer absolute imports.

## 4. Comments and Docstrings

- Keep inline comments brief and focused on why non-obvious behavior exists.
- Add triple-double-quoted docstrings (`"""..."""`) to public modules, classes, methods, and functions using Google-style sections (`Args:`, `Returns:`, `Raises:`).

## 5. Code Structure

- Keep functions small and focused (around 20 lines or fewer where practical) and classes under 200 lines where practical.
- Order class members cleanly: class attributes first, then public methods, then protected (`_`) and private (`__`) helpers.
- Add type hints on new public interfaces (checked against `[tool.mypy]` in root `pyproject.toml`, targeting Python 3.13).

## 6. Error Handling

- Raise and catch specific exception types (`ValueError`, `KeyError`, domain exceptions) rather than bare `Exception`.
- Document raised exceptions in docstrings.
- Never log user prompts, model output, credentials, or raw API payloads; use helpers in `services/src/airunner_services/utils/application/log_hygiene.py`.

## 7. Readability

- Write direct, explicit Python rather than nested or clever one-liners.
- Use comprehensions and generator expressions when they improve clarity.

## 8. Testing

- Place unit and contract tests under `services/tests/` (`testpaths = ["services/tests"]` in root `pyproject.toml`), named `test_<module>.py` with descriptive `test_<behavior>()` function names.
- Place functional art-runtime probes under `services/src/airunner_services/tests/functional/`.
- Isolate external dependencies in unit tests; report skipped tests or missing model/GPU resources accurately rather than treating skips as passes.

```text
services/
├── src/airunner_services/
│   ├── llm/
│   │   └── (service code)
│   └── tests/functional/
│       └── test_art_service_runtime_smoke.py
└── tests/
    ├── test_service_bootstrap.py
    └── (unit and contract tests)
```

## 9. Repository Layout

```text
airunner/
├── services/
│   ├── src/airunner_services/
│   └── tests/
├── native/
│   └── src/airunner_native/
├── scripts/
├── deployment/
├── docs/
└── README.md
```

## 10. Version Control and Documentation

- Branch from `master`, write clear commit messages, and open focused pull requests against `master` (see `CONTRIBUTING.md`).
- Update nearby package READMEs (`services/README.md`, `native/README.md`), architectural notes under `docs/`, and relevant wiki pages whenever behavior, endpoints, or CLI flags change.
