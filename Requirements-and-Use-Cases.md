# Requirements and Use Cases

## Functional Requirements
FR#001: The application must allow user to switch the language settings.<br>
FR#002: The application must allow user to switch between light and dark themes.<br>
FR#003: The application must provide the user with help overlay everywhere.<br>
FR#004: The application must provide the user with a way to go back to previous pages/views.<br>

FR#100: The application must allow user to create multiple projects.<br>
FR#110: The application must allow user to open existing project.<br>
FR#120: The application must allow user to rename existing project.<br>
FR#130: The application must allow user to delete existing project.<br>

FR#200: The application must allow user to import CSV files.<br>
FR#210: The application must allow user to preview CSV files.<br>
FR#211: The application must provide statistics and metadata of the imported CSV file.<br>
FR#220: The application must allow user to modify CSV files.<br>
FR#230: The application must allow user to delete CSV files.<br>
FR#240: The application must allow the user to drop one or more selected columns.<br>
FR#241: The application must allow the user to drop rows with missing values.<br>
FR#242: The application must allow the user to remove outliers in one or more selected numeric columns.<br>
FR#243: The application must allow the user to drop duplicate rows.<br>
FR#244: The application must allow the user to fix inconsistent values in a column.<br>
FR#245: The application must allow the user to fix invalid values in a column.<br>
FR#246: The application must allow the user to fix/convert column data types.<br>
FR#247: The application must allow the user to fill missing values using a selected method.<br>

FR#300: The application must provide a data editor allowing direct inline editing of individual cell values.<br>
FR#310: The application must allow the user to add new rows to the dataset via the data editor.<br>
FR#320: The application must allow the user to rename the CSV file from within the data editor.<br>
FR#330: The application must warn the user of unsaved changes before exiting the data editor.<br>
FR#340: The application must allow the user to undo/redo changes made in the data editor.<br>

FR#400: The application must allow user to create bar chart.<br>
FR#401: The application must allow user to create line chart.<br>
FR#402: The application must allow user to create scatter chart.<br>
FR#403: The application must allow user to create histogram chart.<br>
FR#410: The application must allow user to modify charts.<br>
FR#420: The application must allow user to rename charts.<br>
FR#430: The application must allow user to delete charts.<br>
FR#440: The application must be able to generate a chart as both a static PNG image and an interactive html instance.<br>
FR#441: The application must allow user to interact with the charts.<br>
FR#442: The application must allow the user to capture a specific region of an interactive chart.<br>

FR#500: The application must allow user to open the dashboard.<br>
FR#510: The application must allow user to add charts to the dashboard.<br>
FR#520: The application must allow user to remove charts from the dashboard.<br>
FR#530: The application must allow user to resize charts in the dashboard.<br>
FR#540: The application must persist the position of charts in the dashboard.<br>

FR#600: The application must provide an AI button accessible from every view, opening the AI Dataset Assistant.<br>
FR#610: The AI Dataset Assistant must display dataset statistics.<br>
FR#611: The AI Dataset Assistant must generate a natural-language summary of the dataset's content and quality.<br>
FR#612: The AI Dataset Assistant must display verified facts computed locally independent of the AI-generated summary.<br>
FR#613: The application must provide the user with AI assisted data cleaning recommendation.<br>
FR#614: The AI Dataset Assistant must list priority issues for the dataset, each with a short explanation.<br>
FR#620: The AI Dataset Assistant must recommend chart types based on detected column types, including the reasoning and axis/column choices for each suggestion.<br>
FR#630: The application must provide the user with AI chatbot.<br>
FR#631: The application must provide example starting questions to guide the user's first interaction with the chatbot.<br>
FR#632: The application must allow the user to ask free-text questions about the dataset via a chat interface.<br>


## Non-Functional Requirements
NFR#001: The application must run locally without requiring a server.<br>
NFR#002: The application must support datasets column up to 1000 unique values.<br>
NFR#003: The application should provide response times of under 5s.<br>
NFR#004: The application must disclose to the user, in-app, what data is transmitted to external AI services and what is processed locally (privacy/transparency).<br>
NFR#005: The application must remain usable if the external AI service is unavailable.<br>
NFR#006: Core application features must not depend on AI connectivity.<br>
NFR#007: The application must not alter the original CSV file during cleaning; all cleaning operations must produce a separate output file.<br>
NFR#008: The application must run as a packaged executable on both Windows and macOS.<br>
NFR#009: The user interface must remain consistent across views.<br>


## Use cases
### Use case #01: Home view
![Home view](uploads/diagrams/UC-home.png)


### Use case #02: Project View
![Project View](uploads/diagrams/UC-project.png)

### Use case #03: Chart View
![Chart View](uploads/diagrams/UC-chart.png)

### Use case #04: Dashboard View
![Dashboard View](uploads/diagrams/UC-dashboard.png)

### Use case #05: AI View
![AI View](uploads/diagrams/UC-AI.png)
