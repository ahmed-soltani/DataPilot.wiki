## Description & Use Case

### Description:
DataPilot is a desktop application for working with CSV files. It provides a no-code interface for importing, cleaning, analyzing, and visualizing datasets — combining project management, data cleaning, and visualization in one local application, with AI assistance for chart suggestions and analysis support.

The goal of DataPilot is to make CSV-based data work accessible to users who want a structured workflow without needing expertise in data science or programming. Rather than writing scripts in tools like Jupyter or pandas directly, users interact with a guided GUI.

Core capabilities:
- Manage isolated project workspaces, each containing its own CSV files, charts, and results
- Import and preview CSV files, with a first look at summaries and basic statistics
- Clean common dataset issues: missing values, duplicates, outliers, inconsistent types
- Build static and interactive charts to explore and communicate the data
- Get AI-assisted suggestions for charts, cleaning, and dashboard layout
 

### Use Case:
Meike is a project manager at a medium-sized company who regularly analyzes business data. 
For a current project, she receives several CSV files and needs to identify trends and correlations to support a decision — but she has no background in data analysis, existing tools feel either too technical or too rigid, building visualizations takes too long, and comparing several datasets by hand is error-prone.

DataPilot gives Meike a guided, no-code way to clean, explore, and visualize her CSV data herself.

**The target audience** consists of users who work with CSV files and need a guided local tool for basic data analysis. This includes students, project teams, beginners in data analysis and users who want to inspect datasets without directly using Jupyter notebooks or writing scripts.
The application is especially useful for small to medium-sized datasets where local desktop processing is sufficient and where users benefit from a visual workflow.

## Team & Responsibilities
During the project, tasks were distributed in small groups of two and managed through GitLab tickets with acceptance criteria and a definition of done.
This wasn't a strict split of responsabilities. Descusions about major decision took place at the weekly meetups.

| Name | Matrikelnummer | Responsibility |
| ---- | -------------- | -------------- | 
| Ahmed Soltani<br>Youssef El Fekih | 100972<br>100961 | - Chart feature<br>- Data validation<br>- Dashboard feature<br>- ML feature<br>- AI Chatbot<br>- tech stack research<br>- corporate design<br>- Bug fixes |
| Leon Boyi<br>Yusuf Acikalin | 921827<br>922060 | - File management feature<br>- Dashboard |
| Berke Girgin<br>Yusuf Can | 920258<br>104851 | - Overall project structure/ boilerplate code<br>- Style definition<br>- language switch<br>- color theme<br>- CI/CD pipeline<br>- Project feature<br>- Data/CSV cleaning feature<br>- Bug fixes |

## Links & Access
| Resource | Link | Notes |
| -------- | ---- | ----- |
| Pitch | [DataPilot Pitch](https://gitlab.bht-berlin.de/project_bachelor/ss26/datapilot/datapilot/-/wikis/uploads/fe130aa1cf177880f8485e7f8215f821/Data_Pilot_Pitch.pdf) | N/A |
| Gitlab repository | N/A | couldn't link to it because of restriction on the gitlab side |
| Final presentation | [Final Presentation]() | N/A |

## Sources & AI-Disclaimer
The project uses external open-source Python libraries such as PySide6, pandas, numpy, Matplotlib, Plotly, scikit-learn, pytest, PyInstaller, SQLModel and Alembic. The exact license information should be verified before final submission.
AI tools have been used to support brainstorming, documentation drafting, wording improvements or code generation, generating the App logo.

[folder icon](https://www.iconpacks.net/free-icon/folder-1484.html)
[csv icon](https://www.iconpacks.net/free-icon/csv-1518.html)


## Glossary
| Term | Meaning in this project |
| ---- | ------ |
| Project | An isolated workspace inside DataPilot that contains CSV files, charts and related results. |
| Chart | A visual representation of selected data columns. |
| Dashboard | An overview page that summarizes project-related data and visualizations. |
| Persistence | Saving project data and metadata so it remains available after restarting the application. |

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