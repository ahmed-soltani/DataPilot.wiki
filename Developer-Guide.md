## Prerequisites
Before starting development, ensure the following tools and software are installed:

- Python 3.10 or newer
- pip for installing Python dependencies
- Git for cloning and managing the repository
- A code editor or IDE such as PyCharm or Visual Studio Code
- A configured `.env` file for the AI functionality. An example (`.env.example`) is included in the repository. Create an API key on OpenRouter and copy it into the `.env` file.


## Setup & Build
The following steps describe how to set up a local development environment and start the application.
1. Clone the repository: `git clone https://gitlab.bht-berlin.de/project_bachelor/ss26/datapilot/datapilot.git`
2. Open the project folder in the IDE.
3. Create a virtual environment: `python -m venv .venv`
4. Activate the virtual environment<br>
MacOS:
```bash
source .venv/bin/activate
```
Linux:
```bash
source .venv/Scripts/activate
```
Windows:
```bash
.venv\Scripts\activate
```
5. Install dependencies: `pip install -r requirements.txt`
6. Setting up the .env file
    1. Create a new .env file from the ".env.example"
    2. Create an account on OpenRouter and generate an API key.
    3. Copy the key into the newly created .env file
7. Start the application: `python run.py`
8. Optional: If you want to generate an executable: `pyinstaller DataPilot.spec`

Executing run.py initializes the local database (if necessary), creates the QApplication, loads the application theme and icon, and opens the start window.


## Project Structure
The project is organized into feature-oriented modules. Each major feature (AI, Charts, Dashboard, Projects) contains its own models, services, and user interface components.<br>
```
DataPilot
|--alembic
|--data
|--outputs
|  |--projects
|  |  |--[specific_project]
|  |  |  |--csv
|  |  |  |--charts
|--src
|  |--ai
|  |  |--providers
|  |  |  |--openrouter_client.py
|  |  |--ui
|  |  |  |--ai_assistant_launcher.py
|  |  |  |--ai_suggestions_dialog.py
|  |  |--ai_service.py
|  |  |--dataset_profiler.py
|  |  |--llm_analysis_service.py
|  |  |--llm_config.py
|  |  |--models.py
|  |  |--recommendation_service.py
|  |--charts
|  |  |--ui
|  |  |  |--add_chart_dialog.py
|  |  |  |--base_chart_dialog.py
|  |  |  |--chart_view.py
|  |  |  |--interactive_chart_preview.py
|  |  |  |--modify_chart_dialog.py
|  |  |--chart_service.py
|  |  |--interactive_render.py
|  |  |--models.py
|  |  |--registry.py     
|  |  |--render.py
|  |  |--storage.py
|  |  |--validators.py  
|  |--dashboard
|  |  |--dashboard_view.py 
|  |  |--models.py
|  |  |--dashboard_service.py
|  |--data
|  |  |--database
|  |  |  |--database.py
|  |  |  |--models.py
|  |  |  |--ProjectService.py
|  |  |--csv_resource_service.py
|  |  |--csv_validator.py
|  |--project
|  |  |--analyse_window_gui.py
|  |  |--clean_window_gui.py
|  |  |--dialog_gui.py
|  |  |--project_window_gui.py
|  |  |--projectcontroller.py
|  |  |--start_window_gui.py
|  |--shared
|  |  |--assets
|  |  |  |--svg-icon.png
|  |  |  |--datapilotlogo.png
|  |  |  |--datapilotlogo.ico
|  |  |  |--folder-icon.png
|  |  |--ui
|  |  |  |--confirm_dialog.py
|  |  |  |--language_toggle_button.py
|  |  |  |--message_dialog.py
|  |  |  |--sort_button.py
|  |  |  |--theme_toggle_button.py
|  |  |--app_icon.py
|  |  |--config.py
|  |  |--helpOverlay.py
|  |  |--language_manager.py
|  |  |--paths.py
|  |  |--style_light.qss
|  |  |--style_dark.qss
|  |  |--theme_manager.py
|--tests
|  |--ai
|  |  |--test_ai_service.py
|  |  |--test_dataset_profiler.py
|  |  |--test_recommendation_service.py
|  |--database
|  |  |--test_crud.py
|  |--test.py
|--.env.example
|--.gitignore
|--.gitlab-ci.yml
|--alembic.ini
|--database.db
|--DataPilot.spec
|--pyproject.toml
|--README.md
|--requirements.txt
|--run.py
```

## Running Tests
The test suite uses `pytest` and can be run from the project root:

```bash
cd DataPilot      # the project root, same level as run.py
pytest
```

### Test coverage
Automated tests currently focus on the persistence layer and the AI service layer.<br>
There is no automated frontend/GUI test suite. UI functionality was validated manually and through the playtest (see [Playtest Evaluation](Playtest-Evaluation)).

| Test file | Purpose |
| ---- | ----- |
| **`tests/database/test_crud.py`** | Tests project persistence via `ProjectService`: creating, retrieving, renaming, and deleting projects, and adding/removing CSV file paths from a project (single and multiple). Uses a dedicated test database created and torn down automatically for each test. |
| **`tests/ai/test_dataset_profiler.py`** | Tests `profile_dataframe`, which analyzes a DataFrame and detects its basic properties: row/column counts, duplicate rows, numeric and datetime columns, columns with missing values, columns with outliers, and identifier-like columns (e.g. an ID column shouldn't be mistaken for a regular numeric measure). Also tests handling of empty and invalid input. |
| **`tests/ai/test_recommendation_service.py`** | Tests the recommendation logic that turns a dataset profile into suggestions: detecting common data issues (duplicates, missing values, constant columns, outliers) and recommending appropriate chart types (histogram, scatter, bar, line) based on column types. |
| **`tests/ai/test_ai_service.py`** | Tests the higher-level AI service functions that combine profiling and recommendations into a single analysis result, and expose cleaning/chart suggestions independently. |


## Deployment
PyInstaller is used to package DataPilot as a standalone desktop application.<br>
To generate the executable execute this command: `pyinstaller DataPilot.spec`<br>
This generates an executable for the operating system on which the command is executed.


## Known Limitations & Technical Debt
| Issue | Impact | Status |
|---|---|---|
| No automated frontend/GUI test coverage | UI regressions rely on manual testing | Known limitation |
| No automated tests for Chart, Dashboard, or Cleaning features | Backend logic in these areas is unverified by tests | Known limitation |