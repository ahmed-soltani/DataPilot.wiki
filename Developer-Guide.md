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
DataPilot<br>
|--alembic<br>
|--data<br>
|--outputs<br>
|  |--projects<br>
|  |  |--[specific_project]<br>
|  |  |  |--csv<br>
|  |  |  |--charts<br>
|--src<br>
|  |--ai<br>
|  |  |--providers<br>
|  |  |  |--__init__.py<br>
|  |  |  |--openrouter_client.py<br>
|  |  |--ui<br>
|  |  |  |--__init__.py<br>
|  |  |  |--ai_assistant_launcher.py<br>
|  |  |  |--ai_suggestions_dialog.py<br>
|  |  |--__init__.py<br>
|  |  |--ai_service.py<br>
|  |  |--dataset_profiler.py<br>
|  |  |--llm_analysis_service.py<br>
|  |  |--llm_config.py<br>
|  |  |--models.py<br>
|  |  |--recommendation_service.py<br>
|  |--charts<br>
|  |  |--ui<br>
|  |  |  |--__init__.py<br>
|  |  |  |--add_chart_dialog.py<br>
|  |  |  |--base_chart_dialog.py<br>
|  |  |  |--chart_view.py<br>
|  |  |  |--interactive_chart_preview.py<br>
|  |  |  |--modify_chart_dialog.py<br>
|  |  |--__init__.py<br>
|  |  |--chart_service.py<br>
|  |  |--interactive_render.py<br>
|  |  |--models.py<br>
|  |  |--registry.py<br>     
|  |  |--render.py<br>
|  |  |--storage.py<br>
|  |  |--validators.py<br>  
|  |--dashboard<br>
|  |  |--dashboard_view.py<br> 
|  |  |--models.py<br>
|  |  |--dashboard_service.py<br>
|  |--data<br>
|  |  |--database<br>
|  |  |  |--database.py<br>
|  |  |  |--models.py<br>
|  |  |  |--ProjectService.py<br>
|  |  |--csv_resource_service.py<br>
|  |  |--csv_validator.py<br>
|  |--project<br>
|  |  |--__init__.py<br>
|  |  |--analyse_window_gui.py<br>
|  |  |--clean_window_gui.py<br>
|  |  |--dialog_gui.py<br>
|  |  |--project_window_gui.py<br>
|  |  |--projectcontroller.py<br>
|  |  |--start_window_gui.py<br>
|  |--shared<br>
|  |  |--assets<br>
|  |  |  |--svg-icon.png<br>
|  |  |  |--datapilotlogo.png<br>
|  |  |  |--datapilotlogo.ico<br>
|  |  |  |--folder-icon.png<br>
|  |  |--ui<br>
|  |  |  |--__init__.py<br>
|  |  |  |--confirm_dialog.py<br>
|  |  |  |--language_toggle_button.py<br>
|  |  |  |--message_dialog.py<br>
|  |  |  |--sort_button.py<br>
|  |  |  |--theme_toggle_button.py<br>
|  |  |--__init__.py<br>
|  |  |--app_icon.py<br>
|  |  |--config.py<br>
|  |  |--helpOverlay.py<br>
|  |  |--language_manager.py<br>
|  |  |--paths.py<br>
|  |  |--style_light.qss<br>
|  |  |--style_dark.qss<br>
|  |  |--theme_manager.py<br>
|  |--__init__.py<br>
|--tests<br>
|  |--ai<br>
|  |  |--test_ai_service.py<br>
|  |  |--test_dataset_profiler.py<br>
|  |  |--test_recommendation_service.py<br>
|  |--database<br>
|  |  |--test_crud.py<br>
|  |--test.py<br>
|--.env.example<br>
|--.gitignore<br>
|--.gitlab-ci.yml<br>
|--alembic.ini<br>
|--database.db<br>
|--DataPilot.spec<br>
|--pyproject.toml<br>
|--README.md<br>
|--requirements.txt<br>
|--run.py<br>
`

## Running Tests


## Deployment / Build Executable
PyInstaller is used to package the desktop application into a standalone distributable executable. <br>
To generate the executable execute this command: `pyinstaller DataPilot.spec`<br>
this will create an artifact suitable for you machine OS (windows/MacOS)