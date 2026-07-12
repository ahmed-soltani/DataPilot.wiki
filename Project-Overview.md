## Description:
DataPilot is a desktop application for working with CSV files. It provides a no-code interface for importing, cleaning, analyzing, and visualizing datasets. It combines project management, data cleaning, and visualization in one local application. In addition, DataPilot offers AI-assisted support for chart recommendations, data analysis, and data cleaning suggestions.

The primary goal of DataPilot is to make CSV-based data analysis accessible to users without requiring expertise in data science or programming. Instead of writing scripts using tools such as Jupyter Notebooks or pandas, users can work with their data through a guided graphical user interface.

Core capabilities:
- Manage isolated project workspaces, each containing its own CSV files, charts, and dashboard.
- Import and preview CSV files, with a first look at summaries and basic statistics.
- Clean common data quality issues such as missing values, duplicates, outliers, and inconsistent data types.
- Build static and interactive charts to explore and communicate the data.
- Get AI-assisted suggestions for charts and data cleaning.
 

## Use Case:
Meike is a project manager at a medium-sized company who regularly analyzes business data. 
For a current project, she receives several CSV files and needs to identify trends and correlations to support a decision — but she has no background in data analysis, existing tools feel either too technical or too rigid, building visualizations takes too long, and comparing several datasets by hand is error-prone.

DataPilot provides Meike with a guided, no-code workflow that enables her to clean, explore, analyze, and visualize CSV data independently.

**The target audience** consists of users who regularly work with CSV files and require a guided local application for basic data analysis tasks. This includes students, project teams, beginners in data analysis, and users who want to inspect datasets without directly using programming languages, Jupyter Notebooks, or scripting frameworks.<br>
The application is especially useful for small to medium-sized datasets where local desktop processing is sufficient and where users benefit from a visual workflow.

## Team & Responsibilities
During the project, tasks were distributed among small groups of two team members and managed through GitLab tickets containing acceptance criteria and a defined Definition of Done.<br>
Responsibilities were not strictly separated. Major architectural and organizational decisions were discussed collectively during the weekly project meetings.


| Name | Matrikelnummer | Responsibility |
| ---- | -------------- | -------------- | 
| Ahmed Soltani<br>Youssef El Fekih | 100972<br>100961 | - Chart feature<br>- Data validation<br>- Dashboard feature<br>- ML feature<br>- AI Chatbot integration<br>- Tech stack research<br>- Corporate design<br>- Bug fixing<br>- Documentation |
| Berke Girgin<br>Yusuf Can | 920258<br>104851 | - File management feature<br>- Dashboard<br>- Presentation |
| Leon Boyi<br>Yusuf Acikalin | 921827<br>922060 | - Overall project architecture and boilerplate setup<br>- Style definition and UI design<br>- Internationalization and language switching<br>- Theme management (light/dark mode)<br>- CI/CD pipeline<br>- Project management feature<br>- Data and CSV cleaning feature<br>- Bug fixes<br>- Presentation and live demo |

## Links & Access
| Resource | Link |
| -------- | ---- |
| Pitch | [DataPilot Pitch](https://gitlab.bht-berlin.de/project_bachelor/ss26/datapilot/datapilot/-/wikis/uploads/fe130aa1cf177880f8485e7f8215f821/Data_Pilot_Pitch.pdf) |
| Gitlab repository | [repo](https://gitlab.bht-berlin.de/project_bachelor/ss26/datapilot/datapilot) |
| Final presentation | [DataPilot Final presentation](uploads/9bd95535318a576a57782dcbbd31068d/Abschlusspraesentation_DataPilot.pdf) |


## Sources & AI-Disclaimer
The project uses several external open-source Python libraries, including PySide6, pandas, NumPy, Matplotlib, Plotly, pytest, PyInstaller, SQLModel and Alembic.<br>
AI-based tools were used to support brainstorming, documentation drafting, wording improvements, code generation, and the creation of the application's logo.


## Glossary
| Term | Meaning in this project |
| ---- | ------ |
| Project | An isolated workspace within DataPilot that contains CSV files, charts, dashboards, and related analysis results. |
| Chart | A visual representation of selected data columns. |
| Dashboard | An overview page that summarizes project-related data and visualizations. |
| Persistence | The process of storing project data and metadata so that they remain available after restarting the application. |

## Licenses
| Library | License |
| ------- | --------- |
| PySide6 | GPL / LGPL |
| pyinstaller | GPL 2.0 |
| pytest | MIT |
| numpy | BSD |
| pandas | BSD |
| matplotlib | BSD |
| plotly | MIT |
| sqlmodel | MIT |
| alembic | MIT |
| requests | Apache 2.0 |
| python-dotenv | BSD |
| scikit-learn | BSD |
| folder icon | [link](https://www.iconpacks.net/free-icon/folder-1484.html) |
| csv icon | [link](https://www.iconpacks.net/free-icon/csv-1518.html) |[Abschlusspraesentation_DataPilot.pdf](uploads/9bd95535318a576a57782dcbbd31068d/Abschlusspraesentation_DataPilot.pdf)