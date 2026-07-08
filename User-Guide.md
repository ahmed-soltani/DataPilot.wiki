## System Requirements
DataPilot is a desktop application built with Python and PySide6, and has been tested on both Windows and macOS. No specific hardware requirements have been identified.<br> 
The application does not perform intensive local computation, and most processing (data cleaning, chart rendering) is lightweight for typical CSV file sizes.

An internet connection is required to use the AI Dataset Assistant, since dataset summaries, chart recommendations, and the Ask DataPilot chat feature rely on a cloud-hosted AI service accessed via OpenRouter.<br>
All other features project management, CSV import, data cleaning, chart creation, and the dashboard work fully offline.

## Installation
DataPilot is not currently distributed as a pre-built executable.<br> 
To run the application, you will need to build it yourself from the source code using PyInstaller, following the steps in the [Developer Guide](Developer-Guide) under **Deployment / Build Executable**.

Once built, the generated executable can be run directly. No additional installation steps or dependencies are required to launch the application.


## First Steps
When you launch DataPilot, you'll see the app's starting screen.

![Home View](uploads/Screenshots/Home1.jpg)

1. **Create your first project** : since no projects exist yet, this button starts the project creation flow. This is the entry point for all further work in DataPilot.
2. **Theme toggle** : switches the application between light and dark mode.
3. **Language toggle** : switches the application language between English and German.


## Features & Workflows
### Home View
Once you created and selected your first project, you'll be incoutered with this page:

![Home View](uploads/Screenshots/Home2.jpg)

1. **Project list** : shows all existing projects. Click a project to select it before opening, renaming, or deleting it.
2. **?** : opens the in-app help overlay for this view.
3. **Sort projects** : sorts the project list by name (A–Z / Z–A) or by creation date (newest / oldest first).
4. **New Project** : creates a new project and opens its workspace.
5. **Open** : opens the currently selected project.
6. **Rename** : renames the currently selected project.
7. **Delete** : permanently deletes the currently selected project, including all of its CSV files and charts.


### Project View
When you open a project for the first time, before any CSV has been added, you'll see an empty state with a drag-and-drop area:

![Project View](uploads/Screenshots/Project1.jpg)

1. **Back** : returns to the Home view (project list).
2. **Attach CSV** : opens a file picker to import a CSV. You can also drag and drop a file directly onto this view.

Once a CSV has been added, the project view shows it as a resource, along with the project's main actions:

![Project View](uploads/Screenshots/Project2.jpg)

1. **Back** : returns to the Home view (project list).
2. **Attach CSV** : opens a file picker to import a CSV.
3. **CSV list** : shows all CSV files attached to this project. Select a file before cleaning, charting, or removing it.
4. **Clean** : opens the cleaning view for the selected CSV.
5. **Charts** : opens the chart view for the selected CSV.
6. **Dashboard** : opens the dashboard for this project.
7. **Remove** : deletes the selected CSV from the project.

Double-clicking a CSV opens a page with a first basic analysis of the dataset:

![CSV View](uploads/Screenshots/Project3.jpg)

1. **AI button** : opens the AI Dataset Assistant for this CSV (see the AI Dataset Assistant section below).
2. **Select Column** : choose a numeric column to view its statistics (mean, max, min).


### AI Dataset Assistant
Opens when you click the AI button:

![AI Dataset Assistant — Overview](uploads/Screenshots/Ai1.jpg)

1. **Overview** : shows dataset statistics, an AI-generated explanation of the dataset, and a set of locally calculated "Verified Local Facts" that don't depend on the AI service. 
2. **Ask DataPilot tabs** : opens the Chatbot interface.

Below that, **Priority Actions** lists specific issues detected in the dataset, such as identifier-like columns, missing values, or outliers, each tagged by severity (Info, Warning, or Critical).

![AI Dataset Assistant — Priority Actions](uploads/Screenshots/Ai2.jpg)

Further down, **Recommended Charts** suggests visualizations based on the dataset's column types.<br>
At the buttom there is a short privacy note clarifying that only a compact summary of the dataset ,not the full CSV, is sent to the AI provider.

![AI Dataset Assistant — Recommended Charts](uploads/Screenshots/Ai3.jpg)

Switching to the **Ask DataPilot** tab lets you ask free-text questions about the dataset.

![Ask DataPilot](uploads/Screenshots/Ai4.jpg)

1. **Clear chat** — resets the conversation.
2. **Starting questions** — pre-written prompts you can click to get started.
3. **Message input & Send** — type and submit your own question.


