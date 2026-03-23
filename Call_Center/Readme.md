# Call Center Analytics Dashboard 📞

## 📝 Project Description  
This project is an interactive Power BI dashboard simulating a consulting case for a Call Center. The main objective is to analyze customer service performance using historical data from March 2023. This dashboard helps identify improvement areas, evaluate agent performance, and measure customer satisfaction.

## 🗂️ Data Source  
The dataset contains 1,009 call records. The database includes the following variables:  
* **Date:** Call date (March 2023).  
* **Agent:** Name of the agent handling the call.  
* **Department:** Call reason (Cancellations, Claims, Sales, Exchanges).  
* **Resolution Status:** Whether the issue was resolved ("Y" for Yes, "N" for No).  
* **Response Time:** Waiting time in seconds.  
* **Call Duration:** Total call time.  
* **NPS (Satisfaction Score):** Customer rating (Scale from 1 to 5).  

## 🛠️ Data Transformation (ETL)  
Data processing was performed using **Power Query**, applying the following steps:  
* Splitting columns containing grouped data.  
* Standardizing and replacing values.  
* Removing redundant or unnecessary columns to optimize the data model.  

## 📊 Visualizations and Key Metrics  
![**KPI Cards:** Total calls, average satisfaction, and average response time.](KPI_Cards.png)    
![**Donut Chart:** Resolution status distribution (Resolved vs. Unresolved).](Donut_card.png)    
![**Horizontal Bar Chart:** Number of calls handled per agent.](Horizontal_bar.png)  
![**Treemap:** Call distribution by department. ](Treemap.png)
![**Column Chart:** Daily call trend. ](Colum_chart.png)  

## 💻 Tools Used  
* Power BI Desktop  
* Power Query  