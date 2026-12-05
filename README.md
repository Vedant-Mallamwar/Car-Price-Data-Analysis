# 🚗 Car Price Data Analysis

## 📌 Project Overview

This project focuses on analyzing a car dataset using Python and Pandas. The analysis explores car prices, mileage, fuel types, transmission types, manufacturing years, engine sizes, brands, and ownership details to understand the dataset and find useful insights.

## 🎯 Objectives

- Analyze car prices and vehicle details.
- Find the car brand with the highest average price.
- Identify the most common fuel type.
- Analyze cars based on mileage and transmission type.
- Find the highest-priced and lowest-mileage cars.
- Calculate average prices by fuel type and year.
- Analyze engine size and mileage by brand and fuel type.
- Study ownership details and car manufacturing years.
- Find the correlation between mileage and price.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## 📂 Project Structure

```text
Car-Price-Data-Analysis/
│
├── car_price_dataset.csv
├── Car_Dataset_Analysis.ipynb
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Vedant-Mallamwar/Car-Price-Data-Analysis.git
```

### 2. Open the project folder

```bash
cd Car-Price-Data-Analysis
```

### 3. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn
```

### 4. Run the notebook

Open the `Car_Dataset_Analysis.ipynb` file in Jupyter Notebook or upload it to Google Colab to execute the analysis.

## 📊 Data Analysis Questions

The assignment covers the following 20 questions:

1. What is the average price of all cars in the dataset?
2. Which car brand has the highest average price?
3. What is the most common fuel type in the dataset?
4. How many cars have a mileage greater than 200,000?
5. What is the distribution of cars by transmission type?
6. Which car model has the highest price?
7. What is the average price of cars by fuel type?
8. How many cars are from the year 2020 or later?
9. What is the average engine size for each brand?
10. Which car has the lowest mileage?
11. What is the correlation between mileage and price?
12. How many cars have more than 2 owners?
13. What is the average price of cars by year?
14. Which car has the highest number of doors?
15. What is the average mileage for each fuel type?
16. How many cars are from the brand 'Toyota'?
17. What is the average price of cars with automatic transmission?
18. Which car has the highest owner count?
19. What is the average engine size for cars with diesel fuel type?
20. How many cars have a price greater than $10,000?

## 💻 Sample Python Code

```python
import pandas as pd

df = pd.read_csv("car_price_dataset.csv")

# display first five rows
print(df.head())

# check dataset information
print(df.info())

# find average car price
print(df["Price"].mean())

# find correlation between mileage and price
print(df["Mileage"].corr(df["Price"]))
```

## 📈 Key Learning Outcomes

- Loading and inspecting datasets using Pandas.
- Filtering and selecting data.
- Grouping data and calculating averages.
- Finding maximum and minimum values.
- Analyzing data using different conditions.
- Understanding correlation between variables.
- Performing exploratory data analysis.

## 👨‍💻 Author

**Vedant Mallamwar**

- GitHub Profile: [Vedant-Mallamwar](https://github.com/Vedant-Mallamwar)
- Project Repository: [Car-Price-Data-Analysis](https://github.com/Vedant-Mallamwar/Car-Price-Data-Analysis)

## 📄 License

This project is created for educational purposes as part of a data analysis assignment.