### Data Cleaning View
Opened via the **Clean** button from the Project view. Cleaning operations are organized into an expandable checklist, each item targeting a specific type of data issue.

![Cleaning Checklist](uploads/Screenshots/Clean1.jpg)

1. **Clean Checklist** : expandable sections for each cleaning operation: dropping specific columns, dropping missing values, removing outliers, dropping duplicates, fixing inconsistent values, fixing invalid values, and fixing data types.
2. **Edit** : opens the Data Editor for manual, cell-by-cell editing (see below).
3. **More data (max. 1000)** : expands the preview from 10 rows to up to 1,000 rows.

Expanding a checklist item reveals its specific options. For example, **Drop specific columns**, **Drop missing values**, and **Drop outliers** each list the dataset's columns (or numeric columns only, for outliers) as selectable buttons.

![Cleaning Checklist — expanded](uploads/Screenshots/Clean2.jpg)

Once your selections are made across the checklist, scrolling down reveals the dataset preview and the action to apply the chosen operations.

![Cleaning Checklist — preview and apply](uploads/Screenshots/Clean3.jpg)

4. **Clean Data** : applies all selected cleaning operations and generates a new file with the changes, leaving the original CSV unchanged.

### Data Editor
Opened via the **Edit** button from the Cleaning Checklist. Allows direct, manual editing of individual cells. Editing a CSV this way creates a new file with an `_edit` suffix, keeping it distinct from both the original file and any `_clean` output, so that the original data is never overwritten.

![Data Editor](uploads/Screenshots/Clean_Edit.jpg)

1. **Undo** : reverts the last change made in the Data Editor.
2. **Redo** : re-applies a change that was just undone.
3. **Rename CSV** : renames the current CSV file.
4. **Add Row** : appends a new empty row to the dataset.

Right-clicking a cell in a numeric column with missing values opens a fill-value menu, offering several methods to fill the missing value.

![Data Editor — fill value menu](uploads/Screenshots/Clean_Edit2.jpg)

5. **Fill value options** : Median, Interpolation, KNN, Linear Regression, or Random Forest.
6. **Save Changes** : persists all edits made in the Data Editor.


### Chart View
When no charts exist yet for a CSV, you'll see an empty state.

![Charts — empty](uploads/Screenshots/Chart1.jpg)

1. **Create your first chart** : opens the chart creation dialog.

Once charts exist, they're listed here, and can be added to, modified, or deleted.

![Charts — saved](uploads/Screenshots/Chart2.jpg)

2. **Saved charts list** : select a chart before modifying or deleting it.
3. **Add** : opens the chart creation dialog.
4. **Modify** : opens the modification dialog for the selected chart.
5. **Delete** : removes the selected chart.

#### Creating a chart
The creation dialog lets you configure a new chart in three sections: **Dataset** (the CSV file the chart is based on), **General settings** (chart type, name, title, and color), and **Axis settings** (X/Y axis columns and orientation).

![Create chart dialog — top](uploads/Screenshots/Chart_creation_dialog1.jpg){width=400}

Scrolling down reveals **Data Options**, letting you set a sort order and limit the number of categories shown (up to 1,000), which is useful for datasets with many unique values.

![Create chart dialog — Data Options](uploads/Screenshots/Chart_creation_dialog2.jpg){width=400}

1. **Cancel** : closes the dialog without creating the chart.
2. **Add** : creates the chart with the configured settings.

#### Modifying a chart
The modification dialog uses the same layout as chart creation, pre-filled with the selected chart's current settings.

![Modify chart dialog](uploads/Screenshots/Chart_modification_dialog1.jpg){width=400}

1. **Cancel** : discards changes.
2. **Save changes** : applies the updated settings to the chart.

#### Viewing a chart
Double-clicking a saved chart opens an interactive preview.

![Interactive chart preview](uploads/Screenshots/Chart3.jpg)

1. **Plotly toolbar** : standard Plotly controls: download as PNG, zoom, pan, select, and reset the view.


### Dashboard
The dashboard lets you arrange and interact with charts from the current project.

![Dashboard](uploads/Screenshots/Dashboard.jpg)

1. **Create chart** : opens the chart View directly from the dashboard.
2. **Export PDF** : exports the current dashboard layout as a PDF.
3. **Add existing chart** : a dropdown listing charts not yet on the dashboard; selecting one adds it to the canvas.
4. **Canvas** : the dashboard's 2D layout area, where charts can be freely positioned.
5. **Chart card** : an added chart on the canvas. Charts can be resized, repositioned by dragging, and removed using the **×** button in the top-right corner of the card.