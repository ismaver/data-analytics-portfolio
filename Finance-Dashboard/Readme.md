# Financial and Sales Tracking Dashboard (Brazil Stores)

## 📝 Project Description  
This dashboard provides detailed commercial and financial tracking for a network of physical stores located in Brazil. It analyzes sales performance across different products throughout 2023, allowing identification of top-performing stores, revenue distribution, and commission calculation.

## 🗂️ Data Model  
The project analyzes 4,761 transactions within a relational model of three tables:  
1. **Stores:** Store code, name, city, state, longitude, and latitude.  
2. **Products:** Catalog including items such as headphones, bottles, sneakers, and backpacks.  
3. **Sales Records:** Transaction ID, date, store code, product ID, quantity sold, and unit price.  

## 🛠️ Data Transformation  
* Standardizing product names.  
* Creating a **Revenue** column in Power Query.  
* Adjusting data types for monetary and geographic values.  

## 🧮 DAX Measures  
* `Total Revenue` = `SUM(Sales[Revenue])`  
* `Commission` = `[Total Revenue] * 0.05`  

## 📊 Visualizations and Advanced Techniques  
![**Table with Conditional Formatting:** Revenue contribution by store. ](Table_conditional.png)
![**Interactive Map:** Geographic distribution of stores.](Interactive_map.png)
![**Product Slicer:** Interactive product filter. ](Product_Slicer.png)
 