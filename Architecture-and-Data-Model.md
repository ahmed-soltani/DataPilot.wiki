# Architecture and Data Model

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

While the Entity-Relationship diagram focuses on persistent data, the class diagram provides a broader view of the application's object structure. Besides the database entities, it also illustrates important classes, their attributes, and their relationships within the application's architecture.

![Class Diagram](uploads/diagrams/class_diagram.png)

## Design Decisions


## Tech Stack

