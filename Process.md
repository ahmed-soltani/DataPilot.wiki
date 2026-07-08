## Meeting protocol
The team met every *Tuesday* at the university to discuss the progress of each subgroup, review the work completed during the previous week, and plan the tasks for the current sprint. The primary communication channel throughout the project was a *WhatsApp* group, while a dedicated *Discord* server was used for asynchronous communication. Team members posted short daily stand-up updates on Discord whenever they had worked on the project.

Following the weekly meeting with the supervising professor, the team held a short internal meeting to discuss the feedback received and adjust the sprint plan if necessary.<br>
Sprint planning was carried out collaboratively: the team collectively decided which features would be implemented during each sprint and created the corresponding *GitLab tickets*. While the feature scope was agreed upon as a group, each subgroup was responsible for defining the detailed acceptance criteria and the corresponding Definition of Done for its assigned tasks.


## Sprint 1
- **Technology exploration and prototype:** The team evaluated different technologies and agreed on a Python-based desktop application using PySide6. A small prototype was developed to verify that CSV files could be imported and visualized successfully, confirming the suitability of the selected technology stack.

- **Project infrastructure:** The repository structure, boilerplate code, and development environment were established. The persistence layer was designed using SQLModel with SQLite and Alembic migrations, while CSV files were stored locally on the file system instead of in the database.

- **Architecture and data model:** Initial architectural decisions were made, including the introduction of projects as isolated workspaces, the basic database schema, and the feature-oriented project structure.

- **Chart feature foundation:** A first version of the chart feature was implemented, including chart creation, modification, rendering, persistence, and validation. This provided the technical basis for future visualization features.

- **Requirements and user flow:** Initial use cases and a user workflow were defined to guide feature prioritization and implementation throughout the project.


## Sprint 2
- **Feature-oriented development:** Work was organized into smaller subgroups, with GitLab tickets containing acceptance criteria and a Definition of Done. Development focused on complete vertical features rather than isolated technical components.

- **Project management:** The project feature was completed, allowing users to create, rename, delete, and manage isolated workspaces containing their own CSV files, charts, and analysis results.

- **Chart feature expansion:** The visualization module was extended to support bar, line, scatter, and histogram charts. The chart creation and modification dialogs were refined, additional validation rules were introduced, and persistence was improved.

- **File management:** CSV files could now be imported via file selection or drag-and-drop. Uploaded files were stored in the project's directory structure, while only their relative paths were persisted in the database.

- **Application infrastructure:** A centralized styling system was introduced, and a CI/CD pipeline was configured to automatically build and validate the project whenever changes were pushed to the repository.


## Sprint 3
- **Prototype preparation:** Development focused on preparing a functional prototype for the upcoming playtest by integrating the project's major features into a coherent workflow.

- **Improved chart integration:** The chart feature was connected to real project data. Instead of using placeholder data, chart dialogs now read the columns directly from imported CSV files and applied additional validation for numeric and categorical data.

- **UI and usability improvements:** The application's navigation was redesigned to reduce unnecessary pop-up windows. Help overlays were introduced for each view, reusable dialog components were created, and error handling was standardized throughout the application.

- **Dashboard prototype:** Development of the dashboard feature began, providing the foundation for combining multiple charts into a single overview page.

- **Bug fixing and refactoring:** Several issues from previous sprints were resolved, including foreign-key relationships, dialog behavior, duplicated validation logic, and integration of the visualization feature into the main application window.

- By the end of the sprint, a prototype was ready to be shown at the playtest.


## Sprint 4
- **Playtest evaluation:** The prototype was tested by external users, and the collected feedback was analyzed. The results were used to identify usability improvements, validate existing features, and prioritize the remaining development work.

- **Language and theme support:** Internationalization was implemented, allowing users to switch between English and German. In addition, both light and dark themes were introduced with persistent user preferences.

- **Dashboard development:** The first functional version of the dashboard feature was implemented, allowing users to display multiple charts within a project and providing the foundation for further layout improvements.

- **Validation and usability improvements:** Numerous issues related to project management and chart creation were resolved, improving validation, resource handling, and the overall user experience.

- **AI research:** Different approaches for integrating AI into DataPilot were evaluated. The team investigated cloud-based language models and designed an architecture for AI-assisted chart recommendations and data analysis.


## Sprint 5
- **Data cleaning feature:** The data cleaning workflow was completed, allowing users to detect and resolve common data quality issues such as missing values, duplicates, invalid data types, inconsistent values, and outliers while preserving the original dataset.

- **Dashboard redesign:** The dashboard feature was substantially reworked into a persistent dashboard that stores and displays charts, allowing users to freely arrange them on a 2D canvas. 

- **Chart improvements:** Additional configuration options were introduced, including sorting and limiting displayed values, making visualizations more useful for larger datasets.

- **AI-assisted recommendations:** An AI-powered recommendation system was implemented to analyze uploaded datasets and suggest suitable chart visualizations using a large language model.

- **Polish and bug fixes:** The final development sprint focused on improving consistency across the application by refining the user interface, resolving usability issues, and fixing remaining bugs identified during testing.


## Sprint 6 (6th meet with prof)
- **Final AI functionality:** The AI feature was completed by introducing an interactive chatbot that allows users to ask natural-language questions about their uploaded datasets. The chatbot combines locally generated dataset analysis with responses from a large language model to provide contextual insights.

- **Dashboard export:** A PDF export function was added, enabling users to generate reports from the dashboard containing the selected visualizations.

- **Application polish:** The final sprint focused on refining the overall user experience through bug fixes, UI consistency improvements, and small usability enhancements across all major views of the application.

- **Documentation:** The project documentation was completed, including the developer guide, user guide, architecture and UML diagrams, process documentation, and other supporting materials.

- **Presentation and project finalization:** The team prepared the final presentation and rehearsed a live demonstration showcasing the complete application workflow, from CSV import and data cleaning to visualization, AI-assisted analysis, dashboard creation, and PDF export. The remaining issues were resolved, and the project was finalized for submission.

