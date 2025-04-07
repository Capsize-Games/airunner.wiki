## Installation

[See installation page for detailed instructions](https://github.com/Capsize-Games/airunner/wiki/Installation-instructions#%EF%B8%8F-source-installation).

## Environment Variables

- All values must be set in your environment or a `.env` file before running AI Runner.
- Be careful not to share sensitive tokens or API keys publicly.
- See [Settings documentation](https://github.com/Capsize-Games/airunner/wiki/Settings) for available environment variables

## Development Guidelines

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