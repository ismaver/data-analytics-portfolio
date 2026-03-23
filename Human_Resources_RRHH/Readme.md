# Human Resources Dashboard - Employee Profile 👥

## 📝 Project Description  
This Power BI project focuses on the Human Resources area. Its purpose is to analyze the profile of active employees, evaluate hiring trends over time, and monitor employee performance across departments.

## 🗂️ Data Source and Model  
The analysis is based on a dataset containing 207 active employees. The data model consists of two main tables connected through the **Department Code**:  
1. **Employees:** Includes ID, birth date, age, hiring date, salary, position, performance rating, and satisfaction index.  
2. **Departments:** Contains department information and corresponding manager.  

## 🛠️ Data Transformation (Power Query)  
* Promoting headers for proper data structure.  
* Splitting columns to separate salary and position.  
* Assigning data types for financial data.  
* Handling null values.  
* Creating an **Age Range** column using grouped intervals.  

## 🧮 DAX Measures  
* `Total Employees` = `COUNTROWS(Employees)`  
* `Salary Cost` = `SUM(Employees[Salary])`  

## 📊 Visualizations  
![**Matrix/Table:** Summary by department including employee count, manager, and average salary. ](Matriz_table.png) 
![**Column Chart:** Hiring trends over time.  ](Timeline.png)
![**Clustered Column Chart:** Performance classification.](Column_Chart.png)
![**Bar/Column Chart by Age:** Employee distribution by age range.](Column_Age.png)
![**Slicer:** Interactive filter by department.](Slicer.png)