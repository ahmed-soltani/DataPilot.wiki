# Standard user flow – DataPilot

## Goal
Our application DataPilot is self-understanding, guiding the user from data import to final report export in a structure and linear process.

---

## 1. App Entry
- User launches the desktop application
- Landing screen provides:
  - “ Sign in (if not already)
  - “Open Project”
  - “Recent Sessions”
  - 
---

## 2. Recent Sessions (If existing)
- User opens recent sessions
- Recent CSV analysis and charts get displayed

## 3. Open Project
- User has to create a project

## 4. File Upload
- User imports one or multiple CSV files
- Supported interactions:
  - Drag & drop
  - Upload function
---

## 5. Data Cleaning
- User prepares dataset for analysis:
  - Remove columns
  - Filter rows
  - Handle missing values (drop, fill, replace)
  - Convert data types

System behavior:
- Validates file format and encoding

## 6. Exploration
- User explores the dataset:
  - Summary statistics (mean, median, std)
  - Correlation analysis
  - Grouping and aggregation
  - Filter-based slicing

System behavior:
- Interactive updates of views
- Fast query execution for exploration

---

## 7. Visualization
- User creates visualizations:
  - Scatter plots
  - Line charts
  - Bar charts
  - Histograms

Configuration options:
  - X / Y axis selection
  - Aggregation level
 
System behavior:
- Interactive Plotly rendering
- Live preview on configuration changes

---

## 8. Modeling 
- User builds simple models:
  - Regression
  - Classification
  - Clustering

Configuration:
  - Feature selection (X)
  - Target variable (Y)
  - Model type selection

System behavior:
- Our trained models start processing

---

## 9. Report Export
- User generates a final report containing:
  - Data summary
  - Visualizations
  - Model results

Export options:
  - PDF report
  - HTML report
  - CSV (cleaned dataset)
  - Image exports (plots)

System behavior:
- Report builder compiles structured document
- Export or save to project directory

---