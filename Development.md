## Installation

[See installation page for detailed instructions](https://github.com/Capsize-Games/airunner/wiki/Installation-instructions#%EF%B8%8F-source-installation).

## Environment Variables

- All values must be set in your environment or a `.env` file before running AI Runner.
- Be careful not to share sensitive tokens or API keys publicly.
- See [Settings documentation](https://github.com/Capsize-Games/airunner/wiki/Settings) for available environment variables

## Development Guidelines

### AI development tools

_**The use of AI tools to develop AI Runner is encouraged.**_

Here are some recommendations and guidelines.

* Try to keep full agent development limited to things like widgets, tests, styles
* Point your agent at existing widgets, tell your agent to use that as a reference while creating a new widget and provide detailed instructions
* Do some manual testing to ensure everything works as expected
* Your code must still be formatted correctly and follow other expected development standards
* Agents tend to fail on large features that span multiple modules - although code assistants will be helpful while editing things like the model manager classes, agents will struggle.
* AI Runner cannot as of yet program itself, but this would be an interesting area to explore.
* [Join the Discord server](https://discord.gg/PUVDDCJ7gz) and share some of the things you create and the prompts and techniques you used to create them

### Setting Up the Environment
1. Clone the repository:
   ```bash
   git clone https://github.com/Capsize-Games/airunner.git
   cd airunner
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Set up environment variables in a `.env` file or export them directly:
   ```bash
   export AI_RUNNER_DATABASE_URL="sqlite:///path/to/database.db"
   export AIRUNNER_LOG_LEVEL="DEBUG"
   ```

### Running the Application in Development Mode
Use the following command to start AI Runner in development mode:
```bash
python src/airunner/app.py
```

### Testing
Run all unit tests:
```bash
python -m unittest discover -s src/airunner/tests
```
Run a specific test:
```bash
python -m unittest src/airunner/tests/test_file.py
```

### Code Style
- Use spaces for indentation
- Follow PEP 8 guidelines for Python code.
- Use `black` for code formatting:
  ```bash
  black .
  ```
  - Check for linting issues with `flake8`: **Note:** This one is optional, but recommended.
  ```bash
  flake8 src/airunner
  ```

### Editor Configuration

If you're using VSCode add this to the settings:

```json
{
   "black-formatter.args": ["--line-length", "79"],
   "[python]": {
        "editor.defaultFormatter": "ms-python.black-formatter",
        "editor.formatOnSave": true,
        "editor.rulers": [
          {
            "column": 72,
            "color": "#222"
          },
          {
            "column": 79,
            "color": "#888"
          },
      ]
    }
}
```

### Contributing
- Fork the repository and create a feature branch.
- Ensure all tests pass before submitting a pull request.
- Include detailed commit messages and documentation for new features.

---

## Docker container maintenance

If you make changes to the build files, be sure to test them locally before doing a PR. For this you can use the `act` tool to run the GitHub actions locally.

- [Install act](https://lindevs.com/install-act-on-ubuntu/)
- Create a github personal access token
- Add the personal access token to a `.secrets` file in the root of the project. The file should look like this:
  ```bash
  CR_PAT=ghp_xxxxxxxx1234567890abcdefg
  ```
- Run the build action locally:
  ```bash
  act push --secret-file .secrets --verbose
  ```

---

## AI Runner Internationalization (i18n)

AI Runner supports internationalization (i18n) using the Qt framework. The translation files are located in `./src/airunner/translations/`. The main translation file is `english.ts`, which contains the English translations. You can create additional translation files for other languages by using the pyside6-linguist tool.

### Pyside commands for translation

- **Update translation file:**
    ```bash
    pyside6-lupdate ./src/airunner/ -ts src/airunner/translations/english.ts
    ```
- **Edit translation file:**
    ```bash
    pyside6-linguist ./src/airunner/translations/english.ts
    ```
- **Generate translation files:**
    ```bash
    pyside6-lrelease ./src/airunner/translations/english.ts -qm ./src/airunner/translations/english.qm
    ```