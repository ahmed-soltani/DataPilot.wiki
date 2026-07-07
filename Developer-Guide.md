# Developer Guide

## Prerequisites
Before starting development, the following tools should be available on the developer machine:<br>
- Python 3.10 or newer is recommended.<br> 
- pip for installing Python dependencies.<br>
- Configure .env file for setting up the connection to openrouter: an example .env file already exists in the repository, you just need to generate a key in the openrouter site and copy it in the file.<br>
- Git for cloning and working with the repository.<br>
- A code editor or IDE such as PyCharm or Visual Studio Code.<br>


## Setup & Build
The applicatino can be started directly after installing the dependencies.
1. Clone the repository: `git clone https://gitlab.bht-berlin.de/project_bachelor/ss26/datapilot/datapilot.git`
2. Open the project folder in the IDE.
3. Create a virtual environment: `python -m venv .venv`
4. Activate the virtual environment: `source .venv/bin/activate`
5. Install dependencies: `pip install -r requirements.txt`
6. Setting up the .env file
    1. Create a new .env file from the ".venv.example"
    2. Go to openrouter site, create an account and generate a key.
    3. Copy the key into the newly created .env file
7. Start the application: `python run.py`
8. Optional: If you want to generate an executable: `pyinstaller DataPilot.spec`

When run.py is executed, the application initializes the database, creates the QApplication, applies the application icon, opens the app main window.

## Project Structure
`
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
|  |  |  |--__init__.py
|  |  |  |--openrouter_client.py
|  |  |--ui
|  |  |  |--__init__.py
|  |  |  |--ai_assistant_launcher.py
|  |  |  |--ai_suggestions_dialog.py
|  |  |--__init__.py
|  |  |--ai_service.py
|  |  |--dataset_profiler.py
|  |  |--llm_analysis_service.py
|  |  |--llm_config.py
|  |  |--models.py
|  |  |--recommendation_service.py
|  |--charts
|  |  |--ui
|  |  |  |--__init__.py
|  |  |  |--add_chart_dialog.py
|  |  |  |--base_chart_dialog.py
|  |  |  |--chart_view.py
|  |  |  |--interactive_chart_preview.py
|  |  |  |--modify_chart_dialog.py
|  |  |--__init__.py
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
|  |  |--__init__.py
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
|  |  |  |--__init__.py
|  |  |  |--confirm_dialog.py
|  |  |  |--language_toggle_button.py
|  |  |  |--message_dialog.py
|  |  |  |--sort_button.py
|  |  |  |--theme_toggle_button.py
|  |  |--__init__.py
|  |  |--app_icon.py
|  |  |--config.py
|  |  |--helpOverlay.py
|  |  |--language_manager.py
|  |  |--paths.py
|  |  |--style_light.qss
|  |  |--style_dark.qss
|  |  |--theme_manager.py
|  |--__init__.py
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
`

## Running Tests


## Deployment / Build Executable
PyInstaller is used to package the desktop application into a standalone distributable executable. <br>
To generate the executable execute this command: `pyinstaller DataPilot.spec`<br>
this will create an artifact suitable for you machine OS (windows/MacOS)