Food Delivery Data Analysis (EDA)
Project Overview
This project performs Exploratory Data Analysis (EDA) on a food-delivery orders dataset using Python. The notebook demonstrates how to inspect data, explore order records, check duplicates, handle missing values in the order-value column, and visualize order-value patterns.
Objectives
- Load and inspect a CSV dataset with Pandas.
- Review dataset dimensions, data types, summary statistics, and unique values.
- Sort orders and identify the rows with the highest and lowest order values.
- Check for duplicate records and explore selected restaurant/cuisine information.
- Fill missing Order_Value values using the column median.
- Create visualizations to understand the distribution and variation of order values.
Tools & Libraries
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
Project Structure
food-delivery-eda-github/
├── Food_Delivery_EDA.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── data/
    └── README.md
Dataset
The notebook expects a CSV file named food_delivery_eda_dataset.csv inside the data/ folder.

Expected columns used in the notebook include:
- Order_ID
- Cuisine
- Restaurant
- Order_Value
Other numeric columns, if present, are included automatically in the correlation heatmap.

Dataset note: The CSV dataset was not included with the uploaded notebook. Add your dataset to data/ before running the notebook. If the dataset is private or you do not have permission to share it, do not upload it to a public GitHub repository.
How to Run
1. Clone or download this repository.
2. Install the required libraries:pip install -r requirements.txt
3. Put food_delivery_eda_dataset.csv in the data/ folder.
4. Start Jupyter:jupyter notebook
5. Open Food_Delivery_EDA.ipynb and run the cells from top to bottom.
Analysis & Visualizations
The notebook includes:
1. Histogram – distribution of order values.
2. Boxplot – possible outliers in order values.
3. Bar chart – top 10 highest orders.
4. Line chart – order value by row index.
5. Scatter plot – order value by row index.
6. KDE plot – estimated density of order values.
7. Correlation heatmap – correlations among numeric columns.
Important Interpretation Notes
- The top 10 chart uses the DataFrame row index as the category.
- The line and scatter plots use row index, not an order date or time.
- Median imputation is applied only to Order_Value in this notebook.
- Correlation does not imply causation.
Future Improvements
- Add dataset-specific findings and business insights after running the notebook.
- Analyze order value by cuisine, restaurant, delivery time, or other relevant fields if available.
- Add comparisons between categories and time-based trends if the dataset contains suitable columns.
- Validate data types and investigate missing values and outliers before drawing conclusions.
Author
Vedika
