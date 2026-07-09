## System Architecture
DataPilot follows a layered desktop architecture built with PySide6 that separates the user interface, application logic, and data persistence into distinct layers.<br> 
The graphical user interface consists of windows and dialogs that handle user interactions but never communicate directly with the database or file system. Instead, UI components delegate operations to controllers and service classes, which encapsulate the application's business logic.<br>
These services interact with the persistence layer, responsible for managing project data using SQLModel with a local SQLite database (managed through Alembic migrations), as well as handling file-system operations such as CSV and chart storage.<br> 
They also communicate with data-processing modules responsible for CSV analysis, data cleaning, visualization, and AI-assisted recommendations.<br>
This separation of concerns improves maintainability, testability, and extensibility by keeping presentation logic independent from business logic and data persistence, allowing individual features such as charts, dashboards, and AI functionality to be developed and tested independently of the graphical user interface.

![Component Diagram](uploads/diagrams/component_diagram.png)

## Data Model 
The application's data model consists of a small set of persistent entities that represent projects, charts, and dashboards.<br> 
These entities are stored in a local SQLite database using SQLModel as the ORM.<br> 
The Entity-Relationship diagram illustrates the database schema and the relationships between the persisted entities.

![ER Diagram](uploads/diagrams/ER_diagram.png)

## Design Decisions

### Desktop application
A desktop application was chosen because the project focuses on local CSV analysis and does not require server-side infrastructure or multi-user access.

### Python as the core language
Python was chosen because most team members already had experience with it, and it provides mature libraries covering every layer we needed: GUI (PySide6), data processing (pandas), and machine learning (scikit-learn); avoiding the need to mix languages across the stack.

### PySide6 over Tkinter for the GUI
The choice was between Tkinter and PySide6. PySide6 was chosen for its wider range of built-in components, native desktop look and feel, and support for more advanced widgets and dialogs than Tkinter offers out of the box.

### Plotly alongside Matplotlib for charts
Matplotlib was used first, for plotting charts and generating static chart images. As development progressed, the team wanted higher-quality, interactive charts, which led to introducing Plotly for interactive HTML-based chart previews. Matplotlib-generated static images were kept for thumbnails in the chart list and dashboard, so both libraries are used for different purposes rather than one replacing the other.

### SQLModel and Alembic for persistence
Handwritten SQL was avoided in favor of SQLModel as the ORM, paired with Alembic for schema migrations. This was chosen specifically to support schema evolution across a 6-person team working in parallel, where handwritten SQL migrations would be error-prone and hard to coordinate.

### CSV files stored on disk, not in the database
Large CSV files are stored in a local folder structure rather than inside SQLite. Only project and file metadata is persisted in the database. This avoids bloating the database with large binary/text blobs and keeps file access fast and simple.

### Cloud-hosted AI instead of a local model
A locally hosted LLM (e.g. via Ollama) was considered, but rejected due to hardware requirements (20–40 GB RAM). A cloud-hosted model accessed via OpenRouter was chosen instead, keeping the app lightweight and avoiding a large local dependency.<br> 
To address privacy concerns, only a compact, locally computed dataset profile is sent to the AI service, not the raw CSV data.

### Light and dark theme support
Theme support was added after the team recognized that development had focused heavily on functionality, with less attention paid to visual polish. Adding light/dark modes was a deliberate step toward improving the app's overall presentation.

### English and German language support
Multi-language support was added after playtest feedback specifically raised the app being English-only as a limitation for non-native speakers.


## Tech Stack

**Language:** Python

**GUI / Frontend**
PySide6

**Data Processing & Analysis**
pandas, numpy, scikit-learn

**Visualization**
matplotlib, plotly

**Persistence**
SQLite, SQLModel, alembic

**Testing**
pytest

**Packaging / Deployment**
pyinstaller, GitLab CI/CD

**External Services**
OpenRouter (LLM API access)