# DataPilot Implementation Process #

---

### Sprint 1 ###

At first, we did not know which tech-stack we want to use for our project.
We explored several options and discussed different approaches as a team. 

However, we quickly aligned on a stack that seemed both practical and powerful for building a desktop-based data analysis application.

Initial tech-stack:

- PySide6\>=6.6
- matplotlib\>=3.8
- seaborn\>=0.13
- numpy\>=1.26
- pandas\>=2.1
- scikit-learn\>=1.4
- pytest\>=8.0
- pytest-qt\>=4.4
- pyinstaller\>=6.5

This combination allowed us to cover GUI development, data processing, machine learning, visualization, testing, and packaging.


In order to make sure that the tech-stack is compatible we implemented the most basic application possible without detailed logic.

Our application consisted of a basic GUI with no more logic than pressing analyze which plotted an already existing CSV file in our directory.
The experiment was positive, the tech-stack works.

After that, we encountered uncertainties:
- We had no idea about the persistency of databases
- The current plotting approach felt too static
- We questioned whether matplotlib would be sufficient for long-term use

We started exploring more interactive visualization options.

- We evaluated Plotly as a potential alternative for interactive charts  
- Alembic is our solution for persistency 
- We learned that Jupyter Notebooks, while useful for exploration, are not ideal for integrating interactive plots into a desktop application  
- Our existing bar chart feature was refined and extended during this phase  

At the end of the first sprint, we have some key takeaways:
- The chosen tech stack is functional and suitable as a foundation  
- A basic end-to-end flow (CSV → plot) is achievable  
- Important architectural questions (e.g., persistence, interactivity) were identified early  
- The team developed a shared understanding of goals, challenges, and next steps  

---

### Sprint 2 ###

Since our tech-stack is working we now had to think about the structure and execution of tasks. 

We needed to define a clear hierarchy and sequence of tasks:
- What is the most logical order to build the application?
- Which components depend on each other?
- What risks could occur, and when should we address them?

We started to create groups of two in order to distribute the tasks.

Therefore, for each task in GitLab we created acceptance criteria and definition of done.

**1. Project-Feature**

We have to implement the first version of how our project feature for DataPilot would look like.

The application should allow the users to create and manage individual projects to better organize their data and analyses.

Each project acts as an isolated workspace containing its own CSV files, results, and visualizations.

**2. Bar and general chart feature**

We have to implement the first version of chart visualization features for DataPilot.

This feature is responsible for transforming processed data into meaningful visual representations. 
It is a core part of the application, as it directly enables users to interpret and understand their CSV data.


**3. File management**

We have to implement the logic of our file management system. 

This component is responsible for handling all interactions with user-provided data.  
It forms the foundation of the application, since all further processing and analysis depend on correctly loaded and validated input data.

---

### Sprint 3 ###

We have to prepare a final prototype for the upcoming playtest. Therefore, we created several tasks.

**1. Design of the GUI and help functions**

In this task we want to improve the GUI, especially the user experience should be improved. 
- Unnecessary buttons e.g. renaming a button if there is no project already should be invisible for the user
- The chart GUI and the project GUI are not connected together, this has to be fixed to only have one application
- There should be some helping functions for the user in case the user does not know or understand how navigation is possible inside the application

**2. Establishing a CSV connection to the chart feature**

- The chart creation dialog currently uses a hardcoded placeholder DataFrame. Now that users can upload CSV files within a project, the chart feature should read the actual columns from that file.

**3. Dashboard feature**

- We have to implement the first version of how our dashboard feature for DataPilot would look like.

The dashboard provides a visual overview of processed data, including charts and plots. It serves as the main interface for users to quickly understand insights within a selected project.